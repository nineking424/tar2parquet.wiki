변환 파이프라인이 어떻게 한 번의 스트리밍 패스로 tar.gz를 parquet으로 바꾸는지를 설명한다. 평문 CSV 입력은 같은 파이프라인에서 gzip/tar 계층만 뺀 경로다 — 형식 선택은 [코드 아키텍처](Developer-Architecture#코드-맵) 참고. 코드 수준의 진입점과 인터페이스 계약은 [코드 아키텍처](Developer-Architecture) 참고.

## 컴포넌트 다이어그램

```mermaid
flowchart TD
    subgraph producer["producer (스트리밍 goroutine)"]
        F["os.Open(A.tar.gz)"]
        PR["prefetchReader — 4MiB × depth 2 read-ahead"]
        GZ["gzip 해제 (ISA-L igzip)"]
        TAR["tar 순회 — *.csv 만"]
        HDR["헤더 제거 · 개행 보정"]
        BW["blockWriter — 행 경계 블록 분할 (~2MiB)"]
        F --> PR --> GZ --> TAR --> HDR --> BW
    end
    CH["feed.blocks 채널 (depth 4)"]
    subgraph consumers["consumers (DuckDB threads × N)"]
        FC["FillChunk — 블록 단위 CSV 파싱 → DataChunk"]
        COPY["COPY (SELECT * FROM tar_csv()) TO parquet (zstd)"]
        FC --> COPY
    end
    BW --> CH --> FC
    TMP["A.parquet.tmp"]
    OUT["rename → A.parquet"]
    COPY --> TMP --> OUT
```

구조의 핵심: **직렬 구간(producer)은 하나, 병렬 구간(consumers)은 코어 수만큼.** 둘 사이를 유한 채널이 잇는다. 채널이 유한하므로 소비가 느려지면 producer가 자연히 블록된다 — 메모리가 데이터 크기와 무관하게 고정되는 이유다.

## 데이터 플로우 7단계

### 1. prefetch

고지연 입력(NFS 등)의 읽기를 해제와 겹친다.

- 신호: 별도 goroutine이 4MiB 블록을 depth 2 채널로 미리 읽는다 (`prefetchBlockSize`, `prefetchDepth` — [producer.go](https://github.com/nineking424/tar2parquet/blob/main/producer.go)).
- 결과: 디스크 read 시간이 해제와 겹친다. igzip 도입 후에는 해제가 NFS read보다 빨라 cold에서는 read가 하한이다 — cold 실측 +26% ([성능](Operating-Performance#환경별-실측)).

### 2. gzip 해제 + tar 순회

- 신호: ISA-L igzip 기반 `igzip.Reader`(cgo) → `archive/tar`. klauspost 대비 해제 4.2x(Xeon)로, 라이브러리 고정과 빌드 전제조건은 [ADR 0002](https://github.com/nineking424/tar2parquet/blob/main/docs/adr/0002-igzip-mandatory.md) 참고.
- 대상: regular file이면서 이름이 `.csv`(소문자)로 끝나는 entry만. 그 외는 건너뛴다.
- 결과: 파이프라인의 유일한 직렬 구간 — 전체 처리량의 상한을 결정한다.

### 3. 헤더 처리 + 스키마 확정

- 신호: 각 CSV의 첫 줄을 1바이트씩 읽어 분리한다 (`readHeaderLine`, 상한 1MiB).
- 첫 CSV의 헤더만 파싱해 컬럼명을 얻고, 이후 파일의 첫 줄은 버린다.
- 결과: 첫 데이터 블록과 함께 스키마가 확정된다 — 상세는 [스키마 추론](Concepts-Schema-Inference).

### 4. 행 경계 블록 분할

- 신호: `blockWriter`가 CSV body를 내부 버퍼에 모아 마지막 `'\n'`에서 자른다 (~2MiB 블록).
- 파일이 개행 없이 끝나면 개행을 보정해 다음 파일의 첫 행과 병합되는 것을 막는다.
- 결과: 블록 간 행이 걸치지 않는다 — 소비 스레드가 서로 간섭 없이 파싱할 수 있는 전제.

### 5. 유한 채널

- 신호: `feed.blocks` (depth 4). producer가 넣고 소비 스레드들이 꺼낸다.
- 결과: in-flight 데이터가 최대 ~8MiB + 처리 중 블록으로 상한. backpressure가 공짜로 생긴다.

### 6. 병렬 파싱·적재 (Table UDF)

- 신호: DuckDB가 `tar_csv()` Table UDF의 `FillChunk`를 여러 스레드에서 동시에 호출한다.
- 각 스레드는 블록 하나를 통째로 가져가 행 분리 → 필드 분리 → 타입 변환 → DataChunk 적재까지 수행한다.
- 결과: CSV 파싱과 Parquet 인코딩이 전 코어로 병렬화된다.

### 7. 원자적 출력

- 신호: `COPY … TO 'A.parquet.tmp' (FORMAT parquet, COMPRESSION zstd)` → 성공 시 rename.
- 결과: 어느 시점에 프로세스가 죽어도 `A.parquet`은 완전하거나 없다. 오류 시 tmp는 삭제된다.

## 장애 / 동시성 모델

- **오류는 어디서 나든 전체 실패다.** producer 오류(스트림)는 채널 close 전에 `feed.err`에 기록되고, consumer가 채널 종료를 감지하면 이를 쿼리 오류로 승격시킨다. 반대로 쿼리가 조기 실패하면 `done` 채널이 닫혀 채널 send에 블록된 producer를 깨운다 — goroutine leak이 없다.
- **부분 출력은 없다.** 실패 경로는 전부 `.tmp` 삭제를 거친다. 예외는 SIGKILL/OOM처럼 프로세스가 정리 없이 죽는 경우뿐이다 — 이때 남는 `.tmp`는 재실행 전에 지우면 된다 ([트러블슈팅](Operating-Troubleshooting#출력-디렉토리에-parquettmp가-남아-있다)).
- **상태는 프로세스 안에만 있다.** 외부 저장소·락·체크포인트가 없다. 실패 시 복구는 "다시 실행"이 전부이고, 그것으로 충분하다 (idempotent).

## 왜 Table UDF인가 (pipe가 아니라)

DuckDB `read_csv` + pipe(`/dev/fd/N`) 조합은 duckdb-go v2.10504에서 바인딩 시점 스키마가 placeholder(`column0`)로 잡히고 **0행을 반환한다** — 오류 없이 빈 출력이 나오는 조용한 데이터 소실이다. Table UDF(`ParallelChunkTableSource`)는 Go가 행 블록을 직접 공급하므로 이 문제가 없고, 부수 효과로 파싱까지 전 코어 병렬화된다. pipe 방식이었다면 CSV 파싱이 DuckDB의 단일 reader에 묶였을 것이다.

## 의도적으로 하지 않은 것

- **quoted field 안의 개행 미지원** — 행 경계(`'\n'`) 블록 분할이 병렬화의 전제라서다. 지원하려면 블록 분할 자체를 CSV-aware하게 바꿔야 한다 ([FAQ](FAQ#quoted-field-안의-개행은-왜-미지원인가)).
- **재시도·체크포인트 없음** — 변환은 수십 초 단위 idempotent 작업이라 "다시 실행"이 더 단순하고 안전하다.
- **진행률·메트릭 서버 없음** — 배치 CLI다. 관측은 exit code와 `time`/`check`로 충분하다.
- **외부 명령어(tar, gzip 등) 미사용** — [REQUIREMENTS §8](https://github.com/nineking424/tar2parquet/blob/main/REQUIREMENTS.md)의 제약이자, 프로세스 경계 없는 단일 패스를 위한 선택.
- **스키마 변화 대응 없음** — 파일 간 동일 스키마가 전제다 (§12). 전제 위반 시 동작은 [스키마 추론](Concepts-Schema-Inference#전제-위반-시-동작) 참고.
