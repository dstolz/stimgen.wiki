# The StimType Contract

`stimgen.StimType` (abstract, in `+stimgen/@StimType/`) is the base class every stimulus
derives from. It owns the shared properties (`SoundLevel`, `Duration`, windowing, `Fs`),
waveform storage (`Signal`), the [variant system](The-Variant-System), calibration
integration, serialization, plotting/preview, and GUI generation. A subclass supplies a
waveform (`update_signal`) and **three** abstract class constants:

- `IsMultiObj` — whether the class manages child stimulus objects (like `SoundFile`'s
  catalog). Omitting it leaves the subclass abstract and un-instantiable.
- `CalibrationType` — `"tone"` | `"click"` | `"filter"` | `"swept_sine"`; selects which
  calibration LUT `apply_calibration` interpolates and which property supplies the key
  (see [Calibration Internals](Calibration-Internals#calibration-coupling)).
- `Normalization` — `"absmax"` | `"max"` | `"min"` | `"rms"`; how the raw waveform is
  scaled before calibration (in practice, classes use `"absmax"` or `"rms"`).

## Signal update lifecycle

Every subclass's `update_signal` opens with the variant-cycle guard:

```matlab
function update_signal(obj)
    if ~obj.variantCycleActive_
        obj.call_update_signal_with_variant_cycle_();
        return
    end
    % ...generate the waveform...
end
```

Inside the body, read vectorized properties **only** through
`obj.selected_value("Frequency")` — never `obj.Frequency` directly, which may be a
vector. `Fs`, `ApplyCalibration`, and `ApplyWindow` are non-vectorizable
(`is_non_vectorizable_property_`) and safe to read directly.

The pipeline order is fixed, package-wide:

```
raw waveform → apply_normalization → apply_calibration → apply_gate
```

> [!IMPORTANT]
> **Calibration must precede gating**: `apply_calibration` renormalizes the waveform
> before scaling it to the LUT voltage, which would undo an earlier onset/offset ramp.

The base class listens to `SetObservable` property changes and regenerates the signal on
every assignment (`onPropertyChanged`). Two consequences:

- an intermediate object state must never make `update_signal` throw unrecoverably —
  errors raised inside the listener are downgraded to warnings
  ([details](Serialization-and-Conventions#errors));
- expensive intermediate work should be cached on the object (e.g. `Noise` caches its
  `digitalFilter` rather than redesigning per call).

## propMeta — one metadata schema drives everything

`propMeta()` returns a struct describing each user-facing property. A subclass defines
its own entries and merges the base set:

```matlab
m.Frequency = struct('label','Frequency (Hz)', 'format','%.1f Hz', ...
    'limits',[100 40000], 'group','Waveform', 'order',10, ...
    'tooltip','Tone frequency in Hz. Also the calibration lookup key.');
m = stimgen.StimType.merge_prop_meta(m, propMeta@stimgen.StimType(obj));
```

Fields:

| Field | Meaning |
| --- | --- |
| `label` | Caption, **in display units** — vectorizable properties render as expression text fields that ignore `format`, so the unit must be in the label |
| `format`, `limits` | Numeric display format and bounds, **in display units** |
| `scale` | Display scale: `displayValue = propertyValue * scale` (1000 for s→ms) |
| `widget` | Override the inferred widget: `numeric`, `text`, `checkbox`, `dropdown`, `button` |
| `items` / `itemsData` | Dropdown entries |
| `group` / `order` | GUI section (`Waveform` \| `Level` \| `Timing` \| `Variant`, default `Waveform`) and sort key within it |
| `tooltip` | One line of plain hover text, applied to label and widget — every property needs one |
| `text` / `callback` | For `button` entries only — caption and a public no-argument method name |

A `button` entry is an *action*, not a property: its field name is only a widget Tag (see
`SoundFile.BrowseFiles`). A derived/read-only property should be **removed** from
`propMeta` (`rmfield`) rather than shown — there is no read-only widget.

## Display units

Time-valued properties (`Duration`, `WindowDuration`, `ClickDuration`, `OnsetDelay`)
are stored in **seconds** and used that way in all signal math and serialization; GUIs
display and accept **milliseconds** via `'scale', 1000`. (`ISI` follows the same
seconds/ms convention, but it lives on the player, converted at its own edit field.)

Rules that follow:

- `build_expression_context_` returns display units, so `evalPropertyExpression` takes
  *and returns* milliseconds; every caller divides by the scale once before assigning —
  that single division is the only conversion. **Do not add another.**
- Time axes (`plot`, `plot_spectrogram`, the StimPlayer plot, CalibrationGui temporal
  response) are drawn in ms. Exception: the CalibrationGui transfer plot keeps click
  duration in **µs** (that axis is shared with frequency in Hz).
- When a property's *stored* unit varies (not just its display), convert in a computation
  seam — `effective_window_duration_`, called by the `Window` getter — never in
  `update_signal`, which runs repeatedly and would compound an in-place conversion.
  `Tone`'s `WindowMethod` is the worked example.

## GUI generation

`create_gui` reads `propMeta()` and builds a label+widget grid; widget type is inferred
from the property's class unless `widget` overrides it. **Two near-duplicate generators
exist** and must both learn any new widget type:

1. `@StimType/create_gui.m` — the standalone panel.
2. `@StimPlayer/on_bank_selection_changed.m` — the bank editor panel (re-implements
   `resolve_widget_type` locally because the static is protected).

Both wire `ValueChangedFcn` across the widgets they build (buttons are excluded — a
`uibutton` has no such callback), apply tooltips, and register widgets with the stimulus.

![A generated parameter panel titled "Tone": a two-column label-and-widget grid with text fields reading "[1000 2000 4000 8000 16000]" for Frequency and "[50 60 70]" for Sound Level, a numeric field for Onset Phase, checkboxes for Apply Calibration, Apply Window and Reselect Variant Each Update, numeric fields labelled Duration (ms) and Window Duration (ms), and dropdowns for Window Method, Variant Selection and Variant Combination](images/StimType_parameter_panel.png)

*Nothing here was laid out by hand. Every row comes from one `propMeta` entry, and four
things are visible in it at once: the widget type inferred from each property's class; the
`(ms)` suffixes that come from `'scale', 1000`; the base class's variant-policy rows
appended after the subclass's own; and the **expression text fields** that `Frequency` and
`Sound Level` render as because they have been given vectors — which is what makes them
[variant axes](The-Variant-System).*

```matlab
t = stimgen.Tone;
t.Frequency  = [1000 2000 4000 8000 16000];
t.SoundLevel = [50 60 70];
f = uifigure;  p = uipanel(uigridlayout(f, [1 1]), 'Title', 'Tone');
t.create_gui(p);
```

### GUI change hooks

A widget already on screen was built from *previous* metadata. The protected hook
`on_gui_changed(obj, propName, value)` runs after a GUI-driven assignment (only — never
for programmatic assignment or `fromStruct`), and is where a subclass repairs invalidated
widgets by calling `refresh_gui_widget(prop)` — which re-applies the current `propMeta`
entry (label, tooltip, format, limits, value in display units) and is a no-op headless.

Both generators feed the hook: `create_gui` via `interpret_gui`; a host panel (like
StimPlayer's) via `set_gui_handles(handles)` + `notify_gui_changed(prop, value)`. Only
one panel is registered at a time; the latest caller wins.

Worked example: `Tone.WindowMethod` swaps `WindowDuration` between ms / percent /
periods — overriding its `propMeta` entry per mode and re-rendering the live field from
`Tone.on_gui_changed`.

## Useful public API

```matlab
obj.update_signal          % regenerate (usually implicit via listeners)
obj.plot, obj.plot_spectrogram, obj.play
obj.selected_value(prop)   % scalar value of prop in the active variant
obj.current_parameter_summary
obj.toStruct / fromStruct  % serialization (see Serialization and Conventions)
stimgen.StimType.list      % discover available stimulus classes
```

## See also

- [Adding a New Stimulus Type](Adding-a-New-Stimulus-Type) — the recipe that applies this
  contract
- [The Variant System](The-Variant-System)
- [Serialization and Conventions](Serialization-and-Conventions)
