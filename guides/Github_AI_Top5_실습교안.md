# 깃허브 AI 오픈소스 TOP 5 · 실습 교안

> 별 140만 개가 쏠린 프로젝트의 공통점은 더 똑똑한 모델이 아니라 **‘일하는 습관’**이었습니다.  
> 5개 저장소를 공식 링크 그대로 설치하고, 90분 안에 손으로 확인하는 수업용 정리본입니다.

- 기준일: **2026-12-11** (GitHub REST API 직접 조회)
- 비용: **5개 모두 무료 공개** (에이전트 구독은 별도)
- 난이도: 초급~중급 · 수업 기준 90분
- 별 수치는 매일 바뀝니다. 수업에서는 “이 날짜 기준”이라고 말해 주세요.

---

## 1. 한눈에 보기

| 순위 | 프로젝트 | 별 | 한 줄 정의 | 라이선스 |
|---|---|---|---|---|
| 1 | **mattpocock/skills** | 344,548 | 엔지니어링 스킬 27개 · 30초 설치 · 모델 불문 | MIT |
| 2 | **ECC (Everything Claude Code)** | 320,964 | 에이전트 72 · 스킬 328 · 명령 99의 통합 시스템 | MIT |
| 3 | **deepseek-harness** | 293,254 | 딥시크의 오픈소스 에이전트 하네스 · 전부 플러그인 | MIT |
| 4 | **andrej-karpathy-skills** | 239,964 | CLAUDE.md 한 장에 담은 카파시 4원칙 | 미표기 |
| 5 | **Ponytail** | 208,626 | 가장 게으른 시니어의 판단 · 최소 코드 | MIT |

합계 ★ **1,407,356** · 5개 중 4개 MIT, 1개는 저장소에 라이선스 파일이 없습니다.

공식 저장소

- https://github.com/mattpocock/skills
- https://github.com/affaan-m/ECC
- https://github.com/deepseek-ai/deepseek-harness
- https://github.com/multica-ai/andrej-karpathy-skills
- https://github.com/DietrichGebert/ponytail

---

## 2. 5개를 관통하는 공통점

- **4개는 ‘규칙 파일’로 끝납니다.** `CLAUDE.md` · `SKILL.md` · `AGENTS.md` — 모델을 바꾸는 게 아니라 매 세션 같은 기준으로 시작하게 만듭니다.
- **순서가 상품입니다.** 읽기 → 계획 → 테스트 → 자체 검토. 좋은 모델 한 번보다 이 순서가 결과를 안정시킵니다.
- **작게 쪼개 붙입니다.** 거대한 프롬프트 하나가 아니라, 필요할 때 꺼내 쓰는 작은 스킬 묶음입니다.
- **무료 공개라 수업에 바로 씁니다.** 설치 실패가 곧 수업 사고이므로, 공식 저장소에서만 받는 규칙을 함께 가르칩니다.

> ⚠️ 별 개수는 인기의 지표이지 내 환경에서의 적합성 지표가 아닙니다.  
> “우리 반은 1위부터 설치하지만, 회사 코드에는 테스트 저장소에서 먼저”라고 못 박아 주세요.

---

## 3. 준비물과 3분 점검

| 구분 | 준비물 |
|---|---|
| 필수 | PC · 터미널 · Node.js 20+ |
| 권장 | Claude Code (또는 Codex·Cursor 등) |

설치 전 확인:

```bash
node -v      # v20 이상이면 통과
npm -v
claude --version   # Claude Code를 쓴다면
```

터미널 여는 법

- **macOS** — Spotlight(⌘+Space) → `터미널`
- **Windows** — 시작 메뉴 → `PowerShell` (관리자 권한 불필요)

**안전 3원칙** — ① 공식 저장소(이 교안의 링크)에서만 받기 ② 설치 스크립트는 한 번 읽어 보기 ③ 회사 코드는 개인 테스트 저장소에서 먼저.

---

## 4. 1위 · mattpocock/skills ★344,548 · MIT

저장소 https://github.com/mattpocock/skills · Shell · 핵심 스킬 27개(engineering 20 · productivity 7), 그 밖에 misc·in-progress 실험작

타입스크립트 교육자 매트 포콕이 자기 작업에서 매일 쓰는 스킬을 공개한 저장소입니다. “바이브 코딩이 아니라 진짜 엔지니어링”이라는 문장 그대로, 기획·티켓·TDD·리뷰를 **작은 스킬**로 쪼개 어떤 모델에든 붙일 수 있게 했습니다.

- `code-review` · `tdd` · `diagnosing-bugs` — 코드 품질
- `to-spec` · `to-tickets` · `triage` — 일을 쪼개기
- `teach` · `handoff` — 수업·인수인계

