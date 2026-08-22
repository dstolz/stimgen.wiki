# 🔊 `stimgen.TORC` Class Reference

Temporally Orthogonal Ripple Combination —
[+stimgen/TORC.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/TORC.m).

This page is the class card. For the base-class lifecycle every stimulus shares, read
[stimgen.StimType](stimgen.StimType-Class-Reference).

A TORC is a broadband sound whose dynamic spectrum is the sum of *N* moving ripples whose temporal
modulation rates all differ in absolute value. Because no two components share a rate, each evokes a
distinct response frequency, the cross-terms of the spectrotemporal cross-correlation vanish
identically, and the **STRF is recovered from a single stimulus-response pair with no averaging**.

> 📄 Klein DJ, Depireux DA, Simon JZ, Shamma SA (2000). *Robust spectrotemporal reverse correlation
> for the auditory system: optimizing stimulus design.* J Comput Neurosci 9:85–111.
> Equation numbers below and in the source refer to that paper.

## Table of contents

- [Class diagram](#class-diagram)
- [The synthesis equations](#the-synthesis-equations)
- [Properties](#properties)
- [Derived state](#derived-state)
- [Component modes](#component-modes)
- [Quantization rules that are not optional](#quantization-rules-that-are-not-optional)
- [Methods](#methods)
- [Recovering an STRF](#recovering-an-strf)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    class TORC {
        +LowFrequency
        +Bandwidth
        +ComponentsPerOctave
        +ComponentMode
        +RippleDensity
        +LowestRate
        +HighestRate
        +ComponentRates
        +ComponentDensities
        +ModulationDepth
        +NumPeriods
        +RandomizeRipplePhase
        +Seed
        +RippleRates
        +RippleDensities
        +RipplePhases
        +RippleAmplitude
        +RipplePeriod
        +CarrierFrequencies
        +CarrierPhases
        +OctaveAxis
        +update_signal()
        +dynamic_spectrum(nTime)
        +plot_dynamic_spectrum(ax, nTime)
        #resolve_ripple_components_(T)
        #phase_stream_()
        #ripple_envelope_(t, xOct, w, Om, psi, a)$
        #parse_numeric_list_(text, propName)$
    }
    StimType <|-- TORC
```

## The synthesis equations

The dynamic spectrum over the log-frequency (tonotopic) axis *x*, in octaves above `LowFrequency`,
is Eq. (28):

```
S(t,x) = Σᵢ 2a · cos( 2π (wᵢ t + Ωᵢ x) + ψᵢ )        [dB]
```

and the delivered waveform is the sum of `ComponentsPerOctave` carriers per octave, each a
random-phase tone whose level is driven by *S* at its own tonotopic position:

```
s(t) = Σⱼ 10^(S(t,xⱼ)/20) · sin(2π fⱼ t + φⱼ)
```

Component amplitudes are held constant at *a* for all *i* (Section 4.1), which is what reduces the
deconvolution that recovers the STRF to a division by a scalar — see
[Recovering an STRF](#recovering-an-strf).

### Ripple geometry

Rates are always **positive** here and ripple densities are **signed**. That spans the same set of
physical ripples as the paper's signed-rate convention, because *(w, −Ω)* is the complex conjugate
of *(−w, Ω)*. The consequence for a user is simple:

| `RippleDensity` | Direction of travel |
|---|---|
| positive | downward-moving (quadrant 1 of Fig. 3) |
| negative | upward-moving |

## Properties

`SetObservable, AbortSet` — assignment regenerates `Signal`.

### Tonotopic axis

| Property | Type / default | Role |
|---|---|---|
| `LowFrequency` | `(1,:) double` positive = `125` | *f₀* in Hz, the bottom of the band |
| `Bandwidth` | `(1,:) double` positive = `5` | *X* in **octaves** |
| `ComponentsPerOctave` | `(1,:) double` positive = `20` | Carriers per octave |

### Ripple components

| Property | Type / default | Role |
|---|---|---|
| `ComponentMode` | `"Range"` \| `"Explicit"` = `"Range"` | How the component list is built. Scalar only |
| `RippleDensity` | `(1,:) double` = `0.8` | **Range mode.** Signed density in cycles/octave. Vectorizing it is method I |
| `LowestRate` | `(1,:) double` positive = `4` | **Range mode.** Hz |
| `HighestRate` | `(1,:) double` positive = `24` | **Range mode.** Hz |
| `ComponentRates` | `(1,1) string` = `"4 8 12 16 20 24"` | **Explicit mode.** Numeric text, parsed by `parse_numeric_list_` |
| `ComponentDensities` | `(1,1) string` = `"0.2 0.6 1.0 -0.2 -0.6 -1.0"` | **Explicit mode.** Recycled across the rates when shorter |

### Level, timing and phase

| Property | Type / default | Role |
|---|---|---|
| `ModulationDepth` | `(1,:) double` positive = `30` | Peak-to-peak modulation in dB |
| `NumPeriods` | `(1,:) double` positive integer = `1` | Ripple periods per stimulus. *T* = `Duration`/`NumPeriods` |
| `RandomizeRipplePhase` | `(1,1) logical` = `true` | Draw ripple phases ψᵢ at random |
| `Seed` | `(1,:) double` = `1` | RNG seed. **Negative reseeds randomly on every update.** Vectorizing it is the phase-averaging method of Section 4.2 |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform |
| `CalibrationType` | `"filter"` | Equalized across the band rather than at one LUT point |
| `Normalization` | `"rms"` | The right reference for a broadband sum of carriers |

> ⚠️ **`ApplyWindow` defaults to `false` on this class.** An onset/offset gate breaks the exact
> periodicity the reverse-correlation method relies on. Enable it only for single, unrepeated
> presentations.

## Derived state

`SetAccess = protected`, written by `update_signal`. Deliberately **neither `SetObservable`** (writing
them must not retrigger the update) **nor listed in `UserProperties`** (they are recomputed, not
restored).

| Property | Meaning |
|---|---|
| `RippleRates` | Hz, positive, snapped to multiples of `1/RipplePeriod` |
| `RippleDensities` | Signed, cycles/octave |
| `RipplePhases` | ψᵢ, radians |
| `RippleAmplitude` | The scalar *a* of Eq. (28), in dB |
| `RipplePeriod` | *T* = `Duration`/`NumPeriods`, seconds |
| `CarrierFrequencies` | Hz |
| `CarrierPhases` | φⱼ, radians |
| `OctaveAxis` | Carrier positions in octaves above `LowFrequency` |

## Component modes

| Mode | Paper | How the list is built |
|---|---|---|
| `"Range"` | TORC method I (Section 4.3) | One ripple density, and every rate from `LowestRate` to `HighestRate` at the `1/T` spacing. **Vectorizing `RippleDensity` turns the *M* rows of the ripple domain into *M* variants**, which is the full method I ensemble |
| `"Explicit"` | TORC method II | Arbitrary (rate, density) pairs listed in `ComponentRates` and `ComponentDensities`, for the denser single-stimulus designs a longer *T* makes possible. A shorter density list is recycled across the rates, so one density covers them all |

Vectorizing `Seed` instead reproduces the phase-averaging method of Section 4.2: `Seed = 1:25`
yields 25 stimuli sharing one ripple set but drawing new random phases, whose cross-correlation
functions average toward the STRF as 1/√M.

## Quantization rules that are not optional

Two constraints are enforced by the synthesis rather than left to the user, and both matter for
whether the recovered STRF means anything.

**Tonotopic axis.** Carriers occupy the *half-open* octave range `[0, Bandwidth)`, because
Eqs. (10)–(11) treat that range as one period of a Fourier series: *x* = 0 and *x* = `Bandwidth`
are the same phase of every ripple. The top carrier therefore sits one step **below**
`LowFrequency · 2^Bandwidth`. For the same reason a ripple density that is a whole multiple of
`1/Bandwidth` (Ω_l = l/X) completes an integer number of cycles across the band and lands exactly
on the Fourier grid; other densities are permitted and do not affect temporal orthogonality, but
their ripple spectra straddle neighbouring grid points.

**Rate quantization.** Rates must be commensurate with *T* so the envelope is exactly periodic and
can be period-averaged against the PSTH (Eq. 11, w_k = k/T). **Requested rates are snapped to the
nearest multiple of 1/T.** Because *T* = `Duration`/`NumPeriods`, `NumPeriods > 1` delivers several
ripple periods within one stimulus and finer rate spacing with it.

> 🔑 **Read `RippleRates` after `update_signal`, not the properties you asked for.** The snapped
> values are what was actually played, and the analysis has to use those.

## Methods

| Method | Role |
|---|---|
| `update_signal()` | Resolve components, draw phases, synthesize the carrier sum, and fill the derived state |
| `[S, t, x] = dynamic_spectrum(nTime)` | Reconstruct *S(t,x)* for cross-correlation against a response (Eq. 19). Returns `nCarriers × nTime` in dB about the mean level, plus the time and tonotopic axes |
| `h = plot_dynamic_spectrum(ax, nTime)` | Draw that reconstruction |

`dynamic_spectrum` recomputes rather than caches: the full-rate envelope is large and `update_signal`
does not retain it, so it is rebuilt at whatever temporal resolution the analysis needs — **typically
the PSTH bin rate, not `Fs`**.

> 🔑 **`dynamic_spectrum` takes the duration from the rendered `Signal`, not from
> `selected_value`.** Reading a vectorized property outside a variant cycle can advance the variant
> index, which would decouple *S* from the `Signal` actually on the object. This is the general rule
> stated on [stimgen.StimType](stimgen.StimType-Class-Reference#variant-machinery): to *report* a
> variant, use `active_variant_values`.

| Protected helper | Role |
|---|---|
| `resolve_ripple_components_(T)` | Build the (w, Ω) list for the active mode, snapping rates to `1/T` |
| `phase_stream_()` | The seeded RNG stream behind ψᵢ and φⱼ |
| `ripple_envelope_(t, xOct, w, Om, psi, a)` (static) | Eq. (28) at one tonotopic position |
| `parse_numeric_list_(text, propName)` (static) | Parse `ComponentRates` / `ComponentDensities` |

## Recovering an STRF

Because component amplitudes are constant at *a*, the deconvolution reduces to a scalar division —
Eq. (38):

```
STRF_est = C / RippleAmplitude²
```

where *C* is the spectrotemporal cross-correlation of the response against `dynamic_spectrum`.

```matlab
[S, t, x] = s.dynamic_spectrum(numel(psth));   % at the PSTH bin rate
C = <cross-correlate psth against S>;
STRF = C / s.RippleAmplitude^2;
```

## GUI metadata

Ordered so the tonotopic axis comes first, then the components, then phase:

| Order | Field | Label |
|---|---|---|
| 10 | `LowFrequency` | Low Frequency (f0) |
| 20 | `Bandwidth` | Bandwidth (oct) |
| 30 | `ComponentsPerOctave` | Carriers / Octave |
| 40 | `ComponentMode` | Component Mode (dropdown) |
| 50 | `RippleDensity` | Ripple Density (c/o, signed) |
| 60 / 70 | `LowestRate` / `HighestRate` | Lowest / Highest Rate (Hz) |
| 80 / 90 | `ComponentRates` / `ComponentDensities` | text fields |
| 100 | `RandomizeRipplePhase` | checkbox |
| 110 | `Seed` | Phase Seed |
| Level 15 | `ModulationDepth` | Modulation Depth (dB pk-pk) |
| Timing 20 | `NumPeriods` | Ripple Periods |

## Usage

```matlab
s = stimgen.TORC;                 % 250 ms default, 5 octaves from 125 Hz
s.RippleDensity = -1.6:0.4:1.6;   % a 9-TORC method I ensemble
s.update_signal;
s.plot_dynamic_spectrum

% Method II: an explicit component list
s.ComponentMode       = "Explicit";
s.ComponentRates      = "4 8 12 16 20 24";
s.ComponentDensities  = "0.2 0.6 1.0 -0.2 -0.6 -1.0";
s.NumPeriods          = 4;        % longer T -> finer rate spacing
s.update_signal;
s.RippleRates                      % the snapped rates actually played

% Phase averaging (Section 4.2)
s.Seed = 1:25;
```

## See also

- [stimgen.StimType](stimgen.StimType-Class-Reference) — the base class and the signal pipeline
- [Stimulus Types](Stimulus-Types), [Working with Variants](Working-with-Variants)
- Repo docs: [stimgen_StimTypes.md#torc](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimTypes.md#torc)
- [Class Reference](Class-Reference)
