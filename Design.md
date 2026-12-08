# Design.md — Swiss Contrast Pocket (5-Polygon C1 Topology & Modern OKLCH Edition · v1.4)

> **용도:** 반도체 공정 평가 보고서 / 엔지니어링 대시보드 / 개인·의사결정 리포트 및 단일 HTML 오프라인 아카이브  
> **버전:** 1.4.0 (2026-12-08 업데이트)  
> **핵심 기준:** **순백(`#FFFFFF`) 디폴트 + 5대 C1 필렛 폴리곤 패밀리(`ㄱ` · `ㄴ` · `◎ Orbit 단차 음각 웰` · `凸 Tab-Weld` · `╱ Diagonal`) + Modern OKLCH 시맨틱 컬러(`Cobalt #0B5DE7` · `Iris #543EE8` · `Signal Coral #DF3450`) + 밸런스드 타이포(`15.5px` 본문 / `12.5px` 하한선) + 대분류 Category Tab + 하단 접이식 Raw Data 트레이 + 현업 반도체 Wording**

---

## 1. 레이아웃 & 인체공학 5대 원칙

1. **순백(`#FFFFFF`) 베이스 디폴트 + 블러 없는 Crisp Optical Bevel**
   - 최외곽 배경(`--bg-canvas`)은 무조건 `#FFFFFF` 순백을 기본값으로 사용한다 (회색 깔판, 컬러 오라, 모눈 금지).
   - `backdrop-filter: blur` 대신 불투명 미세 그라데이션(`#FFFFFF → #F7F9FC`) + `#CBD5E1` 외곽 키라인(`1.25px`) + 상단 `1px` 순백 하이라이트 + 절제된 그림자(`--shadow-card`)로 선명한 입체감을 만든다.
   - 상단에 요청하지 않은 `인쇄 / PDF`, `CSV 내보내기`, `배경 전환` 버튼을 만들지 않는다.

2. **정밀 튜닝된 타이포그래피 (`px` 고정 · `12.5px` 미만 금지)**
   - 기본 본문 `--font-base: 15.5px`, 표 셀 `--font-sm: 14.5px`, 표 헤더·보조 라벨 `--font-xs: 13.5px`, 소제목 `--font-md: 17.5px`, 섹션 제목 `--font-lg: 20.5px`, 문서 제목 `--font-2xl: 30px`, 포켓 히어로 `--font-hero: 58px`를 사용한다.
   - `<svg><text>` 축 눈금·주석을 포함해 **어떤 텍스트도 `12.5px` 미만으로 쓰지 않는다** (`400 / 500 / 600` 웨이트만 사용, 숫자 `tabular-nums` 필수).

3. **대분류는 반드시 상단 `Category Tab`으로 분리 (1개 탭 = 최대 2~3개 시각 블록)**
   - 큰 분석 주제가 2개 이상일 때 한 페이지에 세로로 길게 나열하지 말고, 헤더 아래 **상단 탭 바(`.cat-tabs`, `role="tablist"`)**로 분리한다.
   - 한 탭 화면에는 핵심 시각 블록을 최대 2~3개까지만 배치해 시각 피로도를 낮춘다.

4. **Summary Table & Raw Data는 하단 기본 접힘 트레이(`.detail-tray`)로 분리**
   - 다열 정량 요약표와 Wafer/Lot별 Raw Data는 메인 화면에 바로 펼쳐두지 않고, 화면 하단의 **기본 접힘(`<details class="detail-tray">`)** 공간에 둔다.
   - 펼쳤을 때 12컬럼 전체 가로폭 + 테이블 헤더 `position: sticky; top: 0` + 내부 `max-height: 360px` 스크롤로 동작하게 구현한다.

---

## 2. 5대 C1 필렛 폴리곤 조형 패밀리 (`v1.4` 핵심 아키텍처)

