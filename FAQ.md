설계·운영·확장 관련 자주 묻는 질문. 한 절이 길어지는 주제는 해당 페이지로 링크한다.

## 설계

### 왜 DuckDB read_csv + pipe가 아니라 Table UDF인가

`read_csv` + pipe(`/dev/fd/N`) 조합은 duckdb-go v2.10504에서 바인딩 시점 스키마가 placeholder(`column0`)로 잡히고 0행을 반환한다 — 오류 없이 빈 parquet이 나오는 조용한 데이터 소실이다. Table UDF는 이 버그를 우회하면서 CSV 파싱까지 전 코어로 병렬화한다. 상세는 [아키텍처 — 왜 Table UDF인가](Concepts-Architecture#왜-table-udf인가-pipe가-아니라).

### 왜 외부 tar·gzip 명령을 쓰지 않나

[REQUIREMENTS §8](https://github.com/nineking424/tar2parquet/blob/main/REQUIREMENTS.md)의 명시 제약이다. 부수 효과로 프로세스 경계·파이프 없이 단일 바이너리 안에서 전체 파이프라인이 돌아, 배포가 바이너리 복사 하나로 끝난다.

### quoted field 안의 개행은 왜 미지원인가

병렬화의 전제인 행 경계(`'\n'`) 블록 분할이 "개행 = 행 경계"를 가정하기 때문이다. quoted 개행을 허용하면 블록 분할이 CSV 문법을 이해해야 해서 직렬 구간이 무거워진다. 위반 입력은 `unterminated quoted field` 오류로 실패한다 — [트러블슈팅](Operating-Troubleshooting#unterminated-quoted-field로-실패한다).

### 출력 압축은 무엇인가

parquet 내부 압축으로 zstd를 지정한다 (`COPY … (FORMAT parquet, COMPRESSION zstd)`). 표준 샘플(6.24GB CSV) 기준 출력 61MB 실측 — 합성 데이터 특성상 실데이터보다 압축률이 높을 수 있다 ([PERFORMANCE.md §1](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)).

## 운영

### 진행률 표시가 없다

의도된 동작이다. 배치 CLI라 관측은 exit code·`time`·[check](CLI-Bench-Tools#check--변환-결과-검증)로 충분하다고 봤다. 정상 종료 시 stderr에 `created: A.parquet` 한 줄만 출력한다. 수십 초짜리 작업의 소요 시간 감은 [성능](Operating-Performance)의 환경별 실측으로 잡는다.

### 실행 중 Ctrl-C나 kill로 중단하면 어떻게 되나

시그널 핸들러가 없어 프로세스가 즉시 죽고, 쓰다 만 `A.parquet.tmp`가 남을 수 있다. `A.parquet` 자체는 rename의 원자성 덕에 항상 완전한 이전 결과물이거나 없다. 남은 tmp는 지우고 재실행하면 된다 — [트러블슈팅](Operating-Troubleshooting#출력-디렉토리에-parquettmp가-남아-있다).

### 아카이브 여러 개를 동시에 변환해도 되나

**서로 다른 아카이브면 된다** — 프로세스 간 공유 상태가 없고 출력 경로도 입력별로 다르다. 코어를 나눠 갖게 되므로 `TAR2PARQUET_THREADS`로 배분하면 예측 가능해진다. **같은 아카이브를 동시에 두 번 실행하는 것은 안 된다** — `.tmp` 경로가 겹쳐 서로의 출력을 밟는다.

### 메모리는 얼마나 쓰나

데이터 크기와 무관하게 고정 수준이다 — 표준 샘플 6.24GB 처리 기준 peak RSS 155MB(1스레드)~422MB(10스레드) 실측. 근거와 k8s limit 설정은 [성능 — 메모리](Operating-Performance#메모리) 참고.

### 출력 parquet의 행 순서가 입력과 다르다

정상이다. `SET preserve_insertion_order = false`로 실행한다 — 순서 보존을 포기하는 대신 병렬 쓰기가 자유로워진다. 순서가 필요한 소비자는 조회 시 정렬한다.

## 확장

### 새 컬럼의 타입을 고정하려면

`knownColumnTypes` 맵에 이름 → 타입을 추가한다 — [코드 아키텍처 — 확장 포인트](Developer-Architecture#확장-포인트-knowncolumntypes). 샘플 추론에 맡기면 첫 블록 1,024행 밖의 타입 변화에 취약하다 ([스키마 추론](Concepts-Schema-Inference#타입-추론-절차-미지-컬럼)).

### BIGINT·DOUBLE·VARCHAR 외 타입을 쓸 수 있나

현재는 3종만 지원한다. `setField`의 파싱 switch와 `ColumnInfos`가 이 3종을 전제하므로, TIMESTAMP 등을 추가하려면 두 곳에 분기를 함께 넣어야 한다 — [코드 아키텍처 — 인터페이스 경계](Developer-Architecture#인터페이스-경계-parallelchunktablesource).

### Windows에서 돌아가나

go.mod에 windows-amd64 DuckDB 바인딩이 포함돼 빌드 대상이긴 하나, 실측 검증은 macOS(arm64)·Linux(amd64)에서만 했다. Windows에서 쓰려면 `go test .`와 [check](CLI-Bench-Tools#check--변환-결과-검증) 대조를 먼저 돌려본다.

### tar.gz가 아니라 평문 CSV 파일 하나도 변환할 수 있나

된다. `.csv`로 끝나는 입력은 CSV 경로로 변환된다 — `tar2parquet A.csv`는 `A.parquet`을 만든다. 의미론은 tar 경로와 동일하다: 첫 줄은 헤더, 스키마 추론·출력 경로 규칙·원자적 출력 모두 같다. 판별은 확장자뿐이므로 `.csv.gz`(gzip 압축 CSV)나 `.CSV`(대문자)는 tar.gz 경로로 시도되어 gzip 헤더 오류로 실패한다. 상세는 [CLI 레퍼런스](CLI-tar2parquet#사용법) 참고.

### 아카이브 여러 개를 한 번에 넘기는 배치 모드가 있나

없다. 입력 인자는 파일 하나(tar.gz 아카이브 또는 평문 CSV)다(두 번째 인자는 출력 경로 — [CLI 레퍼런스](CLI-tar2parquet#사용법)). 배치는 쉘에서 돈다:

```bash
for f in *.tar.gz; do ./tar2parquet "$f" || break; done
```

실패 시 `break`로 멈추는 이유: 오류를 무시하고 계속 가면 어느 파일이 실패했는지 로그를 거슬러 찾아야 한다.
