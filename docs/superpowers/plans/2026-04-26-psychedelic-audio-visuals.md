# Psychedelic Audio-Reactive Visuals Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an audio-file-driven, maximalist psychedelic visual stack inside the existing TouchDesigner project, composed of five effect layers fed by a shared audio analysis bus, with switchable figure source and a fixed cyan/orange/black palette.

**Architecture:** Modular base COMP per layer under `/project1`. Each layer COMP exposes `in1` (CHOP audio bus), `out1` (TOP), and a custom-parameter page. A single `audio_engine` COMP exposes 6 named CHOP channels (`level, low, mid, high, transient, beat`) consumed by every layer. Final stack: `kaleido → dotfield → feedback → figure → glow` → `color_grade` (lookup-TOP palette enforcement) → `out`. Existing two-sphere render is repurposed as the "Abstract" mode of the figure switcher; nothing in `/project1` is deleted.

**Tech Stack:** TouchDesigner 099.2023.12370 (macOS), driven over the project's MCP server. Build is executed via the `mcp__touchdesigner__*` tools (`create_td_node`, `update_td_node_parameters`, `execute_python_script`, `exec_node_method`, `get_td_node_parameters`, `get_td_nodes`).

**Note on TDD adaptation:** TouchDesigner is a node-graph runtime, not a file-based codebase. "Tests" here are read-back verifications: after creating/configuring nodes, call `get_td_node_parameters` or `get_td_nodes` to confirm the network matches expectations, and use `execute_python_script` to assert wiring (`op(path).inputs[0]` is the expected upstream). The user does final visual verification in TD.

**Note on commits:** The TD project (`.toe` file) is not in this repo. Plan commits capture spec/plan docs and any Python helpers under `td_helpers/`. Final TD project state is saved by the user via `File > Save` at the end.

**Spec reference:** `docs/superpowers/specs/2026-04-26-psychedelic-audio-visuals-design.md`

---

## File / Node Structure

**Repo files created by this plan:**
- `td_helpers/connect.py` — small helper module imported by `execute_python_script` calls to make node connections idempotent and verifiable.

**TD nodes created by this plan (all paths under `/project1`):**

| Path | opType | Purpose |
|---|---|---|
| `/project1/audio_engine` | `baseCOMP` | Audio analysis container |
| `/project1/audio_engine/audiofilein1` | `audiofileinCHOP` | File loader |
| `/project1/audio_engine/analyze_rms` | `analyzeCHOP` | RMS power → `level` |
| `/project1/audio_engine/analyze_peak` | `analyzeCHOP` | Peak → transient detector |
| `/project1/audio_engine/spectrum1` | `audiospectrumCHOP` | FFT |
| `/project1/audio_engine/band_low` | `audiobandCHOP` | Bins 0–3 |
| `/project1/audio_engine/band_mid` | `audiobandCHOP` | Bins 4–15 |
| `/project1/audio_engine/band_high` | `audiobandCHOP` | Bins 16–63 |
| `/project1/audio_engine/math_low/mid/high` | `mathCHOP` | Per-band gain + normalize |
| `/project1/audio_engine/lag_*` | `lagCHOP` | Smoothing |
| `/project1/audio_engine/trigger1` | `triggerCHOP` | Transient onset |
| `/project1/audio_engine/beat1` | `beatCHOP` | Tempo-locked beat |
| `/project1/audio_engine/null_*` | `nullCHOP` (×6) | Named output channels |
| `/project1/audio_engine/merge1` | `mergeCHOP` | Combine the 6 nulls |
| `/project1/audio_engine/out1` | `outCHOP` | Bus output |
| `/project1/figure_source` | `baseCOMP` | Figure switcher container |
| `/project1/figure_source/videodevicein1` | `videodeviceinTOP` | Webcam |
| `/project1/figure_source/moviefilein1` | `moviefileinTOP` | Static PNG |
| `/project1/figure_source/render_in` | `inTOP` | External `render1` feed |
| `/project1/figure_source/switch1` | `switchTOP` | 3-way picker |
| `/project1/figure_source/level1` | `levelTOP` | Threshold/luma cut |
| `/project1/figure_source/edge1` | `edgeTOP` | Mask edge |
| `/project1/figure_source/blur1` | `blurTOP` | Edge softness |
| `/project1/figure_source/out1` | `outTOP` | Figure output |
| `/project1/layer_kaleido` | `baseCOMP` | Kaleido layer |
| `/project1/layer_kaleido/in1` | `inCHOP` | Audio bus in |
| `/project1/layer_kaleido/noise1` | `noiseTOP` | Source pattern |
| `/project1/layer_kaleido/transform1` | `transformTOP` | Rotation |
| `/project1/layer_kaleido/kaleido1` | `kaleidoTOP` | Mirror tile |
| `/project1/layer_kaleido/out1` | `outTOP` | Layer output |
| `/project1/layer_dotfield` | `baseCOMP` | Dot grid layer |
| `/project1/layer_dotfield/in1` | `inCHOP` | Audio bus in |
| `/project1/layer_dotfield/circle1` | `circleTOP` | Single dot |
| `/project1/layer_dotfield/tile1` | `tileTOP` | Grid repeat |
| `/project1/layer_dotfield/noise1` | `noiseTOP` | Warp source |
| `/project1/layer_dotfield/displace1` | `displaceTOP` | Warped grid |
| `/project1/layer_dotfield/out1` | `outTOP` | Layer output |
| `/project1/layer_feedback` | `baseCOMP` | Feedback streaks |
| `/project1/layer_feedback/in1` | `inCHOP` | Audio bus in |
| `/project1/layer_feedback/figure_in` | `inTOP` | Figure passthrough |
| `/project1/layer_feedback/feedback1` | `feedbackTOP` | Feedback loop |
| `/project1/layer_feedback/transform1` | `transformTOP` | Per-frame transform |
| `/project1/layer_feedback/composite1` | `compositeTOP` | Mix figure + feedback |
| `/project1/layer_feedback/out1` | `outTOP` | Layer output |
| `/project1/layer_figure` | `baseCOMP` | Figure treatment + particles |
| `/project1/layer_figure/in1` | `inCHOP` | Audio bus in |
| `/project1/layer_figure/figure_in` | `inTOP` | Figure passthrough |
| `/project1/layer_figure/edge1` | `edgeTOP` | Edge highlight |
| `/project1/layer_figure/blur1` | `blurTOP` | Edge soften |
| `/project1/layer_figure/circle_particle` | `circleSOP` | Single small particle |
| `/project1/layer_figure/geo_particles` | `geometryCOMP` | Instanced particle field |
| `/project1/layer_figure/cam1` | `cameraCOMP` | Particle render cam |
| `/project1/layer_figure/render_particles` | `renderTOP` | Particle render |
| `/project1/layer_figure/composite1` | `compositeTOP` | Edge + particles |
| `/project1/layer_figure/out1` | `outTOP` | Layer output |
| `/project1/layer_glow` | `baseCOMP` | Bloom + chromatic aberration |
| `/project1/layer_glow/in1` | `inCHOP` | Audio bus in |
| `/project1/layer_glow/comp_in` | `inTOP` | Composite passthrough |
| `/project1/layer_glow/bloom1` | `bloomTOP` | Bloom |
| `/project1/layer_glow/displace_r/g/b` | `displaceTOP` (×3) | Per-channel chromatic offset |
| `/project1/layer_glow/composite1` | `compositeTOP` | Recombine RGB |
| `/project1/layer_glow/out1` | `outTOP` | Layer output |
| `/project1/color_grade` | `baseCOMP` | Final palette pass |
| `/project1/color_grade/comp_in` | `inTOP` | Composite passthrough |
| `/project1/color_grade/level_pre` | `levelTOP` | Saturation/gamma |
| `/project1/color_grade/ramp1` | `rampTOP` | 5-stop palette ramp (1×256) |
| `/project1/color_grade/lookup1` | `lookupTOP` | Force into palette |
| `/project1/color_grade/level_post` | `levelTOP` | Final clamp |
| `/project1/color_grade/out1` | `outTOP` | Final output |
| `/project1/final_comp` | `compositeTOP` | Stack all layer outs |
| `/project1/out` | `nullTOP` | Network output for `/perform` |

