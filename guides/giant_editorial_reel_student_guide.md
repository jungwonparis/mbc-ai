# GIANT EDITORIAL · 자이언트 에디토리얼 릴스 만들기

**MBC AI 교육 · 실습 교안** — 초현실 스케일 패션 릴스를 클로드 코드 + 무료 도구로 4컷 완성하기

| 항목 | 값 |
|---|---|
| 비율 | 9:16 |
| 해상도 | 1080 × 1920 |
| 프레임 | 30fps |
| 길이 | 13.9초 (4컷 × 3.73초, 14.9초 버전도 가능) |
| 템포 | 129 BPM · 8박마다 컷 |
| 소요 | 60~90분 |
| 비용 | Claude Pro 외 **0원** (무료 도구만 사용) |

![완성 예시 4컷](giant_editorial_example_4cut.jpg)

*4 CUTS · 9:16 · 1080×1920 · 30fps · 13.9s · cut on the beat (129 BPM)*

---

## 00. 먼저, 오늘 만들 결과물

같은 인물, 같은 옷, 같은 모자로 **크기만 뒤집힌 네 장면**입니다. 네 컷 모두 **하나의 카메라 위치**에서 찍힌 것처럼 보이게 만드는 것이 핵심입니다.

이 릴스가 강한 이유는 세 가지입니다.

1. **크기 차이를 숫자로 못박는다** — "거대한 신발"이 아니라 "신발끈이 밧줄처럼 굵고, 사람은 신발 한 켤레 위에 앉을 수 있는 크기".
2. **카메라 앵글은 한 컷에 하나만** — 앵글을 두 개 섞으면("조감+로우앵글") 그림이 뭉개집니다.
3. **사람은 절대 바꾸지 않는다** — 모자·티셔츠 글자·가방·팬츠를 매 프롬프트에 그대로 복사해 넣습니다.

> **이 교안의 원칙** — 기법은 공개된 연출 언어(강제 원근·미니어처·틸트시프트)를 그대로 씁니다. 특정 계정이나 작품을 따라 그리는 것이 아니라, 같은 연출 문법으로 내 사진을 다시 찍는 것입니다. 그래서 결과물에 원작자 표기는 넣지 않습니다.

---

## 01. 4컷 구조 — 네 장면의 역할이 각각 다릅니다

4컷은 "예쁜 사진 네 장"이 아니라 **리듬**입니다. 작게 → 크게 → 크게 → 위에서, 로 번갈아 시선을 흔들어야 3.7초마다 컷이 바뀌어도 지루하지 않습니다.

| 컷 | 장면 | 카메라 | 스케일 앵커(반드시 문장에 넣기) |
|---|---|---|---|
| CUT 01 | 거대한 스니커즈 위에 앉은 미니어처 | 지면 눈높이 극로우앵글 · 28mm | 신발끈 = 밧줄 굵기, 사람 = 신발 한 켤레 위에 앉는 크기 |
| CUT 02 | 유리창 밖에서 들여다보는 거인 | 회의실 안에서 올려다보기 · 24mm | 거인 = 빌딩 높이, 회의실 사람 = 손목만 한 크기 |
| CUT 03 | 거대한 티셔츠·가방 앞을 걷는 미니어처 | 가슴 높이 정면 · 35mm | 옷 주름 = 빌딩 높이, 미니 = 프레임 아래 1/3 |
| CUT 04 | 미니 도시를 손가락 프레임으로 감싼 거인 | 200m 상공 조감 · 24mm + 틸트시프트 | 자동차 = 곤충 크기, 손가락 = 거리 폭 |

CUT 01·04는 미니어처, CUT 02·03은 거인입니다. 작은 것과 큰 것을 번갈아 놓으면 같은 테크닉인데도 네 번 새로 놀랍니다. 네 컷 모두 거인으로 가면 두 번째 컷부터 익숙해집니다.

---

## 02. 준비물 — 무료 기준으로만

수업 계정은 **Claude Pro** 하나면 됩니다. 이미지·영상·편집은 전부 무료 범위에서 끝납니다.

| 도구 | 구분 | 무료로 되는 범위 | 이 릴스에서 하는 일 |
|---|---|---|---|
| **Gemini 앱** (이미지 생성·편집, Nano Banana 3) | 무료 | 구글 계정, 만 18세 이상. 사진을 올려 참고 이미지로 편집 가능. 하루 한도는 앱에 표시 | 내 사진 1~2장으로 4컷 이미지 만들기 |
| **Google Flow** | 무료 (일부 기능 유료) | 구독 없이 하루 50 크레딧. 이미지 하루 20장(1K), Veo 3.1 Lite 10크레딧 → 4·6·8초 720p 클립 하루 5개 | (선택) 컷을 실제 영상으로 움직이기 |
| **CapCut 무료** | 무료 | 컷·분할·속도·자막·무료 효과·무료 음원·1080p 내보내기, 비트 마커 | 9:16 조립, 비트 싱크, 플래시·줌 |
| **Claude Code** | 구독 내 | 추가 결제 없음. 프롬프트·파일 정리·스크립트 작성·검수 | 작업 지휘자 |
| **ffmpeg-skill** (MIT) | 무료 | API 키·계정 없음. 컷·자막·9:16·음량·내보내기 41개 도구 | CapCut 없이 코드로 완성 |
| **HyperFrames** (Apache-2.0) | 무료 | HTML을 프레임 단위로 렌더해 MP4로. Node 22+ · FFmpeg 필요 | 타이틀·컷 라벨을 영상으로 |
| **Impeccable** (Apache-2.0) | 무료 (선택) | 웹 결과물 디자인 점검 | 이 릴스엔 직접 필요 없음 |

