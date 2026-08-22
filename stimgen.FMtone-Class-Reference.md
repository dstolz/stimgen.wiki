# 🔊 `stimgen.FMtone` Class Reference

Frequency-modulated tone — [+stimgen/FMtone.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/FMtone.m).

This page is the class card. For the unmodulated relative read
[stimgen.Tone](stimgen.Tone-Class-Reference); for the base-class lifecycle,
[stimgen.StimType](stimgen.StimType-Class-Reference).

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    class FMtone {
        +CarrierFrequency
        +ModulationFrequency
        +ModulationDepth
        +OnsetPhase
        +IsMultiObj$
        +CalibrationType$
        +Normalization$
        +update_signal()
        #propMeta()
    }
    StimType <|-- FMtone
```

## Inheritance

```matlab
classdef FMtone < stimgen.StimType
```

## Properties

`SetObservable, AbortSet` — assignment regenerates `Signal`. All four are vectorizable.

| Property | Type / default | Role |
|---|---|---|
| `CarrierFrequency` | `(1,:) double` positive = `4000` | Centre frequency *f<sub>c</sub>* in Hz |
| `ModulationFrequency` | `(1,:) double` nonneg = `10` | Modulation rate *f<sub>m</sub>* in Hz. `0` reduces the stimulus to a pure tone |
| `ModulationDepth` | `(1,:) double` nonneg = `1000` | **Peak deviation of instantaneous frequency**, in Hz — not a fraction. `0` also reduces to a pure tone |
| `OnsetPhase` | `(1,:) double` = `0` | Initial carrier phase in **radians** |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform |
| `CalibrationType` | `"filter"` | Calibrated through the equalization filter, not a single tone-LUT point — the instantaneous frequency moves across the band, so no one LUT entry describes it |
| `Normalization` | `"absmax"` | Scaled to unit peak before calibration |

### Variant axes

`UserProperties` is
`["SoundLevel","Duration","WindowDuration","ApplyWindow","CarrierFrequency","ModulationFrequency","ModulationDepth","OnsetPhase"]`.

## Synthesis

The instantaneous frequency is `f(t) = f_c + D·sin(2π f_m t)`, and the waveform is the sine of the
*integral* of `2π f(t)`:

```
φ(t) = 2π f_c t − (D/f_m)·cos(2π f_m t) + (D/f_m) + φ₀
x(t) = sin(φ(t))
```

```matlab
if fm == 0 || fd == 0
    phase = 2*pi*fc*t + onsetPhase;              % degenerate: a pure tone
else
    phase = 2*pi*fc*t - (fd/fm)*cos(2*pi*fm*t) + (fd/fm) + onsetPhase;
end
obj.Signal = sin(phase);

obj.apply_normalization;   % absmax
obj.apply_calibration;     % equalization filter
obj.apply_gate;
```

> 🔑 **The coefficient is `D/f_m`, not `2π D/f_m`.** Differentiating
> `−(D/f_m)·cos(2π f_m t)` gives `2π D·sin(2π f_m t)`, which already carries the `2π` needed to
> match `2π f(t)`. Adding another factor of `2π` is the classic way to end up with a deviation
> `2π` times larger than the one requested. The `+(D/f_m)` term is the integration constant that
> makes `φ(0) = OnsetPhase`.

The zero-modulation branch exists so that `ModulationFrequency = 0` is a usable variant value rather
than a division by zero.

## GUI metadata

| Field | Label | Format | Limits |
|---|---|---|---|
| `CarrierFrequency` | Carrier Freq | `%.1f Hz` | `[1 80000]` |
| `ModulationFrequency` | FM Rate | `%.2f Hz` | `[0 40000]` |
| `ModulationDepth` | FM Depth (Hz) | `%.1f Hz` | `[0 20000]` |
| `OnsetPhase` | Onset Phase | `%.3f rad` | — |

## Usage

```matlab
f = stimgen.FMtone('CarrierFrequency', 8000, 'ModulationFrequency', 5, ...
                   'ModulationDepth', 2000, 'Duration', 1);
f.update_signal;
f.plot_spectrogram          % the sweep is what you want to see, not the waveform

% An FM-depth series at a fixed rate
f.ModulationDepth = [0 250 500 1000 2000 4000];
f.VariantSelectionMode = "ShuffleUniform";
```

## See also

- [stimgen.Tone](stimgen.Tone-Class-Reference) — the unmodulated case
- [stimgen.SweptSine](stimgen.SweptSine-Class-Reference) — a monotonic sweep rather than a periodic one
- [stimgen.StimType](stimgen.StimType-Class-Reference), [Stimulus Types](Stimulus-Types)
- [Class Reference](Class-Reference)