---

## Task 1: Repo helper for connections

**Files:**
- Create: `td_helpers/connect.py`
- Create: `td_helpers/__init__.py`

- [ ] **Step 1: Create empty package init**

```bash
mkdir -p /Users/ybotwe/Desktop/td-mcp/td_helpers
```

Write `td_helpers/__init__.py`:

```python
```

(Empty file — package marker only.)

- [ ] **Step 2: Write the connection helper**

Write `td_helpers/connect.py`:

```python
"""Idempotent node-connection helpers for TD scripted builds.

These functions are designed to be source-pasted into
`mcp__touchdesigner__execute_python_script` calls. They run inside
TouchDesigner's Python context, where `op()` resolves a path to a node.
"""


def connect(src_path, dst_path, dst_input=0, src_output=0):
    """Connect src_path's output to dst_path's input. Idempotent."""
    src = op(src_path)
    dst = op(dst_path)
    if src is None:
        raise RuntimeError(f"source not found: {src_path}")
    if dst is None:
        raise RuntimeError(f"destination not found: {dst_path}")
    existing = dst.inputs[dst_input] if dst_input < len(dst.inputs) else None
    if existing is src:
        return f"already connected {src_path} -> {dst_path}[{dst_input}]"
    dst.inputConnectors[dst_input].connect(src.outputConnectors[src_output])
    return f"connected {src_path} -> {dst_path}[{dst_input}]"


def assert_connected(src_path, dst_path, dst_input=0):
    """Verify src_path is wired into dst_path's input slot."""
    dst = op(dst_path)
    if dst is None:
        raise AssertionError(f"destination not found: {dst_path}")
    actual = dst.inputs[dst_input] if dst_input < len(dst.inputs) else None
    if actual is None or actual.path != src_path:
        actual_path = actual.path if actual else "<none>"
        raise AssertionError(
            f"{dst_path}[{dst_input}] expected {src_path}, got {actual_path}"
        )
    return True
```

- [ ] **Step 3: Commit**

```bash
git add td_helpers/__init__.py td_helpers/connect.py
git commit -m "add TD connection helpers for scripted builds"
```

---

## Task 2: Audio engine — file loader and `level` channel

**Files:**
- Create (in TD): `/project1/audio_engine`, `audiofilein1`, `analyze_rms`, `lag_level`, `null_level`

- [ ] **Step 1: Create the audio_engine container**

```
mcp__touchdesigner__create_td_node(
    parentPath="/project1",
    nodeType="baseCOMP",
    nodeName="audio_engine"
)
```

Then verify:
```
mcp__touchdesigner__get_td_nodes(parentPath="/project1", pattern="audio_engine")
```
Expected: one node returned with `path = /project1/audio_engine`.

- [ ] **Step 2: Create audiofilein1**

```
mcp__touchdesigner__create_td_node(
    parentPath="/project1/audio_engine",
    nodeType="audiofileinCHOP",
    nodeName="audiofilein1"
)
```

Set default parameters (file empty, loop on, volume 1, play off):
```
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/audiofilein1",
    parameters={"file": "", "loop": True, "volume": 1.0, "play": False}
)
```

- [ ] **Step 3: Create analyze_rms (RMS power)**

```
mcp__touchdesigner__create_td_node(
    parentPath="/project1/audio_engine",
    nodeType="analyzeCHOP",
    nodeName="analyze_rms"
)
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/analyze_rms",
    parameters={"function": "rmspower"}
)
```

