**tar2parquet은 `A.tar.gz`(동일 스키마 CSV 여러 개) 또는 평문 `A.csv` 하나를 단일 패스 스트리밍으로 읽어 하나의 `A.parquet`(zstd)으로 변환하는 Go CLI다.**
압축 해제 CSV를 디스크에 쓰지 않고, 고정 크기 버퍼만으로, 전 코어를 써서 변환한다.

➡️ [5분 시작](Setup) · [트러블슈팅](Operating-Troubleshooting)

## 무엇을 해결하나

- **중간 파일 없는 변환** — tar.gz 해제 → CSV 병합 → Parquet 생성을 디스크 staging 없이 한 번의 스트리밍 패스로 끝낸다.
- **고지연 스토리지(NFS) 흡수** — prefetch reader가 읽기와 해제를 겹쳐, cold NFS에서도 wall time 증가가 +7.6%에 그친다 ([성능 리포트 §5](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)).
- **전 코어 병렬화** — DuckDB Table UDF로 CSV 파싱과 Parquet 인코딩이 코어 수만큼 병렬로 돈다. 6.24GB CSV 기준 Apple M4에서 24.1s(259MB/s) ([성능](Operating-Performance)).
- **조용한 데이터 소실 차단** — 필드 수 불일치·타입 불일치 행은 오류로 변환을 실패시킨다. 오류를 무시한 정상 종료는 없다.

## 누가 쓰나

| 역할 | 설명 | 시작 페이지 |
|---|---|---|
| **End User** | tar.gz·CSV를 parquet으로 변환한다 | [→ Setup](Setup) |
| **성능 검증자** | 처리량을 측정하고 병목을 판단한다 | [→ 성능](Operating-Performance) |
| **Contributor** | 스키마 규칙·파이프라인 코드를 바꾼다 | [→ 코드 아키텍처](Developer-Architecture) |

## 핵심 개념 한눈에

```mermaid
flowchart TD
    IN["A.tar.gz — CSV × N, 동일 스키마"]
    P["producer: prefetch → gzip → tar → 행 블록"]
    C["consumers: CSV 파싱 + Parquet 인코딩 (전 코어)"]
    OUT["A.parquet (zstd)"]
    IN --> P --> C --> OUT
```

자세한 동작은 [아키텍처](Concepts-Architecture), 컬럼 타입 결정은 [스키마 추론](Concepts-Schema-Inference) 참고.

## 다음 단계

- 처음이라면: [Setup](Setup) — 빌드부터 스모크 테스트까지.
- 명령·환경 변수 전체: [CLI-tar2parquet](CLI-tar2parquet), [벤치 도구](CLI-Bench-Tools).
- k8s(NFS)에서 검증하려면: [k8s 벤치마크](Operating-K8s-Benchmark).
- 변환이 실패하면: [트러블슈팅](Operating-Troubleshooting).
- 자주 묻는 질문: [FAQ](FAQ) — 설계 결정과 전제 위반 시 동작.
