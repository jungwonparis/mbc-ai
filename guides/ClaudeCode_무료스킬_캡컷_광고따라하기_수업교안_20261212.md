---
title: "광고 그대로 따라 만들기 — Claude Pro 하나로, 추가 결제 0원"
subtitle: "무료 오픈소스 스킬 + 캡컷(CapCut) 무료 기능만 쓰는 5단계 실습 교안"
date: 2026-12-12
tool: Claude Code (Claude Pro $20/월) · HyperFrames · ffmpeg-skill · motion-skills · Impeccable · CapCut 무료
---

# 광고 그대로 따라 만들기
## Claude Pro 하나로, 추가 결제 0원 — 5단계 실습 교안

> **수업 한 줄 정의**
> 잘 만든 광고 1편을 골라 **컷 길이 · 타이포 · 템포**라는 뼈대만 뽑아내고,
> 그 뼈대에 **내 사진과 내 제품**을 채워 넣어 30분 안에 포스터 1장 + 세로 릴스 1편을 완성한다.
> 결과물을 베끼는 수업이 아니라 **문법을 훔쳐 오는 수업**이다.

| 항목 | 내용 |
|---|---|
| 대상 | 성인 학습자 (AI·영상 편집 입문~중급), 노트북 지참 |
| 인원 | 1인 1대 · 20명 이하 권장 |
| 시간 | 기본 120분 (90분 압축안 / 180분 확장안은 7장) |
| 선수 지식 | 터미널에 명령 한 줄 붙여넣을 수 있으면 충분 |
| 최종 제출물 | 포스터 PNG 1장(1080×1350) + 릴스 MP4 1편(1080×1920, 6~15초) |
| 총 추가 비용 | **0원** (Claude Pro 구독료 $20/월 외) |

---

## 0. 시작 전에 — 3분 오리엔테이션

이 수업은 **유료 API를 단 한 번도 부르지 않습니다.** 이미지·영상 생성 모델(Runway, Kling, Midjourney, OpenAI 이미지 API)을 쓰지 않고, HTML/CSS를 브라우저로 그려서 MP4로 굽는 방식만 씁니다. 그래서 학생 계정에 카드가 등록돼 있지 않아도, 크레딧이 0이어도 결과물이 나옵니다.

| 단계 | 무엇을 하는가 | 쓰는 도구 | 추가 결제 |
|---|---|---|---|
| 1 | 레퍼런스 광고를 숫자로 분해하고 내 사진 3~5장 준비 | ffmpeg (로컬 프레임 추출) | 0원 |
| 2 | Claude Code 실행 + 무료 스킬 4줄 설치 | Claude Code, 무료 스킬 | 0원 |
| 3 | 포스터(HTML→PNG) · 릴스 초안(9:16 MP4) | HyperFrames / ffmpeg-skill | 0원 |
| 4 | 프롬프트로 1차 수정 (얼굴·여백·문구·속도) | Claude Code | 0원 |
| 5 | 캡컷 무료로 BGM·컷 정리·내보내기 | CapCut 무료 | 0원 |

---

## 1. 유·무료 지도 — 어디까지가 공짜인가

### 1-1. 이 수업에서 쓰는 도구 (2026-12-12 기준 확인)

