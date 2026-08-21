# Serialization and Conventions

The cross-cutting rules that don't belong to any one class: persistence, error handling,
logging, and repo layout conventions.

## Serialization

`toStruct`/`fromStruct` persist only the properties listed in the instance's
`UserProperties` string array, plus the core base-class set.

> [!WARNING]
> A subclass property missing from `UserProperties` **silently fails to survive a
> save/load round-trip** — the most common way a new feature "works until you reload the
> bank."

Order matters: restore paths assign `UserProperties` in list order, and each assignment
triggers a regeneration through the property listeners. Classes exploit this and must
keep their first entry first:

- `SoundFile` lists `Catalog` first — the catalog must exist before `FileIndex` is
  restored.
- (On the pre-release Patch branch, `Patch` lists `Graph` first — the graph must exist
  before its flattened `<Node>_<Param>` dynamic properties can be written.)

Container formats:

| File | Producer | Notes |
| --- | --- | --- |
| `.spl` | `StimPlayer.save_bank` (`save -v7`) | Global ISI, player `SelectionType`, one serialized struct per `StimPlay` item. `load_bank` recreates each stimulus from `S.StimObj.Class`, restores base properties then `UserProperties` (including each item's embedded calibration), rewraps in `StimPlay`. **Clears any player-level calibration**; multi-object entries are serialized as expanded children, so their round-trip needs testing. |
| `.spatch` 🚧 | `PatchEditor` (`save_patch_`/`load_patch_`) — pre-release branch | A MAT file holding `Patch.toStruct()`. Load copies values onto the *live* Patch handle (Graph first) rather than swapping objects — callers hold that handle. |
| `.esgc` | `Engine.save`/`load` | Engine state; protected properties restored via `Engine.restore(s)`, which tolerates both `ExcitationVoltage` spellings and partial structs. Legacy `.sgc` loads only. Gitignored. |

Derived properties are recomputed, not persisted (e.g. `TORC`'s ripple outputs are
excluded from `UserProperties`); `SoundFile.Duration` is written from inside
`update_signal` behind a guard flag that suppresses its `SetObservable` listener for that
one write.

Two properties are deliberately **left out** of `UserProperties` and therefore do not
survive a round-trip. `CapturedSignal.Waveform` is the sharpest case: `get_variant_source_values_`
scans `UserProperties` for variant axes and treats anything with `numel > 1` as a
combination axis, so a record of a million samples would become a million combinations.
Overriding `is_non_vectorizable_property_` instead does **not** work — that path *errors*
on a non-scalar value rather than passing it through. `CapturedSignal` accepts the cost and
is documented as a **session object, not a persistence format**; use
[`SpotCheck.save_results`](Spot-Checking-a-Stimulus#results) to keep a capture.

## Errors

**Identifiers follow `stimgen:Class:Reason`** (e.g. `stimgen:Noise:InvalidBand`,
`stimgen:SoundFile:WindowTooLong`). `StimPlayer.format_gui_error_message_` maps known
identifiers to user-facing guidance — every new user-triggerable error should get a case
there.

**Errors thrown inside a property listener become warnings.** `onPropertyChanged`
regenerates the signal after every assignment, so anything `update_signal` raises is
downgraded and never reaches the caller. Two established countermeasures:

1. **Validate at assignment time** — property validators and setter checks throw before
   the listener runs (on the Patch branch, `Patch.validate_graph_` rejects cycles at
   assignment, not render).
2. **Roll back failed GUI edits** — `set_prop_` (a local function in
   `@StimPlayer/on_bank_selection_changed.m`) captures the previous value and restores it
   when the regeneration that follows an assignment fails, then shows the mapped message.

## Logging

`stimgen.util.vprintf(level, [red], msg, ...)`, gated by the global `GVerbosity`
(−1 log-only, 0 critical, 1 info, 2 debug, 3 verbose, 4 trace); accepts an `MException`
directly and expands its stack. Deliberately standalone, but shares the `GVerbosity`
global with the host.

Where the records go is a **seam**: a host installs a `stimgen.LogSink` subclass (or a
`stimgen.FcnLogSink` wrapping a function handle) via `stimgen.util.logSink`, and every
record is forwarded to it — so stimgen messages land in the host's own log, attributed
to their call site. Only when **no sink is installed** does stimgen write its own daily
log under `fullfile(tempdir,'stimgen_error_logs')`. Details:
[`documentation/stimgen_logging.md`](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_logging.md).

## Repo layout conventions

- **Class folders** (`@StimType/`, `@StimPlayer/`, `@StimCalibration/`,
  `@StimInspector/`, `+calibration/@Engine/`, `+calibration/@LiveMonitor/`): one method
  per file, declared as a signature-only line in the classdef. Adding a method means
  adding **both** the file and the declaration. A trailing underscore
  (`select_variant_index_`, `commit_cal_data_`) marks a private/protected helper.
- **Loose `.m` stimulus classes** in `+stimgen/` — required for `StimType.list()`
  discovery ([details](Adding-a-New-Stimulus-Type#1-create-the-file--location-matters)).
- **No build, no test suite, no CI.** Verify by running in MATLAB; `clear classes` after
  editing a classdef (MATLAB caches definitions).
- **Conventional Commits** (`feat:`, `fix:`, `docs:`, …).
- `.esgc` files are gitignored (local calibration output).

## Documentation upkeep

`documentation/` holds the per-class deep dives (`stimgen_overview.md` is the entry
point). Public-behavior changes update the matching guide **and** the wiki:

| Change | Update |
| --- | --- |
| New stimulus class | Row + section in `stimgen_StimTypes.md`; [Stimulus Types](Stimulus-Types) |
| New patch component 🚧 | Component table in `stimgen_Patch.md` (feature branch); [The Patch Editor](The-Patch-Editor#components) |
| New user-visible GUI behavior | The class's guide; the matching User Guide page here |
| New error id reachable from a GUI | `format_gui_error_message_` + [Troubleshooting](Troubleshooting-and-FAQ) |
