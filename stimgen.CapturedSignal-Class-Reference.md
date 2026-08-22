# 🔬 `stimgen.CapturedSignal` Class Reference

A recorded waveform wearing the `StimType` interface —
[+stimgen/@CapturedSignal/CapturedSignal.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40CapturedSignal/CapturedSignal.m).

This page is the class card. For what produces one, read
[stimgen.SpotCheck](stimgen.SpotCheck-Class-Reference) and
[Spot-Checking a Stimulus](Spot-Checking-a-Stimulus).

Everything else in `+stimgen` synthesizes a signal from parameters. This carries one that was
already **measured** — a microphone record — so that the tools built around `StimType` can read it.
[`stimgen.StimInspector`](stimgen.StimInspector-Class-Reference) is the reason it exists: the
inspector characterizes a `stimgen.StimType`, and a recording that arrives as a bare vector cannot
be handed to it. Wrapping the vector is a great deal less invasive than teaching the inspector a
second kind of input, and it buys `plot`, `play` and `plot_spectrogram` for free.

## Class diagram

```mermaid
classDiagram
    direction LR
    class StimType {
        <<abstract>>
        +Signal
        +Duration
        +Fs
        +plot()
        +play()
        +plot_spectrogram()
    }
    class CapturedSignal {
        +Waveform
        +SourceLabel
        +Provenance
        +IsMultiObj$
        +CalibrationType$
        +Normalization$
        +update_signal()
        +duration_s()
        +current_parameter_summary()
        #onPropertyChanged(src, event)
        #propMeta()
        -sync_duration_(newDur)
    }
    class SpotCheck {
        +Recording
        +run()
    }
    class StimInspector {
        +set_source(stimObj, label)
    }
    StimType <|-- CapturedSignal
    SpotCheck ..> CapturedSignal : wraps each record
    CapturedSignal ..> StimInspector : handed to
```

## Inheritance

```matlab
classdef CapturedSignal < stimgen.StimType
```

> 🔑 **It lives in a class folder (`@CapturedSignal/`) rather than as a loose `+stimgen/*.m`
> file, despite being one short file.** `stimgen.StimType.list()` globs only the loose files, so a
> class in a folder is never offered in a stimulus dropdown — and a recording is not a stimulus.
> Self-excluding by construction beats a name someone has to remember to add to the exclusion list.

## Properties

| Property | Type / default | Role |
|---|---|---|
| `Waveform` | `(1,:) double` real = `[]` | **The captured record, in volts.** `SetObservable, AbortSet`, so assigning a new record refreshes `Signal` and any attached plot through the base class's listener |
| `SourceLabel` | `(1,1) string` = `""` | What was played to produce the record. Free text; read by the inspector header and the SpotCheck result file |
| `Provenance` | `(1,1) struct` = `struct()` | Whatever the capturing code wants recorded — conduction delay, noise floor, the stimulus that drove it. **Never parsed here**; carried so a record and the circumstances it was taken under do not become separated |

### Constants

| Constant | Value | Why |
|---|---|---|
| `IsMultiObj` | `false` | One record |
| `CalibrationType` | `"none"` | **Deliberately outside the LUT families**, so a stray `apply_calibration` call could not silently pick one |
| `Normalization` | `"absmax"` | Declared because the base class requires it, and **unreachable** — `update_signal` never calls `apply_normalization` |

`ApplyCalibration` and `ApplyWindow` both default to `false`, and neither is offered in the generated
panel.

## Nothing is done to the samples

`update_signal` copies `Waveform` into `Signal` and stops: no normalization, no gate, no calibration
voltage.

```matlab
function update_signal(obj)
    if ~obj.variantCycleActive_
        obj.call_update_signal_with_variant_cycle_();
        return
    end

    y = reshape(obj.Waveform, 1, []);
    if isempty(y)
        obj.Signal = [];       % no-op, not an error
        return
    end
    obj.sync_duration_(numel(y) ./ double(obj.selected_value("Fs")));
    obj.Signal = y;
end
```

