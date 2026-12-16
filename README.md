# web-protection — 공개 사이트 보호 스킬

공개 웹사이트·API를 운영 단계로 올릴 때 보호 장치를 **층별로 하나씩** 설치하고 점검하는
[Claude Code](https://code.claude.com) 스킬이다.

스킬은 둘로 나뉜다.

1. **무엇을 어떤 순서로 막는가(층 10개)** — 이 부분은 스택과 상관없다.
   요청 로그에서 시작해 외부 가동 확인으로 끝나고, 층마다 목표·완료 조건·정할 것이 있다.
2. **어떻게 막는가(스택별 구현)** — `stacks/<id>/STACK.md`에 스택마다 따로 적는다.
   지금은 **AWS CloudFront + Lambda** 하나가 실제 운영으로 검증되어 있다.

Claude가 **가격을 기억으로 말하지 않고**(가격 API·공식 가격 페이지로 확인), 리소스를 만들거나 바꾸기 전에는
무엇이 생기는지와 비용을 보여 주고 승인을 받도록 되어 있다. 배포는 사용자가 지시할 때만 한다.

> ## ⚠️ 한계 — 검증된 스택은 하나다
>
> 이 스킬은 [pnu_api_mcp](https://github.com/reddol18/pnu_api_mcp)(Next.js를 Lambda에 올리고 CloudFront로 서비스하는 소규모 공개 사이트)에
> 2026년 11~12월 동안 10개 층을 모두 적용·운영한 경험을 일반화했다.
>
> - **검증됨:** `aws-cloudfront-lambda` — 월 예산 $1 수준의 개인 사이트 규모.
> - **아직 없음:** Cloudflare, Vercel, 컨테이너·VM 등 다른 스택. 이런 스택에서는 스킬이
>   `stacks/_template/STACK.md`를 복사해 **공식 문서를 읽으며** 새 스택 파일을 채우게 되어 있다.
>   확인 못 한 항목은 `미확인`으로 남고, 실제로 동작을 확인해야 지워진다.
> - 자동 IP 차단(L5)은 AWS WAF 없이 CloudFront Function 코드에 차단 목록을 끼워 넣는 **저비용 우회 방식**이다.
>   트래픽이 큰 실전 서비스라면 WAF나 Cloudflare 같은 관리형 방어를 먼저 검토한다.

## 층

| 층 | 내용 | 완료 조건(요약) |
|---|---|---|
| L1 요청 로그 | 요청마다 메서드·경로·상태·처리 시간·IP·UA 한 줄 | 쿼리 문자열 없음, 실제 방문자 IP, 처리 시간이 실제와 맞음 |
| L2 통계 질의 | 경로·코드별, IP별(오류 포함), 시간대별 | 세 질의가 실제로 결과를 낸다 |
| L3 가장자리 허용 목록 | 앱이 받는 경로·메서드만 통과, 나머지는 앞단에서 404·405 | `/.env`, `/wp-login.php`가 앱 로그에 안 남는다 |
| L4 크롤러 정책 | `robots.txt`를 앞단에서 주고, 지키지 않는 크롤러는 UA로 차단 | 주요 크롤러는 페이지만, API는 어떤 크롤러도 금지 |
| L5 의심 IP 자동 차단 | 주기적으로 로그를 세어 기준을 넘은 IP를 기한부 차단 | dry-run 며칠 → 오탐 0 확인 → 실제 차단 |
| L6 비용 상한 | 동시 실행 상한, 짧은 주기 사용량 경보 → 자동 멈춤, 월 예산 | 경보를 일부러 울려 멈춤·복구 확인 |
| L7 장애 안내 페이지 | 상한·장애 때 원시 오류 대신 안내 페이지 | 멈췄다 되살려 확인 |
| L8 가장자리 접근 로그 | 앞단에서 끝난 요청까지 기록 | 거절·직접 응답이 실제로 남는지 시험 |
| L9 5xx 경보 | 짧은 창에 5xx가 기준 이상이면 메일 | 경보·복구 메일 두 통 |
| L10 외부 가동 확인 | 바깥 서비스가 메인 페이지를 주기 확인 | 모니터 "Up", 모니터 UA가 L4에 걸리면 그 UA만 예외 |

진행 방식: 스택 감지 → 현황표 → **층 하나씩**(이슈 → 구현 → 검증 → 이슈 닫기) → 프로젝트 문서에 운영 절차 기록.

## 쓰는 예

Claude Code 세션에서 이렇게 말을 걸면 된다.

```
이 사이트 보호 장치 현황부터 봐 줘
```

```
이상한 경로로 들어오는 스캐너를 막고 싶어
```

```
5xx 나면 메일 오게 해 줘
```

슬래시 명령으로 직접 부를 수도 있다. 플러그인으로 설치했으면 `/web-protection:web-protection`,
수동으로 복사했으면 `/web-protection`이다.

## 설치

### 방법 1 — 플러그인 마켓플레이스

Claude Code 세션 안에서:

```
/plugin marketplace add reddol18/web-protection-skill
/plugin install web-protection@web-protection-skill
```

셸에서 할 때:

```bash
claude plugin marketplace add reddol18/web-protection-skill
claude plugin install web-protection@web-protection-skill
```

설치한 뒤 새 세션을 열거나 `/reload-plugins`를 실행하면 스킬이 올라온다.

### 방법 2 — 스킬 폴더만 복사 (수동)

이 저장소의 `plugins/web-protection/skills/web-protection/` 폴더 **하나만** 복사하면 된다.
폴더 이름은 `web-protection`으로 둔다. 새 스택을 직접 추가해 가며 쓸 생각이면 이 방법이 편하다
(플러그인으로 설치한 폴더는 업데이트 때 덮어써진다).

**개인용** (모든 프로젝트에서 쓴다)

```bash
# macOS / Linux
git clone https://github.com/reddol18/web-protection-skill.git
mkdir -p ~/.claude/skills
cp -r web-protection-skill/plugins/web-protection/skills/web-protection ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
git clone https://github.com/reddol18/web-protection-skill.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse web-protection-skill\plugins\web-protection\skills\web-protection "$env:USERPROFILE\.claude\skills\"
```

복사한 뒤 위치는 `~/.claude/skills/web-protection/SKILL.md`
(Windows: `%USERPROFILE%\.claude\skills\web-protection\SKILL.md`)가 된다.

**프로젝트용** (그 저장소에서만 쓴다, 커밋하면 팀이 함께 쓴다)

```bash
# macOS / Linux — <프로젝트> 는 사이트 저장소 루트
mkdir -p <프로젝트>/.claude/skills
cp -r web-protection-skill/plugins/web-protection/skills/web-protection <프로젝트>/.claude/skills/
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "<프로젝트>\.claude\skills" | Out-Null
Copy-Item -Recurse web-protection-skill\plugins\web-protection\skills\web-protection "<프로젝트>\.claude\skills\"
```

## 포함 파일

```
.claude-plugin/marketplace.json            마켓플레이스 목록 (플러그인 하나)
plugins/web-protection/
├── .claude-plugin/plugin.json             플러그인 정보
└── skills/web-protection/                 ← 수동 설치 때 이 폴더만 복사
    ├── SKILL.md                           층 10개·진행 절차·스택 목록·새 스택 추가 방법
    ├── common/
    │   ├── principles.md                  이슈 먼저, 가격 확인·승인, 개인정보, 기준값 비공개, 검증 방법
    │   └── pitfalls.md                    스택과 무관하게 실제로 겪은 함정
    └── stacks/
        ├── _template/STACK.md             새 스택을 추가할 때 복사하는 빈 틀
        └── aws-cloudfront-lambda/
            ├── STACK.md                   층마다 AWS 구현·실측값·질의·가격·함정
            └── files/                     실제로 운영한 코드의 복사본
```

`stacks/aws-cloudfront-lambda/files/`의 파일:

| 파일 | 층 | 내용 |
|---|---|---|
| `access-log.cjs` | L1 | `node --require`로 미리 불러 앱 코드 수정 없이 요청마다 JSON 한 줄을 남긴다 |
| `guard.js` | L3·L4·L5·L10 | CloudFront Function(viewer-request). 허용 경로·메서드, `robots.txt`, 크롤러 규칙, 차단 IP 목록 |
| `guard-updater.cjs` | L5 | 10분마다 Logs Insights로 IP별 요청·오류를 세어 `guard.js`의 차단 목록을 갱신·게시하는 Lambda |
| `cf-logs.yaml` | L8·L9 | us-east-1 CloudFormation: CloudFront 표준 로그 v2 → CloudWatch Logs, 5xx 지표 필터·경보·메일 전용 SNS |
| `maintenance.html` | L7 | 장애 안내 페이지 |
| `guard-function.test.ts` | L3~L5 | Vitest. `guard.js`를 파일 그대로 읽어 실행해 보는 시험(차단 갱신의 질의·예외 IP 처리 포함) |
| `exempt-ips.mjs` | L5 | 배포 스크립트용: 차단 예외 IP(개발자 IP)를 `--exempt-ip add:/remove:`로 하나씩 더하고 뺀다. `NoEcho` 파라미터 대신 Lambda 환경변수에서 현재 목록을 읽어 합친다. 시험 `exempt-ips.test.mjs`(`node --test`) |

이 파일들은 [pnu_api_mcp](https://github.com/reddol18/pnu_api_mcp) 커밋 `9e240fb`의 복사본이라
**그대로 실행하는 패키지가 아니다.** 상대 경로·문구·허용 경로가 그 프로젝트에 맞춰져 있으니 참고해서 고쳐 쓴다.
배포 스크립트·본 템플릿(`infra/deploy.mjs`, `infra/template.yaml`)은 원본 저장소에서 본다.

## 새 스택 추가하기

1. `stacks/_template/STACK.md`를 `stacks/<id>/STACK.md`로 복사한다.
2. 층마다 공식 문서를 읽고 채운다(읽은 URL을 적는다). 확인 못 한 것은 `미확인:`으로 시작한다.
3. 실제 프로젝트에 적용해 층별 완료 조건을 통과하면 `SKILL.md` 스택 목록의 상태를 `검증됨(날짜, 프로젝트)`로 바꾸고, 쓴 파일을 `stacks/<id>/files/`에 둔다.
4. 겪은 함정은 스택과 무관하면 `common/pitfalls.md`에, 스택 고유면 그 `STACK.md`에 적는다.

앞단과 실행 환경이 다른 스택(예: Cloudflare 앞 + Lambda 뒤)이면 층마다 다른 STACK.md를 쓸 수 있다.

## 한계

- **보안 감사나 침투 시험이 아니다.** 소규모 공개 사이트에 흔한 스캐너·크롤러·요금 폭주를 값싸게 줄이는 운영 장치 모음이다.
- **가격·리전 제약·한도는 바뀐다.** 스킬은 진행할 때 가격 API·공식 문서로 다시 확인하게 되어 있다. `STACK.md`의 수치는 2026-12 기준 기록이다.
- **한국어로 썼다.** 문서와 질문·보고가 모두 한국어다.
- 자동 차단 기준값과 예외 IP는 스킬에도 원본 저장소에도 없다. 공개 저장소에 적지 않고 배포 파라미터로만 주도록 되어 있다.

## 기여·수정

- 다른 스택을 검증했거나 틀린 안내를 발견하면 이슈나 PR로 알려 주면 좋다. 근거(공식 문서 URL, 실제 로그·응답)를 함께 붙여 준다. IP·User-Agent 같은 개인정보는 가려서 올린다.
- 스킬을 고치면 `plugins/web-protection/.claude-plugin/plugin.json`의 `version`을 올려야 플러그인으로 설치한 사람에게 업데이트가 간다.

## 변경 내역

- **1.0.2** (2026-12-17) — L5 자동 차단이 앞단 거절도 센다(https://github.com/reddol18/pnu_api_mcp/issues/17).
  - 앱 요청 로그와 CloudFront 접근 로그(us-east-1)의 앞단 거절(문지기가 200이 아닌 응답으로 끝낸 요청 + 허용 안 된 메서드 거절, `robots.txt` 제외)을 둘 다 센다. 앞단 기준만 따로 기록만(dry-run) 가능.
  - 개발자 예외 IP는 두 기준 모두에서 제외, 배포 때 `--exempt-ip add:/remove:`로 하나씩(`files/exempt-ips.mjs` 추가).
  - 운영 기록·교훈: 기준이 스캐너 건수 변동폭 안에 걸치면 놓친다, 짧은 창이라 배포 전 스캐너는 소급 차단되지 않는다(`common/pitfalls.md`, `STACK.md` L5). `SKILL.md` L5 순서·완료 조건 보강.
  - `files/` 복사본을 원본 커밋 `9e240fb`로 갱신(`guard-updater.cjs`, `guard-function.test.ts`, `cf-logs.yaml`).
- **1.0.1** (2026-12-12) — 5xx 경보에서 허용 안 된 메서드 거절 제외, 인라인 Lambda 상한 정정(4MB), 앱 로그만 세는 차단의 한계를 함정에 추가.
- **1.0.0** (2026-12-02) — 첫 공개.

## 라이선스

[MIT](LICENSE) © 2026 reddol18
