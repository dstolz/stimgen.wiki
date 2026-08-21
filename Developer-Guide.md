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

Three subsystems plus two abstract seams, plus one tool that spans them:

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

                 ┌─────────────────────────────────────────────┐
                 │            Spot check (spans all)           │
                 │  SpotCheck (@SpotCheck/)                    │
                 │   Engine.play_and_capture ──► CapturedSignal│
                 │                           ──► StimInspector │
                 └─────────────────────────────────────────────┘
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
- **Spot check** — `stimgen.SpotCheck` (in `@SpotCheck/`) spans all three: it plays a
  stimulus through `Engine.play_and_capture`, wraps the microphone record in a
  `stimgen.CapturedSignal` (a `StimType` that *carries* samples instead of synthesizing
  them), and hands it to `StimInspector` for characterization. It reimplements no
  analysis; only the two plots that compare the *pair* of waveforms live in its own
  window. `Engine.play_and_capture` and `Engine.spl_from_volts` were added for it and are
  generally useful — the first is the arbitrary-waveform acquisition, the second is the one
  public volts-to-dB-SPL conversion. See
  [Spot-Checking a Stimulus](Spot-Checking-a-Stimulus).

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
9. **The dB SPL scale is defined in exactly one place.** `Engine.volts_to_spl` (static) and
   the `spl_from_volts` instance wrapper are the only conversion from measured volts to a
   level: `20*log10((v/MicSensitivity)/Engine.ReferencePressurePa)`. `compute_spl_voltage_`,
   `analyze_background_` and `LiveMonitor.convert_spectrum_` all route through it. **Do not
   write the expression again anywhere** — it used to exist as eight copies, one of which
   added the calibrator's `ReferenceLevel` on top of the 20 µPa reference and so counted
   the calibrator twice. `ReferenceLevel` is a property of the *calibrator* and is read only
   by `calibrate_reference`. ([Calibration Internals](Calibration-Internals#the-db-spl-scale))
10. **A vector property in `UserProperties` is a variant axis.**
    `get_variant_source_values_` scans `UserProperties` and treats anything with
    `numel > 1` as a combination axis — so a property holding *bulk data*
    (`CapturedSignal.Waveform`, a whole recording) must be left out of it, or a million
    samples become a million combinations. The cost is that such a property does not
    survive `toStruct`/`fromStruct` or a `.spl` bank. Overriding
    `is_non_vectorizable_property_` instead does **not** work: that path *errors* on a
    non-scalar value rather than passing it through. ([Variant System](The-Variant-System))
11. **Reading a variant value without advancing it.** `selected_value` *reselects* when
    called outside a variant cycle — it advances the selection order and bumps the use
    count, because generating the next stimulus is what it is for. Code that only wants to
    **report** what the last generated waveform was made from must use
    `StimType.active_variant_values`, which returns the active combination and touches no
    selection state. Asking with `selected_value` changes the answer.
12. **A `StimType` subclass that must not be offered as a stimulus goes in a class
    folder**, rather than onto `StimType.list()`'s exclusion list — that is why
    `stimgen.CapturedSignal` lives in `@CapturedSignal/` despite being one short file.
    Self-excluding by construction beats a name someone has to remember to add.

## Documentation expectations

`documentation/` holds per-class guides (`stimgen_overview.md` is the entry point). When
changing public behavior, update the matching guide; a new stimulus class needs a row +
section in `stimgen_StimTypes.md`; a new patch component needs a row in the component
table in `stimgen_Patch.md` (feature branch) — and the corresponding wiki pages here.
