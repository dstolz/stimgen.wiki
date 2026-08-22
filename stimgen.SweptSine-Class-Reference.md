# 🔊 `stimgen.SweptSine` Class Reference

Log-sine swept chirp — [+stimgen/SweptSine.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/SweptSine.m).

This page is the class card. This is the one stimulus that is also a **measurement instrument**: it
is the excitation `stimgen.calibration.Engine.calibrate_swept_sine` plays to characterize a rig, so
its properties show up in the calibration GUI as well as in a stimulus bank.

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    class SweptSine {
        +StartFrequency
        +StopFrequency
        +ChirpType
        +IsMultiObj$
        +CalibrationType$
        +Normalization$
        +update_signal()
        -generate_log_sine_chirp_(t, f1, f2, T)
        -generate_linear_chirp_(t, f1, f2, T)
        #propMeta()
    }
    class Engine {
        +calibrate_swept_sine(duration, freqs, repeatCount, tailDuration)
    }
    StimType <|-- SweptSine
    Engine ..> SweptSine : excitation
```

## Inheritance

```matlab
classdef SweptSine < stimgen.StimType
```

## Properties

`SetObservable, AbortSet`. Note that **all three are `(1,1)` — scalar only**, so this class has no
variant axes of its own; a sweep is one measurement, not a grid.

| Property | Type / default | Role |
|---|---|---|
| `StartFrequency` | `(1,1) double` positive = `100` | Sweep start in Hz |
| `StopFrequency` | `(1,1) double` positive = `20000` | Sweep end in Hz. Must exceed `StartFrequency` |
| `ChirpType` | `"log-sine"` \| `"linear"` = `"log-sine"` | Sweep law |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform |
| `CalibrationType` | `"swept_sine"` | The LUT lookup key is the **geometric mean** of `StartFrequency` and `StopFrequency` |
| `Normalization` | `"absmax"` | Unit peak — which for a chirp of crest factor ≈ 4 dB leaves the most rms energy available before clipping |

### Variant axes

`UserProperties` is
`["StartFrequency","StopFrequency","ChirpType","SoundLevel","Duration","WindowDuration","ApplyWindow"]`,
but only `SoundLevel`, `Duration` and `WindowDuration` can actually hold vectors — the three sweep
properties are scalar-constrained.

## Synthesis

### `"log-sine"` (default)

```
x(t) = sin( (2π f₁ T / ln(f₂/f₁)) · (e^(ln(f₂/f₁)·t/T) − 1) )
```

```matlab
K        = (2*pi*f1*T) / log(f2/f1);
exponent = log(f2/f1) * t / T;
exponent = max(exponent, -1e-16);      % guard against underflow
x        = sin(K * (exp(exponent) - 1));
```

The frequency rises exponentially, spending equal time per octave. Two consequences make it the
right excitation for calibration:

- **A naturally pink spectrum and a low crest factor (~4 dB)**, so the whole band is excited at once
  without demanding the headroom an impulse would.
- **Harmonic distortion products separate in time** in the deconvolved impulse response. They arrive
  *before* the linear response rather than smearing into it, which is what lets
  `Engine.analyze_sweep_response_` gate them off and measure the fundamental cleanly — something
  neither MLS nor filtered noise permits.

### `"linear"`

```
x(t) = sin( 2π (f₁ t + (f₂−f₁) t² / 2T) )
```

Equal time per hertz. Provided for comparison and testing; the log-sine form is what calibration
uses.

Then, as everywhere:

```matlab
obj.apply_normalization();   % absmax
obj.apply_calibration();
obj.apply_gate();
```

> ⚠️ **`StartFrequency` must be strictly less than `StopFrequency`.** `update_signal` raises
> `stimgen:SweptSine:badFreqRange` otherwise — `log(f2/f1)` would be zero or negative and the
> generator would silently produce nonsense.

## GUI metadata

| Field | Label | Format | Limits |
|---|---|---|---|
| `StartFrequency` | Start Freq | `%.1f Hz` | `[10 40000]` |
| `StopFrequency` | Stop Freq | `%.1f Hz` | `[10 40000]` |
| `ChirpType` | Chirp Type | dropdown (`log-sine`, `linear`) | — |

## Relationship to calibration

`stimgen.calibration.Engine.calibrate_swept_sine` plays this waveform and deconvolves the response,
producing far more than a level table: phase and group delay with the minimum-phase/excess split,
reflection arrival times and levels, reverberation time per octave band, clarity and definition, and
time-gated harmonic distortion. All of it lands in
`CalibrationData.swept_sine.metrics`.

`Engine.ToneLutSource = "swept_sine"` then redirects tone lookups to that table.

> ⚠️ **A swept-sine table is a transfer function, not a set of gated tone bursts.** Using it as the
> tone LUT is supported and often preferable — it has far finer frequency resolution — but the two
> are measured differently and can legitimately disagree; the engine warns when the redirect takes
> effect.

## Usage

```matlab
s = stimgen.SweptSine('StartFrequency', 100, 'StopFrequency', 20000, ...
                      'Duration', 1, 'Fs', 48000);
s.update_signal;
s.plot_spectrogram

% As a calibration excitation
eng = stimgen.calibration.Engine(adapter);
eng.calibrate_reference();
eng.calibrate_swept_sine(1, [100 20000], 3);
eng.set_configuration(ToneLutSource="swept_sine");
```

## See also

- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — `calibrate_swept_sine` and the analysis behind it
- [Calibrating Your Rig](Calibrating-Your-Rig) — the workflow
- [Calibration Internals](Calibration-Internals) — the LUT schema and the measurement chain
- [stimgen.FMtone](stimgen.FMtone-Class-Reference), [stimgen.Tone](stimgen.Tone-Class-Reference)
- Repo docs: [stimgen_SweptSineCalibration.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SweptSineCalibration.md)
- [Class Reference](Class-Reference)
