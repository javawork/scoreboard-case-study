# Scoreboard — Basketball Scoreboard on Raspberry Pi

**English** · [한국어](README.ko.md)

> Case study of a basketball scoreboard I built for a gym TV or monitor, controlled with a wireless numeric keypad or a phone browser.
> This repository documents the product, architecture, and engineering decisions; implementation code is maintained separately.

**Platform:** Raspberry Pi + HDMI display · **Control:** USB keypad / phone on the same local network · **Operation:** No internet connection required

---

## Summary

- **What:** Turn a TV or monitor into a basketball scoreboard with game and shot clocks, scores, team fouls, timeouts, possession, and a buzzer. Includes target-score games and a free-throw competition mode.
- **My work:** Game engine, real-time server, display and mobile controller, Linux keypad input, kiosk deployment, audio routing, and offline device licensing.
- **Engineering highlights:**
  - One Python game engine handles both physical keypad and browser commands, keeping rules independent of I/O.
  - Monotonic clocks on the server and local interpolation in the browser keep the countdown smooth without broadcasting every frame.
  - State snapshots support restart recovery; undo and direct corrections handle operator mistakes during play.
  - A local application with bundled assets and device-bound signature verification runs without cloud services.

## Product

<p align="center">
  <img src="docs/images/scoreboard3.jpg?v=cea1ee9bba9e" alt="Scoreboard display, phone controller, and Raspberry Pi board together" width="560">
</p>

The physical setup: a scoreboard display, phone controller, and Raspberry Pi board connected together.

| Mode | Use |
|---|---|
| League game | Configurable quarters and overtime, 24/14-second shot-clock resets, team fouls and penalty indicators, timeouts, and possession |
| Target score | Scores and shot clock without a game clock; reaching the target stops the clock, sounds the buzzer, and marks the winner |
| Free throws | 2–10 participants, 1–20 shots per turn, 1–9 rounds, live rankings, and sudden death for a tie at first place |

The display scales from a 1920×1080 layout, with large digits, team colors, tenths of a second in the final minute, and shot-clock warnings. The phone controller provides large scoring and clock controls, undo, time corrections, and settings. Operators can reverse the team layout on their own phone when sitting opposite the display, or play event sounds on the phone when the board has no speaker.

![League-game scoreboard](docs/images/league.png)

| Target-score game | Free-throw competition |
|---|---|
| ![Target-score game](docs/images/score.png) | ![Free-throw competition](docs/images/freethrow.png) |

<p align="center">
  <img src="docs/images/control.png" alt="Phone controller with game and shot-clock controls" width="320">
</p>

Screenshots are captured from the application with sample teams, participants, and game data.

## Architecture

```mermaid
flowchart LR
  Phone["Phone browser<br/>/control"]
  Keypad["Wireless numeric keypad<br/>USB receiver"]
  subgraph Pi["Raspberry Pi · local application"]
    Input["evdev<br/>mode-specific key mapping"]
    Server["FastAPI + WebSocket<br/>command handling / state broadcast"]
    Engine["Python game engine<br/>rules / clocks / undo"]
    State[("state.json")]
    Display["Chromium kiosk<br/>HTML / CSS / JavaScript"]
    License["Offline license check<br/>Ed25519 + board serial"]
  end
  TV["TV / monitor<br/>HDMI"]
  Speaker["Audio<br/>HDMI / 3.5 mm"]

  Phone <-->|"local network / WebSocket"| Server
  Keypad --> Input --> Server
  Server <--> Engine
  Server <-->|"save / restore"| State
  License -->|"startup result"| Server
  Server <-->|"localhost / WebSocket"| Display
  Display --> TV
  Display -->|"Web Audio"| Speaker
```

| Layer | Technology |
|---|---|
| Game logic | Python; I/O-free game model and injectable monotonic clock |
| Server | FastAPI, Uvicorn, asyncio, WebSocket |
| Display and controller | Plain HTML, CSS, and JavaScript; no frontend build step |
| Input | Linux evdev for the physical keypad; PIN-gated phone controller |
| Persistence | Local JSON snapshots, replaced atomically with `os.replace` |
| Device runtime | Raspberry Pi OS Lite, systemd, Cage, Chromium kiosk |
| Audio | Web Audio synthesis; ALSA output selection for HDMI or 3.5 mm |
| Licensing | Ed25519 signatures bound to the Raspberry Pi hardware serial |
| Verification and deployment | pytest; Makefile and rsync over SSH |
