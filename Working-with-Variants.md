# Working with Variants

A *variant* is one member of a family of related stimuli defined by a single stimulus
object. Assigning a **vector** to a stimulus property expands it into variants:

```matlab
t = stimgen.Tone;
t.Frequency  = [1000 2000 4000 8000];   % 4 variants
t.SoundLevel = [50 60 70];              % crossed -> 12 variants
t.get_variant_info                      % NumCombinations = 12
```

In the GUIs, any vectorizable parameter renders as an expression text field — type
`[1000 2000 4000]`, `1000*2.^(0:3)`, or `logspace(3,4,10)` directly into the field.
This replaces the older `multiTone` class: one `Tone` object *is* a frequency × level
grid.

Variants work identically for every stimulus type — noise bands, click rates, and
sound-file indices are all valid variant axes (as are graph parameters like
`Osc1_Frequency = [1000 2000]` on the pre-release [Patch](The-Patch-Editor) type).

## Combination modes

`VariantCombinationMode` controls how *multiple* vectorized properties combine:

| Mode | Behavior |
| --- | --- |
| `Cartesian` (default) | Full grid — every value of each property against every value of the others. `[1k 2k 4k]` × `[50 60 70]` → 12 combinations. |
| `PairwiseStrict` | Element-wise pairing — all vectorized properties must have the **same length**; combination *k* takes the *k*-th element of each. 3 frequencies + 3 levels → 3 combinations. |
| `PairwiseScalarExpand` | Like pairwise, but scalar-or-length-N is allowed; scalars repeat. |

## Selection modes

`VariantSelectionMode` controls the order in which combinations are presented as the
stimulus is repeatedly updated (e.g., on every trial during playback):

| Mode | Behavior |
| --- | --- |
| `Serial` | Steps through combinations in order, wrapping around. |
| `ShuffleUniform` | Uniform random choice each time. |
| `ShuffleLeastUsed` | Random among the least-presented combinations — keeps counts balanced. |
| `CustomSelector` | Delegates to a user-supplied selector class (`VariantSelectorClass` / `VariantSelectorConfig`). |

A fourth control, **Reselect Variant Each Update** (`VariantReselectOnUpdate`, on by
default), decides whether every `update_signal` advances the cycle or the current
combination is held.

In the StimPlayer's parameter editor these controls live in the **Variant** section, and
the **`<` / `>` buttons in the bank panel** (or the left/right arrow keys) let you
preview each combination — the `Combo: n / m` label between them shows where you are.

## Inspecting and driving variants from code

```matlab
info = t.get_variant_info;      % NumCombinations, ActiveIndex, PropertyNames
t.set_variant_index(5);         % jump to combination 5
t.step_variant(1);              % advance by one (respecting the selection mode)
t.selected_value("Frequency")   % the scalar value active in the current combination
```

`t.current_parameter_summary` returns a one-line description of the active combination —
the same text the StimPlayer shows above its signal plot.

## Non-vectorizable properties

A few properties are global to the object and never expand into variants: `Fs`,
`ApplyCalibration`, `ApplyWindow`, and (per class) things like `Noise.FilterOrder` or
`Tone.WindowMethod`. The GUI renders these as plain numeric/checkbox/dropdown widgets
rather than expression fields.

## Interaction with playback

During playback each bank entry steps its own variant cycle: **Reps** in the
[StimPlayer](The-StimPlayer-GUI) is the number of presentations of that bank *entry*
(the variants are stepped within them, not multiplied by them), and the player logs
which combination was presented on each trial. Shuffling across bank entries
(the player's **Order** control) is independent of shuffling *within* a stimulus (its
`VariantSelectionMode`) — the two compose.

## See also

- [The Variant System](The-Variant-System) — developer-level details (combination cache,
  selection internals, custom selectors)
- [Stimulus Types](Stimulus-Types) — which properties of each class are vectorizable
