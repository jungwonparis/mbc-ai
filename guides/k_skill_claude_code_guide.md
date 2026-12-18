# K-스킬 설치·실습 교안 — 클로드 코드로 한국 생활 스킬 쓰기

> 윈도우 11 + VS Code + 클로드 코드 · Claude Pro 구독 + 무료 오픈소스(MIT) · 2026-12-15 기준
> 짝 문서: `k_skill_claude_code_guide.html` (화면 예시·복사 버튼·체크리스트 포함)

K-스킬은 클로드 코드에 한국 서비스·공공데이터를 붙여 주는 **스킬(SKILL.md) 묶음**입니다. 설치하면 “로또 최신 회차”,
“신림역 몇 분 뒤”, “이 문장 맞춤법” 같은 말을 알아듣고 공식 사이트나 공공데이터를 직접 조회해 정리합니다.
코딩 스킬이 아니라 **생활 조회·정리 스킬**이 대부분이고, **135개 중 120개는 API 키 없이 바로** 실행됩니다.

| 오늘 하는 일 | 내용 | 시간 |
| --- | --- | --- |
| 1단계 | K-스킬이 무엇인지, 프롬프트·CLAUDE.md·MCP·SKILL.md 차이 | 10분 |
| 2단계 | VS Code에서 `C:\Users\EZ\kproject` 만들고 설치 | 20분 |
| 3단계 | 로또 · 지하철/KTX · 한국어 윤문·맞춤법 실습 | 30분 |
| 4단계 | 내 관심 스킬 2개 + 내 스킬 만들기 + 스킬 탐색 | 40분 |

---

## 0. 준비물

| 준비물 | 확인 방법 | 없으면 |
| --- | --- | --- |
| VS Code + 클로드 코드 | 터미널에 `claude` 입력해 실행되는지 | 클로드 코드 설치 먼저 |
| Node.js 18 이상 | `node -v` → v18 이상 | nodejs.org에서 LTS 설치 후 터미널 재시작 |
| Claude Pro 구독 | 클로드 코드 로그인 상태 | 구독 필요(스킬 설치·실행 자체는 무료) |
| 인터넷 | — | 학교망에서 `npx`가 막히면 설치 방법 A 사용 |

> KTX 시간표 스킬만 **Python 3.11 이상 + uv**를 추가로 씁니다. 실행할 때 안내가 나오면 그대로 따르면 됩니다.

---

## 1. K-스킬 한눈에 보기

- 스킬 **135개**, 카테고리 **21개**
- 그중 **120개가 무료·무인증**(공용 프록시·공개 페이지), 준비 필요한 것 **11개**, 결제·수수료가 붙는 것 **6개**(일부는 두 배지가 함께 붙습니다)
- 라이선스 **MIT** — 수업·개인 사용 무료, 재배포 시 고지 유지

### 1-1. 프롬프트 vs CLAUDE.md vs MCP vs SKILL.md

| 구분 | 무엇인가 | 어디에 저장 | 언제 발동 | 예 |
| --- | --- | --- | --- | --- |
| **프롬프트** | 그때그때 적는 말 | 저장 안 됨 | 내가 입력한 순간 | “이번 주 금요일 서울→부산 KTX 5개만” |
| **CLAUDE.md** | 우리 프로젝트 규칙 | 작업 폴더 루트의 `CLAUDE.md` | 매 세션 시작 때 항상 | “보고서는 표로, 날짜는 2026-12-15 형식” |
| **MCP** | 외부 서비스 연결선 | 앱·프로젝트 설정(서버 주소) | 연결된 도구를 부를 때 | 법령 MCP, 마이리얼트립 MCP |
| **SKILL.md** | 실행 설명서 한 장 | 스킬 폴더의 `SKILL.md` | `/k-skill:이름` 또는 상황이 맞을 때 | `lotto-results` → 동행복권 조회 절차 |

**한 줄 정리 —** 프롬프트는 *말*, CLAUDE.md는 *규칙*, MCP는 *연결*, SKILL.md는 *기술(技術)*. 오늘 설치하는 K-스킬은 네 번째입니다.

### 1-2. API 키 없이 바로 쓰는 무료 TOP 10

| # | 스킬 | 하는 일 | 이렇게 말해 보세요 |
| --- | --- | --- | --- |
| 1 | `lotto-results` | 로또 당첨번호·내 번호 대조 | “1254회 당첨번호랑 내 번호 6개 비교해줘” |
| 2 | `seoul-subway-arrival` | 서울 지하철 실시간 도착 | “신림역 지하철 몇 분 뒤에 와?” |
| 3 | `railway-timetable` | KTX 공식 시간표 조회 | “금요일 서울→부산 KTX 오전 것만” |
| 4 | `korea-weather` | 기상청 단기·초단기 예보 | “내일 서울 오후 날씨 어때?” |
| 5 | `k-schoollunch-menu` | 학교 급식 식단 | “○○초등학교 오늘 급식 뭐야?” |
| 6 | `library-book-search` | 도서관 소장·대출 여부 | “‘역사’ 책 우리 동네 도서관에 있나?” |
| 7 | `korean-holiday-calendar` | 공휴일·국경일·절기 | “12월 공휴일 알려줘” |
| 8 | `joseon-sillok-search` | 조선왕조실록 검색 | “세종 때 훈민정음 기록 찾아줘” |
| 9 | `korean-humanizer` | AI 티 나는 글 윤문 | “이 글 AI 티 안 나게 다듬어줘” |
| 10 | `korean-spell-check` | 한국어 맞춤법 검사 | “이 문장 맞춤법 검사해줘” |