> 핵심 27개 외에 `misc`·`in-progress` 폴더에 실험작이 더 있습니다. 수업에서는 핵심만 보여 주세요.

**설치 — Claude Code (30초)**

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

**설치 — 그 밖의 에이전트**

```bash
npx skills@latest add mattpocock/skills    # -a cursor 처럼 에이전트 지정 가능
```

**설치 후 저장소마다 한 번**

```text
/setup-matt-pocock-skills
```

이슈 트래커(GitHub·GitLab·로컬 파일), 티켓 라벨, 문서 저장 위치를 묻습니다. 팀 수업이라면 **로컬 파일**을 골라 두면 GitHub 권한 없이도 실습이 됩니다.

> 💡 **수업 포인트** — 같은 스킬이 Claude Code·Codex·Copilot·Gemini에서 모두 동작합니다. “모델을 바꿔도 내 습관은 남는다”가 이 저장소의 메시지입니다.

---

## 5. 2위 · ECC (Everything Claude Code) ★320,964 · MIT

저장소 https://github.com/affaan-m/ECC · 웹 https://ecc.tools  
구성: **에이전트 72 · 스킬 328 · 명령 99**

개별 스킬 모음이 아니라 **작업 순서를 시스템으로 묶은 패키지**입니다. 계획 → 테스트 → 자체 검토 → 재사용을 훅과 메모리로 강제하고, 프롬프트·MCP 설정·권한·비밀값을 스캔하는 **AgentShield**까지 포함합니다.

**설치 — 플러그인 (권장)**

```text
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

**설치 — npm (플러그인을 쓰지 않을 때)**

```bash
npx ecc-universal@2.2.3 setup
```

> ⚠️ **중복 설치 금지** — 플러그인 방식과 수동·npm 방식을 겹쳐 깔면 스킬·훅이 두 번 등록됩니다. 하나만 고르고, 이미 깔려 있다는 오류가 나오면 `node scripts/ecc.js list-installed`로 상태를 먼저 확인하세요.

> 💡 **수업 포인트** — 328개를 다 보여 주지 마세요. **계획 → 테스트 → 검토** 세 단계만 시연하고, “이 순서를 사람이 매번 기억하지 않게 만든 장치”라고 설명하면 충분합니다.

---

## 6. 3위 · deepseek-harness (dsh) ★293,254 · MIT

저장소 https://github.com/deepseek-ai/deepseek-harness · TypeScript  
문서 https://deepseek-harness.github.io/deepseek-harness/

딥시크가 직접 공개한 **에이전트 하네스**입니다. “모든 것은 플러그인(Everything is a Plugin)” 구조라, 모델·도구·UI를 필요한 것만 조립합니다. Cordis라는 합성 프레임워크 위에 올라가 있고, 실행하면 **웹 UI**가 바로 뜹니다.

**설치·실행**

```bash
npx @deepseek-ai/dsh web
# 웹 UI → http://127.0.0.1:3080
# 브라우저를 열지 않으려면: npx @deepseek-ai/dsh web --no-open
```

소스에서 직접 빌드하려면 `git clone` → `pnpm install` → `pnpm run build` → `pnpm dsh web` 순서입니다.

> ⚠️ **개발자 프리뷰** — README에 “호환성을 깨는 변경이 있을 것”이라고 명시돼 있습니다. 수업에서는 버전을 고정하고, 실행 전 `SAFETY.md`를 함께 읽으세요.

> 💡 **수업 포인트** — “도구를 새로 배우는 게 아니라, 내 작업대에 맞춰 조립한다”를 보여 주는 카드입니다. 플러그인을 하나 끄고 켜면서 같은 요청의 결과가 달라지는 걸 시연하면 이해가 빠릅니다.

---

## 7. 4위 · andrej-karpathy-skills ★239,964 · 라이선스 미표기

저장소 https://github.com/multica-ai/andrej-karpathy-skills  
(이전 주소 `forrestchang/andrej-karpathy-skills`는 리다이렉트됩니다) · 구성: `CLAUDE.md` 1개

카파시가 X에 쓴 LLM 코딩 비판 — **“모델이 내 대신 잘못된 가정을 만들고 그대로 달린다”** — 을 네 가지 원칙으로 정리해 `CLAUDE.md` 한 파일에 담았습니다.

1. **생각 먼저** — 가정을 말로 꺼내고, 모호하면 멈추고 묻는다
2. **단순 먼저** — 요청하지 않은 추상화·유연성·예외처리를 만들지 않는다
3. **외과적 수정** — 이해하지 못한 코드·주석은 건드리지 않는다
4. **목표 주도 실행** — 검증 가능한 성공 기준을 먼저 세운다

**설치 — 프로젝트에 파일로 두기**

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md
```

