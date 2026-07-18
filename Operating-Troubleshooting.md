증상 → 원인 → 진단 → 조치 매트릭스. 오류 메시지는 [main.go](https://github.com/nineking424/tar2parquet/blob/main/main.go)가 stderr로 출력하는 문자열 그대로다. 진단 명령 중 아카이브를 해제하는 것들은 6GB급 기준 수십 초가 걸린다 ([해제 단독 실측](Operating-Performance#병목-판정)).

## 필드 수 불일치로 실패한다 (row has N fields)

**원인.** `csv parse: row has N fields, want M` — 어떤 행의 필드 수가 첫 CSV 헤더에서 확정한 컬럼 수와 다르다. 파일 간 스키마 불일치이거나 불량 행이다.

**진단.**

```bash
tar -xzOf A.tar.gz | awk -F, '{print NF}' | sort -n | uniq -c
```

필드 수 분포가 나온다. 한 종류면 정상(오류의 원인은 quoted 콤마 해석 차이 쪽), 여러 종류면 소수 쪽이 불량 행/파일이다. quoted 콤마가 있는 데이터는 정상 행도 다른 NF로 집계되니 감안하고 읽는다.

**조치.** 오류 메시지 끝의 `(row: …)` 스니펫(첫 100자)으로 불량 행을 특정하고, 입력 아카이브를 생성하는 쪽에서 스키마를 통일한다. tar2parquet 쪽에서 우회할 방법은 없다 — 의도된 실패다.

**확인.** 재실행이 `created: A.parquet`으로 끝나고, [check](CLI-Bench-Tools#check--변환-결과-검증)의 행 수가 원본 기대값과 일치한다.

## unterminated quoted field로 실패한다

**원인.** quoted field가 행 안에서 닫히지 않았다 — 대부분 quoted field 안에 개행이 들어간 데이터다. 행 경계 블록 분할 전제상 미지원이다 ([아키텍처 — 의도적으로 하지 않은 것](Concepts-Architecture#의도적으로-하지-않은-것)).

**진단.**

```bash
tar -xzOf A.tar.gz | awk -F'"' 'NF % 2 == 0 {c++} END {print c+0}'
```

quote 수가 홀수인 행의 개수가 나온다. 0이면 정상, 1 이상이면 quoted 개행 또는 불량 quote가 있다.

**조치.** 입력 생성 쪽에서 필드 내 개행을 제거하거나 다른 문자로 치환한다. tar2parquet에 이를 허용하는 옵션은 없다.

**확인.** 위 진단 명령이 0을 출력하고 재실행이 성공한다.

## no csv file in archive로 실패한다

**원인.** 아카이브 안에 "regular file이면서 이름이 소문자 `.csv`로 끝나는" entry가 하나도 없다. `.CSV`(대문자)나 디렉토리 안 파일명 오타가 흔한 원인이다.

**진단.**

```bash
tar -tzf A.tar.gz | head -20
```

entry 목록에서 `.csv`(소문자) 확장자가 보이는지 확인한다.

**조치.** 아카이브 생성 쪽에서 확장자를 소문자 `.csv`로 맞춘다. 대소문자 무시 매칭은 지원하지 않는다.

**확인.** `tar -tzf` 목록에 `.csv` entry가 보이고 재실행이 성공한다.

## gzip 또는 tar 오류로 실패한다

**원인.** `stream: gzip: …` 또는 `stream: tar: …` — 아카이브가 손상됐거나 잘렸다. 전송 중 절단이 가장 흔하다.

**진단.**

```bash
gzip -t A.tar.gz && echo OK
```

`OK`가 나오면 gzip 계층은 무결 — tar 계층 손상이거나 이미 해결된 일시 오류다. 오류가 나오면 파일 자체가 손상이다.

**조치.** 아카이브를 재전송하거나 재생성한다. 최근 전송 이력이 없는데 손상이 반복되면 저장소(NFS 등) 무결성을 의심한다.

**확인.** `gzip -t`가 exit 0이고 재실행이 성공한다.

## column X strconv 파싱 오류로 실패한다

**원인.** `column X: strconv.ParseInt: parsing …` — 확정된 컬럼 타입으로 파싱할 수 없는 값이 나왔다. 두 갈래다: (a) 미지 컬럼이 첫 블록 1,024행 샘플로 BIGINT 확정된 뒤 뒤쪽 행에 실수·문자열 등장, (b) 알려진 컬럼(Col 등)에 규격 밖 값. 배경은 [스키마 추론 — 타입 추론 절차](Concepts-Schema-Inference#타입-추론-절차-미지-컬럼).

**진단.**

```bash
tar -xzOf A.tar.gz | awk -F, -v c=3 'NR>1 && $c != "" && $c !~ /^-?[0-9]+$/ {print NR": "$0; exit}'
```

`c=`에 오류 메시지의 컬럼 위치(1-base)를 넣으면 정수가 아닌 첫 값의 행을 출력한다. quoted 콤마가 있는 데이터에서는 필드 위치가 밀릴 수 있다.

**조치.** 그 컬럼의 올바른 타입을 [knownColumnTypes에 추가](Developer-Architecture#확장-포인트-knowncolumntypes)해 고정하거나, 입력 데이터를 수정한다.

**확인.** 재실행 성공 후 [check](CLI-Bench-Tools#check--변환-결과-검증)의 스키마 출력에서 해당 컬럼이 의도한 타입으로 나온다.

## 변환이 예상보다 느리다

**원인.** 병렬화가 안 되고 있거나(`TAR2PARQUET_THREADS` 잔존, 코어 부족), 이미 장비의 gzip 해제 한계에 도달했다.

**진단.**

```bash
time ./tar2parquet A.tar.gz
```

`user/real` 비율을 본다. ≈1이면 병렬화가 안 되는 것(환경 변수·코어 할당 문제), 2 이상인데 느리면 자원 한계 쪽이다.

**조치.** ≈1이면 `TAR2PARQUET_THREADS` 설정을 제거하고 코어 할당을 확인한다. 병렬인데 느리면 [성능 — 병목 판정 규칙](Operating-Performance#병목-판정)으로 producer 병목인지 코어 수 병목인지 가른다 — 전자면 코어 추가는 무효다.

**확인.** `user/real`이 2 이상으로 오르고, wall이 [스레드 스케일링 실측](Operating-Performance#스레드-스케일링) 수준으로 돌아온다.

## k8s에서 OOMKilled로 죽는다

**원인.** 컨테이너 memory limit이 부족하다. 도구 자체의 peak RSS는 최대 422MB 실측(10스레드, [성능 — 메모리](Operating-Performance#메모리))이므로, 그 이하 limit이거나 같은 컨테이너의 다른 프로세스(빌드 등)가 합산된 경우다.

**진단.**

```bash
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'
```

`OOMKilled`가 나오면 확정이다.

**조치.** limit을 실측 RSS(422MB) 대비 여유 있게 올리거나 — [벤치 Job은 3Gi/6Gi를 쓴다](Operating-K8s-Benchmark#리소스-설정-근거) — `TAR2PARQUET_THREADS`를 낮춰 RSS를 줄인다(1스레드 155MB 실측).

**확인.** 재실행한 Job이 Completed로 끝나고 위 jsonpath가 빈 값을 돌려준다.

## 출력 디렉토리에 .parquet.tmp가 남아 있다

**원인.** 이전 실행이 정리 없이 죽었다(SIGKILL·OOM·노드 다운). 정상 오류 경로는 `.tmp`를 항상 삭제하므로, 남아 있다는 것 자체가 비정상 종료의 흔적이다.

**진단.**

```bash
ls -l A.parquet*
```

`.tmp`의 mtime으로 어느 실행의 잔재인지 확인한다. `A.parquet`이 함께 있다면 그것은 이전 성공 실행의 완전한 결과물이다 — 부분 출력이 아니다.

**조치.** `.tmp`를 지우고 재실행한다. 변환은 idempotent라 그걸로 충분하다.

**확인.** 재실행 후 `A.parquet`만 남고 `.tmp`가 없다.

## 알려진 한계

- 아카이브 해제형 진단 명령(`tar -xzOf …`)은 표준 구성(아카이브에 CSV만 존재, [REQUIREMENTS §1](https://github.com/nineking424/tar2parquet/blob/main/REQUIREMENTS.md)) 가정이다 — 다른 파일이 섞여 있으면 그 바이트도 파이프에 포함돼 집계가 오염된다.
- NF 분포·컬럼 값 진단은 quoted 콤마를 필드 구분자로 세므로, quoted 데이터가 많은 입력에서는 보조 신호로만 쓴다.
- 변환 성공이 곧 정합은 아니다 — 조용히 지나가는 전제 위반 2종은 [스키마 추론 — 전제 위반](Concepts-Schema-Inference#전제-위반-시-동작) 참고.