- [ ] **Step 4: Create lag_level and null_level**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="lagCHOP", nodeName="lag_level")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/lag_level",
    parameters={"lag1": 0.05, "lag2": 0.1}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="nullCHOP", nodeName="null_level")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/null_level",
    parameters={"cooktype": "selective"}
)
```

- [ ] **Step 5: Wire `audiofilein1 → analyze_rms → lag_level → null_level`**

```
mcp__touchdesigner__execute_python_script(script="""
import sys, importlib
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect, assert_connected
connect('/project1/audio_engine/audiofilein1', '/project1/audio_engine/analyze_rms')
connect('/project1/audio_engine/analyze_rms',  '/project1/audio_engine/lag_level')
connect('/project1/audio_engine/lag_level',    '/project1/audio_engine/null_level')
assert_connected('/project1/audio_engine/audiofilein1', '/project1/audio_engine/analyze_rms')
assert_connected('/project1/audio_engine/analyze_rms',  '/project1/audio_engine/lag_level')
assert_connected('/project1/audio_engine/lag_level',    '/project1/audio_engine/null_level')
print('OK')
""")
```
Expected stdout: `OK`.

- [ ] **Step 6: Rename channel of null_level to "level"**

```
mcp__touchdesigner__create_td_node(
    parentPath="/project1/audio_engine",
    nodeType="renameCHOP",
    nodeName="rename_level"
)
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/rename_level",
    parameters={"renamefrom": "*", "renameto": "level"}
)
```
Insert `rename_level` between `lag_level` and `null_level`:
```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/audio_engine/lag_level',    '/project1/audio_engine/rename_level')
connect('/project1/audio_engine/rename_level', '/project1/audio_engine/null_level')
print('OK')
""")
```

---

## Task 3: Audio engine — three-band split (`low`, `mid`, `high`)

**Files:**
- Create (in TD): `spectrum1`, `band_low/mid/high`, `math_low/mid/high`, `lag_low/mid/high`, `rename_low/mid/high`, `null_low/mid/high`

- [ ] **Step 1: Create spectrum1**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="audiospectrumCHOP", nodeName="spectrum1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/spectrum1",
    parameters={"size": 64, "scale": "log"}
)
```
Wire `audiofilein1 → spectrum1`:
```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/audio_engine/audiofilein1','/project1/audio_engine/spectrum1')
print('OK')
""")
```

- [ ] **Step 2: Create the three audiobandCHOPs**

```
for name, lo, hi in [("band_low", 0, 3), ("band_mid", 4, 15), ("band_high", 16, 63)]:
    mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="audiobandCHOP", nodeName=name)
    mcp__touchdesigner__update_td_node_parameters(
        nodePath=f"/project1/audio_engine/{name}",
        parameters={"freqrange1": lo, "freqrange2": hi}
    )
```
(Execute as three separate tool calls — the loop above is shorthand for the engineer.)

- [ ] **Step 3: Wire spectrum1 into all three bands**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
for name in ('band_low','band_mid','band_high'):
    connect('/project1/audio_engine/spectrum1', f'/project1/audio_engine/{name}')
print('OK')
""")
```

- [ ] **Step 4: For each band, create math + lag + rename + null**

For each `name` in `("low","mid","high")` and `lag` in `(0.05, 0.05, 0.02)`:

```
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="mathCHOP",   nodeName=f"math_{name}")
mcp__touchdesigner__update_td_node_parameters(
    nodePath=f"/project1/audio_engine/math_{name}",
    parameters={"chopop": "average", "postop": "none", "gain": 4.0}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="lagCHOP",    nodeName=f"lag_{name}")
mcp__touchdesigner__update_td_node_parameters(
    nodePath=f"/project1/audio_engine/lag_{name}",
    parameters={"lag1": lag, "lag2": lag * 2}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="renameCHOP", nodeName=f"rename_{name}")
mcp__touchdesigner__update_td_node_parameters(
    nodePath=f"/project1/audio_engine/rename_{name}",
    parameters={"renamefrom": "*", "renameto": name}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="nullCHOP",   nodeName=f"null_{name}")
```

- [ ] **Step 5: Wire each band chain**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect, assert_connected
for name in ('low','mid','high'):
    connect(f'/project1/audio_engine/band_{name}',   f'/project1/audio_engine/math_{name}')
    connect(f'/project1/audio_engine/math_{name}',   f'/project1/audio_engine/lag_{name}')
    connect(f'/project1/audio_engine/lag_{name}',    f'/project1/audio_engine/rename_{name}')
    connect(f'/project1/audio_engine/rename_{name}', f'/project1/audio_engine/null_{name}')
    assert_connected(f'/project1/audio_engine/rename_{name}', f'/project1/audio_engine/null_{name}')
print('OK')
""")
```

---

## Task 4: Audio engine — transient and beat

**Files:**
- Create (in TD): `analyze_peak`, `trigger1`, `rename_transient`, `null_transient`, `beat1`, `rename_beat`, `null_beat`

- [ ] **Step 1: Create analyze_peak → trigger1 → rename_transient → null_transient**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="analyzeCHOP", nodeName="analyze_peak")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/analyze_peak",
    parameters={"function": "peak"}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="triggerCHOP", nodeName="trigger1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/trigger1",
    parameters={
        "triggerthresh": 0.6, "retriggerdelay": 0.08,
        "attack": 0.005, "decay": 0.15, "release": 0.20,
    }
)

mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="renameCHOP", nodeName="rename_transient")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/rename_transient",
    parameters={"renamefrom": "*", "renameto": "transient"}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="nullCHOP", nodeName="null_transient")
```

Wire: `audiofilein1 → analyze_peak → trigger1 → rename_transient → null_transient`:
```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/audio_engine/audiofilein1',     '/project1/audio_engine/analyze_peak')
connect('/project1/audio_engine/analyze_peak',     '/project1/audio_engine/trigger1')
connect('/project1/audio_engine/trigger1',         '/project1/audio_engine/rename_transient')
connect('/project1/audio_engine/rename_transient', '/project1/audio_engine/null_transient')
print('OK')
""")
```

- [ ] **Step 2: Create beat1 → rename_beat → null_beat**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="beatCHOP", nodeName="beat1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/beat1",
    parameters={"tempo": 120}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="renameCHOP", nodeName="rename_beat")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/rename_beat",
    parameters={"renamefrom": "*", "renameto": "beat"}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="nullCHOP", nodeName="null_beat")
```

Wire `beat1 → rename_beat → null_beat`:
```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/audio_engine/beat1',      '/project1/audio_engine/rename_beat')
connect('/project1/audio_engine/rename_beat','/project1/audio_engine/null_beat')
print('OK')
""")
```

---

## Task 5: Audio engine — bus merge and out1

**Files:**
- Create (in TD): `merge1`, `out1`

- [ ] **Step 1: Create mergeCHOP and outCHOP**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="mergeCHOP", nodeName="merge1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/audio_engine/merge1",
    parameters={"duplicate": "rename"}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/audio_engine", nodeType="outCHOP", nodeName="out1")
```

- [ ] **Step 2: Wire all six nulls into merge1, then into out1**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
sources = ['null_level','null_low','null_mid','null_high','null_transient','null_beat']
for i, name in enumerate(sources):
    connect(f'/project1/audio_engine/{name}', '/project1/audio_engine/merge1', dst_input=i)
connect('/project1/audio_engine/merge1', '/project1/audio_engine/out1')
print('OK')
""")
```

- [ ] **Step 3: Verify the bus exposes all six channels**

```
mcp__touchdesigner__execute_python_script(script="""
chans = op('/project1/audio_engine/out1').chans()
names = sorted(c.name for c in chans)
expected = sorted(['level','low','mid','high','transient','beat'])
assert names == expected, f'expected {expected}, got {names}'
print('CHANNELS OK:', names)
""")
```
Expected stdout: `CHANNELS OK: ['beat', 'high', 'level', 'low', 'mid', 'transient']`.

