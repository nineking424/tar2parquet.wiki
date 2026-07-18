상위 파이프라인 구조와 설계 이유는 [아키텍처](Concepts-Architecture)에 있다. 이 페이지는 코드를 처음 읽을 때 어디부터 들어가야 하는지, 어떤 것이 확장 포인트인지, 동시성이 어디서 일어나는지를 정리한다.

## 코드 맵

구현 전체가 [main.go](https://github.com/nineking424/tar2parquet/blob/main/main.go) 한 파일(~700줄)이다. 파일 내 구획 기준으로 읽는다.

| 구획 | 심볼 | 역할 |
|---|---|---|
| 진입·오케스트레이션 | `main`, `convert` | DuckDB 설정, UDF 등록, producer 기동, tmp→rename |
| Table UDF source | `csvSource`, `fillState`, `FillChunk`, `setField` | DuckDB 스레드들이 호출하는 병렬 파싱·적재 |
| CSV 파싱 | `nextLine`, `splitFields`, `bstr` | 행·필드 분리 (최소 RFC4180), zero-copy 문자열 |
| tar.gz 스트리밍 | `streamTarGZ`, `readHeaderLine`, `parseHeaderLine` | entry 순회, 헤더 분리, 스키마 전달 |
| 스키마 | `knownColumnTypes`, `inferColumns` | 고정 타입 + 샘플 추론 ([개념](Concepts-Schema-Inference)) |
| 블록 분할 | `blockWriter` | 행 경계 ~2MiB 블록 생성, 개행 보정 |
| prefetch | `prefetchReader` | 4MiB × depth 2 read-ahead goroutine |
| 보조 도구 | `bench/gen`, `bench/check`, `bench/gunzip` | 각각 독립 `main` 패키지 ([CLI](CLI-Bench-Tools)) |
| 테스트 | `main_test.go` | 변환 e2e 4케이스 ([빌드와 테스트](Developer-Build-And-Test)) |

## 인터페이스 경계: ParallelChunkTableSource

DuckDB와의 접점은 `duckdb-go`의 `ParallelChunkTableSource` 구현체 `csvSource` 하나다.

```go
func (s *csvSource) ColumnInfos() []duckdb.ColumnInfo          // 스키마 → DuckDB
func (s *csvSource) Init() duckdb.ParallelTableSourceInfo      // MaxThreads 지정
func (s *csvSource) NewLocalState() any                        // 스레드별 상태
func (s *csvSource) Cardinality() *duckdb.CardinalityInfo      // nil (미상)
func (s *csvSource) FillChunk(ls any, chunk duckdb.DataChunk) error  // 병렬 호출
```

핵심 계약:

- **`Init()`의 MaxThreads에 반드시 양수를 넣는다.** 0을 넘기면 드라이버가 DuckDB에 `max_threads=0`을 그대로 전달해 **조용히 단일 스레드 스캔**이 된다 — 오류가 아니라 성능 저하로만 나타나는 함정이다.
- **`FillChunk`는 여러 스레드에서 동시에 호출된다.** 공유 상태는 `feed.blocks` 채널 수신뿐이고, 파싱은 스레드가 소유한 블록 안에서만 일어난다. 스레드 간 공유 mutable 상태를 추가하지 않는다.
- **`chunk.SetSize(0)`이 정상 종료 신호다.** 채널이 닫히고 `fd.err`가 nil일 때만 보낸다.
- **`bstr`(unsafe zero-copy 문자열)의 반환값을 보관하지 않는다.** 원본 블록 버퍼가 재사용 대상이므로 `strconv` 인자처럼 즉시 소비하는 용도로만 쓴다.

## 확장 포인트: knownColumnTypes

새 컬럼의 타입을 고정하는 유일한 확장 포인트는 `knownColumnTypes` 맵이다.

```go
var knownColumnTypes = map[string]duckdb.Type{
    "Col": duckdb.TYPE_BIGINT,
    // ...
    "Zone": duckdb.TYPE_VARCHAR,
}
```

- 지원 타입은 `TYPE_BIGINT` / `TYPE_DOUBLE` / `TYPE_VARCHAR` 3종이다 — `setField`의 switch와 `ColumnInfos`의 `NewTypeInfo`가 이 3종만 전제한다. 다른 타입을 추가하려면 `setField`에 파싱 분기를 함께 추가해야 한다.
- 항목 추가 시 [스키마 추론](Concepts-Schema-Inference#알려진-컬럼-고정-타입) 페이지의 표를 함께 갱신한다.

## 동시성 모델

goroutine은 세 갈래다: **DuckDB 스레드들**(consumer), **스트리밍 goroutine**(producer, `convert`가 기동), **prefetch goroutine**(`prefetchReader` 내부).

### 채널 프로토콜 (feed)

| 채널 | 방향 | 계약 |
|---|---|---|
| `feed.blocks` (depth 4) | producer → consumers | 행 경계 블록. close는 producer만 한다 |
| `feed.done` | convert → producer | 닫히면 producer가 send를 포기하고 종료 (쿼리 조기 실패 시 deadlock 방지) |
| `schemaCh` (buffered 1) | producer → convert | 첫 블록 직전에 스키마 1회 전달. 오류 시 `schemaResult{err}` |

오류 전파 순서가 계약이다: **producer는 `fd.err`를 쓴 뒤에 `close(fd.blocks)` 한다.** consumer는 채널 close를 본 뒤 `fd.err`를 읽으므로, 이 순서가 깨지면 data race이자 오류 소실이다. 역방향(쿼리 실패)은 `close(fd.done)` → producer의 select가 깨어나 `errAborted`로 종료한다.

### prefetch

`prefetchReader`는 내부 goroutine이 4MiB 블록을 depth 2 채널로 미리 읽는다. `done` 채널이 닫히면 send를 포기하고 종료한다 — producer가 어떤 이유로든 반환하면 (`defer close(done)`) prefetch goroutine도 반드시 정리된다.

## 코드를 처음 읽을 때

다음 순서로 읽으면 "블록 하나가 parquet 행이 되기까지"가 빠르게 잡힌다.

1. [`main.go`](https://github.com/nineking424/tar2parquet/blob/main/main.go) 상단 주석과 `convert` — 전체 배선: DuckDB 설정 → producer 기동 → 스키마 대기 → UDF 등록 → COPY → finalize.
2. `streamTarGZ` — producer의 본체: entry 필터, 헤더 처리, `emit` 클로저의 스키마 1회 전달.
3. `blockWriter` (`readFrom`/`cut`/`endFile`/`flush`) — 행 경계 분할과 buffer 재사용. 파일 경계 개행 보정이 여기 있다.
4. `FillChunk`와 `setField` — consumer 쪽: 블록 → 행 → 필드 → DataChunk. 오류 메시지 대부분의 출처.
5. `prefetchReader` — 읽기와 해제를 겹치는 장치. NFS 실측 효과는 [성능](Operating-Performance#환경별-실측) 참고.

이 다섯을 읽고 나면 나머지(`inferColumns`, `splitFields`, `readHeaderLine`)는 호출처에서 grep으로 따라가는 것으로 충분하다.