### 1-3. 배지 읽는 법

| 배지 | 뜻 |
| --- | --- |
| 🟢 무료 | 설치 후 바로 실행. 공용 프록시나 공개 페이지를 쓰고 내 키를 넣지 않음 |
| 🟡 준비 필요 | 내 API 키나 계정 로그인이 필요(대부분 무료 발급) |
| 💳 결제·수수료 | 예약·발급 단계에서 실제 결제가 붙을 수 있음 |
| 🖥 macOS 전용 | 윈도우에서는 실행되지 않음 |

> 원본 README에는 134개로 적혀 있지만 2026-12-15 현재 저장소의 스킬 폴더는 **135개**입니다. 이 교안은 135개 기준입니다.

### 1-4. 전체 135개 스킬 목록

### 이동·교통·여행 (18)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:railway-timetable` | 철도 통합 시간표 조회 | 🟢 무료 |
| `/k-skill:express-bus-booking` | 고속버스 예매 | 💳 결제·수수료 |
| `/k-skill:intercity-bus-booking` | 시외버스 예매 | 💳 결제·수수료 |
| `/k-skill:flight-ticket-search` | 항공권 가격 조회 | 🟢 무료 |
| `/k-skill:myrealtrip-search` | 마이리얼트립 MCP 검색 | 🟢 무료 |
| `/k-skill:mofa-travel-safety` | 외교부 해외안전·여행경보 조회 | 🟢 무료 |
| `/k-skill:foresttrip-vacancy` | 자연휴양림 빈 객실 조회 — 자연휴양림 계정(아이디·비밀번호) 필요 | 🟡 준비 필요 💳 결제·수수료 |
| `/k-skill:seoul-subway-arrival` | 서울 지하철 도착정보 조회 | 🟢 무료 |
| `/k-skill:seoul-bike` | 서울 따릉이 실시간 대여소 조회 | 🟢 무료 |
| `/k-skill:seoul-density` | 서울 실시간 혼잡도 조회 | 🟢 무료 |
| `/k-skill:korean-transit-route` | 한국 대중교통 길찾기 | 🟢 무료 |
| `/k-skill:kakao-map` | 카카오맵 장소·자동차 길찾기 | 🟢 무료 |
| `/k-skill:highway-traffic-status` | 고속도로 교통량·소통·CCTV 조회 | 🟢 무료 |
| `/k-skill:komsa-ferry-info` | KOMSA 연안여객선 정보 조회 | 🟢 무료 |
| `/k-skill:cheap-gas-nearby` | 근처 가장 싼 주유소 찾기 | 🟢 무료 |
| `/k-skill:parking-lot-search` | 근처 공영주차장 찾기 | 🟢 무료 |
| `/k-skill:ev-charger-nearby` | 전기차 충전소 위치·상태 조회 | 🟢 무료 |
| `/k-skill:subway-lost-property` | 지하철 분실물 조회 | 🟢 무료 |

### 부동산·주택 (9)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:real-estate-search` | 한국 부동산 실거래가 조회 | 🟢 무료 |
| `/k-skill:housing-official-price` | 한국 주택 공시가격 조회 | 🟢 무료 |
| `/k-skill:housing-subscription-reference` | 민영주택 청약가점·예치금 기준 조회 | 🟢 무료 |
| `/k-skill:gongsijiga-search` | 개별공시지가 조회 | 🟢 무료 |
| `/k-skill:building-register-search` | 건축물대장 표제부 조회 | 🟢 무료 |
| `/k-skill:lh-notice-search` | LH 청약 공고문 조회 | 🟢 무료 |
| `/k-skill:sh-notice-search` | SH 청약·주택 공고문 조회 | 🟢 무료 |
| `/k-skill:court-auction-notice-search` | 법원 경매 부동산 매각공고 조회 | 🟢 무료 |
| `/k-skill:daangn-realty-search` | 당근부동산 검색 | 🟢 무료 |