---

## Task 6: Audio engine — custom parameters

**Files:**
- Modify (in TD): `/project1/audio_engine` (add custom parameter page)

- [ ] **Step 1: Add custom parameters via Python**

```
mcp__touchdesigner__execute_python_script(script="""
ae = op('/project1/audio_engine')
page = ae.appendCustomPage('Audio')

p = page.appendFile('File', label='File')[0]
p.val = ''

p = page.appendToggle('Play', label='Play')[0]
p.val = False

p = page.appendPulse('Cue', label='Cue')[0]

p = page.appendToggle('Loop', label='Loop')[0]
p.val = True

p = page.appendFloat('Volume', label='Volume')[0]
p.normMin, p.normMax, p.default, p.val = 0, 1, 1, 1

p = page.appendFloat('Smooth', label='Smooth')[0]
p.normMin, p.normMax, p.default, p.val = 0, 0.5, 0.05, 0.05

for ch in ('Low','Mid','High'):
    p = page.appendFloat(f'Gain{ch}', label=f'Gain {ch}')[0]
    p.normMin, p.normMax, p.default, p.val = 0, 8, 4, 4

print('PAGE OK')
""")
```
Expected stdout: `PAGE OK`.

- [ ] **Step 2: Bind audiofilein1 + math gains + lag to the parent custom params**

```
mcp__touchdesigner__execute_python_script(script="""
op('/project1/audio_engine/audiofilein1').par.file.expr = "parent().par.File.eval()"
op('/project1/audio_engine/audiofilein1').par.play.expr = "parent().par.Play.eval()"
op('/project1/audio_engine/audiofilein1').par.cue.expr  = "parent().par.Cue.eval()"
op('/project1/audio_engine/audiofilein1').par.loop.expr = "parent().par.Loop.eval()"
op('/project1/audio_engine/audiofilein1').par.volume.expr = "parent().par.Volume.eval()"

for name, ch in (('low','Low'),('mid','Mid'),('high','High')):
    op(f'/project1/audio_engine/math_{name}').par.gain.expr = f'parent().par.Gain{ch}.eval()'

for name in ('level','low','mid','high'):
    op(f'/project1/audio_engine/lag_{name}').par.lag1.expr = "parent().par.Smooth.eval()"
    op(f'/project1/audio_engine/lag_{name}').par.lag2.expr = "parent().par.Smooth.eval() * 2"

print('BOUND OK')
""")
```
Expected stdout: `BOUND OK`.

- [ ] **Step 3: Commit the spec/plan progress** (TD project state lives in TD; nothing to add here yet besides the helper module already committed in Task 1.)

---

## Task 7: Figure source switcher

**Files:**
- Create (in TD): `/project1/figure_source` and child nodes per spec.

- [ ] **Step 1: Create container and three input sources**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="figure_source")

mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="videodeviceinTOP", nodeName="videodevicein1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/figure_source/videodevicein1",
    parameters={"active": False}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="moviefileinTOP", nodeName="moviefilein1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/figure_source/moviefilein1",
    parameters={"file": ""}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="inTOP", nodeName="render_in")
```

- [ ] **Step 2: Create switch + processing chain**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="switchTOP", nodeName="switch1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/figure_source/switch1",
    parameters={"index": 2, "blend": False}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="levelTOP", nodeName="level1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/figure_source/level1",
    parameters={"opacity1": 1, "blacklevel": 0.2, "brightness1": 1.1, "contrast": 1.4}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="edgeTOP",  nodeName="edge1")
mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="blurTOP",  nodeName="blur1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/figure_source/blur1",
    parameters={"size": 3.0}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/figure_source", nodeType="outTOP",   nodeName="out1")
```

- [ ] **Step 3: Wire switch inputs and chain**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/figure_source/videodevicein1','/project1/figure_source/switch1', dst_input=0)
connect('/project1/figure_source/moviefilein1',  '/project1/figure_source/switch1', dst_input=1)
connect('/project1/figure_source/render_in',     '/project1/figure_source/switch1', dst_input=2)
connect('/project1/figure_source/switch1',       '/project1/figure_source/level1')
connect('/project1/figure_source/level1',        '/project1/figure_source/blur1')
connect('/project1/figure_source/blur1',         '/project1/figure_source/edge1')
connect('/project1/figure_source/edge1',         '/project1/figure_source/out1')
print('OK')
""")
```

- [ ] **Step 4: Wire the existing `/project1/render1` into `figure_source/render_in`**

The `inTOP` exposes itself as the COMP's input #2; we drive it from outside by connecting `render1` to the parent `figure_source` at input index 2:
```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/render1', '/project1/figure_source', dst_input=2)
print('OK')
""")
```

- [ ] **Step 5: Custom parameters**

```
mcp__touchdesigner__execute_python_script(script="""
fs = op('/project1/figure_source')
page = fs.appendCustomPage('Figure')

p = page.appendMenu('Mode', label='Mode')[0]
p.menuNames = ['Webcam','Static','Abstract']
p.menuLabels = ['Webcam','Static','Abstract']
p.val = 'Abstract'

p = page.appendFloat('Threshold', label='Threshold')[0]
p.normMin, p.normMax, p.default, p.val = 0, 1, 0.2, 0.2

p = page.appendFloat('Edgesoft', label='Edge Softness')[0]
p.normMin, p.normMax, p.default, p.val = 0, 20, 3, 3

p = page.appendFile('Staticfile', label='Static File')[0]
p.val = ''

# Bind:
op('/project1/figure_source/switch1').par.index.expr = "['Webcam','Static','Abstract'].index(parent().par.Mode.eval())"
op('/project1/figure_source/level1').par.blacklevel.expr = "parent().par.Threshold.eval()"
op('/project1/figure_source/blur1').par.size.expr        = "parent().par.Edgesoft.eval()"
op('/project1/figure_source/moviefilein1').par.file.expr = "parent().par.Staticfile.eval()"
op('/project1/figure_source/videodevicein1').par.active.expr = "parent().par.Mode.eval() == 'Webcam'"
print('FIGURE OK')
""")
```
Expected stdout: `FIGURE OK`.

---

## Task 8: layer_kaleido

**Files:**
- Create (in TD): `/project1/layer_kaleido` + children

- [ ] **Step 1: Create container and child nodes**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="layer_kaleido")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_kaleido", nodeType="inCHOP",        nodeName="in1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_kaleido", nodeType="noiseTOP",      nodeName="noise1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_kaleido/noise1",
    parameters={"resolutionw": 1280, "resolutionh": 720, "type": "sparse", "period": 0.4, "harmon": 3}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_kaleido", nodeType="transformTOP",  nodeName="transform1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_kaleido", nodeType="kaleidoTOP",    nodeName="kaleido1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_kaleido/kaleido1",
    parameters={"segments": 8}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_kaleido", nodeType="outTOP",        nodeName="out1")
```

