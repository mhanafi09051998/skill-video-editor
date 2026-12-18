# Hill-Climbing Self-Learning Protocol (3 Mandatory Safeguards)

When optimizing video drafts iteratively toward peak professional quality, never
keep a worse or tied version and never stop prematurely while the score is still
climbing. Enforce **Hill Climbing with 3 Mandatory Safeguards** until hitting
verified global convergence.

---

## Safeguard 1: Best-So-Far Rollback (`.best-snapshot/`)
Before modifying code for candidate `v{K}`, always back up the current `globalBest`
source files (`draft.html`, `src/draft/*`) into `.best-snapshot/`:
- **On `PROMOTE_v{K}` (`avg > globalBest` AND `min >= 8.5`):**
  1. Set `globalBest = { version: v{K}, score: avg }`.
  2. Overwrite `.best-snapshot/` with `v{K}`'s files.
  3. Reset `noImproveCount = 0`.
- **On `ROLLBACK` (`avg <= globalBest` OR `min < 8.5`):**
  1. **Immediately restore** `draft.html` and `src/draft/*` from `.best-snapshot/`.
  2. Copy `.best-snapshot/`'s MP4 when finalizing so `draft-5s-final.mp4` matches the true highest-scoring commit byte-for-byte.
  3. Increment `noImproveCount += 1`.

---

## Safeguard 2: Adaptive Step Size (`stepScale`)
Shrink parameter change magnitude dynamically as you climb closer to the peak:
- **`EXPLORE (0.85)`:** Broad structural basin jump during a **Random Restart** (new camera framing arc, lighting/split-tone ratio, and fractal VFX RNG seed).
- **`MEDIUM (0.45)`:** Multi-file recovery or major architectural refinement (2-3 modules, e.g. removing isolated regression culprits while keeping verified additions).
- **`FINE (0.20 - 0.22)`:** Conservative polish near a high peak (`globalBest >= 9.15`; tune 1-2 targeted parameters in 1-2 files without touching stable clouds, shaders, or HUD).
- **`MICRO (0.10)`:** Single subtle localized parameter tweak when `globalBest >= 9.30` (e.g., adjusting a single rim-light intensity curve).

Decay `stepScale` by `~0.5x` on consecutive wins or slight overshoot, and isolate only the failing component if a multi-change pass drops.

---

## Safeguard 3: Patience (`N = 2`) + Random Restart (Global Escape)
- Track consecutive non-improving candidates (`noImproveCount`) in the current basin with patience limit **`N = 2`**.
- When `noImproveCount` reaches `2` (or right after reaching a converged local summit), trigger a **Mandatory Random Restart** (`stepScale = EXPLORE 0.85`) cleanly from `.best-snapshot/`:
  1. Jump to an orthogonal high-craft cinematic basin (e.g., heroic low-angle close telephoto arc, fresh lightning fractal seed, distinct split-tone lighting ratio) while keeping strict UI safe zones intact.
  2. Render, extract 8 MP4 frames, and audit head-to-head against `globalBest`:
     - **If Random Restart beats `globalBest`:** Promote it to `globalBest`, reset `noImproveCount = 0`, decay `stepScale` -> `FINE (0.22)`, and continue hill climbing inside the new basin until `noImproveCount == 2`.
     - **If Random Restart scores lower (`<= globalBest`):** Roll back immediately to `.best-snapshot/` (`globalBest`) and **STOP** (proving the Champion peak is robust against orthogonal basins).

---

## Empirical Convergence Benchmark (`petir-threejs-video`, `V1 - V16`)

| Stage | Step Size | Outcome | Avg Score | Root Finding / Lesson |
| :--- | :--- | :--- | :---: | :--- |
| `V1 - V7` | Iterative | `V7` Promoted | `4.40 -> 8.93` | Removed CG cylinders, replaced mist cards with `onBeforeCompile` height fog, clamped Mach `waveR <= 0.74` inside portrait frustum `r_corner ~ 0.644` |
| `V8` | Broad multi-edit | **ROLLED BACK -> V7** | `8.31` | Smooth tuft normals turned pines into clay blobs; unclamped Beer-Powder blew out clouds (`V8` discarded cleanly) |
| `V9` | Clean on `V7` | **PROMOTED** | `9.07` | Kept V8's 5-octave curl smoke + terrain strata while preserving V7 crisp pines & single Mach ring |
| `V10` | Targeted fix | **PROMOTED** | `9.17` | Replaced `mesh.scale.set(0.55,1,0.55)` (root gap bug) with vertex-normal `uRadiusDelta` + Reinhard cloud flash compression |
| `V11` | Multi-edit | **ROLLED BACK -> V10** | `8.96` | World normal bump caused cyan ridge blotches (`Look-Dev: 8.4`); Mach RGB dispersion created orange halo on `f06` |
| `V12` | `MEDIUM (0.45)` | **PROMOTED** (`0/2`) | `9.29` | Stripped both V11 culprits; kept asymmetric matte pines (`roughness: 0.78`), frustum-accurate corner boulders, deeper cloud contrast, `f08` cinders |
| `V13` | `FINE (0.22)` | **PROMOTED** (`0/2`) | `9.33` | Enlarged crossarm insulator corona (`0.0075`), thicker catenary wire (`0.017`), smooth upper `f06` plasma trail (`Teknis: 9.4`) |
| `V14` | `MICRO (0.10)` | **ROLLED BACK -> V13** (`1/2`) | `9.33` | Tied visually; signaled local plateau onset |
| `V15` | `FINE (0.20)` | **CHAMPION** (`0/2`) | **`9.39`** | Boosted `fgRimLight` on wet bottom boulders + `hookFlash * 1.42` for `0.25s` cold open (`Hook: 9.4`, `Clouds: 9.4`) |
| `V16` | `EXPLORE (0.85)` | **RANDOM RESTART -> V15** | `8.73` | Heroic low-angle close cam pushed truss/cables behind bottom captions; lifted vignette `0.70` flattened storm contrast -> rolled back cleanly to `V15` (`9.39`) |
