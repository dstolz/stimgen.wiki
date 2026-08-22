# 🔬 `stimgen.SpotCheck` Class Reference

Play one stimulus through the rig, record it, and characterize what came back —
[+stimgen/@SpotCheck/SpotCheck.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40SpotCheck/SpotCheck.m).

This page is the class card. For the task-oriented guide read
[Spot-Checking a Stimulus](Spot-Checking-a-Stimulus).

A calibration answers *"what voltage produces 70 dB SPL at 4 kHz"*. It does not answer *"does this
stimulus — the one about to run in the experiment — actually come out of the speaker the way it was
asked for"*. That is a different question: it is about a whole waveform rather than a table point,
and it is asked minutes before a session rather than during a calibration.

## Table of contents

- [Class diagram](#class-diagram)
- [What it reuses, and what it adds](#what-it-reuses-and-what-it-adds)
- [Properties](#properties)
- [Constructor](#constructor)
- [Methods](#methods)
- [The Results struct](#the-results-struct)
- [How the level is measured](#how-the-level-is-measured)
- [Sample rates must already agree](#sample-rates-must-already-agree)
- [Variants](#variants)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class SpotCheck {
        +Engine
        +Stimulus
        +StimulusLabel
        +StimulusFile
        +Capture
        +Recording
        +Results
        +PreDelay
        +PostDelay
        +Repeats
        +GuideURL$
        +MaxPlotPoints$
        +run()
        +load_stimulus(ffn)
        +set_stimulus(stimObj, label)
        +set_adapter(adapter)
        +match_hardware_rate()
        +save_results(ffn)
        +save_screenshot(ffn)
        +describe()
        +show_inspector(which)
        +cancel()
        +can_run()
        +is_running()
    }

    class Engine {
        +play_and_capture(signal, options)
        +spl_from_volts(vrms)
    }
    class CapturedSignal {
        +Waveform
        +Provenance
    }
    class StimInspector {
        +signal_metrics(y, fs, n)$
    }

    SpotCheck ..> Engine : acquisition
    SpotCheck ..> CapturedSignal : wraps the record
    SpotCheck ..> StimInspector : one per waveform
```

## What it reuses, and what it adds

Three pieces already existed, and this joins them:

| Piece | Contributes |
|---|---|
| [`stimgen.calibration.Engine`](stimgen.calibration.Engine-Class-Reference) | `play_and_capture` — plays and records through whatever `HwAdapter` the rig has, **on the same acquisition path every calibration uses** |
| [`stimgen.CapturedSignal`](stimgen.CapturedSignal-Class-Reference) | Carries the microphone record as a `stimgen.StimType`, so the recording can go where a stimulus goes |
| [`stimgen.StimInspector`](stimgen.StimInspector-Class-Reference) | Characterizes it — waveform, envelope, spectrum, spectrogram, harmonics, and the metrics table |

**Nothing about the analysis is reimplemented here.** This window sets the capture up, runs it,
reports the handful of numbers that compare the two waveforms, and opens an inspector on each so they
can be read side by side.

Two plots *are* drawn here rather than there, and only because they are about the **pair**: the
stimulus and the recording overlaid on one time base, and their two spectra overlaid on one frequency
axis. Neither is a view of a single signal, which is all an inspector holds.

> 🔑 **`Engine.play_and_capture` and `Engine.spl_from_volts` were added for this class and are
> generally useful.** The first is the arbitrary-waveform acquisition; the second is the one public
> volts-to-dB-SPL conversion in the package.

## Properties

### Read-only

| Property | Type | Role |
|---|---|---|
| `Engine` | `stimgen.calibration.Engine` | The engine doing the acquisition |
| `Stimulus` | `stimgen.StimType` \| `[]` | What is loaded |
| `StimulusLabel` | `(1,1) string` | Display label |
| `StimulusFile` | `(1,1) string` | Where it came from, or `""` |
| `Capture` | struct \| `[]` | The raw struct from `Engine.play_and_capture` |
| `Recording` | `stimgen.CapturedSignal` \| `[]` | The last record, wrapped |
| `Results` | `(1,1) struct` | The reduced comparison (below) |

### Capture settings

| Property | Type / default | Role |
|---|---|---|
| `PreDelay` | `(1,1) double` nonneg = `0.05` | Leading silence, seconds. **Doubles as the noise-floor measurement**: the level the recording is compared against is measured over exactly this stretch, under the conditions the stimulus was captured in |
| `PostDelay` | `(1,1) double` nonneg = `0.05` | Trailing silence, seconds. **This is the bound on the delay search** |
| `Repeats` | `(1,1) double` positive integer = `1` | Acquisitions to average. Each is aligned on its own measured delay first, so a latency that shifts between records does not smear them |

> ⚠️ **`PostDelay` must exceed the rig's round-trip latency** — acoustic flight time plus converter
> latency — or the response cannot be located and the record is cut in the wrong place.

### Constants

| Constant | Value |
|---|---|
| `GuideURL` | `https://github.com/dstolz/stimgen/wiki/Calibrating-Your-Rig` — opened by Help ▸ Guide |
| `MaxPlotPoints` | `2e4`, matching `StimInspector` so both windows thin a trace alike |

## Constructor

Arguments are identified by type, so any of these work:

```matlab
sc = stimgen.SpotCheck();                 % offline
sc = stimgen.SpotCheck(engine);
sc = stimgen.SpotCheck(adapter);
sc = stimgen.SpotCheck(host);
sc = stimgen.SpotCheck(eng, Stimulus=myTone, Show=false);
```

> 🔑 **Offline is a supported mode.** With no adapter attached the window still opens and a stimulus
> can still be loaded and inspected; only **Run** is unavailable. That matches
> [`stimgen.StimPlayer`](stimgen.StimPlayer-Class-Reference) and
> [`stimgen.calibration.CalibrationGui`](stimgen.calibration.CalibrationGui-Class-Reference).

## Methods

| Method | Role |
|---|---|
| `run()` | The measurement (below). Also leaves `Capture`, `Recording` and `Results` on the object |
| `load_stimulus(ffn)` | Load a stimulus from a `.spl` bank or a saved stimulus file |
| `set_stimulus(stimObj, label)` | Use an object already in hand |
| `set_adapter(adapter)` | Attach or replace the acquisition hardware |
| `match_hardware_rate()` | **The explicit fix** for a sample-rate mismatch (below) |
| `save_results(ffn)` | Write the last spot check to a `.mat` file |
| `save_screenshot(ffn)` | Capture the window to an image file |
| `describe()` | The measurement in words |
| `show_inspector(which)` | Raise the stimulus or the recording inspector |
| `cancel()` | Abort a run in progress |
| `can_run()` / `is_running()` | State queries the UI mirrors |

Trailing-underscore methods (`build_ui_`, `refresh_ui_`, `analyze_`, `update_compare_plots_`) are
helpers, public only so GUI callbacks can reach them — the convention `StimPlayer` and
`StimInspector` already use.

### What `run` does, in order

1. The stimulus waveform is taken **as it stands** — generated only if `Signal` is empty, so what is
   measured is what the object is actually holding.
2. `Engine.play_and_capture` sends it, records the microphone, and cuts the response back to the
   stimulus's own time base using the delay it measures **from the record itself**.
3. The record is wrapped in a `stimgen.CapturedSignal` and characterized by
   `stimgen.StimInspector.signal_metrics` — the same analysis the inspector window shows, so the
   numbers reported here and the ones on screen there are **one computation**.
4. The level that came back is compared with the level that was asked for.

`run` raises rather than guessing when it cannot proceed: `stimgen:SpotCheck:alreadyRunning`,
`stimgen:SpotCheck:noStimulus`, `stimgen:SpotCheck:noAdapter`.

## The Results struct

| Field | Contents |
|---|---|
| `stimulus` | What was asked for: `class`, `label`, `file`, `fs`, `duration_s`, `calibration_type`, `requested_level_db`, `level_reference`, `measurement_mode`, `frequency_hz`, `variant`, `calibrated` |
| `capture` | The raw struct from `Engine.play_and_capture` |
| `measured` | What came back: `level_db_spl`, `level_error_db`, `rms_v`, `peak_v`, `crest_factor_db`, `noise_db_spl`, `snr_db`, `thd_percent`, `fundamental_hz`, `clipping`, `delay_s` |
| `stimulus_metrics` / `capture_metrics` | Full `signal_metrics` structs for **both** waveforms, so every number the inspector shows for either is in the saved result too |
| `warnings` | String array of everything that qualifies the numbers above |
| `measuredOn` | Timestamp |

`save_results` writes a **plain `.mat`** — deliberately not a new file format. `load` opens it and
every field is a struct of doubles and strings. It carries the comparison, both waveforms, the full
metrics of each, the engine settings the levels were computed on, and the stimulus in serialized
form, so a saved spot check is readable in a year when the rig has moved and the bank has been
edited.

## How the level is measured

The headline number is the **level error**. The stimulus asks for a level in dB SPL; the recording is
converted to dB SPL through the engine's own scale (`Engine.spl_from_volts`) and the two are
subtracted.

The measurement follows the stimulus's `CalibrationType`, so it is made **the same way the table that
calibrated it was made**:

| `CalibrationType` | Measurement |
|---|---|
| `"tone"` | Spectral rms at the tone frequency |
| `"click"` | Peak |
| otherwise | Broadband rms |

> ⚠️ **A spot check that measured a tone with a broadband rms would disagree with the tone LUT by the
> noise in the record**, and look like a calibration fault. Matching the measurement to the table is
> what makes the level error mean what it says.

## Sample rates must already agree

`run()` **will not change the stimulus** to make them agree. Altering `Fs` regenerates the waveform,
and quietly editing an object a caller is about to run in an experiment is not a decision this tool
should make on its own.

```matlab
sc.match_hardware_rate();   % the explicit fix
```

## Variants

Running a stimulus with vectorized properties advances its variant cycle **exactly once per run**, so
successive runs walk the combinations — which is how a whole bank item gets spot checked rather than
only its first variant. The waveform is regenerated only when `Signal` is empty.

## Usage

```matlab
% Interactive, on a sound card
a  = stimgen.calibration.WindowsSoundCardAdapter(SampleRate=48000);
sc = stimgen.SpotCheck(a);
sc.load_stimulus('C:\banks\session.spl');
r  = sc.run;
fprintf('%.1f dB requested, %.1f dB measured (error %.2f dB)\n', ...
    r.stimulus.requested_level_db, r.measured.level_db_spl, r.measured.level_error_db);

% Against an already-calibrated engine, headless
eng = stimgen.calibration.Engine.load('rigB.esgc');
eng.set_adapter(a);
sc  = stimgen.SpotCheck(eng, Stimulus=myTone, Show=false);
sc.run;
sc.save_results('spotcheck_rigB.mat');
sc.describe
```

## See also

- [Spot-Checking a Stimulus](Spot-Checking-a-Stimulus) — the task-oriented guide
- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — `play_and_capture`, `spl_from_volts`
- [stimgen.CapturedSignal](stimgen.CapturedSignal-Class-Reference), [stimgen.StimInspector](stimgen.StimInspector-Class-Reference)
- [Calibrating Your Rig](Calibrating-Your-Rig) — what a spot check is *not* a substitute for
- Repo docs: [stimgen_SpotCheck.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SpotCheck.md)
- [Class Reference](Class-Reference)
