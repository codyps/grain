# GRAIN — film grain (PWA)

An installable, offline photo editor with two grain models: the measured X-T4
operator and a physics-based layered-coverage model. It runs entirely in the
browser: no uploads, no account.

## Features

- **Two models**: measured X-T4 grain or physics-based layered coverage
  (Tier 2 discrete / Tier 1 preview), selected under `More → Model`.
- **Full-screen viewer**: the image fills the screen. Pinch or scroll to zoom,
  drag to pan, double-tap or `Fit` to reset.
- **Quick compare**: a floating eye button toggles the original without leaving
  the image.
- **Compact tool tray**: `Size`/`Strength`/`Amount`/`Film` for X-T4, or
  `Grain`/`Layers`/`Amount`/`Mode` for physics; each opens a small popover
  sheet so the image stays visible.
- **Top actions**: camera, photos, and save.
- **Live camera or library**: `Camera` opens an in-app live preview with a
  shutter, lens picker, zoom presets, and gallery shortcut; `Photos` opens the
  photo picker. On browsers that support `getUserMedia`, there is no native
  "Use Photo" step.
- **Local processing**: WebGL shader, no server.
- **Rotate**: rotate the working image 90° clockwise from `More`.
- **Installable PWA**: Android install prompt; iOS Add to Home Screen.
- **Offline**: the app shell is cached by a service worker.
- **Persistent settings**: model, grain parameters, amount, seed, tone,
  resolution and format are stored in `localStorage`.

## Viewer

The photo is the main surface. Pinch or use the mouse wheel to zoom from 1× to
8×, drag to pan, double-tap to reset, or tap the fit button. The eye button
switches between the grain and the original. The bottom tray shows the current
model's parameters; tapping a tool opens a compact sheet above it. `More`
contains the model selector, physics tier, seed, tone response (X-T4), physics
color correlation and chroma, resolution, save format, rotate, install, and
reset.

## Camera

`Camera` requests the rear camera with `getUserMedia` and shows a full-screen
live preview. The shutter captures the current video frame, closes the camera,
and loads the photo into the editor. The `Lens` chip lists the cameras the
browser exposes (front/rear and any extra lenses); the zoom presets above the
shutter and pinch-to-zoom control the field of view. The photo button opens the
library. The camera header shows the live resolution and zoom.

- Requires **HTTPS** (or localhost) and camera permission.
- Live capture uses the browser's video track. Resolution is shown in the
  header; it is often 1080p, and 4K where the browser and camera provide it.
  Use `Photos` when you need the phone's full-resolution still image.
- Hardware zoom is used when the browser exposes it; otherwise zoom is a
  digital center crop. A 2× digital capture has half the linear resolution.
- iOS Safari may expose only the front and rear cameras. Ultra-wide and
  telephoto lenses are not selectable through the web API on those versions.
- The preview fills the screen; the captured photo contains the full video
  frame, so it can include a little more at the edges than the preview.
- If `getUserMedia` is unavailable, permission is denied, or the camera is busy,
  the app shows `Try again`, `Phone camera` (native capture fallback), and
  `Photos` actions.
- `Rotate` in the editor rotates the working image 90° clockwise. Use it if a
  browser/device reports video orientation differently than the preview.

## X-T4 model

Corrected from uncompressed X-T4 RAF conversions (firmware 2.12; ISO 400,
Provia, DR100):

| Size | Strength | Std (8-bit) | Source | Kernel |
| --- | --- | ---: | --- | --- |
| Small | Weak | 8.25 | triangular | -0.06, 0.107, 1, 0.107, -0.06 |
| Small | Strong | 17.05 | triangular | -0.06, 0.107, 1, 0.107, -0.06 |
| Large | Weak | 4.02 | Gaussian | 0, 0.79, 1, 0.79, 0 |
| Large | Strong | 8.45 | Gaussian | 0, 0.79, 1, 0.79, 0 |

Small is a separable 5-tap band-pass; Large is a separable 3-tap low-pass.
Strong is about 2.07× Weak, and Small is about 2.04× Large in RMS. The same
monochrome field is added to R/G/B and clipped to 0–255.

The amplitude follows the measured output-luma curve: zero at black, flat
through the midtones, and rolling off toward highlight clipping. The `Camera
tone response` switch applies that curve; turn it off for a uniform-amplitude
creative variant.

`Acros` uses the B&W/Acros grain path: 0.86× amplitude and a tighter Large
kernel (0.05, 0.42, 1, 0.42, 0.05). Color simulations measured flat; other B&W
variants are assumed to share the Acros path.