단조로운 직사각형 카드 나열(AI Slop)을 깨기 위해, 문서의 정보 위상에 맞춰 아래 **5가지 공식 SVG C1 연속 필렛 폴리곤** 중 최적의 조형을 선택하거나 탭별로 조합한다. 모든 폴리곤은 `ResizeObserver`로 실측 DOM 좌표를 읽어 SVG `<path>`를 갱신하며, `<= 960px` 좁은 화면에서는 깔끔한 베벨 카드 스택으로 자동 폴백한다.

| 코드 | 조형 명칭 | 기구학적 특징 (`--poly-gap: 18px` 등간격 유격) | 최적 적용 상황 |
|---|---|---|---|
| **① `ㄱ` Gamma** | `.zone-gamma` (`buildGammaPath`) | 상단 전폭 KPI 바 + 좌측 메인 차트 다리가 오목 필렛(`A r r 0 0 0`)으로 꺾이고 우하단에 스모크 사파이어 포켓 도킹 | Executive Summary + 메인 2D 차트 + 핵심 결론 수치 포켓 |
| **② `ㄴ` Nieun** | `.zone-nieun` (`buildNieunPath`) | 좌측 컨트롤 스템 + 하단 전폭 프로파일 베이스가 `ㄴ`자로 이어지고 우상단 개방 공간에 Small Multiples 배치 | 좌측 파라미터 필터 + 우상단 Wafer Map 그리드 + 하단 Radial Profile |
| **③ `◎` Orbit** *(v1.4 신규)* | `.zone-orbit` (`buildOrbitPath`) | 라이트 플레이트 우측면이 직각 대신 **C1 연속 탄젠트 원형 호(`Ro = R_core + gap`)**로 둥글게 파여 **정원형 사파이어 코어**를 동심원으로 감싸 안음. 코어 내부는 평면 점선이나 장식 점 없이 **`14px` CNC 단차 챔퍼 베젤 + 음각 다이얼 웰(Machined Step Well: 상단 내벽 음영 + 하단 `1.5px` 스페큘러 반사 림)**로 입체감을 표현 | 단일 핵심 달성률(`Spec In 100%` · 총 혜택 · Cpk)을 정밀 렌즈 마운트처럼 부각할 때 |
| **④ `凸` Tab-Weld** *(v1.4 신규)* | `.zone-tabweld` (`buildTabWeldPath`) | 상단 활성 서브탭이 본문 라이트 폴리곤과 **양쪽 C1 오목 액체 목 필렛(`--tabweld-neck-fillet: 14`)**으로 실시간 용접되어 탭 클릭마다 폴리곤 목 위치가 이동 | 한 섹션 안에서 2~3개 비교 뷰(예: `Chamber Matching` ↔ `Lot-to-Lot`, `체크리스트` ↔ `계산기`)를 매끄럽게 전환할 때 |
| **⑤ `╱` Diagonal** *(v1.4 신규)* | `.zone-diagonal` (`buildDiagonalPaths`) | 90° 수직 절단 대신 **C1 원호 탄젠트 필렛이 적용된 사선 파팅라인**을 따라 좌측 라이트 다각형과 우측 역사선 사파이어 다각형이 정확히 `18px` 수직거리(Perpendicular Gap)로 평행 맞물림 | 두 영역(본문 요약 vs 핵심 스펙/손익 판정)에 역동적이고 정밀한 파팅라인 대비를 줄 때 |

---

## 3. 현업 엔지니어링 Wording & 번역투 금지 규칙 (LLM 작성 시 필수 준수)

> **핵심 원칙:** 외국어 기술 문서를 어색하게 직역한 한자어(번역투)를 절대 쓰지 마라. **현업 엔지니어가 매일 입으로 부르는 영어 용어는 영어 그대로 쓰고, 서술어는 짧고 쉬운 한국어로 쓴다.**

### 3-1. 번역투 / 비현업 용어 → 현업 표준 대체 사전