> ⚠️ **That is the entire point.** A recording is evidence, and the measured amplitude in volts is
> the evidence; a class that renormalized it would destroy the one number the capture was made to
> obtain.

The empty case is a no-op rather than an error because a bare `stimgen.CapturedSignal` is constructed
before it has a record, and the GUIs build a panel and a signal plot immediately.

## `Duration` is derived

`Duration` follows the record, exactly as [`stimgen.SoundFile`](stimgen.SoundFile-Class-Reference)
derives it from the selected file, so `Time`, `N` and `Signal` always agree. The write happens inside
`update_signal` behind the `syncingDuration_` guard, and `onPropertyChanged` is overridden to
suppress the listener for that one write:

```matlab
function onPropertyChanged(obj, src, event)
    if obj.syncingDuration_ && ~isempty(src) && string(src.Name) == "Duration"
        return
    end
    onPropertyChanged@stimgen.StimType(obj, src, event);
end
```

`propMeta` removes `Duration`, `WindowDuration`, `ApplyWindow`, `ApplyCalibration` and `SoundLevel`
from the inherited set. There are no parameters of its own to edit: **every one would be a request
to alter evidence.**

## Not a persistence format

`Waveform` is deliberately **absent from `UserProperties`**. A vector there would be read as a
variant axis and expanded into one combination per sample — a million samples, a million
combinations. The cost is that the record does not survive `toStruct`/`fromStruct` or a `.spl` bank.

> 🔑 **Overriding `is_non_vectorizable_property_` instead does not work.** That path *errors* on a
> non-scalar value rather than passing it through. Leaving the property out of `UserProperties` is
> the only shape that works, and this class is documented as a **session object** rather than a
> persistence format because of it.

To save a capture with the provenance that makes it worth keeping, use
[`stimgen.SpotCheck.save_results`](stimgen.SpotCheck-Class-Reference).

## Methods

| Method | Role |
|---|---|
| `CapturedSignal(waveform, fs, Name, Value, ...)` | Construct. Defaults are prepended to `varargin`, per the package-wide rule, so a caller's pair still wins |
| `update_signal()` | Publish the record as `Signal`, untouched |
| `duration_s()` | `numel(Waveform)/Fs` |
| `current_parameter_summary()` | Leads with *what was captured* — there are no parameters to report, because nothing was generated from any |

The constructor calls `update_signal` itself when handed a waveform. The base constructor assigns
properties **before** it attaches listeners, so nothing would otherwise publish the record into
`Signal`, and a carrier handed a waveform that then reports an empty `Signal` is a trap. A
synthesized stimulus has a reason to defer — its parameters are still being set — and this has none.

## Usage

```matlab
c = stimgen.CapturedSignal(micRecord, 48000, SourceLabel="4 kHz tone");
stimgen.StimInspector(c, c.SourceLabel);

c.duration_s
c.current_parameter_summary
% "Recording of 4 kHz tone, 9600 samples (200.0 ms) at 48000 Hz"

% Provenance is carried, never parsed
c.Provenance = struct('conduction_delay_s', 1.2e-3, 'noise_floor_db', 18.4);
```

## See also

- [stimgen.SpotCheck](stimgen.SpotCheck-Class-Reference) — what produces these, and `save_results`
- [stimgen.StimInspector](stimgen.StimInspector-Class-Reference) — what reads them
- [stimgen.StimType](stimgen.StimType-Class-Reference) — the interface it wears, and why `UserProperties` matters
- [stimgen.SoundFile](stimgen.SoundFile-Class-Reference) — the nearest relative; it reads rather than synthesizes too, but still owns a catalog and a level
- [Spot-Checking a Stimulus](Spot-Checking-a-Stimulus)
- Repo docs: [stimgen_SpotCheck.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SpotCheck.md)
- [Class Reference](Class-Reference)
