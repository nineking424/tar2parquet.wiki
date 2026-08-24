메인 변환 명령의 레퍼런스다. 동작 원리는 [아키텍처](Concepts-Architecture), 성능 특성은 [성능](Operating-Performance) 참고.

## 사용법

```text
tar2parquet A.tar.gz|A.csv [output.parquet | dir/]
```

첫 번째 인자는 입력 경로(tar.gz 아카이브 또는 평문 CSV 파일), 두 번째 인자는 선택적 출력 경로다. 인자 수가 0개거나 3개 이상이면 `usage: tar2parquet A.tar.gz|A.csv [output.parquet | dir/]`를 출력하고 exit 1로 끝난다.

입력 형식은 **확장자로 판별**한다: `.csv`로 끝나면 평문 CSV 경로, 그 외 전부는 tar.gz 경로다. 미지의 확장자(`.dat` 등)는 tar.gz로 시도되어 gzip 헤더 오류로 실패한다. `.csv.gz`(gzip 압축 CSV)와 다중 CSV/디렉터리 입력은 지원하지 않는다.

## 플래그

플래그는 없다. 제어 가능한 항목은 위치 인자와 환경 변수뿐이다.

| 인자 | 필수 | 설명 |
|---|---|---|
| `A.tar.gz` \| `A.csv` | 필수 | 입력 경로 — tar.gz 아카이브 또는 평문 CSV 파일 |
| `output.parquet` \| `dir/` | 선택 | 출력 경로. 생략하면 입력 옆에 파생 — 아래 [출력 경로 규칙](#출력-경로-규칙) 참고 |

## 환경 변수

| 변수 | 필수 | 기본값 | 설명 |
|---|---|---|---|
| `TAR2PARQUET_THREADS` | 선택 | 코어 수 (`runtime.NumCPU()`) | 병렬도 상한. DuckDB `SET threads`와 Table UDF scan 병렬도에 동시에 적용된다. 양의 정수가 아니면 무시하고 기본값을 쓴다 |

## 출력 경로 규칙

두 번째 인자를 생략하면 입력 파일과 같은 위치에 확장자만 바꿔 만든다:

| 입력 | 출력 |
|---|---|
| `A.tar.gz` | `A.parquet` |
| `A.tgz` | `A.parquet` |
| `A.csv` | `A.parquet` |
| 그 외 (`A.dat` 등) | `A.dat.parquet` (원래 이름 뒤에 `.parquet` 추가) |

두 번째 인자를 주면:

| 두 번째 인자 | 판정 | 출력 |
|---|---|---|
| `out/B.parquet` (기존 디렉터리가 아님) | 파일 경로 | `out/B.parquet` 그대로 |
| `out/` (경로 구분자로 끝남) 또는 기존 디렉터리 | 디렉터리 | 그 안에 파생 파일명 — `out/A.parquet` |

디렉터리 판정은 "경로 구분자로 끝나거나 이미 존재하는 디렉터리"다. 존재하지 않는 디렉터리를 `out`처럼 구분자 없이 주면 `out`이라는 이름의 **파일**로 출력되니 주의. 출력의 부모 디렉터리는 미리 존재해야 한다 — 없으면 `.tmp` 생성 시점에 오류로 실패한다(자동 생성하지 않는다).

## 동작

- **원자적 출력.** 결과를 `A.parquet.tmp`에 쓰고 성공 시 `A.parquet`으로 rename한다. 변환 도중의 `A.parquet`은 항상 이전 실행의 완전한 결과물이거나 아예 없다.
- **재실행 = 덮어쓰기.** 같은 입력으로 다시 실행하면 기존 `A.parquet`을 교체한다. 입력이 같으면 내용도 같으므로 재실행은 idempotent하다 (단, 행 순서는 실행마다 다를 수 있다 — 아래 참고).
- **행 순서 비보존.** `SET preserve_insertion_order = false`로 실행한다 — 순서 보존을 끄면 병렬 쓰기가 자유로워진다. 출력 parquet의 행 순서는 입력 CSV 순서와 무관하다.
- **오류 시 전체 실패.** 스트림·파싱·쿼리 어느 단계든 오류가 나면 `.tmp`를 지우고 exit 1로 끝난다. 부분 출력은 남기지 않는다. 오류별 대응은 [트러블슈팅](Operating-Troubleshooting) 참고.
- **로그.** 정상 종료 시 stderr에 `created: A.parquet` 한 줄. 그 외 출력은 오류 메시지뿐이다.

## 입력 전제

[REQUIREMENTS §12](https://github.com/nineking424/tar2parquet/blob/main/REQUIREMENTS.md)의 전제를 코드가 그대로 신뢰한다. 위반 시 동작은 아래와 같다.

| 전제 | 위반하면 |
|---|---|
| 모든 CSV는 동일 스키마·동일 헤더 | 필드 수가 다르면 오류로 실패. **필드 수는 같고 순서만 다르면 잘못된 컬럼에 조용히 매핑된다** — [스키마 추론 — 전제 위반](Concepts-Schema-Inference#전제-위반-시-동작) |
| 각 CSV 첫 줄은 헤더 | 두 번째 이후 CSV의 첫 줄은 무조건 버린다. 헤더 없는 파일이 섞이면 그 파일의 첫 데이터 행이 사라진다 |
| quoted field 안에 개행 없음 | `unterminated quoted field` 오류로 실패 |
| 확장자 `.csv` (소문자) | tar.gz 내부: `.CSV` 등은 매칭되지 않고 건너뛴다. CSV가 하나도 매칭되지 않으면 `no csv file in archive` 오류. 평문 CSV 입력: `.CSV`는 tar.gz 경로로 시도되어 gzip 헤더 오류 |
| 평문 CSV 입력은 비어 있지 않음 | 빈 파일(0 byte)은 `empty csv file` 오류로 실패. 헤더만 있는 파일은 0행 Parquet을 만든다 |

## 예시

로컬 변환:

```bash
./tar2parquet /data/A.tar.gz
```

평문 CSV 변환:

```bash
./tar2parquet /data/A.csv        # → /data/A.parquet
```

출력 경로 지정:

```bash
./tar2parquet /data/A.tar.gz /output/B.parquet   # 파일 경로 지정
./tar2parquet /data/A.tar.gz /output/            # 디렉터리 지정 → /output/A.parquet
```

코어 2개로 제한:

```bash
TAR2PARQUET_THREADS=2 ./tar2parquet /data/A.tar.gz
```

k8s Job 안에서의 사용 예시는 [k8s 벤치마크](Operating-K8s-Benchmark) 참고.
