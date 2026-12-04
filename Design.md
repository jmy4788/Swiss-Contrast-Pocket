# Design.md — Swiss Contrast Pocket (Ergonomic Tab & Crisp Bevel Edition · v1.2)

> **용도:** 반도체 공정 평가 보고서 / 다중 지표 엔지니어링 대시보드 / 회의 공유 및 단일 HTML 오프라인 아카이브  
> **버전:** 1.2.0 (2026-12-05 업데이트)  
> **핵심 조형 & UX:** **순백(`#FFFFFF`) 디폴트 + +2pt 고가독성 타이포(`13px` 하한선) + 대분류 Category Tab + 3계층 인체공학 정보 분리(하단 접이식 세부 데이터 트레이)**

---

## 1. v1.2 인체공학 & 조형 6대 절대 원칙 (반드시 준수)

1. **+1.5~2pt 상향된 고가독성 타이포그래피 (`px` 고정 · `13px` 미만 절대 금지)**
   - 사내 QHD/4K 모니터 및 회의실 화면 공유 환경을 기준으로 전 구간 글자 크기를 상향하고, 루트 `rem` 축소 버그가 발생하지 않도록 `px` 단위로 고정했다.
   - **최소 하한선(`--font-min-floor: 13px`)**: `<svg><text>` 축 눈금·주석·배지를 포함한 **문서 내 어떤 텍스트도 `13px` 미만(`9~11px`)으로 작성하지 않는다.**
   - 기본 본문 `--font-base: 16.5px`, 표 데이터 셀 `--font-sm: 15px`, 표 헤더·캡션 `--font-xs: 14px`, 소제목 `--font-md: 18.5px`, 섹션 결론 `--font-lg: 21.5px`, 문서 제목 `--font-2xl: 32px`, 포켓 히어로 `--font-hero: 60px`를 사용한다 (`400 / 500 / 600` 웨이트만 사용, `tabular-nums` 필수).

2. **대분류 카테고리는 반드시 상단 `Category Tab`으로 분리 (세로 나열 금지)**
   - 보고서나 대시보드의 큰 분석 주제·카테고리가 **2개 이상**일 때(예: `01 핵심 결론 · 공정창` | `02 300mm 공간 균일도` | `03 Lot · 설비 산포 비교`) 한 페이지에 세로로 길게 쌓지 말고, 반드시 문서 헤더 바로 아래 **상단 대분류 탭 바(`.cat-tabs`, `role="tablist"`, `--tab-*` 토큰)**로 분리한다.
   - 탭 전환 시 선택된 카테고리 패널만 표시하여 시선 분산을 차단한다 (`ResizeObserver` 또는 `requestAnimationFrame`으로 탭 전환 시 폴리곤 외곽선 즉시 동기화).

3. **인지 부하 예산제 (1개 탭 = 최대 2~3개 핵심 시각 블록만 노출)**
   - 한 탭 화면 안에 차트·카드·표를 4~6개씩 한꺼번에 우겨넣지 않는다 (`--cognitive-max-blocks: 3`).
   - 기본 화면(Glance & Explore 계층)에는 **① 한 줄 결론 헤드라인 + ② 핵심 시각화 1~2개 + ③ 핵심 KPI 포켓(숫자 3~4개 이내)**만 배치하고 충분한 순백 여백을 남긴다.

4. **세부 정량 표·원장 데이터는 '하단 접이식 세부 데이터 트레이(`.detail-tray`)'로 분리**
   - 다열 정량 요약표(평균±σ, 규격 마진, 이탈률)와 개별 Wafer/Lot 측정 원장 같은 고밀도 숫자 데이터는 메인 화면에 바로 펼쳐두지 않고, 화면 하단의 **기본 접힘(Default Collapsed) 확장형 트레이(`<details class="detail-tray">`)** 안에 격리한다.
   - **인체공학적 이유**:
     1. *초기 시각 피로도 제거*: 평소에는 높이 `56px`의 요약 바만 보여 그래프 패턴 파악을 방해하지 않는다.
     2. *전체 가로폭(12-Col) 확보*: 우측 좁은 사이드바와 달리 펼쳤을 때 가로 스크롤 없이 8~10열 공정 표를 한눈에 비교할 수 있다.
     3. *요요 스크롤 방지(Zero Yo-Yo Scroll)*: 트레이 내부에 `max-height: 360px; overflow-y: auto`와 `position: sticky; top: 0` 테이블 헤더를 적용해, **위쪽 차트를 화면에 띄워둔 채 아래 표만 스크롤하며 시선 이동만으로 수치를 대조**할 수 있다.

5. **순백(`#FFFFFF`) 베이스 디폴트 + 블러 없는 Crisp Optical Bevel**
   - 최외곽 배경(`--bg-canvas`)은 무조건 `#FFFFFF` 순백 디폴트를 유지한다 (회색 배경·파란 오라·모눈 패턴 금지).
   - `backdrop-filter: blur(...)`나 `text-shadow` 발광을 쓰지 않고, 불투명 포슬린 미세 그라데이션(`#FFFFFF → #F7F9FC`) + `#CBD5E1` 외곽 키라인 + 상단 `1px` 순백 베벨 하이라이트 + 절제된 2단 그림자(`--shadow-card`)로 선명한 입체감을 만든다.

6. **불필요한 상단 유틸리티 버튼(인쇄/PDF, CSV 내보내기, 테마 토글) 생성 금지**
   - 사용자가 명시적으로 요청하지 않은 한 상단에 `인쇄`, `CSV 내보내기`, `배경 전환` 버튼을 넣지 않는다. 꼭 필요한 범위 필터(Lot/Chamber 등)만 헤더 우측에 조용한 인라인 셀렉트(`--control-h-sm: 34px`)로 둔다.

