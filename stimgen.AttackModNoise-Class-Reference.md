# 🔊 `stimgen.AttackModNoise` Class Reference

Ramped/damped attack-modulated band-limited noise —
[+stimgen/AttackModNoise.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/AttackModNoise.m).

This page is the class card. For the carrier it modulates read
[stimgen.Noise](stimgen.Noise-Class-Reference); for the sinusoidally modulated sibling,
[stimgen.AMnoise](stimgen.AMnoise-Class-Reference).

Where `AMnoise` applies a symmetric sinusoidal envelope, this applies an **asymmetric** one whose
attack and decay are traded against each other by a single parameter `Z` — the ramped/damped
manipulation used to probe temporal asymmetry in perceived duration and loudness.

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
    class AttackModNoise {
        +Z
        +AMDepth
        +AMRate
        +OnsetPhase
        +AddOnOffperiods
        +EnvelopeOnly
        +ApplyViemeisterCorrection
        +update_signal()
        #propMeta()
    }
    StimType <|-- Noise
    Noise <|-- AttackModNoise
```

## Inheritance

```matlab
classdef AttackModNoise < stimgen.Noise
```

`IsMultiObj`, `CalibrationType` (`"filter"`) and `Normalization` (`"rms"`) are inherited from
`Noise`. The constructor overrides `Duration` to 1 s for the same reason `AMnoise` does — a few-Hz
envelope needs room for several periods.

## Properties

`SetObservable, AbortSet`. Everything from [`Noise`](stimgen.Noise-Class-Reference) applies as well.

| Property | Type / default | Role |
|---|---|---|
| `Z` | `(1,:) double` in `[-1 1]` = `0.4` | **Ramped/damped shape.** Positive is damped (sharp attack, slow decay); negative is ramped (the time-reverse). Magnitude sets how extreme the asymmetry is. Vectorizable |
| `AMDepth` | `(1,:) double` in `[0 1]` = `1` | Depth used by the Viemeister correction. Vectorizable |
| `AMRate` | `(1,:) double` positive = `5` | Envelope repetition rate in Hz; the envelope period is `1/AMRate`. Vectorizable |
| `OnsetPhase` | `(1,1) double` = `0` | Degrees. Scalar only on this class |
| `AddOnOffperiods` | `(1,1) logical` = `false` | Rotate the envelope so the stimulus begins and ends at an envelope peak, adding a partial period at each end |
| `EnvelopeOnly` | `(1,1) logical` = `false` | Emit the envelope alone; the carrier is not even generated |
| `ApplyViemeisterCorrection` | `(1,1) logical` = `true` | The same `sqrt(1/(m²/2+1))` rms compensation `AMnoise` applies |

### Variant axes

`UserProperties` is
`["SoundLevel","Duration","WindowDuration","ApplyWindow","HighPass","LowPass","AMDepth","AMRate","Z","EnvelopeOnly","ApplyViemeisterCorrection"]`.

`OnsetPhase` and `AddOnOffperiods` are deliberately **not** in the list — they neither vary nor
persist.

## Synthesis

One envelope period is built on a normalized time axis and then tiled:

```matlab
period = 1/amRate;
t  = linspace(0, 1, round(period*obj.Fs));
am = t.^(1-abs(z)) .* (1-t);          % asymmetric single-period envelope

if z < 0, am = fliplr(am); end        % ramped is the time-reverse of damped

am = am ./ max(am);
am = repmat(am, 1, ceil(obj.Duration/period));
am = <trimmed or zero-padded to obj.N>;
```

The exponent `1-|Z|` is what moves the envelope's peak: at `Z = 0` the shape is the symmetric
`t(1-t)` parabola, and as `|Z|` approaches 1 the peak migrates toward the onset, giving the sharp
attack and long decay of a damped sound. `fliplr` at negative `Z` produces the ramped mirror image,
which has identical long-term spectrum and energy and differs only in temporal direction — that
pairing is the point of the stimulus.

Then, as everywhere else in the package:

```matlab
if obj.ApplyViemeisterCorrection
    am = am .* sqrt(1/(amDepth^2/2 + 1));
end

obj.Signal = <am, or noise .* am>;
obj.apply_normalization;   % rms
obj.apply_calibration;
obj.apply_gate;
```

> 🔑 **`EnvelopeOnly` skips carrier generation entirely here**, unlike `AMnoise` which generates the
> carrier and then discards it. The guard is around the `update_signal@stimgen.Noise` call itself.

## GUI metadata

| Field | Label | Format | Limits |
|---|---|---|---|
| `Z` | Z (Ramp/Damp) | `%.3f` | `[-1 1]` |
| `AMDepth` | AM Depth | `%.2f` | `[0 1]` |
| `AMRate` | AM Rate | `%.1f Hz` | `[0.1 500]` |
| `EnvelopeOnly` | Envelope Only | checkbox | — |
| `ApplyViemeisterCorrection` | Viemeister Correction | checkbox | — |

`AddOnOffperiods` and `OnsetPhase` have no widget.

## Usage

```matlab
a = stimgen.AttackModNoise('AMRate', 5, 'Z', 0.8, 'Duration', 1);
a.update_signal;
a.plot

% The ramped/damped pair, matched in every other respect
a.Z = [-0.8 0.8];
a.VariantCombinationMode = "Cartesian";

% Inspect the envelope shape across the Z range
a.EnvelopeOnly = true;
for z = [-1 -0.5 0 0.5 1]
    a.Z = z; a.update_signal; a.plot; hold on
end
```

## See also

- [stimgen.Noise](stimgen.Noise-Class-Reference) — the carrier
- [stimgen.AMnoise](stimgen.AMnoise-Class-Reference) — the symmetric sinusoidal sibling
- [stimgen.StimType](stimgen.StimType-Class-Reference), [Stimulus Types](Stimulus-Types)
- [Class Reference](Class-Reference)
