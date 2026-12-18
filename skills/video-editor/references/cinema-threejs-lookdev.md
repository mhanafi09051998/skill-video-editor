# Cinema Three.js & GLSL Look-Dev Engineering Guide

Every rule below was empirically verified across 16 render iterations (`V1-V16`) on hardware Direct3D11 / ANGLE WebGL2 to avoid common AI-generated 3D/CG tells.

---

## 1. Volumetric Storm Clouds Without Blowout or Banding
- **Domain-Warped 3D FBM Sky Dome:** Raymarch ~22 slices along `dir` on a `BackSide` sphere (`radius 90`), warping coordinates (`warpedCloud`) so cloud crevices have sculpted structure.
- **Wide Soft Bottom Feather:** Never use a tight height cutoff (`y > -0.04`), which leaves a faint horizontal band across mid-sky under lightning. Feather continuously past `-0.24` (`smoothstep(lowerFeather, lowerFeather + 0.46, y)`).
- **Reinhard Compression on Peak Cloud Flashes:** Unclamped additive Beer-Powder or forward scattering turns clouds into flat white-grey sheets at `f01` and `f05`. Compress internal cloud scatter cleanly:
  ```glsl
  float internalGlow = internalRaw / (1.0 + internalRaw * 0.65);
  sliceCol += vec3(0.48, 0.82, 1.0) * internalGlow * (0.24 + 0.76 * edgeLit);
  ```
- **Tight Flash Localization:** Concentrate cloud lightning scatter exponentially (`pow(max(0.0, dot(dir, uFlashDir)), 8.0)`) around the bolt origin so side storm bellies retain deep slate-blue contrast.

---

## 2. Seamless World-Space Valley Fog vs Finite Mist Cards
- **Never use finite `PlaneGeometry` mist cards:** Even with soft UV alpha fades, straight horizontal card tops show up as artificial horizon lines whenever a bright lightning flash illuminates the valley (`y ~ 64%`).
- **Use `onBeforeCompile` World-Space FBM Height Fog:** Inject `vFogWorldPos` cleanly in `#include <begin_vertex>` (handling `#ifdef USE_INSTANCING` so both `Mesh` and `InstancedMesh` work seamlessly) and mix linear HDR color right at `#include <fog_fragment>`. Anchor height fade to valley elevation (`y < -0.2`) with slow-drifting 3-octave FBM noise and start depth fade far enough from camera (`smoothstep(5.5, 22.0, distCam)`) so foreground silhouettes stay crisp.

---

## 3. Organic Conifers & Terrain Relief Without Regression Traps
- **Avoid smooth radial vertex normals on low-poly cones:** Overwriting normals smoothly on icosahedron/sphere tufts makes trees look like soft Play-Doh/marshmallow blobs under flashes.
- **Avoid aggressive world-space normal perturbation (`_worldBump`):** High-frequency finite-difference world normals on distant ridges catch sharp cyan `rimLight` aliasing speckles across dark frames.
- **What actually works:**
  - Use **7 asymmetrically jittered serrated frond whorls** (`CylinderGeometry` with alternating radial spoke flares, per-vertex trig asymmetry, and needle droop), computed normals before merging, and high matte foliage roughness (`roughness: 0.78`, `metalness: 0.03`).
  - On terrain, inject **procedural granite rock strata** into `diffuseColor.rgb` (`#include <map_fragment>`) plus moderate wet roughness variation (`[0.24, 0.88]`) without high-freq normal aliasing.
  - Check **camera frustum math** before placing corner foreground props (`36 deg` FOV portrait frustum cuts off low foreground coords quickly; place corner boulders at `z = 1.1..2.8`, `|x| = 0.95..1.85` with subtle cool corner `fgRimLight`).

---

## 4. Welded Plasma Lightning, Embers & Curl-Eddy Smoke
- **Centerline Scale Trap (Critical):** Never call `mainBolt.mesh.scale.set(0.55, 1, 0.55)` to make a pre-strike leader thinner! Scaling `x/z` moves off-center vertices `45%` toward `(0, y, 0)`, leaving every child branch floating disconnected from the main trunk.
  - **Correct Fix:** Keep `mesh.scale` at `(1, 1, 1)` forever and modulate tube thickness in the vertex shader along radial outward vertex normals:
    ```glsl
    vec3 displaced = position + normalize(normal) * uRadiusDelta;
    ```
  - Always set `rootFade: 0.0` on child branches and gen-2 micro-twigs so every junction welds seamlessly.
- **3-Band Spectral Shader:** `#FFFFFF` core (`ndotv^2.5`) -> `#5CC8FF` ice-cyan mid (`ndotv^1.15`) -> `#7C6EFF` violet fringe (`ndotv^0.58`). Keep `pow` bases wrapped in `clamp(max(0.0, ...), 0.0, 1.0)` for ANGLE D3D11 compatibility.
- **Continuous Beading Aftermath:** Use a non-zero trough floor (`mix(beadFloor, 1.0, ...)`, e.g. `0.26..0.52`) so cooling channels look like glowing hot nodes linked by ionized plasma rather than detached dots.
- **Staggered Crosswind Embers:** Never spawn all sparks at `dt = 0`; use `spawnDelay = 0.055 + rng() * 0.24` (plus slow thermal cinders `0.18..0.96s` with gentle gravity) so early impact frames (`dt = 0.03s`) never show a geometric radial asterisk spoke burst, while late frames retain drifting warm cinders.
- **Curl-Eddy Ionized Smoke:** Use 5-octave domain-warped FBM (`vec2 warp = vec2(fbm(p), fbm(p + vec2(5.2, 1.3)));`) across 3 overlapping wind-sheared vapor planes plus a persistent warm amber finial glow (`#FF4B12`) cooling cleanly out to `4.70s`.

---

## 5. Linear Post-Processing (`ShaderPass`) & Portrait Frustum Shockwave
- **True Linear Exposure Modulation:** `ACESFilmicToneMapping` flattens modest scene-light dips. Pass `uExposure` (`0.56` during pre-strike vacuum, `1.22` at impact) into the post-processing `ShaderPass` and multiply `col *= uExposure` BEFORE highlight rolloff.
- **Portrait 9:16 Frustum Shockwave Math:** In `1080x1920` (`aspect = 0.5625`), maximum corner radius from flare center is only `r_corner ~ 0.644`. Keep expanding Mach `waveR` bounded to `mix(0.03, 0.74, pow(uShockProgress, 0.76))` over `~2.5s` so the compression front stays visibly inside the frame through `3.65s`.
- **Single Sharp Wavefront:** Use ONE steep asymmetric Mach crest (`dFront >= 0 ? exp(-pow(dFront * 74.0, 2.0)) : exp(-pow(dFront * 24.0, 2.0))`) + subtle rarefaction wake. Do NOT add concentric `echoBand` double-rings, sinusoidal angular jelly modulation (`angMod`), or aggressive RGB dispersion at the wavefront (which causes orange ridge rim halos).
