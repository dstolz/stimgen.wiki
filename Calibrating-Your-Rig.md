# Calibrating Your Rig

Calibration measures the relationship between the voltage your hardware outputs and the
actual sound pressure level (SPL) produced at the speaker or earphone. Without it, there
is no reliable way to know what level a stimulus will be in dB SPL. The result of a
calibration session is an **`.esgc` file**; once attached to your stimuli, requested
levels are delivered accurately.

![CalibrationGui after a full calibration: the Microphone, Calibration, Verification & Equalization, Display and Notes sections down the left column; Response and Spectrum panels at the top right showing a recorded 4 kHz tone burst and its spectrum; and the Tones tab below holding a lookup table that runs from 80 to 93 dB SPL across 100 Hz to 24 kHz, with per-frequency SNR, THD and harmonic levels on the panel underneath](images/CalibrationGui.png)

*The window after a complete session. The controls column carries the whole workflow top
to bottom; the Response and Spectrum panels always show the record being acquired right
now; and the six tabs under them — Tones, Clicks, Swept Sine, Filter Test, Background
Noise, Conduction Delay — each keep one measurement and never overwrite each other.*

> [!NOTE]
> **Every calibration screenshot on this page comes from a simulated rig**, not a real
> one: a synthetic closed-field speaker with a 3.2 kHz resonance and a 9 kHz notch, a
> 50 mV/Pa microphone, and a booth with a 30 dB SPL noise floor and a 0.99 m speaker-to-mic
> path. Each curve is genuine output of the same measurement code your rig runs — only the
> loudspeaker is imaginary. Expect the same shapes and different numbers.

Every method below shares the same chain: an excitation is played at **Excitation
Voltage**, the microphone record is acquired, a level in volts is measured from it, and
that level becomes dB SPL through the microphone sensitivity established by the reference
step —

```
spl_db  = 20*log10( (measured_rms / MicSensitivity) / 20e-6 )
voltage = ExcitationVoltage * 10^((NormativeValue - spl_db)/20)
```

— where `voltage` is the entry stored in the lookup table: the volts that produce
**Normative Value** dB SPL at that frequency or duration. Playback then scales away from
that anchor by `10^((level - NormativeValue)/20)`. What differs between methods is only
the excitation and how the level is measured from the record.

### Where `ReferenceLevel` enters — and where it must not

`ReferenceLevel` describes the **calibrator**, not the level scale. It is read in exactly
one place — the reference step — to turn the recorded volts into a sensitivity:

```
pressure       = 20e-6 * 10^(ReferenceLevel/20)     % Pa the calibrator produces
MicSensitivity = recorded_volts / pressure          % V/Pa
```

Every level afterwards is read through the formula above, which knows only the 20 µPa
reference. So a 94 dB calibrator and a 114 dB one give *different* sensitivities for the
same microphone — which is the point — and *identical* levels from it afterwards, which is
also the point.

> [!WARNING]
> **Fixed in `.esgc` schema version 2.** Earlier versions added `ReferenceLevel` to the
> level formula as well, counting the calibrator twice. The error is exactly
> `ReferenceLevel − 94` dB: nothing at the default 94 dB setting, and **20 dB on a 114 dB
> calibrator** — in the direction that makes the rig play *quieter* than requested.
>
> `Engine.load` warns when it opens a version 1 file whose `ReferenceLevel` is not 94, and
> those calibrations should be re-measured. **Files taken at 94 dB are unaffected.**

## What you need

**Hardware**

- A **measurement microphone** positioned where sound levels matter (at the animal's
  ear, or inside a sound delivery tube).
- A **calibrator** (pistonphone / sound level calibrator) producing a known SPL at a known
  frequency — most commonly 94 dB SPL at 1000 Hz — to measure microphone sensitivity.
- The **speaker or earphone** you will use experimentally, driven through the same
  amplifier chain as in experiments.

**Software**

- Lab hardware (TDT etc.): a host application protocol file (`.eprot`) with a
  calibration-capable hardware interface.
- Windows sound card: no protocol needed — use the programmatic workflow below.

---

## The methods at a glance