- [ ] **Step 2: Wire `noise1 → transform1 → kaleido1 → out1`; wire audio bus into `in1`**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/layer_kaleido/noise1',     '/project1/layer_kaleido/transform1')
connect('/project1/layer_kaleido/transform1', '/project1/layer_kaleido/kaleido1')
connect('/project1/layer_kaleido/kaleido1',   '/project1/layer_kaleido/out1')
# Wire audio bus into the parent COMP's CHOP input slot (slot 0 -> in1)
connect('/project1/audio_engine/out1', '/project1/layer_kaleido', dst_input=0)
print('OK')
""")
```

- [ ] **Step 3: Custom params + audio bindings**

```
mcp__touchdesigner__execute_python_script(script="""
lk = op('/project1/layer_kaleido')
page = lk.appendCustomPage('Kaleido')

for name, lo, hi, default in (('Speed',0,30,8),('Tilecount',2,16,8),('Intensity',0,2,1)):
    p = page.appendFloat(name, label=name)[0]
    p.normMin, p.normMax, p.default, p.val = lo, hi, default, default

# Read the audio bus from in1
op('/project1/layer_kaleido/transform1').par.rotate.expr = (
    "absTime.seconds * (parent().par.Speed.eval() * (op('in1')['mid'] or 0))"
)
op('/project1/layer_kaleido/kaleido1').par.segments.expr = (
    "int(parent().par.Tilecount.eval() + (op('in1')['low'] or 0) * 6)"
)
op('/project1/layer_kaleido/out1').par = op('/project1/layer_kaleido/out1').par  # no-op; keep
print('KALEIDO OK')
""")
```

- [ ] **Step 4: Verify reactive expressions**

```
mcp__touchdesigner__execute_python_script(script="""
t = op('/project1/layer_kaleido/transform1')
k = op('/project1/layer_kaleido/kaleido1')
assert t.par.rotate.mode.name == 'EXPRESSION', t.par.rotate.mode.name
assert k.par.segments.mode.name == 'EXPRESSION', k.par.segments.mode.name
print('EXPR OK')
""")
```
Expected stdout: `EXPR OK`.

---

## Task 9: layer_dotfield

**Files:**
- Create (in TD): `/project1/layer_dotfield` + children

- [ ] **Step 1: Create container and nodes**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="layer_dotfield")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_dotfield", nodeType="inCHOP",     nodeName="in1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_dotfield", nodeType="circleTOP",  nodeName="circle1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_dotfield/circle1",
    parameters={"resolutionw": 64, "resolutionh": 64, "circleradius": 0.4}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_dotfield", nodeType="tileTOP",     nodeName="tile1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_dotfield/tile1",
    parameters={"resolutionw": 1280, "resolutionh": 720, "repeatx": 20, "repeaty": 12}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_dotfield", nodeType="noiseTOP",    nodeName="noise1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_dotfield/noise1",
    parameters={"resolutionw": 1280, "resolutionh": 720, "period": 1.5, "harmon": 2}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_dotfield", nodeType="displaceTOP", nodeName="displace1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_dotfield/displace1",
    parameters={"displaceweightx": 0.05, "displaceweighty": 0.05}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_dotfield", nodeType="outTOP",      nodeName="out1")
```

- [ ] **Step 2: Wire chain `circle1 → tile1 → displace1[input0]; noise1 → displace1[input1]; → out1`**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/layer_dotfield/circle1', '/project1/layer_dotfield/tile1')
connect('/project1/layer_dotfield/tile1',   '/project1/layer_dotfield/displace1', dst_input=0)
connect('/project1/layer_dotfield/noise1',  '/project1/layer_dotfield/displace1', dst_input=1)
connect('/project1/layer_dotfield/displace1','/project1/layer_dotfield/out1')
connect('/project1/audio_engine/out1', '/project1/layer_dotfield', dst_input=0)
print('OK')
""")
```

- [ ] **Step 3: Custom params + bindings**

```
mcp__touchdesigner__execute_python_script(script="""
ld = op('/project1/layer_dotfield')
page = ld.appendCustomPage('Dotfield')
for name, lo, hi, default in (('Density',1,40,20),('Warp',0,0.5,0.1),('Intensity',0,2,1)):
    p = page.appendFloat(name, label=name)[0]
    p.normMin, p.normMax, p.default, p.val = lo, hi, default, default

op('/project1/layer_dotfield/circle1').par.circleradius.expr = (
    "0.2 + (op('in1')['transient'] or 0) * 0.4"
)
op('/project1/layer_dotfield/tile1').par.repeatx.expr = "int(parent().par.Density.eval())"
op('/project1/layer_dotfield/tile1').par.repeaty.expr = "int(parent().par.Density.eval() * 0.6)"
op('/project1/layer_dotfield/displace1').par.displaceweightx.expr = (
    "parent().par.Warp.eval() * (op('in1')['low'] or 0)"
)
op('/project1/layer_dotfield/displace1').par.displaceweighty.expr = (
    "parent().par.Warp.eval() * (op('in1')['low'] or 0)"
)
print('DOTFIELD OK')
""")
```

---

## Task 10: layer_feedback

**Files:**
- Create (in TD): `/project1/layer_feedback` + children

- [ ] **Step 1: Create container + nodes**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="layer_feedback")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_feedback", nodeType="inCHOP",       nodeName="in1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_feedback", nodeType="inTOP",        nodeName="figure_in")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_feedback", nodeType="feedbackTOP",  nodeName="feedback1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_feedback", nodeType="transformTOP", nodeName="transform1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_feedback/transform1",
    parameters={"sx": 0.98, "sy": 0.98}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_feedback", nodeType="compositeTOP", nodeName="composite1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_feedback/composite1",
    parameters={"operand": "add"}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_feedback", nodeType="outTOP",       nodeName="out1")
```

