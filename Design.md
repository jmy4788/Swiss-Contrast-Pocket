# Design.md — Swiss Contrast Pocket (Precision Wording & Ergonomic Tab Edition · v1.3)

> **용도:** 반도체 공정 평가 보고서 / 엔지니어링 대시보드 / 회의 공유 및 단일 HTML 오프라인 아카이브  
> **버전:** 1.3.0 (2026-12-05 업데이트)  
> **핵심 기준:** **순백(`#FFFFFF`) 디폴트 + 밸런스드 타이포(`15.5px` 본문 / `12.5px` 하한선) + 대분류 Category Tab + 하단 접이식 Raw Data 트레이 + 현업 반도체 Wording (중국어권 LLM 번역투·UI 설명충 문구 전면 금지)**

---

## 1. 레이아웃 & 인체공학 5대 원칙

1. **순백(`#FFFFFF`) 베이스 디폴트 + 블러 없는 Crisp Optical Bevel**
   - 최외곽 배경(`--bg-canvas`)은 무조건 `#FFFFFF` 순백을 기본값으로 사용한다 (회색 깔판, 컬러 오라, 모눈 금지).
   - `backdrop-filter: blur` 대신 불투명 미세 그라데이션(`#FFFFFF → #F7F9FC`) + `#CBD5E1` 외곽 키라인 + 상단 `1px` 순백 하이라이트 + 절제된 그림자(`--shadow-card`)로 선명한 입체감을 만든다.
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

## 2. 현업 반도체 Wording & 번역투 금지 규칙 (매우 중요 — Kimi 등 다국어 모델 필수 준수)

> **핵심 원칙:** 중국어·영어 기술 문서를 직역한 어색한 한자어(번역투)를 절대 쓰지 마라. **현업 엔지니어가 매일 입으로 부르는 영어 용어는 영어 그대로 쓰고, 서술어는 짧고 쉬운 한국어로 쓴다.**

### 2-1. 번역투 / 비현업 용어 → 현업 표준 대체 사전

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

### 2-2. 화면 내 'UI 작동 설명 문구(Self-Referential UI Copy)' 절대 금지

보고서 화면 안에 UI 기능을 설명하거나 조작법을 가르치는 문구를 **절대 텍스트로 적어넣지 마라.** 아이콘(`▸`), 커서(`pointer`), 레이아웃만으로 자명하게 동작해야 한다.

- ❌ 금지 예시:
  - `"클릭하여 펼치기"`, `"단축키 D"`, `"탭을 클릭하여 전환하세요"`
  - `"헤더 고정 스크롤"`, `"좌우로 스크롤하여 확인"`, `"반응형 그리드"`
  - `"셀 마우스오버·클릭 시 좌표 및 실측치 표시"`, `"차트에 커서를 올리면 상세 정보가 나타납니다"`
  - `"DEMO · 가상 데이터 기반 디자인 레퍼런스"` (상단 눈에 띄는 배지로 달지 말 것; 가상 데이터 표기가 필요하면 최하단 푸터에 작은 글씨로만 표기)

---

## 3. 토큰 아키텍처 요약 (`design-tokens.css` · 총 195개 토큰)

| 카테고리 | 토큰 범위 | 용도 |
|---|---|---|
| **1. Surfaces & Pocket** | `--bg-canvas`(`#FFF`), `--surface-0`~`3`, `--card-bevel-bg`, `--pocket-*` | 순백 바탕 위 Crisp Bevel 패널 및 10% 스모크 사파이어 포켓 |
| **2. Typography** | `--font-min-floor`(`12.5px`), `--font-2xs`(`12.5px`) ~ `--font-hero`(`58px`) | 정밀 튜닝된 `px` 고정 9단계 글자 크기 + 행간 |
| **3. Category Tabs** | `--tab-bar-*`, `--tab-height`(`40px`), `--tab-font-size`(`14.5px`), `--tab-active-*` | 대분류 카테고리 탭 내비게이션 토큰 |
| **4. Raw Data Tray** | `--tray-*`, `--tray-max-h`(`360px`), `--cognitive-max-blocks`(`3`) | 기본 접힘 하단 Summary / Raw Data 트레이 |
| **5. Status & Data Viz** | `--hero`, `--success/warning/danger/info`, `--chart-1`~`8`, `--wafer-*`, `--div-*`, `--chart-usl/lsl/ucl/lcl` | 5종 상태, 단일 포커스, 8색 다계열, 히트맵, SPC 관리·규격선 |
| **6. Layout & Controls** | `--space-*`, `--container-report`(`1240px`), `--container-dashboard`(`1480px`), `--table-*`, `--input-*` | 리포트/대시보드 폭, 테이블(`11px×13px`), 입력·툴팁 |

---

## 4. AI / 사내 LLM (Kimi 3.0 · Codex 등) 적용 지시문 (복사해서 사용)

```text
Design.md와 design-tokens.css(v1.3)를 기준으로 보고서/대시보드 HTML을 작성하라. process-analysis.html을 시각·구조·워딩 레퍼런스로 삼아라.
1. [순백 & Crisp Bevel] 배경(--bg-canvas)은 순백(#FFFFFF) 디폴트를 유지하고 backdrop-filter 블러를 쓰지 마라. 상단에 인쇄/PDF, CSV 내보내기, 테마 전환 버튼을 넣지 마라.
2. [폰트 밸런스] px 고정 타이포 토큰(본문 15.5px, 표 셀 14.5px, 표 헤더/라벨 13.5px)을 사용하고, SVG 축 눈금을 포함해 12.5px 미만의 글씨를 쓰지 마라.
3. [대분류 Tab & 하단 Raw Data 분리] 큰 주제가 2개 이상이면 상단 탭(.cat-tabs)으로 분리하고 탭당 시각 블록은 2~3개로 제한하라. 상세 정량 표와 Raw Data는 화면 하단의 기본 접힘 트레이(<details class="detail-tray">) 안에 배치하라.
4. [현업 반도체 Wording 필수] 중국어/영어 직역 번역체('공정 안전창', '권고 공정 조합', '개별 원장', '공간 균일도', '전수 수렴', '저항 절감')를 절대 쓰지 마라. 대신 현업 통용어('Process Window', '추천 조합', 'Raw Data', 'Summary Table', 'Wafer Map', 'Uniformity', 'Chamber Matching', 'Rcnt', 'Cap Thk', 'Spec In / OOS', '감소 / 개선')를 자연스럽게 사용하라.
5. [UI 설명 문구 금지] '헤더 고정 스크롤', '클릭하여 펼치기', '마우스오버 시 표시'처럼 UI 작동 방식을 설명하는 문구를 화면에 절대 적지 마라. 외부 CDN 없이 단일 오프라인 HTML로 작성하라.
```