### 무료 스킬 설치 명령 (복사해서 터미널에)

```bash
npx ffmpeg-skill setup                                    # FFmpeg + 영상 편집 스킬(41개 도구) 한 번에
claude plugin marketplace add heygen-com/hyperframes       # HyperFrames (HTML → MP4, 무료·상업 이용 가능)
claude plugin install hyperframes@hyperframes
npx impeccable install                                     # (선택) 웹 결과물 디자인 점검 스킬
```

### 무료로 쓸 때 미리 알아둘 세 가지

- Flow 무료 계정은 **한국시간 밤 11시~새벽 2시**(UTC 14~17시)에 영상 생성이 막힐 수 있습니다. 이미지 생성은 계속됩니다.
- 무료 영상은 **720p**입니다. 1080p 업스케일은 구독 기능이라, 마지막에 CapCut에서 1080p 캔버스로 내보내면 됩니다.
- CapCut에서 **왕관(Pro) 아이콘**이 붙은 효과·폰트·템플릿은 편집은 되지만 **내보내기에서 결제창**이 뜹니다. 고를 때 아이콘부터 확인하세요.

### 내 사진 준비 — 결과의 8할

- **정면 얼굴이 잘 보이는 사진 1장** + **전신 사진 1장**. 두 장이면 충분합니다. 많이 넣을수록 AI가 헷갈립니다.
- 얼굴에 그림자가 적고 필터가 덜 들어간 사진. 이미 보정된 사진을 넣으면 AI가 그 보정을 증폭시킵니다.
- 시그니처 착장(모자·티셔츠·가방)이 보이는 사진. 이게 4컷을 하나로 묶는 열쇠입니다.
- 거울 셀카는 **글자가 좌우반전**되어 있습니다. 반드시 "글자는 정방향으로 읽히게" 지정하세요.

---

## 03. 프롬프트 공식

AI는 **앞에 쓴 말에 더 크게 반응**합니다. 카메라 정보를 맨 앞에, 금지 조건을 맨 뒤에 둡니다. 이 순서를 4컷 모두 똑같이 지키면 톤이 통일됩니다.

```
[1 샷 크기] + [2 앵글·카메라 높이] + [3 렌즈] + [4 주체·동작] + [5 스케일 앵커] + [6 환경·빛] + [7 질감·스타일] + [8 금지]

예) full body shot, camera at ground level looking up, 28mm wide lens,
    a miniature woman sitting on the laces of a colossal sneaker,
    the laces as thick as ship ropes, she is the size of the shoe's eyelet,
    city skyline and bright blue sky behind, hard afternoon daylight,
    photorealistic editorial photography, natural skin texture,
    9:16 vertical — no text, no logos, no watermark, no extra fingers
```

### 캐릭터 앵커 — 4컷 프롬프트마다 그대로 복사

이게 인물 일관성의 90%입니다. 아래는 완성 예시의 앵커이니, 대괄호 부분만 내 것으로 바꿔 쓰세요.

**영문**

```
CHARACTER (must stay identical in every cut): a Korean woman, oversized mustard-yellow corduroy baseball cap, long dark wavy hair, an oversized royal-blue crew-neck t-shirt with the word FRIDAY printed in black serif letters across the chest — the text must read left-to-right, not mirrored — dark brown wide-leg trousers, a black leather shoulder bag, minimal make-up, small eyes, round cheeks, one small mole on her left cheek. Do not beautify. Do not slim the face. Do not change her age. Do not change, add or remove any clothing item or accessory.
```

**한글**

```
캐릭터(모든 컷에서 동일하게 유지): 한국 여성, 머스터드 옐로 코듀로이 볼캡, 긴 어두운 웨이브 머리, 가슴에 검정 세리프 글씨로 FRIDAY가 인쇄된 로열블루 오버핏 라운드 티셔츠 — 글자는 좌우반전 없이 왼쪽에서 오른쪽으로 읽혀야 함 — 다크브라운 와이드 팬츠, 검정 가죽 숄더백, 최소한의 메이크업, 작은 눈, 둥근 볼, 왼쪽 볼의 작은 점 하나. 예쁘게 보정하지 말 것. 얼굴을 갸름하게 만들지 말 것. 나이를 바꾸지 말 것. 의상과 소품은 추가·삭제·변경하지 말 것.
```