| Step | Button | Plays | Measures | Writes |
| --- | --- | --- | --- | --- |
| Reference | **Measure Reference** | nothing (calibrator is the source) | level at the reference frequency | `MicSensitivity` |
| Background | **Measure Background** | nothing | noise floor, bands, tonal components | `background` |
| Conduction delay | **Measure Conduction Delay** *(also measured automatically per acquisition)* | a click | speaker-to-mic + converter latency | `ConductionDelay` (not saved) |
| Discrete tones | **Calibrate Tones** | gated tone-burst trains | level per frequency | `tone` |
| Clicks | **Calibrate Clicks** | single clicks | peak level per duration | `click` |
| Swept sine | **Calibrate Swept Sine** | log-sine chirp | full transfer function | `swept_sine` |
| Equalizer | **Design Filter** | nothing (design only) | — | `filter`, `filterGrpDelay`, `filterSource`, `filterDesign` |
| Tone LUT check | **Test Tones** | tone bursts at LUT voltages | level error vs. requested | `toneTest` |
| Click LUT check | **Test Clicks** | clicks at LUT voltages | level error vs. requested | `clickTest` |
| Filter check | **Test Filter** | chirp, raw and filtered | residual ripple | `filterTest` |

Only the reference and one transfer measurement (tones *or* swept sine) are required. The
rest are optional, and all of them accumulate into the same `.esgc` — a later sweep never
discards an earlier one.

---

## GUI walkthrough (recommended)

> [!NOTE]
> This walkthrough is the GUI's own guide: the window's **Help** menu and the two help
> toolbar buttons (the question mark and the book) open this page — there is no separate
> in-app quick start.

### 1. Open the GUI

```matlab
stimgen.calibration.CalibrationGui
```

All calibration buttons are disabled until hardware is connected — the status bar tells
you the next step.

![The same window before any hardware is attached: every measurement button greyed out, Mic Sensitivity still at its default 1.00000 V/Pa, all plot panels empty and captioned "no data" or "not measured", and a red status line reading "No adapter attached. Initialize Runtime From Protocol, then Attach Adapter"](images/CalibrationGui_offline.png)

*Offline. Speaker preview still works, and a saved `.esgc` can be loaded and read here,
but nothing can be measured until an adapter is attached.*

### 2. Connect hardware

**File ▸ Initialize Runtime From Protocol…** and select your `.eprot` file. The GUI
connects the hardware interface and attaches a calibration adapter automatically. On
success the status bar reads *"Adapter attached. Ready for live calibration."* and the
buttons enable. (**File ▸ Recent Protocols** re-runs this with a remembered path, and
**Attach Adapter** / **Disconnect Runtime/Adapter** manage the connection separately when
you need to.)

