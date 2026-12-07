# 마피아 웹 게임 · 프런트엔드

> 방 코드를 공유해 친구들과 플레이하는 실시간 마피아 게임의 웹 화면입니다.

[백엔드 저장소](https://github.com/Sondabin23/mafia_backend) · [전체 프로젝트](https://github.com/Sondabin23)

## 주요 기능

- 닉네임 입력, 방 생성 및 방 코드로 입장
- 채팅과 참가자 목록 표시
- 진행 단계 표시, 역할별 행동 및 투표 화면

## 기술 스택

HTML · CSS · JavaScript · WebSocket

## 로컬 실행

[백엔드 저장소](https://github.com/Sondabin23/mafia_backend)의 안내에 따라 API 서버를 먼저 실행합니다. 이후 이 저장소의 루트에서 정적 파일을 제공합니다.

```bash
python -m http.server 8080
```

브라우저에서 `http://localhost:8080`을 엽니다. 로컬 접속 시 웹 화면은 `localhost:8000`의 백엔드를 사용합니다.

- [index.html](./index.html) · 로비
- [game.html](./game.html) · 게임 화면
