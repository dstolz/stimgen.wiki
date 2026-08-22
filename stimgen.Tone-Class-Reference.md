# 🔊 `stimgen.Tone` Class Reference

Pure-tone stimulus generator — [+stimgen/Tone.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/Tone.m).

This page is the class card. For the base-class lifecycle every stimulus shares, read
[stimgen.StimType](stimgen.StimType-Class-Reference); for the catalog of every stimulus side by
side, [Stimulus Types](Stimulus-Types).

`Tone` is also the class that demonstrates the **variable-unit property** pattern: its
`WindowMethod` redefines what `WindowDuration` means, and it is the only shipped stimulus that
overrides `effective_window_duration_` and `on_gui_changed`.

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
        +SoundLevel
        +Duration
        +WindowDuration
        +Fs
        +update_signal()*
    }
    class Tone {
        +Frequency
        +OnsetPhase
        +WindowMethod
        +IsMultiObj$
        +CalibrationType$
        +Normalization$
        +update_signal()
        #effective_window_duration_()
        #default_window_duration_()
        #on_gui_changed(prop, value)
        #propMeta()
    }
    StimType <|-- Tone
```

## Inheritance

```matlab
classdef Tone < stimgen.StimType
```

## Properties

`SetObservable, AbortSet` — assignment regenerates `Signal`.

| Property | Type / default | Role |
|---|---|---|
| `Frequency` | `(1,:) double` positive = `1000` | Carrier frequency in Hz. Vectorizable — this is the usual variant axis |
| `OnsetPhase` | `(1,:) double` = `0` | Initial phase of the sine, in **radians**. Vectorizable |
| `WindowMethod` | `"Duration"` \| `"Proportional"` \| `"#Periods"` = `"Duration"` | How `WindowDuration` is interpreted. Scalar only |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform |
| `CalibrationType` | `"tone"` | `apply_calibration` interpolates the tone LUT, keyed on `Frequency` |
| `Normalization` | `"absmax"` | The raw sine is scaled to unit peak before calibration |

### Variant axes

`UserProperties` is `["Frequency","SoundLevel","Duration","WindowDuration","ApplyWindow","OnsetPhase","WindowMethod"]`.
Any of those holding a vector becomes a combination axis.

## Synthesis

```matlab
t    = obj.Time;                                  % seconds
freq = obj.selected_value("Frequency");
ph   = obj.selected_value("OnsetPhase");

obj.Signal = sin(2*pi*freq*t + ph);

obj.apply_normalization;   % absmax
obj.apply_calibration;     % tone LUT at freq
obj.apply_gate;            % raised cosine, see WindowMethod
```

## `WindowMethod` — one property, three units

`WindowDuration` is always stored in whatever unit the user typed; the conversion to seconds happens
once, in `effective_window_duration_`, which the `Window` getter calls. It is never converted in
place, because `update_signal` runs repeatedly and an in-place conversion would compound on every
call.

| `WindowMethod` | `WindowDuration` means | Converted as | Widget label |
|---|---|---|---|
| `"Duration"` | Total onset + offset gate, in **seconds** (shown in ms) | used directly | `Window Duration (ms)` |
| `"Proportional"` | Percent of `Duration`, both ramps together | `d/100 * Duration` | `Window Duration (%)` |
| `"#Periods"` | Carrier periods **per ramp** | `2*d / Frequency` | `Window Duration (periods)` |

`apply_gate` splits the window evenly across onset and offset, which is why the per-ramp `"#Periods"`
figure is doubled on the way in.

Switching methods **resets** `WindowDuration` to `default_window_duration_()` — 2 ms, 10 %, or 5
periods — rather than reinterpreting the old number, because 2 ms is not a sensible 2 %.

```matlab
function on_gui_changed(obj, propName, ~)
    if ~strcmp(propName, 'WindowMethod'), return, end
    obj.WindowDuration = obj.default_window_duration_();
    obj.refresh_gui_widget('WindowDuration');   % retitle, rescale, re-tooltip
end
```

> 🔑 **The hook fires for GUI edits only.** Programmatic assignment and `fromStruct` are unaffected,
> so loading a saved stimulus never resets the window the file recorded.

Each case carries its own tooltip key in `+stimgen/tooltips.json` —
`WindowDuration_Proportional`, `WindowDuration_Periods` — because one property name covers three
sets of units.

## GUI metadata

| Field | Label | Format | Limits |
|---|---|---|---|
| `Frequency` | Frequency | `%.1f Hz` | `[100 40000]` |
| `OnsetPhase` | Onset Phase | `%.1f deg` | — |
| `WindowMethod` | Window Method | dropdown | grouped with **Timing** at order 20, between `Duration` (10) and `WindowDuration` (30) |

## Usage

```matlab
t = stimgen.Tone('Frequency', 4000, 'SoundLevel', 70, 'Duration', 0.2);
t.update_signal;
t.plot

% Ramps expressed in carrier periods, so every frequency gets the same
% number of cycles of onset rather than the same number of milliseconds:
t.WindowMethod   = "#Periods";
t.WindowDuration = 5;
t.Frequency      = [1000 2000 4000 8000 16000];
t.update_signal;

% Uncalibrated: SoundLevel becomes a relative scale
t.ApplyCalibration = false;
```

## See also

- [stimgen.StimType](stimgen.StimType-Class-Reference) — the base class and the signal pipeline
- [stimgen.FMtone](stimgen.FMtone-Class-Reference) — the frequency-modulated relative
- [stimgen.SweptSine](stimgen.SweptSine-Class-Reference) — a tone whose frequency sweeps the whole band
- [Stimulus Types](Stimulus-Types), [Working with Variants](Working-with-Variants)
- [Calibrating Your Rig](Calibrating-Your-Rig) — how the tone LUT this class reads is measured
- [Class Reference](Class-Reference)
