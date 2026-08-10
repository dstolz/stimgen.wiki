# The Patch Editor

A **Patch** (`stimgen.Patch`) is a stimulus whose signal chain is a graph you build,
rather than a recipe fixed by its class. It holds **component nodes** (oscillators, noise
sources, pulse trains, mixers, …) and **connections**, where a connection routes one
node's output into another node's *parameter*. One mechanism covers all of these:

| What you want | How you patch it |
| --- | --- |
| AM tone, AM noise, tremolo | modulator → carrier `Amplitude` (mode `AM`) |
| FM tone, vibrato | modulator → carrier `Frequency` (mode `Add` or `Exp`) |
| Pulsed tone, gated noise | `PulseTrain` → carrier `Amplitude` |
| Ramped / damped noise | `PulseTrain` (shape `ramped`) → noise `Amplitude` |
| Two-tone complex, noise + tone | several sources → `Mixer` inputs |
| Ring modulation | modulator → carrier `Amplitude`, mode `Ring` |

`stimgen.PatchEditor` is the drag-and-drop editor for that graph.

## Opening the editor

```matlab
stimgen.PatchEditor();                    % blank editor on a fresh default patch
p = stimgen.Patch.preset("AMTone");
stimgen.PatchEditor(p);                   % edit an existing patch (modal)
```

From the [StimPlayer](The-StimPlayer-GUI): add a **Patch** to the bank and press
**Edit Graph…** in the parameter panel.

## Layout

```
┌ Components ┬──────────── Signal Graph ─────────────┬ Inspector ┐
│ Constant   │                                       │           │
│ FileSource │   ┌────────────┐      ┌───────────┐   │  Label    │
│ Mixer      │   │ LFO1  Osc  │─────▶│ Osc1  Osc │   │  Is Output│
│ NoiseSrc   │   │ ○ Frequency│ AM 1 │○ Frequency│   │  Frequency│
│ Oscillator │   │ ○ Amplitude│      │○ Amplitude│──▶│  Amplitude│
│ PulseTrain │   │ ○ Phase    │      │○ Phase    │ ● │  Phase    │
│ Sweep      │   └────────────┘      └───────────┘OUT│  Shape    │
│            ├─────── Preview ───────┬───── Output ──┤           │
│ Add Node   │ ╱╲╱╲╱╲  selection wfm │ ╱╲╱╲╱╲        │           │
│ Delete     │                       │ Duration (ms):│           │
│ Auto Layout│                       │  [100 ] [Play]│           │
└────────────┴───────────────────────┴───────────────┴───────────┘
 [Preset ▾]  status line                      [Revert] [Close]
```

- **Node boxes** have one labelled input port per modulatable parameter (left side) and
  one output port (right side); the header is tinted by component kind.
- A **green outline** marks the node feeding **OUT** (the stimulus output); a **blue
  outline** marks the selection.
- **Wire labels** show each connection's mode and depth.

## Interactions

| Action | Result |
| --- | --- |
| Drag a node body | Move it (positions are saved with the patch) |
| Drag output port → input port | Create a connection (`Direct` into Mixer inputs, `AM` depth 1 otherwise) |
| Drag output port → **OUT** | Make that node the stimulus output |
| Click a node or wire | Select it; the inspector and preview follow |
| `Delete` / `Backspace` | Remove the selection |
| `Esc` | Cancel an in-progress drag |
| **Add Node** | Add the palette selection to the canvas |
| **Auto Layout** | Arrange nodes left→right by graph depth |
| **Preset ▾** | Replace the graph with a named preset (level/timing untouched) |
| **Revert** | Restore the graph and all values as of when the window opened |

Edits apply to the patch immediately (so the preview stays live); **Revert** is the undo —
one restore point taken at open.

The **Preview** plot shows the *selected node's own output* (pre-level, pre-gate) —
seeing a modulator's waveform is usually what explains a connection. The **Output** plot
always shows the finished stimulus; **Play** auditions it. **Duration (ms)** under the
output plot is the stimulus's global timebase — every node stretches with it.

Inspector fields accept **expressions and vectors** exactly like the StimPlayer panel, so
`[1000 2000 4000]` in a node's Frequency field creates [variants](Working-with-Variants)
from inside the editor. (It is a MATLAB expression — brackets required for vectors.)

