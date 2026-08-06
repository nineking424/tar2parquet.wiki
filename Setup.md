빌드부터 첫 변환·검증까지의 최단 경로다. 별도의 설정 파일이나 데몬은 없다 — 바이너리 하나를 빌드해 실행하면 끝이다.

## 요구사항

| 항목 | 값 | 비고 |
|---|---|---|
| Go | 1.24.0 이상 | [go.mod](https://github.com/nineking424/tar2parquet/blob/main/go.mod) 기준 |
| ISA-L | 빌드 시 필요 | gzip 해제 라이브러리 ([ADR 0002](https://github.com/nineking424/tar2parquet/blob/main/docs/adr/0002-igzip-mandatory.md)). macOS `brew install isa-l`, linux는 소스 빌드 — [빌드·테스트](Developer-Build-And-Test#빌드) 참고 |
| DuckDB 설치 | 불필요 | `duckdb-go-bindings`가 플랫폼별 정적 라이브러리로 포함 |
| 검증된 플랫폼 | macOS(arm64), Linux(amd64) | 실측 기록 기준 ([성능](Operating-Performance)); go.mod에는 windows-amd64 바인딩도 있으나 실측 없음 |
| linux 실행 환경 | glibc 2.28 이상 (Rocky Linux 8.6 기준) | 배포용 바이너리의 타깃 ([ADR 0003](https://github.com/nineking424/tar2parquet/blob/main/docs/adr/0003-glibc-target-rocky8.md)) |

## 설치 (prebuilt)

빌드 없이 쓰려면 [GitHub Releases](https://github.com/nineking424/tar2parquet/releases)에서 받는다. linux-amd64 바이너리는 glibc 2.28(Rocky Linux 8.6)에서 동작하도록 빌드된다.

```bash
tar xzf tar2parquet-linux-amd64.tar.gz
./tar2parquet A.tar.gz
```

## 빌드

```bash
brew install isa-l    # macOS. linux는 Developer-Build-And-Test#빌드의 소스 빌드 절차
git clone https://github.com/nineking424/tar2parquet.git
cd tar2parquet
go build .
```

`./tar2parquet` 바이너리가 생긴다. **실행할** 시스템에는 tar·gzip·DuckDB·isa-l이 없어도 된다 — linux 빌드는 전부 정적 링크로 바이너리 안에 들어 있다(macOS 빌드는 isa-l을 동적 링크하므로 빌드한 머신에서 실행).

단, 여기서 만든 linux 바이너리는 **빌드한 배포판의 glibc를 요구한다**. 최신 배포판에서 빌드하면 Rocky 8.6 같은 구형 환경에서 뜨지 않는다. 배포용은 [릴리스 빌드](Developer-Build-And-Test#릴리스-빌드-배포용-linux-바이너리) 절차를 쓴다.

## 첫 변환

```bash
./tar2parquet A.tar.gz
```

성공하면 stderr에 `created: A.parquet` 한 줄이 찍히고 exit 0으로 끝난다. 진행률 표시는 없다 — 의도된 동작이다 ([FAQ](FAQ#진행률-표시가-없다)).

## 스모크 테스트 (실데이터 없이)

합성 아카이브 생성기 `bench/gen`으로 작은 샘플을 만들어 전체 경로를 확인한다.

```bash
go build -o gen ./bench/gen && go build -o check ./bench/check
./gen -files 3 -mb 5 sample.tar.gz     # 5MiB CSV × 3개
./tar2parquet sample.tar.gz            # → sample.parquet
./check sample.parquet                 # 행 수·집계·스키마 출력
```

`check`가 `rows=N …`과 8컬럼 스키마를 출력하면 파이프라인 전체가 정상이다. 도구 상세는 [벤치 도구](CLI-Bench-Tools) 참고.

## 병렬도 제한 (선택)

기본은 코어 수만큼 병렬화한다. 공유 장비에서 코어 점유를 제한하려면:

```bash
TAR2PARQUET_THREADS=2 ./tar2parquet A.tar.gz
```

값 선택 기준은 [성능 — 스레드 스케일링](Operating-Performance#스레드-스케일링) 참고.

## 다음 단계

- 입력 파일 전제(동일 스키마·헤더 등): [CLI-tar2parquet — 입력 전제](CLI-tar2parquet#입력-전제)
- 변환 실패 시: [트러블슈팅](Operating-Troubleshooting)
