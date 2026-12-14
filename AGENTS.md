# WI-Sync 개발 규칙

## 폴더별 역할

- `frontend/` 사내 교육 화면과 API 클라이언트
- `backend/` 권한, 업무 규칙과 SQLite 저장
- `ai/` 지침서 정규화, 교육 콘텐츠 생성과 합성 자료 검증
- `contracts/` 서버, 웹, 장비 사이의 공유 데이터 형식
- `physical/` 장비별 펌웨어, 안전 규칙, Mock 자리
- `tests/`, `docs/`, `.agents/` 검증, 설계·운영 문서, 작업 규칙
- `infra/` 운영 방식 확정 이후에 추가

## 수정 규칙

- 공유 스키마를 변경하면 `backend/schemas/`, `frontend/types/`, `physical/`의 대응 형식과 명세를 함께 검토한다.
- 펌웨어는 백엔드 코드를 직접 가져오지 않고 공유 메시지로 통신한다.
- 장비 명령은 후속으로 구현할 `backend/app/devices/command_guard.py`에서 권한과 상태를 확인한다. 비상 정지와 통신 단절 시 안전 상태 복귀는 장비에서 독립 처리한다.
- 실기기 펌웨어 업로드, 시리얼 쓰기, 실제 MQTT 명령 발행은 사람의 명시적 승인 후 진행한다.
- 원본 기업 자료, 실제 DB, 비밀키·장비 인증서를 커밋하지 않는다. 나중에 추가하는 `.env.example`에는 키 이름만 기록한다.
- AI 에이전트는 기능 작업 브랜치에서 작업한다. 원격 push와 PR 병합은 사람이 직접 수행한다. 커밋은 팀 규칙을 따르고, `main`과 `develop`은 PR을 통해 변경한다.

## 검증 명령 — 구현 후 사용 예정

- 백엔드 `python -m unittest discover -s tests/integration -v`
- 프론트엔드 `node --input-type=module --check < <웹 스크립트 경로>`
- AI `python -m unittest discover -s tests/ai -v`
- 펌웨어 `pio test`
- Mock 통합 `python -m unittest discover -s tests/sil -v`