- [ ] **Step 2: Wire feedback loop + composite + audio bus**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
# Feedback loop: transform1 -> feedback1.target; figure_in -> feedback1
connect('/project1/layer_feedback/figure_in',  '/project1/layer_feedback/feedback1')
connect('/project1/layer_feedback/feedback1',  '/project1/layer_feedback/transform1')

# feedback1 needs its target TOP set via parameter (the looped op)
op('/project1/layer_feedback/feedback1').par.top = '/project1/layer_feedback/transform1'

# composite figure + transform output
connect('/project1/layer_feedback/figure_in',  '/project1/layer_feedback/composite1', dst_input=0)
connect('/project1/layer_feedback/transform1', '/project1/layer_feedback/composite1', dst_input=1)
connect('/project1/layer_feedback/composite1', '/project1/layer_feedback/out1')

connect('/project1/figure_source/out1', '/project1/layer_feedback', dst_input=0)  # TOP slot 0 -> figure_in
connect('/project1/audio_engine/out1',  '/project1/layer_feedback', dst_input=0)  # CHOP slot 0 -> in1
print('OK')
""")
```

(Note: TD COMPs separate TOP and CHOP input slots; both `dst_input=0` lines refer to different slot families.)

- [ ] **Step 3: Custom params + bindings**

```
mcp__touchdesigner__execute_python_script(script="""
lf = op('/project1/layer_feedback')
page = lf.appendCustomPage('Feedback')
for name, lo, hi, default in (('Decay',0.5,0.99,0.92),('Rotate',-15,15,2),('Intensity',0,2,1)):
    p = page.appendFloat(name, label=name)[0]
    p.normMin, p.normMax, p.default, p.val = lo, hi, default, default

# transform rotate driven by mid + Rotate per second; scale held at parent.Decay
op('/project1/layer_feedback/transform1').par.rotate.expr = (
    "absTime.seconds * parent().par.Rotate.eval() * (op('in1')['mid'] or 0)"
)
op('/project1/layer_feedback/transform1').par.sx.expr = "parent().par.Decay.eval()"
op('/project1/layer_feedback/transform1').par.sy.expr = "parent().par.Decay.eval()"
print('FEEDBACK OK')
""")
```

---

## Task 11: layer_figure (edge + particle field)

**Files:**
- Create (in TD): `/project1/layer_figure` + children, including a small particle SOP/render setup.

- [ ] **Step 1: Create container, audio in, figure in, edge/blur**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="layer_figure")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="inCHOP", nodeName="in1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="inTOP",  nodeName="figure_in")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="edgeTOP", nodeName="edge1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/edge1",
    parameters={"strength": 1.5}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="blurTOP", nodeName="blur1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/blur1",
    parameters={"size": 2.0}
)
```

- [ ] **Step 2: Build particle field — SOP + geo + cam + render**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="circleSOP", nodeName="circle_particle")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/circle_particle",
    parameters={"radx": 0.01, "rady": 0.01, "type": "polygon", "divisions": 8}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="gridSOP", nodeName="grid_particles")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/grid_particles",
    parameters={"orient": "xy", "rows": 80, "cols": 140, "sizex": 16/9*2, "sizey": 2}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="geometryCOMP", nodeName="geo_particles")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/geo_particles",
    parameters={"instancing": True, "instanceop": "/project1/layer_figure/grid_particles"}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="cameraCOMP", nodeName="cam1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/cam1",
    parameters={"tz": 5}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="renderTOP", nodeName="render_particles")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/render_particles",
    parameters={
        "camera": "/project1/layer_figure/cam1",
        "geometry": ["/project1/layer_figure/geo_particles"],
        "resolutionw": 1280, "resolutionh": 720,
    }
)
```

- [ ] **Step 3: Modulate particle visibility by figure luma**

We use a `topToCHOP` of the figure passed through the geo's instance color so dark areas of the figure suppress particles.

```
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="topToCHOP", nodeName="figure_chop")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/figure_chop",
    parameters={"top": "/project1/layer_figure/figure_in", "downloadtype": "delayed", "crop": "fitresize", "cropres1": 140, "cropres2": 80}
)
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/layer_figure/grid_particles', '/project1/layer_figure/geo_particles', dst_input=0)
op('/project1/layer_figure/geo_particles').par.instancecolormode = 'replace'
op('/project1/layer_figure/geo_particles').par.instancecolorop   = '/project1/layer_figure/figure_chop'
op('/project1/layer_figure/geo_particles').par.instancer = 'r'
op('/project1/layer_figure/geo_particles').par.instanceg = 'g'
op('/project1/layer_figure/geo_particles').par.instanceb = 'b'
op('/project1/layer_figure/geo_particles').par.instancea = 'a'
print('OK')
""")
```

- [ ] **Step 4: Composite edge + particles, expose out1**

```
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="compositeTOP", nodeName="composite1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_figure/composite1",
    parameters={"operand": "screen"}
)
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_figure", nodeType="outTOP", nodeName="out1")

mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/layer_figure/figure_in', '/project1/layer_figure/blur1')
connect('/project1/layer_figure/blur1',     '/project1/layer_figure/edge1')
connect('/project1/layer_figure/edge1',           '/project1/layer_figure/composite1', dst_input=0)
connect('/project1/layer_figure/render_particles','/project1/layer_figure/composite1', dst_input=1)
connect('/project1/layer_figure/composite1',      '/project1/layer_figure/out1')

connect('/project1/figure_source/out1', '/project1/layer_figure', dst_input=0)
connect('/project1/audio_engine/out1',  '/project1/layer_figure', dst_input=0)
print('OK')
""")
```

- [ ] **Step 5: Custom params + bindings**

```
mcp__touchdesigner__execute_python_script(script="""
lf = op('/project1/layer_figure')
page = lf.appendCustomPage('Figure')
for name, lo, hi, default in (('Edge',0,5,1.5),('Particledensity',0,1,0.5),('Mix',0,1,1.0)):
    p = page.appendFloat(name, label=name)[0]
    p.normMin, p.normMax, p.default, p.val = lo, hi, default, default

