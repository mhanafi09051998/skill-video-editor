# 7-Criterion Video QA Evaluation Rubric

Every rendered iteration (`v{N}`) MUST be audited honestly on all **8 MP4-extracted diagnostic PNGs** (`f01.png` to `f08.png`) inside a fresh read-only `research` subagent returning text-only findings. Never inspect bulk PNG frames directly inside a long main coding conversation, and never inflate scores.

---

## 1. Strict Calibration Anchor Scale (`1.0 - 10.0`)
- **`< 5.0`:** Amateur WebGL / obvious CG primitives (`TubeGeometry` cutoff, flat cylinder shockwaves, bloom whiteout, overlapping HUD).
- **`5.0 - 6.9`:** Solid prototype with visible geometric seams (flat mist-card top borders, starburst spoke timing bugs, horizontal tonal sky bands, missing tension dip).
- **`7.0 - 8.4`:** Strong cinematic draft with localized flaws or isolated shader regressions (e.g., mountain specular noise, slightly soft shockwave ring, missing `f07` aftermath motion).
- **`8.5 - 8.9`:** Production-ready pro creator standard across all core beats with minor cosmetic polish remaining.
- **`9.0 - 9.4`:** Benchmark cinema 3D quality (organic silhouettes, sculpted clouds even during peak flash, welded fractal lightning, razor-clean shockwave physics, high-contrast typography).
- **`9.5+`:** Festival / flagship broadcast grade on that specific dimension; reserve strictly for genuinely standout execution (`>= 9.5` cannot coexist with any visible artifact).

---

## 2. The 7 Evaluation Criteria

| # | Criterion | Key Audit Signals Across `f01` - `f08` |
| :--- | :--- | :--- |
| **1** | **Look-Dev & Lighting** | Cohesive color palette, wet ridge/truss specular wrap, clean pine/rock shading (zero clay blobs or specular cyan aliasing), sculpted `f04` vacuum drop, corner balance |
| **2** | **Volumetric Atmosphere & Clouds** | Layered 3D cumulonimbus depth, smooth horizon feathering (zero mid-sky/mist-card seams), bright crevices without flat white-grey blowout behind the header at `f01` and `f05` |
| **3** | **Hook, Pacing & One-Shot Continuity** | Immediate `0.25s` scroll-stopping cold open (`f01`), **continuous unbroken camera travel inside one persistent 3D world** (zero slide-style `beatEnvelope` fade swaps or hard cuts into empty voids), crisp escalation (`f02`-`f03`), palpable anticipation dip, explosive payoff, strong `f08` ending beat |
| **4** | **Climax & VFX Physics** | Organic corona/energy filaments, seamless welded branches & conduits (`rootFade: 0`, zero detached dots or mid-air cutoffs), zero `flatShading` hero blobs or hollow toy cylinders, smooth streamer/signal handoff, zero spoke starburst at impact, unbroken beaded decay |
| **5** | **Aftermath & Shockwave** | Single crisp Mach shockwave (3D perspective, no double/jelly rings, blurry 2D screen circles, or RGB halos), crosswind embers + thermal swirl, curl-eddy ionized smoke, persistent cooling glow through `f08` |
| **6** | **Typography & UI Safe Zones** | Strict 3-element HUD (`#video-title`, centered `@mention` beneath title, borderless `24cqw` captions), zero card/blur clutter, `>= WCAG AA` contrast on every frame (no `opacity: 0` mid-fade gaps), balanced active-word spacing (no pinched words), active keyword held through `f08` |
| **7** | **Technical Sharpness & Encode** | Zero WebGL clipping, stair-step aliasing on catenary wires/lattice, `yuv420p` gradient banding, or console errors |

---

## 3. Promotion vs Rollback Gate
Compute the exact arithmetic average:
`avg = (C1 + C2 + C3 + C4 + C5 + C6 + C7) / 7`

- **PROMOTE:** Only when `avg > globalBest.score` **AND** `min(C1..C7) >= 8.5`.
- **ONE-SHOT ANTI-SLIDE CAP:** If a Three.js video uses slide-deck stage swaps (disjoint modules popping/crossfading into an empty void instead of continuous camera motion in one persistent 3D world), cap `C3` and `C4` at `<= 7.0` so slide templates can never pass promotion.
- **ROLLBACK:** Whenever `avg <= globalBest.score` (regression or no-op tie) **OR** any single criterion drops below `8.5`. Immediately restore `.best-snapshot/` so future steps never compound a flaw.
