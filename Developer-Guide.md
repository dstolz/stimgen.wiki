# Developer Guide

This branch of the wiki is for people extending stimgen — adding stimulus types or patch
components, integrating it with an experiment framework, or working on the package
itself. It condenses and organizes the per-class references in
[`documentation/`](https://github.com/dstolz/stimgen/tree/main/documentation); those
remain the deep-dive source of truth.

## Ground rules

- **MATLAB R2021a+, no host dependency.** `stimgen` never references a host-application
  type. All hardware coupling goes through two abstract seams (below). Breaking that
  independence is the one thing reviews should always reject.
- **No build, no CI.** Verification is running code in MATLAB. After editing a classdef,
  run `clear classes` — MATLAB caches the old definition and your change will otherwise
  appear not to take effect.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:`, …).

## Architecture at a glance

Three subsystems plus two abstract seams:

```
                 ┌─────────────────────────────────────────────┐
                 │              Stimulus generation            │
                 │  stimgen.StimType (abstract, @StimType/)    │
                 │   ├─ Tone, Noise, AMnoise, AttackModNoise,  │
                 │   │  FMtone, SweptSine, ClickTrain, TORC,   │
                 │   │  SoundFile          (loose .m files)    │
                 │   └─ Patch ── stimgen.components  🚧        │
                 │        └─ PatchEditor       (pre-release)   │
                 └───────────────┬─────────────────────────────┘
                                 │ wrapped by
                 ┌───────────────▼─────────────────────────────┐
                 │                 Playback                    │
                 │  StimPlay (reps/ISI/selection)              │
                 │  StimPlayer (@StimPlayer/): bank editor,    │
                 │  double-buffered hardware playback, timer   │
                 └───────────────┬─────────────────────────────┘
                                 │ stimgen.HardwareHost (abstract seam #1)
                 ┌───────────────▼─────────────────────────────┐
                 │               Calibration                   │
                 │  calibration.Engine (measurement math,      │
                 │    .esgc save/load)                         │
                 │  StimCalibration (thin wrapper for StimType)│
                 │  calibration.CalibrationGui                 │
                 └───────────────┬─────────────────────────────┘
                                 │ calibration.HwAdapter (abstract seam #2)
                          host hardware / WindowsSoundCardAdapter
```

- **Stimulus generation** — `stimgen.StimType` owns level/duration/gating/Fs, the
  [variant system](The-Variant-System), serialization, and GUI generation; subclasses
  only synthesize a waveform. See [The StimType Contract](The-StimType-Contract).
- **Composable stimuli** 🚧 — `stimgen.Patch` is a StimType whose signal chain is a graph
  of `stimgen.components` nodes; a connection routes one node's output into another
  node's *parameter*. Pre-release: it lives on the `feat/patch-composable-stimuli`
  branch, not yet on `main`. See [Patch Internals](Patch-Internals).
- **Playback** — `StimPlay` wraps a StimType with reps/ISI/selection order; `StimPlayer`
  manages a bank, double-buffers audio into hardware, and triggers from its own MATLAB
  timer.
- **Calibration** — `calibration.Engine` does all measurement math and owns `.esgc` I/O;
  `StimCalibration` is a GUI-state wrapper that gives `StimType` stable property names.
  See [Calibration Internals](Calibration-Internals).

### The two abstract seams — do not break these

| Seam | Contract | Consumed by |
| --- | --- | --- |
| `stimgen.HardwareHost` | protocol load, connect/release, `setMode`, `findParameter`, `connectionState`, `hasProtocol`, `protocolName`, `calibrationAdapter`, optional `sampleRate()` override | `StimPlayer`, `CalibrationGui` |
| `stimgen.calibration.HwAdapter` | `sample_rate()`, `play_and_record(signal)`, plus a concrete `record(nSamples)` (silent acquisition) | `Engine`, and `StimPlayer`'s hardware-preview fallback |

Both are optional at construction; omitting them puts the GUIs in offline mode
(speaker preview still works). **New hardware support means a new `HwAdapter` subclass,
never an edit inside `Engine`.** Details: [Hardware Integration](Hardware-Integration).

## Invariants that will bite you

These are the package-wide rules; each links to the page with the details.

1. **Signal pipeline order is normalize → calibrate → gate**, uniformly. Calibration must
   come before gating because `apply_calibration` renormalizes before scaling to the LUT
   voltage, which would undo an earlier ramp. ([StimType Contract](The-StimType-Contract))
2. **`update_signal` must guard the variant cycle** and read vectorized properties only
   through `selected_value()`. ([Variant System](The-Variant-System))
3. **Time is seconds in the object, milliseconds in the GUI**, converted exactly once at
   the GUI boundary via `propMeta` `scale`. ([StimType Contract](The-StimType-Contract#display-units))
4. **GUIs are generated from `propMeta`**, by *two* near-duplicate generators
   (`@StimType/create_gui.m` and `@StimPlayer/on_bank_selection_changed.m`) that must
   both learn any new widget type. ([StimType Contract](The-StimType-Contract#gui-generation))
5. **Class discovery is filename-based** — `StimType.list()` globs `+stimgen/*.m` and
   subtracts a hard-coded blacklist (plus anything containing `Calib`); class folders are
   never scanned, which is why `@StimPlayer` does not appear. A new loose `.m` stimulus
   file is offered in GUI dropdowns automatically.
   ([Adding a New Stimulus Type](Adding-a-New-Stimulus-Type))
6. **Errors thrown inside a property listener become warnings.** `onPropertyChanged`
   regenerates the signal, so anything `update_signal` raises is downgraded and never
   reaches the caller — validate at *assignment* time, and roll back GUI edits that fail.
   ([Serialization and Conventions](Serialization-and-Conventions#errors))
7. **Class-folder layout**: `@StimType/`, `@StimPlayer/`, `@StimInspector/`,
   `@StimCalibration/`, `+calibration/@Engine/`, and `+calibration/@LiveMonitor/` hold
   one method per file, each also declared as a signature line in the classdef; a
   trailing underscore marks a private/protected helper.
8. **Serialization persists only `UserProperties`** (plus the core base set) — a property
   missing from that list silently fails to survive save/load.
   ([Serialization and Conventions](Serialization-and-Conventions))

## Documentation expectations

`documentation/` holds per-class guides (`stimgen_overview.md` is the entry point). When
changing public behavior, update the matching guide; a new stimulus class needs a row +
section in `stimgen_StimTypes.md`; a new patch component needs a row in the component
table in `stimgen_Patch.md` (feature branch) — and the corresponding wiki pages here.