If the buttons stay disabled, the protocol doesn't meet the hardware requirements — see
[Troubleshooting](#troubleshooting) below.

### 3. Check the signal path

The **Options** menu holds three settings windows. Every setting in them is pushed to
the engine the moment it is entered — nothing waits for an OK button — and each window
is remembered per rig except where noted.

**Options ▸ Hardware and Analysis Settings…** shows what the adapter reports and how the
acquired signal is treated:

![The Hardware and Analysis Settings window: a read-only Sample Rate readout showing 48000 Hz, a Max Output Voltage field at 10.0, an AC Couple Acquired Signal checkbox left unticked, a "Hardware Gain (recorded, not applied)" section with ADC Gain and DAC Attenuation both at 0.0 dB, and a Spectral Analysis section with Analysis Window set to "Auto (per measurement)" and FFT Length to "Auto (next power of 2)"](images/CalibrationGui_hardware_settings.png)

| Field | Meaning |
| --- | --- |
| Sample Rate | Reported by the adapter (read-only); sets what frequencies and click durations are resolvable |
| Max Output Voltage (V) | Full-scale output of the rig. Verification skips any point that would need more than this rather than playing a clipped tone |
| AC Couple Acquired Signal | Zero-phase 20 Hz high-pass on every acquired record. Off by default so an existing rig's numbers do not change underneath it; turn it on when the input stage carries DC offset or baseline drift |
| ADC Gain / DAC Attenuation (dB) | **Recorded, not applied**: the sweep is measured *through* the chain, so its gain is already inside every table entry. These fields only document the chain in the saved file |
| Analysis Window / FFT Length | How a level is read off a record spectrally. `Auto` picks the pre-existing behavior (flat-top for level measurements, Hann for noise floors), so changing nothing changes nothing. A change re-analyses the last record on screen so you see its effect, and applies from the next measurement |

> [!IMPORTANT]
> AC coupling and the spectral-analysis options are *acquisition* settings, not display
> ones: they change the numbers that go into the table. Decide before you sweep, not
> after — nothing already in a lookup table is recomputed.

**Options ▸ Excitation Settings…** holds the drive: **Excitation Voltage (V)** (the
amplitude every sweep is played at, 1 V by default) and **Tone Rise/Fall Time (ms)** (the
cos² ramp on each edge of a calibration tone burst, 5 ms by default).

![The Excitation Settings window: just two fields, Excitation Voltage (V) at 1.000 and Tone Rise/Fall Time (ms) at 5.00, above a Close button](images/CalibrationGui_excitation_settings.png)

**Options ▸ Conduction Delay Settings…** configures the click probe: **Largest Delay to
Search (ms)** (50 by default), **Clicks in Probe Train**, and **Ambient Temperature
(°F)** — the temperature only converts a measured time of flight into an equivalent air
path for the readout; it never touches a level.

![The Conduction Delay Settings window: Largest Delay to Search (ms) at 50.0, Clicks in Probe Train at 1, and Ambient Temperature at 68.0 degrees F, with a paragraph underneath explaining that a brief click is played and the delay of its response measured, and reminding the operator to leave the speaker and microphone in their experimental positions and take the acoustic calibrator off the microphone](images/CalibrationGui_delay_settings.png)

### 4. Set parameters

| Field | Meaning | Typical value |
| --- | --- | --- |
| Reference Level | SPL your calibrator produces | 94 dB |
| Reference Frequency | Frequency your calibrator uses | 1000 Hz |
| Mic Sensitivity | Measured automatically in the next step | leave as-is |
| Normative Value | Target SPL the lookup tables are anchored to | 80 dB |

### 5. Measure reference

Place the calibrator on the microphone, turn it on, and click **Measure Reference**.

> [!NOTE]
> **Nothing is played.** The tone comes from the calibrator, not the rig — that is the
> whole point of the step, since a known acoustic level at the microphone is what turns
> recorded volts into pascals.

The engine records the microphone for one second, reads the level at
**Reference Frequency**, and computes sensitivity in V/Pa.

A record with no tone at that frequency (SNR below 20 dB) fails with
`stimgen:calibration:Engine:noReferenceTone` rather than storing a sensitivity derived
from noise — check that the calibrator is on, seated, and set to the frequency and level
in the fields above. Watch the harmonic markers on the spectrum: the entire dB scale rests
on this one number, and a distorted or drifting reference tone is the cheapest failure to
catch.

> [!WARNING]
> Then **remove the calibrator** and position the microphone at your experimental
> measurement point. Every measurement from here on assumes the microphone hears the
> speaker, not the calibrator.

### 6. Measure background

Click **Measure Background** with everything running as it will during an experiment (fans,
amplifiers, water pumps). Nothing is played; the engine records silence — by default three
2-second records — and characterizes what the room and rig contribute on their own.

This is the floor every other measurement sits on. A tone calibration point only means what
it says while the tone is well above it, and a behavioural threshold cannot be lower than
it. Recording it explicitly turns "the SNR looked fine" into a number saved with the
calibration and comparable across days. Results appear on the **Background Noise tab**:
overall level in dB SPL and dBA, third-octave bands, prominent tonal components with
mains detection, and whether the room held steady across records.

![The Background Noise tab: 1/12- and 1/3-octave band curves and an A-weighted curve from 40 Hz to 20 kHz, a dotted broadband line at 30 dB SPL, and a red marker labelled 59 Hz on a low-frequency peak. The caption reads 30.2 dB SPL, 21.2 dB(A), 1 s x 3, loudest band 19953 Hz at 16.6 dB SPL, 60 Hz mains x1 at 11.5 dB SPL, 50 dB below the 80 dB SPL normative level](images/CalibrationGui_background.png)

*A floor with two distinct causes visible at once: low-frequency rumble with a mains line
picked out of it at 59 Hz, and converter hiss rising toward 20 kHz. The dotted line is the
broadband total; the caption states the headroom to the normative level, which is the
number that says whether the floor matters.*

> [!TIP]
> Run the reference first — without it, the levels are volts dressed as pascals.

**Measure Conduction Delay** (under the background button) is the standalone latency
probe: a click is played and the delay of its response measured, giving the speaker-to-mic
propagation plus converter round-trip as one bulk delay. The result — delay, equivalent
air path at the configured temperature, and whether the click response was trustworthy —
appears in a dialog and on the **Conduction Delay tab**. You rarely *need* to run it: a
tone sweep measures its own delay on every acquisition (next step), and the footer readout
under the controls fills in live as each one lands. Red footer text means that record's
probe was untrustworthy and the sweep fell back to whole-record cross-correlation.

The **Conduction Delay tab** draws the correlation the delay was chosen from, together
with a **detection threshold** — the largest peak of the correlation at *negative* lags,
measured just before the excitation played and therefore noise by definition. The measured
delay is the **first causal sample that rises above that line**: the direct arrival's
onset, not the correlation's maximum, which speaker ringing or a reflection can pull later
than the arrival and so overstate the delay (and the distance read from it). The probe
response in volts is drawn on the right-hand axis over the same lag axis, so the arrival
the correlation points at is visible as a waveform rather than inferred.

A single narrow correlation spike is a delay worth trusting; a broad hump, or a second
comparable peak, means a room, a resonance or an aliased click train, and the reading
should be repeated before it is used.

![The Conduction Delay tab: a normalized click correlation against delay after click onset, flat near zero until a single narrow spike just before 3 ms, with a vertical orange line labelled 2.896 ms through it, a red dotted detection floor at 0.57 and the probe response in volts drawn faintly on the right-hand axis. The caption reads Conduction delay 2.896 ms, ~0.99 m of air at 343.2 m/s (68.0 degrees F), peak 41.84 mV over 43.5 microvolt noise, searched 0-50.0 ms](images/CalibrationGui_delay.png)

*What a trustworthy probe looks like: one narrow spike, the measured delay sitting on its
leading edge rather than its peak, and everything else well under the detection floor.*

### 7. Calibrate tones

Click **Calibrate Tones**. The dialog asks for a frequency vector (e.g.
`logspace(2, 4, 50)`; blank = the default 50-point log sweep from 100 Hz to 51.2 kHz,
truncated at Nyquist) and a repeat count (1 by default; 3–5 in noisy environments).

The whole sweep is pregenerated as **trains of gated tone bursts** — 100 ms bursts with
cos² ramps (5 ms per edge by default; **Options ▸ Excitation Settings…**), separated by
50 ms of silence, in trains of at most 2 seconds — and each train is played with a single
hardware transaction per repeat. A probe click rides at the head of every acquisition and
measures that record's conduction delay, because acquisition latency is only guaranteed
*within* a record. Each burst is then cut out at its known position, shifted by that
delay, and its steady-state middle (ramps excluded) is measured spectrally. Because
bursts are separated in time rather than in frequency, the analysis holds for any
frequency list — adjacent points may sit closer together than their spectral lobes are
wide.

Alongside the level, each point records SNR, noise floor, THD with second and third
harmonics, across-repeat repeatability, and clipping headroom.

The finished table is the **Tones tab** in the screenshot at the top of this page: the
lookup table on the upper panel with the drive voltage each point needs on the right-hand
axis and a dashed line where the output ceiling makes a level unreachable, and the
per-point SNR, THD and harmonic levels on the panel underneath — the diagnostics that say
whether a point is worth trusting, not just what it measured.

**Iterative Level Refinement** (the checkbox on the Calibrate Tones row) closes the loop
after a sweep: the finished table is *tested at its own points* — each played at the
drive voltage the table asks for — and every reliable point's stored voltage is corrected
by the level error it measured, for up to a set number of passes or until every point
lands within a target accuracy (the sweep dialog gains those two fields, default 3 passes
and 1 dB). The committed table is always one a test just verified; a correction is never
applied after the final pass, and an interrupted refinement restores the unrefined table.
If it does not converge, the alert says so and the unreliable points are left uncorrected
— raise the averages or loosen the target. The same checkbox applies to click sweeps.

### 8. Test tones

Click **Test Tones**. This is the step that tells you whether the calibration works: the
software asks the table what voltage each test frequency needs for a requested dB SPL,
plays a tone at exactly that voltage, measures it, and reports the difference. It is the
same lookup a `Tone` stimulus goes through in an experiment, and the same burst
segmentation the sweep used.

By default it tests the **geometric midpoints between LUT frequencies** — the frequencies
the calibration never measured, where interpolation is doing all the work — at three levels
(Normative Value −20, −10, and 0 dB), which also exercises the assumption that level scales
as 20·log10 of drive voltage. Points needing more than **Max Output Voltage** are skipped
and reported rather than played into clipping.

The status line reports PASS/FAIL, the worst error and where it happened, and the mean
bias, against a 3 dB tolerance. A uniform bias points at the reference measurement or the
Normative Value; scattered errors point at a tone sweep too sparse for the response's
structure — recalibrate with a finer frequency list. The result is stored as `toneTest`, so
the saved file records that its table was verified.

### 9. Calibrate and test clicks

Needed for `ClickTrain` stimuli, whose level depends on click duration rather than
frequency. **Calibrate Clicks** collects a duration vector (in **ms**) and a repeat count;
blank gives the default 10-point octave series from 10 µs to 5.12 ms. Any duration shorter
than one sample at the current rate is skipped and listed in the log.

A click's level is measured as the **peak** of the record, converted to an RMS equivalent
(÷√2) so it lands on the same dB scale as the tone table. Clicks are broadband and brief,
so there is no burst schedule and no conduction delay to resolve.

**Test Clicks** verifies that table the same way **Test Tones** verifies the tone table:
drive voltages come from the LUT, default durations are the geometric midpoints between LUT
durations, and several levels are tested. The result is stored as `clickTest`.

![The Clicks tab: a click lookup table plotted against click duration on a log axis from 0.02 to 5 ms, rising from 85 dB SPL at the shortest duration and flattening near 90 dB SPL beyond about 0.1 ms, with a dashed output ceiling just above it; underneath, click distortion and SNR against the same duration axis. The caption reads 9 durations, 0.02-5.12 ms, 85.3-90.1 dB SPL, median SNR 22 dB](images/CalibrationGui_clicks.png)

*The click table's x-axis is duration, not frequency — that is the whole reason clicks get
a table of their own. Level climbs with duration and then saturates once the click is long
enough to fill the speaker's passband, and the shortest clicks are the ones whose SNR
gives out first.*

### 10. Calibrate swept sine

**Calibrate Swept Sine** measures the whole transfer function in one shot with a log-sine
chirp (naturally pink spectrum, ~4 dB crest factor against 11–14 dB for filtered
MLS/noise, 10–100× faster than stepped tones). The dialog collects chirp duration (in ms,
1 s default) and a repeat count (4 by default).

The excitation sweeps a sixth of an octave past both ends of the band it reports, so no
reported point is read off the chirp's roll-off, and trailing silence is appended so the
decay is still being recorded after the sweep ends. The excitation/response pair is
deconvolved into an impulse response, from which the engine derives not only the frequency
response — sampled onto the same SPL/voltage table shape as the tone sweep — but phase and
group delay with the minimum-phase/excess split, reflection arrival times and levels,
reverberation time per octave band, clarity and definition, and time-gated harmonic
distortion.

**Tone Lookup From Swept Sine** (the checkbox under the sweep buttons) redirects tone
lookups to that table. Both tables are on the same SPL/voltage scale, so either can answer
a tone lookup; nothing is deleted, and unchecking it restores the direct tone table
instantly. After switching, re-run **Test Tones** — the table serving tone lookups has
changed, and it is the one that now has to be right.

![The Swept Sine tab: the swept sine lookup table from 100 Hz to 20 kHz, 80 to 93 dB SPL, tracing the same speaker response as the tone table; underneath and to the left, response flatness and group delay on twin axes showing 14.6 dB ripple and 4.04 ms of delay variation; and to the right, the deconvolved impulse response over 30 ms with dashed markers for the arrival and the first reflection, captioned RT60 53 ms, C50 68.7 dB, DRR 20.0 dB](images/CalibrationGui_swept.png)

*One chirp, three panels: the same level-versus-frequency table the tone sweep builds, plus
two things a stepped sweep cannot produce at all — the phase/group-delay structure, and the
impulse response the reflection arrivals and reverberation time are read off.*

### 11. Design and test the equalizer

**Design Filter** fits an arbitrary-magnitude FIR equalizer to a frequency table — the tone
table by default, falling back to swept sine, or either one explicitly. It is required for
`Filtered`-mode calibration of [sound files](Working-with-Sound-Files) and broadband
patches. The dialog collects filter length, design method, interpolation, smoothing,
correction limit and band; the design opens in `fvtool`, and the options used are saved
alongside the taps so a stored filter records how it was made.

Design the filter *after* the table it comes from has passed its test: a filter fitted to a
table whose levels are wrong inherits that error.

**Test Filter** then measures the equalizer empirically. It plays the same chirp twice —
once raw, once through the filter — and deconvolves **both** against the raw chirp, so the
first curve is the speaker and the second is the filter+speaker chain. A working filter
collapses the ripple of that second curve toward the design residual instead of tracking
the speaker's raw response. The verdict is peak-to-peak ripple against a 6 dB tolerance,
stored as `filterTest`; both curves are drawn on the **Filter Test tab**.

![The Filter Test tab, titled "Filter test (passed)": an upper panel with two curves in dB SPL from 100 Hz to 22 kHz — a dashed "speaker alone" curve swinging between 80 and 93 dB, and a solid "through filter" curve holding flat near 81 dB across the whole band; a lower panel showing each curve's deviation from its own band mean against a shaded 6 dB tolerance, where the filtered curve stays inside a narrow band around zero. The caption reads ripple 12.5 to 3.1 dB (tolerance 6.0 dB), 100-22800 Hz](images/CalibrationGui_filtertest.png)

*The verdict is the comparison, which is why this measurement gets a panel of its own. The
offset between the two curves is the renormalization the filtered chirp goes through before
it is played — the same one `apply_calibration` does — and not a gain error; what is being
judged is the collapse of the ripple, 12.5 dB down to 3.1 dB here.*

Two aids for running the filter *in hardware* (an RPvds FIR component, for instance):

- **Copy Filter Coefficients** puts the FIR taps on the system clipboard, one per line at
  full precision, ready for RPvds or a spreadsheet. It works offline on a loaded `.esgc`
  — no hardware needed. The status line names the sample rate the taps were designed for,
  because an FIR realizes its designed magnitude only at that rate.
- The **Unity-Gain Noise Level** readout answers "how loud is 1 V RMS white noise through
  this filter at unity gain" — the anchor for setting a hardware chain's level.

> [!WARNING]
> The unity-gain level and the filter's scale factor are **the same correction stated two
> ways**. Anchor the hardware chain to the scale factor *or* to the unity-gain level —
> never both, or the correction is applied twice.

### 12. Reading the plots

The **Response** and **Spectrum** plots (top right) always show the record being acquired
right now — watching a run means watching them. Everything else lives on the six tabs
below: **Tones**, **Clicks**, and **Swept Sine** each keep their own lookup table with
per-point diagnostics underneath, **Filter Test**, **Background Noise**, and **Conduction
Delay** keep those measurements. Nothing overwrites anything — switching tabs redraws
nothing, and every panel stays as its measurement left it. (The diagnostic panels under a
table are computed when the sweep commits, so they fill in at the end of a run.)

Three toolbar toggles change how the panels draw: a **previous-measurement ghost** (grey
overlay — the cheapest way to see run-to-run drift), the **drive-voltage axis** on the
tables (with the output ceiling, so an unreachable point is visible as such), and a
**log/linear frequency axis**. The View menu mirrors them and adds weighting overlays, a
spectrum-unit choice, and **Full-Resolution Waveforms** for when you are zoomed in far
enough to want every sample instead of the envelope.

### 13. Save

First, write down what the tables cannot say for themselves — speaker, microphone,
placement — in the **Notes** box at the bottom of the controls column. Notes travel in
the `.esgc`, are restored with it, and survive **Reset Calibration**; they belong to the
calibration, not to the rig.

**File ▸ Save .esgc**. Use a name that identifies the rig and date, e.g.
`Rig3_earphone_2026-08-10.esgc`.

Every measurement above lives in that one file, including the verification runs, the
background capture, and the settings it was measured through — so a saved calibration
carries the evidence for its own accuracy, not just its lookup tables.

Two ways to take the session out of the window: **File ▸ Print Calibration Summary**
(also `Engine.describe` at the prompt) prints a plain-text account — settings, coverage,
verification verdicts, notes — that pastes into a notebook entry, and **File ▸ Save
Screenshot… / Copy Window to Clipboard** capture the entire window, controls included.


### 14. Spot-check a real stimulus

A calibration verifies its own table points; it cannot tell you whether the stimulus about
to run in the session comes out right. [`stimgen.SpotCheck`](Spot-Checking-a-Stimulus)
plays one stimulus through this same adapter, records it, and reports how far the measured
level is from the requested one — along with what the rig did to the waveform.

```matlab
sc = stimgen.SpotCheck(eng, Stimulus=myTone);   % press Run
```

Worth doing after any calibration, and again before a session that matters.

---

## Using the calibration

**In the GUIs:** in the [StimPlayer](The-StimPlayer-GUI), **File ▸ Calibration** attaches
the `.esgc`; enable **Apply Calibration** per stimulus.

**In code:**

```matlab
cal = stimgen.StimCalibration();
cal.load_calibration('Rig3_earphone_2026-08-10.esgc');

tone = stimgen.Tone;
tone.Frequency = 4000;  tone.SoundLevel = 70;
tone.Calibration = cal;  tone.ApplyCalibration = true;
tone.update_signal;                 % waveform now scaled to the calibrated voltage
```

Different stimulus types use the calibration data differently — tones look up their
frequency, clicks their duration, broadband stimuli the filter and the tone anchor. That is
automatic; you just attach the calibration. Which table serves which stimulus is listed in
[Calibration Internals](Calibration-Internals#calibration-coupling).

---

## Programmatic workflow (scripting / sound card)

Use this to script calibration or to use a Windows sound card (which the GUI menu does
not currently drive).

```matlab
% 1. Adapter — Windows sound card:
adapter = stimgen.calibration.WindowsSoundCardAdapter( ...
    SampleRate=48000, Device="", InputChannel=1);
% ...or from a host application: adapter = host.calibrationAdapter();

% 2. Engine:
eng = stimgen.calibration.Engine(adapter);
eng.set_configuration(ReferenceLevel=94, ReferenceFrequency=1000, ...
    NormativeValue=80, ExcitationVoltage=1, MaxOutputVoltage=10, ...
    AcCoupleResponse=false, ShowLivePlots=true);
% Also settable: ToneRampDuration (s/edge), AmbientTemperature (degC),
% SpectralWindow/SpectralFftLength, AdcGain/DacAttenuation (recorded only), Notes.

% 3. Reference (calibrator on the mic) and background (calibrator removed):
eng.calibrate_reference();          % records only; updates MicSensitivity
bg = eng.measure_background(2, 3);  % 3 records of 2 s -> CalibrationData.background

% 4. Transfer measurements — any subset, in any order:
eng.calibrate_tones();                              % default 50-point log sweep
eng.calibrate_tones(logspace(log10(500), log10(20000), 40), 3, ...
    BurstDuration=0.1, GapDuration=0.05, MaxSequenceDuration=2);
eng.calibrate_clicks([0.05 0.1 0.2 0.5 1]./1000, 3);  % durations in SECONDS
eng.calibrate_swept_sine(1, [], 4, 0.5);              % 1 s chirp, 4 averages, 0.5 s tail

% 5. Verify what you measured, and optionally refine the tables in place:
rt = eng.test_tones();                              % -> CalibrationData.toneTest
rc = eng.test_clicks();                             % -> CalibrationData.clickTest
fprintf('tones %s: worst %.1f dB\n', string(rt.passed), rt.max_abs_error_db);
r = eng.refine_tones(MaxIterations=3, ToleranceDb=1);  % test-correct-retest loop
fprintf('refined: %.2f -> %.2f dB\n', r.initial_max_abs_error_db, r.final_max_abs_error_db);
% eng.refine_clicks does the same for the click table.

% 6. Optional: serve tone lookups from the swept sine table instead, then re-verify:
eng.set_configuration(ToneLutSource="swept_sine");
eng.test_tones();

% 7. Optional equalizer, and its own verification:
eng.design_filter("auto", NumCoefficients=257, SmoothingOctaves=1/6, ...
    MaxCorrectionDb=20, FrequencyRange=[500 32000]);
rf = eng.test_filter();
fprintf('ripple %.1f -> %.1f dB\n', rf.unfiltered.ripple_db, rf.filtered.ripple_db);

% 8. Save / use:
eng.set_configuration(Notes="Rig 3, ER-2 earphone, mic at tube tip");
eng.save('Rig3_earphone_2026-08-10.esgc');
V = eng.compute_adjusted_voltage("tone", 4000, 70);   % volts for 4 kHz @ 70 dB SPL
eng.describe                                          % plain-text session summary

% Diagnostics, any time an adapter is attached:
d = eng.measure_conduction_delay();  % standalone latency probe; d.valid says trust it
```

Engine parameters are `SetAccess = protected` — `set_configuration(Name=value)` is the only
way to change them, and it runs their validators. Sweeps are atomic: a failure or a
`cancel()` aborts the run and leaves the previous table in place rather than committing
half of a new one.

### Defaults for every method

| Method | Key defaults |
| --- | --- |
| `calibrate_reference` | 1 s record; fails below 20 dB SNR at `ReferenceFrequency` |
| `measure_background` | 2 s × 3 records; third-octave bands; peaks ≥ 6 dB prominence, at most 8; steady within 3 dB |
| `measure_conduction_delay` | 100 µs click, 1 click, 50 ms search bound |
| `play_and_capture` | 0.05 s pre/post silence, 1 repeat; signal taken as volts, `ExcitationVoltage` **not** applied |
| `calibrate_tones` | 50 log points 100 Hz→51.2 kHz (truncated at Nyquist); 100 ms bursts, 50 ms gaps, ≤ 2 s trains, 1 repeat |
| `calibrate_clicks` | 10-point octave series 10 µs→5.12 ms, 1 repeat |
| `calibrate_swept_sine` | 1 s log-sine chirp, 50 points 100 Hz→min(0.95·Nyquist, 20 kHz), 4 repeats, 0.5 s tail |
| `design_filter` | source `"auto"`; length from LUT size; frequency sampling; pchip on a log frequency / dB axis; no smoothing; unlimited correction |
| `test_tones` | LUT midpoints (≤ 15) × `NormativeValue` − [20 10 0] dB; 2 repeats; pass ≤ 3 dB; points below 10 dB SNR excluded |
| `test_clicks` | LUT duration midpoints × the same three levels; 2 repeats; pass ≤ 3 dB |
| `test_filter` | 1 s chirp, 2 repeats, 50 points; pass ≤ 6 dB residual ripple |
| `refine_tones` / `refine_clicks` | 3 passes max; 1 dB target; 2 repeats; ≤ 12 dB correction per pass; points under 10 dB SNR left uncorrected |

---

## Troubleshooting

- **Calibration buttons stay disabled** — no adapter is attached. The protocol must load,
  connect, and expose the required buffer/trigger/readback parameters with a valid sample
  rate; see [Hardware Integration](Hardware-Integration#calibration-adapter-requirements)
  for the exact contract. Offline you can still **File ▸ Load .esgc** to inspect a saved
  calibration.
- **`noReferenceTone` on Measure Reference** — this step records only. The tone must come
  from a calibrator on the microphone, not from the speaker. Check that it is switched on,
  seated, and set to the reference frequency and level in the fields.
- **Clipping warnings during sweeps** — reduce Excitation Voltage. Check `Max Output
  Voltage` matches the rig: verification uses it to decide what it may not play.
- **Test Tones fails with a uniform bias** — suspect the reference measurement or the
  Normative Value, not the sweep.
- **Test Tones fails with scattered errors** — the frequency list is too sparse for the
  response's structure. Recalibrate with more points, or switch to swept sine and re-test.
- **"Refinement Did Not Converge"** — the table keeps the last verified corrections;
  points flagged unreliable stay uncorrected. Raise the repeat count, loosen the target
  accuracy, or fix the SNR problem (background noise, mic placement) first.
- **"the probe click could not measure the conduction delay"** — the sweep fell back to
  whole-record cross-correlation for that acquisition. If the rig's round-trip latency
  exceeds the gap (50 ms by default), raise `GapDuration`.
- **Noisy/irreproducible measurements** — raise the repeat count, lengthen the swept-sine
  chirp (2 s), check mic placement, and run **Measure Background** to see what you are
  competing with.
- **THD > 3 % during swept sine** — lower excitation voltage, or raise the start
  frequency if the driver distorts at low frequencies.
- **Low-frequency levels look inflated or drift between runs** — turn on **AC Couple
  Acquired Signal** and re-sweep; DC offset and baseline drift both add to a measured RMS.
- **`Filtered` calibration errors on sound files** — the `.esgc` has no designed filter;
  run **Design Filter** or use `Direct` mode.

More background: the repo docs cover the
[swept-sine method in depth](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SweptSineCalibration.md),
the [full calibration reference](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_calibration.md),
and the [engine internals](Calibration-Internals).
