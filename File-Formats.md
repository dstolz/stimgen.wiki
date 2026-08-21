# File Formats

| Extension | Contains | Written / read by |
| --- | --- | --- |
| `.esgc` | A rig calibration: mic sensitivity, tone/click/swept-sine lookup tables, optional equalization filter, measurement metadata | [Calibration GUI](Calibrating-Your-Rig) (**File ▸ Save/Load .esgc**) and `stimgen.calibration.Engine.save`/`load` |
| `.spl` | A stimulus bank: every stimulus definition, entry names, reps, global ISI, play order | [StimPlayer](The-StimPlayer-GUI) (**File ▸ Save/Load Bank**) |
| `.spatch` 🚧 | A single composable stimulus (Patch) graph plus all its parameter values — pre-release, on the `feat/patch-composable-stimuli` branch | [Patch Editor](The-Patch-Editor) (**File ▸ Save/Load**) |
| `.mat` (spot check) | One spot-check result: both waveforms, every metric, the serialized stimulus, and the engine settings it ran under. Deliberately **not** a new format — `load` opens it and every field is a struct of doubles and strings | [SpotCheck](Spot-Checking-a-Stimulus) (`save_results`) |
| `.eprot` | A host application protocol describing hardware circuits/connections | Loaded through the host (`HardwareHost.loadProtocol`), e.g. via **File ▸ Load Protocol** (the dialog also accepts legacy `.prot` and `.json`) |

All stimgen formats are MATLAB MAT files under the hood.

## Notes

- **`.esgc`** — carries a **schema version**; current saves are version 2. `Engine.load`
  warns when it opens a version 1 file whose `ReferenceLevel` is not 94 dB, because those
  were written on the old level scale that counted the calibrator twice — re-measure them.
  Files taken at the default 94 dB are unaffected. Legacy `.sgc` calibration files can still be *loaded*; new saves are
  always `.esgc`. Name files by rig and date (`Rig3_earphone_2026-08-10.esgc`).
- **`.spl`** —
  [embedded sound files](Working-with-Sound-Files#portable-banks-embed-vs-reference)
  round-trip, making a bank fully portable, and each item's own embedded calibration is
  restored on load. A *player-level* calibration is **not** reattached — re-attach via
  **Calibration ▸ Load Calibration**. (On the Patch branch, patches inside a bank are
  saved with it — no separate `.spatch` needed.)
- **`.spatch`** — the Patch Editor's **Recents** menu tracks the nine most recently
  modified patch files across MATLAB sessions.
- **`.eprot`** — belongs to the host application, not to stimgen; stimgen only passes it
  to `HardwareHost.loadProtocol`. See [Hardware Integration](Hardware-Integration).

Developer-level details of what is serialized and how:
[Serialization and Conventions](Serialization-and-Conventions).
