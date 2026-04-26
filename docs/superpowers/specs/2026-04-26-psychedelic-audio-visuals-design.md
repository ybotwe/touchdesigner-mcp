# Psychedelic Audio-Reactive Visuals — Design Spec

**Date**: 2026-04-26
**Project**: TouchDesigner project at `/Users/ybotwe/Desktop/td-mcp` (TD 099.2023.12370)
**Reference style**: `/Users/ybotwe/Downloads/combo_all_lower-1024x576.jpg` — 12-panel poster grid of psychedelic figure compositions

## Goal

Build an audio-reactive visual system inside the existing TouchDesigner project that produces dense, poster-style psychedelic visuals in a fixed cyan/orange/black palette, driven by a user-loaded audio file. Visuals are composed of multiple effect layers stacked into a single always-on maximalist composite; audio bands fan out to different layers so the look responds across the full frequency spectrum.

## Direction (settled in brainstorming)

| Decision | Choice |
|---|---|
| Audio source | **Audio file** (audioFileIn CHOP, user-loaded) |
| Figure / silhouette | **Switchable**: webcam silhouette \| static PNG \| abstract (existing two-sphere render) |
| Look scope | **Maximalist single composite** — every layer always on; audio bands route to different layers |
| Color | **Fixed palette**: Cyan `#00E5FF` + Orange `#FF6A00` + Black `#08090C`, enforced by a lookup TOP |
| Architecture | **Modular containers per layer** (each layer is a base COMP with `in1`/`out1` and custom parameters) |

## Network layout

All work lives under `/project1`. Existing scene (`geo1`, `geo2`, `sphere1`, `noise1`, `facet2`, `light1`, `phong1`, `cam1`, `render1`) is preserved and repurposed: `render1` becomes the Abstract input to the figure switcher.

```
/project1
├── audio_engine/        (base COMP)
├── figure_source/       (base COMP)
├── layer_kaleido/       (base COMP)
├── layer_dotfield/      (base COMP)
├── layer_figure/        (base COMP)
├── layer_feedback/      (base COMP)
├── layer_glow/          (base COMP)
├── color_grade/         (base COMP)
├── final_comp           (compositeTOP)
├── out                  (nullTOP — final output, target of /perform window)
├── render1, geo1, geo2, sphere1, noise1, facet2, light1, phong1, cam1   (existing, preserved)
└── mcp_webserver_base   (existing, preserved)
```

Each layer COMP follows the same interface contract:
- `in1` CHOP — receives the audio bus from `audio_engine/out1`
- `out1` TOP — RGBA contribution to the final composite
- Custom parameter page on the COMP itself for user-facing tuning (Intensity, Mix, Speed, etc.)

This gives us per-layer solo/mute (bypass `out1`) and a single control surface per layer.

## Audio engine (`/project1/audio_engine`)

Single source of truth for all reactivity. Exposes 6 named CHOP channels via `out1`.

**Internal chain:**
```
audiofilein1
   ├─→ analyze (rms power)        → lag(Smooth) → null:level
   ├─→ audiospectrum (log)
   │     ├─ audioband bins 0-3    → math (gain Low, normalize)  → lag(0.05) → null:low
   │     ├─ audioband bins 4-15   → math (gain Mid, normalize)  → lag(0.05) → null:mid
   │     └─ audioband bins 16-63  → math (gain High, normalize) → lag(0.02) → null:high
   ├─→ analyze (peak) → math (>0.6 thresh) → trigger → null:transient
   └─→ beat (beatCHOP)                                            → null:beat
```

All six nulls merge into `out1` (CHOP) carrying channels: `level, low, mid, high, transient, beat`.

**Custom parameters on the COMP:**
- `File` (path), `Play` (toggle), `Cue` (pulse), `Loop` (toggle), `Volume` (0–1)
- `Smooth` (master lag, 0–0.5s)
- `Gain Low`, `Gain Mid`, `Gain High` (per-band scaling)

**Rationale**: Three-band split (kick / body / sparkle) matches both how music is heard and how the reference panels seem to layer effects. `level` (sustained) and `transient` (punchy) are kept separate because different layers want different envelopes. `beat` (tempo-locked) is independent of `transient` (raw onset) — feedback layers want metronomic timing while particles want raw hits.

## Figure source (`/project1/figure_source`)

Switchable figure feed for the foreground subject.

```
videodevicein1 (webcam)  ─┐
moviefilein1   (PNG)     ─┼─→ switch1 (TOP)  ──→ luma-key + threshold
/project1/render1        ─┘                          │
                                                     ├─→ edgeTOP + blurTOP (mask softening)
                                                     │
                                                     ▼
                                                   out1 (RGBA — figure on transparent)
```

