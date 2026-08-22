# ▶️ `stimgen.StimPlayer` Class Reference

Standalone stimulus bank and playback peripheral —
[+stimgen/@StimPlayer/StimPlayer.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimPlayer/StimPlayer.m).

This page is the class card. For the window as an operator sees it, read
[The StimPlayer GUI](The-StimPlayer-GUI).

`StimPlayer` manages a named bank of [`stimgen.StimPlay`](stimgen.StimPlay-Class-Reference) objects,
schedules them serially or shuffled at a configurable global ISI, double-buffers audio into hardware
through a [`stimgen.HardwareHost`](stimgen.HardwareHost-Class-Reference), and triggers playback from
**its own MATLAB timer** — independent of any host application's trial clock.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Offline vs hardware](#offline-vs-hardware)
- [The hardware parameter contract](#the-hardware-parameter-contract)
- [Public methods](#public-methods)
- [The playback loop](#the-playback-loop)
- [Preview output](#preview-output)
- [Handing session control to a host application](#handing-session-control-to-a-host-application)
- [Generated parameter panel](#generated-parameter-panel)
- [Error reporting](#error-reporting)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class StimPlayer {
        +StimPlayObjs
        +Fs
        +ISI
        +SelectionType
        +PlaybackOutput
        +DataPath
        +ControlVisibility
        +Calibration
        +CalibrationFile
        +Timer
        +TrigBufferID
        +StimOrder
        +StimOrderTime
        +CurrentSPObj
        +HardwareAvailable
        +timeSinceStart
        +create()
        +open_stim(stimObj, ...)
        +add_stim(src, event)
        +remove_stim(src, event)
        +playback_control(src, event)
        +play_preview(src, event)
        +play_all(src, event)
        +step_combination(step)
        +update_buffer()
        +trigger_stim_playback()
        +save_bank(ffn)
        +load_bank(ffn)
        +open_calibration_gui()
        +open_stim_inspector()
        +set_control_visibility(options)
    }

    class StimPlay {
        +StimObj
        +Reps
        +ISI
    }
    class HardwareHost {
        <<abstract>>
        +findParameter(name)
        +sampleRate()
        +calibrationAdapter()
    }
    class StimCalibration
    class StimInspector
    class CalibrationGui

    StimPlayer "1" o-- "0..*" StimPlay : bank
    StimPlayer ..> HardwareHost : optional
    StimPlayer ..> StimCalibration : shared by handle with every bank item
    StimPlayer ..> StimInspector : detail window
    StimPlayer ..> CalibrationGui : Calibration menu
```

## Inheritance

```matlab
classdef StimPlayer < handle
```

The class folder holds one method per file; the classdef declares them as signature-only lines. A
new method needs **both** the file and its declaration.

## Properties

### Public

| Property | Type / default | Role |
|---|---|---|
| `StimPlayObjs` | `(:,1) stimgen.StimPlay` | The bank |
| `Fs` | `(1,1) double` positive = `97656.25` | **Bank-wide** sample rate in Hz. One rate for the whole bank because the hardware plays them all through the same converter; assigning it rewrites `Fs` on every item and regenerates their signals |
| `ISI` | `(1,2) double` positive = `[1 1]` | Global ISI range in seconds |
| `SelectionType` | `"Serial"` \| `"Shuffle"` = `"Shuffle"` | Bank playback order |
| `PlaybackOutput` | `"Speakers"` \| `"Hardware"` = `"Speakers"` | Where **Play** / **Play All** audition (below) |
| `DataPath` | `(1,1) string` | Default save location |
| `ControlVisibility` | `(1,1) struct` of logicals | Which session controls the GUI shows (below) |

### Calibration state — `SetAccess = protected`

| Property | Role |
|---|---|
| `Calibration` | The `stimgen.StimCalibration` loaded via the Calibration menu, or `[]`. **Shared by handle with every bank item**, including ones added after the load, so the status label can speak for the whole bank |
| `CalibrationFile` | Source path (`""` = none, or embedded in the bank) |

### Runtime state — `SetAccess = protected, SetObservable`

| Property | Role |
|---|---|
| `Timer` | The MATLAB timer driving playback |
| `TrigBufferID` | Alternates 0/1 for double buffering |
| `firstTrigTime`, `lastTrigTime`, `currentISI` | Trigger clock |
| `nextSPOIdx`, `trialCount_` | Which bank item is next, and the counter behind `TrigBufferID` |
| `StimOrder`, `StimOrderTime` | Presentation log: bank index, and time since start in seconds |

### Dependent

| Property | Returns |
|---|---|
| `CurrentSPObj` | The `StimPlay` currently selected for playback |
| `HardwareAvailable` | True when the host exposes **all** the required buffer/trigger parameters |
| `timeSinceStart` | Seconds since `firstTrigTime` |

## Offline vs hardware

```matlab
sp = stimgen.StimPlayer;          % offline: speaker preview only
sp = stimgen.StimPlayer(HOST);    % with a stimgen.HardwareHost
```

When no host is provided, **or any required parameter is missing**, hardware playback is disabled
and only speaker preview is available. That is a degradation, not a failure: the bank editor, the
parameter panels, the inspector and the calibration GUI all work.

When a host reports a rate through the optional `HardwareHost.sampleRate`, **Run** adopts it —
`adopt_host_fs_` rewrites the bank's `Fs` so what is generated matches what the converters run at.

## The hardware parameter contract

Resolved from the host at **Run** time. Any one missing disables hardware playback:

| Parameter | Purpose |
|---|---|
| `BufferData_0`, `BufferData_1` | Audio data buffers |
| `BufferSize_0`, `BufferSize_1` | Buffer length in samples |
| `x_Trigger_0`, `x_Trigger_1` | Playback trigger pulses |

These names match the `StimGenCircuit.rcx` RPvds circuit template a host application's hardware
circuit must expose. See [Hardware Integration](Hardware-Integration).

## Public methods

### Bank management

| Method | Role |
|---|---|
| `create()` | Build the uifigure and every UI component |
| `open_stim(stimObj, Name=name)` | Append an existing `StimType` to the bank and select it |
| `add_stim(src, event)` | Instantiate `stimgen.<Type>` from the type dropdown, wrap it in a `StimPlay`, append and select |
| `remove_stim(src, event)` | Delete the selected item and clear the parameter panel |
| `on_bank_selection_changed(src, event)` | **Rebuild the parameter panel** from the selected stimulus's `propMeta` |
| `save_bank(ffn)` / `load_bank(ffn)` | `.spl` round trip; prompt with a dialog when `ffn` is omitted |

### Playback

| Method | Role |
|---|---|
| `playback_control(src)` | Run / Stop / Pause / Resume. Accepts either the pressed button **or an action string**, which is how a host drives the player programmatically |
| `play_preview(src, event)` | Audition the selected stimulus through `PlaybackOutput`; flashes the Play button green |
| `play_all(src, event)` | Audition **every variant combination** of the selected stimulus. The same button, relabeled *Stop*, interrupts the cycle |
| `step_combination(step)` | Step the selected stimulus's variant combination by a signed amount (default `+1`) and refresh the preview plot |
| `update_buffer()` | Write the current signal to the hardware buffer, alternating slots. No-op without hardware |
| `trigger_stim_playback()` | Pulse `x_Trigger_<N>` (1 then 0), record `lastTrigTime`, and draw the next ISI. No-op without hardware |
| `timer_startfcn` / `timer_runtimefcn` / `timer_stopfcn` | The timer callbacks (below) |

### Windows and integration

| Method | Role |
|---|---|
| `open_calibration_gui()` | Open [`stimgen.calibration.CalibrationGui`](stimgen.calibration.CalibrationGui-Class-Reference), forwarding this player's `Host` so the calibration can drive the same hardware |
| `open_stim_inspector()` | Open or raise [`stimgen.StimInspector`](stimgen.StimInspector-Class-Reference). **Attached with a source provider rather than a fixed object**, so it follows the bank selection, parameter edits and variant steps |
| `set_control_visibility(Name, Value, ...)` | Show or hide session controls (below) |
| `update_signal_plot()` | Redraw the preview waveform |

## The playback loop

`StimPlayer` runs its own `timer`, so playback does not depend on a host's trial clock.

| Callback | What it does |
|---|---|
| `timer_startfcn` | Reset every bank item's rep counts, select the first stimulus, pre-load the first buffer, record the start time |
| `timer_runtimefcn` | Wait until the ISI has elapsed → trigger the current buffer → advance the bank selection → **pre-load the next buffer** |
| `timer_stopfcn` | Reset the button states and update the counter |

Double-buffering is what makes that work: `TrigBufferID` alternates 0/1 from `trialCount_`, so the
next waveform is written into the idle slot while the current one plays.

## Preview output

| `PlaybackOutput` | Route | Levels |
|---|---|---|
| `"Speakers"` | Computer sound card | **Normalized to unit peak.** A calibration shapes the spectrum at most; calibrated levels are **not** reproduced |
| `"Hardware"` | The host's `calibrationAdapter()` route | The generated waveform is played **verbatim**, so a loaded calibration is heard at its calibrated voltage |

Selecting `"Hardware"` requires a host and errors without one. **Hardware Run sessions always play
the generated waveform** and are unaffected by this setting — it governs Play and Play All only.

The status bar reports whether a calibration is loaded *and* whether the selected output actually
applies it, because those are different questions.

## Handing session control to a host application

An interfacing application that drives the session itself can hide the controls it owns and drive
playback through the action-string form of `playback_control`:

```matlab
sp.set_control_visibility(Reps=false, ISI=false, PlayMode=false, Run=false, Pause=false);
sp.playback_control("Run");
% ... sp.playback_control("Pause") / "Resume" / "Stop"
```

| `ControlVisibility` field | Control |
|---|---|
| `Reps` | Per-stimulus repetition count |
| `ISI` | Inter-stimulus interval |
| `SampleRate` | Bank-wide sample rate |
| `PlayMode` | Shuffle/Serial dropdown |
| `Output` | Speakers/Hardware dropdown |
| `Run` | Run/Stop button |
| `Pause` | Pause/Resume button |

Hidden controls are **collapsed out of the layout**, not merely greyed out, and the underlying
properties remain settable programmatically. Assign the struct whole, by field
(`sp.ControlVisibility.ISI = false`), or through `set_control_visibility`.

## Generated parameter panel

`on_bank_selection_changed` builds the parameter rows from the selected stimulus's `propMeta`,
bucketing them into **Waveform / Level / Timing / Variant** sections via
`stimgen.StimType.group_prop_meta`. A subclass that tags a new property with a `group` and `order`
appears correctly here **with no player-side change**.

> ⚠️ **This is the second of the package's two widget generators.** It re-implements
> `resolve_widget_type` as a local function because the static is protected, so **any new widget type
> must be taught to both** it and
> [`@StimType/create_gui.m`](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimType/create_gui.m).
> Both also wire `ValueChangedFcn` across the widgets they build, so a widget without that callback —
> a `uibutton` — has to be excluded there.

The player's own controls read their hover help from the `StimPlayer` section of
`+stimgen/tooltips.json` via `stimgen.util.tooltip('StimPlayer','RunBtn')`.

## Error reporting

`format_gui_error_message_` maps known error identifiers to user-facing guidance. A new
user-triggerable error should get a case there rather than surfacing its raw identifier in a dialog.
Identifiers follow `stimgen:Class:Reason` throughout the package — see
[Serialization and Conventions](Serialization-and-Conventions).

## Usage

```matlab
% Offline: bank editing and speaker preview
sp = stimgen.StimPlayer;

t = stimgen.Tone('Frequency', [1000 2000 4000 8000], 'SoundLevel', [50 60 70]);
sp.open_stim(t, Name="tones");
sp.Fs  = 97656.25;
sp.ISI = [0.8 1.2];
sp.save_bank('C:\banks\session.spl');

% With hardware, driven by a host application
sp = stimgen.StimPlayer(HOST);
sp.set_control_visibility(Run=false, Pause=false);
sp.playback_control("Run");
% ...
sp.playback_control("Stop");
sp.StimOrder                 % what was presented
sp.StimOrderTime             % when, in seconds from the first trigger
```

## See also

- [The StimPlayer GUI](The-StimPlayer-GUI) — the window in use
- [stimgen.StimPlay](stimgen.StimPlay-Class-Reference) — the bank item
- [stimgen.StimType](stimgen.StimType-Class-Reference) — `propMeta`, and the variant cycle Play All walks
- [stimgen.HardwareHost](stimgen.HardwareHost-Class-Reference) — the seam that supplies hardware
- [stimgen.StimInspector](stimgen.StimInspector-Class-Reference), [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) — the two windows it opens
- [Hardware Integration](Hardware-Integration), [File Formats](File-Formats)
- Repo docs: [stimgen_StimPlayer.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimPlayer.md)
- [Class Reference](Class-Reference)
