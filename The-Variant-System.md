# The Variant System

Developer-level reference. For the user-facing view see
[Working with Variants](Working-with-Variants).

Assigning a vector to a vectorizable user property (declared `(1,:)`) expands the
stimulus into a set of *variant combinations*. The base class owns all of it; subclasses
only have to follow two rules in `update_signal`
([the guard and `selected_value`](The-StimType-Contract#signal-update-lifecycle)).

## Control properties

| Property | Values | Role |
| --- | --- | --- |
| `VariantCombinationMode` | `Cartesian` \| `PairwiseStrict` \| `PairwiseScalarExpand` | How multiple vectorized properties combine into rows |
| `VariantSelectionMode` | `Serial` \| `ShuffleUniform` \| `ShuffleLeastUsed` \| `CustomSelector` | Traversal order over the rows |
| `VariantSelectorClass` / `VariantSelectorConfig` | class name / struct | Delegate used when mode is `CustomSelector` |
| `VariantReselectOnUpdate` | logical | Whether an update cycle re-picks the active row |

Non-vectorizable properties (`Fs`, `ApplyCalibration`, `ApplyWindow`, plus per-class ones
via `is_non_vectorizable_property_`) never become axes; a `(1,:) string` property would —
which is why `SoundFile` hides its path list inside a scalar struct
(`Catalog`) instead of a string array.

## The combination cache

`build_variant_combinations_` materializes the combination table from the current
vectorized property values (`get_variant_source_values_` decides which properties
participate). The table is cached and invalidated by a **signature hash** over the source
values and modes — `refresh_variant_cache_if_needed_` recomputes only when the signature
changes, so repeated updates during playback don't rebuild the table per trial.

`get_variant_info` exposes `NumCombinations`, `ActiveIndex`, and `PropertyNames`; the
per-combination presentation counts stay in the private `variantUseCount_` (used by
`ShuffleLeastUsed`) and are not part of the public surface.

## The update cycle

`call_update_signal_with_variant_cycle_` wraps a subclass's `update_signal` body:

1. `begin_variant_cycle_` — locks the cycle (`variantCycleActive_ = true`) and, when
   `VariantReselectOnUpdate` is set, runs `select_variant_index_` to pick the active row
   per the selection mode.
2. The subclass body runs; every `selected_value(prop)` reads that property's value from
   the active row (scalar), or the property itself when it isn't an axis.
3. `end_variant_cycle_` unlocks.

`set_variant_index(k)` / `step_variant(n)` drive the index explicitly
(`apply_variant_index_and_update_` re-renders with the chosen row).

### Read-safety: the reselect trap

Calling `selected_value()` **outside** a locked cycle *reselects* the active variant when
`VariantReselectOnUpdate` is true (`get_selected_property_value_`). Any code that
refreshes on every edit — inspectors, summaries, logging — must therefore not read
through `selected_value`, or merely *looking* at a stimulus steps it. Patterns used in
the package:

- `StimInspector` derives its time base from `numel(Signal)` and `Fs`, never
  `StimType.Time` (whose getter reads `Duration` through the selector), and shows raw
  property values tagged `(variant)`.
- `SoundFile` exposes `CurrentIndex` / `CurrentLabel` read-only properties that report
  the active row without touching the selector.
- `TORC.dynamic_spectrum` takes its duration from the rendered signal, not the property,
  so analysis cannot advance the index and desynchronize from `Signal`.

## Custom selectors

`VariantSelectionMode = "CustomSelector"` delegates row choice to an instance of
`VariantSelectorClass`, configured by `VariantSelectorConfig` — the hook for adaptive
tracking, blocked designs, and other bespoke orders without touching the base class.

## Interaction with playback wrappers

`StimPlay` (per bank entry) tracks reps/ISI and, for `IsMultiObj` stimuli, selects among
child objects; the stimulus's own variant machinery handles vectorized properties within
one object. `StimPlayer` then schedules across entries. Three independent layers —
entry order, child selection, variant selection — compose without knowing about each
other.
