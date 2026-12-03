# Swiss-Contrast-Pocket (Crisp Bevel Edition · v1.1)

반도체 공정 평가 보고서 및 엔지니어링 대시보드를 위한 **순백(`#FFFFFF`) 디폴트 캔버스 + Crisp Optical Bevel `ㄱ·ㄴ` 맞물림 폴리곤(90%) + 스모크 사파이어 포켓(10%)** 디자인 토큰(`171개`) 및 단일 실행형 레퍼런스 패키지입니다.

## v1.1 주요 업데이트 (2026-12-04)

1. **순백(`#FFFFFF`) 베이스 디폴트 고정**: 기존 회색 배경·컬러 오라·모눈 패턴의 시각적 광해를 완전히 제거하고 흰 바탕을 기본값으로 고정했습니다.
2. **블러 워시아웃 제거 → Crisp Optical Bevel 입체감**: 텍스트·차트 선명도를 떨어뜨리던 `backdrop-filter: blur`와 발광 효과를 걷어내고, 불투명 포슬린 미세 그라데이션(`#FFFFFF → #F7F9FC`) + `#CBD5E1` 외곽 키라인 + 상단 `1px` 스페큘러 하이라이트 + 절제된 2단 그림자로 또렷한 입체감을 구현했습니다.
3. **불필요한 상단 버튼 제거**: 상단 툴바 및 `인쇄 / PDF`, `CSV 내보내기`, `배경 전환` 버튼을 모두 삭제하고 `Design.md`에도 임의 생성 금지 규칙을 명시했습니다.
4. **대시보드·보고서 겸용 171개 풀 토큰 확장**: 기존 38개 데모 토큰에서 8색 다계열 차트 팔레트(`--chart-1~8`), 양방향 편차 스케일(`--div-*`), SPC 관리·규격선(`--chart-usl/lsl/ucl/lcl/target`), 5종 시맨틱 상태 세트(`hero/success/warning/danger/info`), 11단계 여백(`--space-*`), 9단계 타이포·행간, 와이드 대시보드 레이아웃(`--container-dashboard`), 입력·상태·툴팁·테이블 토큰까지 총 **171개**로 완비했습니다.

## 1클릭 ZIP 다운로드 (회사 PC · 로그인 불필요)

**[Swiss_Contrast_Pocket.zip 다운로드](https://github.com/jmy4788/Swiss-Contrast-Pocket/raw/refs/heads/main/Swiss_Contrast_Pocket.zip)**

공개 저장소이므로 GitHub 로그인 없이 바로 내려받을 수 있습니다.

## 압축 해제 후 실행 및 사내 AI 적용 방법

1. 내려받은 `Swiss_Contrast_Pocket.zip`을 우클릭 → **모두 압축 풀기**를 선택합니다.
2. 작업 폴더에 `Design.md`, `design-tokens.css`, `design-tokens.json`, `process-analysis.html`을 함께 두고 `Design.md` 하단의 **4. AI / Codex / 사내 LLM 적용 지시문**을 그대로 전달하면 새 보고서·대시보드를 생성할 수 있습니다.
3. `process-analysis.html`은 외부 CDN·인터넷 연결 없이 Chrome / Edge에서 더블 클릭만으로 즉시 동작합니다.

## 동봉 파일 구성

| 파일 | 설명 |
|---|---|
| `design-tokens.css` | 엔터프라이즈 보고서·대시보드용 171개 CSS 변수 정의 (`:root`) |
| `design-tokens.json` | 구조화된 171개 디자인 토큰 JSON 및 v1.1 변경 이력 메타데이터 |
| `Design.md` | 조형 원칙(순백 디폴트, Crisp Bevel, 상단 버튼 금지, 대시보드 확장 규칙) 및 AI 지시문 |
| `process-analysis.html` | 전체 가상 데이터(1,176개 site)·CSS·JS가 내장된 오프라인 단일 실행형 레퍼런스 |
| `synthetic-data.json` | 재현 가능한 가상 측정값 원본 (4 splits × 6 wafers × 49 sites, 실제 공정 데이터 아님) |

## 패키지 무결성 확인

- 파일명: `Swiss_Contrast_Pocket.zip`
- 크기: 54,627바이트
- SHA-256: `7460493d02162a19a232d9ec7cf6209a5e4d25b8c6b236ab93016d5972a9f883`
