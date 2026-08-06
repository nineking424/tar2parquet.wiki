`bench/` 아래의 독립 바이너리 4종 — 합성 데이터 생성(`gen`), 결과 검증(`check`), 해제 상한 측정(`igzip`), klauspost 대조군(`gunzip`) — 의 레퍼런스다. 이 도구들로 측정한 결과는 [성능](Operating-Performance)에 정리돼 있다.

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

## igzip — 해제 단독 상한 측정

파이프라인이 쓰는 것과 동일한 `igzip.Reader`(ISA-L) 경로로 gzip 해제만 수행하고 결과를 버린다. 단일 스트림 gzip 해제가 파이프라인의 유일한 직렬 구간이므로, 이 수치가 해당 장비의 이론적 wall 하한이다 — 상세는 [성능 — 병목 판정](Operating-Performance#병목-판정). 빌드에 isa-l이 필요하다 ([빌드·테스트](Developer-Build-And-Test#빌드)).

```text
igzip [-sum] A.tar.gz
```

| 플래그 | 설명 |
|---|---|
| `-sum` | 해제 결과의 CRC32(IEEE)를 함께 출력 — `gunzip -sum`과 대조해 해제 정합을 확인한다 |

```bash
go build -o igzip ./bench/igzip
./igzip A.tar.gz
# decompressed 6239150080 bytes in 10.75s (580 MB/s)   ← Xeon E5-2696v3 실측
```

요점: `tar2parquet` wall time이 `igzip` 수치에 근접해 있다면 파이프라인은 이미 한계다 — 스레드를 더 줘도 빨라지지 않는다.

## gunzip — klauspost 대조군

이전 해제 라이브러리(klauspost/compress)로 같은 측정을 수행한다. igzip 배율 검증과 회귀 대조용이다 — 파이프라인 상한 판정에는 `igzip`을 쓴다.

```text
gunzip [-sum] A.tar.gz
```

`-sum` 플래그는 igzip과 동일. Xeon 실측 143~145 MB/s — igzip 대비 1/4 ([PERFORMANCE.md §11](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)).

## 함께 쓰기 (측정 루틴)

```bash
go build -o t2p . && go build -o gen ./bench/gen \
  && go build -o check ./bench/check && go build -o igzip ./bench/igzip
./gen A.tar.gz            # 1. 표준 샘플 생성
./igzip A.tar.gz          # 2. 장비의 해제 상한(wall 하한) 측정
time ./t2p A.tar.gz       # 3. 실제 변환 시간
./check A.parquet         # 4. 정합성 확인
```

k8s에서 같은 루틴을 Job으로 돌리는 방법은 [k8s 벤치마크](Operating-K8s-Benchmark) 참고.
