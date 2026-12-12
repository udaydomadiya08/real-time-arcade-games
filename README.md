<div align="center">

# 🥊 REAL SPORTS ARCADE

**Open-source Wii Sports / Kinect in your browser — 16 first-person 3D webcam motion games, zero installs, zero paid APIs.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Games: 16 Playable](https://img.shields.io/badge/Games-16%20Playable-00e5ff.svg?style=flat-square)](#-all-16-playable-games)
[![Zero Backend](https://img.shields.io/badge/Backend-100%25%20Local%20Browser-22c55e.svg?style=flat-square)](#-architecture)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

[Quickstart](#-quickstart-in-10-seconds) • [All 16 Games](#-all-16-playable-games) • [Why Real Sports Arcade?](#-why-real-sports-arcade) • [Architecture](#-architecture) • [Add a Mini-Game](#-add-your-own-mini-game)

</div>

---

## ⚡ Why REAL SPORTS ARCADE?

Motion-controlled sports games usually require **$300+ VR headsets, dedicated consoles, or proprietary sensors**. Browser webcam demos are usually single-purpose hand-tracking toys rather than playable games.

**REAL SPORTS ARCADE** turns any standard laptop webcam into a full **first-person 3D motion gaming console** running 100% locally in your browser via **Three.js + MediaPipe Pose & Hand Landmarker + Web Audio API**:

| Feature | Traditional Motion Gaming | **REAL SPORTS ARCADE** |
| :--- | :--- | :--- |
| **Hardware Needed** | VR Headset / Kinect / Joy-Con | **Any laptop or desktop webcam** |
| **Setup Time** | Downloads, pairing & drivers | **Open `index.html` (`<10 seconds`)** |
| **Privacy & Cost** | Cloud accounts & subscriptions | **100% local in-browser, zero servers, free** |
| **Control Fallback** | Unplayable without hardware | **Built-in Mouse & Keyboard fallback** |

---

## 🚀 Quickstart in 10 Seconds

### Option 1: Zero-Install Local Server (Recommended for Webcam Permissions)
```bash
git clone https://github.com/<your-username>/real-sports-arcade.git
cd real-sports-arcade
npx serve .
```
Open `http://localhost:3000` in Chrome, Edge, or Brave, click **Allow** on the webcam prompt, and jump straight into any of the 16 games!

### Option 2: Python 1-Liner
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000` (or `http://localhost:8000/boxing-edition.html` for the standalone full-ring **REAL FIGHT: 3D Boxing** edition).

### Option 3: 1-Click GitHub Pages Deploy
Push this repo to GitHub and enable **Settings → Pages → GitHub Actions** — `.github/workflows/pages.yml` deploys your arcade live over HTTPS automatically!

---

## 🎮 All 16 Playable Games

| # | Game | Webcam Motion Controls | Mode & Scoring |
| :-: | :--- | :--- | :--- |
| 1 | **REAL FIGHT: 3D Boxing** | Left/right punches (anti-spam gated), raise both hands to **Guard**, lean to **Slip** | 100 HP Duel & Clean KOs |
| 2 | **Table Tennis (Ping Pong)** | 1:1 paddle tracking + wrist tilt topspin + forward smashes | First to 11 (Win by 2) |
| 3 | **Ground / Lawn Tennis** | Torso-lean baseline movement + overhead serve + forehand/backhand | Tennis Scoring (First to 2 Games) |
| 4 | **Badminton** | High flicks for deep clears + overhead smashes with shuttlecock drag | First to 11 Rally Point |
| 5 | **Squash Wall Volley** | 3D glass-court front & side wall rebounds above the red tin | First to 11 |
| 6 | **Neon Air Hockey** | Ultra-fast 1:1 mallet tracking + side-rail bank shots | First to 7 Goals |
| 7 | **Goalkeeper Penalty Saves** | **Dual-hand** glove tracking + torso dive across the goalmouth | 10-Shot Shootout (Save 6+) |
| 8 | **Cricket & Baseball Batting** | Timed swing through the glowing sweet-spot for Sixes & Home Runs | 12-Ball Powerplay |
| 9 | **Basketball Hoops** | Aim with hand position + upward wrist-flick jump shots | 12 Shots (+3 Swish / +2 Bucket) |
| 10 | **Neon 3D Bowling** | Slide to aim, pendulum swing to roll, wrist-tilt for pocket hook | 5 Frames (Strikes & Spares) |
| 11 | **Lightsaber / Sword Duel** | Position blade to **Parry** telegraphed arcs + directional counter-slashes | 100 HP Duel |
| 12 | **Olympic 3D Archery** | Aim reticle at moving targets + two-hand draw & gravity-drop release | 10 Arrows (Max 100 pts) |
| 13 | **Ninja Dual-Blade Slicer** | **Dual-hand** high-speed katana slicing with combo multipliers; avoid bombs | 45s Score Blitz |
| 14 | **Beat Puncher Rhythm** | Punch Cyan (Left) & Magenta (Right) blocks + **Duck** red walls on the beat | 45s Procedural Beat Run |
| 15 | **Dodgeball & Laser Wall** | Lean left/right & crouch under sweeping laser bars and dodgeballs | 45s Survival (3 Lives) |
| 16 | **Downhill Ski Slalom** | Torso-lean carving through Alpine gates + **Crouch** for aero-tuck turbo | 25 Slalom Gates |

> **Bonus Included:** `boxing-edition.html` is the standalone deep **REAL FIGHT** boxing edition with 4-step calibration, Training/Quick Fight/Survival/Championship modes, 4 AI fighters, and diagnostic telemetry.

---

## ✨ Key Features

- **👁️ First-Person Eyes View**: Every sport is built for immersive 1st-person perspective with 1:1 live hands, paddles, rackets, gloves, sabers, or skis.
- **🧠 Real-Time Computer Vision**: Runs Google's **MediaPipe PoseLandmarker + HandLandmarker** in WebAssembly/WebGL with an automatic optical-flow fallback.
- **🔊 Procedural Web Audio SFX**: Zero external audio files — every racket hit, ping-pong pop, lightsaber clash, pin crash, crowd cheer, and synth beat is synthesized live.
- **🖱️ Mouse & Keyboard Fallback**: Toggle fallback mode from the hub anytime to test or play without a camera (`Mouse Move`, `Click`, `Space`, `Esc`).
- **🏆 Persistent Arcade Records**: Tracks your wins, best rallies, top shot speeds, knockouts, strikes, and streaks locally in `localStorage`.

---

## 🏗️ Architecture

```mermaid
graph LR
    A[Browser Webcam Stream] --> B[MediaPipe Pose + Hand Landmarker]
    B --> C[MotionTracker: Smoothed Pose, Dual Hands, Velocity & Lean]
    C --> D[Active 3D Sport Module]
    D --> E[Three.js WebGL Renderer]
    D --> F[Procedural Web Audio SFX]
```

- **`index.html`** — Complete self-contained 16-game **REAL SPORTS ARCADE** suite (Hub + Shared Webcam/Tracker + 16 Sport Classes).
- **`boxing-edition.html`** — Standalone full-arena **REAL FIGHT** boxing game.
- **`.github/workflows/pages.yml`** — Zero-config GitHub Pages deployment pipeline.

---

## 🧩 Add Your Own Mini-Game

Every sport in `index.html` is a self-contained ES6 class following one tiny interface:

```javascript
class MyNewSport {
  constructor(scene, camera, sfx, tracker, onEnd) { /* build 3D arena */ }
  update(dt) { /* read tracker.pose.handX/Y, lHandX/Y, rHandX/Y, headX/Y */ }
  triggerServe() { /* optional Space / Click action */ }
  dispose() { /* clean up Three.js group */ }
}
```

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the 3-step checklist to plug a new sport into the hub in under 10 minutes.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