---

## 2. 3계층 인체공학 정보 구조 (3-Tier Ergonomic IA)

```
[ 문서 상단 Masthead ]  제목(32px) + 1줄 핵심 결론(16.5px) + 우측 조용한 범위 필터(Lot/Chamber)
          │
[ 1. Macro Navigation ] 상단 대분류 Category Tabs (.cat-tabs · 44px 높이 · 15.5px)
          ├── Tab 01: 핵심 결론 · 공정 안전창  ──► ㄱ Bevel 폴리곤(2D 공정창) + 10% 네이비 포켓
          ├── Tab 02: 300mm 공간 균일도        ──► ㄴ Bevel 폴리곤(채널 진단 + 통합 반경 곡선) + 4-Up Wafer 컷아웃
          └── Tab 03: Lot · 설비 산포 비교     ──► 표준 모듈러 Bevel 카드 2열 그리드 (.mod-card)
          │
[ 2. Deep-Dive Tray ]   하단 접이식 세부 데이터 트레이 (<details class="detail-tray"> · 기본 닫힘)
                        └── 펼침 시: [Split별 정량 요약표 | Wafer 24매 개별 원장] (고정 헤더 + 360px 내부 스크롤)
```

---

## 3. 완비된 토큰 아키텍처 요약 (`design-tokens.css` · 총 195개 토큰)

| 카테고리 | 토큰 범위 | 용도 |
|---|---|---|
| **1. Surfaces & Pocket** | `--bg-canvas`(`#FFF`), `--surface-0`~`3`, `--card-bevel-bg`, `--pocket-*` | 순백 바탕 위 Crisp Bevel 패널 및 10% 스모크 사파이어 포켓 |
| **2. Ergonomic Typography** | `--font-min-floor`(`13px`), `--font-2xs`(`13px`) ~ `--font-hero`(`60px`) | +2pt 상향된 `px` 고정 9단계 글자 크기 + 5단계 행간 |
| **3. Category Tabs** | `--tab-bar-*`, `--tab-height`(`44px`), `--tab-active-*` | 대분류 카테고리 탭 내비게이션 전용 토큰 |
| **4. Detail Tray** | `--tray-*`, `--tray-max-h`(`360px`), `--cognitive-max-blocks`(`3`) | 기본 접힘 하단 세부 데이터 트레이 및 인지 부하 한도 |
| **5. Status & Data Viz** | `--hero`, `--success/warning/danger/info`, `--chart-1`~`8`, `--wafer-*`, `--div-*`, `--chart-usl/lsl/ucl/lcl` | 시맨틱 5종 상태, 단일 포커스, 8색 다계열, 단방향/양방향 히트맵, SPC 규격·관리선 |
| **6. Layout & Controls** | `--space-*`, `--container-report`(`1240px`), `--container-dashboard`(`1480px`), `--table-*`, `--input-*` | 여유 있는 리포트/대시보드 폭, 테이블(`12px×14px` 패딩), 입력·상태·툴팁 |

---

## 4. 공정 분석 정합성 계약 (Data Integrity Contract)

1. 포켓 KPI, 각 탭의 차트, 웨이퍼맵, 하단 트레이의 요약표·원장은 동일 필터 범위의 동일 데이터에서 계산한다.
2. 표본 수(`wafers`, `sites`), 단위, 규격선, `σ_site`(`ddof=1`) 정의를 명시하고 미측정 좌표를 임의 보간하지 않는다.
3. 외부 CDN, 원격 폰트, 네트워크 요청 없이 단일 로컬 HTML 파일로 완전 오프라인 동작한다.

---

## 5. AI / Codex / 사내 LLM(팀 K3 등) 적용 지시문 (복사해서 사용)

```text
Design.md와 design-tokens.css(v1.2)를 기준으로 보고서/대시보드 HTML을 생성하라. process-analysis.html을 시각·인터랙션 레퍼런스로 삼아라.
1. [배경 & 입체감] 배경(--bg-canvas)은 무조건 순백(#FFFFFF) 디폴트를 유지하고, backdrop-filter 블러 대신 --card-bevel-bg, --border-default(#CBD5E1), --shadow-card 기반의 선명한 Crisp Bevel 입체감을 적용하라. 상단에 인쇄/PDF, CSV 내보내기, 배경 전환 버튼을 넣지 마라.
2. [폰트 가독성] 상향된 px 고정 타이포 토큰(본문 --font-base: 16.5px, 표 셀 --font-sm: 15px, 헤더/캡션 --font-xs: 14px)을 그대로 사용하고, SVG 차트 눈금·라벨을 포함해 13px 미만의 작은 글씨를 절대 쓰지 마라.
3. [대분류 Tab 분리] 큰 분석 카테고리나 주제가 2개 이상이면 세로로 길게 나열하지 말고 반드시 상단 대분류 탭(.cat-tabs, role="tablist")으로 분리하라. 한 탭 안에는 핵심 시각 블록을 최대 2~3개까지만 배치해 시각 피로도를 낮춰라.
4. [세부 데이터 분리] 다열 정량 요약표, 전체 측정 원장, 세부 로그는 메인 뷰에 바로 펼쳐두지 말고 화면 하단의 기본 접힘(collapsed) 세부 데이터 트레이(<details class="detail-tray">, 내부 max-height: 360px 스크롤 + sticky 헤더) 안에 배치하라.
5. [오프라인 단일 파일] 외부 CDN·원격 요청 없이 단일 HTML로 완전 동작하게 작성하라.
```
