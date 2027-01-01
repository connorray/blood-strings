# Blood Strings

A **Blood-themed** camera hand-tracking musical string instrument written in **Blood** (`0.0.30`) using Blood's native GPU UI & graphics library (`pkg/ui`, `pkg/ui/app`, `pkg/motion`, `pkg/audio`), alongside a standalone zero-dependency **Web Studio** (`web-preview/index.html`).

Point and drag with two fingers (or pinch both hands) to forge glowing strings in mid-air — shorter strings tune higher (`C6`), longer strings resonate deeper (`C3`), and swiping across them on camera strums them live with physical Karplus-Strong synthesis. Strictly capped at **8 strings** on screen.

## Features
- **Blood Lang Native GPU Graphics (`pkg/ui` + `View.tris`)**: Full-bleed spatial studio stage with Bayer-dithered lunar eclipse atmosphere, acoustic shockwave ripples, multi-pass crimson/bone vibrating strings, 21-point arterial hand skeletons, ember sparks, sculpted obsidian glass dock, 8-slot LED capacity meter, native `ui.kit.tooltip_with` hover tooltips, and `LIVE TRACKING` telemetry HUD.
- **Official Blood Aesthetic Palette** (`src/palette.blood`): Obsidian near-black (`#0d0d0d`), bone white (`#e3e1dd`), parchment gold (`#d1bc8c`), and signature arterial crimson (`#dc1f3a` / `#ff4258`).
- **Two-Finger Point & Drag String Creation (`Max 8 Strings`)**: Scale-invariant gesture classification for both two-hand pinch/point stretch and one-hand two-finger (index + middle) point & drag, with a typed `LimitReached` invariant capping active strings at `8`.
- **Inverse-Length Pitch Physics (`src/physics.blood`)**: Logarithmic inverse-length tuning from `C3` (long) to `C6` (short), with **Chromatic**, **C Major Pentatonic**, and **Continuous (Free)** tuning modes.
- **Pure-Blood Karplus-Strong Synthesis (`src/synth.blood`)**: Zero-FFI fractional-delay waveguide plucked string DSP with stereo panning and 3 voices (**Blood Harp**, **Crimson Pluck**, **Obsidian Bell**).
- **Standalone Web Studio (`web-preview/index.html`)**: Single-file HTML/Canvas/Web Audio studio with live webcam hand tracking (MediaPipe HandLandmarker with automatic zero-CDN YCbCr + optical-flow vision fallback), multi-touch/pointer mode, and Blood-native hover tooltips.

## Keyboard Shortcuts
| Key | Action |
|---|---|
| `1`–`8` | Pluck active string `#1`–`#8` |
| `Space` | Strum sweep across all active strings |
| `H` | Load 4-string Blood Harp preset |
| `Z` / `⌘Z` / `⌫` | Undo last string |
| `C` | Clear all strings |
| `,` | Toggle Studio Settings *(Web Studio)* |
| `Esc` | Close Studio Settings *(Web Studio)* |

## Project Layout
```text
blood-strings/
├── package.blood           # Blood 0.0.30 manifest (ui, ui.app, motion, audio)
├── src/
│   ├── palette.blood       # Official Blood obsidian/bone/crimson palette
│   ├── physics.blood       # Max-8 invariant, inverse-length pitch, strum intersection
│   ├── tracker.blood       # 21-pt hand skeleton, gestures, pure-Blood camera vision
│   ├── synth.blood         # Pure-Blood Karplus-Strong plucked string DSP
│   ├── render.blood        # pkg/ui GPU triangle-mesh renderer (ui.engine.tri_solid)
│   └── main.blood          # ui.app.run studio window, Blood UI chrome, tooltips, HUD & tests
├── web-preview/
│   └── index.html          # Standalone browser Web Studio (webcam + pointer/touch + Web Audio)
├── LICENSE                 # MIT License
└── README.md
```

## Run the Web Studio Locally (Zero Build Step)
Serve `web-preview/index.html` over `localhost` so the browser allows webcam access:
```sh
python3 -m http.server 8000 --directory web-preview
```
Then open `http://localhost:8000` in your browser.

## Run the Native Blood Lang App (macOS / Linux / Windows)
1. **Install Blood `0.0.30`**:
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh
   sh install.sh
   export PATH="$HOME/.blood/bin:$PATH"
   blood --version
   ```
   *(macOS needs Xcode Command Line Tools 16.3+; Linux native GPU windows need Clang 19+, Vulkan driver, `wgpu-native` v29, and Wayland/XCB/FreeType/HarfBuzz/Fontconfig dev packages.)*

2. **Lock dependencies, check, test, and run**:
   ```sh
   blood pkg lock
   blood check
   blood test
   blood run
   ```

3. **Build a standalone native binary**:
   ```sh
   blood build blood_strings.main -o blood-strings
   ./blood-strings
   ```

## License
Released under the [MIT License](LICENSE).
