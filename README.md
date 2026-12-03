<div align="center">

# Senecai

**Old crafts. New hands.**

Motion capture and robotic hands for preserving traditional crafts, built for **Junction 2026 (Rokoko Track)**.

[![Live Demo](https://img.shields.io/badge/Live_Demo-senecai--demo.vercel.app-2f6b3a?style=flat-square)](https://senecai-demo.vercel.app)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-20232a?style=flat-square&logo=react&logoColor=61dafb)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-React_Three_Fiber-101517?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Junction 2026](https://img.shields.io/badge/Junction_2026-Rokoko_Track-9a4b2c?style=flat-square)](https://www.hackjunction.com/)

<br />

<img src="docs/media/hero-globe.png" alt="Senecai 3D parchment atlas globe displaying 335 traditional world crafts" width="100%" />

</div>

## Why we built Senecai

Hundreds of traditional crafts and niche musical instruments survive only in the muscle memory of a shrinking number of living masters. Video shows what a performance looks like from the outside, and books explain the theory, yet neither preserves the exact finger placement, curl, and timing that actually make a craft work. When a master stops teaching, that physical knowledge disappears with them.

Senecai is built to preserve that movement permanently. A skilled practitioner puts on Rokoko Smartgloves and performs their craft as they normally would. Their exact hand movements appear live on robotic hands on screen, where they can calibrate the fit, review the take, and refine it until it matches the real technique. Once recorded, that performance is saved as reusable 3D hand motion, so future generations can inspect it from any angle on screen or replay it directly on physical robot hands to learn the craft firsthand.

We built Senecai over a weekend for **Junction 2026 (Rokoko Track)** as our submission for the European tech renaissance.

## From master to learner

### 1. A living atlas of traditional crafts

Visitors start on an interactive 3D parchment globe pinning **335 traditional crafts and instruments** across five regions, from European clay flutes to regional string instruments and handcrafts. Playable crafts open straight into an interactive 3D stage; the rest map the broader archive Senecai is designed to grow into as more masters record their techniques.

### 2. Capture, preview, and refine on the 12-hole Alto C Ocarina

<img src="docs/media/ocarina-stage.png" alt="Playable 12-hole Alto C Ocarina 3D stage with dual articulated Inspire robot hands, fingering HUD, and playback controls" width="100%" />

Our first playable craft is the **12-hole Alto C Ocarina**, developed in Budrio, Italy in 1853. Its pitch depends on how cleanly every fingertip seals its hole, which makes it an honest test of fine finger capture and retargeting.

A performer wears Rokoko Smartgloves (or tests the workflow immediately using a webcam or keyboard), runs a 6-second open/fist hand calibration and an interactive hole-calibration wizard, and sees dual articulated Inspire RH56-style robot hands mirror their fingers live over a 3D STL ocarina. Covered holes map through the 12-hole fingering table (`C5` to `F6`) to a Web Audio synthesiser gated by live microphone breath detection, so notes sound only when the player actually blows. Switchable Front, Top, and Side camera views let performers verify finger alignment and let learners study every movement up close, while timed lessons (`0.5x` to `2.0x`) turn recorded takes into guided practice.

### 3. Preserve and share in the Song Market

<img src="docs/media/song-market.png" alt="Senecai Song Market modal listing built-in and community ocarina takes" width="100%" />

Every saved take records synchronised 60fps hand kinematics, hole coverage, sounding notes, and `0..1000` physical robot motor targets. Performers can publish takes to the **Song Market** alongside 12 built-in public-domain melodies. Anyone can preview a song, download it into guided lesson mode, or hit Play to watch the 3D robot hands perform the exact recorded movements while streaming the same motor commands to real hardware.

## Under the hood

<img src="docs/media/architecture.png" alt="Senecai unified motion-to-robot pipeline architecture diagram" width="100%" />

### Engineering decisions

1. **One frame format for every device:** `web/src/rokoko/build.ts` converts MediaPipe webcam landmarks and keyboard input via forward kinematics into Rokoko Studio **JSON v3** frames, while `bridge/src/` converts Rokoko Device SDK RGMP v2 (OpenXR joints) into the same schema. Nothing downstream of `parseFrame()` branches on the input source, so hardware and browser demos share the exact same pipeline.
2. **Zero-re-render 60fps hot path:** `web/src/input/pipeline.ts` splits per-frame pose data into a mutable `live` store read inside React Three Fiber `useFrame` loops, leaving Zustand solely for slow UI state (source choice, settings, calibration). Cameras, tracking, and bridge connections start only while a mounted view holds an input demand via `useInputDemand()`.
3. **Fault-tolerant hardware bridge:** `bridge/src/index.js` listens for Rokoko Studio UDP (`:14043`) and Rokoko Device SDK TCP (`:12277`) at the same time. `bridge/src/arbiter.js` automatically fails over if the active stream stops sending hand data for 500 ms, and malformed datagrams are dropped without taking down connected browser sessions.
4. **Calibrated 6-DoF robotic retargeting:** `web/src/robot/retarget.ts` sums each finger's flexion and normalises it against the user's open-hand and fist calibration, emitting `0..1000` Inspire RH56 motor angles (`toInspireAngles`) to both the 3D stage and `bridge/src/robot-output.js`.
5. **Swappable storage and test coverage:** The Song Market sits behind an async `SongStorage` seam (`web/src/crafts/ocarina/market/`), using Supabase (anonymous auth + Row Level Security in `supabase/migrations/`) when configured and falling back to browser IndexedDB otherwise. 31 unit test files across `web` (`vitest`) and `bridge` (`node:test`) cover retargeting math, ocarina fingering, deterministic seed generation, globe geo/hit-testing, RGMP/LZ4 decoding, and bridge arbitration.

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