### 법률·공공 (9)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-law-search` | 한국 법령 검색 | 🟢 무료 |
| `/k-skill:korean-patent-search` | 한국 특허 정보 검색 — KIPRIS Plus API 키 필요(무료 발급) | 🟡 준비 필요 |
| `/k-skill:korean-privacy-terms` | 한국 개인정보처리방침·이용약관 자동 생성 | 🟢 무료 |
| `/k-skill:iros-registry-automation` | 등기부등본 자동화 — 인터넷등기소 로그인·수수료 결제 필요 | 🟡 준비 필요 💳 결제·수수료 |
| `/k-skill:corporate-registration-consulting` | 법인등기 신청 컨설팅 | 🟢 무료 |
| `/k-skill:court-payment-order-assistant` | 지급명령 신청 보조 | 🟢 무료 |
| `/k-skill:assembly-bill-vote-search` | 국회 의안·표결 조회 | 🟢 무료 |
| `/k-skill:gov-overseas-trip-report` | 공무국외출장 보고서 조회 | 🟢 무료 |
| `/k-skill:sharenuri-facility-search` | 공유누리 공공시설 검색 | 🟢 무료 |

### 사업·상권·세무 (11)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:nts-business-registration` | 사업자등록정보 확인 | 🟢 무료 |
| `/k-skill:biz-health-check` | 사업자 실사 종합 | 🟢 무료 |
| `/k-skill:national-pension-workplace` | 국민연금 가입 사업장 조회 | 🟢 무료 |
| `/k-skill:nts-tax-delinquency` | 국세 체납 명단공개 검색 | 🟢 무료 |
| `/k-skill:fsc-corporate-info` | 금융위 기업기본정보 조회 | 🟢 무료 |
| `/k-skill:localdata-business-status` | 인허가 영업상태 조회 | 🟢 무료 |
| `/k-skill:store-longevity-radar` | 장수 점포 레이더 | 🟢 무료 |
| `/k-skill:korean-jangbu-for` | 한국 사업자 장부 자동화 | 🟢 무료 |
| `/k-skill:popbill` | 팝빌 업무 API — 팝빌 링크ID·시크릿키 필요(사업자, 사용량 과금) | 🟡 준비 필요 |
| `/k-skill:naver-ad-performance` | 네이버 검색광고 성과 조회 — 네이버 검색광고 계정·키 필요 | 🟡 준비 필요 |
| `/k-skill:kakao-sync-signup` | 카카오싱크 간편가입 설정 | 🟢 무료 |

### 정부지원·조달 (8)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:kstartup-search` | 창업진흥원 K-Startup 조회 | 🟢 무료 |
| `/k-skill:government-support-survey` | 정부지원 전수조사 | 🟢 무료 |
| `/k-skill:g2b-order-plan-search` | 나라장터 발주계획 검색 | 🟢 무료 |
| `/k-skill:g2b-sanctioned-supplier` | 부정당제재업체 조회 | 🟢 무료 |
| `/k-skill:d2b-notice-search` | 국방전자조달 공고 조회 | 🟢 무료 |
| `/k-skill:s2b-notice-search` | S2B 학교장터 공고 조회 | 🟢 무료 |
| `/k-skill:boim-business-search` | 보임 업체·입찰 찾기 | 🟢 무료 |
| `/k-skill:ev-subsidy-status` | 전기차 보조금 현황 조회 | 🟢 무료 |

### 채용·일자리 (4)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:jobkorea-talent-search` | 잡코리아 인재검색 — 잡코리아 기업회원 로그인 필요 | 🟡 준비 필요 |
| `/k-skill:saramin-talent-search` | 사람인 인재풀 검색 — 사람인 기업회원 로그인 필요 | 🟡 준비 필요 |
| `/k-skill:job-posting-match` | 이력서 기반 채용공고 매칭 | 🟢 무료 |
| `/k-skill:daangn-jobs-search` | 당근알바 검색 | 🟢 무료 |

### 금융·투자·경제통계 (11)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-stock-search` | 한국 주식 정보 조회 | 🟢 무료 |
| `/k-skill:korean-bond-search` | 한국 채권 종목 조회·비교 | 🟢 무료 |
| `/k-skill:k-dart` | 금감원 DART 전자공시 조회 — DART OpenAPI 키 필요(무료 발급) | 🟡 준비 필요 |
| `/k-skill:company-analysis` | 국내·해외 기업분석 | 🟢 무료 |
| `/k-skill:toss-investment` | 토스증권 조회 | 🟢 무료 |
| `/k-skill:daishin-report-search` | 대신증권 리포트 조회 | 🟢 무료 |
| `/k-skill:kosis-stats` | 국가데이터처 KOSIS 통계 조회 | 🟢 무료 |
| `/k-skill:bok-ecos-stats` | 한국은행 ECOS 경제통계 조회 | 🟢 무료 |
| `/k-skill:government-bond-analysis` | 한·미 국채시장 분석 | 🟢 무료 |
| `/k-skill:multi-asset-morning-briefing` | 멀티에셋 모닝 브리핑 | 🟢 무료 |
| `/k-skill:market-event-impact` | 사건별 시장반응 리서치 | 🟢 무료 |

