# Swiss-Contrast-Pocket (Ergonomic Tab & Crisp Bevel Edition · v1.2)

반도체 공정 평가 보고서 및 엔지니어링 대시보드를 위한 **순백(`#FFFFFF`) 디폴트 + +2pt 고가독성 타이포(`13px` 하한선) + 대분류 Category Tab + 인체공학 하단 접이식 세부 데이터 트레이** 디자인 토큰(`195개`) 및 단일 실행형 레퍼런스 패키지입니다.

## v1.2 주요 업데이트 (2026-12-05 · 실전 UX 피드백 반영)

1. **전 구간 폰트 +1.5~2pt 상향 & `13px` 최소 하한선 고정 (`px` 단위 락)**
   - 루트 `rem` 축소 현상을 원천 제거하고, 사내 QHD/4K 모니터 및 회의 공유 환경에 맞춰 본문 `16.5px`, 표 셀 `15px`, 표 헤더·캡션 `14px`, 축 눈금·배지 최소 `13px`, 섹션 제목 `21.5px`, 문서 타이틀 `32px`, 히어로 수치 `60px`로 상향했습니다.
2. **대분류 Category Tab 아키텍처 기본 탑재 (`--tab-*` 토큰)**
   - 큰 분석 주제가 2개 이상일 때 세로로 끝없이 늘어지지 않도록 상단 **Category Tab Bar(`01 핵심 결론 · 공정 안전창` / `02 300mm 공간 균일도` / `03 Lot · 설비 산포 비교`)**로 분리하고, 탭당 시각 블록을 최대 2~3개로 제한했습니다.
3. **인체공학적 세부 데이터 분리 — 하단 접이식 세부 데이터 트레이(`.detail-tray`)**
   - 10열 정량 요약표와 24매 Wafer 측정 원장 같은 고밀도 숫자 표는 화면 하단의 **기본 접힘(Default Collapsed) 트레이**로 분리했습니다.
   - 평소엔 시야 방해가 없고, 클릭(또는 `D` 키)해 펼치면 **12컬럼 전체 가로폭 + 고정 헤더(`sticky`) + `360px` 내부 스크롤**로 열려 위쪽 차트와 아래쪽 표 수치를 요요 스크롤 없이 한 화면에서 대조할 수 있습니다.
4. **v1.1 개선 사항 유지**: 순백(`#FFFFFF`) 디폴트, 블러 없는 Crisp Optical Bevel, 불필요한 상단 인쇄/내보내기 버튼 제거, 엔터프라이즈 풀 토큰(`195개`) 완비.

## 1클릭 ZIP 다운로드 (회사 PC · 로그인 불필요)

**[Swiss_Contrast_Pocket.zip 다운로드](https://github.com/jmy4788/Swiss-Contrast-Pocket/raw/refs/heads/main/Swiss_Contrast_Pocket.zip)**

공개 저장소이므로 GitHub 로그인 없이 바로 내려받을 수 있습니다.

## 압축 해제 후 실행 및 사내 AI 적용 방법

1. 내려받은 `Swiss_Contrast_Pocket.zip`을 우클릭 → **모두 압축 풀기**를 선택합니다.
2. 작업 폴더에 `Design.md`, `design-tokens.css`, `design-tokens.json`, `process-analysis.html`을 함께 두고 `Design.md` 하단의 **5. AI / Codex / 사내 LLM 적용 지시문**을 그대로 전달하면 새 보고서·대시보드를 생성할 수 있습니다.
3. `process-analysis.html`은 외부 CDN·인터넷 연결 없이 Chrome / Edge에서 더블 클릭만으로 즉시 동작합니다.

## 동봉 파일 구성

| 파일 | 설명 |
|---|---|
| `design-tokens.css` | 엔터프라이즈 보고서·대시보드용 195개 CSS 변수 정의 (`:root`) |
| `design-tokens.json` | 구조화된 195개 디자인 토큰 JSON 및 v1.2 변경 이력 메타데이터 |
| `Design.md` | 인체공학 6대 원칙(+2pt 타이포, 대분류 탭, 하단 접이식 트레이, 순백 디폴트) 및 AI 지시문 |
| `process-analysis.html` | 3개 대분류 탭 + 접이식 세부 트레이 + 전체 가상 데이터(1,176개 site) 오프라인 레퍼런스 |
| `synthetic-data.json` | 재현 가능한 가상 측정값 원본 (4 splits × 6 wafers × 49 sites, 실제 공정 데이터 아님) |

## 패키지 무결성 확인

- 파일명: `Swiss_Contrast_Pocket.zip`
- 크기: 61,388바이트
- SHA-256: `e02cfc1705e182dd2a2413c3777119b098c6b5c6c7c7921f118bf56e35035983`
