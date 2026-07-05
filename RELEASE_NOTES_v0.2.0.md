# PhoneDeck v0.2.0

## 변경 사항

### 자동 업데이트

- 실행 시 GitHub [PhoneDeck---Release](https://github.com/jsjang-1126/PhoneDeck---Release)에서 새 버전 확인
- 새 버전이 있으면 알림 → 사용자 확인 후 ZIP 다운로드 및 적용
- 트레이 메뉴 **업데이트 확인**으로 수동 확인 가능
- `services/update_service.py`, `services/config_merge_service.py`

### 설정 파일 병합 (업데이트 시)

- `tabs`, `server`, `volume`, `touch_feedback`: 없는 하위 키만 추가 (사용자 값 유지)
- `shortcuts`, `custom_shortcuts`, `hotkey_groups`, `remote_launchers`, `remote_nav_presets`: 키가 이미 있으면 내용 변경 없음, 없을 때만 새 섹션 추가
- `PhoneDeckGamepads.json`의 `profiles`도 동일 원칙 적용

## 설치

1. `PhoneDeck.zip` 압축 해제
2. `PhoneDeck.exe` 실행
3. PC와 휴대폰을 **같은 Wi-Fi**에 연결
4. 휴대폰 브라우저에서 표시된 주소로 접속

v0.1.x에서 업그레이드하는 경우, exe를 교체하는 대신 v0.2.0 exe에서 **업데이트 확인**을 사용하거나 ZIP을 수동으로 풀어도 됩니다.
