<div align="center">

# Senecai

**Old crafts. New hands.**

An interactive 3D atlas of traditional crafts and a real-time robotic hand teleoperation studio, built for **Junction 2026 (Rokoko Track)**.

[![Live Demo](https://img.shields.io/badge/Live_Demo-senecai--demo.vercel.app-2f6b3a?style=flat-square)](https://senecai-demo.vercel.app)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-20232a?style=flat-square&logo=react&logoColor=61dafb)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-React_Three_Fiber-101517?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Junction 2026](https://img.shields.io/badge/Junction_2026-Rokoko_Track-9a4b2c?style=flat-square)](https://www.hackjunction.com/)

<br />

<img src="docs/media/hero-globe.png" alt="Senecai 3D parchment atlas globe displaying 335 traditional world crafts" width="100%" />

</div>

## Overview

Senecai explores how motion capture and dexterous robotic hands can record, replay, and teach physical craft traditions. Visitors start on a 3D parchment atlas pinning 335 traditional crafts and instruments across five regions, then step into a playable **12-hole Alto C Ocarina** stage where their hand movements drive dual 6-DoF Inspire RH56-style robot hands in real time.

Every input source (Rokoko Smartgloves, an offline MediaPipe webcam emulator, or keyboard and mouse) compiles down to the same **Rokoko JSON v3** frame format. Downstream retargeting, 3D rendering, audio synthesis, take recording, and hardware streaming work identically regardless of whether real motion-capture gloves are attached.

## Playable craft: 12-hole Alto C Ocarina

<img src="docs/media/ocarina-stage.png" alt="Playable 12-hole Alto C Ocarina 3D stage with dual articulated Inspire robot hands, fingering HUD, and playback controls" width="100%" />

- **Dual 3D robot hands:** Articulated left and right Inspire RH56-style hands position over a 3D STL ocarina (`React Three Fiber` + `Three.js`) with switchable Front, Top, and Side camera presets.
- **Acoustic and physical fingering:** Covered fingertip holes map through a 12-hole Alto C fingering table (`C5` to `F6`) to a Web Audio synthesizer, gated by live microphone blow detection with configurable sensitivity and noise floor.
- **Guided lessons and calibration:** Includes an interactive hole-calibration wizard, a 6-second open/fist hand calibration pass, and timed songs with adjustable playback speed (`0.5x` to `2.0x`).

## Song market and deterministic replay

<img src="docs/media/song-market.png" alt="Senecai Song Market modal listing built-in and community ocarina takes" width="100%" />

Recorded takes capture synchronized 60fps hand kinematics, hole states, sounding MIDI notes, and `0..1000` Inspire motor targets. Any take from the Song Market (12 built-in public-domain melodies plus user-published recordings) replays on the 3D robot hands, plays audio, and streams motor commands to the hardware bridge identically to live teleoperation.

Storage sits behind an async `SongStorage` interface (`web/src/crafts/ocarina/market/`). When `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are configured, uploads sync to Supabase with anonymous auth and Row Level Security (`supabase/migrations/`); otherwise the app falls back to browser IndexedDB with zero setup.

## System architecture

<img src="docs/media/architecture.png" alt="Senecai unified motion-to-robot pipeline architecture diagram" width="100%" />

### Engineering decisions

1. **Unified frame contract:** `web/src/rokoko/build.ts` converts MediaPipe landmarks and keyboard state via forward kinematics into Rokoko Studio JSON v3 frames, while `bridge/src/` converts Rokoko Device SDK RGMP v2 (OpenXR joints) into the same JSON v3 schema. No code downstream of `parseFrame()` branches on the input device.
2. **Zero-re-render 60fps hot path:** `web/src/input/pipeline.ts` separates per-frame hand pose data into a mutable `live` store read inside Three.js `useFrame` loops, keeping Zustand strictly for slow UI state (source selection, settings, calibration). Hardware and camera streams activate only while a mounted view holds an input demand via `useInputDemand()`.
3. **Fault-tolerant glove bridge:** `bridge/src/index.js` listens simultaneously for Rokoko Studio UDP (`:14043`) and Rokoko Device SDK TCP (`:12277`). `bridge/src/arbiter.js` automatically fails over if the active source stops sending hand data for 500 ms, and malformed datagrams are dropped without crashing connected browser clients.
4. **Calibrated 6-DoF retargeting:** `web/src/robot/retarget.ts` sums per-finger flexion and normalizes it against each user's open-hand and fist calibration before emitting `0..1000` Inspire RH56 angles (`toInspireAngles`) to both the 3D stage and `bridge/src/robot-output.js`.
5. **Automated test coverage:** 31 unit test files across `web` (`vitest`) and `bridge` (`node:test`) verify retargeting math, ocarina fingering, deterministic seed generation, globe geo/hit testing, RGMP/LZ4 decoding, and bridge arbitration.

## Quick start

```bash
git clone https://github.com/Dan-Banfield/Senecai.git
cd Senecai
npm install          # copies MediaPipe WASM and hand model for offline tracking
npm run dev          # opens http://localhost:5173
```

Click **Choose input** in the top-right cartouche and pick a source:

| Input source | How it works |
| --- | --- |
| **Webcam (glove emulator)** | Runs MediaPipe Hand Landmarker locally in WASM and emits Rokoko JSON v3 frames. Hold your palm facing the camera. |
| **Rokoko Smartgloves** | Connects over WebSocket (`ws://localhost:14044`) to the local Node.js bridge receiving Rokoko Studio or Device SDK frames. |
| **Keyboard + mouse** | Right hand: `A S D F G` curl thumb to little finger, `Space` makes a fist, `H` crosses thumb across palm, mouse moves wrist. Left hand: `Z` toggles fist, arrow keys rotate wrist. |

Running the 6-second open/fist calibration from the input drawer improves finger-to-hole accuracy on both webcam and gloves.

## Hardware bridge and development commands

Run all commands from the repository root (`npm` workspaces monorepo with `web` and `bridge`):

```bash
npm run dev          # Vite dev server (http://localhost:5173)
npm run build        # TypeScript check + production Vite bundle
npm test             # Web (Vitest) and Bridge (node:test) test suites
npm run typecheck -w web

npm run bridge       # Glove bridge: Studio UDP :14043 -> WebSocket :14044
npm run bridge:sdk   # Same, plus spawns rkk-hand-solver --emit-openxr (Linux)
npm run fake-sdk     # Synthetic RGMP v2 solver for testing the bridge without gloves
npm run fake-studio  # Synthetic Studio UDP stream (pass `-- --lz4` for LZ4 frames)
```

## Hosting

The web client deploys as a static SPA on Vercel (`vercel.json` builds `web/dist` and rewrites client routes to `index.html`). The hardware bridge runs locally on the machine connected to the gloves and robot hands.

To enable the shared Supabase Song Market, copy `web/.env.example` to `web/.env.local` (or set the variables in Vercel) and apply `supabase/migrations/20261115000000_ocarina_songs.sql`:

```env
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-key>
```

## Repository structure

```text
Senecai/
├── web/                    # React 19 + TypeScript + Three.js + globe.gl frontend
│   └── src/
│       ├── crafts/         # Playable Ocarina engine, Song Market, 335-craft catalog
│       ├── globe/          # Parchment atlas renderer, geo math, hit-testing
│       ├── input/          # Webcam, Rokoko WebSocket, keyboard sources & hot-path store
│       ├── robot/          # 6-DoF Inspire RH56 retargeting & 3D RobotHand model
│       └── rokoko/         # Rokoko JSON v3 parser and FK frame builder
├── bridge/                 # Node.js UDP/RGMP-to-WebSocket bridge & robot output stub
├── supabase/migrations/    # PostgreSQL schema and RLS policies for Song Market
└── docs/media/             # Rendered screenshots and architecture diagram
```

## Built by

- [Dan Banfield](https://github.com/Dan-Banfield)
- [RandomGeeb](https://github.com/RandomGeeb)
