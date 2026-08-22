# 📐 `stimgen.calibration.Engine` Class Reference

The calibration engine: SPL-to-voltage lookup table generator and `.esgc` owner —
[+stimgen/+calibration/@Engine/Engine.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/%40Engine/Engine.m).

This page is the class card. For the workflow read [Calibrating Your Rig](Calibrating-Your-Rig); for
the measurement chain behind each method and the LUT schema,
[Calibration Internals](Calibration-Internals).

`Engine` orchestrates reference measurement, tone/click/swept-sine sweeps, the equalization filter
and the tests that verify them, and it provides `compute_adjusted_voltage` for real-time stimulus
scaling. **It never draws** — it broadcasts a `LiveUpdate` event that
[`stimgen.calibration.LiveMonitor`](stimgen.calibration.LiveMonitor-Class-Reference) renders.

## Table of contents

- [Class diagram](#class-diagram)
- [Configuration properties](#configuration-properties)
- [Results and transient state](#results-and-transient-state)
- [Dependent properties](#dependent-properties)
- [The CalibrationData schema](#the-calibrationdata-schema)
- [Measurement methods](#measurement-methods)
- [Verification and refinement](#verification-and-refinement)
- [Lookup and persistence](#lookup-and-persistence)
- [The dB SPL scale is defined here, once](#the-db-spl-scale-is-defined-here-once)
- [Live updates](#live-updates)
- [Atomicity and cancellation](#atomicity-and-cancellation)
- [Deprecated plotting shims](#deprecated-plotting-shims)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class Engine {
        +ReferencePressurePa$
        +MicSensitivity
        +ReferenceLevel
        +ReferenceFrequency
        +NormativeValue
        +ExcitationVoltage
        +MaxOutputVoltage
        +AdcGain
        +DacAttenuation
        +AcCoupleResponse
        +AcCoupleFrequency
        +ToneRampDuration
        +AmbientTemperature
        +SpectralWindow
        +SpectralFftLength
        +ShowLivePlots
        +ToneLutSource
        +Notes
        +CalibrationTimestamp
        +CalibrationData
        +Adapter
        +ExcitationSignal
        +ResponseSignal
        +ResponseTHD
        +ConductionDelay
        +Fs
        +IsCalibrated
        +SpeedOfSound
        +set_configuration(options)
        +set_adapter(adapter)
        +calibrate_reference()
        +measure_background(dur, n, options)
        +measure_conduction_delay(options)
        +play_and_capture(signal, options)
        +calibrate_tones(freqs, n, options)
        +calibrate_clicks(durs, n)
        +calibrate_swept_sine(dur, freqs, n, tail)
        +design_filter(source, options)
        +test_filter(options)
        +test_tones(freqs, levels, options)
        +test_clicks(durs, levels, options)
        +refine_tones(options)
        +refine_clicks(options)
        +compute_adjusted_voltage(type, value, level)
        +filter_level_reference(x)
        +spl_from_volts(vrms)
        +spectral_options()
        +describe()
        +save(ffn)
        +restore(s)
        +cancel()
        +reset_calibration()
        +load(ffn)$
        +spectral_rms(x, freq, fs, options)$
        +volts_to_spl(vrms, micSensitivity)$
        +spl_to_pressure(spl)$
        +speed_of_sound(tempC)$
    }

    class HwAdapter {
        <<abstract>>
        +sample_rate()
        +play_and_record(signal)
        +record(nSamples)
    }
    class LiveUpdate {
        +Stage
        +Phase
        +Response
        +Table
        +Metrics
    }
    class LiveMonitor {
        +update(d)
    }
    class StimCalibration {
        +Engine
    }
    class CalibrationGui

    Engine o-- "0..1" HwAdapter : Adapter
    Engine ..> LiveUpdate : notify LiveUpdate
    LiveUpdate ..> LiveMonitor : rendered by
    StimCalibration o-- "1" Engine : delegates every property
    CalibrationGui o-- "1" Engine : drives
```

## Inheritance

```matlab
classdef Engine < handle
```

The class folder holds one method per file, declared as signature-only lines in the classdef. A
trailing underscore marks a private helper.

## Configuration properties

**All `SetAccess = protected`** — assign them through `set_configuration(Name=Value)`, never
directly. They are `SetObservable, AbortSet`, so a host GUI can follow them.

| Property | Default | Role |
|---|---|---|
| `MicSensitivity` | `1` V/Pa | Measured by `calibrate_reference` |
| `ReferenceLevel` | `94` dB SPL | **Output level of the acoustic calibrator on the bench** — 94 on a B&K 4231 at its low setting, 114 at its high one. Read **only** by `calibrate_reference` |
| `ReferenceFrequency` | `1000` Hz | The calibrator's frequency; also the anchor for `"filter"` lookups |
| `NormativeValue` | `80` dB SPL | The level the LUT voltages are expressed for |
| `ExcitationVoltage` | `1` V | Drive voltage every sweep plays at (≤ 10) |
| `MaxOutputVoltage` | `10` V | Full-scale ceiling, for headroom and clipping tests |
| `AdcGain` | `0` dB | **Recorded for the log only** (below) |
| `DacAttenuation` | `0` dB | Likewise |
| `AcCoupleResponse` | `false` | Zero-phase high-pass every acquired record before analysis |
| `AcCoupleFrequency` | `20` Hz | Corner of that high-pass |
| `ToneRampDuration` | `0.005` s **per edge** | Rise/fall applied to every tone burst this class plays. `build_tone_sequence_` hands twice this to the excitation `Tone`'s `WindowDuration` (cos² split evenly), clamped so the ramps never overlap on a short burst |
| `AmbientTemperature` | `20` °C | Sets `SpeedOfSound`, and through it every distance derived from a time of flight. **Nothing about a level depends on it** |
| `SpectralWindow` | `"auto"` | Analysis window for every spectral estimator here — see [SpectralOptions](stimgen.calibration.SpectralOptions-Class-Reference) |
| `SpectralFftLength` | `0` | Transform-length **floor**; `0` is automatic |
| `ShowLivePlots` | `false` | Gate on the `LiveUpdate` broadcast |
| `ToneLutSource` | `"tone"` \| `"swept_sine"` | Which LUT serves tone lookups (below) |
| `Notes` | `""` | Free multi-line text about this calibration. Never parsed; saved into the `.esgc` and printed by `describe` |
| `CalibrationTimestamp` | `NaT` | When the tables were measured |

### Constant

| Constant | Value | Role |
|---|---|---|
| `ReferencePressurePa` | `20e-6` | 0 dB SPL in pascals. **The only constant in the conversion from volts to dB SPL** |

> ⚠️ **`ReferenceLevel` is not `ReferencePressurePa`.** `ReferenceLevel` is a property of the
> *calibrator on the bench* and belongs in the measurement of `MicSensitivity`, where
> `calibrate_reference` uses `spl_to_pressure` to turn it into V/Pa. It is **not** part of the scale.
> Treating it as though it were is exactly the error that made a 114 dB calibrator report every level
> 20 dB high.

> 🔑 **`AdcGain` and `DacAttenuation` enter no calculation.** A calibration measures the chain as it
> was configured, so those settings are already inside every voltage and level in the tables, and
> applying them again would double-count them. They exist so a saved calibration *states which knob
> positions produced it* — the one thing a finished table cannot be checked against afterwards.

### `ToneLutSource`

`"swept_sine"` overrides any direct tone calibration **whenever swept-sine data exists**, falling
back to the tone LUT when it does not. Both LUTs stay stored either way; this only redirects the
lookup. Its setter re-arms the one-shot redirect notice, so a change announces itself once rather
than once per variant.

## Results and transient state

`SetAccess = protected`:

| Property | Role |
|---|---|
| `CalibrationData` | `[]` until a successful run completes; then the struct below |
| `Adapter` | The `stimgen.calibration.HwAdapter`, or `[]` for offline use |
| `ExcitationSignal`, `ResponseSignal` | The most recent acquisition pair |
| `ResponseTHD` | Its total harmonic distortion |
| `ConductionDelay` | *(also `SetObservable`)* Speaker-to-mic propagation plus converter round-trip, as one bulk delay |

`ConductionDelay` is a struct: `delay_s`, `delay_samples`, `fs`, `peak_v`, `noise_v`, `corr`,
`at_bound`, `valid`, `measuredOn`, `temperature_c`, `speed_of_sound_ms`, `path_m`.

It is measured from a click embedded at the head of **every** tone acquisition, because the latency
is only guaranteed *within* a record — it need not carry across records of different lengths. It is
**not persisted** in a `.esgc`: it describes the rig at measurement time, not the LUTs. `path_m` is
carried alongside the temperature and speed of sound it was computed at, because the same delay means
a different distance in a cold room.

## Dependent properties

| Property | Returns |
|---|---|
| `Fs` | The adapter's sample rate, or `0` when none is attached |
| `IsCalibrated` | True when `CalibrationData` is a non-empty struct |
| `SpeedOfSound` | m/s in dry air at `AmbientTemperature` |

## The CalibrationData schema

| Field | Contents |
|---|---|
| `tone` | `frequency`, `measurement`, `spl_db`, `voltage` (N×1); a `metrics` sub-struct |
| `click` | `duration`, `measurement`, `spl_db`, `voltage`; `metrics` |
| `swept_sine` | `frequency`, `measurement`, `spl_db`, `voltage`; `metrics` — and its metrics carry a **full acoustic characterization** from the deconvolved impulse response: phase and group delay with the minimum-phase/excess split, reflection arrival times and levels, reverberation time per octave band, clarity/definition, and time-gated harmonic distortion |
| `filter` | `digitalFilter` \| `[]` (populated by `design_filter`) |
| `filterGrpDelay` | Group delay in samples; `0` until `design_filter` runs |
| `filterSource` | `"tone"` \| `"swept_sine"` — which LUT the filter came from |
| `filterDesign` | The design options and the achieved correction span, so a saved filter records how it was made |
| `filterTest` | A `test_filter` verification run |
| `toneTest`, `clickTest` | `test_tones` / `test_clicks` runs — the evidence that a LUT reproduces the levels it promises |
| `background` | A `measure_background` capture: noise floor, in-band levels and tonal components the tables were measured over |

Each of `tone`/`click`/`swept_sine` may also carry a `refinement` sub-struct once `refine_tones` /
`refine_clicks` has corrected it; **the next sweep of that table replaces both together.**

## Measurement methods

| Method | Role |
|---|---|
| `calibrate_reference()` | Measure `MicSensitivity` by recording an acoustic calibrator seated on the microphone. **Plays nothing** — it goes through `HwAdapter.record`, because the reference tone comes from the calibrator and playing anything would only contaminate the record |
| `measure_background(duration, repeatCount, options)` | Capture and characterize the background with nothing presented |
| `measure_conduction_delay(options)` | Standalone click-probe delay measurement; returns `[info, diagnostics]` |
| `play_and_capture(signal, options)` | **Arbitrary-waveform acquisition.** Play any waveform and return the microphone record aligned to it. Added for [`stimgen.SpotCheck`](stimgen.SpotCheck-Class-Reference) and generally useful |
| `calibrate_tones(freqs, repeatCount, options)` | Build the tone LUT from gated burst trains |
| `calibrate_clicks(durs, repeatCount)` | Build the click LUT, keyed on duration |
| `calibrate_swept_sine(duration, freqs, repeatCount, tailDuration)` | Run a swept-sine calibration and its full analysis |
| `design_filter(source, options)` | Design the equalization FIR from a frequency LUT; see the method for length/interpolation/smoothing options |

## Verification and refinement

| Method | Role |
|---|---|
| `test_tones(freqs, levels, options)` | Play discrete tones at the drive voltages the LUT asks for and compare what comes back with what was requested → `CalibrationData.toneTest` |
| `test_clicks(durs, levels, options)` | The same for clicks → `clickTest` |
| `test_filter(options)` | Measure the rig **twice** — as it is, and through the equalizer — and compare the flatness of the two → `filterTest` |
| `refine_tones(options)` | Iteratively test and correct the tone LUT at its own points until every level lands within tolerance (default 1 dB) |
| `refine_clicks(options)` | The same for clicks |

Both refinements run through the shared `refine_lut_` measure-correct-remeasure loop.

## Lookup and persistence

| Method | Role |
|---|---|
| `compute_adjusted_voltage(type, value, level)` | **The real-time entry point.** Interpolate the LUT named by `type` at `value` for the requested `level`. `type` is a `StimType.CalibrationType`; `value` is a frequency, a click duration, or `NaN` to anchor at `ReferenceFrequency` |
| `filter_level_reference(x)` | Level reference for running the equalization filter **in hardware**, where nothing renormalizes after the FIR |
| `describe()` | The calibration in words — what was measured, and how well. Prints to the command window when nothing takes the output |
| `save(ffn)` | Write a `.esgc`; returns the resolved path |
| `load(ffn)` (static) | Read one; returns `[eng, ffn]` |
| `restore(s)` | Restore engine state from a serialized struct — the supported entry point, tolerant of a partial struct, since the measurement properties are `SetAccess = protected` |
| `reset_calibration()` | Discard acquired data; keep the adapter and the parameters |
| `set_adapter(adapter)` | Attach, replace, or detach the hardware |
| `spectral_options()` | The window and transform length every estimator resolves through, as a [`SpectralOptions`](stimgen.calibration.SpectralOptions-Class-Reference) value object |
| `spectral_rms(x, freq, fs, options)` (static) | Estimate rms amplitude at a frequency |

`.esgc` **schema version 2** marks the dB SPL fix below. `load` warns on a version 1 file whose
`ReferenceLevel` is not 94. Legacy `.sgc` is not supported.

## The dB SPL scale is defined here, once

```matlab
spl = stimgen.calibration.Engine.volts_to_spl(vrms, micSensitivity);   % static
spl = eng.spl_from_volts(vrms);                                        % instance wrapper
pa  = stimgen.calibration.Engine.spl_to_pressure(spl);                 % the inverse
c   = stimgen.calibration.Engine.speed_of_sound(tempC);
```

```
pressure = vrms / micSensitivity           (V / (V/Pa) = Pa)
spl      = 20*log10(pressure / 20e-6 Pa)
```

> ⚠️ **Do not write that expression anywhere else.** It used to exist as eight copies, one of which
> added the calibrator's `ReferenceLevel` on top of the 20 µPa reference and so counted the
> calibrator twice — harmless at the default 94 dB, **20 dB wrong at 114**, in the direction that
> makes a rig play too quietly. `compute_spl_voltage_`, `analyze_background_` and
> `LiveMonitor.convert_spectrum_` all route through the one definition.

`speed_of_sound` is `331.3·√(1 + T/273.15)` — about 0.6 m/s per degree, so 5 °C is 1 % of a measured
distance. Humidity adds at most ~0.3 % at room temperature and is deliberately not modelled: it
would need a second setting to buy less than the thermometer's own error.

Both are `static` so a caller holding a sensitivity or a temperature but no engine gets the same
number the engine would.

## Live updates

```matlab
eng.set_configuration(ShowLivePlots=true);
mon = stimgen.calibration.LiveMonitor(eng);
```

Gated by `ShowLivePlots`, the engine broadcasts a `LiveUpdate` event carrying a
[`stimgen.calibration.LiveUpdate`](stimgen.calibration.LiveUpdate-Class-Reference) payload for every
measurement. A host application can listen to it instead of plotting, to log or forward progress.

**Nothing in this class draws.** The failure discipline is layered:

- MATLAB itself catches listener errors (a warning per `notify`);
- `emit_live_` guards *payload construction*, since `live_snapshot_` runs before `notify` and every
  `calibrate_*` treats an error as an aborted run and discards the partial data. A snapshot failure
  is logged **once per run** and the sweep carries on — display is not worth a measurement;
- `LiveMonitor.update` latches its own render errors, so a plotting bug is one log line rather than a
  per-measurement warning storm.

## Atomicity and cancellation

**All calibration runs are atomic.** A failure aborts the run and no partial data is retained.

`calibrate_tones`, `calibrate_clicks` and `calibrate_swept_sine` poll `cancel()` between measurements
via `throw_if_cancelled_` and abort the same way when it has been called.

## Deprecated plotting shims

`plot_signal`, `plot_spectrum`, `plot_transfer` and `plot_reset` remain **only** as shims that
forward to an attached monitor, creating one that owns its own window if none is attached. They are
kept so scripts written against the old subplot figure keep working; new code attaches a
`LiveMonitor`.

## Usage

```matlab
adapter = stimgen.calibration.WindowsSoundCardAdapter();
eng = stimgen.calibration.Engine(adapter);

eng.set_configuration(ReferenceFrequency=1000);   % parameters are protected;
                                                  % set_configuration is the way
eng.calibrate_reference();      % records an acoustic calibrator on the mic
eng.calibrate_tones([], 3);     % 3 passes over the burst train
eng.calibrate_clicks([], 3);

eng.refine_tones();             % optional: test-and-correct until levels land
eng.refine_clicks();            % within tolerance (default 1 dB)

eng.design_filter();            % optional
eng.set_configuration(Notes="Rig B, ES1 at 10 cm on axis");
eng.describe();
eng.save('my_cal.esgc');

% Offline use — no adapter needed
eng = stimgen.calibration.Engine.load('my_cal.esgc');
v   = eng.compute_adjusted_voltage("tone", 4000, 70);
```

## See also

- [Calibrating Your Rig](Calibrating-Your-Rig) — the workflow, step by step
- [Calibration Internals](Calibration-Internals) — the measurement chain and the LUT schema
- [stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference) — the seam every acquisition goes through
- [stimgen.calibration.LiveMonitor](stimgen.calibration.LiveMonitor-Class-Reference), [stimgen.calibration.LiveUpdate](stimgen.calibration.LiveUpdate-Class-Reference), [stimgen.calibration.SpectralOptions](stimgen.calibration.SpectralOptions-Class-Reference)
- [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) — the one interactive front end
- [stimgen.StimCalibration](stimgen.StimCalibration-Class-Reference) — the headless wrapper a `StimType` holds
- [File Formats](File-Formats) — `.esgc`
- Repo docs: [stimgen_calibration.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_calibration.md), [stimgen_SweptSineCalibration.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SweptSineCalibration.md)
- [Class Reference](Class-Reference)
