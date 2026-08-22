# 🔊 `stimgen.Noise` Class Reference

Band-limited Gaussian noise — [+stimgen/Noise.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/Noise.m).

This page is the class card. For the base-class lifecycle every stimulus shares, read
[stimgen.StimType](stimgen.StimType-Class-Reference); for the catalog side by side,
[Stimulus Types](Stimulus-Types).

`Noise` is the only stimulus that is also a **base class**: `AMnoise` and `AttackModNoise` inherit
their carrier from it.

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    class Noise {
        +HighPass
        +LowPass
        +FilterOrder
        +digFilter
        +IsMultiObj$
        +CalibrationType$
        +Normalization$
        +update_signal()
        +update_digFilter(highPass, lowPass)
        #propMeta()
    }
    StimType <|-- Noise
    Noise <|-- AMnoise
    Noise <|-- AttackModNoise
```

## Inheritance

```matlab
classdef Noise < stimgen.StimType
```

## Properties

`SetObservable, AbortSet` — assignment regenerates `Signal`.

| Property | Type / default | Role |
|---|---|---|
| `HighPass` | `(1,:) double` nonneg = `500` | Lower band edge in Hz. Vectorizable |
| `LowPass` | `(1,:) double` nonneg = `20000` | Upper band edge in Hz. Vectorizable |
| `FilterOrder` | `(1,1) double` positive integer = `40` | FIR order handed to `designfilt`. Scalar only |
| `digFilter` | `digitalFilter` | The band-pass FIR itself. Its setter **asserts** the value is a `designfilt` object |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform |
| `CalibrationType` | `"filter"` | Calibrated through the equalization FIR rather than a single-frequency LUT point |
| `Normalization` | `"rms"` | Noise is scaled by its rms, not its peak — the right reference for a broadband signal whose peak is a sample of chance |

### Variant axes

`UserProperties` is `["SoundLevel","Duration","WindowDuration","ApplyWindow","HighPass","LowPass"]`.

## Synthesis

```matlab
y = randn(numel(obj.Time), 1);
obj.update_digFilter(highPass, lowPass);   % designfilt('bandpassfir', ...)
y = filter(obj.digFilter, y);
obj.Signal = y';

obj.apply_normalization;   % rms
obj.apply_calibration;     % equalization filter
obj.apply_gate;
```

`update_digFilter(highPass, lowPass)` is public and redesigns the FIR at the current `Fs`. Called
with no arguments it reads the currently selected band edges:

```matlab
obj.digFilter = designfilt('bandpassfir', ...
    'FilterOrder',      obj.FilterOrder, ...
    'CutoffFrequency1', highPass, ...
    'CutoffFrequency2', lowPass, ...
    'SampleRate',       Fs);
```

> ⚠️ **`LowPass` must exceed `HighPass`.** `update_signal` raises
> `stimgen:Noise:InvalidBand` otherwise, rather than letting `designfilt` fail with a message about
> cutoff ordering.

Each call to `update_signal` draws a **fresh** `randn` token. Two successive generations of the same
parameters are different noise; this is deliberate, and it is why a bank that must present an
identical token every trial has to hold the waveform rather than the parameters.

## GUI metadata

| Field | Label | Format | Limits |
|---|---|---|---|
| `HighPass` | High Pass Fc | `%.1f Hz` | `[100 40000]` |
| `LowPass` | Low Pass Fc | `%.1f Hz` | `[100 40000]` |

`FilterOrder` and `digFilter` are absent from `propMeta` — the first is a design detail, the second
is bulk state.

## Usage

```matlab
n = stimgen.Noise('HighPass', 2000, 'LowPass', 16000, 'Duration', 0.5);
n.update_signal;
n.plot_spectrogram

% Band-edge variants
n.HighPass = [500 1000 2000 4000];
n.LowPass  = [4000 8000 16000 32000];
n.VariantCombinationMode = "PairwiseStrict";   % four bands, not sixteen
n.get_variant_info
```

## See also

- [stimgen.StimType](stimgen.StimType-Class-Reference) — the base class and the signal pipeline
- [stimgen.AMnoise](stimgen.AMnoise-Class-Reference), [stimgen.AttackModNoise](stimgen.AttackModNoise-Class-Reference) — the two modulated descendants
- [Stimulus Types](Stimulus-Types), [Working with Variants](Working-with-Variants)
- [Calibrating Your Rig](Calibrating-Your-Rig) — designing the equalization filter this class is calibrated through
- [Class Reference](Class-Reference)
