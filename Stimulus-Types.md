# Stimulus Types

Catalog of the built-in stimulus classes. All of them share a common set of controls
inherited from the base class (`stimgen.StimType`):

- **Sound Level** (dB SPL, meaningful with a calibration attached), **Apply Calibration**
- **Duration**, **Window Duration** (onset/offset gating), **Apply Window**
- The [Variant](Working-with-Variants) controls

(The sample rate is not a per-stimulus control: it is set bank-wide in the StimPlayer's
**Sample Rate** field, and adopted from the hardware when a host is attached.)

Time-valued properties are stored in **seconds** on the objects and entered in
**milliseconds** in the GUIs. Any property marked *vectorizable* below can be given a
vector to define [variants](Working-with-Variants).

| Class | What it makes |
| --- | --- |
| [Tone](#tone) | Pure sine tone |
| [Noise](#noise) | Band-limited Gaussian noise |
| [AMnoise](#amnoise) | Sinusoidally amplitude-modulated noise |
| [AttackModNoise](#attackmodnoise) | Noise with ramped/damped (attack/decay) modulation |
| [FMtone](#fmtone) | Sinusoidally frequency-modulated tone |
| [ClickTrain](#clicktrain) | Periodic train of rectangular clicks |
| [SweptSine](#sweptsine) | Logarithmic or linear chirp |
| [TORC](#torc) | Ripple stimulus for STRF estimation |
| [SoundFile](#soundfile) | Playback of a catalog of recorded sound files |
| [Patch](#patch) 🚧 | A stimulus you compose as a signal graph (pre-release) |

Each class is a *fixed recipe*. For combinations of features — a modulator driving a
carrier, a pulse train gating a tone, sources mixed together — the upcoming
[Patch](The-Patch-Editor) type composes them as a signal graph.

> [!NOTE]
> **Patch** is a pre-release feature on the `feat/patch-composable-stimuli` branch; it is
> not in the type dropdown on `main` yet.

---

## Tone

Pure sine tone at `Frequency` for `Duration` seconds.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `Frequency` | yes | Hz — any positive finite value; the GUI slider spans 100–40000 |
| `OnsetPhase` | yes | degrees |
| `WindowMethod` | no | how the gate window is specified — see below |

`WindowMethod` reinterprets the shared **Window Duration** setting: a fixed time in ms
(`Duration`), a percentage of the total duration (`Proportional`), or a number of carrier
periods per ramp (`#Periods`). Switching the method in a GUI relabels the field and resets
it to that method's default (2 ms / 10 % / 5 periods).

![Waveform of a 1 kHz tone lasting 50 ms: a continuous sine at full amplitude, with the 5 ms cos-squared onset and offset ramps visible as a smooth rise at the start and fall at the end](images/stim_Tone_waveform.png)

## Noise

Gaussian noise band-limited between `HighPass` and `LowPass` with an FIR bandpass filter.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `HighPass` | yes | Hz — low cutoff of the band |
| `LowPass` | yes | Hz — high cutoff of the band |
| `FilterOrder` | no | FIR filter order |

`LowPass` must exceed `HighPass`. Noise is level-referenced to its **RMS** (not peak),
which is the appropriate loudness reference for noise.

![Waveform of 100 ms of band-limited noise: a dense irregular trace filling a roughly constant amplitude envelope, peaks reaching about +/-4 because the level is referenced to RMS rather than peak](images/stim_Noise_waveform.png)

![Spectrogram of the same noise: a uniform speckled band of energy between 2 and 8 kHz that is flat across the whole 100 ms, with sharp cutoffs and near-silence above and below the band](images/stim_Noise_spectrogram.png)

`FilterOrder` is worth attention: the default 40 taps is far too short to realize a band at
the default 97.7 kHz sample rate, and the noise comes out barely filtered. The figures above
use order 512.

## AMnoise

A `Noise` carrier with sinusoidal amplitude modulation. Inherits the band controls above.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `AMDepth` | yes | modulation depth, 0–1 |
| `AMRate` | yes | Hz |
| `OnsetPhase` | yes | degrees — modulator phase at t = 0 |
| `EnvelopeOnly` | no | play the modulator alone (verify envelope shape) |
| `ApplyViemeisterCorrection` | no | keeps loudness constant across depths (Viemeister 1979) |

![Waveform of 500 ms of amplitude-modulated noise: ten symmetric diamond-shaped bursts of noise, one every 50 ms, each pinching to zero amplitude between bursts because the modulation depth is 1](images/stim_AMnoise_waveform.png)

![Spectrogram of the same AM noise: a 2 to 16 kHz noise band interrupted by ten evenly spaced vertical dark stripes where the modulator reaches its minimum, showing that the modulation acts on all frequencies at once](images/stim_AMnoise_spectrogram.png)

## AttackModNoise

A `Noise` carrier shaped by a repeating ramped/damped attack-and-decay envelope instead of
a sinusoid.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `AMRate` | yes | Hz — sets the modulation period `1/AMRate` |
| `Z` | yes | −1…1 envelope shape: negative = ramps up (attack), positive = damps down (decay) |
| `AMDepth` | yes | 0–1, used with the Viemeister correction |
| `AddOnOffperiods` | no | start/end the envelope near a zero crossing (not saved in `.spl` banks) |
| `EnvelopeOnly`, `ApplyViemeisterCorrection` | no | as in AMnoise |

![Two stacked waveforms of 500 ms of attack-modulated noise at 20 Hz. Top, Z = -1: each 50 ms segment swells gradually from silence and then cuts off abruptly. Bottom, Z = +1: each segment starts abruptly at full amplitude and decays gradually to silence. The two are time-reversals of each other](images/stim_AttackModNoise_waveform.png)

![Spectrogram of the damped case: a 2 to 16 kHz noise band whose brightness restarts sharply every 50 ms and then fades across the segment, with a narrow dark stripe at each restart](images/stim_AttackModNoise_spectrogram.png)

## FMtone

Sine carrier with sinusoidal frequency modulation (true instantaneous-frequency
integration).

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `CarrierFrequency` | yes | Hz, center frequency |
| `ModulationFrequency` | yes | Hz; `0` collapses to a pure tone (so does `ModulationDepth = 0`) |
| `ModulationDepth` | yes | Hz — the realized **peak frequency deviation** |
| `OnsetPhase` | yes | **radians** (unlike Tone/AMnoise, which use degrees) |

An FM tone sweeps a band, so it is calibrated like broadband material (equalization
filter) rather than looked up at a single frequency.

> [!NOTE]
> The phase integral is `−(D/Fm)·cos(2πFm·t)`: differentiating already produces the 2π,
> so the realized peak deviation **is** `ModulationDepth` in Hz — no hidden scale factor.

![Waveform of a 500 ms FM tone: a dense sine at constant amplitude, too fast to resolve individual cycles, with brief onset and offset ramps](images/stim_FMtone_waveform.png)

![Spectrogram of the same FM tone: a single bright band snaking sinusoidally about the 4 kHz carrier, completing five excursions in 500 ms and reaching roughly 3.7 and 4.3 kHz at the extremes, consistent with the 300 Hz modulation depth that was entered](images/stim_FMtone_spectrogram.png)

## ClickTrain

Train of rectangular clicks at `Rate`, each `ClickDuration` long, filling `Duration`.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `Rate` | yes | Hz, click repetition rate |
| `Polarity` | yes | `1` positive, `-1` negative, `0` alternating |
| `ClickDuration` | yes | seconds; must fit within `1/Rate` |
| `OnsetDelay` | yes | seconds before the first click |
| `Truncate` | yes | if false, zero-pads instead of cutting a partial train |

Gating is disabled by construction — clicks are already discrete pulses. Click
calibration is keyed on `ClickDuration` (shown in **µs** on the calibration transfer
plot).

![Two stacked waveforms of a click train. Top: the full 200 ms, showing ten hairline spikes at 20 ms spacing on an otherwise flat zero line. Bottom: the first click zoomed to a 0.6 ms window, where it resolves into a rectangular pulse held at amplitude 1 for 100 microseconds](images/stim_ClickTrain_waveform.png)

![Spectrogram of the click train: ten vertical stripes of energy spanning the full 0 to 40 kHz axis, one per click, separated by silence. Horizontal dark notches near 10, 20, 30 and 39 kHz are the sinc nulls of the 100 microsecond rectangular pulse](images/stim_ClickTrain_spectrogram.png)

## SweptSine

Logarithmic (default) or linear frequency sweep from `StartFrequency` to `StopFrequency`
over `Duration`. The log-sine form has a naturally pink spectrum and a low crest factor,
which is why the calibration engine also uses it for broadband transfer-function
measurements.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `StartFrequency` | no | Hz |
| `StopFrequency` | no | Hz (must exceed `StartFrequency`) |
| `ChirpType` | no | `"log-sine"` or `"linear"` |

![Waveform of a 500 ms log-sine chirp: a constant-amplitude oscillation whose cycles are widely spaced at the start and compress into a solid block by the end as the frequency climbs](images/stim_SweptSine_waveform.png)

![Spectrogram of the same chirp: a single narrow bright trace rising from 100 Hz along an exponential curve, staying below 2 kHz for the first half of the stimulus and then sweeping steeply up to 20 kHz in the final 150 ms](images/stim_SweptSine_spectrogram.png)

## TORC

Temporally Orthogonal Ripple Combination — a broadband sound whose dynamic spectrum is a
sum of moving ripples whose modulation rates all differ, so a spectrotemporal receptive
field (STRF) can be recovered by reverse correlation from a single stimulus–response
pair. Implements Klein, Depireux, Simon & Shamma (2000), *J Comput Neurosci* 9:85–111.

Key parameters: `LowFrequency` and `Bandwidth` (the tonotopic axis),
`ComponentsPerOctave`, `RippleDensity`, and the ripple rates — `ComponentMode` selects
between a `LowestRate`/`HighestRate` **range** and **explicit** lists — plus
`ModulationDepth`, `NumPeriods`, and `Seed`. After each render the realized ripple set is
available (`RippleRates`, `RippleDensities`, `RipplePhases`, …), and
`dynamic_spectrum(nTime)` (the argument is a time-bin count) rebuilds the dynamic
spectrum `S(t,x)` at analysis resolution for the reverse correlation.

```matlab
t = stimgen.TORC;                                 % 250 ms, 5 oct from 125 Hz
t.RippleDensity = [-1.6:0.4:-0.4 0.4:0.4:1.6];    % 8-TORC method I ensemble (variants)
t.update_signal;
t.plot_dynamic_spectrum
```

![Waveform of a 750 ms TORC: a noise-like trace whose amplitude wanders slowly, with no visible periodicity — the structure of the stimulus is spectrotemporal and does not show up in the pressure waveform](images/stim_TORC_waveform.png)

![Spectrogram of the same TORC on a logarithmic frequency axis from 100 Hz to 5 kHz: a lattice of bright and dark diagonal ripples drifting steadily across the tonotopic axis, with energy confined below the 4 kHz upper edge of the 5-octave band](images/stim_TORC_spectrogram.png)

The spectrogram above is a diagnostic view. For analysis use `dynamic_spectrum(binRate)` or
`plot_dynamic_spectrum`, which return the exact `S(t,x)` the reverse correlation needs
rather than an estimate of it.

Windowing is disabled by default — an onset/offset gate breaks the exact periodicity the
method relies on. (On the pre-release Patch branch, a TORC is also available as a *patch
component* so it can be gated, mixed, or modulated against other sources — see
[Patch Internals](Patch-Internals#torc-nodes).)

## SoundFile

Plays a **catalog** of pregenerated sound files (vocalizations, phonemes, natural scenes)
instead of synthesizing. The file index is the variant axis, so a folder of recordings
presents exactly like a vector of frequencies would. Levels can be RMS-referenced and
complex spectra can be calibrated through the measured equalization filter.

![Waveform of a 3 second speech recording: bursts of large-amplitude activity separated by near-silent gaps, with no regular structure — the amplitude envelope of natural speech](images/stim_SoundFile_waveform.png)

![Spectrogram of the same speech recording from 0 to 4 kHz: voiced segments appear as stacks of evenly spaced horizontal harmonics with bright formant bands near 500 Hz and 1.5 kHz, separated by silent gaps and broadband fricative noise](images/stim_SoundFile_spectrogram.png)

Full guide: [Working with Sound Files](Working-with-Sound-Files).

## Patch

> [!IMPORTANT]
> Pre-release: `stimgen.Patch` lives on the `feat/patch-composable-stimuli` branch and is
> not yet on `main`.

A stimulus whose signal chain is a **graph you build** from reusable components
(oscillators, noise sources, pulse trains, mixers, file sources, TORCs…), where a
connection routes one component's output into another component's *parameter*. One
mechanism covers AM, FM, pulsed, gated, ring-modulated, and mixed stimuli.

Below is the built-in `PulsedTone` preset — a `PulseTrain` node wired into the `Amplitude`
parameter of an `Oscillator` node — rendered at 10 Hz over 500 ms.

![Waveform of the PulsedTone patch: five bursts of a 4 kHz tone, one every 100 ms, each about 20 ms long with smooth cos-squared edges and silence in between](images/stim_Patch_waveform.png)

![Spectrogram of the same patch: five isolated bright blocks at 4 kHz, one per pulse, with no energy at any other frequency — the pulse train gates the carrier rather than adding spectral content of its own](images/stim_Patch_spectrogram.png)

User guide: [The Patch Editor](The-Patch-Editor). Internals: [Patch Internals](Patch-Internals).