| ❌ 절대 쓰지 말 것 (번역체 · 어색한 한자어) | ✅ 현업 표준 표현 (자연스러운 한·영 혼용) |
|---|---|
| 공정 안전창 / 작동 창 / 규격 창 | **`Process Window`** / **`Spec Window`** |
| 권고 공정 조합 / 권장 방안 / 최적 대안 | **`추천 조합`** / **`추천 조건`** / **`Best Split`** |
| 개별 측정 원장 / 데이터 대장 / 명세표 | **`Raw Data`** / **`Wafer Data`** / **`Summary Table`** |
| 접촉저항 / `Rc` (Contact 공정 맥락) | **`Rcnt`** (필요 시 첫 회에만 `Rcnt (접촉저항)`) |
| 박막 두께 / 캡핑 두께 | **`Cap Thk`** / **`Thk`** |
| 공간 균일도 / 공간 분포 진단 | **`Wafer Map`** / **`Uniformity`** (`WIWNU`) |
| 반경 방향 프로파일 통합 대조 | **`Radial Profile (Center → Edge)`** |
| 설비 간 정합성 / 챔버 편차 분석 | **`Chamber Matching`** / **`Lot-to-Lot 산포`** |
| 전 항목 동시 합격률 / 전수 규격 내 수렴 | **`Spec In 100%`** / **`Spec 만족`** / **`OOS 0건`** |
| 저항 18.2% 절감 ("절감"은 비용 용어) | **`Rcnt -18.2% 감소`** / **`18.2% 개선`** |
| 외곽 치솟음이 평탄화됨 / 현저히 억제됨 | **`Edge 치우침 개선`** / **`Edge 두꺼워짐 해소`** |
| 계측 채널 전환 / 지표 선택기 | **`Parameter`** |

### 3-2. 화면 내 'UI 작동 설명 문구(Self-Referential UI Copy)' 절대 금지

보고서 화면 안에 UI 기능을 설명하거나 조작법을 가르치는 문구를 **절대 텍스트로 적어넣지 마라.** 아이콘(`▸`), 커서(`pointer`), 레이아웃만으로 자명하게 동작해야 한다.

- ❌ 금지 예시:
  - `"클릭하여 펼치기"`, `"단축키 D"`, `"탭을 클릭하여 전환하세요"`
  - `"헤더 고정 스크롤"`, `"좌우로 스크롤하여 확인"`, `"반응형 그리드"`
  - `"셀 마우스오버·클릭 시 좌표 및 실측치 표시"`, `"차트에 커서를 올리면 상세 정보가 나타납니다"`
  - `"DEMO · 가상 데이터 기반 디자인 레퍼런스"` (상단 눈에 띄는 배지로 달지 말 것; 가상 데이터 표기가 필요하면 최하단 푸터에 작은 글씨로만 표기)

---

## 4. 토큰 아키텍처 요약 (`design-tokens.css` · 총 220개 토큰)