**앵커에 반드시 들어가야 하는 5가지**: 나이대 · 머리 모양 · 시그니처 모자 · 시그니처 옷(글자까지) · 얼굴의 표식(점·눈매·볼). 이 다섯 개가 매 컷에 있으면 배경이 완전히 달라도 같은 사람으로 읽힙니다.

---

## 04. CUT 01 — 거대한 스니커즈 위의 미니어처

첫 컷은 **가장 작은 사람**으로 시작합니다. 신발을 화면 앞에 크게 두고, 사람을 신발 위에 올려 "내가 이만큼 작다"를 한 장에 보여줍니다.

`지면 눈높이 극로우앵글` · `28mm 와이드` · `f/8 근접 심도` · `맑은 하늘·하드 라이트` · `강제 원근`

**영문**

```
Extreme low-angle photograph taken from ground level, camera 10 cm above the pavement, 28mm wide lens, looking up.
A colossal royal-blue canvas high-top sneaker with a white rubber toe cap and chunky white sole stands in the foreground and dominates the frame; the white laces are as thick as ship ropes, the eyelets are the size of car wheels.
On the lace bridge sits a miniature version of the CHARACTER, knees drawn up, both hands raised in front of her face forming a small rectangular finger frame toward the camera.
Behind her: a dense Manhattan-style skyline of glass towers and a bright blue sky with scattered cumulus clouds.
Forced-perspective scale illusion, the sneaker razor-sharp, the skyline slightly softer, hard afternoon daylight, honest shadows, visible cotton weave and rubber texture, natural skin texture with pores, photorealistic fashion editorial photography, 9:16 vertical composition with clean negative space at the top.
No text, no logos, no watermark, no extra fingers, no plastic skin, no fantasy glow.
```

**한글**

```
바닥 높이(보도에서 10cm)에서 위로 올려다보는 극로우앵글 사진, 28mm 와이드 렌즈.
화면 앞에 흰 고무 토캡과 두툼한 흰 아웃솔이 있는 거대한 로열블루 캔버스 하이탑 스니커즈가 놓여 프레임을 압도한다. 흰 신발끈은 배 밧줄처럼 굵고, 아일렛(끈 구멍)은 자동차 바퀴만 하다.
그 신발끈 위에 캐릭터의 미니어처 버전이 무릎을 세우고 앉아, 두 손을 얼굴 앞에 올려 카메라를 향해 작은 사각형 손가락 프레임을 만든다.
뒤로는 유리 타워가 빽빽한 맨해튼풍 스카이라인, 구름이 흩어진 맑은 파란 하늘.
강제 원근을 이용한 스케일 착시, 스니커즈는 날카롭게, 스카이라인은 살짝 부드럽게, 강한 오후 햇빛과 사실적인 그림자, 면 직물 결·고무 질감이 보이게, 모공이 보이는 자연스러운 피부, 실사 패션 에디토리얼 사진, 9:16 세로 구도에 위쪽은 여백으로 비울 것.
글자 없음, 로고 없음, 워터마크 없음, 손가락 개수 이상 없음, 플라스틱 같은 피부 금지, 판타지 발광 금지.
```

**잘 안 나오면 이 한 줄만 고치세요**

- 스케일이 안 보인다 → "the laces as thick as ship ropes"를 "the sneaker is taller than a three-story building"으로.
- 사람이 인형처럼 나온다 → "realistic proportions" 추가, "doll, toy, figurine" 삭제.
- 얼굴이 바뀐다 → 정면 얼굴만 크롭한 사진을 한 장 더 첨부, "preserve her exact face and small eyes"를 맨 앞에.

---

## 05. CUT 02 — 유리창 밖에서 회의실을 들여다보는 거인

두 번째는 반대로 뒤집습니다. 이번엔 **내가 거인**입니다. 유리창은 크기 비교의 자로 쓰입니다 — 창틀 하나가 몇 미터인지 우리는 이미 알고 있으니까요.

`실내에서 올려다보기` · `24mm 와이드` · `유리 반사` · `냉온 대비` · `미니 군중`

**영문**

```
Photographed from inside a modern glass-walled corporate meeting room, low angle looking up, 24mm wide lens.
A giant version of the CHARACTER — as tall as the skyscraper she stands beside — leans close to the outside of the glass, one hand shading her brow, her face and upper body filling most of the frame. The glass carries faint reflections of the room and two vertical aluminum mullions run across her.
Below her, around a long dark conference table, eight miniature office workers in suits sit with laptops, folders and paper cups, a few of them tilting their heads up toward the window. They are no taller than her wrist.
Cool neutral interior light, warm overcast daylight outside, believable contact points where her hand meets the glass, real concrete, glass, wool and paper texture, natural skin texture, no beautifying, photorealistic advertising editorial photograph, 9:16 vertical.
No text, no logos, no watermark, no extra fingers, no distorted reflections, no giant hands floating without an arm.
```

**한글**

