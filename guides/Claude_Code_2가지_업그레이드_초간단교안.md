# 클로드 코드 2가지 업그레이드 — 초간단 교안

**긴 작업, 이 2개만 켜면 됩니다 (1~2분 · 둘 다 무료 · 2.1.287 이상)**

---

## 1. 버전 확인 (1분)

```bash
claude --version
# 2.1.287 (Claude Code)  ← 이 숫자 이상
```

낮으면 클로드 코드를 먼저 업데이트. 데스크톱 앱은 Code 탭에서 `/status`.

---

## 2. 1번 · You should know 켜기 — 내장 무료

**클로드 코드 입력창**에 넣습니다(쉘 아님). 놓친 전제를 입력창 위에 한 줄로 짚어줍니다.

```
/plugin enable cc-plugin-you-should-know@builtin
```

```
✔ Successfully enabled plugin
```

- 확인: `/plugin` → **Built-in** 탭
- 끄기: `/plugin disable cc-plugin-you-should-know@builtin`

---

## 3. 2번 · 오토 핸드오프 설치 — MIT 무료

컨텍스트가 차기 전 `handoff.md`를 쓰고 새 세션으로 넘깁니다. 터미널에서 두 줄.

```bash
git clone https://github.com/alexknowshtml/claude-auto-handoff.git ~/claude-auto-handoff
claude --plugin-dir ~/claude-auto-handoff
```

- 확인: `/config` → **auto-handoff** 행이 보이면 성공
- 인계 문턱: **160k**가 기본

---

## 4. 긴 작업 시작할 때 붙이기

작업 첫머리에 이 한 덩이만 넣으면, 압축이 와도 기준이 남습니다.

```
이 작업의 전제, 지킬 규칙, 완료 기준을 5줄로 먼저 적어줘.
이후 판단이 그 5줄과 어긋나면 멈추고 나에게 확인해줘.
5줄은 내가 고칠 때만 바뀌어.
```

넘겨받은 세션에서는 이 한 줄로 확인부터 시킵니다.

```
handoff 브리프를 읽고, 각 항목을 git status와 실제 파일로 확인한 뒤
다음 단계부터 이어서 해. 브리프와 파일이 다르면 파일을 기준으로 해.
```

---

> **무료지만 공짜는 아닙니다** — 추가 결제는 없고, 이미 쓰는 클로드 사용량에서 토큰이 조금 더 나갑니다. You should know는 검사할 때마다, 오토 핸드오프는 인계할 때마다.

기준일 2026-12-11 · Claude Code 문서 + github.com/alexknowshtml/claude-auto-handoff
자세한 설치·설정·문제 해결은 `Claude_Code_Long_Task_Upgrade_실습교안.html`에 있습니다.