## Components

| Kind | Generates | Modulatable parameters |
| --- | --- | --- |
| `Oscillator` | sine / square / triangle / sawtooth | `Frequency`, `Amplitude`, `Phase`, `Offset` |
| `NoiseSource` | band-limited Gaussian noise | `Amplitude` |
| `PulseTrain` | rect / cos² / ramped pulse train, or one-shot envelope (`Rate = 0`) | `Amplitude` |
| `Sweep` | log-sine or linear chirp | `Amplitude` |
| `Mixer` | weighted sum of up to four inputs | `In1`…`In4` |
| `Constant` | DC | `Value` |
| `FileSource` | a waveform read from an audio file | `Amplitude` |
| `TORC` | ripple stimulus for STRF estimation | `Amplitude` |

Notes:

- **An `Oscillator` is both carrier and LFO** — a low `Frequency` makes it a modulator,
  an audio-rate one a carrier. Driving its `Frequency` produces true FM.
- **`PulseTrain` with `Rate = 0`** emits a single pulse spanning the whole duration — a
  one-shot envelope generator.
- **`FileSource`** truncates or zero-pads the file to the patch duration (one global
  timebase), which is what lets a recording be mixed with or gated by synthesized sources.
- `FileSource` nodes get a **Browse…** button in the inspector.

## Connection modes

The source is normalized to unipolar `u ∈ [0,1]` or bipolar `b ∈ [−1,1]` before the mode
applies, so `Depth` means the same thing whatever the source is doing:

| Mode | Formula | Use |
| --- | --- | --- |
| `Add` | `p = base + Depth·b` | FM and offsets — `Depth` in the target's units (Hz for a frequency) |
| `AM` | `p = base·(1 − Depth + Depth·u)` | Classic AM; `Depth = 1` modulates fully to zero |
| `Ring` | `p = base·b` | Ring modulation |
| `Exp` | `p = base·2^(Depth·b)` | Octave-scaled vibrato; `Depth` in octaves |
| `Gate` | `p = base·(u ≥ Depth)` | Hard gating at a threshold |
| `Direct` | `p = m` | Replace outright — patch audio into a `Mixer` input |

`PowerCompensate` (per connection, `AM` only) equalizes total power across modulation
depths — the same Viemeister correction `AMnoise` uses. Cycles are rejected at edit time;
a patch renders each node once per update, in dependency order.

## Presets

**Preset ▾** offers ready-made graphs to start from: `AMTone`, `FMTone`, `PulsedTone`,
`Tremolo`, `AMNoise`, `RampedNoise`, `DampedNoise`, `GatedNoise`, `ClickTrain`, `Chirp`,
`TwoTone`, `NoiseInNoise`. Each is just a few nodes and connections — take them apart and
rewire.

## Saving patches

**File ▸ Save / Save As / Load** persist a single patch as a
[`.spatch` file](File-Formats); **Recents** lists the nine most recently modified patch
files across sessions. A patch inside a StimPlayer bank is also saved with the bank's
`.spl` file — no separate `.spatch` needed.

## Patch parameters everywhere else

Every node parameter appears on the Patch object (and in the StimPlayer panel) as
`<NodeLabel>_<ParamName>` — `Osc1_Frequency`, `LFO1_Frequency`, … These are ordinary
stimulus parameters: vectorize them for variants, save them in banks, reference them in
expressions (`Osc1_Frequency/400`). Node labels must be valid MATLAB identifiers because
they become part of these names.

```matlab
p = stimgen.Patch;                                    % starts as a 1 kHz tone, node "Osc1"
p.add_node("LFO1", "Oscillator", Frequency = 10);
p.add_connection("LFO1", "Osc1", "Amplitude", Mode = "AM", Depth = 1);
p.Osc1_Frequency = [1000 2000 4000];                  % variants, from code
p.update_signal; p.plot
```

Level, gating, and calibration are stimulus-level settings and stay in the StimPlayer
panel (or on the object): `LevelReference` (`absmax`/`rms`/`peak` — use `rms` for
noise-based patches) and `CalibrationMode` (`Filtered`/`Tone`/`None`). Details:
[Patch Internals](Patch-Internals).