```
현대적인 통유리 회사 회의실 안에서 위로 올려다보는 로우앵글, 24mm 와이드 렌즈.
옆에 선 마천루만큼 큰 캐릭터의 거인 버전이 유리창 바깥에서 몸을 숙이고, 한 손을 이마에 얹어 유리 너머를 들여다본다. 얼굴과 상반신이 프레임 대부분을 채운다. 유리에는 회의실 내부가 희미하게 반사되고, 세로 알루미늄 창틀 두 개가 그녀 위를 지난다.
아래쪽 긴 검은 회의 테이블 주변에 정장을 입은 미니어처 직장인 여덟 명이 노트북·서류·종이컵을 앞에 두고 앉아 있고, 몇 명은 고개를 들어 창을 올려다본다. 그들은 그녀의 손목보다 크지 않다.
차가운 중성 실내광, 바깥은 따뜻한 흐린 낮빛, 손이 유리에 닿는 접점이 자연스럽게, 콘크리트·유리·울·종이 질감이 사실적으로, 모공이 보이는 피부, 보정 금지, 실사 광고 에디토리얼 사진, 9:16 세로.
글자 없음, 로고 없음, 워터마크 없음, 손가락 개수 이상 없음, 반사 왜곡 금지, 팔 없이 떠 있는 거대한 손 금지.
```

**이 컷이 가장 어렵습니다** — 거인 얼굴과 실내 인물을 한 장에 넣으면 AI가 비율을 자주 놓칩니다. "They are no taller than her wrist"처럼 **신체 일부와 비교**하는 문장이 효과적입니다. 그래도 안 되면 두 단계로 나누세요: ① 회의실 사진을 먼저 만들고 → ② 그 사진을 참고 이미지로 넣고 "이 유리창 밖에 거인을 추가"라고 편집 요청.

---

## 06. CUT 03 — 거대한 내 옷 앞을 걷는, 같은 나

**이중 스케일(double scale)** 컷입니다. 같은 사람이 두 번 나옵니다 — 배경을 채운 거대한 나, 그 앞을 걷는 작은 나.

`가슴 높이 정면` · `35mm` · `얕은 심도` · `스튜디오 광` · `텍스트 정방향`

**영문**

```
Camera at chest height, straight-on, 35mm lens.
The frame is filled edge to edge by a colossal version of the CHARACTER's own outfit: the royal-blue t-shirt, its cotton folds as tall as buildings, with FRIDAY printed in black serif letters across the chest and reading correctly left-to-right, and the giant black leather shoulder bag hanging at the right edge, its stitching the width of a hand.
At the bottom center, standing on a polished concrete floor, a miniature version of the CHARACTER in exactly the same cap, t-shirt, trousers and bag walks confidently toward the camera, full body, about one third of the frame height.
Shallow depth of field, soft studio daylight from the left, visible cotton weave, leather grain and concrete sheen, natural skin texture on both figures, identical face and small mole, photorealistic fashion editorial, 9:16 vertical.
No mirrored or reversed text, no misspelled FRIDAY, no logos, no watermark, no extra limbs, no plastic skin.
```

**한글**

```
가슴 높이에서 정면으로, 35mm 렌즈.
프레임을 가득 채운 것은 캐릭터가 실제로 입고 있는 옷의 거대한 버전이다. 로열블루 티셔츠의 면 주름은 빌딩 높이만 하고, 가슴에는 FRIDAY가 검정 세리프로 좌우반전 없이 바르게 인쇄되어 있다. 오른쪽 가장자리에는 거대한 검정 가죽 숄더백이 걸려 있고, 그 박음질 폭이 손 한 뼘만 하다.
아래 중앙, 광택 있는 콘크리트 바닥 위에 같은 모자·티셔츠·팬츠·가방을 한 캐릭터의 미니어처가 카메라를 향해 당당히 걸어온다. 전신, 프레임 높이의 3분의 1 정도 크기.
얕은 심도, 왼쪽에서 들어오는 부드러운 스튜디오 광, 면 직물 결·가죽 결·콘크리트 광이 보이게, 두 인물 모두 모공이 보이는 자연스러운 피부, 동일한 얼굴과 왼쪽 볼의 점, 실사 패션 에디토리얼, 9:16 세로.
글자 좌우반전 금지, FRIDAY 철자 오류 금지, 로고 없음, 워터마크 없음, 팔다리 개수 이상 없음, 플라스틱 피부 금지.
```

**글자에서 가장 많이 실패합니다.** 거울 셀카 원본은 글자가 좌우반전되어 있습니다. 프롬프트에 "reads correctly left-to-right, not mirrored"를 넣고, 결과의 글자를 **확대해서 직접 읽어** 확인하세요. 반전됐다면 그 이미지를 참고로 넣고 "flip only the letters so FRIDAY reads normally, keep everything else identical"로 **글자만 고치는 편집**을 한 번 더 돌립니다.

> 팁: 글자가 잘 안 되면 CUT 03만 **무지 티셔츠**로 만들고 CapCut에서 자막으로 얹는 방법도 있습니다. 릴스에서는 이게 더 안전할 때가 많습니다.

---

## 07. CUT 04 — 미니 도시를 손가락 프레임에 담는 거인

