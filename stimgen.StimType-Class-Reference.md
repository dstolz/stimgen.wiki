# 🔊 `stimgen.StimType` Class Reference

Member-by-member reference for the abstract base class every stimulus in the toolbox inherits:
[+stimgen/@StimType/StimType.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimType/StimType.m).

This page is the class card — what is abstract, what is inherited, what the defaults mean. For the
contract in prose read [The StimType Contract](The-StimType-Contract) first; to author a subclass
step by step follow [Adding a New Stimulus Type](Adding-a-New-Stimulus-Type).

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties the base class carries](#properties-the-base-class-carries)
- [Dependent properties](#dependent-properties)
- [The signal pipeline](#the-signal-pipeline)
- [Variant machinery](#variant-machinery)
- [GUI generation](#gui-generation)
- [Serialization](#serialization)
- [Static helpers](#static-helpers)
- [Concrete subclasses](#concrete-subclasses)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `stimgen` package; the diagram drops the prefix. `*` marks an abstract
member, `$` a static one, `#` a protected one.

```mermaid
classDiagram
    direction LR

    class StimType {
        <<abstract>>
        +Calibration
        +UserProperties
        +DisplayName
        +SoundLevel
        +Duration
        +WindowDuration
        +WindowFcn
        +ApplyCalibration
        +ApplyWindow
        +Fs
        +VariantSelectionMode
        +VariantCombinationMode
        +VariantSelectorClass
        +VariantReselectOnUpdate
        +Signal
        +N
        +Time
        +Window
        +StrProps
        +IsMultiObj*
        +CalibrationType*
        +Normalization*
        +update_signal()*
        +toStruct()
        +plot(ax)
        +plot_spectrogram(ax, nfft, overlap, window)
        +play()
        +stop_playback()
        +selected_value(propName)
        +active_variant_values()
        +get_variant_info()
        +set_variant_index(idx)
        +step_variant(step)
        +evalPropertyExpression(prop, text)
        +current_parameter_summary()
        +create_gui(src, event)
        +get_prop_meta()
        +set_gui_handles(handleStruct)
        +notify_gui_changed(prop, value)
        +refresh_gui_widget(prop)
        #apply_normalization()
        #apply_calibration()
        #apply_gate()
        #effective_window_duration_()
        #propMeta()
        #on_gui_changed(prop, value)
        +fromStruct(S)$
        +list()$
        +display_scale(pm, propName)$
        +group_prop_meta(meta)$
        #merge_prop_meta(a, b)$
        #resolve_widget_type(prop, pm, pl)$
    }

    class StimCalibration {
        +Engine
        +CalibrationData
        +compute_adjusted_voltage(type, value, level)
    }

    class StimPlay {
        +StimObj
        +Reps
        +ISI
        +SelectionType
    }

    StimType "1" o-- "1" StimCalibration : Calibration
    StimPlay "1" o-- "1..*" StimType : wraps

    note for StimType "Also inherits handle, matlab.mixin.Heterogeneous, matlab.mixin.Copyable and matlab.mixin.SetGet"
```

The shipped stimuli sit one level under the base class, except the two noise variants that inherit
a carrier from `Noise`:

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    StimType <|-- Tone
    StimType <|-- Noise
    StimType <|-- FMtone
    StimType <|-- SweptSine
    StimType <|-- ClickTrain
    StimType <|-- TORC
    StimType <|-- SoundFile
    StimType <|-- CapturedSignal
    Noise <|-- AMnoise
    Noise <|-- AttackModNoise
```

## Inheritance

```matlab
classdef (Hidden) StimType < handle & matlab.mixin.Heterogeneous & matlab.mixin.Copyable & matlab.mixin.SetGet
```

- **`matlab.mixin.Heterogeneous`** is what lets one `stimgen.StimPlay` hold a tone, a noise and a
  click train in a single array and loop over them.
- **`matlab.mixin.Copyable`** gives `copy()`, which is how a bank duplicates a stimulus without
  aliasing the original's handle.
- **`matlab.mixin.SetGet`** supplies `set(obj,'Prop',val)` / `get(obj,'Prop')`. The constructor uses
  `set` to assign its `Name,Value` pairs — after screening every name itself, because `set` called
  from inside the class would otherwise happily write protected state such as `Signal`.
- The class is `Hidden` because nothing constructs it directly; `stimgen.StimType.list` enumerates
  the concrete subclasses instead.

## What a subclass must define

These are the abstract members. Omitting any one of them makes the subclass unconstructable, which
is the intended failure — it happens at load time, not mid-session.

| Member | Kind | Contract |
|---|---|---|
| `IsMultiObj` | property, `Constant`, `(1,1) logical` | True when the object fronts an array of sub-objects rather than one waveform. Every shipped class is `false` |
| `CalibrationType` | property, `Constant`, `(1,1) string` | `"tone"`, `"click"`, `"filter"`, `"swept_sine"` (or `"none"`). Selects which LUT `apply_calibration` interpolates and which property supplies the lookup key |
| `Normalization` | property, `Constant`, member of `["absmax","max","min","rms"]` | How `apply_normalization` scales the raw waveform before calibration |
| `update_signal()` | method | Synthesize the waveform into `Signal`. **Must open with the variant-cycle guard** (below) |

Every `update_signal` starts the same way:

```matlab
function update_signal(obj)
    if ~obj.variantCycleActive_
        obj.call_update_signal_with_variant_cycle_();
        return
    end
    ...
end
```

> ⚠️ **Inside the body, read vectorizable properties through `obj.selected_value("Frequency")`,
> never `obj.Frequency`.** A user property may hold a vector, and the bare property access returns
> the whole vector rather than the combination currently selected.

## Properties the base class carries

### User parameters — `SetObservable, AbortSet`

Assignment fires `onPropertyChanged`, which regenerates `Signal` and refreshes any attached plot.

| Property | Type / default | Role |
|---|---|---|
| `SoundLevel` | `(1,:) double` = `60` | Requested level in dB SPL when a calibration is applied; otherwise a relative scale |
| `Duration` | `(1,:) double` positive = `0.1` | **Seconds.** GUIs show milliseconds |
| `WindowDuration` | `(1,:) double` nonneg = `0.002` | **Seconds**, total onset + offset gate. A subclass may reinterpret the unit — see `effective_window_duration_` |
| `WindowFcn` | `(1,1) string` = `"cos2"` | `""` for a rectangular gate, `"cos2"` for raised cosine (`hann`), or any window function name resolvable by `feval` |
| `ApplyCalibration` | `(1,1) logical` = `true` | Non-vectorizable |
| `ApplyWindow` | `(1,1) logical` = `true` | Non-vectorizable |
| `Fs` | `(1,1) double` positive = `97656.25` | Sample rate in Hz. Non-vectorizable — the whole bank plays through one converter |
| `VariantSelectionMode` | `"Serial"` \| `"ShuffleUniform"` \| `"ShuffleLeastUsed"` \| `"CustomSelector"` | How the next combination is chosen |
| `VariantCombinationMode` | `"Cartesian"` \| `"PairwiseStrict"` \| `"PairwiseScalarExpand"` | How vectorized properties cross |
| `VariantSelectorClass` | `(1,1) string` = `""` | Class name instantiated when the selection mode is `"CustomSelector"` |
| `VariantSelectorConfig` | `(1,1) struct` | Passed to that selector |
| `VariantReselectOnUpdate` | `(1,1) logical` = `true` | Whether a bare `update_signal` advances the variant cycle |

### Identity and persistence — plain public

| Property | Type / default | Role |
|---|---|---|
| `Calibration` | `(1,1) stimgen.StimCalibration` | The calibration this stimulus reads its drive voltage from. Assigning it propagates to `MultiObjects` when `IsMultiObj` |
| `UserProperties` | `(1,:) string` | **The property list that defines both serialization and the variant axes.** A subclass sets it in its constructor |
| `DisplayName` | `(1,1) string` = `"undefined"` | Human-readable name shown in GUIs |

> 🔑 **`UserProperties` does double duty.** `toStruct`/`fromStruct` persist exactly the properties it
> names, and `get_variant_source_values_` scans the same list for anything with `numel > 1` and
> treats it as a combination axis. A property holding bulk data — a whole recording — must
> therefore be left out of it, at the cost of not surviving a save/load round trip. See
> [`stimgen.CapturedSignal`](stimgen.CapturedSignal-Class-Reference), which accepts exactly that
> trade.

### Generated output — `SetAccess = protected, SetObservable`

| Property | Type | Role |
|---|---|---|
| `Signal` | `(1,:) double` | The waveform, written by `update_signal`. Observable so a GUI plot follows it |

## Dependent properties

| Property | Returns |
|---|---|
| `N` | `round(Fs * Duration)` for the *selected* variant |
| `Time` | `linspace(0, Duration - 1/Fs, N)` — a row vector in seconds |
| `Window` | The gate vector, length `round(effective_window_duration_ * Fs)` rounded up to even, built from `WindowFcn` |
| `StrProps` | `"Name: value; …"` over `UserProperties`, for compact display |

`N`, `Time` and `Window` all read through `get_selected_property_value_`, so they describe the
active combination rather than a vectorized property's full extent.

## The signal pipeline

**Normalize → calibrate → gate**, uniformly across every subclass:

```matlab
obj.Signal = <synthesized waveform>;
obj.apply_normalization;
obj.apply_calibration;
obj.apply_gate;
```

| Method | What it does |
|---|---|
| `apply_normalization()` | Scales by the subclass's `Normalization` constant (`absmax`, `max`, `min`, `rms`) |
| `apply_calibration()` | When `ApplyCalibration`, interpolates the LUT named by `CalibrationType` and scales the waveform to the resulting voltage |
| `apply_gate()` | When `ApplyWindow`, applies `Window` split evenly across onset and offset |
| `effective_window_duration_()` | The seam that converts `WindowDuration` from the subclass's own unit into seconds. Overridden by [`Tone`](stimgen.Tone-Class-Reference) for its `WindowMethod` |

> ⚠️ **Calibration must come before gating.** `apply_calibration` renormalizes before scaling to the
> LUT voltage, which would undo a ramp applied first. A subclass that reorders these silently
> produces ungated output.

`temporarilyDisableSignalMods` (protected) is what lets `AMnoise` and `AttackModNoise` call
`update_signal@stimgen.Noise` for a carrier without the carrier normalizing, calibrating and gating
itself on the way out.

## Variant machinery

Assigning a vector to any property named in `UserProperties` expands it into variant combinations.

| Method | Role |
|---|---|
| `selected_value(propName)` | The scalar value for this property in the active combination. **Reselects when called outside a variant cycle** — it advances the selection order and bumps the use count |
| `active_variant_values()` | The active combination as a struct, touching no selection state. Use this to *report* what the last waveform was made from |
| `get_variant_info()` | Combination count, current index, use counts |
| `set_variant_index(idx)` | Lock a specific combination and regenerate |
| `step_variant(step)` | Advance by `step` combinations and regenerate |
| `evalPropertyExpression(prop, text)` | Evaluate an expression such as `Frequency*2` against the other properties. **Takes and returns display units** |

Behind them:

| Protected helper | Role |
|---|---|
| `refresh_variant_cache_if_needed_()` | Rebuilds the combination table when the signature hash changes |
| `build_variant_signature_(names, values)` | The hash that invalidates the cache |
| `build_variant_combinations_(names, values)` | Builds the table per `VariantCombinationMode` |
| `select_variant_index_()` | Chooses the next index per `VariantSelectionMode` |
| `get_or_create_variant_selector_()` | Lazily instantiates `VariantSelectorClass` |
| `is_non_vectorizable_property_(prop)` | True for `Fs`, `ApplyCalibration`, `ApplyWindow`. **This path errors on a non-scalar value** rather than passing it through |
| `begin_variant_cycle_()` / `end_variant_cycle_()` | Lock and release the active index around one `update_signal` |

Full treatment: [The Variant System](The-Variant-System) and [Working with Variants](Working-with-Variants).

## GUI generation

GUIs are generated from metadata, never hand-built.

```matlab
m = propMeta(obj)   % protected; the subclass's own fields, merged onto the base's
```

Each field of `m` is a struct describing one property (or one *action*, for a `button`):

| Key | Meaning |
|---|---|
| `label` | Caption, in **display units** |
| `format` | `sprintf` format for numeric fields, in display units. Ignored by vectorizable properties, which render as expression text fields — so the unit has to be in `label` |
| `limits` | `[min max]`, in display units |
| `scale` | Display multiplier; `1000` for a property stored in seconds and shown in ms |
| `widget` | `numeric` \| `text` \| `checkbox` \| `dropdown` \| `button`; inferred from the property class when absent |
| `items` / `itemsData` | Dropdown entries and their underlying values |
| `text` / `callback` | `button` only: caption, and a public no-argument method on the stimulus |
| `group` / `order` | Which section the widget lands in, and where |
| `tooltip` | **Always** `stimgen.util.tooltip(obj, propName)` — the hover string lives in `+stimgen/tooltips.json`, never in the code |

| Method | Role |
|---|---|
| `create_gui(src, event)` | Builds the label+widget grid from `propMeta` |
| `get_prop_meta()` | Public accessor for the protected `propMeta` |
| `set_gui_handles(handleStruct)` | Registers widgets built by a host GUI (this is how `StimPlayer` reuses the metadata) |
| `notify_gui_changed(prop, value)` | Public entry point to the `on_gui_changed` hook |
| `refresh_gui_widget(prop)` | Re-applies `propMeta` to a live widget, its label and its tooltip |
| `on_gui_changed(prop, value)` | **Hook**, protected. Fires for GUI edits only, so programmatic assignment and `fromStruct` are unaffected |
| `interpret_gui`, `update_handle_value` | Widget → property and property → widget |

> 🔑 **A property whose units depend on another property overrides its own `propMeta` entry and
> implements `on_gui_changed`.** Widgets already on screen were built from the old metadata, so the
> subclass has to call `refresh_gui_widget` to retitle and rescale them. `Tone.WindowMethod` is the
> worked example.

**Two generators must both learn any new widget type**:
[@StimType/create_gui.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimType/create_gui.m)
and
[@StimPlayer/on_bank_selection_changed.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimPlayer/on_bank_selection_changed.m),
which re-implements `resolve_widget_type` as a local function because the static is protected. Both
wire `ValueChangedFcn` across the widgets they build, so a widget without that callback — a
`uibutton` — has to be excluded there.

## Time is seconds in the object, milliseconds in the GUI

`Duration`, `WindowDuration`, `ClickDuration`, `OnsetDelay` and `ISI` are stored in seconds and used
that way by every signal computation and by `toStruct`/`fromStruct`. The factor is declared per
property as `'scale', 1000` and read back through `stimgen.StimType.display_scale(pm)`;
`displayValue = propertyValue * scale`.

`build_expression_context_` returns display units, so `evalPropertyExpression` both takes and returns
milliseconds. **Every caller divides by the scale before assigning** — that single division is the
only conversion in the codebase, so do not add another.

## Serialization

| Method | Role |
|---|---|
| `toStruct()` | Serializes the properties named in `UserProperties`, plus the core base-class set and the `Calibration` |
| `fromStruct(S)` (static) | Reconstructs the object, dispatching on the recorded class name |

> ⚠️ **A subclass property missing from `UserProperties` will not survive a round trip** — not
> through `toStruct`/`fromStruct`, and not into a `.spl` bank. See [File Formats](File-Formats).

## Static helpers

```matlab
obj      = stimgen.StimType.fromStruct(S);
names    = stimgen.StimType.list();                 % {'AMnoise','ClickTrain',...}
scale    = stimgen.StimType.display_scale(pm, propName);
sections = stimgen.StimType.group_prop_meta(meta);
```

- **`list`** globs `*.m` in `+stimgen/` and filters out a hardcoded exclusion list
  (`StimType.m`, `StimPlay.m`, `donotsavedatafcn.m`, `multiTone.m`, `HardwareHost.m`) plus anything
  containing `Calib`. A new stimulus file in that folder is offered in GUI dropdowns automatically.
  **The glob reaches only loose files**, which is why a `StimType` subclass that must *not* be
  offered as a stimulus goes in a class folder instead — self-excluding by construction beats a name
  someone has to remember to add.
- **`display_scale`** is the one reader of a `propMeta` entry's `scale`, defaulting to `1`.
- **`group_prop_meta`** buckets fields into the ordered display sections both generators lay out.
- **`merge_prop_meta(a, b)`** (protected static) appends `b`'s fields to `a`; a subclass's own entry
  for a name wins. This is what every subclass `propMeta` ends with.
- **`resolve_widget_type`** (protected static) infers a widget from the property's class when the
  metadata does not name one.

## Concrete subclasses

| Subclass | `CalibrationType` | `Normalization` | What it synthesizes |
|---|---|---|---|
| [stimgen.Tone](stimgen.Tone-Class-Reference) | `tone` | `absmax` | Pure sine at `Frequency` |
| [stimgen.Noise](stimgen.Noise-Class-Reference) | `filter` | `rms` | Gaussian noise band-limited by an FIR |
| [stimgen.AMnoise](stimgen.AMnoise-Class-Reference) | inherited | inherited | Sinusoidally amplitude-modulated noise |
| [stimgen.AttackModNoise](stimgen.AttackModNoise-Class-Reference) | inherited | inherited | Ramped/damped attack-modulated noise |
| [stimgen.FMtone](stimgen.FMtone-Class-Reference) | `filter` | `absmax` | Frequency-modulated tone |
| [stimgen.SweptSine](stimgen.SweptSine-Class-Reference) | `swept_sine` | `absmax` | Log-sine or linear chirp |
| [stimgen.ClickTrain](stimgen.ClickTrain-Class-Reference) | `click` | `absmax` | Rectangular click train |
| [stimgen.TORC](stimgen.TORC-Class-Reference) | `filter` | `rms` | Temporally orthogonal ripple combination |
| [stimgen.SoundFile](stimgen.SoundFile-Class-Reference) | `filter` | `rms` | Reads a catalog of sound files rather than synthesizing |
| [stimgen.CapturedSignal](stimgen.CapturedSignal-Class-Reference) | `none` | unreachable | Carries a microphone record; does nothing to the samples |

## Usage

```matlab
t = stimgen.Tone;
t.Frequency  = 4000;
t.SoundLevel = 70;
t.Duration   = 0.2;        % seconds in the object; the GUI shows 200 ms
t.update_signal;
t.plot;
t.play;                    % speaker audition, normalized to unit peak

% Variants: a frequency x level grid
t.Frequency  = [1000 2000 4000 8000];
t.SoundLevel = [50 60 70];
t.VariantSelectionMode = "ShuffleLeastUsed";
info = t.get_variant_info      % 12 combinations

for k = 1:info.NumCombinations
    t.update_signal;                       % advances the cycle
    v = t.active_variant_values;           % reports it without advancing
    fprintf('%.0f Hz @ %.0f dB\n', v.Frequency, v.SoundLevel);
end

% A generated parameter panel, from propMeta alone
t.create_gui;
```

Constructor arguments are `Name,Value` pairs, matched **exactly**, and only publicly settable
properties are accepted — anything else raises rather than being dropped:

```matlab
t = stimgen.Tone('Fs', 48000, 'Frequency', 4000);
t = stimgen.Tone('frequency', 4000);   % errors: stimgen:StimType:unknownProperty
```

> 🔑 **A subclass prepends its defaults to `varargin`, never assigns them after the super call.**
> The constructor assigns pairs in order, so whatever comes last wins; assigning
> `obj.Duration = 1` after `obj@stimgen.StimType(varargin{:})` would silently overwrite a caller's
> `stimgen.ClickTrain('Duration', 0.3)`.

## See also

- [Class Reference](Class-Reference) — every other class in the toolbox, indexed by subsystem
- [The StimType Contract](The-StimType-Contract) — the lifecycle in prose
- [Adding a New Stimulus Type](Adding-a-New-Stimulus-Type) — the authoring recipe
- [The Variant System](The-Variant-System), [Working with Variants](Working-with-Variants)
- [Serialization and Conventions](Serialization-and-Conventions) — `UserProperties`, error identifiers, logging
- [stimgen.StimPlay](stimgen.StimPlay-Class-Reference), [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference) — what wraps a stimulus for playback
- [stimgen.StimCalibration](stimgen.StimCalibration-Class-Reference) — what `Calibration` holds
- Repo docs: [stimgen_StimType.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimType.md), [stimgen_StimTypes.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimTypes.md)