| 도구 | 설치·호출 | 라이선스 | 무료 범위 | 피해야 할 유료 전환 |
|---|---|---|---|---|
| **Claude Code** | `curl -fsSL https://claude.ai/install.sh \| bash` (mac/리눅스)<br>`irm https://claude.ai/install.ps1 \| iex` (윈도우 PowerShell) | 상용 서비스 | **Claude Pro $20/월에 포함** (5시간·주간 한도 공유) | ⚠️ `ANTHROPIC_API_KEY` 환경변수가 있으면 구독이 아니라 **API 종량제로 과금**됨 |
| **HyperFrames** | `npx skills add heygen-com/hyperframes`<br>`npx hyperframes init` → `render` | **Apache-2.0** | 코드 무료·**로컬 렌더 무제한** (Node 22.19+, FFmpeg 필요) | ⚠️ 호스티드 Studio **Pro $25/월**, `cloud render`, `share`는 유료 영역 |
| **ffmpeg-skill** | `npx ffmpeg-skill` | **MIT** | 41개 로컬 편집 도구, **API 키 없음**, 오프라인 | 없음 (ffmpeg·python3만 있으면 됨) |
| **motion-skills** | `npx skills add iart-ai/motion-skills` | **MIT** | 모션 스킬 56종 (키네틱 타이포·릴스·데이터비주얼) | ⚠️ iArt 호스티드(MCP)는 Pro/Ultra/Max 유료 |
| **Impeccable** | `npx impeccable install` | **Apache-2.0** | 24개 명령·슬롭 규칙 62개, **계정 불필요** | 없음 |
| **UI UX Pro Max** *(선택)* | `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill`<br>`/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` | **MIT** | 스타일 80·팔레트 194·폰트조합 74 | 없음 (파이썬 3 필요) |
| **CapCut(캡컷)** | 앱 설치 (모바일·PC·웹) | 상용 서비스 | 기본 편집·무료 템플릿·1080p 내보내기 | ⚠️ 다이아몬드/왕관 표시 소재, 4K·60fps, 'No Watermark' 옵션, 자동 자막(계정별) |

### 1-2. 캡컷 무료의 실제 경계 (2026-11 확인)

| 항목 | 무료 | Pro |
|---|---|---|
| 컷 자르기·붙이기·속도·텍스트·무료 음악 | ✅ | ✅ |
| 무료 템플릿 | ✅ | ✅ |
| 템플릿이 붙이는 **엔딩 워터마크 클립** | 지우면 없음 | 없음 |
| 다이아몬드/왕관 표시 효과·필터·폰트·스톡 | ❌ 내보낼 때 막힘 | ✅ |
| 4K · 60fps · 'No Watermark' 옵션 | 플랫폼에 따라 잠김 | ✅ |
| 자동 자막 | **계정마다 다름** (공식 문서도 엇갈림) | ✅ |
| 클라우드 저장 | 사실상 없음 | 1TB |
| 가격 | 0원 | 웹 25,000원/월 · iOS 19,800원/월 |

> **수업 원칙**: 자동 자막은 **아예 쓰지 않습니다.** 자막은 3단계에서 MP4에 미리 구워 넣습니다. 그래서 캡컷 계정 상태와 무관하게 결과가 같습니다.

---

## 2. Step 1 — 레퍼런스 분해 + 내 사진 준비 (30분)

### 2-1. 레퍼런스 1편 고르기
인스타 릴스·유튜브 쇼츠 광고 중 **15초 이내, 컷 6~10개, 자막이 화면 가운데나 아래에 고정된** 것을 고릅니다.
(컷이 20개가 넘는 화려한 편은 첫 수업에서 다루지 않습니다.)

### 2-2. 프레임 뽑기 — 터미널 한 줄
광고 영상을 `ref.mp4`로 저장한 뒤:

```bash
mkdir -p frames && ffmpeg -i ref.mp4 -vf "fps=1,scale=480:-1" frames/f_%03d.jpg
```

1초에 1장씩 뽑습니다. 15초 광고면 15장. 이어서 한 장에 모아 보려면:

```bash
ffmpeg -i ref.mp4 -vf "fps=1,scale=360:-1,tile=4x4" -frames:v 1 ref_sheet.jpg
```

### 2-3. 숫자로 분해하기 (이 표를 채우는 것이 수업의 절반)

