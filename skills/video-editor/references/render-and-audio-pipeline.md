# Deterministic GPU Render & Audio Lock Pipeline

Build an end-to-end deterministic pipeline so every frame is reproducible at exact `60 fps` (`1080x1920`) and every visual change can be audited directly against the final MP4.

---

## 1. Audio Lock First (One Consistent Voice + Synced SFX)
1. **Single-Voice TTS Caching:** Generate narration once with one consistent voice model (e.g., Gemini `Aoede`) and cache the raw WAV under `assets/tts_cache/`. Never re-hit external TTS APIs during visual iterations.
2. **Word-Level Timing Calibration:** Measure speech word onset/offset timestamps and export them into `src/draft/draft-timeline.json`:
   ```json
   {
     "fps": 60,
     "durationSec": 5.0,
     "totalFrames": 300,
     "width": 1080,
     "height": 1920,
     "events": {
       "steppedLeaderStartSec": 1.12,
       "upwardStreamerStartSec": 1.76,
       "vacuumStartSec": 1.90,
       "vacuumEndSec": 2.12,
       "strikeSec": 2.15,
       "shockwaveStartSec": 2.21
     },
     "phrases": [ ... ]
   }
   ```
3. **Procedural 48kHz Stereo SFX Mix:** Synthesize aligned foley/cinema SFX layers (`sub-whoosh` at `0.0s`, high-tension electrostatic `riser`, **exact `220ms` silence vacuum** on `[1.90s, 2.12s]`, `whip-crack + 42Hz sub-drop` at `strikeSec = 2.15s`, thunder rumble tail) mixed at `48000 Hz` stereo (`pcm_s16le`). Verify peak/RMS levels with FFmpeg `volumedetect` (`max_volume` safely below `0 dBFS`, no clipping).

---

## 2. Deterministic Browser Clock Contract
- Expose pure time-stepping hooks on `window` in the render entry (`main.js`):
  - `window.__renderFrame = (frameIndex, fps) => renderAtSec(frameIndex / fps);`
  - `window.__getGpuInfo = () => ...;`
  - `await document.fonts.ready; renderAtSec(0); window.__VIDEO_READY__ = true;`
- **Wait Explicitly Before Capture:** Always wait for `window.__VIDEO_READY__ === true` in Playwright, ensuring bundled fonts (`@fontsource`) and Three.js shaders have finished initializing before frame `0` is snapped.
- **Anti-Stall Static Server:** Serve `dist/` with a multi-threaded HTTP server (Node `http` or Python `http.server.ThreadingHTTPServer`) so concurrent font/script requests never block.

---

## 3. Hardware GPU Playwright + FFmpeg Pipe
Launch headless Chromium / Edge with hardware D3D11 WebGL enabled:
```js
args: [
  '--use-gl=angle',
  '--use-angle=d3d11',
  '--enable-webgl',
  '--ignore-gpu-blocklist',
  '--disable-dev-shm-usage',
]
```
Capture frames via CDP (`Page.captureScreenshot`, JPEG quality `95` or PNG) and stream directly into FFmpeg `stdin`:
```js
ffmpegArgs: [
  '-y',
  '-f', 'image2pipe',
  '-vcodec', 'mjpeg',
  '-framerate', String(fps),
  '-i', 'pipe:0',
  '-i', AUDIO_PATH,
  '-c:v', 'libx264',
  '-preset', 'medium',
  '-crf', '18',
  '-pix_fmt', 'yuv420p',
  '-movflags', '+faststart',
  '-c:a', 'aac',
  '-b:a', '192k',
  '-t', String(durationSec),
  outMp4,
]
```

### Mandatory Non-Blocking Pipe Safety Rules
- **NEVER set `stdout: 'pipe'` or `stderr: 'pipe'`** when feeding `stdin: 'pipe'` synchronously without draining streams concurrently; FFmpeg verbose logs fill the OS buffer (`~64 KB`) and deadlock the child process. Always redirect `stdout` and `stderr` to a log file descriptor (`stdio: ['pipe', logFd, logFd]`).
- Log progress every `60` frames with `ms/frame` timing and fail loudly if any `pageerror` or `console.error` fires inside the browser context.

---

## 4. Automatic 8-Frame MP4 Extraction & Delivery Check
Immediately after FFmpeg finishes encoding `outMp4`, extract **8 representative keyframes directly from the encoded MP4** (never pre-encode screenshots!) so compression, color range (`yuv420p`), typography, and VFX alignment are all audited together:
- `f01`: Cold Open Hook (`0.25s`)
- `f02`: Early Build-Up (`0.85s`)
- `f03`: Mid Build-Up / Stepped Leader (`1.55s`)
- `f04`: Pre-Climax Tension Vacuum (`2.00s`)
- `f05`: Climax Impact Peak (`2.18s`)
- `f06`: Early Aftermath & Initial Shockwave (`2.75s`)
- `f07`: Late Shockwave, Embers & Smoke (`3.65s`)
- `f08`: Closing Frame Hold & Keyword Retention (`4.70s`)

Finally verify the delivered champion MP4 with `ffprobe`:
```powershell
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,sample_rate,channels -show_entries format=duration,size -of default=noprint_wrappers=1 output\draft-5s-final.mp4
```
Confirm exact match on `h264`, `1080x1920`, `60/1`, `aac`, `48000`, `2`, and exact duration.