마지막 컷은 **가장 위에서** 내려다봅니다. 세 컷 동안 아래·안·정면이었으니 마지막에 시점을 하늘로 올리면 릴스가 닫히는 느낌이 납니다.

`200m 상공 조감` · `24mm + 틸트시프트` · `미니어처 효과` · `오후 역광` · `매크로 디테일`

**영문**

```
Extreme high angle, camera 200 metres above a sunlit city street, shot straight down, 24mm wide lens with a tilt-shift miniature effect.
Two giant hands enter from the top of the frame: thumb and index finger of each hand form a clean rectangle that frames a miniature street corner — a crosswalk with tiny pedestrians, a café terrace with white parasols, parked cars the size of insects, a corner building with striped awnings, and a delivery van no bigger than a thumbnail.
Above the hands, in the upper third of the frame, the tilted-down face of the giant CHARACTER in her mustard cap looks into the rectangle, calm and curious, partially cut by the top edge of the frame.
Macro-level detail on skin pores, cuticles and nails, warm late-afternoon sunlight, long soft shadows, miniaturization from shallow depth of field, photorealistic advertising editorial photograph, 9:16 vertical.
No text, no logos, no watermark, no extra fingers, no melted hands, no floating buildings.
```

**한글**

```
햇빛 드는 도시 거리 200m 상공에서 곧장 아래로 내려다보는 극단적인 하이앵글, 24mm 와이드 렌즈에 틸트시프트 미니어처 효과.
프레임 위쪽에서 거대한 두 손이 들어온다. 양손의 엄지와 검지가 깔끔한 사각형을 만들어 미니어처 거리 모퉁이를 감싼다 — 작은 보행자가 지나는 횡단보도, 흰 파라솔이 있는 카페 테라스, 곤충만 한 주차 차량, 줄무늬 어닝이 달린 모퉁이 건물, 손톱만 한 택배 밴.
손 위쪽, 프레임 상단 3분의 1에 머스터드 모자를 쓴 거인 캐릭터의 내려다보는 얼굴이 그 사각형 안을 조용하고 호기심 어린 눈으로 들여다보고, 얼굴 일부는 프레임 위쪽 경계에 잘린다.
모공·손톱 각질·손톱까지 보이는 매크로 디테일, 따뜻한 늦은 오후 햇빛과 길게 누운 부드러운 그림자, 얕은 심도로 만든 미니어처 효과, 실사 광고 에디토리얼 사진, 9:16 세로.
글자 없음, 로고 없음, 워터마크 없음, 손가락 개수 이상 없음, 녹아내린 손 금지, 공중에 뜬 건물 금지.
```

**손가락은 AI의 최대 약점입니다.** 생성 후 손만 확대해서 세어 보세요. 계속 틀리면 **손을 화면 밖으로 조금 내보내기**(프레임 위쪽에서 손끝만) — 네모의 반대쪽 두 변은 프레임 경계가 대신해 줍니다.

---

## 08. 인물 일관성 — 네 컷이 '같은 사람'으로 보이게 하는 7원칙

1. **옷과 소품을 고정 목록으로** — 색·소재·디테일까지 앵커에 적고 매 컷에 같은 문장을 붙입니다. "같은 옷"이라고만 쓰면 AI는 매번 다른 옷을 지어냅니다.
2. **얼굴은 정면 클로즈업 한 장으로 고정** — 전신 사진만 넣으면 얼굴이 뭉개집니다. 얼굴만 크게 크롭한 이미지를 함께 넣고 "preserve her exact face"를 문장 맨 앞에.
3. **"보정하지 말 것"을 명시** — AI의 기본값은 예쁘게 만들기입니다. "Do not beautify, do not slim the face, do not change her age"를 빼면 눈이 커지고 턱이 좁아집니다.
4. **한 번에 다섯 컷을 만들지 않기** — CUT 01이 마음에 들면 그 이미지를 참고로 CUT 02를 만듭니다. 대화를 이어가며 편집하면 같은 얼굴이 유지됩니다.
5. **표식(mole·눈매·볼)을 문장에** — 얼굴의 작은 특징이 동일성 판단을 좌우합니다.
6. **글자는 별도로 검수** — 티셔츠 글자가 있는 컷은 확대해서 직접 읽습니다.
7. **실패는 한 변수만 바꿔 재시도** — 얼굴이 바뀌었으면 앵글은 그대로 두고 얼굴 문장만 강화합니다.

**검수 루틴**: 네 컷을 각각 보면 다 비슷해 보입니다. 4컷을 나란히 붙여(콘택트시트) 놓고 얼굴·모자·가방·글자를 한 번에 비교하세요.

**클로드 코드에게 시키는 말**

```
내 사진 2장을 참고로 자이언트 에디토리얼 4컷을 만들 거야. 아래 프롬프트 4개를 순서대로 돌리고,
각 결과를 원본 얼굴과 비교해서 눈매·볼·점이 유지됐는지, 티셔츠 글자가 정방향인지 확인해 줘.
어긋난 컷은 이유를 적고 다시 만들 수 있게 프롬프트를 고쳐서 제안해 줘.
결과 4장은 2×2 콘택트시트로도 만들어 줘.
```

