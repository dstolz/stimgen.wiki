# Troubleshooting and FAQ

## Installation & MATLAB

**`Unrecognized function or variable 'stimgen'`**
The repository *root* is not on the MATLAB path, or you added the `+stimgen` folder
itself. Add the parent folder: `addpath('C:\src\stimgen')`.

**I edited a stimgen file and nothing changed**
MATLAB caches class definitions. Run `clear classes` (or restart MATLAB) after editing
any classdef, then recreate your objects.

**Which toolboxes do I need?**
Signal Processing Toolbox always; Audio Toolbox only for speaker preview/playback.

## Levels & units

**I set `SoundLevel = 60` but the sound isn't 60 dB SPL**
Levels are only meaningful with a calibration attached and **Apply Calibration** enabled.
See [Calibrating Your Rig](Calibrating-Your-Rig).

**I typed 0.2 into Duration and got a 0.2 ms stimulus**
GUI time fields are in **milliseconds**; object properties are in **seconds**. In the GUI
type `200`; in code write `obj.Duration = 0.2`.

**Typing `50 100 200` into a field fails**
Fields are MATLAB expressions — a vector needs brackets: `[50 100 200]` (or `50:50:200`).

## StimPlayer

**Run doesn't drive my hardware**
Hardware playback needs a host protocol whose circuit exposes `BufferData_0/1`,
`BufferSize_0/1`, and `x_Trigger_0/1`. If any are missing, the player logs it and falls
back to speaker preview. See [Hardware Integration](Hardware-Integration).

**After loading a bank, calibration seems gone**
Correct — `.spl` loading does not reattach calibration. Re-attach it from
**File ▸ Calibration**.

**A parameter edit was rejected / reverted**
The edit produced an invalid stimulus (e.g. `LowPass` below `HighPass`, a click longer
than its period, a gate window longer than a sound file). The player restores the previous
value and shows what went wrong; fix the related parameter first.

## Calibration GUI

**All the calibrate buttons are disabled**
No adapter is attached yet. Use **File ▸ Initialize Runtime From Protocol…**; if buttons
stay disabled, the protocol lacks the required interface parameters or a valid sample
rate — see [Calibrating Your Rig § Troubleshooting](Calibrating-Your-Rig#troubleshooting).
Offline, **File ▸ Load .esgc** still works for inspecting saved calibrations.

**Design Filter is disabled**
It requires tone calibration data — run **Calibrate Tones** first.

**Can I use a plain sound card?**
Yes, via the programmatic workflow with `WindowsSoundCardAdapter` — the GUI menu path
currently requires a host protocol. See
[Calibrating Your Rig § Programmatic workflow](Calibrating-Your-Rig#programmatic-workflow-scripting--sound-card).

## Patch Editor

**Connecting two nodes was refused**
The connection would create a cycle. Patches render each node once per update in
dependency order — feedback loops are not supported.

**Where is the level / gate / calibration for my patch?**
Those belong to the stimulus, not to a node — they are in the StimPlayer parameter panel
(or on the Patch object), not in the editor inspector. Only **Duration** appears in the
editor, under the output plot.

**I want to undo an edit**
**Revert** restores the graph and every parameter to the state when the editor opened —
that is the undo model (one restore point).

## Sound files

**"File not found" after moving my bank to another machine**
The bank references files by path. Either bring the files along or make the bank
self-contained with `embed` before saving — see
[Working with Sound Files](Working-with-Sound-Files#portable-banks-embed-vs-reference).

**"Window too long" on a short sound**
The onset/offset gate exceeds the file's duration — shorten **Window Duration** or
disable **Apply Window**.

## Logging & diagnostics

stimgen writes a daily log under `fullfile(tempdir,'stimgen_error_logs')`, gated by the
global `GVerbosity` (−1 log-only, 0 critical, 1 info, 2 debug, 3 verbose):

```matlab
global GVerbosity
GVerbosity = 2;     % chatty console output while debugging a session
```

Still stuck? [Open an issue](https://github.com/dstolz/stimgen/issues) with the log file
and the exact error message.
