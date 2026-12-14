# 진행 현황

## 첫 기록

- 폴더 뼈대 생성 완료

### 제외 폴더 목록

- `infra/`: 사내 배포, Docker, DB 마이그레이션, n8n, MQTT 브로커 등은 운영 환경 확정 후 추가한다.
- `.github/workflows/`: GitHub Actions의 정식 위치다. 합성 데이터 CI 적용 시 추가한다.
- `tests/e2e/`: 브라우저 전용 시험 폴더는 후속 단계에 추가한다.
- `physical/devices/voice-kiosk/`: 장비 검증은 만족도 버튼 후보 한 종류부터 시작한다.
- `infra/ota/ 및 infra/provisioning/`: 초기 장비 검증은 승인 후 USB 업로드와 수동 등록 방식으로 계획한다.
- `tests/hil/`: 실장비 연동 검증은 별도 승인 후 진행한다. 초기에는 SAFETY.md에 수동 점검 항목을 마련한다.
- `physical/simulator/wokwi/`: 초기 가상 장비는 소프트웨어 Mock을 사용한다.
- `.agents/agents/hardware-safety.md`: 초기에는 공통 검토자가 안전 검토를 겸임한다.
- `apps/, ai/vision/, ai/sensor_logic/, ai/agents/`: 태블릿·독립기기 앱과 추가 AI 기능은 검증 범위가 확정되면 추가한다.

## 다음 작업
