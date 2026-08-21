# Troubleshooting and FAQ

## Installation & MATLAB

**`Unrecognized function or variable 'stimgen'`**
The repository *root* is not on the MATLAB path, or you added the `+stimgen` folder
itself. Add the parent folder: `addpath('C:\src\stimgen')`.

**I edited a stimgen file and nothing changed**
MATLAB caches class definitions. Run `clear classes` (or restart MATLAB) after editing
any classdef, then recreate your objects.

**Which toolboxes do I need?**
Signal Processing Toolbox always; Audio Toolbox only for calibrating through a Windows
sound card (`WindowsSoundCardAdapter`). Speaker preview and `play` use core MATLAB
`audioplayer`.

## Levels & units

**I set `SoundLevel = 60` but the sound isn't 60 dB SPL**
Levels are only meaningful with a calibration attached and **Apply Calibration** enabled.
See [Calibrating Your Rig](Calibrating-Your-Rig).

**I typed 0.2 into Duration and got a 0.2 ms stimulus**
GUI time fields are in **milliseconds**; object properties are in **seconds**. In the GUI
type `200`; in code write `obj.Duration = 0.2`.

**Typing `50 100 200` into a field fails**
Fields are MATLAB expressions — a vector needs brackets: `[50 100 200]` (or `50:50:200`).

**Everything on this rig plays about 20 dB too quietly, and the calibration looks fine**
Check the calibrator level the calibration was measured with. `.esgc` files written before
schema version 2 added `ReferenceLevel` on top of the 20 µPa reference, counting the
calibrator twice — the error is exactly `ReferenceLevel − 94` dB, so a 114 dB calibrator
gives 20 dB. `Engine.load` warns when it opens such a file. Re-run the reference and the
sweeps. Calibrations taken at the default 94 dB are unaffected. See
[Calibrating Your Rig § Where `ReferenceLevel` enters](Calibrating-Your-Rig#where-referencelevel-enters--and-where-it-must-not).

## StimPlayer

**Run doesn't drive my hardware**
Hardware playback needs a host protocol whose circuit exposes `BufferData_0/1`,
`BufferSize_0/1`, and `x_Trigger_0/1`. If any are missing, the player logs it and falls
back to speaker preview. See [Hardware Integration](Hardware-Integration).

**After loading a bank, calibration seems gone**
Each item's own embedded calibration is restored, but a *player-level* calibration is
cleared with the old bank. Re-attach it from **Calibration ▸ Load Calibration** — the
status-bar calibration label (red/amber/green) confirms what state you are in.

**Play sounds right but the level is wrong**
Check the **Output** dropdown: a `Speakers` preview normalizes the signal to unit peak,
so calibrated levels are *not* reproduced (the calibration label shows amber). Switch to
`Calibrated HW` to audition true levels through the hardware.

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
It requires a frequency lookup table — run **Calibrate Tones** or **Calibrate Swept
Sine** first. Either one can drive the equalizer; `"auto"` prefers the tone table.

**A verification button (Test Tones / Test Clicks / Test Filter) is disabled**
Each one requires the thing it verifies: a tone (or swept sine) table, a click table, or a
designed filter. See
[Calibrating Your Rig § The methods at a glance](Calibrating-Your-Rig#the-methods-at-a-glance).

**Test Tones reports FAIL**
A uniform bias points at the reference measurement or the Normative Value; scattered
errors point at a frequency list too sparse for the response's structure. Details in
[Calibrating Your Rig § Test tones](Calibrating-Your-Rig#8-test-tones).

**Can I use a plain sound card?**
Yes, via the programmatic workflow with `WindowsSoundCardAdapter` — the GUI menu path
currently requires a host protocol. See
[Calibrating Your Rig § Programmatic workflow](Calibrating-Your-Rig#programmatic-workflow-scripting--sound-card).

**A red log line says tone lookups are being served by the swept sine calibration**
`ToneLutSource` is `"swept_sine"`, so every tone — and every filter-type stimulus anchored
to the tone table — is scaled by the swept sine voltages rather than the direct tone LUT.
That is a legitimate setting (both tables are on the same SPL/voltage scale), but the
substitution is invisible in the stimulus and in the recording, so the log is the only place
it can announce itself. It says so once, and again after any change of source. Set
`ToneLutSource = "tone"` if it was not intended.

## SpotCheck

**`stimgen:SpotCheck:sampleRateMismatch`**
The stimulus and the hardware disagree about `Fs`. `run` will not change the stimulus to
fix it — altering `Fs` regenerates the waveform, and quietly editing an object you are
about to run in an experiment is not its decision. Press **Match Rate**
(`match_hardware_rate`), or set the rate yourself.

**Run is disabled**
No adapter. Offline, a stimulus can still be loaded and inspected; only the acquisition
needs hardware — the same rule the StimPlayer and Calibration GUI follow.

**The reported level error is large and the delay warning is set**
`delay_at_bound` means the alignment search hit **Post Delay**, so the response was
probably cut in the wrong place and every number after it is suspect. Raise Post Delay past
the rig's round-trip latency and run again.

**The measured level is right but the waveform plot looks phase-shifted**
Expected for a periodic stimulus: the correlation peak is ambiguous to within one period,
which `align_quality` reports (near 2 for a sustained tone, by nature). Levels and spectra
are computed over the whole span, so they are unaffected. See
[Spot-Checking a Stimulus](Spot-Checking-a-Stimulus#why-alignment-uses-the-correlation-peak).

**SNR looks worse than it should**
`Repeats > 1` averages the response but not the noise floor it is compared against, so the
SNR is pessimistic by up to `10*log10(Repeats)` dB. The warnings list says when this
applies.


## Patch Editor

> [!NOTE]
> The Patch Editor is pre-release — it lives on the `feat/patch-composable-stimuli`
> branch, not yet on `main`.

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

stimgen forwards its log records to the host application's logger when one has installed
a `stimgen.LogSink`; standalone, it writes a daily log under
`fullfile(tempdir,'stimgen_error_logs')`. Both are gated by the global `GVerbosity`
(−1 log-only, 0 critical, 1 info, 2 debug, 3 verbose, 4 trace):

```matlab
global GVerbosity
GVerbosity = 2;     % chatty console output while debugging a session
```

Still stuck? [Open an issue](https://github.com/dstolz/stimgen/issues) with the log file
and the exact error message.
