# The Stimulus Inspector

`stimgen.StimInspector` is a read-only detail window for a single stimulus. The StimPlayer
signal plot answers "roughly what does this look like"; the inspector answers the harder
questions: *is the gate ramp the shape I asked for, is the noise band where I set it, how
much harmonic distortion does this click train have, is the level clipping?*

## Opening it

From the [StimPlayer](The-StimPlayer-GUI): **Inspect Stimulus** toolbar button or
**Tools ▸ Inspect Stimulus** (`Ctrl+I`). There is one inspector per player; it follows the
bank selection and refreshes on every parameter edit and variant step.

Standalone, on any stimulus object:

```matlab
t = stimgen.Tone;  t.Frequency = 4000;  t.update_signal;
stimgen.StimInspector(t, "my tone");
```

## Tabs

| Tab | Shows |
| --- | --- |
| **Waveform** | Waveform with analytic envelope and ±RMS markers, plus the envelope in dB re peak — the dB view is where an onset/offset ramp's shape is actually readable |
| **Spectrum** | Single-sided magnitude spectrum, with its own "Log frequency axis" and "Mark harmonics" checkboxes |
| **Spectrogram** | Power spectrogram at a selectable FFT length (128–2048) and analysis window (Hann, Rectangular, Hamming, Blackman, Blackman-Harris, Flat Top, Triangular, Bartlett), with a log-frequency toggle |
| **Distortion** | Harmonic levels relative to the fundamental — bar chart plus a frequency / dBc / percent table |

Only the visible tab is redrawn on refresh, which keeps live editing responsive. Time axes
are in milliseconds, like the rest of the package.

## Measurements table

Level (peak, peak-to-peak, RMS, DC offset, crest factor, dB values), spectrum
(fundamental, spectral centroid, RMS bandwidth, flatness, −3/−20 dB bands), and
distortion (THD, SNR, SINAD, SFDR) measurements are computed for the displayed signal.

**Read the distortion numbers with care.** THD/SNR/SINAD/SFDR assume a sinusoid plus
unwanted extras — false for noise and most complex stimuli. The inspector computes a
**Tonality** measure (≈1 for a pure tone, ≈0 for broadband); when the signal is not tonal
the status bar says so, and the distortion figures should only be used to compare a
stimulus against itself across parameter changes.

The same analysis is available programmatically:

```matlab
M = stimgen.StimInspector.signal_metrics(y, fs);   % struct of all measurements
% signal_metrics(y, fs, nHarmonics) sets how many harmonics the distortion figures use
```

## Toolbar

- **Recompute from stimulus** — force a refresh
- **Play signal** — audition through the sound card
- **Export signal and metrics to workspace** — writes `stimInfo` (label, class, Fs,
  signal, metrics) to the base workspace

## Good to know

- The inspector **never writes to the stimulus** — in particular it never advances the
  variant cycle, so opening it cannot change which combination plays next.
- The parameter table shows raw property values; vectorized properties are listed in full
  and tagged `(variant)`, with the active combination reported separately.
- It stays enabled during playback and closes with the player.

## Inspecting a recording

The inspector characterizes a **`StimType`**, so a bare vector cannot be handed to it.
`stimgen.CapturedSignal` is the wrapper that fixes that: a recorded waveform wearing the
`StimType` interface, which is how
[SpotCheck](Spot-Checking-a-Stimulus) gets a microphone record into this window and reads
every number above off it.

```matlab
rec = stimgen.CapturedSignal(capture.response, capture.fs);
stimgen.StimInspector(rec, "recording");
```

**Nothing is done to the samples.** `update_signal` copies `Waveform` into `Signal` and
stops — no normalization, no gate, no calibration voltage — because a recording is evidence
and the measured amplitude in volts *is* the evidence. `ApplyCalibration` and `ApplyWindow`
default to `false` to match, and neither appears in the generated panel; `Duration` is
derived from the record.

Two consequences worth knowing: it lives in a class folder so `StimType.list()` never
offers it as a stimulus, and `Waveform` is deliberately outside `UserProperties`, so a
capture does **not** survive `toStruct`/`fromStruct` or a `.spl` bank. Use
`SpotCheck.save_results` to keep one. See
[Spot-Checking a Stimulus](Spot-Checking-a-Stimulus#stimgencapturedsignal).