| 관찰 항목 | 어떻게 재는가 | 적는 값 (예시) |
|---|---|---|
| 컷 수 | 프레임 시트에서 장면이 바뀌는 지점 세기 | 7컷 |
| 평균 컷 길이 | 영상 길이 ÷ 컷 수 | 2.1초 (가장 짧은 컷 0.6초) |
| 첫 3초에 무슨 일이 일어나는가 | 0~3초만 다시 보기 | 인물 → 제품 → 카피 (3연타) |
| 타이포 위치 | 화면을 3×3으로 나눠 어느 칸인지 | 하단 1/3, 좌측 정렬 |
| 타이포 크기 | 화면 높이 대비 % | 제목 ≈ 9%, 본문 ≈ 3% |
| 폰트 성격 | 세리프/산세리프, 자간 | 명조 계열 · 자간 넓음 |
| 색 3가지 | 배경/제품/포인트 | 크림 · 앰버 · 골드 |
| 템포 | 컷 리듬이 균일한가, 점점 빨라지는가 | 균일, 후반 2컷만 빨라짐 |

### 2-4. 내 사진 3~5장 준비 규격

| 항목 | 기준 | 이유 |
|---|---|---|
| 해상도 | 긴 변 **1600px 이상** | 1080 폭 포스터·릴스에 확대해도 안 깨짐 |
| 인물 | 정면 또는 45도, 얼굴에 그림자 없이 | 확대·크롭 시 이목구비 유지 |
| 제품 | 배경 단순(벽·천·테이블), 2~3장 다른 각도 | 컷 전환에 쓸 여유 |
| 비율 | 세로(3:4, 9:16) 우선, 없으면 가로도 가능 | 크롭 여백 계산이 쉬움 |
| 금지 | 남의 브랜드 로고가 크게 찍힌 사진 | 저작권·상표 문제 |

> **초상권 규칙 (수업 내내 적용)**: 인물 사진은 **크롭·색보정만** 합니다. 얼굴을 생성형으로 다시 그리거나 합성하지 않습니다. (4단계 프롬프트에 이 규칙을 항상 함께 넣습니다.)

### 2-5. Claude Code에 분해시키는 프롬프트

```
frames/ 폴더의 프레임 이미지와 ref.mp4를 보고, 이 광고의 문법을 표로 정리해줘.
항목: 컷 수 / 컷별 길이(초) / 카메라 무브 / 타이포 위치와 크기(화면 대비 %) /
폰트 성격 / 색 3가지(HEX) / 사운드 템포 추정 / 첫 3초 구성.
그 다음 내 사진 product1.jpg, product2.jpg, me1.jpg 로 같은 문법의 9:16 릴스
스토리보드를 6컷으로 짜줘. 컷마다 (길이, 화면 구성, 문구, 전환)을 적어줘.
아직 코드는 쓰지 말고 표만 보여줘.
```

---

## 3. Step 2 — Claude Code + 무료 스킬 설치 (20분)

### 3-1. Claude Code 설치 (OS별 하나만)

**macOS / Linux**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Homebrew / WinGet 로 설치하는 경우**
```bash
brew install --cask claude-code
winget install Anthropic.ClaudeCode
```

설치 후 **새 터미널**을 열고 확인:
```bash
claude --version
```

### 3-2. 로그인 — 반드시 '구독'으로
```bash
claude
```
첫 실행에서 **Claude 계정(Pro 구독 계정)으로 로그인**합니다. 결제 안내가 나오면 **API 크레딧은 선택하지 않습니다.**

> ⚠️ **가장 흔한 사고**: 예전에 API를 써 본 사람은 `ANTHROPIC_API_KEY`가 환경변수에 남아 있어서, 로그인해도 **API 종량제로 돈이 나갑니다.**
> 확인: `echo $ANTHROPIC_API_KEY` (윈도우: `echo $env:ANTHROPIC_API_KEY`) → 값이 나오면 지우고 다시 실행.

### 3-3. 작업 폴더 만들고 스킬 4줄 설치

```bash
mkdir my-ad && cd my-ad && claude
```

Claude Code 안(또는 같은 터미널)에서 **한 줄씩** 실행합니다.