---

## 09. 움직이게 만들기 — 두 가지 길 (둘 다 무료)

### A. 정지컷 + 느린 줌 (0원 · 얼굴 100% 유지) — 수업 기본

이미지를 살짝 확대하거나 옆으로 밀면서 3.7초를 채웁니다. 얼굴이 절대 변하지 않고 크레딧도 들지 않습니다.

- **CapCut**: 클립 선택 → 키프레임 → 시작 100%, 끝 104% 확대. 4컷 모두 같은 방향으로 움직여야 통일됩니다.
- **FFmpeg**: 아래 11장 스크립트가 자동으로 해 줍니다.

### B. Flow로 이미지→영상 (무료 크레딧 · 진짜 움직임)

Google Flow에서 **프레임(첫 이미지)으로 시작**해 4·6·8초 클립을 만듭니다. 무료 계정은 Veo 3.1 Lite 10크레딧 → **하루 5클립**, 4컷에 딱 맞습니다(720p).

**영문**

```
Animate this exact still. Locked-off camera with a very slow push-in, about 3 percent over the whole shot. The woman keeps her exact face, cap and clothing — no morphing, no beautification. Only natural micro-motion: a slight head turn, gentle hair movement in the wind, subtle fabric shifting, clouds drifting slowly in the sky. No new people, no camera shake, no zoom jumps. Photoreal, 9:16.
```

**한글**

```
이 정지 이미지를 그대로 움직여 줘. 카메라는 고정하고 아주 천천히 3퍼센트만 밀어 넣기. 여성의 얼굴·모자·의상은 정확히 그대로 유지 — 변형 금지, 보정 금지. 자연스러운 미세한 움직임만: 살짝 고개를 돌림, 바람에 머리카락이 흔들림, 옷자락이 미세하게 움직임, 하늘의 구름이 천천히 흐름. 새로운 사람 금지, 카메라 흔들림 금지, 갑작스러운 줌 금지. 실사, 9:16.
```

> **영상 생성의 위험** — 영상 모델은 얼굴을 조금씩 다른 사람으로 바꿔 놓습니다. 그래서 B로 갈 때는 ① 한 컷만 먼저 테스트 ② 얼굴이 유지되면 나머지 ③ 조금이라도 변하면 A로 되돌리기. A는 얼굴이 변할 확률이 0입니다.

---

## 10. 비트 싱크 — 129 BPM · 8박마다 컷 (CapCut 무료)

컷이 음악의 박에 정확히 떨어지면 영상이 갑자기 "잘 만든 것"처럼 들립니다. 129 BPM이면 **8박 = 약 3.72초**, 4컷이면 14.9초가 딱 맞습니다.

| BPM | 1박 | 4박(1마디) | 8박(2마디) | 30fps 프레임 | 4컷 길이 |
|---|---|---|---|---|---|
| **129** | 0.465초 | 1.860초 | **3.721초** | 112 프레임 | **14.9초** |
| 120 | 0.500초 | 2.000초 | 4.000초 | 120 프레임 | 16.0초 |
| 128 | 0.469초 | 1.875초 | 3.750초 | 113 프레임 | 15.0초 |

계산: 1박 = 60 ÷ BPM. 129 BPM → 0.465초. 8박 = 3.72초. 3.72 × 30 = 111.6 → **112프레임**.

### 컷 타임라인

| 컷 | 시작 | 길이 | 프레임 | 움직임 |
|---|---|---|---|---|
| CUT 01 | 0.000초 | 3.733초 | 0 – 111 | 아주 느린 푸시인 |
| CUT 02 | 3.733초 | 3.733초 | 112 – 223 | 살짝 위로 팬 |
| CUT 03 | 7.467초 | 3.733초 | 224 – 335 | 천천히 아래로 틸트다운 느낌 |
| CUT 04 | 11.200초 | 3.733초 | 336 – 447 | 살짝 풀백 |

합계 14.93초. 완성 예시(13.9초)처럼 짧게 끝내려면 **마지막 컷을 2.73초(11.200 → 13.93초)**로 끊으세요. 마지막 컷만 짧으면 오히려 여운이 생깁니다.

### CapCut 순서

1. **새 프로젝트 · 9:16** — 해상도 1080×1920, 프레임 30fps.
2. **음악 먼저** — 영상보다 음악이 먼저. 첫 박이 0초에서 시작하는 곡(인스타 자동재생에 유리).
3. **비트 마커** — 음악 클립 선택 → Beats(박자) → Auto-generate. 노란 마커가 찍힙니다.
4. **마커 보정** — 자동 마커는 하이햇에 붙어 촘촘할 때가 있습니다. 첫 강박을 찾아 Add beat로 정확히 한 번 찍고 그 지점부터 셉니다.
5. **4컷 배치 · 각 112프레임** — 타임라인을 최대한 확대해서 마커와 클립 경계를 1~2프레임 안으로.
6. **플래시 1프레임** — 각 컷 시작에 흰색 1프레임. 2프레임 이상이면 깜빡임으로 보입니다.
7. **줌 펀치** — 컷 시작에 키프레임, 3~4%만 확대했다가 0.3초 안에 복귀.
8. **속도는 100% 유지** — 길이는 자르는 방식으로 맞춥니다.
9. **내보내기 1080p · 30fps** — 결제 안내가 뜨면 Pro 효과가 섞인 것이니 왕관 아이콘을 무료로 교체.

