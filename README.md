# skill-video-editor

Professional Short-Form Content Creator & Cinema 3D Video Editor skill (`SKILL.md`) for Antigravity and `SKILL.md`-compatible AI coding agents.

[Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

---

## Bahasa Indonesia

Skill ini mengubah AI coding agent menjadi **Video Editor Konten Kreator & Cinema 3D Look-Dev Profesional** yang menghasilkan video vertikal/horizontal siap tayang dengan retensi tinggi, psikologi tata letak HUD presisi, serta optimasi mandiri terukur:

1. **Konsultasi Pra-Produksi Terstruktur (`ask_question`):** Memastikan rasio aspek (`9:16` Reels/TikTok/Shorts, `16:9` YouTube, `4:5`, `1:1`), durasi & ritme beat, stack visual (Three.js/WebGL + GLSL), konsistensi satu suara narasi + SFX, serta komposisi watermark/judul sebelum render.
2. **Standar One-Shot Cinema (`V15`: `9.39/10`, Bukan Video Slide):** Setiap video Three.js wajib memakai **1 dunia 3D persisten utuh** dengan pergerakan kamera kontinu (`camKeys` / spline) dan evolusi fisik berurutan (bukan modul `stage-*.js` terpisah yang crossfade seperti slide), ditambah rumus frustum portrait `9:16` serta daftar larangan primitif WebGL.
3. **Retensi Konten Kreator & Psikologi HUD 3 Elemen:** Menerapkan *0.5s Cold Open*, *pattern interrupt* tiap `1.0-1.8s`, jeda vakum ketegangan `220ms` sebelum drop klimaks, serta tata letak 3 elemen HUD sesuai *Gestalt Law of Proximity* (Judul tengah-atas proporsional `14.5cqw`, `@mention` tepat di bawah poros vertikal judul, subtitle kinetik kata-per-kata tanpa bingkai kotak di zona aman bawah `24cqw`, tanpa label slide, jarak kata aktif lega).
4. **Cinema Three.js & GLSL Look-Dev:** Awan badai volumetrik *domain-warped FBM* terkompresi *Reinhard*, kabut ketinggian *world-space* via `onBeforeCompile` tanpa tepi kartu kotak, cabang petir fraktal terlas via normal vertex shader `uRadiusDelta`, siluet vegetasi *matte* organik, modulasi eksposur linier *post-processing*, serta gelombang kejut Mach tunggal di dalam frustum kamera.
5. **Pipeline Audio & Render GPU Deterministik:** Sinkronisasi satu suara narasi + SFX stereo 48kHz (`volumedetect` terkunci dalam JSON timeline), render frame deterministik (`window.__renderFrame(frameIndex, fps)`) lewat Playwright ANGLE D3D11 + pipa FFmpeg MJPEG ke `H.264` + `AAC`, dan ekstraksi otomatis 8 frame MP4 untuk audit visual.
6. **Rubrik 7 Kriteria & Hill Climbing 3 Pengaman Wajib:** Optimasi iteratif diaudit secara objektif pada 8 frame MP4 dengan **Best-So-Far Rollback** (`.best-snapshot/`), **Adaptive Step Size** (`EXPLORE` -> `MEDIUM` -> `FINE` -> `MICRO`), serta **Patience + Random Restart** (teruji menaikkan draf 5 detik dari baseline `V1: 4.40/10` ke puncak global `V15: 9.39/10` dan menggagalkan *Random Restart* `V16: 8.73/10` lewat rollback otomatis).

### Struktur Repositori

```text
skill-video-editor/
├── .gitignore
├── README.md
└── skills/
    └── video-editor/
        ├── SKILL.md
        └── references/
            ├── one-shot-architecture.md
            ├── shortform-retention-and-hud.md
            ├── cinema-threejs-lookdev.md
            ├── render-and-audio-pipeline.md
            ├── evaluation-rubric.md
            └── hill-climbing-protocol.md
```

### Cara Pemasangan (Antigravity)

Salin folder `skills/video-editor` ke salah satu lokasi berikut:
- **Global (aktif di semua proyek):** `~/.gemini/config/skills/video-editor`
- **Workspace tertentu:** `<project-root>/.agents/skills/video-editor`

---

## English

This repository provides a modular `video-editor` agent skill that turns an AI coding agent into a **Professional Short-Form Content Creator & Cinema 3D Video Editor**.

### Key Capabilities
- **Pre-Production Consultation:** Uses `ask_question` to lock aspect ratio (`9:16`, `16:9`, `4:5`, `1:1`), duration/pacing, visual stack, single-voice TTS + SFX lock, and watermark/title constraints upfront.
- **One-Shot Cinema Standard (`V15`: `9.39 / 10`, Not Slides):** Mandates one persistent unified 3D world with unbroken `camKeys` / spline camera choreography and causal physical state evolution (bans `beatEnvelope` fade-out/pop-in slide decks), portrait frustum math verification, and anti-primitive GLSL craft rules.
- **Short-Form Retention & Psychology-First 3-Element HUD:** Enforces 0.5s cold opens, `1.0-1.8s` pattern interrupts, `220ms` pre-drop tension vacuums, Gestalt-aligned top header + `@mention`, and borderless word-by-word kinetic subtitles inside mobile safe zones (`24cqw`, non-pinched active word spacing, `0.92 -> 1.0` entrance opacity).
- **Cinema Three.js & GLSL Look-Dev:** Domain-warped volumetric FBM clouds with Reinhard flash highlight compression, `onBeforeCompile` world-space height fog, radial-normal bolt thickness (`uRadiusDelta`) with welded branches, true linear-space post-processing `uExposure`, and single-crest Mach shockwaves calibrated to the portrait frustum.
- **Deterministic GPU Render & Audio Lock:** Single-voice TTS caching + procedural 48kHz stereo SFX mixed to an authoritative `timeline.json`, piped frame-by-frame via ANGLE D3D11 + FFmpeg (`image2pipe` -> H.264/AAC), and auto-sampled into 8 MP4 diagnostic PNGs.
- **7-Criterion Rubric & 3-Safeguard Hill Climbing:** Text-only subagent audits on MP4-extracted frames enforced with **Best-So-Far Rollback**, **Adaptive Step Size**, and **Patience + Random Restart** (empirically verified climbing from `4.40 / 10` to `9.39 / 10`).

### Installation

Clone and copy `skills/video-editor/` into:
- **Global:** `~/.gemini/config/skills/video-editor`
- **Project-local:** `<your-workspace>/.agents/skills/video-editor`
