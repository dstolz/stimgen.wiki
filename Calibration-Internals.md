# Calibration Internals

Developer reference for `+stimgen/+calibration/` and how stimuli consume calibration
data. The user workflow lives at [Calibrating Your Rig](Calibrating-Your-Rig).

## The pieces

| Class | Role |
| --- | --- |
| `stimgen.calibration.Engine` (`@Engine/`) | **All** measurement math, result storage, `.esgc` save/load, voltage lookup. Depends only on the abstract adapter — never on hardware. |
| `stimgen.calibration.HwAdapter` | Abstract adapter: `sample_rate()`, `play_and_record(signal)`. The only thing `Engine` talks to. |
| `stimgen.calibration.WindowsSoundCardAdapter` | The one built-in adapter (Audio Toolbox `audioPlayerRecorder`). |
| `stimgen.StimCalibration` (`@StimCalibration/`) | Thin GUI-state wrapper delegating every property to an Engine; exists so `StimType` sees stable property names. |
| `stimgen.calibration.CalibrationGui` | Interactive front end; owns an Engine, delegates all hardware lifecycle to a `stimgen.HardwareHost`. |

**New hardware support = a new `HwAdapter` subclass, never an edit inside `Engine`.**

## Engine

Configuration properties (`MicSensitivity`, `ReferenceLevel`, `ReferenceFrequency`,
`NormativeValue`, `ExcitationVoltage`, `ShowLivePlots`) are `SetAccess = protected`:
writable only through `set_configuration(Name=value)`, which runs their validators.
Likewise `set_adapter(adapter)` attaches/detaches hardware, and
`CalibrationData`/`CalibrationTimestamp` are written only by calibration runs or
`restore(s)`.

Measurement methods: `calibrate_reference()` (mic sensitivity from the calibrator tone),
`calibrate_tones(freqs, repeatCount)`, `calibrate_clicks(durs, repeatCount)` (durations
in seconds), `calibrate_swept_sine(duration, freqs, repeatCount)`, `design_filter()`
(equalization FIR from the tone LUT). Lookup: `compute_adjusted_voltage(type, key,
levelDb)`, interpolating with `makima` splines.

### CalibrationData schema

Empty (`[]`) until a run completes; then a struct:

| Field | Populated by | Contents |
| --- | --- | --- |
| `tone` | `calibrate_tones` | `frequency`, `measurement`, `spl_db`, `voltage` (N×1) + `metrics` |
| `click` | `calibrate_clicks` | `duration`, `measurement`, `spl_db`, `voltage` + `metrics` |
| `swept_sine` | `calibrate_swept_sine` | `frequency`, `measurement`, `spl_db`, `voltage` + chirp metadata + `metrics` |
| `filter` | `design_filter` | `digitalFilter` object, or `[]` |
| `filterGrpDelay` | `design_filter` | group delay in samples |

`metrics` carries per-point diagnostics: `noise_floor_db`, `snr_db`, `thd_db`, `h2_db`,
`h3_db`, `repeatability`, `clipping_headroom`.

### The swept-sine method

`calibrate_swept_sine` uses a `stimgen.SweptSine` log-sine chirp: full-band coverage in
one shot, naturally pink spectrum, ~4 dB crest factor (vs 11–14 dB for filtered
MLS/noise), 10–100× faster than stepped tones. The response is trimmed for propagation
delay and analyzed at each frequency point into the same LUT shape as the tone sweep.
Theory and practice notes:
[`documentation/stimgen_SweptSineCalibration.md`](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SweptSineCalibration.md)
(Chan 2010; Farina 2000; Müller & Massarini 2001).

## Calibration coupling

A stimulus class's `CalibrationType` constant selects which LUT
`StimType.apply_calibration` interpolates **and which property supplies the lookup key**:

| `CalibrationType` | LUT | Key |
| --- | --- | --- |
| `"tone"` | tone | `Frequency` |
| `"click"` | click | `ClickDuration` |
| `"filter"` | filter/equalizer (+ tone anchor) | — (broadband) |
| `"swept_sine"` | swept_sine | geometric mean of `Start`/`StopFrequency` |

**A new calibration mode therefore requires coordinated edits** in `Engine`,
`apply_calibration`, and the subclass constant — it is the one place adding a stimulus
type can ripple outward.

Per-instance strategies: `CalibrationType` is `Constant`, so classes whose content varies
(`SoundFile`, `Patch`) instead override `apply_calibration`/`apply_normalization` and
expose instance properties (`CalibrationMode`, `LevelReference`, `AnchorFrequency`).
Both reach the tone LUT through the existing
`compute_adjusted_voltage("filter", value, level)`, which substitutes
`ReferenceFrequency` when the key is not finite.

## StimCalibration

Two construction modes: offline (`StimCalibration()` + `load_calibration('rig.esgc')`)
and measurement (`StimCalibration(adapter)`, which builds an Engine and launches the
GUI). It proxies `CalibrationData`, `MicSensitivity`, `ReferenceLevel`,
`ReferenceFrequency`, `NormativeValue`, `ExcitationSignalVoltage`,
`CalibrationTimestamp` to the Engine, and `compute_adjusted_voltage` is what
`StimType.apply_calibration` actually calls.

Restore path: Engine properties are protected, so `loadobj` rebuilds through
`Engine.restore(s)` — which accepts both field spellings in circulation
(`ExcitationVoltage` from `.esgc`, `ExcitationSignalVoltage` from
`StimCalibration.toStruct`) and leaves missing fields untouched, so partial structs from
older files are safe.

Attaching to stimuli: assign `stim.Calibration = cal` (a `StimPlay` forwards it to its
wrapped stimulus; `StimPlayer` exposes **File ▸ Calibration**), set
`ApplyCalibration = true`.

## CalibrationGui lifecycle

The GUI keeps a single `Host` reference and delegates every hardware step:
`host.loadProtocol(path)` → `host.connect()` → `host.setMode("Preview")` →
`host.calibrationAdapter()`. Which device drives calibration is the **host's** decision.
Button enable rules: live-measurement buttons require an attached adapter; **Design
Filter** requires tone data. Runtime menu actions without a host raise
`stimgen:calibration:CalibrationGui:noHost`. Adapter/interface requirements are listed in
[Hardware Integration](Hardware-Integration#calibration-adapter-requirements).

Dialog unit note: the GUI collects click durations and chirp duration in **ms** and
converts once before calling the Engine (whose signatures stay in seconds); stored dialog
preferences use `clickDurationsMs`/`sweptSineDurationMs` keys so pre-milliseconds
preferences are not reinterpreted.

## File format

`.esgc` = Engine state as a MAT file (`Engine.save`/`Engine.load`); legacy `.sgc` loads
only. `.esgc` files are gitignored — they are local calibration output.
