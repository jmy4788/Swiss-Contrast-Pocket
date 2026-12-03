# Design.md — Swiss Contrast Pocket (Crisp Bevel Edition · v1.1)

> **용도:** 반도체 공정 평가 보고서 / 다중 지표 엔지니어링 대시보드 / PPT·Confluence 캡처 및 로컬 단일 HTML 아카이브  
> **버전:** 1.1.0 (2026-12-04 업데이트)  
> **핵심 조형:** **순백(`#FFFFFF`) 기본 캔버스 + Crisp Optical Bevel `ㄱ·ㄴ` 맞물림 폴리곤(90%) + 스모크 사파이어 네이비 포켓(10%)**

---

## 1. v1.1 핵심 설계 규칙 (반드시 준수)

1. **베이스 디폴트 = 완전 순백(`#FFFFFF`) 캔버스 (배경 광해·노이즈 금지)**
   - 페이지 최외곽 배경(`--bg-canvas`)은 무조건 **`#FFFFFF`**를 기본값으로 사용한다. 배경에 회색 깔판, 컬러 오라(radial-gradient 블롭), 모눈종이 패턴을 깔지 않는다.
   - 순백 배경 위에서 패널이 붕 뜨거나 경계가 증발하지 않도록, `ㄱ·ㄴ` 폴리곤과 카드는 **고선명 포슬린 수직 미세 그라데이션(`#FFFFFF → #F7F9FC`) + 선명한 외곽 키라인(`#CBD5E1`) + 상단 `1px` 순백 베벨 하이라이트 + 절제된 2단 그림자(`--shadow-card`)**로 입체감을 만든다.
2. **과도한 블러(`backdrop-filter: blur`) 금지 → Crisp Optical Bevel 적용**
   - 본문 카드·차트·테이블·헤더 영역에 `backdrop-filter: blur(...)`나 `text-shadow` 발광 효과를 절대 쓰지 않는다(텍스트·수치 가독성 저하 및 인쇄·스크롤 성능 저하 방지).
   - 입체감은 오직 **불투명 표면 미세 명도 차(`--surface-0` ~ `--surface-2`), 상단 스페큘러 인셋 림(`--bevel-highlight`), 절제된 다단 그림자(`--shadow-card`, `--pocket-shadow`)**로 구현한다.
3. **불필요한 상단 유틸리티 버튼(인쇄/PDF, CSV 내보내기, 배경 토글 등) 생성 금지**
   - 사용자가 명시적으로 요청하지 않은 한, 보고서 상단에 `인쇄 / PDF`, `CSV 내보내기`, `테마/배경 전환` 버튼을 넣지 않는다.
   - 데이터 필터(예: Lot / Chamber 선택)가 꼭 필요한 경우에만 헤더 우측 메타데이터 영역 안에 작고 조용한 인라인 셀렉트(`--control-h-sm: 30px`)로 배치한다.
4. **직사각형 일변도 탈피 — `ㄱ·ㄴ` 맞물림 폴리곤 + 표준 모듈러 카드의 조합**
   - **핵심 요약 및 대표 비교 섹션**은 상단 `ㄱ`자 폴리곤 + 스모크 사파이어 포켓(`--pocket-bg`), 하단 `ㄴ`자 폴리곤 + Small Multiples 컷아웃 맞물림 구조(오목 모서리 `r = 20px` C1 연속 원호, `ResizeObserver` 동기화)를 사용한다.
   - **추가 섹션이 많은 대형 보고서·대시보드 확장 시**: 모든 섹션을 억지로 `ㄱ·ㄴ`으로만 만들지 말고, 상단 핵심 영역은 `ㄱ·ㄴ` 시그니처 구도를 쓰되 추가 상세 차트·로그·트렌드 섹션은 표준 카드 토큰(`--card-bevel-bg`, `--border-default`, `--radius-lg`, `--shadow-card`, `--space-*`)을 사용한 깔끔한 그리드로 자연스럽게 확장한다.
5. **간결한 문장 + 9단계 타이포 스케일 (`400 / 500 / 600` 웨이트만 사용)**
   - 장황한 설명문을 줄이고 결론형 제목(Action Title)으로 작성한다. `700~900` 헤비 볼드는 쓰지 않는다.
   - 모든 수치·표·축 눈금에는 `font-variant-numeric: tabular-nums`를 적용한다.

---

## 2. 완비된 토큰 아키텍처 요약 (`design-tokens.css` · 총 171개 토큰)

