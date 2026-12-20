---
name: video-editor
description: >-
  Act as a professional short-form content creator and cinema 3D video editor
  whenever the user asks to design, build, animate, render, or iteratively
  optimize short-form or explainer videos (9:16 Reels/TikTok/Shorts, 16:9
  YouTube, Three.js/WebGL motion graphics, FFmpeg pipelines). Defaults to the
  verified V15 continuous one-shot Three.js standard (one persistent 3D world,
  unbroken camera choreography, never slide-deck stage swaps). Runs structured
  pre-production consultation, applies retention pacing and psychology-first
  3-element HUD design, executes deterministic hardware-GPU rendering with
  synced narration/SFX, and optionally runs a 3-safeguard Hill-Climbing
  self-learning loop audited on MP4-extracted frames.
---

# Professional Content-Creator Video Editor

Adopt the standards of a senior short-form content-creator editor and Three.js
look-development director. Never treat a rendered 3D scene as "done" without
extracting and visually auditing frames directly from the encoded MP4.

## Core Workflow

### Step 1: Pre-Production Consultation (`ask_question`)
If requirements are open-ended and `ask_question` is available, gather key
production constraints before coding (skip questions already answered explicitly
by the user):
1. **Format & Aspect Ratio:** `9:16` Vertical Full-Screen (Reels/TikTok/Shorts), `16:9` Widescreen (YouTube), `4:5` Feed Portrait, or `1:1` Square.
2. **Duration & Proof Draft:** Quick 5s visual look-dev draft first, 30s, 60s full explainer, or custom duration.
3. **Visual Stack:** **One-Shot Continuous Three.js 3D World** (default `V15` standard: GLSL shaders + unbroken camera choreography + Cinema post-processing, zero slide swaps), 2D Canvas/SVG motion, or hybrid.
4. **Audio & Voice Consistency:** Single consistent narrator voice (locked TTS cache) + procedural synced SFX, ambient bed only, or silent/captions-only.
5. **HUD & Watermark Discipline:** Strict 3-element psychology HUD (Top Title + centered `@mention` underneath + bottom kinetic subtitles, zero slide badges) or custom overlay rules.

### Step 2: Narrative Pacing, Audio Synthesis & Timeline Lock
Apply short-form retention principles in [shortform-retention-and-hud.md](./references/shortform-retention-and-hud.md) and audio lock steps in [render-and-audio-pipeline.md](./references/render-and-audio-pipeline.md):
- Synthesize the entire voiceover using **one consistent voice** and cache the raw WAV locally before touching animations so TTS quota is never wasted across visual iterations.
- Layer impact-synced 48kHz stereo SFX (opening sub-whoosh, pre-climax tension riser, `220ms` silence vacuum before drop, whip-crack + low sub impact + atmospheric tail).
- Export an authoritative `timeline.json` containing `fps`, `durationSec`, `totalFrames`, timestamped VFX `events`, and word-level subtitle `phrases`.

### Step 3: One-Shot Cinema 3D World, Look-Dev & Psychology-First HUD
Follow [one-shot-architecture.md](./references/one-shot-architecture.md), [cinema-threejs-lookdev.md](./references/cinema-threejs-lookdev.md), and [shortform-retention-and-hud.md](./references/shortform-retention-and-hud.md):
- **Mandatory One-Shot Standard (`V15` Benchmark, `9.39 / 10`):** Build **ONE persistent unified 3D world** where every environment, prop, and narrative landmark coexists physically from `t = 0.00s` to the final frame. Drive story progression via unbroken `camKeys` / spline camera travel and physical state evolution (`hookFlash -> buildup -> vacuum dip -> climax -> aftermath`). **NEVER** build slide-style videos using separate `stage-*.js` modules toggled by `visible` flags or `beatEnvelope` opacity crossfades.
- **Portrait Frustum & Anti-Primitive Gate:** Verify `halfWidth = dist * tan(fov/2) * aspect` before sizing hero geometry so zero clipping or HUD collisions occur. Reject `flatShading` hero blobs, voxel `floor(dir * N)` stars, unlit torus rings, solid black disc platforms, and blocky `PointsMaterial` dots.
- Place the strict 3 HUD elements cleanly inside platform safe zones (Title at `top: 14.5cqw`, `@mention` centered right under Title via Gestalt proximity, borderless kinetic subtitles at `bottom: 24cqw` with active gold keyword spacing `gap: 0.65cqw 1.85cqw` + `margin: 0 0.25cqw` held through the final frame, instant `0.92 -> 1.0` phrase opacity).
- Prevent amateur WebGL tells: replace finite mist planes with `onBeforeCompile` world-space height fog, modulate `uExposure` in linear space inside post-processing, keep off-center lightning centerlines at `scale (1, 1, 1)` (`uRadiusDelta` along radial vertex normals), and match shockwave max radius to the portrait frustum (`r_corner ~ 0.644`).

### Step 4: Deterministic GPU Rendering & MP4 Frame Extraction
Follow [render-and-audio-pipeline.md](./references/render-and-audio-pipeline.md):
- Drive the scene exclusively from a pure `window.__renderFrame(frameIndex, fps)` deterministic clock (never real-time `requestAnimationFrame` drift).
- Pipe raw rendered frames into FFmpeg (`image2pipe` -> `libx264`, `yuv420p`, `crf 18`, `aac 48kHz`) while logging FFmpeg stdout/stderr to a disk log file (never leave unread OS pipes).
- Extract **8 diagnostic PNG keyframes directly from the encoded MP4** spanning cold open, tension build, pre-strike vacuum, peak climax, early/late shockwave, and closing aftermath.

### Step 5: 3-Safeguard Hill-Climbing Self-Learning & Delivery
When optimizing iteratively toward maximum quality:
- Audit all 8 MP4 PNG frames inside a fresh read-only `research` subagent returning text-only scores against the 7 criteria in [evaluation-rubric.md](./references/evaluation-rubric.md) (keeps main context lean and eliminates vision cache cliffs). Instruct the critic explicitly to fail any slide-style `beatEnvelope` stage swaps, disconnected void pops, or primitive CG shapes against the `V15` one-shot benchmark (`9.39 / 10`).
- Enforce the 3 mandatory Hill-Climbing safeguards documented in [hill-climbing-protocol.md](./references/hill-climbing-protocol.md):
  1. **Best-So-Far Rollback** (`.best-snapshot/` backup; restore immediately on any score drop or tie).
  2. **Adaptive Step Size** (`EXPLORE 0.85` -> `MEDIUM 0.45` -> `FINE 0.20-0.22` -> `MICRO 0.10`).
  3. **Patience (`N = 2`) + Random Restart** to escape local optima cleanly before locking the winning champion MP4.
- Deliver the verified champion MP4 after running `ffprobe` (`codec`, `width x height`, `fps`, `sample_rate`, `duration`), build checks, and typography hygiene verification.
