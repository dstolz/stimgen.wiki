# Spot-Checking a Stimulus

Play one stimulus through the rig, record it, and read one number: how far the level that
came back is from the level that was asked for.

![The SpotCheck window: the stimulus and the recording on a linked time axis, their two spectra on one frequency axis, and a table of measured values beside a panel of capture settings](images/SpotCheck.png)

## What it is for

A calibration answers *"what voltage produces 70 dB SPL at 4 kHz?"*

It does not answer *"does **this** stimulus — the one about to run in the experiment —
actually come out of the speaker the way it was asked for?"* That is a different question:
it is about a whole waveform rather than a table point, and it gets asked minutes before a
session rather than during a calibration.

Reach for a spot check when:

- you have a calibration already and want to confirm this stimulus comes out at the level
  it asks for;
- you want to see what the rig did to the waveform — rolloff, distortion, a clipped input
  stage — **before** a session rather than after it;
- you want a saved record of that check, with both waveforms and every metric.

Everything on screen besides the headline error exists to tell you whether to believe it.

## Quick start

```matlab
addpath('C:\src\stimgen')

adapter = stimgen.calibration.WindowsSoundCardAdapter(SampleRate=48000);
sc = stimgen.SpotCheck(adapter);
sc.load_stimulus('C:\banks\session.spl');   % pick an item if the bank has several
% press Run
```

Constructor arguments are **identified by type**, so an `Engine`, an `HwAdapter`, a
`HardwareHost` and a `StimType` may be given in any order — or by name (`Engine=`,
`Adapter=`, `Host=`, `Stimulus=`, `Label=`, `Show=`). Same convention
[the Calibration GUI](Calibrating-Your-Rig) uses.

With **no adapter** the window still opens and a stimulus can still be loaded and
inspected; only **Run** is unavailable. That matches
[StimPlayer](The-StimPlayer-GUI) and the Calibration GUI.

Headless, against an already-calibrated engine:

```matlab
eng = stimgen.calibration.Engine.load('rigB.esgc');
eng.set_adapter(adapter);

sc = stimgen.SpotCheck(eng, Stimulus=myTone, Show=false);
r  = sc.run;

fprintf('%.1f dB asked, %.1f dB measured, %+.2f dB error\n', ...
    r.stimulus.requested_level_db, r.measured.level_db_spl, r.measured.level_error_db);

sc.describe                       % the whole thing in words
sc.save_results('spotcheck.mat')
```

## What it is built from

Three pieces already existed. `SpotCheck` joins them and **adds nothing to the analysis**.

| Piece | Role |
| --- | --- |
| `Engine.play_and_capture` | Plays and records, through whatever `HwAdapter` the rig has, on the same acquisition path every calibration uses |
| `stimgen.CapturedSignal` | Carries the microphone record as a `StimType`, so a recording can go wherever a stimulus goes |
| [`StimInspector`](The-Stimulus-Inspector) | Characterizes it — waveform, envelope, spectrum, spectrogram, harmonics, and the full metrics table |

The window itself only sets the capture up, runs it, reports the handful of numbers that
compare the two waveforms, and opens an inspector on each so they can be read side by side.

Two plots live in the window rather than in an inspector, and only because they are about
the **pair**: the two waveforms on a linked time axis, and their two spectra on one
frequency axis. Neither is a view of a single signal, which is all an inspector holds.

## How the level is measured

This is the part worth understanding, because it is what makes the reported error
trustworthy.

**The measurement follows the stimulus's `CalibrationType`, so the level is measured the
same way the table that calibrated it was measured.**

| `CalibrationType` | Measured as | Why |
| --- | --- | --- |
| `tone` | Spectral RMS at the tone frequency | The tone LUT is built from exactly this estimate (`Engine.spectral_rms`) |
| `click` | Peak, converted to an RMS equivalent (÷√2) | The click LUT is built from a peak, and a click train is mostly silence — an RMS would read tens of dB low |
| everything else | Broadband RMS | Noise, TORC and sound files have no single frequency to anchor to |

Measuring a tone with a broadband RMS instead would fold every bit of room noise in the
record into the number, and read as a calibration error of a decibel or two that is not
there.

