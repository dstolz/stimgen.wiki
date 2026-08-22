# ▶️ `stimgen.StimPlay` Class Reference

Playback scheduler for one or more `StimType` objects —
[+stimgen/StimPlay.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/StimPlay.m).

This page is the class card. `StimPlay` is the item a bank holds: it wraps a stimulus with the
repetition count, the inter-stimulus interval and the selection order that turn one waveform into a
sequence of presentations. [`stimgen.StimPlayer`](stimgen.StimPlayer-Class-Reference) manages an
array of them.

## Class diagram

```mermaid
classDiagram
    direction LR
    class StimType {
        <<abstract>>
        +Signal
        +Fs
        +Calibration
        +update_signal()
    }
    class StimPlay {
        +StimObj
        +Fs
        +Reps
        +ISI
        +Name
        +DisplayName
        +RepsPresented
        +StimIdx
        +SelectionType
        +Calibration
        +StimOrder
        +Type
        +Signal
        +CurrentStimObj
        +NStimObj
        +StimPresented
        +StimTotal
        +LastStim
        +increment()
        +reset()
        +get_isi()
        +update_signal()
        +toStruct()
        -select_Shuffle()
        -select_Serial()
    }
    class StimPlayer {
        +StimPlayObjs
    }
    StimPlay "1" o-- "1..*" StimType : StimObj
    StimPlayer "1" o-- "0..*" StimPlay : bank
```

## Inheritance

```matlab
classdef (Hidden) StimPlay < handle & matlab.mixin.SetGet
```

`Hidden` for the same reason `StimType` is: nothing enumerates it in a dropdown. `matlab.mixin.SetGet`
gives GUI code the generic `set`/`get` API.

## Properties

`AbortSet, SetObservable`:

| Property | Type / default | Role |
|---|---|---|
| `StimObj` | `(1,:)` stimgen objects | The stimulus, or an array of them. Heterogeneous arrays work because `StimType` is `matlab.mixin.Heterogeneous` |
| `Fs` | `(1,1) double` positive = `1` | Sample rate in Hz. **Its setter writes through to every held stimulus** |
| `Reps` | `(1,1) double` integer = `20` | Repetitions **per stimulus** |
| `ISI` | `(1,2) double` positive = `1` | Inter-stimulus interval **range**, in seconds. Equal endpoints mean a fixed interval |
| `Name` | `(1,1) string` | Short name |
| `DisplayName` | `(1,1) string` | Falls back to a generated summary when empty (below) |
| `RepsPresented` | `(1,:) double` | Per-stimulus presentation counts |
| `StimIdx` | `(1,1) double` integer = `1` | Index of the current stimulus; its getter clamps to `NStimObj` |
| `SelectionType` | `"Shuffle"` \| `"Serial"` = `"Shuffle"` | Order in which the held stimuli are drawn |
| `Calibration` | `(1,1)` | The calibration; **its setter propagates to `StimObj`** |

`SetAccess = private`:

| Property | Role |
|---|---|
| `StimOrder` | Presentation log — the index drawn at each step, `NaN` until presented |

### Dependent

| Property | Returns |
|---|---|
| `Type` | The stimulus class name with the `stimgen.` prefix stripped — `"Tone"`, `"ClickTrain"` |
| `Signal` | `CurrentStimObj.Signal` |
| `CurrentStimObj` | The stimulus `StimIdx` selects |
| `NStimObj` | How many stimuli are held |
| `StimPresented` | `sum(RepsPresented)` |
| `StimTotal` | `Reps * NStimObj` |
| `LastStim` | True when `StimPresented == StimTotal` |

`DisplayName` generates its own text when unset:

```
Name (Type) x20, isi = [1 2] ms
```

— note that **ISI is stored in seconds and rendered in milliseconds here**, the package-wide
convention.

## Selection

`increment()` draws the next stimulus, bumps its count, and appends to `StimOrder`. It returns
immediately once `LastStim` is true, so a bank cannot overrun its total.

| `SelectionType` | `increment` picks |
|---|---|
| `"Shuffle"` | A **random** stimulus among those with the fewest presentations so far |
| `"Serial"` | The **first** stimulus among those with the fewest presentations so far |

Both are least-used policies, which is what keeps the bank balanced at every point in the run rather
than only at the end. They differ only in how a tie is broken.

> 🔑 **This is not the same machinery as `StimType`'s variant selection.** `StimPlay` chooses
> *which stimulus object* to present next; the variant system inside each stimulus chooses *which
> parameter combination* that object generates. A bank of one `Tone` holding four frequencies runs
> its variants through `StimType`, not through here.

## Methods

| Method | Role |
|---|---|
| `increment()` | Advance to the next stimulus per `SelectionType` |
| `reset()` | Regenerate the signal, clear the counts, and reallocate `StimOrder` to `StimTotal` |
| `get_isi()` | One ISI draw — uniform over the `ISI` range, or its single value when the endpoints are equal |
| `update_signal()` | Regenerate every held stimulus |
| `toStruct()` | Serialize, delegating to `StimType.toStruct` and `StimCalibration.toStruct` |

`toStruct` records `Timestamp`, `Name`, `DisplayName`, `Fs`, `Reps`, `ISI`, `RepsPresented`,
`SelectionType`, `StimOrder`, the calibration and the stimuli.

## Why `Fs` is held here as well as on the stimulus

The setter writes the rate through to every held stimulus, but the wrapper keeps its own copy so
that `toStruct` — and any reader of `StimPlay.Fs` — sees the real rate rather than the `1` Hz
placeholder default the property would otherwise carry.

```matlab
function set.Fs(obj, fs)
    obj.Fs = fs;
    for i = 1:obj.NStimObj
        ...StimObj(i).Fs = fs;
    end
end
```

## Usage

```matlab
t  = stimgen.Tone('Frequency', 4000, 'Duration', 0.1);
sp = stimgen.StimPlay(t);
sp.Fs   = 97656.25;
sp.Reps = 50;
sp.ISI  = [0.8 1.2];        % seconds; jittered per presentation
sp.SelectionType = "Shuffle";
sp.reset;

while ~sp.LastStim
    sp.increment;
    y   = sp.Signal;
    isi = sp.get_isi;
    % ... present y, wait isi
end

sp.StimOrder                 % the sequence that was actually run
sp.DisplayName               % "  (Tone) x50, isi = [800 1200] ms"
```

## See also

- [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference) — the bank editor and player that owns an array of these
- [stimgen.StimType](stimgen.StimType-Class-Reference) — the stimulus it wraps, and its own variant cycle
- [The StimPlayer GUI](The-StimPlayer-GUI), [File Formats](File-Formats)
- Repo docs: [stimgen_StimPlay.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimPlay.md)
- [Class Reference](Class-Reference)
