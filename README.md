# Swiss-Contrast-Pocket (v1.4)

반도체 공정 평가 보고서·엔지니어링 대시보드·의사결정 리포트용 **Modern OKLCH 디자인 토큰(`220개`)** 및 **5대 C1 오목 필렛 폴리곤 조형** 오프라인 단일 HTML 레퍼런스 패키지입니다.

## v1.4 업데이트 요약 (2026-12-08)

1. **5대 공식 C1 필렛 폴리곤 조형 패밀리 완성 (`2종 → 5종`)**: 기존 `① ㄱ (.zone-gamma)`·`② ㄴ (.zone-nieun)`에 더해 아래 **3종의 신규 C1 연속 필렛 폴리곤**을 정식 편입하고 `process-analysis.html` 탭 03에 라이브 `ResizeObserver` 구현으로 수록했습니다.
   - **③ `◎ Orbit` (`.zone-orbit`, 동심원 탄젠트 오비트 + CNC 단차 음각 웰)**: 라이트 플레이트 우측면이 직각 대신 C1 연속 탄젠트 원형 호로 파여 정원형 사파이어 코어를 `18px` 등간격 유격으로 감싸며, 코어 내부는 평면 점선·장식점 없이 **`14px` 단차 가공 챔퍼 베젤 + 음각 다이얼 웰(상단 내벽 음영 + 하단 스페큘러 반사 림)**로 입체감을 표현
   - **④ `凸 Tab-Weld` (`.zone-tabweld`, 액체 탭 일체 용접)**: 상단 활성 서브탭이 본문 라이트 폴리곤과 양쪽 C1 오목 목 필렛(`--tabweld-neck-fillet: 14`)으로 실시간 용접되어 탭 전환 시 목 위치가 이동
   - **⑤ `╱ Diagonal` (`.zone-diagonal`, 사선 탄젠트 파팅라인)**: 90° 직각 대신 C1 원호 필렛이 적용된 사선 파팅라인을 따라 라이트 다각형과 역사선 사파이어 다각형이 정확히 `18px` 수직거리로 평행 맞물림
2. **Modern OKLCH 시맨틱 & 포인트 컬러 전면 교정 (`220개` 토큰)**:
   - 모든 시맨틱 전경을 **OKLCH 등명도(`L ≈ 53~56%`)**, 소프트 배지 배경을 **등휘도(`L ≈ 96.8%, C ≈ 0.022`)**로 정밀 교정하고, 주력 **`--hero` (`Cobalt #0B5DE7`, `H=260°`)** 외에 보조 비교군 **`--accent-iris` (`Iris Violet #543EE8`, `H=284°`)** 및 시선 집중 포인트 **`--spark` (`Signal Coral #DF3450` / `#FF6B84`, `H=16°`)** 슬롯을 신설했습니다.
   - 차트 8계열(`--chart-1`~`8`)의 블루 중복을 해소해 OKLCH 등각 8색으로 재배치하고, Wafer 7단계 히트맵(`--wafer-1`~`7`)을 지각 명도(`ΔL`) 등간격으로 재교정했습니다.
3. **v1.3 핵심 규율 100% 계승**: 순백(`#FFFFFF`) 디폴트, Crisp Optical Bevel, 정밀 `px` 고정 타이포(`15.5px` 본문 / `12.5px` 하한선), 현업 반도체 Wording 사전(번역투 금지) 및 UI 설명충 문구 전면 금지, 하단 기본 접힘 `Summary Table & Raw Data` 트레이 유지.

## 1클릭 ZIP 다운로드 (오프라인 환경 · 로그인 불필요)

**[Swiss_Contrast_Pocket.zip 다운로드](https://github.com/jmy4788/Swiss-Contrast-Pocket/raw/refs/heads/main/Swiss_Contrast_Pocket.zip)**

## AI 에이전트 / LLM 적용 방법

1. `Swiss_Contrast_Pocket.zip` 압축을 풉니다.
2. 작업 폴더에 `Design.md`, `design-tokens.css`, `design-tokens.json`, `process-analysis.html`을 함께 두고 `Design.md` 하단의 **5. AI 에이전트 / LLM 적용 지시문**을 그대로 전달합니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `design-tokens.css` | 5대 C1 폴리곤 및 Modern OKLCH 컬러 포함 220개 CSS 변수 정의 (`:root`) |
| `design-tokens.json` | 구조화된 220개 디자인 토큰 JSON (v1.4.0) |
| `Design.md` | 레이아웃·인체공학 규칙, 5대 C1 폴리곤 조형 가이드, 현업 반도체 용어 사전, AI 프롬프트 |
| `process-analysis.html` | `ㄱ` · `ㄴ` · `◎ Orbit(단차 웰)` · `凸 Tab-Weld` · `╱ Diagonal` 5대 조형 전체 수록 단일 레퍼런스 |
| `synthetic-data.json` | 가상 측정값 원본 (seed 261021, 4 splits × 6 wafers × 49 sites) |

## 패키지 무결성 확인

- 파일명: `Swiss_Contrast_Pocket.zip`
- 크기: 67,062바이트
- SHA-256: `98fb21d31fd2973f6af13334e72795f8e8384fa8929f95b99ec96d1155847634`
