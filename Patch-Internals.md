# Patch Internals

> [!IMPORTANT]
> **Pre-release feature.** Everything on this page lives on the
> [`feat/patch-composable-stimuli`](https://github.com/dstolz/stimgen/tree/feat/patch-composable-stimuli)
> branch — `+stimgen/@Patch/`, `+stimgen/@PatchEditor/`, and `+stimgen/+components/` do
> not exist on `main` yet.

Developer reference for `stimgen.Patch` (`+stimgen/@Patch/`), the component library
(`+stimgen/+components/`), and how the graph plugs into the rest of the toolbox. User
guide: [The Patch Editor](The-Patch-Editor).

## The model

A Patch is a `StimType` whose signal chain is a graph: **nodes** are
`stimgen.components` objects, and a **connection** routes one node's output into another
node's *parameter* (not merely its input). `Graph` holds topology only — labels, kinds,
canvas positions, connections. Parameter *values* live solely in dynamic properties on
the Patch (below), so there is no second copy to keep in sync.

Rendering: one global timebase (`Fs`, `Duration` from the Patch; every component returns
exactly `N` samples), nodes evaluated in topological order. The package pipeline —
normalize → calibrate → gate — is applied **once, to the output node's waveform**;
individual nodes are never normalized or gated, since a modulator's amplitude is exactly
what carries the information. A patch with no nodes or no output node renders silence
rather than raising: every graph edit regenerates through a property listener, and an
intermediate state must not leave the object unusable.

**Cycles are rejected at assignment time** (`validate_graph_`) — every node renders its
whole buffer at once, so feedback has no meaning. Assignment-time rejection also matters
because render-time errors inside the listener would be
[downgraded to warnings](Serialization-and-Conventions#errors).

## Flattening — graph parameters as dynamic properties

Every component parameter is exposed on the Patch as a dynamic property named
`<NodeLabel>_<ParamName>` (`Osc1_Frequency`), created and destroyed as the graph is
edited (`rebuild_params_`). Because everything in the package addresses properties by
name — `isprop`, dynamic field access — graph parameters become first-class stimulus
parameters *for free*: variants, `toStruct`/`fromStruct`, both GUI generators,
expression fields, StimInspector.

Consequences if you touch this:

- **The separator must stay `_`.** A dot would be stripped by
  `rewrite_qualified_property_refs_` (expression preprocessing) and is not a legal
  identifier or struct fieldname. Node labels must be valid MATLAB identifiers for the
  same reason.
- **`Patch.propMeta` must set `widget` explicitly on every entry** —
  `resolve_widget_type`'s fallback walks `metaclass(obj).PropertyList`, which never
  contains dynamic properties.
- **`create_listeners` only walks `metaclass(obj).PropertyList`**, so `rebuild_params_`
  attaches its own `PostSet` listener to each dynamic property.
- **`Graph` is first in `UserProperties`**: all three restore paths (`fromStruct`,
  `.spl` bank load, `.spatch` load) assign in order, and the nodes must exist before
  their parameter values can be written. (Same pattern as `SoundFile.Catalog`.)

## Connections

Before a mode applies, the source is normalized through its component's **declared**
`nominal_range` (not its measured extremes) into unipolar `u ∈ [0,1]` / bipolar
`b ∈ [−1,1]`, so `Depth` is source-independent. Modes: `Add`, `AM`, `Ring`, `Exp`,
`Gate`, `Direct` (formulas in [The Patch Editor](The-Patch-Editor#connection-modes);
`stimgen.Patch.mode_names()` lists them with formulas). `PowerCompensate` (AM only)
multiplies by `sqrt(1/(Depth²/2+1))` — the Viemeister correction. Multiple connections
into one parameter compose in graph order.

## Level and calibration

`CalibrationType` and `Normalization` are `Abstract, Constant` on StimType and can't vary
per instance, but a patch can contain anything — so like `SoundFile`, Patch declares
constants and overrides the two methods, governed by instance properties:

| Property | Values | Meaning |
| --- | --- | --- |
| `LevelReference` | `absmax` (default) \| `rms` \| `peak` | Normalization reference — use `rms` for noise-based patches |
| `CalibrationMode` | `Filtered` (default) \| `Tone` \| `None` | FIR equalization vs. scalar LUT lookup |
| `AnchorFrequency` | Hz, `0` = auto | `Tone`-mode lookup key; auto = highest-frequency `Oscillator`/`Sweep` feeding the output node (the carrier, not the modulator), falling back to spectral centroid |

## The component contract

Drop a class into `+stimgen/+components/` deriving from
`stimgen.components.Component` — `stimgen.components.list()` discovers it by filename, no
registry:

```matlab
classdef MyThing < stimgen.components.Component
    properties (Constant)
        Kind        = "MyThing";
        Description = "One line for the editor palette";
    end
    methods
        function d = param_defs(~)
            pd = @stimgen.components.Component.pdef;
            d = struct();
            d.Rate      = pd('Rate (Hz)', 10, 'format','%.2f Hz', 'limits',[0 1e6], 'order',10);
            d.Amplitude = pd('Amplitude', 1, 'modulatable',true, 'order',20);
        end
        function y = render(obj, ctx, p)
            y = obj.fit(sin(2*pi*p.Rate*ctx.t) .* obj.expand(p.Amplitude, ctx.N), ctx.N);
        end
    end
end
```

Rules:

- `render` returns exactly `1 × ctx.N`; use `obj.fit` to truncate/zero-pad.
- Each value in `p` is a scalar **or** a full-length vector (a modulated parameter
  arrives as a vector); `obj.expand(value, N)` normalizes.
- Override `nominal_range(obj, p)` when output is not `[-1 1]`, so connections map it
  correctly.
- `pdef` mirrors the `propMeta` schema (`label`, `format`, `limits`, `scale`, `widget`,
  `items`, `itemsData`, `order`) plus `default`, `modulatable`, `doc`. **`items` takes
  single braces** — `pdef` parses with `inputParser`, which does not unwrap a cell the
  way `struct()` does.
- Update the component table in
  [`documentation/stimgen_Patch.md`](https://github.com/dstolz/stimgen/blob/feat/patch-composable-stimuli/documentation/stimgen_Patch.md)
  (feature branch) and [The Patch Editor](The-Patch-Editor#components).

## TORC nodes

The `TORC` component is the composable form of `stimgen.TORC` (same synthesis, same
paper). Differences, all consequences of being a node on a shared timebase:

- **No `Duration` parameter** — the ripple period comes from the patch timebase
  (`T = (N/Fs)/NumPeriods`), so `Duration`/`NumPeriods` decide which ripple rates exist.
  Canonical configuration: `p.Duration = 0.25`, rate band 4–24 Hz.
- **`LowestRate` below the fundamental is clamped up** (with a `vprintf` note) in
  `Range` mode rather than erroring — a node doesn't own the `Duration` an edit
  elsewhere might change. `Explicit` mode still errors per-rate.
- **Output divided by `sqrt(nCarriers)`** — nodes are mixed before any normalization, so
  a resolution knob must not double as a level knob.
- **`Seed = 0` draws fresh phases** (matches `NoiseSource`); `stimgen.TORC` instead
  reseeds on *negative* seeds.

Keep `CalibrationMode = "Filtered"` for TORC patches — there is no single carrier
frequency for `Tone` mode to anchor on.

## Numerical differences vs. the monolithic classes

Two deliberate ones, where the component follows its documented definition rather than
reproducing an original quirk:

- **`PulseTrain` runs the train to the end of the timebase**; `ClickTrain` tiles whole
  periods and silently drops a trailing partial pulse.
- **`Oscillator` FM depth is the actual peak deviation in Hz** — the same convention
  current `FMtone` follows (its phase integral `−(D/Fm)·cos(2πFm·t)` produces the 2π on
  differentiation), so the two agree; no conversion is needed.

## PatchEditor implementation notes

`stimgen.PatchEditor` (`+stimgen/@PatchEditor/`) — worth knowing before changing it:

- **Drags are figure-level** (`WindowButtonDownFcn`/`MotionFcn`/`UpFcn`), hit-tested
  against stored geometry in data units; `disableDefaultInteractivity`,
  `Interactions = []`, and `Toolbar.Visible = 'off'` are required, not cosmetic.
- **Geometry, hit testing, and wire paths are pure static functions**
  (`node_geometry_for_`, `hit_test_at_`, `wire_path_`) — drawing and hit testing share
  `wire_path_`, and the layout is testable headless.
- **Nothing is written to the patch during a drag**; positions/connections apply on
  release, so dragging never re-renders. The canvas fully redraws on each change.
- **The inspector reads the patch's own `propMeta`** keyed by flattened name, so it
  cannot drift from the StimPlayer panel; Duration's field takes the same
  parse-expression ÷ display-scale write path (`set_duration_`).
- **Modal by default** because `StimPlayer` rebuilds its parameter panel as soon as the
  `Edit Graph…` button action returns — the new node set must exist by then. Pass
  `false` as the second argument for a non-modal window (scripting/tests).
- **`.spatch` Load copies values onto the live `obj.Patch` handle** (`Graph` first)
  instead of swapping the object — callers hold that exact handle.
- Node positions are canvas coordinates in `0..1`, top-left corner; layouts stop short of
  the OUT terminal at `x = 0.955`.