```bash
npx skills add heygen-com/hyperframes
```
> 설치 중 선택 창이 뜨면 **Core Skills**를 고릅니다. (HTML을 MP4로 굽는 엔진, Apache-2.0)

```bash
npx ffmpeg-skill
```
> 로컬 FFmpeg 편집 도구 41종. API 키 없음. 자막·9:16 변환·음량 정규화를 명령으로 처리.

```bash
npx skills add iart-ai/motion-skills
```
> 모션 스킬 56종(키네틱 타이포·릴스·데이터비주얼). MIT.

```bash
npx impeccable install
```
> 디자인 다듬기(24개 명령). 계정 불필요, Apache-2.0.

### 3-4. 설치 확인 3줄

```bash
claude --version && node -v && ffmpeg -version | head -1
```
- `node -v`가 **v22.19 이상**이어야 HyperFrames가 돕니다. 낮으면 nodejs.org에서 LTS 설치.
- `ffmpeg`가 없으면: mac `brew install ffmpeg` / 윈도우 `winget install Gyan.FFmpeg`.

### 3-5. 스킬이 붙었는지 눈으로 확인
Claude Code에서:
```
/skills
```
`hyperframes`, `ffmpeg-skill`, `motion-skills`, `impeccable`이 보이면 성공입니다.

---

## 4. Step 3 — 포스터 + 릴스 초안 만들기 (30분)

### 4-1. 포스터(1080×1350) — HTML로 그리고 PNG로 굽기

Claude Code에 붙여넣기:

```
내 사진 product1.jpg, me1.jpg 로 1080x1350 세로 광고 포스터를 HTML/CSS로 만들어줘.
조건:
- 2단 구성: 왼쪽은 여백과 타이포, 오른쪽은 제품 사진(전체 높이).
- 폰트는 명조 계열 제목 + 산세리프 본문. 제목은 화면 높이의 9% 크기.
- 색은 내 사진에서 뽑은 3색만 사용(배경/제품/포인트). 그라데이션·네온 금지.
- 카피는 3줄 이내, 로고는 텍스트 워드마크로만.
- 폰트는 시스템 폰트로만. 외부 이미지·아이콘·유료 폰트 링크 금지.
- 결과는 poster.html 한 파일. 스타일은 전부 파일 안에.
```

그 다음 PNG로 저장 (둘 중 되는 것 하나):

```bash
npx playwright install chromium
npx playwright screenshot --viewport-size="1080,1350" poster.html poster.png
```

```bash
# 크롬이 이미 있으면 이 한 줄로도 됩니다 (macOS 예시)
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --window-size=1080,1350 --screenshot=poster.png poster.html
```

> **2배 해상도(2160×2700)로 뽑고 싶으면**: HTML의 `body{width:1080px;height:1350px}`를 2160×2700으로 바꾸고 뷰포트도 `"2160,2700"`으로 맞춰 찍습니다. (모든 수치를 2배로)

### 4-2. 디자인이 밋밋하면 — 무료 스킬 한 마디

```
/impeccable bolder the headline
/impeccable typeset the poster
```
> Impeccable은 계정도 API 키도 쓰지 않습니다. 문장 한 줄로 여백·타이포·대비를 손봅니다.

### 4-3. 릴스 초안(9:16 MP4) — A안: HyperFrames

```
/hyperframes
2-5에서 짠 6컷 스토리보드대로 1080x1920 세로 릴스를 만들어줘.
- 내 사진 3장만 사용, 생성형 이미지 금지.
- 컷마다 0.3초 크로스페이드, 제품 컷은 1.04배 천천히 줌인.
- 자막은 하단 안전영역(위에서 82%)에 고정, 1080 기준 56px, 반투명 검정 박스 없이.
- 마지막 1.2초는 브랜드 워드마크 + 여백.
로컬 렌더로 mp4 저장하고, 렌더 후 3프레임을 뽑아 나한테 보여줘.
```
렌더는 로컬에서 (무료·무제한):
```bash
npx hyperframes render
```
> 스킬을 **플러그인**으로 설치했다면 호출 이름이 `/hyperframes:hyperframes`입니다. `npx skills add`로 설치했다면 `/hyperframes`로 부릅니다.