### 건강·의료 (6)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:emergency-room-beds` | 근처 응급실 병상 상태 확인 | 🟢 무료 |
| `/k-skill:nhis-care-checkup-search` | 장기요양·건강검진기관 조회 | 🟢 무료 |
| `/k-skill:mfds-drug-safety` | 의약품 안전 체크 | 🟢 무료 |
| `/k-skill:kpic-drug-search` | 약학정보원 의약품 검색 | 🟢 무료 |
| `/k-skill:mfds-food-safety` | 식품 안전 체크 | 🟢 무료 |
| `/k-skill:animal-pharmacy-search` | 동물약국·동물용의약품 취급 약국 조회 | 🟢 무료 |

### 쇼핑·중고거래 (11)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:coupang-product-search` | 쿠팡 상품 검색 | 🟢 무료 |
| `/k-skill:danawa-price-search` | 다나와 최저가 비교 | 🟢 무료 |
| `/k-skill:market-kurly-search` | 마켓컬리 상품 조회 | 🟢 무료 |
| `/k-skill:daiso-product-search` | 다이소 상품 조회 | 🟢 무료 |
| `/k-skill:olive-young-search` | 올리브영 검색 | 🟢 무료 |
| `/k-skill:ohou-today-deal` | 오늘의집 오늘의딜 조회 | 🟢 무료 |
| `/k-skill:bunjang-search` | 번개장터 검색 | 🟢 무료 |
| `/k-skill:daangn-used-goods-search` | 당근 중고거래 검색 | 🟢 무료 |
| `/k-skill:daangn-cars-search` | 당근중고차 검색 | 🟢 무료 |
| `/k-skill:consumer-price-safety-search` | 소비자 가격·리콜정보 조회 — 아직 키·메뉴 매핑을 검증하는 초안(draft) 상태 | 🟡 준비 필요 |
| `/k-skill:delivery-tracking` | 택배 배송조회 | 🟢 무료 |

### 먹거리·주류 (5)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:kamis-food-price` | KAMIS 농수축산물 가격 조회 | 🟢 무료 |
| `/k-skill:kakao-bar-nearby` | 근처 술집 조회 | 🟢 무료 |
| `/k-skill:hola-poke-yeoksam` | 올라포케 역삼 포케 | 🟢 무료 |
| `/k-skill:bccard-eatpl-search` | BC카드 eat.pl 맛집 검색 | 🟢 무료 |
| `/k-skill:heyyumi` | 헤이유미 예약 가능한 맛집 검색·식당 예약 — 구글 로그인(heyyumi) 필요 | 🟡 준비 필요 💳 결제·수수료 |

### 스포츠·경기 (5)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-marathon-schedule` | 한국 마라톤 일정 조회 | 🟢 무료 |
| `/k-skill:kbo-results` | KBO 경기 결과 조회 | 🟢 무료 |
| `/k-skill:kbl-results` | KBL 경기 결과 조회 | 🟢 무료 |
| `/k-skill:kleague-results` | K리그 경기 결과 조회 | 🟢 무료 |
| `/k-skill:lck-analytics` | LCK 경기 분석 | 🟢 무료 |

### 문화·역사·여가 (6)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-cinema-search` | 영화관 검색 | 🟢 무료 |
| `/k-skill:ticket-availability` | 공연 일정·잔여석 조회 | 💳 결제·수수료 |
| `/k-skill:kopis-performance-search` | KOPIS 공연 조회 | 🟢 무료 |
| `/k-skill:lotto-results` | 로또 당첨 확인 | 🟢 무료 |
| `/k-skill:joseon-sillok-search` | 조선왕조실록 검색 | 🟢 무료 |
| `/k-skill:korean-heritage-search` | 국가유산 검색·행사 조회 | 🟢 무료 |

### 종교 (1)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:religious-facility-search` | 종교시설 찾기 | 🟢 무료 |

### 교육·장학·학술 (4)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-scholarship-search` | 장학금 검색 및 조회 | 🟢 무료 |
| `/k-skill:k-schoollunch-menu` | 학교 급식 식단 조회 | 🟢 무료 |
| `/k-skill:library-book-search` | 도서관 도서 조회 | 🟢 무료 |
| `/k-skill:keris-academic-search` | KERIS/RISS 학술자료 검색 — RISS 검색 키 필요(비영리 기관·대학만 발급) | 🟡 준비 필요 |

### 뉴스·정보·리서치 (4)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:naver-news-search` | 네이버 뉴스 검색 | 🟢 무료 |
| `/k-skill:hankookilbo-news` | 한국일보 뉴스 조회 | 🟢 무료 |
| `/k-skill:naver-blog-research` | 네이버 블로그 리서치 | 🟢 무료 |
| `/k-skill:geeknews-search` | 긱뉴스 조회 | 🟢 무료 |

