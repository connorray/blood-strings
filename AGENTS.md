# Blood Strings — Agent Handoff & Design Principles

This file is automatically loaded by Antigravity so any local session or worktree inherits the architecture, visual design language, invariants, and verification checklist without losing context.

## 1. Non-Negotiable Product Invariants
- **Hard 8-String Cap (`MAX_STRINGS = 8`)**: Enforced in both `src/physics.blood` (typed `LimitReached` error) and `web-preview/index.html`, mirrored by the 8-slot LED capacity meter and limit toast.
- **Inverse-Length Pitch Physics**: Shorter string = higher pitch (up to `C6`), longer string = lower pitch (down to `C3`) on a logarithmic curve (`compute_pitch` / `computePitchFromEndpoints`).
- **Dual Camera Gesture Creation + Live Strumming**:
  - Supports **two-hand pinch/point stretch** AND **one-hand two-finger (index + middle) point & drag**.
  - Swiping fingers across any committed string triggers realistic plucked audio (**Karplus-Strong** waveguide synthesis + stereo panning + reverb) and visual vibration harmonics + acoustic shockwave ripples + ember sparks.

## 2. Visual Design Principles ("Blood Studio")
- **Palette (Official Blood Lang Theme)**:
  - Void obsidian: `#080708` / `#0d0d0d`
  - Bone white ink: `#e3e1dd` (body) / `#fff3ec` (specular highlight)
  - Parchment gold accent: `#d1bc8c`
  - Arterial crimson glow: `#dc1f3a` (core) / `#ff4258` (bright) / `#ff5a6f` (UI highlights)
- **Spatial Layout Discipline**:
  - Full-bleed `100vw × 100vh` stage (`overflow: hidden`, zero scrollbars, zero clipped elements at `1280×712` and narrow side-pane widths).
  - Sculpted smoked-obsidian frosted glass chrome (`backdrop-filter: blur(22px)`, `1px` specular top rim) floating over the living stage.
  - Bespoke 1.5px stroke SVG icons — never generic emojis.
  - Atmospheric depth: procedural Bayer 4×4 dithered lunar eclipse ring + subtle film grain + audio-reactive ambient crimson glow behind vibrating strings.
  - Bottom-right `LIVE TRACKING` terminal HUD capped at **6 non-clipping lines** with tabular numerals.
- **Tooltip & Micro-Interaction Craft**:
  - Use the sculpted Blood-native floating tooltip (`#bloodTooltip` in Web Studio, `ui.kit.tooltip_with` + `v.describe` in Blood) — never rely solely on raw browser `title="..."` attributes (which are suppressed in webviews and blocked on `disabled` buttons).
  - Use `aria-disabled="true"` (not raw HTML `disabled`) on toolbar icon buttons like Undo/Clear so hover tooltips still explain empty states cleanly.
  - Always hide `#bloodTipKbd` and `#bloodTipSub` with `[hidden] { display: none !important; }` and clear `textContent` on every hover change so stale shortcut badges never bleed across adjacent icons.
  - Warm handoff: ~85ms cold hover delay, 0ms instant glide between adjacent toolbar icons, immediate hide on pointerdown, centered caret arrow even when clamped to viewport edges.

## 3. Audited Keyboard Shortcuts (Zero Collisions)
Keep shortcuts unique, case-insensitive, and modifier-safe (never hijack `Cmd+C` / `Ctrl+C` or other OS chords):
- `1`–`8`: Pluck string `#1`–`#8`
- `Space`: Strum sweep across all active strings
- `H`: Load 4-string Blood Harp preset
- `Z` / `⌘Z` / `Ctrl+Z` / `⌫`: Undo last string
- `C` *(no modifier)*: Clear all strings
- `,`: Toggle Studio Settings *(Web Studio)*
- `Esc`: Close Studio Settings *(Web Studio)*

## 4. Blood Lang `0.0.30` Coding Rules
- No `let mut` (local `let` bindings are mutable by default), no trailing semicolons, no `/* */` block comments (`//` and `///` only).
- Explicit `pub` / `priv` visibility on declarations; explicit `mut` / `move` at call sites.
- Use `.to_f32()` / `.to_u64()` (no `as` casts) and `try expr` for single-error `fails` calls.
- Key enum variants in `pkg/ui`: `ui.KeyIn.Space`, `ui.KeyIn.Backspace`, `ui.KeyIn.Char { ch: '...' }`.

## 5. First Tasks for the Local Session
1. **Compile & Test Native Blood App** *(the remote VM did not have the `blood` binary installed)*:
   ```sh
   blood pkg lock
   blood check
   blood test
   blood run
   ```
   Fix any minor `0.0.30` compiler or `pkg/ui` / `pkg/audio` API adjustments revealed by `blood check`.
2. **Wire Live Native Hardware I/O in Blood**:
   - Feed live desktop webcam frames into `detect_hands_from_frame` (`src/tracker.blood`).
   - Stream `synthesize_pluck` stereo PCM (`src/synth.blood`) directly to the native audio output device via `pkg/audio`.
   - Connect real pointer hover events to `Msg.HoverEnter` / `Msg.HoverLeave` in `src/main.blood` for live native `ui.kit.tooltip_with` popups.
3. **Preserve Zero-Dependency Web Studio**:
   - Keep `web-preview/index.html` self-contained (MediaPipe HandLandmarker with automatic zero-CDN YCbCr + optical-flow vision fallback).
4. **Ship Open Source**:
   - Push to public `https://github.com/connorray/blood-strings` (MIT license already included).