### 4-4. 릴스 초안 — B안: 스킬 설치가 막혔을 때 (ffmpeg만으로)

막히는 학생이 반드시 나옵니다. 그때 쓸 **비상용 3단 콘티**입니다. (이 교안의 시연 영상도 이 방식으로 만들었습니다.)
HTML로 프레임 3장을 만든 뒤:

```bash
ffmpeg -y \
 -loop 1 -t 2.6 -i frame_a.png -loop 1 -t 2.6 -i frame_b.png -loop 1 -t 2.6 -i frame_c.png \
 -filter_complex "\
[0:v]scale=1188:2112,zoompan=z='min(zoom+0.0006,1.10)':d=78:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1080x1920:fps=30,trim=duration=2.6,setpts=PTS-STARTPTS[v0];\
[1:v]scale=1188:2112,zoompan=z='if(eq(on,1),1.10,max(zoom-0.0006,1.0))':d=78:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1080x1920:fps=30,trim=duration=2.6,setpts=PTS-STARTPTS[v1];\
[2:v]scale=1188:2112,zoompan=z='min(zoom+0.0005,1.06)':d=78:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1080x1920:fps=30,trim=duration=2.6,setpts=PTS-STARTPTS[v2];\
[v0][v1]xfade=transition=fade:duration=0.5:offset=2.1[x1];\
[x1][v2]xfade=transition=fadeblack:duration=0.5:offset=4.2[v]" \
 -map "[v]" -c:v libx264 -pix_fmt yuv420p -crf 20 -r 30 demo.mp4
```
→ 1080×1920 · 30fps · 6.8초 MP4가 나옵니다. 프레임이 늘면 `-i`와 필터 구간만 복사해서 붙입니다.

### 4-5. 자막 굽기 (캡컷 자동 자막 대신, 무료)

```bash
# ffmpeg-skill 사용 시 (Claude Code에서 요청)
"demo.mp4 아래쪽에 자막을 pop 애니메이션으로 넣고 9:16 안전영역에 맞춰줘"
```
자동 자막을 쓰지 않으므로 **캡컷 계정 상태와 무관하게** 결과가 같습니다.

---

## 5. Step 4 — 프롬프트로 1차 수정 (20분)

### 5-1. 수정 프롬프트 공식
> **"무엇이 문제인지 + 어떻게 바꿀지 숫자로 + 건드리면 안 되는 것"** 3덩어리로 말합니다.

| 증상 | 나쁜 프롬프트 | 좋은 프롬프트 |
|---|---|---|
| 얼굴이 너무 크게 잘림 | "얼굴 예쁘게 해줘" | "얼굴 확대 빼고, 상단에 여백 120px 남겨줘. 얼굴은 크롭·색보정만 하고 다시 그리지 마." |
| 글자가 사진에 묻힘 | "글자 잘 보이게" | "제목 뒤에 사진 위 어두운 박스 대신, 사진을 12% 어둡게 하고 제목을 8px 키워줘." |
| 컷이 너무 빠름 | "천천히" | "첫 컷만 0.6초에서 1.2초로 늘리고, 나머지 컷은 그대로 둬." |
| 자막이 두 줄로 깨짐 | "자막 고쳐" | "자막 한 줄 최대 14자로 줄이고, 넘치면 문구를 다시 써줘. 위치는 그대로." |
| 색이 촌스러움 | "고급스럽게" | "포인트 색만 골드(#B8912F)에서 버건디(#6E2B2B)로 바꿔줘. 나머지 색은 유지." |
| 릴스가 광고처럼 안 보임 | "광고처럼" | "2번째 컷과 3번째 컷 사이에 0.2초 검정 플래시를 넣고, 마지막 컷을 0.8초 더 길게." |

