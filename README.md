# Swiss-Contrast-Pocket (v1.3)

반도체 공정 평가 보고서 및 엔지니어링 대시보드용 디자인 토큰(`195개`) 및 오프라인 단일 HTML 레퍼런스 패키지입니다.

## v1.3 업데이트 요약 (2026-12-05)

1. **폰트 밸런스 미세 조정 (-0.5pt)**: 본문 `15.5px`, 표 셀 `14.5px`, 표 헤더·캡션 `13.5px`, 축 눈금 하한선 `12.5px`, H2 `20.5px`, H1 `30px`로 밀도와 가독성 균형을 맞췄습니다.
2. **현업 반도체 Wording & 번역투 금지 규칙 (`Design.md` 수록)**: 중국어권/다국어 LLM(Kimi 등) 특유의 직역 한자어(`공정 안전창`, `권고 공정 조합`, `개별 원장`, `공간 균일도` 등)를 금지하고, 현업 표준어(`Process Window`, `추천 조합`, `Rcnt`, `Cap Thk`, `Wafer Map`, `Chamber Matching`, `Summary Table & Raw Data`, `Spec In / OOS`)를 기본 표준으로 지정했습니다.
3. **불필요한 UI 설명 문구 제거**: `헤더 고정 스크롤`, `클릭하여 펼치기`, `마우스오버 시 표시` 같은 군더더기 안내 문구를 모두 제거했습니다.
4. **핵심 구조 유지**: 순백(`#FFFFFF`) 디폴트, Crisp Optical Bevel, 대분류 `Category Tab` 분리, 하단 기본 접힘 `Summary Table & Raw Data` 트레이.

## 1클릭 ZIP 다운로드 (회사 PC · 로그인 불필요)

**[Swiss_Contrast_Pocket.zip 다운로드](https://github.com/jmy4788/Swiss-Contrast-Pocket/raw/refs/heads/main/Swiss_Contrast_Pocket.zip)**

## 사내 AI(Kimi 3.0 · Codex 등) 적용 방법

1. `Swiss_Contrast_Pocket.zip` 압축을 풉니다.
2. 작업 폴더에 `Design.md`, `design-tokens.css`, `design-tokens.json`, `process-analysis.html`을 함께 두고 `Design.md` 하단의 **4. AI / 사내 LLM 적용 지시문**을 그대로 전달합니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `design-tokens.css` | 보고서·대시보드용 195개 CSS 변수 정의 (`:root`) |
| `design-tokens.json` | 구조화된 195개 디자인 토큰 JSON |
| `Design.md` | 레이아웃·인체공학 규칙, 현업 반도체 용어 사전(번역투 금지표), AI 프롬프트 |
| `process-analysis.html` | 3개 Category Tab + 접이식 Raw Data 트레이 오프라인 단일 실행형 레퍼런스 |
| `synthetic-data.json` | 가상 측정값 원본 (seed 261021, 4 splits × 6 wafers × 49 sites) |

## 패키지 무결성 확인

- 파일명: `Swiss_Contrast_Pocket.zip`
- 크기: 58,710바이트
- SHA-256: `6be5d1b652754c066b0f239cd8d1b8262e4b03a81b34edbf18b0cce209c66372`