`Amount` scales the measured amplitude; 100% is the measured baseline (so the
slider thumb sits at the midpoint of 0–200%). The rendered amplitude at luma
134 is about 0.969× the target because the measured tone curve is applied.

An earlier synthetic RAF (compressed X-T4 CFA plus an X-T30 header, black point
4096) mis-scaled the tone and produced the old white-Small / 5.0-amplitude
model. It is superseded by the uncompressed-X-T4 calibration above.

## Physics model

Select `More → Model → Physics`. The default is **Tier 2 (Discrete)**, a WebGL2
renderer that approximates the layered Poisson coverage/occlusion model in
`reports/Film grain physics simulation.md` and `work/grain-physics/`. Switch the
`Tier` control to **Preview** for the faster Tier-1 field.

### Tier 2 (Discrete)

Each layer samples a log-normal polygonal grain footprint, paints that polygon
at Poisson seeds over the coverage field, thresholds the layer, and accumulates
the signed deviation. The pipeline is:

- scene-linear `p = 1 - Y` (or luminance in Mono);
- per-pixel seed probability from the polygon footprint area `A`, interpolating
  the pixel-aligned Bernoulli kernel and the continuous Poisson germ;
- one polygon size/shape per layer, many seeds per layer, jittered within the
  source pixel;
- grains are clipped at strong tone edges so a footprint cannot bias one side
  of an edge;
- `p - coverage` accumulated over the layer stack;
- an edge-aware 3×3 PSF and a low-pass subtraction that removes the local mean
  bias while preserving the grain;
- no display LUT: the accumulated field is already mean-matched.

Color shares a fraction `rho` of seeds across channels; Mono applies the field
to luminance. Defaults: **2 px, 30 physical layers, Color, rho 0.7, chroma 0.4**.
The `Layers` slider is 4–40 for Tier 2. Tier-1 preview uses 6 px and 120
effective layers by default, so the two tiers have separate grain-size
defaults.

### Tier 1 (Preview)

The fast path is the statistical version of the same model:

- per-channel coverage `p = 1 - Y`;
- amplitude `sqrt(p(1-p)/layers)`, giving a midtone peak and zero at black/white;
- a clump-scale correlated field fitted to the Tier-2 autocorrelation
  (`0.86 / 0.58 / 0.34` at lags 1–3 for 6 px);
- Color uses per-channel fields correlated by `rho`; Mono applies luminance
  grain; `Chroma scale` controls color deviation.

### Scope and limits

Tier 2 is a browser approximation of the coverage/occlusion limit, not a full
microphysical emulsion. It places polygonal grains and thresholds layers, but
does not model per-layer light depletion, coupler/DIR chemistry, adjacency
effects, or a stock-specific emulsion. The generic profile is not a
reconstruction of a specific film stock.

Tier 2 requires WebGL2 with half-float render targets (iOS Safari 15+). It
renders the grain field at up to 2048 px and samples it at the working
resolution. The smallest footprint is 2 field pixels, so on very large
Originals the grain is coarser than the UI value; use 2048 or 3072 px when you
need the exact 2 px scale. Tier 2 is slower than Preview and is debounced behind
a rendering overlay. The full CPU prototype remains in `work/grain-physics/`.

## Run locally

```sh
cd work/grain-web
python3 -m http.server 8000
```

Open <http://localhost:8000>. Service worker and install require **localhost or
HTTPS**; a plain `http://<LAN-IP>` is not a secure context.

## Deploy

See [`deploy/README.md`](deploy/README.md) for the host comparison and
one-command scripts (Netlify, Cloudflare Pages, GitHub Pages). The app is a
static folder; serve it over HTTPS. `manifest.json` is served as JSON by
static hosts, so no MIME configuration is needed. `_headers` adds CSP and cache
headers on Netlify and Cloudflare Pages; GitHub Pages ignores it (see the
notes).

Bump `CACHE` in `sw.js` when you deploy changes.

## Install

- **Android / Chrome**: use the `Install` button, or menu → *Install app*.
- **iOS / Safari**: Share → **Add to Home Screen**. The app shows this hint
  when it detects iOS outside standalone mode.

## Validation

A headless Chromium + SwiftShader test loaded a neutral luma-134 flat field,
measured the rendered grain against the amount-0 reference, and exercised the
controls, compare overlay, save/download, service worker and manifest. The
target is the measured camera std; the rendered value includes the tone curve
at luma 134 (0.969×).

| Setting | Target std | Rendered std |
| --- | ---: | ---: |
| Large / Strong | 8.45 | 8.218 |
| Small / Strong | 17.05 | 16.487 |
| Small / Weak | 8.25 | 7.982 |
| Large / Weak | 4.02 | 3.918 |
| Large / Strong / Acros | 7.27 | 7.069 |
| Large / Strong, tone off | 8.45 | 8.481 |