### 5-2. 한 번에 하나만
수정은 **한 번에 1가지**만 요청합니다. 2가지를 같이 시키면 둘 다 어중간해지고, 무엇이 결과를 바꿨는지 배우지 못합니다.

### 5-3. 되돌리기
렌더 결과가 나빠졌으면:
```
방금 전 버전으로 되돌려줘. 그 다음 마지막 컷만 1초 늘려서 다시 렌더해줘.
```
HyperFrames·git을 쓰면 버전이 남아 비교가 쉽습니다.

---

## 6. Step 5 — 캡컷 무료로 마무리 (20분)

### 6-1. 캡컷에서 할 일은 딱 4가지
1. **BGM** — 무료 음악 탭에서 1곡. (다이아몬드 표시 없는 것)
2. **컷 미세 조정** — 릴스 앞뒤 0.2초만 다듬기.
3. **볼륨** — BGM −18dB 정도로 낮추고 원음이 있으면 −6dB.
4. **내보내기** — 1080p · 30fps · MP4.

### 6-2. 내보내기 전 Pro 회피 체크리스트 (5초면 끝)

- [ ] 타임라인에 **다이아몬드/왕관 아이콘**이 붙은 소재가 없는가
- [ ] 템플릿을 썼다면 **맨 끝 CapCut 엔딩 클립**을 지웠는가
- [ ] **자동 자막**을 켜지 않았는가 (켰다면 끄고, 자막은 3단계에서 구운 것을 사용)
- [ ] 내보내기 설정이 **4K·60fps·'No Watermark'** 로 잠겨 있지 않은가 (1080p·30fps 선택)
- [ ] Pro 결제창이 떴다면 → 결제하지 말고 **그 소재를 무료 것으로 교체** 후 다시 내보내기

> 결제창이 뜨는 것은 "기능을 잘못 썼다"가 아니라 "Pro 소재가 하나 섞였다"는 뜻입니다. 지우면 0원으로 내보낼 수 있습니다.

### 6-3. 캡컷을 아예 안 써도 되는 경우
자막·BGM 없이 텍스트와 사진만으로 만든 릴스라면 3단계 산출물이 곧 최종본입니다. 캡컷은 **BGM을 넣고 싶을 때만** 쓰면 됩니다.

---

## 7. 평가 · 제출 · 시간 운영

### 7-1. 평가 루브릭 (각 4점, 총 20점)

| 항목 | 1점 | 2점 | 3점 | 4점 |
|---|---|---|---|---|
| **레퍼런스 재현도** | 뼈대를 못 뽑음 | 컷 수만 맞춤 | 컷·타이포 맞춤 | 컷·타이포·템포 모두 맞춤 |
| **타이포** | 기본 폰트 그대로 | 크기만 조정 | 위치·크기·자간 조정 | 위계(제목/본문)와 여백까지 설계 |
| **사진 활용** | 원본 그대로 | 크롭만 | 크롭·색보정 | 사진별로 다른 연출(줌·전환) |
| **수정 이력** | 없음 | 1회 | 2~3회, 이유 설명 | 문제→프롬프트→결과를 기록 |
| **무료 원칙** | 유료 기능 사용 | 모름 | 무료로 완성 | 유료 함정을 회피한 근거를 설명 |

### 7-2. 제출물 규격

| 파일 | 규격 | 확인 |
|---|---|---|
| `poster.png` | 1080×1350 (또는 2160×2700), PNG | 글자 잘림 없음 |
| `reel.mp4` | 1080×1920, 30fps, 6~15초, H.264 | 소리 크기 −14 LUFS 근처 |
| `note.md` | 레퍼런스 링크 · 분해표 · 수정 프롬프트 3개 | — |

### 7-3. 시간 운영

