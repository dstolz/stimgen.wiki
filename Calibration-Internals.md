# Calibration Internals

Developer reference for `+stimgen/+calibration/` and how stimuli consume calibration
data. The user workflow lives at [Calibrating Your Rig](Calibrating-Your-Rig).

## The pieces

| Class | Role |
| --- | --- |
| `stimgen.calibration.Engine` (`@Engine/`) | **All** measurement math, result storage, `.esgc` save/load, voltage lookup. Depends only on the abstract adapter — never on hardware. Never draws. |
| `stimgen.calibration.HwAdapter` | Abstract adapter: `sample_rate()`, `play_and_record(signal)`, and a concrete `record(nSamples)` (silent `play_and_record` by default). The only thing `Engine` talks to. |
| `stimgen.calibration.WindowsSoundCardAdapter` | The one built-in adapter (Audio Toolbox `audioPlayerRecorder`). |
| `stimgen.calibration.LiveUpdate` | Event payload broadcast per measurement: excitation/response, the running table, the analysed span, markers, metrics, progress. |
| `stimgen.calibration.LiveMonitor` (`@LiveMonitor/`) | Renders that stream, into its own window or into axes a host supplies. |
| `stimgen.calibration.SpectralOptions` | Value object for the spectral-analysis settings (`Window`, `FftLength`); `"auto"` resolves per estimator (flat top for level periodograms, Hann for Welch noise floors), so the default reproduces the pre-setting behavior exactly. |
| `stimgen.StimCalibration` (`@StimCalibration/`) | Thin GUI-state wrapper delegating every property to an Engine; exists so `StimType` sees stable property names. |
| `stimgen.calibration.CalibrationGui` | Interactive front end; owns an Engine, delegates all hardware lifecycle to a `stimgen.HardwareHost`. |

**New hardware support = a new `HwAdapter` subclass, never an edit inside `Engine`.**

## Engine

Configuration properties are `SetAccess = protected`: writable only through
`set_configuration(Name=value)`, which runs their validators.

