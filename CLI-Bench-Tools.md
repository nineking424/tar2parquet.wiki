`bench/` 아래의 독립 바이너리 3종 — 합성 데이터 생성(`gen`), 결과 검증(`check`), 해제 상한 측정(`gunzip`) — 의 레퍼런스다. 이 도구들로 측정한 결과는 [성능](Operating-Performance)에 정리돼 있다.

## gen — 합성 아카이브 생성

[REQUIREMENTS 스키마](https://github.com/nineking424/tar2parquet/blob/main/REQUIREMENTS.md)의 8컬럼(`Col,Row,ChipX,ChipY,WaferX,WaferY,Height,Zone`) CSV를 담은 tar.gz를 결정적으로 생성한다. 같은 인자면 같은 출력 — 실행 간 비교가 가능하다.

```text
gen [-files N] [-mb M] A.tar.gz
```

| 플래그 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `-files` | int | `119` | CSV 파일 수 (`A-1.csv` … `A-N.csv`) |
| `-mb` | int | `50` | 파일당 크기 (MiB, 근사) |

기본값(119 × 50MiB)이 [성능 리포트](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)의 표준 샘플이다: 112,885,096행 / CSV 6.24GB / tar.gz 2.69GB. 완료 시 `files=… rows=… csv_bytes=…`를 출력한다 — 이 값이 `check`의 기대값 출처다.

```bash
go build -o gen ./bench/gen
./gen A.tar.gz                    # 표준 샘플
./gen -files 3 -mb 5 s.tar.gz     # 스모크용 소형 샘플
```

## check — 변환 결과 검증

parquet을 DuckDB로 열어 행 수·집계값·스키마를 출력한다. 변환의 정합성 확인 수단이다.

```text
check A.parquet
```

플래그와 환경 변수는 없다.

출력 형식:

```text
rows=112885096 sum(Col)=28164074684 sum(Row)=39421406576 Height=[0,0.332] zones=16
  Col BIGINT
  Row BIGINT
  ...
```

첫 줄이 집계, 이후가 컬럼별 타입이다. `gen` 표준 샘플이라면 행 수가 `gen` 출력의 `rows=` 값과 일치해야 한다. 불일치는 데이터 소실이다 — 즉시 [트러블슈팅](Operating-Troubleshooting)으로.

## gunzip — 해제 단독 상한 측정

gzip 해제만 수행하고 결과를 버린다(`io.Discard`). 단일 스트림 gzip 해제가 파이프라인의 유일한 직렬 구간이므로, 이 수치가 해당 장비의 이론적 변환 상한이다 — 상세는 [성능 — 병목 판정](Operating-Performance#병목-판정).

```text
gunzip A.tar.gz
```

플래그와 환경 변수는 없다.

```bash
go build -o gunzip ./bench/gunzip
./gunzip A.tar.gz
# decompressed 6239030469 bytes in 27.5s (227 MB/s)
```

요점: `tar2parquet` wall time이 `gunzip` 수치에 근접해 있다면 파이프라인은 이미 한계다 — 스레드를 더 줘도 빨라지지 않는다.

## 셋 함께 쓰기 (측정 루틴)

```bash
go build -o t2p . && go build -o gen ./bench/gen \
  && go build -o check ./bench/check && go build -o gunzip ./bench/gunzip
./gen A.tar.gz            # 1. 표준 샘플 생성
./gunzip A.tar.gz         # 2. 장비의 해제 상한 측정
time ./t2p A.tar.gz       # 3. 실제 변환 시간
./check A.parquet         # 4. 정합성 확인
```

k8s에서 같은 루틴을 Job으로 돌리는 방법은 [k8s 벤치마크](Operating-K8s-Benchmark) 참고.