### 한국어·글쓰기 (5)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-spell-check` | 한국어 맞춤법 검사 | 🟢 무료 |
| `/k-skill:korean-humanizer` | 한국어 AI 윤문 | 🟢 무료 |
| `/k-skill:korean-slang-writing` | 한국어 유행어 글쓰기 | 🟢 무료 |
| `/k-skill:korean-middle-korean` | 한국 중세 국어풍 변환 | 🟢 무료 |
| `/k-skill:korean-character-count` | 한국어 글자 수 세기 | 🟢 무료 |

### 날씨·환경 (4)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korea-weather` | 한국 날씨 조회 | 🟢 무료 |
| `/k-skill:seoul-weather-risk` | 서울 기상 위험 시간대 조회 | 🟢 무료 |
| `/k-skill:fine-dust-location` | 사용자 위치 미세먼지 조회 | 🟢 무료 |
| `/k-skill:han-river-water-level` | 한강 수위 정보 조회 | 🟢 무료 |

### 생활·기타 (6)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:korean-holiday-calendar` | 한국 공휴일·특일 조회 | 🟢 무료 |
| `/k-skill:zipcode-search` | 우편번호 검색 | 🟢 무료 |
| `/k-skill:household-waste-info` | 생활쓰레기 배출정보 조회 | 🟢 무료 |
| `/k-skill:public-restroom-nearby` | 근처 공중화장실 찾기 | 🟢 무료 |
| `/k-skill:donation-place-search` | 기부처 조회 | 🟢 무료 |
| `/k-skill:kakaotalk-mac` | 카카오톡 Mac 아카이브 검색 | 🖥 macOS 전용 |

### 개발자·문서 도구 (4)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:hwp` | HWP 문서 조회/변환 | 🟢 무료 |
| `/k-skill:rhwp-edit` | HWP 문서 편집 | 🟢 무료 |
| `/k-skill:rhwp-advanced` | HWP 레이아웃·IR 디버깅 | 🟢 무료 |
| `/k-skill:kr-whois-lookup` | KR WHOIS 조회 | 🟢 무료 |

### 운세·작명 (2)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:saju-fortune` | 사주 운세 풀이 | 🟢 무료 |
| `/k-skill:naming-house` | 작명소 | 🟢 무료 |

### 공통 설정·관리 (2)

| 스킬 | 하는 일 | 준비 |
| --- | --- | --- |
| `/k-skill:k-skill-setup` | K-스킬 공통 설정 | 🟢 무료 |
| `/k-skill:k-skill-cleaner` | K-스킬 클리너 | 🟢 무료 |

---

## 2. VS Code 폴더 준비 & K-스킬 설치

폴더는 **VS Code 화면에서 손으로** 만들고, 명령은 **통합 터미널**에서만 씁니다.

### Step 1. `C:\Users\EZ` 열고 `kproject` 폴더 만들기

1. VS Code → 왼쪽 위 **탐색기** → **폴더 열기** → `C:\Users\EZ` 선택
2. 탐색기 상단 **새 폴더** 아이콘 → 이름 `kproject` → Enter
3. 왼쪽 트리에 `EZ` 아래 `kproject`가 보이면 성공

> 폴더 이름은 반드시 `kproject`. 경로가 다르면 뒤 명령이 그대로 실행되지 않습니다.

### Step 2. `kproject` 우클릭 → 통합 터미널에서 열기

탐색기에서 `kproject`에 마우스를 올리고 **오른쪽 클릭** → **통합 터미널에서 열기**.
아래쪽 PowerShell의 경로가 `C:\Users\EZ\kproject`인지 확인합니다.

### Step 3. `claude` 실행

```powershell
claude
```

클로드 코드가 지금 폴더를 작업 폴더로 잡고 시작합니다.

```text
╭──────────────────────────────────────────╮
│ ✻ Welcome to Claude Code                 │
│   cwd: C:\Users\EZ\kproject             │
╰──────────────────────────────────────────╯
>
```

### Step 4. K-스킬 설치 — A 또는 B 중 **하나만**

**방법 A · 플러그인 마켓플레이스 (추천)** — 클로드 코드 입력창에 한 줄씩:

```text
/plugin marketplace add NomaDamas/k-skill
/plugin install k-skill@k-skill
```

설치 후 스킬은 `/k-skill:<스킬이름>` 으로 호출합니다. 예: `/k-skill:lotto-results`.
`/k-skill:`까지만 쳐도 스킬 이름 목록이 뜹니다.

**방법 B · 필요한 스킬만 npx로 설치** — VS Code 터미널(PowerShell)에서:

```powershell
# 스킬 하나만
npx --yes skills add NomaDamas/k-skill --skill lotto-results -g

# 전체 135개
npx --yes skills add NomaDamas/k-skill --all -g

# 설치 가능한 목록
npx --yes skills add NomaDamas/k-skill --list
```

| 구분 | 방법 A · 플러그인 | 방법 B · npx |
| --- | --- | --- |
| 설치 범위 | 전체 135개 한 번에 | 고른 스킬만(또는 `--all`) |
| 호출 | `/k-skill:이름` 직접 호출 | “로또 결과 알려줘”처럼 말로 요청 |
| 업데이트 | `/plugin` 화면에서 갱신 | `npx -y @nomadamas/k-skill@0 update` |
| 준비물 | 클로드 코드만 | Node.js 18+(`npx`) |
| 추천 | 수업·처음 설치 | 필요한 것만 쓰는 개인 PC |