Tone-curve bands, Large/Strong:

| Luma | Expected std | Rendered std |
| ---: | ---: | ---: |
| 0 (black) | 0 | 0 |
| 134 (calibration) | 8.19 | 8.21 |
| 220 (light) | 6.44 | 6.47 |
| 255 (white) | 0.25 pre-clip | 0.16 |

All X-T4 amplitude and tone checks are within 6% of the model. No console
errors or page errors; service worker active; JPEG download produced. The
screenshots and test report are kept in the research workspace
(`work/grain-web-test/`), not shipped in the deploy folder.

Tier 2 at the default (2 px, 30 layers, Color, rho 0.7, chroma 0.4, 100%) on
the luma-134 flat and tone bands:

| Check | Rendered |
| --- | ---: |
| Flat std at luma 134 | 8.76 |
| Black band std | 0 |
| Midtone band std | 8.79 |
| Light band std | 5.65 |
| White band std | 0 |
| Mean shift at flat / mid / light | −0.43 / −0.41 / −0.11 code |

Tier 1 preview at 6 px and 120 effective layers:

| Check | Rendered |
| --- | ---: |
| Flat std at luma 134 | 7.37 |
| Black / mid / light / white | 0 / 7.35 / 4.06 / 0 |
| Mean shift at luma 134 | −0.31 code |

The Tier-2 default now matches the measured X-T4 amplitude (Large/Strong is
8.22 code) rather than the earlier 20-layer, 6 px build. The midtone peak and
black/white suppression match the layered coverage model in both tiers. The
physics tests also exercise the model selector, tier switch, tray labels,
Color/Mono switch, and `More` controls.

## Files

```
index.html            app shell and controls
styles.css            responsive dark UI
app.js                image pipeline, X-T4 + Tier-1 physics, PWA wiring
tier2.js              WebGL2 Tier-2 layered-coverage renderer
sw.js                 offline app-shell cache
manifest.json         install metadata
_headers              CSP/cache headers (Netlify, Cloudflare Pages)
netlify.toml          Netlify publish config
deploy/               host comparison and deploy scripts
icons/                PNG icons (any + maskable + Apple touch)
make_icons.py         icon generator
```

## Privacy

Images are decoded, processed and saved in the browser. Nothing is uploaded.
Settings stay in `localStorage`; the app shell is cached for offline use.

## Limits

- Applies grain to a **rendered image**, not to RAW data; it is not a RAW
  developer.
- Live camera capture uses the browser's video track, not the camera's native
  still pipeline. Use `Photos` for full-resolution stills. Camera access needs
  HTTPS and permission; the native capture fallback still shows the phone's
  own "Use Photo" step.
- Video orientation differs between browsers and devices. The app rotates
  iOS landscape video frames to match the device orientation and provides a
  `Rotate` button for any remaining mismatch.
- HEIC decoding depends on the browser (Safari works; Chrome often does not).
  Use a JPEG export if the image fails to load.
- Default working resolution is **Original** (the full decoded image, capped by
  the device's canvas/WebGL texture limit). Use 2048 px on older phones if the
  full size is slow.
- WebGL is required. Tier 2 additionally needs WebGL2 with half-float render
  targets (iOS Safari 15+).
- The corrected calibration is **ISO 400, Provia, DR100**. ISO 400–1250 measured
  flat; outside that range untested. Color film simulations measured flat;
  Acros/B&W is 0.86× with a tighter Large kernel. Other B&W variants are assumed
  to share that path.
- The tone curve was tabulated from the Strong/Large step wedge and is assumed
  to scale for the other size/strength combinations.
- The X-T4 model is statistically equivalent to the camera, not
  frame-identical: the camera regenerates the field per conversion, and the
  exact PRNG, seed and coefficient bytes are not recoverable from the output.
  The Large kernel is a 3-tap approximation; the camera has a small negative
  autocorrelation tail at lags 4–5, likely JPEG.
- The physics model has two tiers. **Tier 2** places discrete polygonal
  grains, clips them at tone edges, thresholds layers, accumulates coverage,
  applies a bilateral PSF and a local-mean correction; it is capped at 2048 px
  and is slower. **Tier 1** is the fast statistical approximation. Neither
  models per-layer light depletion, coupler/DIR chemistry, adjacency effects,
  or a specific film stock. Tier 2 defaults to 2 px / 30 layers; Tier 1 to
  6 px / 120 effective layers.
- `Amount` is a creative multiplier, not an ISO or film-simulation simulation.
