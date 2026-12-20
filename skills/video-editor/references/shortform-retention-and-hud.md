# Short-Form Retention & Psychology-First HUD Guide

Short-form viewers decide within **0.5 seconds** whether to swipe away. Every frame and UI pixel must serve visual clarity and attention retention.

---

## 1. Retention Pacing & Beat Architecture
- **0.5s Cold Open (Zero Dead Lead-In):** Start audio narration (`~0.18-0.22s`) and visual motion immediately inside active tension (e.g., internal sheet lightning + sub-bass whoosh). Never open with a fade-in from black or static title card.
- **One-Shot Continuity (Never Slide Videos):** Deliver pattern interrupts through unbroken camera movement, lighting shifts, and physical world state evolution inside **one persistent 3D environment** (see [one-shot-architecture.md](./one-shot-architecture.md)). For 30s-60s explainers, fly the camera smoothly across connected physical zones in one shared world instead of crossfading isolated `stage-*.js` slides.
- **Pattern Interrupts Every 1.0s to 1.8s (5s) or 6-10s Zone Arc (60s):** Shift camera distance, lighting mood, or physical action on tight beats:
  1. `0.00s-0.55s`: Cold open sheet-lightning hook + brisk push-in.
  2. `0.55s-1.85s`: Escalating physical build-up (staggered corona discharge + descending stepped leader + tension audio riser).
  3. `1.85s-2.12s`: **`220ms` Silence Vacuum + Camera Exposure Drop** (`uExposure = 0.56`, tightened vignette) right before the drop so the impact feels 3x heavier.
  4. `2.15s`: **Climax Drop** (42Hz sub-drop + whip-crack + full return-stroke illumination + slight camera shake + rim-lit terrain).
  5. `2.20s-5.00s`: **Tactile Aftermath Hold** (camera pullback, single Mach shockwave expanding through rain, glowing embers, curling smoke, and cooling rod tip glow).

---

## 2. Psychology-First 3-Element HUD Layout (`9:16` Container Units `cqw`)
To avoid visual fatigue and avoid looking like an automated slide template, enforce **strictly 3 HUD elements** (zero slide counters like `1/5`, zero decorative pill boxes):

1. **Top Title (`#video-title`):**
   - Placed top-center slightly lowered at `top: 14.5cqw`, `max-width: 84cqw`, `font-size: 5.3cqw`, `font-weight: 800`, crisp off-white `#f4faff`.
   - Clears top status bars / Notch / TikTok search bar while anchoring the top focal zone.
2. **Creator Watermark / Mention (`#watermark`):**
   - Placed **directly beneath the Title** inside the same header flex column (`gap: 1.8cqw`, `font-size: 2.6cqw`, `rgba(244, 250, 255, 0.84)`), NOT tucked in bottom/side corners.
   - **Psychological Basis:**
     - *Gestalt Law of Proximity:* The eye treats Title + `@mention` as one unified editorial signature block rather than floating clutter.
     - *Central Vertical Gaze Axis:* Eyes naturally scan along the center vertical spine (`title -> handle -> visual climax -> subtitle`) without horizontal eye jumps, while staying safely inside platform safe zones.
3. **Word-by-Word Kinetic Subtitles (`#caption-box`):**
   - Placed at `bottom: 24cqw` (`left: 8cqw; right: 8cqw`), safely above TikTok/Reels/Shorts bottom UI bars, captions, and right-side action buttons (`like/comment/share`).
   - **2 to 4 words per phrase**, borderless cinema typography (`font-size: 4.5cqw; font-weight: 800`), **no solid box cards or heavy CSS blur**.
   - Keep `gap: 0.65cqw 1.85cqw;`, `max-width: 82cqw;`, and `text-wrap: balance;` on `#caption-text` plus `margin: 0 0.25cqw;` on `.kw.is-active` so scaled active words never pinch neighboring text. Mount new phrases immediately at `opacity: 0.92 -> 1.0` (never fade from `0`, which breaks WCAG AA mid-transition).
   - Highlight the spoken active word cleanly (e.g., scale `1.07` + accent `#f5b041` amber or `#5cc8ff` cyan), and **hold the final keyword highlight active through the closing frame** so late-frame viewers still land cleanly on the punchline.

---

## 3. Top & Bottom Scrim Hygiene Under Peak Flashes
- Heavy dark top gradients (`rgba(..., 0.85)`) create an artificial black horizontal ceiling bar whenever background clouds flash white.
- Keep `#hud::before` gentle (`height: 34cqw`, `rgba(5, 10, 17, 0.38)` down to `0`) and rely instead on crisp two-layer dark `text-shadow` on Title and `@mention`:
  ```css
  text-shadow:
    0 0.35cqw 1.8cqw rgba(3, 7, 13, 0.98),
    0 0.12cqw 0.45cqw rgba(3, 7, 13, 1.0);
  ```
  This keeps typography readable over peak white flashes (`>= WCAG AA`) without slicing bright volumetric clouds with a dark gradient bar.
