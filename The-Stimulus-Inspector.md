# The Stimulus Inspector

`stimgen.StimInspector` is a read-only detail window for a single stimulus. The StimPlayer
signal plot answers "roughly what does this look like"; the inspector answers the harder
questions: *is the gate ramp the shape I asked for, is the noise band where I set it, how
much harmonic distortion does this click train have, is the level clipping?*

![The Stimulus Inspector on 500 ms of 20 Hz amplitude-modulated noise: a Signal Metrics table and a Parameters table down the left column; the Waveform tab on the right showing ten symmetric bursts with the analytic envelope drawn over them and dotted plus/minus RMS lines, and underneath the same envelope in dB re peak, where each modulation trough falls past -60 dB. The header reads "AM noise, 20 Hz, 2-16 kHz [AMnoise] | combo 1/1 | 48000 Hz | 24000 samples (500.00 ms)"](images/StimInspector.png)

*The Waveform tab. The dB envelope underneath is the panel that earns its place: on the
linear plot the modulation troughs all look like zero, and only in dB is it visible how
deep each one actually goes. The status bar carries the tonality warning — this signal is
broadband, so the distortion figures above are only indicative.*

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

![The Spectrum tab on the same AM noise, log frequency axis and Mark harmonics both ticked: magnitude in dB re full scale, near -90 dB below 1 kHz, climbing into a dense band between about 2 and 16 kHz around -30 dB, and falling off a cliff past 16 kHz](images/StimInspector_spectrum.png)

*The Spectrum tab is where a band-limited stimulus is checked against the corners that were
asked for. Here the 2 kHz high-pass and 16 kHz low-pass are both visible, and so is the
asymmetry between them: the low-pass edge is nearly vertical while the high-pass skirt takes
most of a decade to arrive.*

![The Spectrogram tab on the same AM noise, 512-point FFT with a Hann window: a 2 to 16 kHz band of energy interrupted by ten evenly spaced dark vertical stripes across the 500 ms record, one per modulation cycle, with the FFT length, window and log-frequency controls in a row above the plot](images/StimInspector_spectrogram.png)

*The Spectrogram tab, showing what the waveform cannot: the modulation acts on every
frequency in the band at once, and the troughs are simultaneous across the whole passband
rather than sweeping through it.*

![The Distortion tab on a recording of a 4 kHz tone: a bar chart of harmonic levels in dB re fundamental, with H1 at 0 dB, H3 dominant near -54 dB, H5 near -76 dB and the even harmonics far lower, over a table listing each harmonic's frequency, level in dB re F0 and amplitude in percent. Title reads Harmonic Levels (THD 0.2012% / -53.9 dB over 5 harmonics)](images/StimInspector_distortion.png)

*The Distortion tab, shown on a **recording** rather than a synthesized tone — a
synthesized tone has no distortion by construction, so its THD reads about −277 dB and
there is nothing to look at. This is a 4 kHz tone played through a speaker and recorded:
0.2% THD, dominated by the third harmonic, which is the odd-order signature of a symmetric
nonlinearity. See [Inspecting a recording](#inspecting-a-recording) below.*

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