op('/project1/layer_figure/edge1').par.strength.expr = (
    "parent().par.Edge.eval() * (1 + (op('in1')['high'] or 0))"
)
# Particle density rides transient on top of base param
op('/project1/layer_figure/circle_particle').par.radx.expr = (
    "0.005 + parent().par.Particledensity.eval() * 0.02 + (op('in1')['transient'] or 0) * 0.03"
)
op('/project1/layer_figure/circle_particle').par.rady.expr = op('/project1/layer_figure/circle_particle').par.radx.expr
op('/project1/layer_figure/composite1').par.preopacity.expr = "parent().par.Mix.eval()"
print('FIGURE LAYER OK')
""")
```

---

## Task 12: layer_glow

**Files:**
- Create (in TD): `/project1/layer_glow` + children

- [ ] **Step 1: Create container, in nodes, bloom, three displace TOPs, composite, out**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="layer_glow")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="inCHOP", nodeName="in1")
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="inTOP",  nodeName="comp_in")

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="bloomTOP", nodeName="bloom1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_glow/bloom1",
    parameters={"levels": 4, "intensity": 1.5}
)

# noise driver for displace
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="noiseTOP", nodeName="noise1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/layer_glow/noise1",
    parameters={"resolutionw": 1280, "resolutionh": 720, "period": 5}
)

for ch, w in (('r', 0.004), ('g', 0.0), ('b', -0.004)):
    mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="displaceTOP", nodeName=f"displace_{ch}")
    mcp__touchdesigner__update_td_node_parameters(
        nodePath=f"/project1/layer_glow/displace_{ch}",
        parameters={"displaceweightx": w, "displaceweighty": 0}
    )

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="reorderTOP", nodeName="ro_r")
mcp__touchdesigner__update_td_node_parameters(nodePath="/project1/layer_glow/ro_r", parameters={"redbits": "rinput", "greenbits": "zero", "bluebits": "zero", "alphabits": "one"})
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="reorderTOP", nodeName="ro_g")
mcp__touchdesigner__update_td_node_parameters(nodePath="/project1/layer_glow/ro_g", parameters={"redbits": "zero", "greenbits": "ginput", "bluebits": "zero", "alphabits": "one"})
mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="reorderTOP", nodeName="ro_b")
mcp__touchdesigner__update_td_node_parameters(nodePath="/project1/layer_glow/ro_b", parameters={"redbits": "zero", "greenbits": "zero", "bluebits": "binput", "alphabits": "one"})

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="compositeTOP", nodeName="composite1")
mcp__touchdesigner__update_td_node_parameters(nodePath="/project1/layer_glow/composite1", parameters={"operand": "add"})

mcp__touchdesigner__create_td_node(parentPath="/project1/layer_glow", nodeType="outTOP", nodeName="out1")
```

- [ ] **Step 2: Wire RGB-split chromatic aberration chain**

For each channel, split the bloomed image, displace it, then add the three back.

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/layer_glow/comp_in', '/project1/layer_glow/bloom1')

for ch, idx in (('r',0),('g',1),('b',2)):
    connect('/project1/layer_glow/bloom1', f'/project1/layer_glow/ro_{ch}')
    connect(f'/project1/layer_glow/ro_{ch}',  f'/project1/layer_glow/displace_{ch}', dst_input=0)
    connect('/project1/layer_glow/noise1',    f'/project1/layer_glow/displace_{ch}', dst_input=1)
    connect(f'/project1/layer_glow/displace_{ch}', '/project1/layer_glow/composite1', dst_input=idx)

connect('/project1/layer_glow/composite1', '/project1/layer_glow/out1')
connect('/project1/audio_engine/out1', '/project1/layer_glow', dst_input=0)
print('OK')
""")
```

- [ ] **Step 3: Custom params + bindings**

```
mcp__touchdesigner__execute_python_script(script="""
lg = op('/project1/layer_glow')
page = lg.appendCustomPage('Glow')
for name, lo, hi, default in (('Bloom',0,3,1.5),('Aberration',0,0.02,0.004),('Intensity',0,2,1)):
    p = page.appendFloat(name, label=name)[0]
    p.normMin, p.normMax, p.default, p.val = lo, hi, default, default

op('/project1/layer_glow/bloom1').par.intensity.expr = (
    "parent().par.Bloom.eval() * (0.4 + (op('in1')['level'] or 0))"
)
op('/project1/layer_glow/displace_r').par.displaceweightx.expr = (
    "parent().par.Aberration.eval() * (op('in1')['high'] or 0)"
)
op('/project1/layer_glow/displace_b').par.displaceweightx.expr = (
    "-parent().par.Aberration.eval() * (op('in1')['high'] or 0)"
)
print('GLOW OK')
""")
```

---

## Task 13: color_grade

**Files:**
- Create (in TD): `/project1/color_grade` + children

- [ ] **Step 1: Create container and pipeline**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="baseCOMP", nodeName="color_grade")

mcp__touchdesigner__create_td_node(parentPath="/project1/color_grade", nodeType="inTOP", nodeName="comp_in")

mcp__touchdesigner__create_td_node(parentPath="/project1/color_grade", nodeType="levelTOP", nodeName="level_pre")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/color_grade/level_pre",
    parameters={"saturation": 1.3, "gamma1": 0.9}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/color_grade", nodeType="rampTOP", nodeName="ramp1")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/color_grade/ramp1",
    parameters={"resolutionw": 256, "resolutionh": 1, "type": "horizontal"}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/color_grade", nodeType="lookupTOP", nodeName="lookup1")

mcp__touchdesigner__create_td_node(parentPath="/project1/color_grade", nodeType="levelTOP", nodeName="level_post")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/color_grade/level_post",
    parameters={"clamplow1": 0, "clamphigh1": 1}
)

mcp__touchdesigner__create_td_node(parentPath="/project1/color_grade", nodeType="outTOP", nodeName="out1")
```

- [ ] **Step 2: Configure the 5-stop palette ramp**

```
mcp__touchdesigner__execute_python_script(script="""
ramp = op('/project1/color_grade/ramp1')
keys = ramp.par.keys.eval() if False else None  # placeholder
# Set keys via the rampKeys DAT-style: rampKeys parameter is a string of pos r g b a per line
ramp.par.keys = '\\n'.join([
    '0.00 0.031 0.035 0.047 1',  # #08090C
    '0.30 0.102 0.169 0.235 1',  # #1A2B3C
    '0.60 0.000 0.898 1.000 1',  # #00E5FF
    '0.90 1.000 0.416 0.000 1',  # #FF6A00
    '1.00 1.000 1.000 1.000 1',  # white
])
print('RAMP OK')
""")
```

(If the `keys` parameter is named differently in this TD build, fall back to the DAT-driven ramp pattern: switch `rampkeystype` to `usekeys` and edit the keys table.)