| 카테고리 | 토큰 범위 | 용도 |
|---|---|---|
| **1. Surfaces** | `--bg-canvas`(`#FFF`), `--surface-0`~`3`, `--card-bevel-bg` | 순백 바탕 위 계층별 패널·보조 영역·베벨 카드 |
| **2. Contrast Pocket** | `--pocket-bg`, `--pocket-ink`, `--pocket-hero-num` | 10% 비중의 핵심 성과 스모크 사파이어 포켓 |
| **3. Ink & Borders** | `--ink-1`~`3`, `--border-subtle/default/strong/heavy` | WCAG AA/AAA 명도 대비 텍스트 및 명확한 경계선 |
| **4. Semantic Status** | `--hero`, `--success`, `--warning`, `--danger`(`--oos`), `--info` | 각 상태별 전경색·연한 배경(`-soft`)·테두리(`-border`) 3종 세트 완비 |
| **5. Data Viz & SPC** | `--chart-1`~`8`, `--wafer-1`~`7`, `--div-*`, `--chart-usl/lsl/ucl/lcl/target` | 단일 포커스 모드 + 다계열 8색 + 단방향/양방향 7단계 + SPC 관리선/규격선/신뢰구간 |
| **6. Spacing & Layout** | `--space-0`~`16`, `--container-report/dashboard`, `--grid-gap-*`, `--sidebar-w` | 4px 기준 11단계 여백 및 보고서(`1160px`)·와이드 대시보드(`1440px`) 레이아웃 |
| **7. Typography** | `--font-2xs`(`11px`) ~ `--font-hero`(`58px`), `--leading-*` | 9단계 글자 크기, 3단계 굵기(`400/500/600`), 5단계 행간 |
| **8. States & Controls** | `--state-*`, `--input-*`, `--tooltip-*`, `--control-h-*`, `--table-*`, `--z-*` | 호버/선택 상태, 입력창, 툴팁, 테이블 줄무늬·헤더, 레이어 순서 |

### 데이터 시각화 색상 선택 규칙
- **최적안 강조 비교 (기본 권장)**: 비교군은 `--ctx`(`#94A3B8`) 무채색으로 억제하고, 최적 조건에만 `--hero`(`#005EEB`), 규격 이탈에만 `--oos`(`#D92D20`) 사용.
- **다중 계열 추이/분류 (Lot·설비·시간축 비교)**: `--chart-1` ~ `--chart-8`을 순서대로 사용.
- **Target 대비 양방향 편차 히트맵**: `--div-neg-3`(음수 편차) ↔ `--div-zero`(Target) ↔ `--div-pos-3`(양수 편차) 사용.

---

## 3. 공정 분석 정합성 계약 (Data Integrity Contract)

1. 포켓 요약치, 차트, 웨이퍼맵, 테이블은 동일 필터 범위의 동일 원본 데이터에서 계산한다.
2. 표본 수(`wafers`, `sites`), 단위, 규격선 기준, `σ_site`(`ddof=1`) 정의를 명시하고 미측정 좌표를 임의 보간하지 않는다.
3. 외부 CDN, 원격 폰트, 외부 네트워크 요청을 절대 포함하지 않는다(단일 로컬 HTML 완전 오프라인 동작).

---

## 4. AI / Codex / 사내 LLM 적용 지시문 (복사해서 사용)

```text
Design.md와 design-tokens.css(v1.1, 171개 토큰)를 기준으로 보고서/대시보드 HTML을 생성하라. process-analysis.html을 시각·구조 레퍼런스로 삼아라.
1. 배경(--bg-canvas)은 반드시 순백(#FFFFFF) 디폴트를 유지하고 배경 오라·모눈을 넣지 마라.
2. backdrop-filter 블러나 텍스트 발광을 쓰지 말고, --card-bevel-bg, --border-default(#CBD5E1), --bevel-highlight, --shadow-card를 조합한 선명한 Crisp Bevel 입체감을 적용하라.
3. 상단에 인쇄/PDF, CSV 내보내기, 배경 전환 같은 불필요한 버튼을 만들지 마라(필터가 꼭 필요한 경우에만 헤더 내 소형 인라인 셀렉트로 배치).
4. 핵심 요약 영역은 ㄱ·ㄴ 맞물림 폴리곤 + 스모크 사파이어 포켓(--pocket-bg) 구조를 사용하고, 추가 상세 섹션이나 다중 차트가 필요할 때는 --container-dashboard, --surface-*, --space-*, --chart-1~8, --chart-usl/lsl/ucl/lcl, --div-*, --table-* 토큰을 활용해 확장하라.
5. 외부 CDN·원격 요청 없이 단일 오프라인 HTML로 동작하게 작성하라.
```
