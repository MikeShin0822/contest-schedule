# Contest Schedule

2026년 12월부터 이어지는 게임잼·AI·개발·데이터 경쟁대회 마감 달력입니다.

- 월간 달력과 다음 마감 목록, 전체 마감 타임라인
- 한국시간(KST), 등록/제출 마감 구분, D-day 자동 계산
- 분야·상금·검색 필터 및 브라우저 로컬 관심 목록
- 등록 마감 또는 제출 마감이 지난 대회 자동 숨김
- 외부 의존성, 서버, 빌드 과정 없이 `index.html` 단일 파일로 실행

## GitHub Pages

[Pages 설정](https://github.com/MikeShin0822/contest-schedule/settings/pages)에서 **Build and deployment → Source: Deploy from a branch → main → /(root) → Save**를 선택하세요.

예정 주소: https://mikeshin0822.github.io/contest-schedule/

비공개 저장소에서 Pages를 사용하려면 GitHub Pro/Team 등 지원 플랜이 필요합니다. Pages 사이트 자체는 공개될 수 있습니다. 저장소 공개 범위는 이 커밋에서 변경하지 않았습니다.

## 일정 업데이트

`index.html`의 `contest-data` JSON 배열에 대회를 추가하거나 수정하면 모든 화면에 반영됩니다. `end`는 제출 마감, `register`는 별도 신규 참가 마감(있을 때만)이며 ISO 8601 시간대 오프셋을 포함합니다. `prize`는 USD 현금 시상 규모, `mixed`는 혼합 시상 가치, `provisional`은 시간 재확인 필요 표시입니다. 공식 대회 URL과 규정 링크를 기록하세요.

데이터 확인 기준: 2026-12-01 KST. 신규 대회 자동 수집이나 외부 계정 등록은 하지 않습니다. 공식 규정 및 참가 자격을 제출 전 재확인하세요.