**소리 크기**: 인스타·유튜브·틱톡은 **-14 LUFS** 근처로 재생합니다. 그보다 크면 플랫폼이 눌러 오히려 납작해집니다. CapCut에서는 피크가 0에 닿지 않게 조금 낮추고, FFmpeg는 아래 `loudnorm`을 쓰세요.

---

## 11. FFmpeg — 코드로 한 번에 (무료 · 로컬 · 워터마크 없음)

아래 스크립트는 **실제로 실행해 검증한 것**입니다. 결과는 9:16 1080×1920 · 30fps · 448프레임 · 14.93초. `cut1~4.jpg`와 `music.mp3`만 있으면 됩니다.

**가장 쉬운 길**: `npx ffmpeg-skill setup` 한 줄로 FFmpeg와 스킬이 함께 설치됩니다. 그다음 클로드 코드에게:

```
cut1.jpg~cut4.jpg와 music.mp3로 9:16 1080x1920 30fps, 각 컷 112프레임(129BPM 8박)으로 비트에 맞춰 자르고,
컷마다 1프레임 흰 플래시와 3% 줌 펀치를 넣어서 릴스를 만들어 줘.
음량은 -14 LUFS로 맞추고 faststart로 저장해.
```

```bash
#!/usr/bin/env bash
# 자이언트 에디토리얼 · 9:16 1080x1920 · 30fps · 129BPM(8박=112프레임)
set -e
FPS=30; FRAMES=112; W=1080; H=1920
i=0
for img in cut1.jpg cut2.jpg cut3.jpg cut4.jpg; do
  i=$((i+1))
  ffmpeg -hide_banner -loglevel error -y -i "$img" \
    -f lavfi -i "color=c=white:s=${W}x${H}:r=${FPS}:d=4" \
    -filter_complex "[0:v]scale=1620:2880:flags=lanczos,zoompan=z='1+0.00042*on':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=${FRAMES}:s=${W}x${H}:fps=${FPS},format=yuv420p[b];[b][1:v]overlay=enable='eq(n\,0)'[v]" \
    -map "[v]" -frames:v ${FRAMES} -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p "clip${i}.mp4"
  echo "file 'clip${i}.mp4'" >> list.txt
done
ffmpeg -hide_banner -loglevel error -y -f concat -safe 0 -i list.txt -c copy silent.mp4
ffmpeg -hide_banner -loglevel error -y -i silent.mp4 -i music.mp3 \
  -filter_complex "[1:a]atrim=0:14.93,asetpts=PTS-STARTPTS,loudnorm=I=-14:TP=-1.5:LRA=11[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -ar 48000 -movflags +faststart -shortest final.mp4
ffprobe -v error -show_entries format=duration -show_entries stream=codec_name,width,height,avg_frame_rate -of default=nw=1 final.mp4
```

실행은 `bash reel.sh`. 윈도우는 PowerShell에서 바로 안 되므로 **클로드 코드에게 "이 스크립트를 PowerShell용으로 바꿔서 실행해 줘"**라고 하면 됩니다.

| 부분 | 하는 일 | 바꿔도 되는 값 |
|---|---|---|
| `scale=1620:2880` | 1.5배 업스케일로 줌을 매끄럽게(계단현상 방지) | 그대로 |
| `zoompan=z='1+0.00042*on'` | 프레임마다 0.042% 확대 → 112프레임에 약 4.7% | 0.00042 |
| `d=112` | 한 이미지를 112프레임(3.73초)으로 | BPM이 다르면 이 숫자만 |
| `overlay=enable='eq(n,0)'` | 클립 첫 프레임만 흰색(플래시) | `lt(n,2)`면 2프레임 |
| `concat` | 4클립 무손실 연결 | — |
| `loudnorm=I=-14:TP=-1.5` | 음량을 -14 LUFS로 | -14 유지 권장 |
| `-movflags +faststart` | 업로드 후 바로 재생 | 그대로 |

**음량 2패스 (정확히 -14 LUFS)**

```
ffmpeg -i music.mp3 -af "atrim=0:14.93,loudnorm=I=-14:TP=-1.5:LRA=11:print_format=json" -f null -
```
출력된 input_i / input_tp / input_lra / input_thresh 값을 넣어 두 번째 패스:
```
-af "atrim=0:14.93,loudnorm=I=-14:TP=-1.5:LRA=11:measured_I=-24.05:measured_TP=-18.06:measured_LRA=0.00:measured_thresh=-34.05:offset=0:linear=true"
```