> **둘 다 하면 같은 스킬이 두 벌**이 됩니다. 하나만 하세요.
> 학교망에서 `npx`가 막히면 방법 A로 설치하면 됩니다.

### Step 5. 첫 호출로 확인 — 12월 공휴일

```text
/k-skill:korean-holiday-calendar 2026년 12월 공휴일 알려줘
```

12월 25일(금) 성탄절이 공휴일로 나오면 설치 성공입니다. (12월 31일은 공휴일이 아닙니다.)

### 설치 체크리스트

- [ ] VS Code 탐색기에서 `C:\Users\EZ`를 열었다
- [ ] `kproject` 폴더를 만들었다
- [ ] kproject에서 통합 터미널을 열고 경로를 확인했다
- [ ] `claude`로 클로드 코드가 실행됐다
- [ ] `/plugin` 설치 후 `/k-skill:` 목록이 떴다
- [ ] 12월 공휴일 조회로 첫 실행에 성공했다

---

## 3. 강사와 함께하는 실습 3

프롬프트는 복사해서 그대로 붙여 넣습니다. 결과 숫자·시간은 조회 시점에 따라 달라지므로 **형식**을 보세요.

### 실습 1. 로또 당첨번호 조회와 내 번호 대조

```text
/k-skill:lotto-results

1254회 당첨번호와 보너스 번호를 알려주고,
내 번호 7, 12, 24, 33, 39, 41이 몇 등인지 계산해줘.
```

결과 예시(2026-12-12 추첨, 제1254회):

- 당첨번호 **24 · 33 · 36 · 39 · 41 · 43**, 보너스 **23**
- 1등 20명 · 14억6,506만원 / 2등 74명 · 6,599만원 / 3등 3,058명 · 159만원
- 내 번호 4개 일치(24·33·39·41) → **4등 50,000원**

포인트:
1. 회차를 모르면 “최신 회차”, 특정 회차는 “1254회”처럼 숫자로.
2. 내 번호 6개를 주면 일치 개수·등수까지 계산. 3개=5등 5,000원, 4개=4등 50,000원은 고정.
3. 입력한 번호는 저장되지 않습니다.

### 실습 2. 서울 지하철 실시간 도착 & KTX 시간표

**2-1. 신림역 도착정보**

```text
/k-skill:seoul-subway-arrival

신림역에 지하철이 몇 분 뒤에 오는지 알려줘. 4개까지.
```

결과 예시:

| 호선 | 방면 | 도착 |
| --- | --- | --- |
| 2호선 | 내선순환 · 시청·성수 방면 | 2분 후 |
| 2호선 | 외선순환 · 사당·강남 방면 | 5분 후 |
| 신림선 | 샛강 방면 | 4분 후 |
| 신림선 | 서울대벤처타운 방면 | 9분 후 |

> 실시간 값이라 몇 초 만에 바뀝니다. 역명 표기가 다르면 결과가 비어 있을 수 있으니 “신림”처럼 역명만 주세요.

**2-2. 서울 → 부산 KTX 시간표**

```text
/k-skill:railway-timetable

이번 금요일(12월 18일) 서울 → 부산, 오전 7시부터 낮 12시 사이 KTX를
5개만 시간·소요시간·열차번호까지 표로 정리해줘.
```

결과 예시(형식):

| 열차 | 출발 | 도착 | 소요 |
| --- | --- | --- | --- |
| KTX 101 | 07:00 | 09:30 | 2시간 30분 |
| KTX 103 | 07:30 | 10:02 | 2시간 32분 |
| KTX 105 | 08:00 | 10:35 | 2시간 35분 |
| KTX 107 | 08:30 | 11:03 | 2시간 33분 |
| KTX 109 | 09:00 | 11:33 | 2시간 33분 |

> **조회 전용**입니다. 코레일 공식 **계획 시간표**를 읽으므로 지연·잔여석은 나오지 않고 예약·결제도 하지 않습니다.
> KTX 시간표는 Python 3.11+와 uv를 추가로 사용합니다.

### 실습 3. 한국어 AI 윤문 & 맞춤법 검사

**3-1. AI 티 나는 글 다듬기**

```text
/k-skill:korean-humanizer

아래 글에서 AI 티 나는 부분을 먼저 짚고, 의미는 그대로 두고
사람이 쓴 글처럼 다듬어줘. 300자 안쪽으로.

[아래에 내 글 붙여넣기]
```

Before → After 예시:

- Before: “본 사업은 지역 상권 활성화를 위한 종합적 접근의 일환으로, 다양한 이해관계자들의 협력을 통해 시너지 효과를 창출하는 것을 목표로 하고 있습니다. 이를 통해 지역 경제의 지속 가능한 발전에 기여할 수 있을 것으로 기대됩니다.”
- After: “이 사업은 동네 상권을 살리려고 시작했습니다. 가게, 주민, 지자체가 함께 움직이면 효과가 커집니다. 작지만 오래 가는 변화를 목표로 합니다.”
- 짚인 흔적: 과도한 명사화(“종합적 접근의 일환으로”), 번역투(“~를 통해”), 마무리 상투구(“기대됩니다”)

**3-2. 맞춤법 검사**

```text
/k-skill:korean-spell-check

아래 문장 맞춤법 검사하고, 바뀐 곳은 원문 → 교정안으로 보여줘.

왠지 않되요. 회의는 내일로 미루어 지고, 참석자 명단은 따로 보내 드릴께요.
```

| 원문 | 교정안 | 이유 |
| --- | --- | --- |
| 않되요 | 안 돼요 | 띄어쓰기·활용 |
| 미루어 지고 | 미뤄지고 | 피동 활용 |
| 드릴께요 | 드릴게요 | 어미 표기 |

> 맞춤법 검사는 문장을 **외부 교정 서비스로 전송**합니다. 이름·전화번호·계약 내용은 가리거나 떼어 내고 검사하세요.
> 윤문은 문체만 고칩니다. 숫자·인용은 직접 대조하세요.

---

## 4. 학생 개별 실습 미션 3단계

### 미션 1. 관심 분야 무료 스킬 2개 실행 (10분)

하나는 `/k-skill:이름`으로 직접 호출하고, 다른 하나는 **말로만** 요청해 클로드가 스킬을 찾는지 확인합니다.

| 스킬 | 이렇게 말해 보세요 |
| --- | --- |
| `korea-weather` | “내일 서울 오후 날씨랑 강수확률 알려줘” |
| `k-schoollunch-menu` | “서울특별시교육청 관내 ○○초등학교 오늘 중식 식단 알려줘” |
| `library-book-search` | “‘한국사’ 책을 우리 동네 공공도서관에서 빌릴 수 있는지 찾아줘” |
| `joseon-sillok-search` | “세종대왕 때 훈민정음 관련 기사 3건만 찾아줘” |
| `korean-holiday-calendar` | “2027년 1월 공휴일과 연휴 알려줘” |

제출: 실행 화면 캡처 2장 + 한 줄 소감(“어디에 쓸 것 같은지”).

### 미션 2. 내 스킬 만들기 — CLAUDE.md + SKILL.md (20분)

`C:\Users\EZ\kproject` 안에 VS Code로 파일 2개를 만듭니다.

```text
C:\Users\EZ\kproject
├─ CLAUDE.md
└─ .claude\
   └─ skills\
      └─ my-report\
         └─ SKILL.md
```

> `.claude`는 점으로 시작하는 폴더입니다. 윈도우 탐색기에서는 숨김으로 보일 수 있지만 VS Code 탐색기에는 그대로 나옵니다.

만드는 순서 — ① **kproject** 우클릭 **새 폴더** → `.claude` ② `.claude` 안에 `skills` ③ 그 안에 `my-report`
④ **my-report** 우클릭 **새 파일** → `SKILL.md` ⑤ 맨 위 **kproject**에 `CLAUDE.md`

**① CLAUDE.md — 내 작업 규칙**

```markdown
# 나의 작업 규칙

- 항상 한국어 존댓말로 쓴다.
- 결과는 표로 먼저 보여 주고, 설명은 그다음에 붙인다.
- 날짜는 2026-12-15 형식으로 쓴다.
- 모르는 값은 추측하지 말고 "확인 필요"로 표시한다.
- 파일로 저장할 때는 kproject 안에만 만든다.
```

**② `.claude\skills\my-report\SKILL.md` — 내 스킬 설명서**

```markdown
---
name: my-report
description: 내 주간 보고서 양식으로 보고서를 만든다. "주간 보고서", "my-report"라고 할 때 사용한다.
---

# 주간 보고서 만들기

1. 기간과 이번 주 핵심 일 3개를 먼저 묻는다.
2. 아래 형식으로 정리한다.

## 이번 주 한 일
- (3줄)

## 다음 주 계획
- (2줄)

## 도움이 필요한 일
- (1줄)

3. 저장할 때는 reports/YYYY-MM-DD-weekly.md 로 만든다.
```

**③ 확인**

```text
/my-report

이번 주(12월 15일~19일) 주간 보고서를 만들어줘.
핵심 일은 K-스킬 설치, 로또·지하철 실습, 내 스킬 만들기야.
```

- `---` 사이의 **name·description**이 “언제 이 스킬을 쓸지”를 정합니다. 설명이 분명할수록 잘 불려 나옵니다.
- 파일을 새로 만들었으면 클로드 코드를 한 번 껐다 켜거나 새 세션에서 확인하세요. 안 나오면 파일 위치(`.claude\skills\my-report\SKILL.md`)와 파일 이름 대소문자를 확인하세요.