**Custom parameters:**
- `Mode` (menu: Webcam | Static | Abstract) — drives `switch1.index`
- `Threshold` (0–1) — luma cutoff for silhouette extraction
- `Edge Softness` (0–20px)
- `Static File` (path to PNG with alpha)

Abstract mode reuses the existing two-sphere `render1` — no rebuild needed.

## Visual layers

Composite order, bottom → top: `kaleido → dotfield → feedback → figure → glow`.

| COMP | Effect chain | Audio binding | Custom params |
|---|---|---|---|
| `layer_kaleido` | `noiseTOP` → `transformTOP` (rotate) → `kaleidoTOP` | `rotate = mid × Speed`; `segments = 6 + low × 6` | `Speed`, `Tile Count`, `Intensity` |
| `layer_dotfield` | `circleTOP` → tile/grid → `displaceTOP` (warped by `noiseTOP`) | `dot size = transient × Density`; `warp = low × Warp` | `Density`, `Warp`, `Intensity` |
| `layer_feedback` | `feedbackTOP` (loops transformed copy of figure) → `transformTOP` (rotate, scale 0.98) | `feedback decay = 0.85 + beat × 0.1`; `rotate = mid × Rotate° / sec` | `Decay`, `Rotate`, `Intensity` |
| `layer_figure` | `figure_source/out1` → `edgeTOP` + `blurTOP` → composite over particle field (figure luma → `pointTransformSOP`-driven instancing on a `geometryCOMP` of small `circleSOP` particles, rendered through a dedicated `renderTOP`) | `edge thickness = high × Edge`; `particle count = transient × ParticleDensity` | `Edge`, `Particle Density`, `Mix` |
| `layer_glow` | `bloomTOP` → per-channel `displaceTOP` chain (3× displace, one per RGB, slight offset) for chromatic aberration | `bloom = level × Bloom`; `aberration = high × Aberration` | `Bloom`, `Aberration`, `Intensity` |

Each layer's `in1` reads `audio_engine/out1` and references channels by name in expressions on the relevant TOP parameters.

## Color grade (`/project1/color_grade`)

Final pass that forces the maximalist composite into the locked palette.

```
final_comp ──→ levelTOP (saturation +30%, gamma 0.9)
            ──→ lookupTOP (1×256 ramp:
                              0.00  → #08090C  (black)
                              0.30  → #1A2B3C  (deep teal-black)
                              0.60  → #00E5FF  (electric cyan)
                              0.90  → #FF6A00  (saturated orange)
                              1.00  → #FFFFFF  (white highlight))
            ──→ levelTOP (final clamp 0–1)
            ──→ out1
```

Lookup TOP enforcement is the reason "maximalist" doesn't become "muddy" — upstream layers can blend freely; final palette is non-negotiable.

## Final composite & output

- `final_comp` (compositeTOP) — combines layer outputs. Operator per layer: `kaleido` (over base black), `dotfield` (screen), `feedback` (add 60%), `figure` (over), `glow` (add).
- `color_grade/out1` → `out` (nullTOP at top of `/project1`)
- `/perform` window already targets `/project1` — no change needed
- Output resolution: 1280×720 (matches existing `render1`)

## What changes for the existing scene

- `geo1`, `geo2`, `sphere1`, `noise1`, `facet2`, `light1`, `phong1`, `cam1`, `render1` — **kept as-is**. `render1` becomes one of three inputs to `figure_source.switch1`.
- `mcp_webserver_base` — untouched.
- `/local/master_beat` (existing beatCHOP) — **not used**; `audio_engine` has its own beat. Existing one is kept in case other parts of the project depend on it.

## Out of scope (YAGNI)

- NDI / Spout output — not requested; can be added with a single `ndiOutTOP` later.
- Live mic / system audio — Question 1 chose audio file only.
- Audio-reactive palette drift — Question 4 chose fixed palette.
- Preset bank — Question 3 chose maximalist single composite.
- MIDI controller mapping — not requested; custom parameters can be MIDI-mapped later via `midiInMap` if wanted.

## Success criteria

1. Loading an audio file in `audio_engine` and pressing Play produces a continuously-animating composite.
2. The five layers visibly respond to different parts of the audio (kick → kaleidoscope tile rotation; drum hits → dot/particle bursts; sustained energy → bloom intensity; hi-hats → edge sharpness; tempo → feedback streak rotation).
3. Final output is recognizably in the cyan/orange/black palette regardless of input figure source.
4. Switching `figure_source.Mode` between Webcam / Static / Abstract changes the foreground subject without breaking the reactive layers.
5. Each layer can be soloed by bypassing its `out1` (used for tuning).