**결과 확인**

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,nb_frames -of default=nw=1 final.mp4
ffprobe -v error -show_entries format=duration -of default=nw=1 final.mp4
ffmpeg -hide_banner -i final.mp4 -af loudnorm=print_format=summary -f null - 2>&1 | tail -8
```

---

## 12. 자주 막히는 10가지

| 증상 | 원인 | 해결 |
|---|---|---|
| 스케일이 안 느껴진다 | "거대한"이라는 형용사만 씀 | 양쪽 크기를 비교 대상으로 — "신발끈이 밧줄 굵기", "자동차가 곤충만 함" |
| 얼굴이 다른 사람이 된다 | 보정 금지 문장 없음 / 참고 사진이 전신뿐 | "Do not beautify…" + 얼굴 클로즈업 크롭 추가 |
| 티셔츠 글자가 거꾸로 | 거울 셀카 원본 | "reads left-to-right, not mirrored" + 글자만 고치는 편집 1회 |
| 손가락이 6개 | 손이 주 피사체 | 손 일부를 프레임 밖으로 빼거나 손을 작게 |
| 장면이 뭉개진다 | 앵글 2개를 섞음 | 한 컷에 앵글 하나. 프레임·앵글·렌즈 중 하나만 바꿔 재시도 |
| 인물이 인형 같다 | 장난감 어휘가 섞임 | "doll, toy, figurine" 삭제, "realistic proportions" 추가 |
| 컷과 음악이 어긋난다 | 눈대중으로 맞춤 | 비트 마커 + 112프레임 고정, 타임라인 확대 |
| CapCut 내보내기에서 결제창 | Pro 효과·폰트·템플릿 | 왕관 아이콘을 무료로 교체, 1080p 확인 |
| Flow에서 영상이 안 만들어짐 | 무료 계정 피크 시간 | 23:00~02:00 피하기. 그 시간엔 이미지만 |
| 영상으로 만들었더니 얼굴이 변함 | 영상 모델의 한계 | 정지컷 + 줌(A안)으로 전환 |

---

## 13. 올리기 전 체크리스트

- [ ] 4컷 모두 같은 사람으로 보인다 (모자·티셔츠·가방·얼굴 점)
- [ ] 티셔츠 글자가 정방향이고 철자가 맞다
- [ ] 각 컷의 스케일 대비가 한눈에 읽힌다
- [ ] 손가락 개수·팔·다리에 이상이 없다
- [ ] 컷 순서가 작게 → 크게 → 크게 → 위에서 로 리듬이 있다
- [ ] 컷 전환이 박자에 떨어진다 (3.73초 간격)
- [ ] 플래시가 1프레임이고 거슬리지 않는다
- [ ] 해상도 1080×1920 · 30fps · 길이 13.9~14.9초
- [ ] 소리가 찢어지지 않고, 첫 프레임부터 음악이 시작된다
- [ ] 워터마크·로고·타사 상표가 없다
- [ ] 내 사진(또는 사용 허락받은 사진)만 썼다
- [ ] 음원 이용 조건을 확인했다

---

## 14. 저작권·표기 — 안전하게 올리는 법

- **기법은 참고, 결과물은 내 것.** 강제 원근·미니어처·틸트시프트는 널리 쓰이는 사진 연출 언어입니다. 다른 사람의 영상을 그대로 재현하는 것이 아니라 같은 문법으로 내 사진을 다시 찍는 것이므로, 결과물에 원작자 표기를 넣지 않습니다.
- **얼굴은 본인 것만.** 타인 사진은 초상권 문제가 생깁니다. 가족·지인 사진은 본인 동의를 받은 것만.
- **브랜드 로고를 만들지 마세요.** 실제 신발·가방 로고가 그대로 나오면 상표 문제가 될 수 있습니다. "no logos"를 넣고, 로고가 보이면 그 컷만 다시.
- **음원.** CapCut 무료 음원은 앱 안에서 상업적 사용 가능 여부가 표시됩니다. 인스타 릴스는 플랫폼 음원을 쓰는 것이 가장 안전합니다.
- **AI 생성 표시.** 인스타그램이 AI 콘텐츠에 자동 표시를 붙일 수 있습니다. 숨기지 말고 그대로 두세요. 광고·협찬이면 광고 표시도 함께.

---

### 다음 단계 — 같은 문법으로 다른 것도

거대 커피잔 옆에 앉은 미니 / 계단 난간에 걸터앉은 미니와 거인 / 책상 위 미니 도시 / 신문지 위에 선 거인 / 지하철 손잡이를 잡은 미니 / 거대 손바닥 위에 서 있는 미니. **장면만 바꾸고 앵글·스케일 앵커·앵커 문장은 그대로** 쓰면 됩니다. 한 시리즈로 6편을 만들면 계정의 톤이 잡힙니다.

---

*GIANT EDITORIAL · 자이언트 에디토리얼 릴스 실습 교안 · MBC AI 교육*
*클로드 코드 + 무료 도구 기준으로 작성했습니다. 화면 구성과 무료 사용량은 각 서비스 사정에 따라 바뀔 수 있으니, 수업 당일 앱에 표시되는 값을 기준으로 확인하세요.*
