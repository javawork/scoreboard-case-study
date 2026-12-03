# Scoreboard — Raspberry Pi로 만드는 농구 전광판

[English](README.md) · **한국어**

> 체육관 TV·모니터를 전광판으로 사용하고, 무선 숫자 키패드나 스마트폰 브라우저로 조작할 수 있도록 개발한 농구 스코어보드의 케이스 스터디입니다.
> 이 저장소에는 제품과 아키텍처, 주요 설계 결정을 정리했습니다. 구현 코드는 별도로 관리합니다.

**구성:** Raspberry Pi + HDMI 화면 · **조작:** USB 키패드 / 같은 로컬 네트워크의 스마트폰 · **운영:** 인터넷 연결 없이 동작

---

## 요약

- **무엇을:** 일반 TV·모니터에 경기 시간, 공격시간, 점수, 팀파울, 타임아웃, 공격권, 버저를 제공하는 농구 전광판입니다. 목표 점수 경기와 자유투 내기 모드도 지원합니다.
- **개발 범위:** 경기 엔진, 실시간 서버, 전광판·모바일 조작 화면, Linux 키패드 입력, 키오스크 배포, 소리 출력 전환, 오프라인 기기 라이선스를 구현했습니다.
- **주요 기술적 특징:**
  - 물리 키패드와 브라우저 명령을 하나의 Python 경기 엔진으로 처리하고, 경기 규칙을 입출력 코드와 분리했습니다.
  - 서버의 단조 시계와 브라우저의 시간 보간을 조합해 매 프레임 전송 없이 부드럽게 시간을 표시합니다.
  - 저장된 상태로 재시작 후 경기를 복구하고, 실행 취소와 직접 정정으로 기록원의 입력 실수에 대응합니다.
  - 화면 자산과 기기 서명 검증을 로컬에서 처리해 클라우드 서비스 없이 운영합니다.

## 제품

<p align="center">
  <img src="docs/images/scoreboard3.jpg?v=cea1ee9bba9e" alt="전광판 화면, 스마트폰 컨트롤러, Raspberry Pi 보드를 함께 구성한 모습" width="560">
</p>

전광판 화면, 스마트폰 컨트롤러, Raspberry Pi 보드를 함께 연결한 실제 구성입니다.

| 모드 | 용도 |
|---|---|
| 경기 모드 | 쿼터·연장전 설정, 샷클락 24/14초 리셋, 팀파울·페널티, 타임아웃, 공격권 관리 |
| 점수 모드 | 경기 시계 없이 점수와 공격시간만 표시하며, 목표 점수에 도달하면 시계를 멈추고 버저와 승리 표시 제공 |
| 자유투 내기 | 참가자 2~10명, 차례당 1~20개, 1~9라운드 설정, 실시간 순위와 공동 1위 서든데스 |

전광판은 1920×1080 기준 화면을 해상도에 맞게 확대·축소합니다. 큰 숫자와 팀 색상을 사용하고, 마지막 1분은 0.1초 단위로 표시하며, 공격시간이 얼마 남지 않으면 경고를 보여 줍니다. 스마트폰에서는 큰 버튼으로 점수와 시계를 조작하고, 실행 취소·시간 정정·설정을 할 수 있습니다. 모니터와 마주 앉을 때는 자신의 폰에서만 팀 좌우를 뒤집고, 보드에 스피커가 없으면 폰으로 경기 효과음을 재생할 수 있습니다.

![경기 모드 전광판](docs/images/league.png)

| 목표 점수 경기 | 자유투 내기 |
|---|---|
| ![점수 모드](docs/images/score.png) | ![자유투 내기](docs/images/freethrow.png) |

<p align="center">
  <img src="docs/images/control.png" alt="경기와 공격시간을 조작하는 스마트폰 컨트롤러" width="320">
</p>

화면은 샘플 팀·참가자·경기 데이터를 사용해 실제 애플리케이션에서 캡처했습니다.

## 아키텍처

```mermaid
flowchart LR
  Phone["스마트폰 브라우저<br/>/control"]
  Keypad["무선 숫자 키패드<br/>USB 수신기"]
  subgraph Pi["Raspberry Pi · 로컬 애플리케이션"]
    Input["evdev<br/>모드별 키 매핑"]
    Server["FastAPI + WebSocket<br/>명령 처리 / 상태 전송"]
    Engine["Python 경기 엔진<br/>규칙 / 시계 / 실행 취소"]
    State[("state.json")]
    Display["Chromium 키오스크<br/>HTML / CSS / JavaScript"]
    License["오프라인 라이선스 검증<br/>Ed25519 + 보드 시리얼"]
  end
  TV["TV / 모니터<br/>HDMI"]
  Speaker["소리 출력<br/>HDMI / 3.5mm"]

  Phone <-->|"로컬 네트워크 / WebSocket"| Server
  Keypad --> Input --> Server
  Server <--> Engine
  Server <-->|"저장 / 복구"| State
  License -->|"시작 시 검증 결과"| Server
  Server <-->|"localhost / WebSocket"| Display
  Display --> TV
  Display -->|"Web Audio"| Speaker
```

| 구성 | 기술 |
|---|---|
| 경기 로직 | Python. 입출력 없는 경기 모델, 주입 가능한 단조 시계 |
| 서버 | FastAPI, Uvicorn, asyncio, WebSocket |
| 전광판·컨트롤러 | 순수 HTML·CSS·JavaScript. 프론트엔드 빌드 과정 없음 |
| 입력 | Linux evdev로 물리 키패드 입력, PIN을 확인하는 스마트폰 컨트롤러 |
| 상태 저장 | 로컬 JSON 스냅샷, `os.replace`로 파일 원자적 교체 |
| 기기 실행 환경 | Raspberry Pi OS Lite, systemd, Cage, Chromium 키오스크 |
| 소리 | Web Audio 합성, ALSA를 통한 HDMI·3.5mm 출력 선택 |
| 라이선스 | Raspberry Pi 하드웨어 시리얼에 연결된 Ed25519 서명 |
| 검증·배포 | pytest, Makefile, SSH를 통한 rsync |
