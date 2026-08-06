처리량을 결정하는 두 축은 **장비의 단일 코어 gzip 해제 속도**(직렬 하한)와 **가용 코어 수**(병렬 소비)다. 어느 쪽이 병목인지 판단하고 무엇을 조정할지 정리한다. 모든 수치의 출처는 [PERFORMANCE.md §10–§11](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md) (2026-08-07, 커밋 9c6c769, 표준 샘플 119 × 50MiB = 6.24GB CSV)다. igzip(ISA-L) 도입 이전 수치와 섞지 않는다 — 해제 하한이 4배 달라졌다.

## 환경별 실측

Xeon E5-2696v3 4코어 + k8s NFS, 표준 샘플:

| 조건 | wall | 처리량 (CSV 기준) | peak RSS |
|---|---|---|---|
| warm (page cache) | 22.4~25.5s | 245~279 MB/s, ~5.0M rows/s | ~259MB |
| cold (빈 page cache) | 28.1s | 222 MB/s | 236MB |

- cold 페널티 **+26%**: igzip이 NFS read(실측 93 MB/s)보다 빨라져, cold에서는 압축 파일 읽기(2.69GB ≈ 29s)가 wall 하한이다. igzip 이전의 "+7.6%, 디스크 I/O는 병목 아님" 판정은 폐기됐다.
- Apple M4는 표준 샘플 최신 실측이 없다 — 축소 샘플(20 × 50MiB) 기준으로 user CPU −26%, wall이 igzip 단독 하한에 도달함을 확인했다 ([PERFORMANCE.md §11](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)).

## 병목 판정

파이프라인의 유일한 직렬 구간은 단일 스트림 gzip 해제다. [igzip 도구](CLI-Bench-Tools#igzip--해제-단독-상한-측정)로 측정한 장비별 하한:

| 환경 | igzip 단독 | 실제 변환 wall (warm) | 판정 |
|---|---|---|---|
| Xeon 4코어 | 10.8s (580 MB/s) | 22.4s | **코어 수(consumer) 병목** — consumer 총 CPU ~70s 기준, ~6-7코어까지 코어 추가가 효과 있다 |
| Apple M4 (축소 샘플) | 2.1s | 2.17s | producer(해제) 병목 — 코어를 늘려도 더 안 빨라진다 |

판정 규칙:

- **wall ≈ igzip 단독** → producer(해제) 병목. 남은 지렛대는 입력 포맷 변경(zstd, 블록 단위 gzip)뿐이다.
- **wall > igzip 단독** → 코어 수 병목. 총 CPU 수요(Xeon 실측 ~85s)를 코어 수로 나눈 값이 자원 하한이다 — 코어 추가가 효과 있다.
- cold run은 위 둘과 별개로 **NFS read가 하한**일 수 있다 — read 대역(MB/s) × 압축 파일 크기로 하한을 먼저 계산한다.

## 스레드 스케일링

`TAR2PARQUET_THREADS`로 병렬도 상한을 제어한다 (기본: 코어 수). Xeon warm 실측:

| threads | wall | user CPU | CPU 사용률 |
|---|---|---|---|
| 1 | 55.3s | 68.2s | 128% |
| 2 | 28.9s | 69.2s | 249% |
| 4 | 22.4s | 77.4s | 361% |

- **4코어까지 스케일한다.** igzip 이전의 "2스레드 포화" 판정은 폐기 — producer 하한이 44s→11s로 내려가면서 4코어에서도 consumer가 병목이다.
- user CPU는 스레드 수에 따라 소폭 증가한다(1T 68s → 4T 77s) — DuckDB 동기화 오버헤드다.
- 권장: **전용 장비면 기본값(코어 수) 그대로.** 동시 변환 처리량이 우선인 공유 환경은 2코어 할당(wall 28.9s)도 실용적이다.
- 1코어 wall(55.3s)은 igzip 이전과 같다 — 1코어에서는 이전부터 consumer가 병목이라 해제 개선이 wall에 나타나지 않는다.

## 메모리

peak RSS는 데이터 크기(6.24GB)와 무관하게 고정 수준이다: Xeon 1스레드 161MB ~ 4스레드 259MB. 스레드 수에 따라 늘어나는 것은 DuckDB의 스레드별 작업 버퍼다(M4 10스레드 축소 샘플 실측 최대 405MB). k8s 리소스 설정 기준은 [k8s 벤치마크](Operating-K8s-Benchmark#리소스-설정-근거) 참고.

## 재측정 방법

실데이터는 합성 샘플과 압축률·값 분포가 다르므로, 장비나 데이터가 바뀌면 하한부터 다시 잰다.

```bash
./igzip 실데이터.tar.gz              # 1. 이 장비·데이터의 해제 하한
time ./tar2parquet 실데이터.tar.gz   # 2. 실제 wall과 비교 → 위 판정 규칙 적용
```

`./gunzip`(klauspost 대조군)은 igzip 배율 회귀 확인용이다 — [벤치 도구](CLI-Bench-Tools#gunzip--klauspost-대조군). k8s 3단계 측정 절차(cold read 포함)는 [k8s 벤치마크](Operating-K8s-Benchmark#상세-성능-측정-3단계-perf-jobs) 참고.

## 알려진 한계

- 합성 샘플의 압축률(43%)이 실데이터와 다를 수 있다 — gzip 해제 속도는 압축률에 민감하므로 위 절대 수치를 실데이터에 그대로 적용하지 않는다.
- 스레드 스케일링 표는 warm page cache 기준이다 — cold는 NFS read 하한(+26% 실측)을 별도로 가산한다.
- M4 표준 샘플 수치는 igzip 이전 세대(24.05s)만 있다 — 최신 비교가 필요하면 축소 샘플 비율로 추정하지 말고 재측정한다.