| Property | Default | Role |
| --- | --- | --- |
| `MicSensitivity` | 1 | V/Pa; the scale everything else is read on. Written by `calibrate_reference`. |
| `ReferenceLevel` / `ReferenceFrequency` | 94 dB / 1000 Hz | What the acoustic calibrator produces. `ReferenceLevel` is read **only** by `calibrate_reference`; it is not an offset in the dB SPL scale — see [The dB SPL scale](#the-db-spl-scale). |
| `NormativeValue` | 80 dB SPL | The level every LUT voltage is the answer to. |
| `ExcitationVoltage` | 1 V | Drive amplitude for every sweep. |
| `MaxOutputVoltage` | 10 V | Rig full scale. Bounds headroom/clipping verdicts, and the verification runs refuse to play a point that would need more. |
| `AcCoupleResponse` / `AcCoupleFrequency` | false / 20 Hz | Zero-phase second-order Butterworth high-pass on every acquired record. Off by default so an existing rig's numbers do not shift underneath it. |
| `ToneLutSource` | `"tone"` | Which table answers tone lookups. A redirect in force is announced in red the first time a lookup resolves through it, and again after any change of source. |
| `ToneRampDuration` | 0.005 s | Cos² ramp **per edge** of a calibration tone burst (doubled into the window, clamped to half the burst). |
| `AmbientTemperature` | 20 °C | Only converts a time of flight to an air path (delay readouts, reflection distances) via the dependent `SpeedOfSound`; never touches a level. The GUI shows it in °F, the Engine and file keep °C. |
| `SpectralWindow` / `SpectralFftLength` | `"auto"` / 0 | How levels are read off records spectrally. The FFT length is a **floor** — it can zero-pad, never truncate. |
| `AdcGain` / `DacAttenuation` | 0 dB | **Recorded, not applied** — the sweep was measured through the chain, so its gain is already inside every table entry. |
| `Notes` | `""` | Free text saved into the `.esgc`, restored with it, printed by `describe`; never parsed, untouched by a reset. |
| `ShowLivePlots` | false | Gates `LiveUpdate` emission — a headless run pays nothing for a payload nobody renders. |

`set_adapter(adapter)` attaches/detaches hardware; `CalibrationData` and
`CalibrationTimestamp` are written only by calibration runs or `restore(s)`.
`ConductionDelay` is `SetObservable` so a host GUI can display it as each acquisition
lands, and is deliberately **not** persisted: it describes the rig at measurement time,
not the tables.

> [!NOTE]
> **Every run is atomic.** `calibrate_tones` / `calibrate_clicks` /
> `calibrate_swept_sine` poll `cancel()` between measurements and, on error or
> cancellation, strip their own field from `CalibrationData` and rethrow — a partial
> sweep is never committed. `commit_cal_data_` preserves the fields already present, so
> measurements accumulate across runs into one `.esgc`.

### The shared measurement chain

Every method is the same pipeline with a different excitation and a different metric:

```
excitation  ──►  HwAdapter.play_and_record  (or .record, when nothing is played)
                        │
                 trim_response_        drop trailing buffer padding
                 ac_couple_response_   zero-phase HPF, when enabled
                        │
                 alignment             per-record click probe, or none
                        │
                 metric                rms | peak | spectral_rms
                        │
                 compute_spl_voltage_  volts ──► dB SPL ──► normative voltage
```

`measure_(signal, mode, Record=)` is that path for the single-shot methods; the tone and
sweep methods drive the adapter directly because they analyse many windows out of one
record. `compute_spl_voltage_` is the one definition of the dB model, and its `"peak"`
mode divides by √2 first so a click lands on the same scale as a tone.

`spectral_rms(x, freq, fs, options)` is the level metric wherever a single frequency is
involved: a windowed periodogram (flat top under the `"auto"` spectral options), taking
the peak within ±1/8 octave of the nearest bin to `freq`. Used by the reference step, the

### The dB SPL scale

`compute_spl_voltage_` is the one definition of the *voltage* model. The **level** model
underneath it is `Engine.volts_to_spl`, and it is the single definition of dB SPL in the
whole package:

```matlab
spl = stimgen.calibration.Engine.volts_to_spl(vrms, micSensitivity);
%   = 20*log10( (vrms/micSensitivity) / Engine.ReferencePressurePa )
spl = eng.spl_from_volts(vrms);                % the instance wrapper
pa  = stimgen.calibration.Engine.spl_to_pressure(spl);   % the inverse half
```

`ReferencePressurePa` is `20e-6`, and it is the **only** reference in the expression.
`compute_spl_voltage_`, `analyze_background_`, `LiveMonitor.convert_spectrum_` and
`SpotCheck` all route through it.

> [!IMPORTANT]
> **`ReferenceLevel` describes the calibrator, not the scale.** It is read in exactly one
> place — `calibrate_reference` — where `spl_to_pressure` turns it into the pressure the
> calibrator produces, and thence into `MicSensitivity = recorded_volts / pressure`.
>
> So a 94 dB calibrator and a 114 dB one give *different* sensitivities for the same
> microphone — which is the point — and *identical* levels from it afterwards, which is
> also the point.

The expression previously existed as **eight copies**, one of which added `ReferenceLevel`
on top of the 20 µPa reference and so counted the calibrator twice. The error is exactly
`ReferenceLevel − 94` dB: nothing at the default 94 dB setting, and 20 dB on a 114 dB
calibrator, in the direction that makes the rig play *quieter* than requested.
**`.esgc` schema version 2 marks the fix** — see [File format](#file-format).

### Capturing an arbitrary waveform

`play_and_capture(signal, Name=Value)` is the general-purpose acquisition behind every
measurement of a waveform the Engine did not synthesize itself. Where `calibrate_tones`
owns its excitation and reduces the record to one number per burst, this owns neither: it
plays what it is given and returns the record aligned to it, leaving the analysis to the
caller. That is what lets [`SpotCheck`](Spot-Checking-a-Stimulus) hand the result to
`StimInspector` rather than to a lookup table.

`signal` is taken as **volts, already at the amplitude that should reach the converter**.
`ExcitationVoltage` is deliberately *not* applied: a calibrated stimulus already carries
the drive voltage its own `SoundLevel` asks for, and scaling it again would measure a level
nobody requested.

| Option | Default | Role |
| --- | --- | --- |
| `PreDelay` | 0.05 s | Leading silence — and the span the returned noise floor is measured over |
| `PostDelay` | 0.05 s | Trailing silence — **and the largest conduction delay the alignment can find** |
| `Repeats` | 1 | Acquisitions to average, each aligned on its own delay first |
| `Stage` | `"spot_check"` | `LiveUpdate` stage name |

The returned struct carries `fs`, `excitation`, `response` (cut back to the stimulus's own
span), `records`, the whole `record`, `delay_s` / `delay_sd_s` / `delay_at_bound`,
`align_quality`, `noise`, `headroom`, `dc_removed_v`, `ac_coupled_hz`, and the settings it
ran under.

> [!NOTE]
> **It aligns on the correlation peak, not on `align_response_`'s first arrival.** The
> first-crossing rule exists because `measure_conduction_delay` turns a delay into a
> *distance*, where following the strongest return would measure a reflection. Nothing here
> becomes a distance; the job is superimposing two waveforms, and the peak is the
> definition of the shift that does that best. For a periodic stimulus the peak is
> ambiguous to within one period, which `align_quality` reports and which is harmless —
> every level and spectrum is computed over the whole span. See
> [Spot-Checking a Stimulus](Spot-Checking-a-Stimulus#why-alignment-uses-the-correlation-peak).
tone sweep, and the tone test alike; `spectral_options()` returns the active
`SpectralOptions`.

### Per-method internals

**`calibrate_reference`** — records `REC_DURATION = 1 s` through `HwAdapter.record`;
nothing is played, because the source is an external calibrator on the microphone. Rejects
a record whose SNR at `ReferenceFrequency` is under 20 dB
(`stimgen:calibration:Engine:noReferenceTone`) rather than storing a sensitivity derived
from noise, then sets `MicSensitivity = r / 10^((ReferenceLevel - 94)/20)`.

**`measure_background`** — silent records (default 2 s × 3), reduced by
`analyze_background_` into overall dB SPL and dBA, fractional-octave bands (1, 3, 6 or 12
per octave), tonal peaks above a prominence threshold with mains detection, and a
stability verdict across records. Stored as `CalibrationData.background`; leaves
`CalibrationTimestamp` alone, since a noise capture does not re-date the transfer
measurements.

**`measure_conduction_delay`** — standalone click probe: acoustic propagation plus
converter round-trip, as one bulk delay. A click is the right probe because its
autocorrelation is a single sharp peak. Returns `[info, diagnostics]`: `info` carries a
`valid` flag plus `temperature_c`, `speed_of_sound_ms` (via the static
`Engine.speed_of_sound(tempC)`), and the equivalent `path_m` — the speed rides on the
reading, so changing the temperature later does not restate an old measurement;
`diagnostics` carries the correlation curve the delay was chosen from. A failed
measurement is stored as invalid and warned about, never silently zero.

`align_response_` reads the delay as the correlation's **first arrival**, not its largest
peak: the correlation at negative lags — measured just before the excitation played, so
noise by definition — sets a detection threshold with its largest peak, and the chosen lag
is the first *causal* sample that rises above it. Picking the maximum instead would follow
the strongest return, which speaker ringing or a room reflection can place after the direct
arrival, overstating the delay and the distance derived from it. `diagnostics` carries that
threshold as `corr_threshold`, on the same normalized scale as `corr`, so the panel can
draw the line the arrival had to clear.

**`calibrate_tones`** — the sweep is pregenerated by `build_tone_sequence_` as trains of
gated bursts (`stimgen.Tone`, `ApplyCalibration=false`, `ToneRampDuration` cos² ramps
per edge) separated by
silence, split at `MaxSequenceDuration` so the excitation fits a fixed hardware output
buffer. `add_click_probe_` prepends a probe click to **each acquisition**, and
`click_latency_` reads that record's own delay — latency is only guaranteed within a
record, so a delay measured on a short probe record need not hold for a 2 s train. When
the probe fails, `align_response_` falls back to whole-record cross-correlation and the
run says so. `extract_burst_` then cuts each burst at its scheduled position shifted by
that lag, excluding the ramps unless doing so would leave under `max(32, 4 carrier
periods)` samples. Because bursts are separated in time rather than frequency, the
analysis is independent of how densely the frequency list is packed. The median and spread
of the per-acquisition delays are stored with the table.

**`calibrate_clicks`** — a `stimgen.ClickTrain` at one click per record, measured with the
`"peak"` metric. Durations under one sample at the current `Fs` are dropped with a message
rather than aborting the sweep on `ClickTrain`'s assertion. No schedule and no alignment:
the peak of the record is the peak of the click wherever it landed.

**`calibrate_swept_sine`** — a `stimgen.SweptSine` log-sine chirp with trailing silence so
the decay is still being recorded, swept `SWEEP_MARGIN_OCT = 1/6` past both ends of the
reported band so no reported point sits on the roll-off. `analyze_sweep_response_` runs the
whole characterization from one regularized deconvolution (`deconvolve_sweep_`):
`locate_impulse_` finds the direct arrival and usable extent, `estimate_transfer_metrics_`
gives magnitude/phase/group delay with the minimum-phase/excess split,
`estimate_impulse_metrics_` gives reflections and decay times, and
`estimate_sweep_harmonics_` gives time-gated distortion using the wrap geometry from
`harmonic_geometry_`. `sweep_transfer_rms_` converts the transfer function to the
equivalent steady-tone RMS, which is what puts this table on the same SPL/voltage scale as
the tone table.

**`design_filter`** — resamples a frequency LUT onto a dense design grid before fitting, so
the design is not tied to how many points were measured. Options cover length
(`NumCoefficients`, forced odd for Type I linear phase), method (`freqsamp` | `ls`),
interpolation, frequency/amplitude axes, fractional-octave smoothing, a correction depth
cap, and the band. `SampleRate` matters: the LUT is in Hz and volts and so is rate
independent, but the taps fitted to it are not — an FIR realizes its designed magnitude
only at the rate it was designed for. The options actually used are stored as
`filterDesign`.

**`test_tones` / `test_clicks`** — take the drive voltage from `compute_adjusted_voltage`,
the same call `apply_calibration` makes, so they measure the normalization an experiment
gets rather than a reimplementation of it. Default test points are the **geometric
midpoints between LUT points** — the interpolant's midspans, not its knots, which reproduce
the measurement by construction — across several levels, which is what exercises the
20·log10 voltage model. `test_tones` plays trains and segments with the same
`extract_burst_` the sweep used, and follows `ToneLutSource`, so it verifies the table that
lookups actually resolve to. Points needing more than `MaxOutputVoltage` are reported in
`results.skipped`, never dropped silently. Neither test modifies a LUT.

**`test_filter`** — plays the chirp raw and filtered, and deconvolves **both against the
raw chirp**: the first result is the speaker, the second is the filter+speaker chain.
Deconvolving the filtered response by the filtered excitation would divide the filter back
out and measure the bare speaker twice. The verdict is peak-to-peak ripple of the equalized
curve.

**`refine_tones` / `refine_clicks`** — a test-correct-retest loop over an existing table
(`refine_lut_` is the shared implementation): each pass tests the table *at its own
points* through `compute_adjusted_voltage`, then scales each reliable point's stored
voltage by `10^(-e/20)`. Options: `MaxIterations` (3), `ToleranceDb` (1), `RepeatCount`
(2), `MinSnrDb` (10, below which a point is left uncorrected), `MaxCorrectionDb` (12,
larger errors clamped and logged), `LevelDb` (defaults to `NormativeValue`). A correction
is never applied after the final pass — the committed table is always one a test just
verified — and an interrupted refinement restores the unrefined table. `refine_tones`
follows `ToneLutSource`, so with the swept-sine table serving lookups, that is the table
corrected. Results land in the table's `refinement` sub-struct; the next sweep of that
table replaces both together.

**`filter_level_reference(x)`** — the hardware-realization arithmetic behind the GUI's
Unity-Gain Noise Level readout: for an `x` V RMS white-noise source it returns `scale`,
`unityGainSpl`, `filteredRms`, `lutVoltage`, `normativeValue`, `referenceFrequency`.
`unityGainSpl = NormativeValue − 20·log10(scale)` — the same correction stated two ways;
a hardware chain anchors to one or the other, **never both** (see
[`documentation/calibration_notes/equalizer_hardware_level_double_correction.md`](https://github.com/dstolz/stimgen/blob/main/documentation/calibration_notes/equalizer_hardware_level_double_correction.md)).
Errors: `stimgen:calibration:Engine:noFilter`, `stimgen:calibration:Engine:notFir`.

**`describe`** — a plain-text account of the whole calibration (settings, coverage,
verification verdicts, notes); prints to the command window with no output argument.

### CalibrationData schema

Empty (`[]`) until a run completes; then a struct:

| Field | Populated by | Contents |
| --- | --- | --- |
| `tone` | `calibrate_tones` | `frequency`, `measurement`, `spl_db`, `voltage` (N×1), `burst_duration`, `gap_duration`, `conduction_delay_s`, `conduction_delay_sd_s`, `metrics`; `refine_tones` adds a `refinement` sub-struct |
| `click` | `calibrate_clicks` | `duration`, `measurement`, `spl_db`, `voltage` + `metrics`; `refine_clicks` adds a `refinement` sub-struct |
| `swept_sine` | `calibrate_swept_sine` | `frequency`, `measurement`, `spl_db`, `voltage`, chirp metadata (`duration`, `chirp_type`, `start_freq`, `stop_freq`) + `metrics` |
| `filter` | `design_filter` | `digitalFilter` object, or `[]` |
| `filterGrpDelay` | `design_filter` | group delay in samples |
| `filterSource` | `design_filter` | `"tone"` \| `"swept_sine"` — which LUT the taps came from |
| `filterDesign` | `design_filter` | the design options and achieved correction span |
| `toneTest` | `test_tones` | grid, drive voltages, measured levels, per-point errors, skipped points, verdict |
| `clickTest` | `test_clicks` | the same, for the click LUT |
| `filterTest` | `test_filter` | unfiltered vs. filtered response, ripple improvement, verdict |
| `background` | `measure_background` | noise floor, bands, tonal components, stability |

`metrics` carries per-point diagnostics: `calibrated_level_sensitivity_db_per_v`,
`noise_floor_db`, `snr_db`, `thd_db`, `h2_db`, `h3_db`, `repeatability`,
`clipping_headroom`. The swept-sine `metrics` additionally carry the full acoustic
characterization derived from the impulse response — phase and group delay, reflections,
reverberation and clarity, time-gated distortion. See
[`documentation/stimgen_SweptSineCalibration.md`](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SweptSineCalibration.md)
(Chan 2010; Farina 2000; Müller & Massarini 2001).

A saved `.esgc` therefore carries not just the lookup tables but the conditions they were
measured under, the noise floor they sit on, and the verification runs that checked them.

### Which table answers a tone lookup

`ToneLutSource = "swept_sine"` redirects tone lookups (and the filter lookups anchored to
them) to the swept-sine table — both are on the same SPL/voltage scale. It falls back to
the direct tone table when no sweep exists, so setting it before measuring is harmless, and
nothing is ever deleted.

`resolve_tone_lut_` is the **single definition** of that choice. `compute_adjusted_voltage`
scales stimuli through it and `test_tones` verifies through it; a second copy of the rule
would let the test check a table nothing plays through.

**A redirect in force announces itself, in red.** It substitutes one measured table for
another underneath every tone — and every `"filter"` lookup anchored to tones — with
nothing in the stimulus, the bank, or the recording to say so, which makes the log the only
place it can be seen. The notice comes from `resolve_tone_lut_` for the same reason the
rule lives there: it has to cover playback, refinement and testing alike, and a copy per
caller is a copy that goes stale.

It is **latched**, so a table consulted once per variant does not shout once per variant —
loud once at verbosity 0, then debug-level. `set.ToneLutSource` re-arms it, so toggling the
source announces itself again. `AbortSet` means assigning the value already in force never
reaches the setter, so restoring a `.esgc` or re-running `set_configuration` with the same
options is not a change and does not re-arm.

With `ToneLutSource = "swept_sine"` but no swept-sine data, the fallback to the tone LUT is
reported at verbosity 2 instead — it is a non-event, not a substitution.

### Live updates

`emit_live_(stage, phase, ...)` broadcasts one `LiveUpdate` per measurement, gated by
`ShowLivePlots`. Stages: `reference`, `background`, `latency`, `tone`, `click`,
`swept_sine`, `tone_test`, `click_test`, `filter_test`. The payload context carries the
active `SpectralWindow`/`SpectralFftLength`, so a renderer transforms the record exactly
the way the engine measured it — the peak on the spectrum panel *is* the number that went
into the LUT — and the `latency` stage carries the correlation curve the delay was chosen
from. Payload construction is guarded and its failure latched once per run — display is
never worth a measurement — and `LiveMonitor.update` latches its own render errors the
same way. `Engine.plot_signal` / `plot_spectrum` / `plot_transfer` / `plot_reset` survive
only as deprecated shims that forward to an attached monitor.

`LiveMonitor`'s `Axes=` argument accepts three forms: the historic shared triplet
`[signal spectrum transfer]` (background and latency draw over the transfer axes), a
five-vector that gives background and latency their own panels, and a **struct** — a
panel per stimulus (`signal`, `spectrum`, `tone`, `click`, `swept_sine`, `filter_test`,
`background`, `latency`, plus optional detail axes such as `tone_detail` and
`swept_impulse`; missing fields mean "absent", not error). The struct form is what
CalibrationGui's six-tab layout uses, and it is why nothing overwrites anything any more.
`DecimateWaveforms` (default true) draws long records as per-block min/max envelopes —
every block's peak survives, so clipping still reads — and the View menu's
Full-Resolution Waveforms item turns it off. Public draw entry points a host can call:
`show_calibration`, `show_background`, `show_latency`, `show_filter_test`,
`show_engine_state`.

Given no axes at all, the monitor builds its own window — which is what a scripted
calibration with no GUI gets:

![The standalone LiveMonitor window during a tone sweep: Response at the top left showing eight recorded tone bursts over their grey excitation envelope, Spectrum below it in dB SPL with the previous measurement drawn as a grey ghost, and a full-height Tone sweep panel on the right captioned "44/44, complete in 0:06, 79.2-92.4 dB SPL (13.1 dB span)" carrying the measured level curve, the required drive voltage on a second axis, an orange circle marking an unreachable point, and an A-weighting curve anchored at 1 kHz](images/LiveMonitor.png)

```matlab
eng = stimgen.calibration.Engine(adapter);
eng.set_configuration(ShowLivePlots=true);
mon = stimgen.calibration.LiveMonitor(eng);   % no Axes= : it makes its own figure
mon.Weightings = "A";
eng.calibrate_tones();                        % panels fill in as measurements land
```

The three panels above are the shared triplet, drawn from the same `LiveUpdate` stream and
by the same `render_*` methods that fill CalibrationGui's tabs — the window is a different
set of axes, not a second renderer.

## Calibration coupling

A stimulus class's `CalibrationType` constant selects which LUT
`StimType.apply_calibration` interpolates **and which property supplies the lookup key**:

| `CalibrationType` | LUT | Key |
| --- | --- | --- |
| `"tone"` | tone (or swept sine, per `ToneLutSource`) | `Frequency` |
| `"click"` | click | `ClickDuration` |
| `"filter"` | filter/equalizer (+ tone anchor) | — (broadband) |
| `"swept_sine"` | swept_sine | geometric mean of `Start`/`StopFrequency` |

`compute_adjusted_voltage` interpolates with `makima` and then scales by
`10^((level - NormativeValue)/20)`. `"noise"` is accepted as a legacy alias for
`"filter"`, and a filter/noise lookup with a non-finite key falls back to
`ReferenceFrequency`.

**A new calibration mode therefore requires coordinated edits** in `Engine`,
`apply_calibration`, and the subclass constant — it is the one place adding a stimulus
type can ripple outward.

Per-instance strategies: `CalibrationType` is `Constant`, so classes whose content varies
(`SoundFile`, `Patch`) instead override `apply_calibration`/`apply_normalization` and
expose instance properties (`CalibrationMode`, `LevelReference`, `AnchorFrequency`).
Both reach the tone LUT through the existing
`compute_adjusted_voltage("filter", value, level)`.

## StimCalibration

Two construction modes: offline (`StimCalibration()` + `load_calibration('rig.esgc')`)
and measurement (`StimCalibration(adapter)`, which builds an Engine and launches the
GUI). It proxies `CalibrationData`, `MicSensitivity`, `ReferenceLevel`,
`ReferenceFrequency`, `NormativeValue`, `ExcitationSignalVoltage`,
`CalibrationTimestamp`, `AdcGain`, `DacAttenuation`, and `Notes` to the Engine (plus
method proxies for `test_clicks` and `filter_level_reference`), and
`compute_adjusted_voltage` is what `StimType.apply_calibration` actually calls.

Restore path: Engine properties are protected, so `loadobj` rebuilds through
`Engine.restore(s)` — which accepts both field spellings in circulation
(`ExcitationVoltage` from `.esgc`, `ExcitationSignalVoltage` from
`StimCalibration.toStruct`) and leaves missing fields untouched, so partial structs from
older files are safe.

Attaching to stimuli: assign `stim.Calibration = cal` (a `StimPlay` forwards it to its
wrapped stimulus; `StimPlayer` exposes **Calibration ▸ Load Calibration**), set
`ApplyCalibration = true`.

## CalibrationGui lifecycle

The GUI keeps a single `Host` reference and delegates every hardware step:
`host.loadProtocol(path)` → `host.connect()` → `host.setMode("Preview")` →
`host.calibrationAdapter()`. Which device drives calibration is the **host's** decision.
Runtime menu actions without a host raise `stimgen:calibration:CalibrationGui:noHost`.
Adapter/interface requirements are listed in
[Hardware Integration](Hardware-Integration#calibration-adapter-requirements).

Controls are grouped by what they do rather than by which class owns them: reference and
background (the two steps that play nothing) together, then the three sweeps, then the
verification runs — each test under the sweep it checks, and both LUT tests ahead of the
equalizer, since a filter designed on a bad table inherits that error. Enable rules follow
the data: live measurement requires an adapter, **Design Filter** requires a frequency LUT,
each test requires the thing it tests.

The three **Options** dialogs are modal views over Engine state: every setting is pushed
to the engine the moment it is entered (a window may be closed by run time, so
apply-at-next-run would silently depend on whether it happened to be open), and
`sync_hardware_dialog_` is the one direction data flows back. The conduction-delay
readout lives in the pinned footer of the controls column — it updates per acquisition
during a sweep, so it is something to watch during a run, not a rig fact in a settings
window. The GUI shows `AmbientTemperature` in °F and converts at the GUI boundary; the
Engine, preferences, and `.esgc` all keep °C.

Plot views are the tab strip's job: a `LiveMonitor` constructed with the struct `Axes=`
form draws each measurement into its own panel, `sync_display_controls_` is the single
writer keeping the View menu, the display toolbar toggles, and the Display checkbox
mirroring the monitor's state, and switching tabs redraws nothing.

Dialog unit note: the GUI collects click durations and chirp duration in **ms** and
converts once before calling the Engine (whose signatures stay in seconds); stored dialog
preferences use `clickDurationsMs`/`sweptSineDurationMs` keys so pre-milliseconds
preferences are not reinterpreted.

## File format

`.esgc` = Engine state as a MAT file (`Engine.save`/`Engine.load`); legacy `.sgc` loads
only. Besides the tables and configuration, the file records the conditions of
measurement — `AmbientTemperature`, `ToneRampDuration`, `SpectralWindow`/
`SpectralFftLength`, `AdcGain`/`DacAttenuation`, and `Notes` — each read back behind an
`isfield` guard, so older files load at the defaults. `.esgc` files are gitignored — they
are local calibration output.

### Schema version

`Engine.save` stamps `version = 2`. `Engine.load` errors on a file with **no** version
field at all (`stimgen:calibration:Engine:missingVersion`), and warns — loudly, in red —
when it opens a **version 1** file whose `ReferenceLevel` is not 94 dB:

> Calibration "…" was saved on the old level scale, which added the *L* dB calibrator level
> on top of the 20 µPa reference. Every level in it is …

Version 1 and 2 **agree exactly at the default 94 dB calibrator**, which is why that is the
one setting the warning stays silent for. Anything else is off by `ReferenceLevel − 94` dB
and should be re-measured.

It is **reported rather than corrected**. The correction is only arithmetic — the tone,
click and swept-sine voltages scale by `10^((ReferenceLevel−94)/20)` and their `spl_db`
shift by `−(ReferenceLevel−94)` — but a rig whose levels were visibly wrong may already
have been compensated somewhere else, and silently moving measurement data underneath a
user who cannot see it happen is worse than telling them plainly.

`Engine.restore(s)` applies the same check to a struct rather than a file. It exists
because the measurement properties are `SetAccess = protected`, so callers outside the
class — notably `StimCalibration.loadobj`, rebuilding a calibration out of a `.spl` bank or
a serialized `StimType` — cannot assign them directly. It is the supported entry point,
accepts either field naming (`ExcitationVoltage` or `ExcitationSignalVoltage`), and leaves
missing fields at their current values so a partial struct from an older file is safe.
