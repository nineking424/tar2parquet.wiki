NFS가 기본 storage class인 클러스터에서 tar2parquet의 성능·정합성을 실측하는 Job 매니페스트 2종의 사용법이다. 실측 결과 수치는 [성능](Operating-Performance)에, 원본 리포트는 [PERFORMANCE.md](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)에 있다.

## 두 매니페스트의 용도

| 매니페스트 | 용도 | 실행 시간 특성 |
|---|---|---|
| [k8s/bench-job.yaml](https://github.com/nineking424/tar2parquet/blob/main/k8s/bench-job.yaml) | 단일 Job 간이 검증 — 빌드→baseline→생성→변환 2회→검증 | 한 번에 끝 |
| [k8s/perf/](https://github.com/nineking424/tar2parquet/tree/main/k8s/perf) 01–03 | 3단계 상세 측정 — **cold page cache 수치 포함** | 단계 사이 완료 대기 필요 |

요점: cold 수치가 필요 없으면 bench-job 하나로 충분하다. cold read·해제 상한까지 분해하려면 perf 3단계를 쓴다.

## 간이 검증 (bench-job)

```bash
kubectl apply -f k8s/bench-job.yaml
kubectl logs -f job/tar2parquet-bench
```

10Gi PVC(`tar2parquet-bench-data`)를 만들고, `golang:1.24` 컨테이너에서 isa-l 소스 빌드(정적 링크 — [빌드·테스트](Developer-Build-And-Test#빌드)) → 레포 clone → 빌드 → NFS 쓰기 baseline(dd 1GiB fsync) → 표준 샘플 생성 → 변환 2회 → [check](CLI-Bench-Tools#check--변환-결과-검증) 검증까지 수행한다.

로그 판독 기준:

| 로그 구간 | 보는 것 | 비교 기준 (실측) |
|---|---|---|
| `== NFS write baseline ==` | dd 처리량 | 114 MB/s ([성능](Operating-Performance)) — 크게 낮으면 스토리지 쪽 문제 |
| `== convert run 1/2 ==` | `real` 시간 | Xeon 4코어 기준 warm 22–26s, cold 28s — 환경 차는 [병목 판정](Operating-Performance#병목-판정)으로 해석 |
| `== convert run 2 ==` 이후 `check` | `rows=` | `gen` 출력의 `rows=`와 일치해야 정합 |

## 상세 성능 측정 3단계 (perf jobs)

**각 Job이 서로 다른 워커 노드에 고정**돼 있다 — 이전 단계가 남긴 page cache 없이 cold 수치를 재려면 노드가 달라야 하기 때문이다. 순서대로, 각 단계 완료를 확인한 뒤 다음을 적용한다.

```bash
kubectl apply -f k8s/perf/01-gen.yaml       # isa-l+빌드 + write baseline + 샘플 생성
kubectl get job tar2parquet-perf-gen        # COMPLETIONS 1/1 확인 후
kubectl apply -f k8s/perf/02-coldread.yaml  # cold/warm read + igzip/gunzip 해제 단독
kubectl get job tar2parquet-perf-coldread   # COMPLETIONS 1/1 확인 후
kubectl apply -f k8s/perf/03-bench.yaml     # cold 1회 + warm 2회 + 스레드 스케일링
kubectl logs job/tar2parquet-perf-bench
```

| 단계 | 노드 (매니페스트 기준) | 산출물 |
|---|---|---|
| 01-gen | `talos-wk-03` | isa-l 소스 빌드 → `/data/bin/*` 바이너리(`ldd`로 정적 링크 확인 출력), `/data/A.tar.gz`(이미 있으면 생성 생략), NFS write baseline |
| 02-coldread | `talos-wk-02` | cold/warm 순차 읽기, igzip 해제 단독 하한 + gunzip 대조군 |
| 03-bench | `talos-wk-01` | cold/warm 변환, `TAR2PARQUET_THREADS` 1/2/4 스케일링, GNU time RSS |

**다른 클러스터에서 돌릴 때 반드시 고칠 것:** `nodeName: talos-wk-0N`은 이 클러스터(talos-homelab)의 노드명 하드코딩이다. 대상 클러스터의 노드명으로 바꾸되, **세 단계가 서로 다른 노드**라는 구조는 유지한다 — 같은 노드로 돌리면 03의 "cold" 1회차가 warm으로 측정된다.

## 리소스 설정 근거

| 항목 | 값 | 근거 |
|---|---|---|
| PVC | 10Gi | 샘플 tar.gz 2.69GB + parquet + 바이너리 + dd 테스트 파일 여유 |
| bench/03 memory | request 3Gi / limit 6Gi | 도구 자체 peak RSS는 최대 ~405MB 실측([성능 — 메모리](Operating-Performance#메모리)) — 여유분은 go build와 page cache(warm 측정 조건) 몫 |
| bench/03 cpu request | 2 | 노드 코어를 독점하지 않는 최소 보장 — 실제 사용은 노드 가용 코어(실측 4코어 304–365%) |
| `backoffLimit: 0` | 재시도 없음 | 실패 시 재실행하면 warm/cold 조건이 바뀌므로 자동 재시도가 측정을 오염시킨다 |
| `ttlSecondsAfterFinished: 86400` | 완료 24h 후 Job 자동 삭제 | 로그 확인 여유를 두고 정리 |

## 정리

Job은 TTL로 자동 삭제되지만 **PVC는 남는다** — 재측정 예정이 없으면 수동으로 지운다.

```bash
kubectl delete pvc tar2parquet-bench-data tar2parquet-perf-data
```

삭제 전 대상이 벤치 전용 PVC가 맞는지 `kubectl get pvc`로 확인한다 — 이름이 같은 다른 용도의 PVC가 있는 환경이라면 멈춘다.

## 알려진 한계

- 이 매니페스트들은 성능 검증용이지 운영 배포용이 아니다 — 레포를 매번 clone·빌드하므로 이미지 고정이 필요한 환경에는 맞지 않는다.
- warm 수치는 limit 6Gi > 아카이브 2.69GB 조건에서 page cache 효과를 포함한다 — limit을 줄이면 warm 수치가 cold 쪽으로 이동한다.