- [ ] **Step 3: Wire chain**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
connect('/project1/color_grade/comp_in',   '/project1/color_grade/level_pre')
connect('/project1/color_grade/level_pre', '/project1/color_grade/lookup1', dst_input=0)
connect('/project1/color_grade/ramp1',     '/project1/color_grade/lookup1', dst_input=1)
connect('/project1/color_grade/lookup1',   '/project1/color_grade/level_post')
connect('/project1/color_grade/level_post','/project1/color_grade/out1')
print('OK')
""")
```

- [ ] **Step 4: Verify lookup is sampling the ramp**

```
mcp__touchdesigner__execute_python_script(script="""
l = op('/project1/color_grade/lookup1')
assert l.inputs[0].path == '/project1/color_grade/level_pre'
assert l.inputs[1].path == '/project1/color_grade/ramp1'
print('LOOKUP OK')
""")
```
Expected stdout: `LOOKUP OK`.

---

## Task 14: Final composite + output

**Files:**
- Create (in TD): `/project1/final_comp`, `/project1/out`

- [ ] **Step 1: Create the composite and the output null**

```
mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="compositeTOP", nodeName="final_comp")
mcp__touchdesigner__update_td_node_parameters(
    nodePath="/project1/final_comp",
    parameters={"operand": "over", "resolutionw": 1280, "resolutionh": 720}
)

mcp__touchdesigner__create_td_node(parentPath="/project1", nodeType="nullTOP", nodeName="out")
```

- [ ] **Step 2: Wire layer outs into final_comp in order, then color_grade, then out**

Composite order bottom→top: `kaleido (0) → dotfield (1) → feedback (2) → figure (3) → glow input via comp_in`. The glow layer is the final additive pass, so its `comp_in` consumes the composite of layers 0–3.

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import connect
# Stack the four base layers
connect('/project1/layer_kaleido/out1',  '/project1/final_comp', dst_input=0)
connect('/project1/layer_dotfield/out1', '/project1/final_comp', dst_input=1)
connect('/project1/layer_feedback/out1', '/project1/final_comp', dst_input=2)
connect('/project1/layer_figure/out1',   '/project1/final_comp', dst_input=3)

# Glow consumes the composite
connect('/project1/final_comp', '/project1/layer_glow', dst_input=0)

# Color grade consumes glow output
connect('/project1/layer_glow/out1', '/project1/color_grade', dst_input=0)

# Output
connect('/project1/color_grade/out1', '/project1/out')
print('OK')
""")
```

- [ ] **Step 3: Verify the wiring graph**

```
mcp__touchdesigner__execute_python_script(script="""
import sys
sys.path.insert(0, '/Users/ybotwe/Desktop/td-mcp')
from td_helpers.connect import assert_connected
for src, dst, idx in [
    ('/project1/layer_kaleido/out1',  '/project1/final_comp', 0),
    ('/project1/layer_dotfield/out1', '/project1/final_comp', 1),
    ('/project1/layer_feedback/out1', '/project1/final_comp', 2),
    ('/project1/layer_figure/out1',   '/project1/final_comp', 3),
    ('/project1/color_grade/out1',    '/project1/out',        0),
]:
    assert_connected(src, dst, idx)
print('GRAPH OK')
""")
```
Expected stdout: `GRAPH OK`.

---

## Task 15: End-to-end smoke test

**Files:** none (verification only)

- [ ] **Step 1: Ask the user for an audio file path** (any short .wav or .mp3 they have locally)

- [ ] **Step 2: Set the audio file and play**

```
mcp__touchdesigner__execute_python_script(script="""
ae = op('/project1/audio_engine')
ae.par.File = '<USER_AUDIO_PATH>'
ae.par.Loop = True
ae.par.Volume = 0.7
ae.par.Play = True
print('PLAYING:', ae.par.File.eval())
""")
```

- [ ] **Step 3: Confirm the audio bus has nonzero motion**

After 2–3 seconds of playback:
```
mcp__touchdesigner__execute_python_script(script="""
out = op('/project1/audio_engine/out1')
vals = {c.name: c[0] for c in out.chans()}
moving = [k for k,v in vals.items() if v > 0.001]
print('VALS:', vals)
assert any(k in moving for k in ('level','low','mid','high')), 'no audio reactivity'
print('REACTIVITY OK')
""")
```
Expected: `REACTIVITY OK` printed; non-trivial values for at least `level` and one band.

- [ ] **Step 4: Confirm the output is being produced**

```
mcp__touchdesigner__execute_python_script(script="""
out = op('/project1/out')
assert out.width == 1280 and out.height == 720, f'wrong res {out.width}x{out.height}'
print('OUTPUT OK', out.width, out.height)
""")
```
Expected stdout: `OUTPUT OK 1280 720`.

- [ ] **Step 5: Open the perform window and visually verify**

```
mcp__touchdesigner__execute_python_script(script="""
op('/perform').par.winopen.pulse()
print('PERFORM OPEN')
""")
```

Tell the user to look at the perform window and confirm:
- All five layers visible (kaleidoscopic background, dot grid, feedback streaks behind the figure, figure with edge + particles, bloom + chromatic offset).
- Visible reactivity to the music (something visibly changes on every kick / hat).
- Output color is dominantly cyan/orange/black.

- [ ] **Step 6: User saves the TD project**

Tell the user: in TouchDesigner, `File > Save` (Cmd-S). The repo doesn't track the .toe file by default, so no commit step here. If the user wants the .toe checked in, add it explicitly to `git`.

- [ ] **Step 7: Final commit of repo state**

```bash
git add docs/superpowers/plans/2026-04-26-psychedelic-audio-visuals.md
git commit -m "add implementation plan for psychedelic audio-reactive visuals"
```

---

## Self-review notes

- **Spec coverage**: every spec section maps to tasks — audio engine (Tasks 2–6), figure source (Task 7), five layers (Tasks 8–12), color grade (Task 13), final composite + output (Task 14), success-criteria verification (Task 15). Existing scene preservation is satisfied by Task 7 Step 4 (wires the existing `render1` into figure_source as Abstract mode without modifying it).
- **Type / name consistency**: layer COMP child names (`in1`, `out1`, `figure_in`, `comp_in`) used consistently. Audio bus channels (`level, low, mid, high, transient, beat`) named identically in the engine and every consumer expression.
- **Placeholder scan**: one intentional placeholder remains in Task 15 Step 2 (`<USER_AUDIO_PATH>`) — required because we can't predict which file the user will use. All other steps are concrete.
- **Risks called out inline**: Task 13 Step 2 notes the `ramp.keys` parameter name may differ between TD builds and includes a fallback strategy.
