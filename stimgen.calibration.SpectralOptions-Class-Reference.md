# 📐 `stimgen.calibration.SpectralOptions` Class Reference

Analysis window and transform length for the calibration package's spectral estimators —
[+stimgen/+calibration/SpectralOptions.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/SpectralOptions.m).

This page is the class card. For the estimators that resolve through it read
[stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference).

One **value object** carries the two choices that decide what a spectrum measures: the taper applied
to the record, and how many points the transform runs over. Both the Engine's estimators and the
LiveMonitor's spectrum panel resolve their window and NFFT through this object, **so the peak drawn
on screen is computed the same way as the number written into the lookup table.**

## Class diagram

```mermaid
classDiagram
    direction LR
    class SpectralOptions {
        <<value>>
        +Window
        +FftLength
        +WindowList$
        +FftLengthList$
        +taper(n, defaultKind, sflag)
        +transform_length(autoLength)
        +isDefault()
        +toStruct()
        +fromStruct(s)$
        +windowLabel(kind)$
        +fftLengthLabel(n)$
    }
    class Engine {
        +SpectralWindow
        +SpectralFftLength
        +spectral_options()
    }
    class LiveMonitor
    Engine ..> SpectralOptions : spectral_options()
    LiveMonitor ..> SpectralOptions : same settings, from LiveUpdate.Context
```

## Inheritance

```matlab
classdef SpectralOptions
```

A **value class**, not a handle — it is a pair of settings passed around, not shared state.

## Properties

| Property | Type / default | Role |
|---|---|---|
| `Window` | member of `WindowList` = `"auto"` | The taper |
| `FftLength` | nonneg integer = `0` | Transform-length **floor**; `0` is automatic |

> 🔑 **Both default to "let each estimator choose".** That is what makes adding this class change no
> measured value: an engine that has never been configured produces exactly the numbers it did
> before.

### Constants

| Constant | Value |
|---|---|
| `WindowList` | `["auto" "flattop" "hann" "hamming" "blackman" "blackmanharris" "rectangular"]` — in GUI order: the default first, then decreasing amplitude accuracy and increasing frequency resolution |
| `FftLengthList` | `[0, 2.^(10:20)]` — `0` is automatic; the rest are powers of two, since that is the only thing zero padding is worth expressing in |

## `Window` — what each one trades

`"auto"` defers to the estimator's **own** default:

| Estimator | `"auto"` resolves to | Because |
|---|---|---|
| Single-record periodograms that measure a tone's amplitude | **flat top** | Amplitude accuracy is what a level measurement needs |
| Welch averages that measure a noise floor | **Hann** | Averaged segments want a well-behaved taper, not a flat passband |

Naming a window applies it to **all** of them instead.

| Window | Main lobe | Amplitude accuracy | Use it for |
|---|---|---|---|
| `flattop` | Widest | **~0.01 dB** regardless of where the tone falls between bins | Measuring a level |
| `hann` | Narrower | Worse | General purpose, noise floors |
| `hamming`, `blackman`, `blackmanharris` | Progressively wider | Progressively worse | Increasing sidelobe suppression |
| `rectangular` | **Narrowest** | Worst leakage | Only a signal that is periodic in the record |

Flat top pays for its accuracy with a wide main lobe, so it **cannot separate two close components**.
That is the trade in one sentence.

## `FftLength` — a floor, not a replacement

`0` defers to the estimator, which uses the next power of two at or above the record length. A
nonzero value **can only zero-pad further, never truncate**.

> ⚠️ **A transform shorter than the record would make MATLAB wrap the record modulo the transform
> length and alias one part of the signal onto another** — never what a calibration wants. Hence the
> floor semantics.

Zero padding buys finer bin spacing — an interpolated view of the *same* underlying resolution —
which places a peak more precisely **without resolving anything new**.

## Methods

| Method | Role |
|---|---|
| `taper(n, defaultKind, sflag)` | Window vector of length `n`, resolving `"auto"` to `defaultKind` |
| `transform_length(autoLength)` | `max(FftLength, autoLength)` |
| `isDefault()` | True when neither setting has been changed |
| `toStruct()` / `fromStruct(s)` (static) | Persistence |
| `windowLabel(kind)` / `fftLengthLabel(n)` (static) | Human-readable names for a GUI menu |

### Why `taper` takes an `sflag`

```matlab
w = s.taper(n, defaultKind, sflag)   % sflag: "symmetric" | "periodic"
```

It follows the **caller's** existing convention rather than being chosen here: a periodogram of a
whole record wants the symmetric form, a Welch average of overlapped segments the periodic one.
Switching either would move numbers that have nothing to do with the user's choice of window.

## Usage

```matlab
s = stimgen.calibration.SpectralOptions();               % defaults
s = stimgen.calibration.SpectralOptions("hann", 2^16);

w = s.taper(numel(y), "flattop");                        % window for a record
n = s.transform_length(2^nextpow2(numel(y)));

% From an engine
eng.set_configuration(SpectralWindow="flattop", SpectralFftLength=2^16);
so = eng.spectral_options();      % the same object every estimator resolves through

% Reproducing a measurement outside the engine
r = stimgen.calibration.Engine.spectral_rms(y, 4000, fs, so);
```

> 🔑 **Both settings change what the *next* measurement reports; nothing already measured moves.**

## See also

- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — `SpectralWindow`, `SpectralFftLength`, `spectral_options`, `spectral_rms`
- [stimgen.calibration.LiveMonitor](stimgen.calibration.LiveMonitor-Class-Reference) — the spectrum panel that resolves through the same object
- [stimgen.calibration.LiveUpdate](stimgen.calibration.LiveUpdate-Class-Reference) — `Context` carries these so a renderer reproduces the engine's number
- [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) — Options ▸ Hardware and Analysis Settings
- [Class Reference](Class-Reference)
