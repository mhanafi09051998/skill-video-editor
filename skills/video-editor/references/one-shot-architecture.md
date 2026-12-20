# One-Shot Cinema Three.js Architecture (V15 Standard)

Every Three.js animated video produced with this skill (5s proofs, 30s reels,
60s explainers, or 16:9 YouTube) MUST be built as **one continuous unbroken
one-shot camera take inside a single persistent 3D world**, modeled on the
verified `petir-threejs-video` **`V15` benchmark (`9.39 / 10`)**.

Never build slide-deck videos dressed up in WebGL: no separate floating stage
modules popping in and out, no `beatEnvelope` opacity crossfades hiding one
scene to show another, and no empty black void swaps.

---

## 1. Slide-Deck Anti-Pattern vs One-Shot Cinema Standard

| Dimension | Slide-Deck Anti-Pattern (BANNED) | One-Shot Standard (`V15`: `9.39 / 10`) |
| :--- | :--- | :--- |
| **World Structure** | Disjoint `stage-*.js` modules toggled by `visible` or `beatEnvelope` alpha fades | **One unified persistent 3D world** coexisting in shared world coordinates from `t = 0.00s` to the final frame |
| **Transitions** | Object A fades out into empty fog, unrelated Object B fades in at `(0, 0, 0)` | **Unbroken camera travel** between physically connected landmarks, plus organic state evolution inside the same scene |
| **Environment** | Empty dark sky + isolated floating geometric icon or card diagram | Grounded environment: volumetric sky dome, terrain or architectural set, world-space height fog, foreground framing props |
| **Lighting Interaction** | Static flat ambient fill with unlit emissive primitives | Physical `DirectionalLight` / `PointLight` bounce and flash illumination wrapping terrain, walls, silhouettes, and wet/metallic surfaces |
| **Multi-Beat Explainers (30s-60s+)** | 5-6 disconnected chapters replacing each other on the same origin | One sprawling monolithic facility/landscape where each narrative beat is a **physical zone** already visible ahead in depth fog |

*(Empirical lesson: replacing disconnected stage crossfades in `ai-explainer-threejs` `v5` [`7.03 / 10`] with the persistent physical world of `petir-threejs-video` `V15` [`9.39 / 10`] accounts for the gap between "3D slide template" and "cinema take".)*

---

## 2. The 3 Pillars of a True One-Shot Three.js Video

### Pillar A: Single Persistent Scene Graph
Mount the entire world ONCE during initialization:
- Continuous backdrop dome (domain-warped FBM sky/atmosphere/nebula).
- Ground plane, sculpted terrain, or continuous architectural floor/corridor extending into world-space fog.
- All hero structures, landmarks, cables, towers, conduits, or props placed at real physical `(x, y, z)` coordinates (never stacked all at `(0, 0, 0)` waiting to swap visibility).
- Persistent atmosphere layer (rain, dust motes, ionized mist, or drifting embers) spanning the full camera path.

### Pillar B: Continuous Unbroken Camera Choreography (`camKeys`)
Drive the camera smoothly along one unbroken trajectory using keyed waypoints (`easeInOutCubic` or `CatmullRomCurve3`), subtle micro-breathing sway, and damped recoil on impacts. Exact verified `V15` pattern:

```js
const camKeys = [
  { t: 0.0,  pos: [1.35, 0.72, 15.0], look: [0.0, 0.55, 0.0] },
  { t: 1.90, pos: [0.42, 0.30, 11.2], look: [0.0, 0.15, 0.0] },
  { t: 2.15, pos: [0.12, 0.25, 10.6], look: [0.0, 0.25, 0.0] },
  { t: 2.55, pos: [-0.22, 0.42, 11.2], look: [0.0, 0.38, 0.0] },
  { t: 5.0,  pos: [-2.15, 0.90, 14.8], look: [0.0, 0.58, 0.0] },
];
// Interpolate smoothly with easeInOutCubic, add tiny sway:
// camPos.x += Math.sin(t * 2.1) * 0.035;
// camPos.y += Math.cos(t * 1.7) * 0.025;
// Add damped recoil after strike/climax peak: exp(-dt * 6.8)
```