| 카테고리 | 토큰 범위 | 용도 |
|---|---|---|
| **1. Surfaces & Pocket** | `--bg-canvas`(`#FFF`), `--surface-0`~`3`, `--card-bevel-bg`, `--pocket-*`(`#8CB8FF` hero) | 순백 바탕 위 Crisp Bevel 패널 및 10% 스모크 사파이어 포켓 |
| **2. 5-Polygon Topologies** | `--poly-fillet`(`20`), `--poly-gap`(`18px`), `--orbit-*`(단차 음각 웰), `--tabweld-*`, `--diag-*` | `ㄱ` · `ㄴ` · `◎ Orbit` · `凸 Tab-Weld` · `╱ Diagonal` 5종 C1 필렛 기하학 규격 |
| **3. Modern OKLCH Semantics** | `--hero`(`#0B5DE7`), `--accent-iris`(`#543EE8`), `--spark`(`#DF3450` Coral), `--success/warning/danger/info` | OKLCH 등명도 전경(`L ≈ 53~56%`) + 등휘도 소프트 배경(`L ≈ 96.8%`) + 보조 Iris & 포인트 Coral |
| **4. OKLCH Data Viz** | `--chart-1`~`8` (무중복 등각 8색), `--wafer-1`~`7` (일정 `ΔL`), `--div-*`, `--chart-usl`(`#DF3450`) | Cobalt · Iris · Coral · Cyan-Mint · Tangerine · Jade · Marigold · Slate 8계열 및 선형 히트맵 |
| **5. Typography** | `--font-min-floor`(`12.5px`), `--font-2xs`(`12.5px`) ~ `--font-hero`(`58px`) | 정밀 튜닝된 `px` 고정 9단계 글자 크기 + 행간 |
| **6. Tabs · Tray · Controls** | `--tab-*`, `--tray-*`(`360px`), `--space-*`, `--container-report`(`1240px`), `--table-*`, `--input-*` | 대분류 카테고리 탭, 하단 접힘 Raw Data 트레이, 테이블·입력 규격 |

---

## 5. AI 에이전트 / LLM 적용 지시문 (복사해서 사용)

```text
Design.md와 design-tokens.css(v1.4)를 기준으로 보고서/대시보드 HTML을 작성하라. process-analysis.html을 시각·조형·워딩 레퍼런스로 삼아라.
1. [순백 & Crisp Bevel] 배경(--bg-canvas)은 순백(#FFFFFF) 디폴트를 유지하고 backdrop-filter 블러를 쓰지 마라. 상단에 인쇄/PDF, CSV 내보내기, 테마 전환 버튼을 넣지 마라.
2. [5대 C1 폴리곤 & 단차 음각 오비트] 직사각형 카드만 단순 나열하지 말고, process-analysis.html의 5가지 공식 SVG C1 필렛 폴리곤(① ㄱ .zone-gamma, ② ㄴ .zone-nieun, ③ ◎ 동심원 단차 음각 웰 .zone-orbit — 내부 점선/장식점 금지, ④ 凸 액체 탭 일체 용접 .zone-tabweld, ⑤ ╱ 사선 탄젠트 파팅라인 .zone-diagonal) 중 콘텐츠 구조에 맞는 조형을 배치하라. 컬러는 Modern OKLCH 시맨틱 토큰(Hero Cobalt #0B5DE7, 보조 Iris #543EE8, 포인트 Signal Coral #DF3450)을 사용하라.
3. [폰트 밸런스] px 고정 타이포 토큰(본문 15.5px, 표 셀 14.5px, 표 헤더/라벨 13.5px)을 사용하고, SVG 축 눈금을 포함해 12.5px 미만의 글씨를 쓰지 마라.
4. [대분류 Tab & 하단 Raw Data 분리] 큰 주제가 2개 이상이면 상단 탭(.cat-tabs)으로 분리하고 탭당 시각 블록은 2~3개로 제한하라. 상세 정량 표와 Raw Data는 화면 하단의 기본 접힘 트레이(<details class="detail-tray">) 안에 배치하라.
5. [현업 Wording 필수] 기술 보고서 작성 시 어색한 직역 번역체('공정 안전창', '권고 공정 조합', '개별 원장', '공간 균일도', '전수 수렴', '저항 절감')를 절대 쓰지 말고, 현업 통용어('Process Window', '추천 조합', 'Raw Data', 'Summary Table', 'Wafer Map', 'Uniformity', 'Chamber Matching', 'Rcnt', 'Cap Thk', 'Spec In / OOS', '감소 / 개선')를 사용하라.
6. [UI 설명 문구 금지] '헤더 고정 스크롤', '클릭하여 펼치기', '마우스오버 시 표시'처럼 UI 작동 방식을 설명하는 문구를 화면에 절대 적지 마라. 외부 CDN 없이 단일 오프라인 HTML로 작성하라.
```