이미 `CLAUDE.md`가 있다면 덮어쓰지 말고, 4개 원칙 부분만 복사해 붙이세요.

**설치 — 플러그인으로 (선택)**

```text
/plugin marketplace add multica-ai/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

> ⚠️ **사실 확인** — 이 저장소는 **카파시 본인의 저장소가 아닙니다.** 그의 글에서 출발한 커뮤니티 프로젝트이고, 저장소에 `LICENSE` 파일이 없습니다. 읽고 쓰는 것은 자유롭지만 **상업 재배포 전에는 저작권자 확인**이 필요합니다.

> 💡 **수업 포인트** — 설치보다 **효과 확인**이 재미있습니다. 일부러 모호한 요청(“로그인 좀 고쳐줘”)을 던지고, 파일이 있을 때와 없을 때 에이전트가 **질문을 먼저 하는지** 비교해 보세요.

---

## 8. 5위 · Ponytail ★208,626 · MIT

저장소 https://github.com/DietrichGebert/ponytail · npm `@dietrichgebert/ponytail` · 20여 개 에이전트 지원

“가장 게으른 시니어 개발자”의 판단을 프롬프트 하나로 옮겼습니다. 새로 만들기 전에 **사다리**를 먼저 탑니다.

1. 이게 존재해야 하나
2. 이미 코드베이스에 있나
3. 표준 라이브러리가 하나
4. 플랫폼 기본 기능인가
5. 이미 설치된 의존성인가
6. 한 줄로 되나
7. 그래도 안 되면 최소 구현

README의 예시가 명확합니다. 날짜 선택기를 만들라고 하면, 없을 때는 달력을 직접 그려 **335줄**, Ponytail은 이미 있는 `Input` 컴포넌트와 브라우저 기본 기능을 붙여 **10줄**로 끝냅니다.

**게으르지만 부주의하진 않습니다.** 신뢰 경계 검증, 데이터 손실 처리, 보안, 접근성은 줄이지 않고, 분기·반복·파서·돈·보안이 걸린 로직에는 작은 테스트를 남깁니다.

**설치 — Claude Code**

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

**설치 — Codex**

```bash
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

그 밖의 에이전트는 `AGENTS.md`를 프로젝트에 복사하거나 `skills/ponytail/SKILL.md`를 스킬로 등록합니다.

**자주 쓰는 명령**

| 명령 | 하는 일 |
|---|---|
| `/ponytail lite \| full \| ultra \| off` | 강도 조절. 인자 없이 치면 현재 단계 보고 |
| `/ponytail-review` | 지금 변경분을 “장애 때 호출되는 시니어”처럼 리뷰 |
| `/ponytail-audit` | 저장소 전체를 훑어 **고칠 것 먼저** 순위로 |
| `/ponytail-debt` | `shortcut:` 주석으로 미뤄 둔 빚을 장부로 |
| `/ponytail-gain` | 벤치마크 성과판(코드·비용·속도) |

> ⚠️ 커맨드는 스킬을 지원하는 호스트(Claude Code·Codex·Gemini·OpenCode 등)에서만 동작합니다. Cursor·Windsurf 같은 규칙 파일 어댑터는 상시 규칙만 적용되고 `/ponytail` 명령은 없습니다.

---

## 9. 30분 실습 3개

### 실습 A · 스킬 하나 붙이기 (10분)

1. mattpocock/skills를 설치하고 `/setup-matt-pocock-skills`를 실행합니다.
2. 연습용 저장소에서 작은 변경을 하나 만듭니다(버튼 문구 수정 정도).
3. 에이전트에 `/`를 눌러 스킬 목록을 열고 **code-review**를 실행합니다.

**확인할 것** — 지적이 “스타일”이 아니라 **근거·영향·수정안**으로 오는지. 오지 않으면 스킬이 로드되지 않은 것이니 플러그인 목록을 확인합니다.

### 실습 B · 같은 요청을 두 번 (15분)

아래 요청을 **Ponytail 없이** 한 번, **설치 후** 한 번 실행하고 줄 수를 적습니다.

```text
날짜를 선택하는 위젯을 이 페이지에 추가해줘.
외부 라이브러리는 쓰지 말고, 모바일에서도 동작해야 해.
```

| 조건 | 줄 수 | 새 파일 수 | 테스트 |
|---|---|---|---|
| Ponytail 없이 | ______ 줄 | ______ 개 | 없음 / 있음 |
| Ponytail 설치 후 | ______ 줄 | ______ 개 | 없음 / 있음 |

