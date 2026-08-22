# 🔊 `stimgen.ClickTrain` Class Reference

Rectangular click-train generator —
[+stimgen/ClickTrain.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/ClickTrain.m).

This page is the class card. For the base-class lifecycle every stimulus shares, read
[stimgen.StimType](stimgen.StimType-Class-Reference).

`ClickTrain` is the class that reads the **click LUT**, whose lookup key is duration rather than
frequency — which is why the calibration GUI keeps click duration on its own axis, in µs.

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    class ClickTrain {
        +Rate
        +Polarity
        +ClickDuration
        +OnsetDelay
        +Truncate
        +ClickInterval
        +IsMultiObj$
        +CalibrationType$
        +Normalization$
        +update_signal()
        #propMeta()
    }
    StimType <|-- ClickTrain
```

## Inheritance

```matlab
classdef ClickTrain < stimgen.StimType
```

The constructor overrides three base defaults, all for the same reason — a click is a transient and
gating one destroys it:

```matlab
obj = obj@stimgen.StimType( ...
    'DisplayName', 'Click Train', ...
    'Duration',    1, ...
    'ApplyWindow', false, ...
    'WindowFcn',   "", ...
    varargin{:});
```

## Properties

`AbortSet, SetObservable` — assignment regenerates `Signal`.

| Property | Type / default | Role |
|---|---|---|
| `Rate` | `(1,:) double` positive = `10` | Clicks per second. Vectorizable |
| `Polarity` | `(1,:) double` in `{-1, 0, 1}` = `1` | `1` positive, `-1` negative, `0` **alternating** — successive clicks flip sign. Vectorizable |
| `ClickDuration` | `(1,:) double` positive = `20e-6` | **Seconds** — 20 µs by default. GUIs show ms. Vectorizable, and the click LUT's lookup key |
| `OnsetDelay` | `(1,:) double` nonneg = `0` | **Seconds** of leading silence. GUIs show ms. Vectorizable |
| `Truncate` | `(1,:) logical` = `false` | When false the train is zero-padded out to `Duration`; when the train is longer than `Duration` it is cut regardless |

### Dependent

| Property | Returns |
|---|---|
| `ClickInterval` | `1/Rate`, in seconds |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform |
| `CalibrationType` | `"click"` | `apply_calibration` interpolates the **click LUT**, keyed on `ClickDuration` |
| `Normalization` | `"absmax"` | Unit peak — the only meaningful reference for an impulsive signal |

### Variant axes

`UserProperties` is
`["SoundLevel","Duration","WindowDuration","ApplyWindow","Rate","Polarity","ClickDuration","OnsetDelay","Truncate"]`.

## Synthesis

One click plus its inter-click silence forms a period, which is then tiled:

```matlab
p = 1/rate;
y = ones(1, round(fs*clickDuration));            % the click
y = [y, zeros(1, round(fs*p) - numel(y))];       % one whole period

n = max(floor(Duration / (numel(y)/fs)), 1);     % whole periods that fit

if polarity == 0
    % alternate: +, -, +, - ...
else
    y = polarity .* y;
    y = repmat(y, 1, n);
end

y = [zeros(1, round(fs*onsetDelay - 1/fs)), y];  % leading silence

% pad out to N, or cut to N
```

Two validations run before anything is allocated, both raising
`stimgen:ClickTrain:ClickDuration:InvalidValue`:

| Condition | Message |
|---|---|
| `ClickDuration > 1/Rate` | *Click duration is too long for the selected click Rate* |
| `round(Fs*ClickDuration) < 1` | *Click duration is less than 1 sample at the current sampling rate* |

> ⚠️ **The second one is a sample-rate trap.** A 20 µs click needs `Fs ≥ 50 kHz` to exist at all. At
> 44.1 kHz it rounds to zero samples and the class refuses rather than emitting silence. Raise `Fs`
> or lengthen the click.

Then, as everywhere:

```matlab
obj.apply_normalization;   % absmax
obj.apply_calibration;     % click LUT at ClickDuration
obj.apply_gate;            % a no-op by default: ApplyWindow is false
```

## GUI metadata

| Field | Label | Widget / format | Limits | Scale |
|---|---|---|---|---|
| `Rate` | Rate | `%.1f Hz` | `[0.1 1e6]` | — |
| `ClickDuration` | Click Duration (ms) | `%.4f ms` | `[0.001 1000]` | `1000` |
| `Polarity` | Polarity | dropdown: *+ Positive* → `1`, *+/- Alternate* → `0`, *- Negative* → `-1` | — | — |
| `OnsetDelay` | Onset Delay (ms) | `%.2f ms` | `[0 10000]` | `1000` |
| `Truncate` | Truncate | checkbox | — | — |
| `Duration` | **Train Duration (ms)** | inherited, retitled | — | `1000` |

`Polarity` is the package's example of `itemsData`: the dropdown shows readable captions while the
property still holds `-1`, `0` or `1`.

`Duration` shows how a subclass retitles an inherited property — only the caption is set here,
because the `ClickTrain` section of `+stimgen/tooltips.json` already overrides the inherited hover
text without any code change.

## Usage

```matlab
c = stimgen.ClickTrain('Rate', 20, 'ClickDuration', 50e-6, 'Duration', 2, 'Fs', 97656.25);
c.update_signal;
c.plot
c.ClickInterval          % 0.05 s

% Alternating polarity, for cancelling the cochlear microphonic in an ABR
c.Polarity = 0;

% A rate series
c.Rate = [5 10 20 40 80];
c.VariantSelectionMode = "Serial";
```

## See also

- [stimgen.StimType](stimgen.StimType-Class-Reference) — the base class and the signal pipeline
- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — `calibrate_clicks`, `refine_clicks`, `test_clicks`
- [Calibrating Your Rig](Calibrating-Your-Rig) — measuring the click LUT this class reads
- [Stimulus Types](Stimulus-Types), [Working with Variants](Working-with-Variants)
- [Class Reference](Class-Reference)