Volts become dB SPL through `Engine.spl_from_volts` — the **one** conversion the whole
package reads a level through:

```
dB SPL = 20*log10( (volts / MicSensitivity) / 20e-6 )
```

The calibrator's `ReferenceLevel` is deliberately **not** in it; it enters once, in
`calibrate_reference`, where it turns recorded volts into `MicSensitivity`. A spot check
reporting a level on a scale of its own would be worse than useless — it would disagree
with the very tables it exists to check. See
[Calibrating Your Rig](Calibrating-Your-Rig#where-referencelevel-enters--and-where-it-must-not).

> [!IMPORTANT]
> The **level error** is only reported when the stimulus is genuinely calibrated —
> `ApplyCalibration` is on **and** it carries calibration data. Otherwise the measured
> level is still real, the requested one is not, and a warning says so.

## The capture

`play_and_capture` surrounds the waveform with silence, and both halves earn their keep.

| Setting | Default | What it is for |
| --- | --- | --- |
| **Pre Delay** | 0.05 s | Where the noise floor is measured — an in-situ floor for *this* record, under the conditions the stimulus was captured in, at no extra acquisition |
| **Post Delay** | 0.05 s | The room the response has to arrive late in. It **bounds the delay search** |
| **Repeats** | 1 | Acquisitions to average, each aligned on its own measured delay first |

> [!WARNING]
> **Post Delay must be longer than the rig's round-trip latency** — acoustic flight time
> plus converter latency — or the tail of the response falls outside the record and cannot
> be recovered. When the search hits this bound, the result says so, loudly
> (`delay_at_bound`).

The response is then cut back to the stimulus's own time base using the delay measured
**from the record itself**, which is what puts the two waveforms on one axis.

`Repeats` above 1 lowers the noise on the response but **not** on the noise floor it is
compared with, so the reported SNR becomes pessimistic by up to `10*log10(Repeats)` dB. The
result warns when this applies; at the default of one acquisition the two agree exactly.

### Why alignment uses the correlation peak

`play_and_capture` deliberately does **not** use `Engine/align_response_`.

That method takes the *first* causal sample to rise above the pre-excitation correlation
floor, because it serves `measure_conduction_delay`, where a delay becomes a **distance**
and following the strongest return instead of the first arrival would measure a wall
reflection and overstate the path. That rule is right for the click probe it was built
around.

It is not right for an arbitrary stimulus. A first-crossing test is only as good as the
threshold under it, and for a continuous excitation the negative-lag floor and the early
causal lags are the same order of magnitude — so the crossing lands wherever the
correlation noise happens to poke through first. Measured against a simulated rig with a
known **137-sample** delay:

| Stimulus | First-crossing rule | Correlation peak |
| --- | --- | --- |
| Noise | 27 / 128 / 130 (varies per draw) | 137 |
| Tone 4 kHz | 0 | 138 |
| Tone 500 Hz | 41 | 139 |
| Click train | 137 | 137 |
| Swept sine | 0 | 138 |
| AM noise | 125 / 128 | 137 |

Nothing here becomes a distance, so there is no reflection to guard against. What this
alignment is *for* is superimposing the two waveforms so they can be compared, and the
correlation peak is the definition of the shift that does that best.

For a **periodic** stimulus the peak is ambiguous to within one period — a steady 4 kHz
tone correlates almost as well 12 samples out as on the nose. That is a real ambiguity
rather than an error, and it is harmless: every level and spectrum is computed over the
whole span, where a shift of one period compares like with like. Only the waveform plot can
show it, as a phase offset. `capture.align_quality` reports how unambiguous the peak was;
it sits near 2 for a sustained tone **by nature, not by fault**, so treat it as a
diagnostic rather than a pass/fail.

## Sample rates

The stimulus and the hardware must **already agree**. `run` will not change the stimulus to
make them: altering `Fs` regenerates the waveform, and quietly editing an object a caller is
about to run in an experiment is not this tool's decision to make.

It raises `stimgen:SpotCheck:sampleRateMismatch` instead, and **Match Rate**
(`match_hardware_rate`) is the explicit fix.

## Variants

Running a stimulus with [vectorized properties](Working-with-Variants) advances its variant
cycle **exactly once per run**, so successive runs walk the combinations — which is how a
whole bank item gets spot checked rather than only its first variant. The panel shows which
combination is active.

The waveform is regenerated only when `Signal` is empty, so what is measured is the
waveform the object is actually holding. For a noise stimulus this matters: regenerating
would draw a *different* waveform than the one being reported on.

Values are read through `StimType.active_variant_values`, which reports the combination
that produced the current signal **without selecting a new one**. `selected_value` could not
be used, because outside a variant cycle it reselects — asking would change the answer.

## Results

`run` returns, and leaves on the object, a struct:

| Field | Holds |
| --- | --- |
| `stimulus` | What was asked for: class, label, file, fs, duration, calibration type, requested level, how it was measured, anchor frequency, variant state, parameter summary |
| `measured` | What came back: level, error, rms, peak, crest factor, noise floor, SNR, THD, fundamental, clipping, conduction delay |
| `capture` | The raw struct from `play_and_capture`, waveforms included |
| `stimulus_metrics`, `capture_metrics` | Full `StimInspector.signal_metrics` structs for both waveforms, so every number the inspector shows for either is in the saved result too |
| `engine` | Mic sensitivity, reference level, output ceiling, AC coupling, spectral window, notes |
| `warnings` | Everything that qualifies the numbers above |

`save_results` writes all of that to a plain `.mat`, together with the stimulus in
serialized form and the recording. **It is deliberately not a new file format**: `load`
opens it and every field is a struct of doubles and strings. A saved spot check is meant to
be readable in a year, when the rig has moved and the bank has been edited, so it carries
its own context rather than a reference to it.

`save_screenshot` writes the whole window — both plots and the table — to an image, for the
cases where the picture is the evidence.

## The warnings

They are the reason to trust or distrust the headline number, and they are worth reading:

- the stimulus is **not calibrated**, so the requested level is nominal;
- the **delay search hit its bound**, so the record was probably cut in the wrong place;
- the **recording is clipped**, so every level is understated;
- the **excitation exceeds the output ceiling**, so the converter clipped it before the
  speaker saw it;
- the record is **close to the noise floor**, so the level and the distortion figures are
  dominated by noise;
- **several acquisitions were averaged**, so the SNR is pessimistic.

## `stimgen.CapturedSignal`

A recorded waveform wearing the `StimType` interface.

It exists so `StimInspector` can read a recording: the inspector characterizes a
`StimType`, and a bare vector cannot be handed to it. Wrapping the vector is much less
invasive than teaching the inspector a second kind of input, and it buys `plot`, `play` and
`plot_spectrogram` for free.

> [!IMPORTANT]
> **Nothing is done to the samples.** `update_signal` copies `Waveform` into `Signal` and
> stops: no normalization, no gate, no calibration voltage. That is the entire point. A
> recording is evidence, and the measured amplitude in volts *is* the evidence; a class
> that renormalized it would destroy the one number the capture was made to obtain.

`ApplyCalibration` and `ApplyWindow` default to `false` to match, and neither is offered in
the generated panel. `Duration` is derived from the record, as `SoundFile` derives it from
the selected file.

Two things about it are deliberate and easy to trip over:

- **It lives in a class folder** (`@CapturedSignal/`) rather than as a loose
  `+stimgen/*.m` file, so `StimType.list()` does not glob it. A recording is not a stimulus
  and must never appear in a stimulus dropdown. Self-excluding by construction beats a name
  someone has to remember to add to an exclusion list.
- **`Waveform` is absent from `UserProperties`**, because that is what
  `get_variant_source_values_` scans for variant axes — a record of a million samples would
  otherwise become a million variant combinations. The consequence is that it does **not**
  survive `toStruct`/`fromStruct` or a `.spl` bank. It is a *session object*, not a
  persistence format; use `SpotCheck.save_results` to keep a capture.

## See also

- [Calibrating Your Rig](Calibrating-Your-Rig) — the measurement this checks
- [The Stimulus Inspector](The-Stimulus-Inspector) — the analysis this tool delegates to
- [Calibration Internals](Calibration-Internals) — `play_and_capture`, and the dB SPL scale
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [`documentation/stimgen_SpotCheck.md`](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SpotCheck.md) — the per-class reference