For **30s-60s explainers**, extend `camKeys` along a connected spatial spine (e.g., `Zone 1` intake tunnel `z = 24` -> dolly through `Zone 2` conduit forge `z = 10` -> orbit `Zone 3` neural cathedral `z = -8` -> push to `Zone 4` probability core `z = -24` -> continuous crane pullback revealing the full glowing landmark system). Always ensure the next zone is faintly silhouetted ahead in depth fog so the viewer feels spatial continuity.

### Pillar C: Physical State Evolution (No Opacity Pop-Ins)
Transform elements through physical causality rather than hiding and replacing meshes:
- `V15` verified causal arc inside one storm world:
  `hookFlash` (cold-open sheet flicker) -> `coronaIntensity` (ionization build-up) -> `steppedLeader` (descending welded channel) -> `upwardStreamer` (ground response) -> `inVac` (`220ms` silence + linear `uExposure = 0.56`) -> `flash` (return-stroke illumination + light bounce on terrain/rain) -> `shockProgress` (single Mach compression crest) -> cooling glow, crosswind embers & curling smoke.
- For explainer videos, animate physical energy traveling down real conduits connecting Zone A to Zone B so the camera follows the *same* signal/particle stream from start to finish.

---

## 3. Portrait `9:16` Frustum Math (Prevent Edge Clipping)

Calculate visible half-width BEFORE choosing hero geometry radii:

```text
halfHeight = distance * tan(fovDeg * PI / 360)
halfWidth  = halfHeight * (width / height)   // 0.5625 for 1080x1920
```

- Example (`fov = 38 deg`, `distance = 9.0`): `halfWidth = 1.74` units (any ring `r > 1.74` clips off BOTH edges!).
- Example (`fov = 46 deg`, `distance = 11.4`): `halfWidth = 2.72` units (keep hero silhouette within `|x| <= 1.95` for clean breathing margins).
- Constrain primary focal subjects inside the vertical `35%-66%` band so they clear `#hero-header` (`top: 14.5cqw`) and `#caption-box` (`bottom: 24cqw`).

---

## 4. Anti-Primitive Craft Gate (Zero Template WebGL Tells)

1. **No `flatShading: true` on hero spheres/crystals** (reads as low-poly faceted polygons under tight lighting). Use smooth high-segment PBR/Fresnel shaders (`SphereGeometry(..., 64, 48)` or displaced organic noise).
2. **No voxel sky stars (`hash(floor(dir * N))`)** (projects flat square/triangular grey pixels on a sky sphere). Use soft circular Gaussian `Points` shaders (`exp(-r2 * 5.2)`).
3. **No `PointsMaterial` without a soft radial alpha map** (renders blocky squares).
4. **No hard-edged semi-transparent sphere shells around nodes** (reads as toy soap bubbles). Use additive radial billboard sprites/points for halos.
5. **No unlit flat torus rings, solid pitch-black disc platforms, or detached cap dots** (avoid cartoon `!`-shaped dial bars). Give structural frames real metallic/glass roughness (`metalness: 0.85+`, directional/point rim lights).
6. **No blurry 2D screen-space circle replacing a 3D climax shockwave.** Match Mach compression crests tightly (`dFront >= 0` steep lip + subtle rarefaction wake) without milky haze blowout.
7. **No `opacity: 0` subtitle fades across phrase swaps.** Mount captions immediately at `0.92 -> 1.0` with generous word spacing (`gap: 0.65cqw 1.85cqw;`, `margin: 0 0.25cqw;` on `.kw.is-active`).
8. **If world-space text cards/nodes appear, ensure strict Z-order:** connector tubes sit physically behind card planes (`depthWrite: true` on cards, `renderOrder = 2` vs `1` on links) so zero line slices across readable text.
