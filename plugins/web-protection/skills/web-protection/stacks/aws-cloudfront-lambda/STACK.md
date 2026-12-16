# AWS CloudFront + Lambda (`aws-cloudfront-lambda`)

- **상태: 검증됨** — 2026-11-25 ~ 12-02, pnu_api_mcp(https://github.com/reddol18/pnu_api_mcp, 기준 커밋 `9e240fb`)에서 L1~L10 전부 운영. L5 앞단 거절 집계(이슈 #17)는 2026-12 추가·운영.
- 구성: 앞단 CloudFront(+ CloudFront Functions, viewer-request) / 실행 Lambda(nodejs24.x, 함수 URL `AWS_IAM` + OAC, Lambda Web Adapter로 Next.js standalone) / 로그 CloudWatch Logs + Logs Insights / IaC CloudFormation(본 스택 ap-northeast-2 + 접근 로그·경보 스택 us-east-1) / 알림 SNS 메일.
- 실제 파일: `files/` (원본 저장소 경로는 각 절에). 템플릿 전체는 원본 저장소 `infra/template.yaml`.
- 배포 스크립트 패턴: 원본 `infra/deploy.mjs` — CloudFront Function·작은 Lambda 코드를 템플릿 자리표시(`__GUARD_FUNCTION_CODE__` 등)에 끼워 넣고 크기 상한을 검사, `--param Key=Value` 허용 목록, 본 스택 배포 뒤 us-east-1 스택을 이어서 배포.

## L1 요청 로그 — `files/access-log.cjs` (원본 `infra/access-log.cjs`)
- `node --require ./access-log.cjs server.js`로 미리 불러 `http.Server.prototype.emit`을 감싼다(앱 코드 무수정). 요청마다 `{"log":"access","m","p","s","ms","ip","ua"}` 한 줄을 stdout → CloudWatch Logs.
- IP: `CloudFront-Viewer-Address`(값 `ip:port`) → 없으면 `X-Forwarded-For` 첫 값. 원본 요청 정책 `Managed-AllViewerExceptHostHeader`로 헤더가 넘어온다.
- 처리 시간: `res.end` 호출 시점(‘finish’ 이벤트는 Lambda 동결 해제 뒤에 와서 부푼다). 로그 `ms` ≈ REPORT Duration 확인.
- 경로 200자·UA 120자로 자름, 쿼리 문자열 없음. 보관 7일(`AWS::Logs::LogGroup` `RetentionInDays`).
- CI 시험: 빌드 산출물을 띄워 `CloudFront-Viewer-Address`를 준 요청 → 로그 줄·IP 확인, 쿼리 문자열이 안 남는지 grep.

## L2 통계 질의 (Logs Insights, 로그 그룹 `/aws/lambda/<fn>`, $0.0076/GB 서울)
- 경로·코드별: `filter log="access" | stats count(*) as n, avg(ms) as avgMs by p, s | sort n desc | limit 30`
- IP별: `filter log="access" | stats count(*) as n, sum(s>=400) as err by ip | sort n desc | limit 20`
- 시간대별: `filter log="access" | stats count(*) as n by bin(1h)`
- 15분 창 최대치(차단 기준과 비교): `... | stats count(*) as n, sum(s>=400) as err by ip, bin(15m) | sort n desc | limit 5`
- 사이트 전체 요청·4xx·5xx 비율: CloudFront 기본 지표(us-east-1, `AWS/CloudFront`, 차원 `DistributionId`·`Region=Global`) `Requests`·`4xxErrorRate`·`5xxErrorRate`.

## L3 가장자리 허용 목록 — `files/guard.js` (원본 `apps/web/cloudfront/guard.js`)
- CloudFront Function(`cloudfront-js-2.0`, viewer-request)을 **기본 동작(페이지·API)에만** 연결. 정적 파일(`/_next/static/*`)·타일·안내 페이지는 다른 동작이라 대상 밖.
- 순서: 차단 IP 403 → GET·HEAD 외 405 → `/robots.txt` 직접 응답 → `ALLOWED` 밖 경로 404 → 크롤러 규칙.
- 함수가 만든 응답에 `cache-control: no-store`. 응답 본문 가능(`body: {encoding:'text', data}`).
- 단, 동작의 `AllowedMethods`가 GET·HEAD·OPTIONS라 POST는 함수 전에 CloudFront가 403 → 사용자 지정 오류 응답으로 안내 페이지 503(접근 로그 `Error`/`InvalidRequestMethod`).
- 테스트: `files/guard-function.test.ts` — 파일을 그대로 읽어 `new Function`으로 handler를 꺼낸다(모듈 문법 없는 런타임).

## L4 크롤러 정책 — 같은 `guard.js`
- `CRAWLER_TOKENS`(robots.txt용) + `MAJOR_CRAWLER`(실제 UA) 두 목록을 함께 고친다. 주요 크롤러는 `/`만, 목록 밖 자칭 크롤러(`SELF_DECLARED_BOT`)는 403.
- 실제 방문으로 확인된 UA: bingbot(`compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm`), Googlebot, GPTBot, ClaudeBot. Yeti·Daumoa는 2026-12 기준 방문 없음(미확인).
- 런타임의 ES 문법 지원을 확신할 수 없어 화살표 함수 등을 쓰지 않았다(포매터가 바꾸면 되돌린다).

## L5 의심 IP 자동 차단 — `files/guard-updater.cjs` (원본 `apps/web/cloudfront/guard-updater.cjs`), `files/exempt-ips.mjs`
- EventBridge `rate(10 minutes)` → Lambda(128MB, 예약 동시 실행 1)가 Logs Insights로 IP별 요청·오류 수(창 15분)를 세고, 기준을 넘은 IP를 문지기 코드의 `var BLOCKED = {...};` **한 줄**에 넣어 `GetFunction(DEVELOPMENT)` → `UpdateFunction(IfMatch)` → `PublishFunction`.
- 기준값 파라미터(`GuardMaxRequests`·`GuardMaxErrors`)는 **기본값 없음** — 첫 배포 때 `--param`으로만, 이후 `cloudformation deploy`가 기존 값 유지. `GuardDryRun` 기본 `true`.
- 상한: 목록 120개, CloudFront Function 코드 10KB(넘으면 0.8배씩 줄임). 인라인 Lambda(`ZipFile`)는 CloudFormation 문서 원문 "This zip file cannot exceed 4MB."(https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-lambda-function-code.html, 2026-12 확인). 주석 줄은 빼고 끼워 넣는다.
- IAM: `logs:StartQuery`(로그 그룹), `logs:GetQueryResults`(`*`), `cloudfront:Describe/Get/Update/PublishFunction`(문지기 ARN).
- 잘못 막혔을 때: `aws cloudfront get-function --name <guard> --stage DEVELOPMENT <파일>` → BLOCKED 줄에서 IP 삭제 → `describe-function`의 ETag로 `update-function --if-match` → 새 ETag로 `publish-function`. 또는 24시간 대기, 또는 문지기 재배포(목록 비움).
- 결과 로그 `{"guard":"checked|dry-run|published",...}`. 운영 기록: 1주일 938회 실행, 오탐 0 → 실제 차단 전환.

### 앞단 거절도 센다 (https://github.com/reddol18/pnu_api_mcp/issues/17)
- 앱 로그만 세면 문지기 404·메서드 거절만 반복하는 스캐너가 안 잡힌다 → 같은 Lambda가 **두 로그를 모두** 센다: (1) 앱 요청 로그(요청·오류 수), (2) CloudFront 접근 로그(L8, **us-east-1**)의 앞단 거절 = 문지기가 200이 아닌 응답으로 끝낸 요청(`x-edge-result-type=FunctionGeneratedResponse` and `sc-status!=200`) + 허용 안 된 메서드 거절(`x-edge-detailed-result-type=InvalidRequestMethod`). 문지기가 직접 주는 `robots.txt`(200)는 안 센다.
- 파라미터(원본 `infra/template.yaml`): `GuardMaxEdgeRejects`(기준, 기본값 없음 — `--param`으로만), `GuardEdgeDryRun`(기본 `true`, 환경변수 `EDGE_DRY_RUN`) — **앞단 기준만 따로 기록만** 할 수 있다(앱 로그 기준은 `GuardDryRun`). `GuardExemptIps`(쉼표 구분, `NoEcho`, 환경변수 `EXEMPT_IPS`) — 개발자 IP는 **두 기준 모두에서** 빠진다.
- IAM: us-east-1 접근 로그 그룹에 `logs:StartQuery` 추가. 질의마다 리전을 지정해 Logs 클라이언트를 만든다(앱 로그는 본 리전, 접근 로그는 us-east-1).
- 예외 IP 하나씩 더하고 빼기 — `files/exempt-ips.mjs`(원본 `infra/exempt-ips.mjs`, 시험 `exempt-ips.test.mjs`): `node infra/deploy.mjs <zip> --exempt-ip add:<IP>` / `--exempt-ip remove:<IP>`(여러 번). `NoEcho` 파라미터는 스택에서 값을 읽을 수 없어서 **차단 갱신 Lambda의 환경변수 `EXEMPT_IPS`**(`aws lambda get-function-configuration --query Environment.Variables.EXEMPT_IPS`)를 읽어 합친 뒤 파라미터로 넘긴다. 콘솔·오류 메시지에는 IP를 찍지 않고 개수만. 목록 전체를 바꾸는 `--param GuardExemptIps=`와 함께 주면 멈춘다.
- 비용: us-east-1 Logs Insights $0.005/GB(Price List API). 15분 창 질의 한 번이 약 2KB 스캔 → 10분마다 돌려도 월 수 센트 미만.
- 운영 기록: 앞단 기준을 기록만(dry-run)으로 켜서 결과 로그의 `"edge"` 필드로 오탐이 없음을 본 뒤 실제 차단으로 바꿨다. 첫 기준에서는 스캐너가 한 번에 보내는 거절 수가 매번 달라(9건, 7건, 9건) **기준 바로 아래로 빠져나갔다**. 기준을 조금 낮춘 뒤 3일 동안 스캐너 2개가 자동 차단됐고(24시간 뒤 자동 해제 확인), 오탐 0. 차단 뒤 같은 IP가 다시 오지 않아 **403 응답 자체는 아직 관찰하지 못했다**.
- 기준 잡는 법: **관찰한 스캐너 폭주(15분 창 거절 수)의 최솟값보다 낮게, 정상 접속의 최댓값(지난 2주)보다 높게.** 정상 최댓값은 L8 질의로 IP·15분 창별 거절 수를 세어 본다(개발자 IP는 빼고).

## L6 비용 상한 (원본 `infra/template.yaml`의 `Function`·`UsageAlarm`·`KillSwitch*`·`Budget`)
- Lambda `ReservedConcurrentExecutions`(예: 100) — 넘는 요청은 즉시 429, 최악의 시간당 비용이 묶인다. 다음 배포가 이 값으로 되돌린다(= 되살리기).
- 차단 스위치: CloudWatch 경보(5분 `Duration` 합 × 메모리 → GB-초 수식) → SNS `…-kill-switch` → Lambda가 `PutFunctionConcurrency 0` + 메일. 시험: `set-alarm-state ALARM` → 4초 만에 0 확인 → `put-function-concurrency 100`으로 복구.
- 예산 `AWS::Budgets::Budget` 월 $1, ACTUAL·FORECASTED 메일(몇 시간 지연 → 짧은 급증은 차단 스위치가 맡음).

## L7 장애 안내 페이지 — `files/maintenance.html` (원본 `infra/maintenance.html`)
- **사용자 지정 오류 응답은 429를 지원하지 않는다**(지원: 400·403·404·405·414·416·500·501·502·503·504). **오리진 장애 조치는 429를 지원**(400·403·404·416·429·500·502·503·504) — CloudFront 개발자 가이드.
- 그래서: 기본 동작 원본을 오리진 그룹(Lambda → 안내용 S3, 조건 429·502·503·504)으로, S3에 없는 경로의 403을 사용자 지정 오류 응답으로 `/maintenance.html`(503, 오류 캐시 5초). 앱은 403을 내지 않아야 한다.
- 문지기 함수가 만든 403은 사용자 지정 오류 응답으로 바뀌지 않고 403 그대로 나간다(확인됨).

## L8 가장자리 접근 로그 — `files/cf-logs.yaml` (원본 `infra/cf-logs.yaml`, 스택 `<name>-cf-logs`)
- 표준 로그 v2 → CloudWatch Logs. **전달 설정은 us-east-1에서만** → 본 스택과 따로 us-east-1 스택(`AWS::Logs::DeliverySource` `LogType: ACCESS_LOGS` + `DeliveryDestination` `OutputFormat: json` + `Delivery` `RecordFields`). 로그 그룹도 us-east-1에 둠(다른 리전 CloudWatch 대상은 미확인). 로그 그룹 리소스 정책은 자동 생성됐다.
- 필드: date, time, x-edge-location, c-ip, c-country, cs-method, cs-uri-stem, sc-status, sc-bytes, cs(User-Agent)(URL 인코딩됨), x-edge-result-type, x-edge-response-result-type, x-edge-detailed-result-type, time-taken, cache-behavior-path-pattern. **cs-uri-query·cs(Referer)·cs(Cookie)·x-forwarded-for 제외.**
- **문지기 함수가 직접 끝낸 요청도 남는다**: `x-edge-result-type = FunctionGeneratedResponse`(문서에 없어 시험으로 확인). 켠 지 1분 안에 들어왔다(문서는 최대 수 시간).
- 가격(Price List API, us-east-1): CloudFront vended logs 수집 $0.50/GB(요청당 750바이트 무료 — 가격 페이지), 저장 $0.03/GB-월, Insights $0.005/GB. 한 줄 약 400바이트 → 사실상 $0.
- 질의(값이 모두 문자열, 필드명 백틱): 결과 유형별 ``stats count(*) by `x-edge-result-type`, `sc-status` ``, 거절된 요청 ``filter `x-edge-result-type`="FunctionGeneratedResponse" and `sc-status`!="200" | stats count(*) by `cs-uri-stem`, `sc-status` ``, IP별 ``stats count(*) as n, sum(`sc-status` like /^[45]/) as err by `c-ip` ``(`>= 400` 합계는 빈 값), 5xx 원인 ``filter `sc-status` >= 500 | stats count(*) by `x-edge-detailed-result-type`, `cs-uri-stem` ``.

## L9 5xx 경보 — 같은 `cf-logs.yaml`
- 지표 필터 `{ $.sc-status = "5*" && $.x-edge-detailed-result-type != "InvalidRequestMethod" }`(하이픈 키 그대로 됨, `aws logs test-metric-filter`로 확인) → 사용자 지정 지표 → 경보(5분 합 ≥ `Alert5xxThreshold` 기본 5, `TreatMissingData: notBreaching`, ALARM·OK 모두 알림).
- 메서드 거절을 빼는 이유: L3의 POST 거절(CloudFront 403, `Error`/`InvalidRequestMethod`)은 사용자 지정 오류 응답이 안내 페이지 503으로 바꾸므로 `"5*"`만 쓰면 장애로 센다(스캐너 POST 9건에 경보 두 번, https://github.com/reddol18/pnu_api_mcp/issues/16). `test-metric-filter`로 메서드 거절 503은 제외, 502 `OriginConnectError`·일반 503은 세어지는 것을 확인했다.
- **메일 전용 SNS 주제를 따로**(차단 스위치 주제를 쓰면 서비스가 멈춘다). 메일 주소는 `NoEcho` 파라미터, 배포 스크립트가 환경변수로 넘김.
- 가격: 경보 $0.10/월, 사용자 지정 지표 $0.30/월 — 계정 상시 무료(경보 10·지표 10) 안이면 $0.
- 시험: 구독 확인 → `aws cloudwatch set-alarm-state --region us-east-1 --alarm-name <n> --state-value ALARM --state-reason 시험` → 경보 메일, 약 1분 뒤 OK 복구 메일.

## L10 외부 가동 확인 (UptimeRobot 무료, 5분, `HEAD /`)
- UA `Mozilla/5.0+(compatible; UptimeRobot/2.0; http://www.uptimerobot.com/)`가 `SELF_DECLARED_BOT`에 걸려 403 → `guard.js`의 `UPTIME_MONITOR`로 `/`만 통과. 등록 직후 접근 로그로 실제 UA·응답 확인.

## 가격 확인 방법
- `aws pricing get-products --region us-east-1 --service-code <AmazonCloudWatch|AmazonCloudFront|AWSLambda> --filters Type=TERM_MATCH,Field=location,Value="<리전 이름>"` → `usagetype`으로 거른다(무료).
- Cost Explorer(`aws ce`)는 호출마다 $0.01 — 쓰지 않는다.

## 함정 (이 스택)
- CloudFront 로그 전달·ACM 인증서·CloudFront 기본 지표는 **us-east-1**. 본 스택 리전과 다르면 스택을 나눈다.
- 함수 URL을 CloudFront OAC로 잠글 때 `lambda:InvokeFunctionUrl`과 `lambda:InvokeFunction` 두 권한이 모두 필요(2025-10~).
- Lambda REPORT의 Billed Duration에 Init Duration이 들어간다(콜드 스타트도 과금).
- Windows PowerShell 5.1: 네이티브 exe 인자의 `"`가 사라진다(Logs Insights 질의는 `-replace '"','\"'`), AWS CLI가 템플릿을 CP949로 읽는다(`AWS_CLI_FILE_ENCODING=UTF-8`), `aws.exe` 출력 cp949 오류(`PYTHONUTF8=1`), `Set-Content -Encoding utf8`이 BOM을 붙인다(템플릿·커밋 메시지는 BOM 없는 UTF-8로).
- KMS 고객 관리형 키는 월 $1(시간 단위). 삭제 예약 중에는 과금 없음, 취소하면 소급 과금.
- 로그 기반 `aws logs tail`은 몇 초 늦다 — 결과 줄이 안 보이면 한 번 더 본다.
- 동작의 `AllowedMethods`가 GET·HEAD·OPTIONS면 POST는 CloudFront가 403(`x-edge-result-type=Error`, `x-edge-detailed-result-type=InvalidRequestMethod`)으로 거절하고, 그 403을 사용자 지정 오류 응답이 안내 페이지 503으로 바꾼다 → 5xx 지표 필터가 장애로 센다. L9 필터로 뺀다.
- 인라인 Lambda(`ZipFile`) 상한을 기억으로 "4096바이트"라고 적었는데 틀렸다(문서는 4MB). 상한도 공식 문서로 확인하고 원문·URL을 적는다.