| 구성 | 시간 | 배분 |
|---|---|---|
| 기본 | 120분 | 준비 10 · Step1 30 · Step2 20 · Step3 30 · Step4 20 · Step5 10 |
| 압축 | 90분 | 준비 5 · Step1 20 · Step2 15 · Step3 25 · Step4 15 · Step5 10 |
| 확장 | 180분 | + 포스터 2종 비교 30 · 릴스 2편(느린 컷/빠른 컷) 30 |

### 7-4. 강사 사전 점검 (수업 전날)
- [ ] 강의장 Wi-Fi에서 `npx` 설치가 되는가 (안 되면 테더링 백업)
- [ ] Node 22.19+ 설치 USB 준비 (오프라인 대비)
- [ ] 레퍼런스 광고 2편 (링크 죽는 경우 대비 로컬 mp4 백업)
- [ ] 학생용 샘플 사진 5장 (자기 사진 없는 학생용)

---

## 8. 흔한 실수 8가지

| # | 증상 | 원인 | 해결 |
|---|---|---|---|
| 1 | `npx: command not found` | Node 미설치 | nodejs.org LTS 설치 후 터미널 재시작 |
| 2 | `ffmpeg: not found` | FFmpeg 미설치 | mac `brew install ffmpeg`, 윈도우 `winget install Gyan.FFmpeg` |
| 3 | 렌더가 몇 분씩 멈춤 | 4K로 렌더 | 1080×1920으로 낮추고 `-crf 20` |
| 4 | 한글이 네모(□)로 나옴 | 폰트 미지정 | 시스템 한글 폰트 지정 (`font-family: "Apple SD Gothic Neo", "Malgun Gothic"` 등) |
| 5 | 결과물이 매번 달라짐 | 온도·랜덤 | 프롬프트에 "수치·색·문구를 고정" 명시, 렌더 결과 파일명에 버전 부여 |
| 6 | 캡컷 내보내기에서 결제창 | Pro 소재 1개 | 6-2 체크리스트 |
| 7 | 얼굴이 뭉개짐 | 생성형 보정 | "크롭·색보정만" 규칙, 원본 해상도 1600px 이상 |
| 8 | 저작권 걱정 | 레퍼런스 문구·음악 복사 | 구조만 차용, 문구·로고·음악은 새로 만들거나 무료 음원 |

---

## 9. 저작권 · 초상권 3원칙

1. **베끼는 것은 구조** — 컷 길이, 타이포 위치, 템포. 로고·브랜드명·광고 문구·음악은 복사하지 않습니다.
2. **사진은 내 것 또는 사용 허락받은 것** — 타인 사진, 스톡 유료 소재 금지.
3. **얼굴은 다시 그리지 않는다** — 크롭·색보정·자르기만. 초상권과 실물 보존 둘 다를 위한 규칙입니다.

---

## 10. 참고 링크 (2026-12-12 확인)

| 대상 | 링크 |
|---|---|
| Claude 요금·플랜 | https://claude.com/pricing |
| Claude Code 설치 | https://docs.claude.com/en/docs/claude-code/setup |
| Claude Code + Pro 연결 | https://support.claude.com/en/articles/11145838 |
| HyperFrames | https://github.com/heygen-com/hyperframes · https://hyperframes.studio |
| ffmpeg-skill | https://github.com/kajisho5/ffmpeg-skill |
| motion-skills | https://github.com/iart-ai/motion-skills |
| Impeccable | https://github.com/pbakaus/impeccable · https://impeccable.style |
| UI UX Pro Max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| CapCut 무료/Pro 차이 | https://www.capcut.com/ko-kr/help/capcut-standard-vs-pro |

---

### 이 교안의 시연 결과물 (2026-12-12 제작)
- 포스터: `downloads/광고따라하기_예시_포스터_20261212.png` (2160×2700)
- 릴스: `downloads/광고따라하기_예시_릴스_20261212.mp4` (1080×1920, 6.8초)
- 3장면 요약: `downloads/광고따라하기_예시_릴스_3장면_20261212.png`
