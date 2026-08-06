빌드·테스트·벤치 재현의 레퍼런스다. 코드 구조는 [코드 아키텍처](Developer-Architecture) 참고.

## 빌드

```bash
# 전제조건: ISA-L. macOS는 brew install isa-l, linux는 아래 소스 빌드.
go build .            # → ./tar2parquet
```

- Go 1.24.0 이상 ([go.mod](https://github.com/nineking424/tar2parquet/blob/main/go.mod)).
- **ISA-L이 빌드 전제조건이다** ([ADR 0002](https://github.com/nineking424/tar2parquet/blob/main/docs/adr/0002-igzip-mandatory.md)) — gzip 해제가 `igzip` 패키지(cgo)로 고정돼 있다. macOS는 `brew install isa-l`(동적 링크, 개발용). linux는 정적 링크(`libisal.a`)가 요건인데 데비안 `libisal-dev`는 `.so`만 제공하므로 소스 빌드한다:

```bash
# linux: isa-l v2.31.0 소스 빌드 → /usr/local (nasm·autotools 필요)
apt-get install -y nasm autoconf automake libtool
git clone --depth 1 --branch v2.31.0 https://github.com/intel/isa-l.git
(cd isa-l && ./autogen.sh && ./configure --prefix=/usr/local && make -j"$(nproc)" install)
```

- 정적 링크 확인: `ldd ./tar2parquet` 목록에 `libisal`이 없어야 한다 (linux-amd64 실측 확인, 2026-08-07).
- DuckDB는 `duckdb-go-bindings`의 플랫폼별 정적 라이브러리로 포함된다 — 시스템에 DuckDB를 설치할 필요가 없다. go.mod에 darwin(amd64/arm64)·linux(amd64/arm64)·windows(amd64) 바인딩이 있고, 실측 검증은 darwin-arm64와 linux-amd64에서 했다.
- 첫 빌드는 바인딩 모듈 다운로드 때문에 이후 빌드보다 오래 걸린다.

벤치 도구까지 한 번에:

```bash
go build -o t2p . && go build -o gen ./bench/gen \
  && go build -o check ./bench/check && go build -o gunzip ./bench/gunzip \
  && go build -o igzip ./bench/igzip
```

## 테스트

```bash
go test ./...
```

[main_test.go](https://github.com/nineking424/tar2parquet/blob/main/main_test.go)의 e2e 케이스가 tar.gz 생성 → `convert` → DuckDB로 결과 조회까지 검증하고, [igzip/reader_test.go](https://github.com/nineking424/tar2parquet/blob/main/igzip/reader_test.go)가 해제 reader 단위를 검증한다.

| 테스트 | 검증하는 것 |
|---|---|
| `TestConvert` | 정상 경로 전체: 알려진 컬럼 타입 고정(`Zone "01"` → VARCHAR 유지), 미지 컬럼 추론(`Foo`→DOUBLE, `Bar`→BIGINT), quoted 콤마 필드, 빈 값 → NULL, 개행 없이 끝나는 파일의 행 보존, 비 CSV entry 무시 |
| `TestConvertNoCSV` | CSV 없는 아카이브 → 오류, 출력·tmp 미생성 |
| `TestConvertCorruptInput` | gzip이 아닌 입력 → 오류 |
| `TestConvertMalformedRow` | 필드 수 불일치 행 → 오류([REQUIREMENTS §11](https://github.com/nineking424/tar2parquet/blob/main/REQUIREMENTS.md)), tmp 정리 확인 |
| `igzip` 패키지 6종 | 해제 reader 단위: round-trip(4MiB 출력 버퍼 초과), multistream, 비-gzip 헤더 오류, 빈 입력, truncation, Close 후 Read |

새 케이스는 `writeTarGZ` 헬퍼로 인메모리 tar.gz를 만들어 추가한다 — 픽스처 파일을 커밋하지 않는 관례다. 동작 변경 PR은 해당 표의 케이스가 계속 통과하는지와, 새 동작을 커버하는 케이스 추가 여부를 함께 본다.

## 벤치 재현

표준 샘플 성능 측정의 전체 루틴은 [벤치 도구 — 함께 쓰기](CLI-Bench-Tools#함께-쓰기-측정-루틴), k8s 절차는 [k8s 벤치마크](Operating-K8s-Benchmark) 참고. 측정 결과를 [PERFORMANCE.md](https://github.com/nineking424/tar2parquet/blob/main/PERFORMANCE.md)와 비교할 때는 커밋 해시와 샘플 규격(119 × 50MiB)을 맞춘다.

## 문서 동기화 체크리스트

코드 변경이 다음을 건드리면 위키의 해당 페이지를 같이 갱신한다.

| 바뀐 것 | 갱신할 페이지 |
|---|---|
| `knownColumnTypes` 항목 | [스키마 추론](Concepts-Schema-Inference#알려진-컬럼-고정-타입) |
| 오류 메시지 문자열 | [트러블슈팅](Operating-Troubleshooting) — 증상 헤딩이 메시지 기반이다 |
| 상수(`prefetchBlockSize` 등)·채널 depth | [아키텍처](Concepts-Architecture), [코드 아키텍처](Developer-Architecture) |
| `TAR2PARQUET_THREADS` 의미 | [CLI-tar2parquet](CLI-tar2parquet#환경-변수), [성능](Operating-Performance#스레드-스케일링) |
| 성능 재측정 | [성능](Operating-Performance) — 수치 전면 교체 |
| 해제 라이브러리·빌드 의존성 | [Setup](Setup#요구사항), 이 페이지(빌드), [아키텍처](Concepts-Architecture), [벤치 도구](CLI-Bench-Tools) |