**확인할 것** — 줄 수만 줄고 **접근성·검증**은 남아 있는지. 줄었다는 이유로 검증이 사라졌다면 그건 실패한 압축입니다.

### 실습 C · 규칙 파일의 효과 (5분)

1. `CLAUDE.md`를 넣지 않은 프로젝트에서 **“로그인 좀 고쳐줘”**라고 요청합니다.
2. karpathy의 `CLAUDE.md`를 넣고 **같은 문장**을 다시 요청합니다.

**확인할 것** — 두 번째에는 **가정·선택지·확인 질문**이 먼저 오는지. 왔다면 “모델이 똑똑해진 게 아니라, 기준이 생긴 것”이라고 정리해 주세요.

---

## 10. 90분 수업 운영안

| 시간 | 구간 | 내용 | 자료 |
|---|---|---|---|
| 00–10 | 도입 | “별 34만 개가 고른 건 모델이 아니라 습관” | 카드 01·02 |
| 10–30 | 개념 | 규칙 파일(CLAUDE.md·SKILL.md)이 세션을 어떻게 바꾸는가 | 카드 03~07 |
| 30–50 | 실습 1 | mattpocock 설치 → code-review 실행 | 4장 |
| 50–70 | 실습 2 | Ponytail 전/후 줄 수 비교 | 8·9장 |
| 70–82 | 심화 | ECC로 계획→테스트 순서 붙이기 / dsh 웹 UI 구경 | 5·6장 |
| 82–90 | 정리 | “내일 하나만 고른다면?” 투표 + 라이선스·안전 수칙 | 11장 |

**난이도 조절** — 입문 반은 1위·5위만, 중급 반은 1·5·4위, 개발자 반은 ECC·dsh까지. 5개를 한 번에 다 설치시키면 따라오지 못하는 사람이 생깁니다.

---

## 11. 라이선스·비용·점검표

| 프로젝트 | 비용 | 라이선스 | 수업·상업 사용 메모 |
|---|---|---|---|
| mattpocock/skills | 무료 | MIT | 출처 표기하면 재사용·수정 가능 |
| affaan-m/ECC | 무료 | MIT | 공식 채널(저장소·npm·`ecc@ecc`)만 사용 |
| deepseek-harness | 무료 | MIT | 개발자 프리뷰 — 버전 고정 권장 |
| andrej-karpathy-skills | 무료 | **미표기** | LICENSE 없음 · 재배포 전 권리자 확인 |
| Ponytail | 무료 | MIT | 공식 배포는 GitHub·npm만 |

무료라는 말은 “도구 값이 0원”이라는 뜻입니다. Claude Code·Codex 같은 **에이전트 구독**은 별도입니다.

**설치 전 점검표**

- [ ] 저장소 주소가 이 교안의 공식 링크와 같은가
- [ ] Node.js 20 이상인가 (`node -v`)
- [ ] 이미 깔린 플러그인과 겹치지 않는가 (ECC는 특히)
- [ ] 회사·고객 코드가 아닌 연습 저장소인가
- [ ] 설치 스크립트가 무엇을 복사하는지 확인했는가

**흔한 실패 4가지**

| 증상 | 원인 | 해결 |
|---|---|---|
| marketplace add 실패 | 주소 오타·대소문자 | `owner/repo` 그대로 복사 |
| `npx`가 안 됨 | Node 미설치 | nodejs.org LTS 설치 후 터미널 재시작 |
| 스킬이 두 번 보임 | 플러그인 + 수동 설치 중복 | 하나만 남기고 정리 |
| 슬래시 명령이 없음 | 명령 미지원 호스트(Cursor 규칙 모드 등) | 규칙 파일만 적용됨 — 정상 |

---

## 12. 출처와 고지

- 수치 — 2026-12-11 GitHub REST API(`repos`) 직접 조회. 별·설명은 조회 시점 값입니다.
- 내용 — 각 저장소 README와 공식 문서(설치 명령·구성 수치·주의사항).
- 기획 참고 — 유튜브 쇼츠 [“별 34만 개, 올해 깃허브 AI 오픈소스 1위는? (TOP5)”](https://youtube.com/shorts/a-A81G7QikY) (채널: 깃잔디). 순위·주제만 참고했고, 문구·구성·설명은 이 교안용으로 새로 썼습니다.
- 카드뉴스 8장은 같은 내용을 이미지로 정리한 별도 파일입니다 (`github_ai_top5_card_01~08.png`, 콘택트시트 `github_ai_top5_card_sheet.png`).

이 교안은 특정 제품의 공식 자료가 아닌 수업용 정리본입니다. 설치 전에는 항상 저장소의 최신 README를 확인하세요.