제출: 탐색기 캡처(파일 2개 보이게) + 내 스킬로 만든 보고서 캡처.

### 미션 3. 무료 스킬 더 찾아보기 (10분)

| 어디서 | 무엇을 |
| --- | --- |
| 클로드 코드 `/plugin` | 마켓플레이스에서 스킬·플러그인 검색, 설치한 k-skill 업데이트 |
| skillsmp.com | 웹에서 스킬 검색·비교, 상세 페이지의 SKILL.md 원문 읽기 |

고르는 기준:

| 기준 | 확인 |
| --- | --- |
| 쓰는 사람이 많은가 | 설치 수·Star·최근 업데이트 |
| 무엇을 요구하는가 | API 키, 로그인, 브라우저 제어, 파일 접근 |
| 무엇을 하는가 | SKILL.md 첫 문단(언제 쓰는지), 스크립트 목록 |
| 믿을 수 있는가 | 라이선스 표기, 코드가 읽히는지, 낯선 서버로 보내는지 |

> 스킬은 내 파일과 계정에 접근할 수 있습니다. 출처가 불분명하면 **SKILL.md와 스크립트를 읽어 보기 전에는 설치하지 마세요.**

제출: 고른 스킬 1개 — 이름, 하는 일, 요구하는 것, 설치 여부와 이유(3줄).

### 최종 제출 체크리스트

- [ ] 미션 1 — 무료 스킬 2개 실행 캡처 + 한 줄 소감
- [ ] 미션 2 — `CLAUDE.md`·`.claude\skills\my-report\SKILL.md` 만들고 보고서 생성
- [ ] 미션 3 — 새 스킬 1개 조사(이름·용도·요구사항·설치 여부)
- [ ] 캡처 3장을 한 폴더에 `이름_미션번호.png`로 정리

---

## 부록 A. 명령어 모음

| 하고 싶은 일 | 명령 |
| --- | --- |
| 클로드 코드 시작 | `claude` |
| 마켓플레이스 추가 | `/plugin marketplace add NomaDamas/k-skill` |
| K-스킬 전체 설치 | `/plugin install k-skill@k-skill` |
| 스킬 호출 | `/k-skill:스킬이름` |
| 스킬 하나만 설치 | `npx --yes skills add NomaDamas/k-skill --skill lotto-results -g` |
| 전체 설치(npx) | `npx --yes skills add NomaDamas/k-skill --all -g` |
| 설치 가능한 목록 | `npx --yes skills add NomaDamas/k-skill --list` |
| K-스킬 도구 업데이트 | `npx -y @nomadamas/k-skill@0 update` |
| 클로드 코드 업데이트 | `claude update` |
| 현재 폴더 확인 | `Get-Location` (macOS·Linux는 `pwd`) |
| Node 버전 확인 | `node -v` |

## 부록 B. 막혔을 때

| 증상 | 해결 |
| --- | --- |
| `claude`를 찾을 수 없음 | VS Code 터미널 닫고 다시 열기 → 클로드 코드 재설치 후 재부팅 |
| `npx`를 찾을 수 없음 | Node.js 18 LTS 설치 → **터미널 새로 열기** |
| `/plugin` 명령이 안 보임 | `claude update`로 최신 버전 업데이트 |
| `/k-skill:` 목록이 비어 있음 | `/plugin`에서 설치 상태 확인 → 세션 재시작 |
| “일일 호출건수”·500 오류 | 공용 프록시 하루 한도. 잠시 뒤 다시, 또는 다른 스킬로 진행 |
| 결과가 비어 있음 | 역명·학교명 표기 확인(‘신림역’보다 ‘신림’), 날짜 형식 확인 |
| 한글이 깨짐 | PowerShell에서 `chcp 65001`, VS Code 터미널 인코딩 UTF-8 |
| 말로는 스킬이 안 불림 | `/k-skill:이름`으로 직접 호출, description이 상황과 맞는지 확인 |

## 부록 C. 라이선스와 출처

- **K-스킬**은 MIT 라이선스 오픈소스입니다. 수업·개인 사용은 무료, 결과물 배포 시 라이선스 고지를 유지하세요.
- 조회 결과의 원출처는 각 기관입니다 — 동행복권, 코레일, 서울교통공사, 기상청, 나이스(NEIS), 도서관정보나루 등.
  수업 자료에 인용할 때는 출처와 조회 시점을 함께 적으세요.
- 예약·결제·발급이 이어지는 스킬은 본인 확인과 결제를 직접 해야 합니다.
- 이 문서의 숫자·시간은 형식을 보여 주기 위한 예시이며, 실제 값은 실행 시점에 확인하세요.

---

*K-스킬 설치·실습 교안 · MBC AI 교육 · 2026-12-15 기준. 화면 구성·스킬 목록·무료 사용량은 서비스 사정에 따라 바뀔 수 있습니다.*
