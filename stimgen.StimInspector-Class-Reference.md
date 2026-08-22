# 🔬 `stimgen.StimInspector` Class Reference

Detailed inspection window for a single stimulus —
[+stimgen/@StimInspector/StimInspector.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimInspector/StimInspector.m).

This page is the class card. For the window as an operator sees it, read
[The Stimulus Inspector](The-Stimulus-Inspector).

The inspector shows the waveform, envelope, magnitude spectrum, spectrogram and harmonic-distortion
breakdown of one `stimgen.StimType`, together with a table of time/spectral/distortion metrics and
the parameter values that produced them.

> 🔑 **The window is strictly read-only.** It never writes to the stimulus, and — just as important —
> **never advances the variant cycle**. Every value is read either from the already-generated
> `Signal` or from raw properties, never through `selected_value`, which would reselect and change
> the answer.

## Class diagram

```mermaid
classDiagram
    direction LR
    class StimInspector {
        +StimObj
        +Label
        +Metrics
        +NHarmonics$
        +MaxPlotPoints$
        +set_source(stimObj, label)
        +set_source_provider(fcn)
        +refresh()
        +show()
        +is_open()
        +build_ui_()
        +update_info_(stimObj, M)
        +update_plots_(M)
        +signal_metrics(y, fs, nHarmonics)$
        -resolve_source_()
        -play_()
        -export_()
    }
    class StimType {
        <<abstract>>
        +Signal
        +Fs
        +active_variant_values()
    }
    class StimPlayer {
        +open_stim_inspector()
    }
    class SpotCheck {
        +show_inspector(which)
    }
    class CapturedSignal
    StimInspector ..> StimType : reads
    StimPlayer ..> StimInspector : provider form
    SpotCheck ..> StimInspector : one per waveform
    StimType <|-- CapturedSignal
```

## Inheritance

```matlab
classdef StimInspector < handle
```

## Properties

### Public, read-only

| Property | Type | Role |
|---|---|---|
| `StimObj` | `stimgen.StimType` \| `[]` | What is currently displayed |
| `Label` | `(1,1) string` | Display label for it |
| `Metrics` | `(1,1) struct` | The most recent `signal_metrics` result |

### Constants

| Constant | Value | Role |
|---|---|---|
| `NHarmonics` | `6` | Harmonics included in the THD estimate |
| `MaxPlotPoints` | `2e4` | Waveform points drawn before min/max decimation. [`stimgen.SpotCheck`](stimgen.SpotCheck-Class-Reference) matches this value deliberately, so the two windows thin a trace alike |

## Two ways to supply a source

| Method | Behaviour |
|---|---|
| `set_source(stimObj, label)` | Display **a specific object**, and drop any provider |
| `set_source_provider(fcn)` | Track **whatever `[stimObj, label] = fcn()` returns**. Returning an empty `stimObj` clears the display |

The provider form is what makes the window *live*: `refresh()` re-reads through it, so the inspector
follows whatever the host is pointing at.

```matlab
insp = stimgen.StimInspector;
insp.set_source_provider(@() deal(stimObj, "my stim"));
insp.refresh
```

[`stimgen.StimPlayer.open_stim_inspector`](stimgen.StimPlayer-Class-Reference) uses exactly this, so
the window tracks the bank selection, the parameter edits and the variant combination step without
the player having to push updates.

A provider that throws is caught and logged through `stimgen.util.vprintf` rather than propagating —
a broken provider must not take the window down.

## Methods

| Method | Role |
|---|---|
| `refresh()` | Re-resolve the source, recompute metrics, redraw every panel |
| `show()` | Bring the window to the foreground |
| `is_open()` | True while the window exists |
| `build_ui_()`, `update_info_(stimObj, M)`, `update_plots_(M)` | Construction and redraw. Public only so GUI callbacks can reach them — the trailing-underscore convention `StimPlayer` also uses |
| `play_()` | Audition the displayed waveform through the sound card |
| `export_()` | Copy the displayed signal and metrics to the base workspace |
| `delete()` | Clears the figure's `DeleteFcn` before deleting it, so teardown does not re-enter |

## `signal_metrics` — the static that does the measuring

```matlab
M = stimgen.StimInspector.signal_metrics(y, fs);
M = stimgen.StimInspector.signal_metrics(y, fs, nHarmonics);
```

Static, so anything can measure a waveform without building a window.

All measurements are made **on the waveform as given**; amplitudes are relative to full scale (1.0),
so a calibrated signal scaled to volts reads in **dBV** rather than dBFS. The single-sided magnitude
spectrum uses a Hann window corrected for its coherent gain, so a full-scale sinusoid reads 0 dB at
its own frequency.

| Group | Fields |
|---|---|
| Extent | `N`, `DurationMs`, `Fs` |
| Amplitude | `Peak`, `PeakToPeak`, `RMS`, `DC`, `PeakDb`, `RmsDb`, `CrestFactorDb` |
| Spectrum (for plotting) | `Freq`, `MagDb` |
| Envelope | `Envelope` — analytic-signal envelope, `[]` when not computed |
| Tonality | `FundamentalHz`, `FundamentalDb`, `Tonality`, `Tonal` |
| Spectral shape | `CentroidHz`, `RmsBandwidthHz`, `Flatness`, `Band3dB`, `Band20dB` |
| Distortion | `ThdDb`, `ThdPercent`, `HarmonicHz`, `HarmonicDb` |
| Noise | `SnrDb`, `SinadDb`, `SfdrDb` |

`M.Valid` is `false` when the waveform is too short, constant or non-finite; **every measurement is
`NaN` in that case** rather than a plausible-looking number.

## Usage

```matlab
t = stimgen.Tone('Frequency', 4000);
t.update_signal;
stimgen.StimInspector(t);                    % inspect one object

% Live-following
insp = stimgen.StimInspector;
insp.set_source_provider(@() deal(currentStim(), "bank item"));
insp.refresh

% Headless measurement
M = stimgen.StimInspector.signal_metrics(t.Signal, t.Fs);
fprintf('THD %.2f %%, crest factor %.1f dB\n', M.ThdPercent, M.CrestFactorDb);

% A recording, wrapped so the inspector can read it
c = stimgen.CapturedSignal(micRecord, 48000, SourceLabel="4 kHz tone");
stimgen.StimInspector(c, c.SourceLabel);
```

## See also

- [The Stimulus Inspector](The-Stimulus-Inspector) — the window in use
- [stimgen.StimType](stimgen.StimType-Class-Reference) — and why `active_variant_values` exists
- [stimgen.CapturedSignal](stimgen.CapturedSignal-Class-Reference) — how a recording becomes inspectable
- [stimgen.SpotCheck](stimgen.SpotCheck-Class-Reference) — opens one inspector per waveform
- [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference) — the provider-form host
- Repo docs: [stimgen_StimInspector.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimInspector.md)
- [Class Reference](Class-Reference)
