# Stimulus Types

Catalog of the built-in stimulus classes. All of them share a common set of controls
inherited from the base class (`stimgen.StimType`):

- **Sound Level** (dB SPL, meaningful with a calibration attached), **Apply Calibration**
- **Duration**, **Window Duration** and **Window Fcn** (onset/offset gating), **Apply Window**
- **Fs** (sample rate) and the [Variant](Working-with-Variants) controls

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
| [Patch](#patch) | A stimulus you compose as a signal graph |

Every class except `Patch` is a *fixed recipe*. When you need a combination of features —
a modulator driving a carrier, a pulse train gating a tone, sources mixed together — reach
for [Patch](The-Patch-Editor) instead of looking for yet another class.

---

## Tone

Pure sine tone at `Frequency` for `Duration` seconds.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `Frequency` | yes | Hz, 100–40000 |
| `OnsetPhase` | yes | degrees |
| `WindowMethod` | no | how the gate window is specified — see below |

`WindowMethod` reinterprets the shared **Window Duration** setting: a fixed time in ms
(`Duration`), a percentage of the total duration (`Proportional`), or a number of carrier
periods per ramp (`#Periods`). Switching the method in a GUI relabels the field and resets
it to that method's default (2 ms / 10 % / 5 periods).

## Noise

Gaussian noise band-limited between `HighPass` and `LowPass` with an FIR bandpass filter.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `HighPass` | yes | Hz — low cutoff of the band |
| `LowPass` | yes | Hz — high cutoff of the band |
| `FilterOrder` | no | FIR filter order |

`LowPass` must exceed `HighPass`. Noise is level-referenced to its **RMS** (not peak),
which is the appropriate loudness reference for noise.

## AMnoise

A `Noise` carrier with sinusoidal amplitude modulation. Inherits the band controls above.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `AMDepth` | yes | modulation depth, 0–1 |
| `AMRate` | yes | Hz |
| `OnsetPhase` | yes | degrees — modulator phase at t = 0 |
| `EnvelopeOnly` | no | play the modulator alone (verify envelope shape) |
| `ApplyViemeisterCorrection` | no | keeps loudness constant across depths (Viemeister 1979) |

## AttackModNoise

A `Noise` carrier shaped by a repeating ramped/damped attack-and-decay envelope instead of
a sinusoid.

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `AMRate` | yes | Hz — sets the modulation period `1/AMRate` |
| `Z` | yes | −1…1 envelope shape: negative = ramps up (attack), positive = damps down (decay) |
| `AMDepth` | yes | 0–1, used with the Viemeister correction |
| `AddOnOffperiods` | no | start/end the envelope near a zero crossing |
| `EnvelopeOnly`, `ApplyViemeisterCorrection` | no | as in AMnoise |

## FMtone

Sine carrier with sinusoidal frequency modulation (true instantaneous-frequency
integration).

| Property | Vectorizable | Meaning |
| --- | --- | --- |
| `CarrierFrequency` | yes | Hz, center frequency |
| `ModulationFrequency` | yes | Hz; `0` collapses to a pure tone |
| `ModulationDepth` | yes | Hz, peak frequency deviation |
| `OnsetPhase` | yes | **radians** (unlike Tone/AMnoise, which use degrees) |

An FM tone sweeps a band, so it is calibrated like broadband material (equalization
filter) rather than looked up at a single frequency.

> Note: `FMtone`'s realized deviation is 2π× the entered `ModulationDepth` (a historical
> behavior kept for compatibility). The `Patch` FM building block deviates by exactly the
> depth you enter — see [Patch Internals](Patch-Internals#numerical-differences) if you
> are matching an older experiment.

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

## TORC

Temporally Orthogonal Ripple Combination — a broadband sound whose dynamic spectrum is a
sum of moving ripples whose modulation rates all differ, so a spectrotemporal receptive
field (STRF) can be recovered by reverse correlation from a single stimulus–response
pair. Implements Klein, Depireux, Simon & Shamma (2000), *J Comput Neurosci* 9:85–111.

Key parameters: `LowFrequency` and `Bandwidth` (the tonotopic axis),
`ComponentsPerOctave`, ripple `RippleDensity` / rate range (or explicit lists),
`ModulationDepth`, `NumPeriods`, and `Seed`. After each render the realized ripple set is
available (`RippleRates`, `RippleDensities`, `RipplePhases`, …), and
`dynamic_spectrum(binRate)` rebuilds the dynamic spectrum `S(t,x)` at analysis
resolution for the reverse correlation.

```matlab
t = stimgen.TORC;                                 % 250 ms, 5 oct from 125 Hz
t.RippleDensity = [-1.6:0.4:-0.4 0.4:0.4:1.6];    % 8-TORC method I ensemble (variants)
t.update_signal;
t.plot_dynamic_spectrum
```

Windowing is disabled by default — an onset/offset gate breaks the exact periodicity the
method relies on. A TORC is also available as a *patch component* so it can be gated,
mixed, or modulated against other sources — see [Patch Internals](Patch-Internals#torc-nodes).

## SoundFile

Plays a **catalog** of pregenerated sound files (vocalizations, phonemes, natural scenes)
instead of synthesizing. The file index is the variant axis, so a folder of recordings
presents exactly like a vector of frequencies would. Levels can be RMS-referenced and
complex spectra can be calibrated through the measured equalization filter.

Full guide: [Working with Sound Files](Working-with-Sound-Files).

## Patch

A stimulus whose signal chain is a **graph you build** from reusable components
(oscillators, noise sources, pulse trains, mixers, file sources, TORCs…), where a
connection routes one component's output into another component's *parameter*. One
mechanism covers AM, FM, pulsed, gated, ring-modulated, and mixed stimuli.

User guide: [The Patch Editor](The-Patch-Editor). Internals: [Patch Internals](Patch-Internals).
