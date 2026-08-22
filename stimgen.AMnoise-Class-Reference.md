# 🔊 `stimgen.AMnoise` Class Reference

Sinusoidally amplitude-modulated band-limited noise —
[+stimgen/AMnoise.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/AMnoise.m).

This page is the class card. For the carrier it modulates read
[stimgen.Noise](stimgen.Noise-Class-Reference); for the base-class lifecycle,
[stimgen.StimType](stimgen.StimType-Class-Reference).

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
        +update_signal()
    }
    class AMnoise {
        +AMDepth
        +AMRate
        +OnsetPhase
        +EnvelopeOnly
        +ApplyViemeisterCorrection
        +update_signal()
        #propMeta()
    }
    StimType <|-- Noise
    Noise <|-- AMnoise
```

## Inheritance

```matlab
classdef AMnoise < stimgen.Noise
```

`IsMultiObj`, `CalibrationType` (`"filter"`) and `Normalization` (`"rms"`) are all inherited from
`Noise` — the constant block is present but empty, with the inherited values noted in comments.

The constructor overrides one base default:

```matlab
obj = obj@stimgen.Noise('DisplayName', 'AM Noise', ..., 'Duration', 1, varargin{:});
```

1 s rather than the base 100 ms, because a modulation rate of a few Hz needs a stimulus long enough
to contain several cycles. A caller's `'Duration'` still wins — it arrives after this one.

## Properties

`SetObservable, AbortSet` — assignment regenerates `Signal`. Everything from
[`Noise`](stimgen.Noise-Class-Reference) applies as well.

| Property | Type / default | Role |
|---|---|---|
| `AMDepth` | `(1,:) double` in `[0 1]` = `1` | Modulation depth *m*. Vectorizable |
| `AMRate` | `(1,:) double` positive = `5` | Modulation frequency in Hz. Vectorizable |
| `OnsetPhase` | `(1,:) double` = `180` | Modulator phase in **degrees**. 180° starts the envelope at its trough. Vectorizable |
| `EnvelopeOnly` | `(1,1) logical` = `false` | Emit the modulator itself instead of the modulated carrier — for inspecting the envelope |
| `ApplyViemeisterCorrection` | `(1,1) logical` = `true` | Compensate the depth-dependent rms gain (below) |

### Variant axes

`UserProperties` is
`["SoundLevel","Duration","WindowDuration","ApplyWindow","HighPass","LowPass","AMDepth","AMRate","OnsetPhase","EnvelopeOnly","ApplyViemeisterCorrection"]`.

## Synthesis

The carrier is produced by calling the superclass, with signal modifications suppressed so the noise
does not normalize, calibrate and gate itself on the way out:

```matlab
obj.temporarilyDisableSignalMods = true;
update_signal@stimgen.Noise(obj);
noise = obj.Signal;
obj.temporarilyDisableSignalMods = false;
```

Then the modulator, `A(t) = 1 + m·sin(2π f_m t)` normalized to `[1-m, 1]`:

```matlab
am = cos(2*pi*amRate*obj.Time + deg2rad(onsetPhase));
am = (am + 1)./2;                     % [0 1]
am = am .* amDepth + 1 - amDepth;     % [1-m 1]

if obj.ApplyViemeisterCorrection
    am = am .* sqrt(1/(amDepth^2/2 + 1));
end

if obj.EnvelopeOnly
    obj.Signal = am;
else
    obj.Signal = noise .* am;
end

obj.apply_normalization;   % rms
obj.apply_calibration;
obj.apply_gate;
```

### The Viemeister correction

Multiplying a carrier by a modulator of depth *m* raises its mean power by `1 + m²/2`. Without
compensation an AM detection threshold measured against depth would be confounded with a level
change, because deepening the modulation makes the sound louder as well as modulated. The factor
`sqrt(1/(m²/2 + 1))` removes exactly that, so depth varies while the long-term rms does not.

Leave it on for psychophysics. Turn it off only when reproducing a stimulus specified without it.

## GUI metadata

| Field | Label | Format | Limits |
|---|---|---|---|
| `AMDepth` | AM Depth | `%.2f` | `[0 1]` |
| `AMRate` | AM Rate | `%.1f Hz` | `[0.1 500]` |
| `OnsetPhase` | Onset Phase | `%.1f deg` | — |
| `EnvelopeOnly` | Envelope Only | checkbox | — |
| `ApplyViemeisterCorrection` | Viemeister Correction | checkbox | — |

## Usage

```matlab
a = stimgen.AMnoise('AMRate', 10, 'AMDepth', 0.5, 'HighPass', 1000, 'LowPass', 20000);
a.update_signal;
a.plot

% A depth series for a modulation-detection task
a.AMDepth = [0 0.1 0.2 0.4 0.8 1];
a.VariantSelectionMode = "ShuffleLeastUsed";

% Look at the modulator alone
a.EnvelopeOnly = true;
a.update_signal; a.plot
```

## See also

- [stimgen.Noise](stimgen.Noise-Class-Reference) — the carrier, and where the band edges live
- [stimgen.AttackModNoise](stimgen.AttackModNoise-Class-Reference) — the ramped/damped sibling
- [stimgen.StimType](stimgen.StimType-Class-Reference), [Stimulus Types](Stimulus-Types)
- [Class Reference](Class-Reference)
