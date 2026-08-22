# 📐 `stimgen.calibration.LiveMonitor` Class Reference

Renderer for the `Engine` `LiveUpdate` event stream —
[+stimgen/+calibration/@LiveMonitor/LiveMonitor.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/%40LiveMonitor/LiveMonitor.m).

This page is the class card. For what it renders read
[stimgen.calibration.LiveUpdate](stimgen.calibration.LiveUpdate-Class-Reference); for what emits the
stream, [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference).

`LiveMonitor` is the **only** thing in the calibration package that draws. It attaches to axes a host
GUI supplies, or creates its own figure when given none.

## Table of contents

- [Class diagram](#class-diagram)
- [The three panels](#the-three-panels)
- [Axes forms](#axes-forms)
- [Display properties](#display-properties)
- [Constants](#constants)
- [Axes properties](#axes-properties)
- [Methods](#methods)
- [Performance](#performance)
- [Failure discipline](#failure-discipline)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class Engine {
        +ShowLivePlots
        +CalibrationData
    }
    class LiveUpdate {
        +Stage
        +Phase
        +Response
        +Table
        +Metrics
        +Context
        +Latency
    }
    class LiveMonitor {
        +MinInterval
        +SpectrumBins
        +DecimateWaveforms
        +MaxPoints
        +SpectrumUnits
        +ShowGhost
        +ShowVoltage
        +LogX
        +Weightings
        +WeightingTypes$
        +TransferPanels$
        +SweepPanels$
        +SpectrumUnitList$
        +AxSignal
        +AxSpectrum
        +AxTransfer
        +AxTone
        +AxClick
        +AxSweptSine
        +AxFilterTest
        +AxBackground
        +AxLatency
        +Engine
        +OwnsFigure
        +attach(eng)
        +detach()
        +update(d)
        +reset()
        +show()
        +show_engine_state(eng)
        +show_calibration(eng)
        +show_filter_test(eng)
        +show_background(eng)
        +show_latency(lat)
        +stage_panel(stage)$
    }
    class CalibrationGui

    Engine ..> LiveUpdate : notify
    LiveUpdate ..> LiveMonitor : update(d)
    CalibrationGui o-- "1" LiveMonitor : supplies axes
```

## Inheritance

```matlab
classdef LiveMonitor < handle
```

## The three panels

While a calibration runs, three things are always drawn:

| Panel | Shows |
|---|---|
| **Waveform** | The acquired record, with the analysed span marked and the clipping limits drawn |
| **Spectrum** | Its spectrum, with harmonic markers and the **previous** measurement as a ghost |
| **Transfer** | The partial lookup table, with across-repeat spread, the required drive voltage, and run progress |

Every panel is captioned the same way: a short title naming what is on screen, with the
measurement's numbers in a smaller subtitle underneath, so a caption never runs past its panel.

The spectrum is kept **in volts** internally and converted at draw time, so changing units redraws
the same record rather than needing a new one.

## Axes forms

The lookup tables, the background analysis and the delay probe are one family of views, and how many
axes the host supplies decides how they share:

| Form | Behaviour |
|---|---|
| **No `Axes`** | The monitor creates its own figure (`OwnsFigure = true`) |
| **3 handles** — `[signal spectrum transfer]` | Every sweep, the background and the delay probe **share** the third panel; each clears the last on its way in. One panel, one view at a time |
| **5 handles** — `[signal spectrum transfer background latency]` | The background and the delay probe get panels of their own; the three sweeps still share one |
| **A struct** | Each **stimulus** gets a panel too — `tone`, `click`, `swept_sine` — plus `filter_test`, `background`, `latency`, and optionally the detail axes below |

Anything else raises `stimgen:calibration:LiveMonitor:badAxes`.

### Detail axes (struct form only)

Drawn from the **committed** table when a sweep finishes, not per measurement — none of them is live.

| Field | Draws |
|---|---|
| `tone_detail` | Per-frequency harmonic distortion and SNR |
| `click_detail` | The same against click duration |
| `swept_detail` | Deconvolved magnitude flatness and group delay |
| `swept_impulse` | The impulse response, its arrival and first reflection |
| `filter_detail` | Deviation from flat, before and after equalization |

A struct field left out is treated as **absent, not as an error** — a host may want the tone panel's
detail and not the click panel's.

> 🔑 **Why the stimulus panels are not one plot drawn three times.** Each carries its lookup table on
> the abscissa that table is keyed on — frequency, or click duration, which cannot share one axis
> honestly — and under it what only that stimulus measures.

> 🔑 **Why `filter_test` is its own panel.** What it measures is a level against frequency, so it
> *could* be read on the tone panel. But it is the one measurement that draws the **same quantity
> twice** — once through the speaker and once through the filter and the speaker — and on the tone
> panel it either overwrote the tone table or was overwritten by the next redraw of it. Given no
> panel of its own it still falls back there.

## Display properties

| Property | Default | Role |
|---|---|---|
| `MinInterval` | `0.05` s | Minimum seconds between redraws. **The final update of a run always renders** |
| `SpectrumBins` | `1200` | Log-grid bins in the spectrum |
| `DecimateWaveforms` | `true` | Draw a min/max envelope instead of every sample (below) |
| `MaxPoints` | `4000` | Blocks per decimated waveform |
| `SpectrumUnits` | `"dB SPL"` | Y-axis of the spectrum panel; any of `SpectrumUnitList` |
| `ShowGhost` | `true` | Overlay the previous spectrum |
| `ShowVoltage` | `true` | Required-drive-voltage axis on the transfer plot |
| `LogX` | `true` | Log x-axis on the transfer plot |
| `Weightings` | `string.empty` | Standard A/B/C/D weighting curves overlaid on the transfer plot, **anchored to the measured level at 1 kHz** so the gap between curve and measurement reads as what the ear discards. Ignored on a panel whose x-axis is not frequency |

Three of these have setters that do more than assign, because graphics objects are cached and updated
in place:

- **`Weightings`** drops every cached weighting curve *and* the legends naming them, on **every**
  panel. The legends are built with `AutoUpdate` off and never pick up a line added after them, so a
  mid-run change would otherwise leave an orphan curve and a legend that disagrees with it.
- **`ShowGhost = false`** drops the ghost, which is updated in place rather than recreated and would
  otherwise linger.
- **`ShowVoltage = false`** sweeps the voltage traces, the shared right-hand axis, and the legends
  naming them, from every sweep panel.

## Constants

| Constant | Value |
|---|---|
| `WeightingTypes` | `["A" "B" "C" "D"]`, in legend order |
| `TransferPanels` | `["transfer" "tone" "click" "swept_sine" "filter_test" "background" "latency"]` — the views that draw on the transfer family. Named here because the clearing rules, the cache keys and the weighting overlays are all per-view |
| `SweepPanels` | `["tone" "click" "swept_sine"]` — **also the Engine's `CalibrationData` field names**, which is what lets one loop draw all three |
| `SpectrumUnitList` | `["dB SPL" "dB SPL/Hz" "Pa" "V" "dBV" "V/sqrt(Hz)" "dB re peak"]` |

Why those spectrum units: dB SPL is the calibration's own scale; the **electrical** units say whether
the input stage has room left; the **per-Hz** forms are the comparable way to read a noise floor,
since a per-bin level depends on the analysis window and a density does not; **dB re peak** shows
shape alone, which is what a rig without a measured reference can still be judged on.

## Axes properties

`SetAccess = private`. `AxTransfer` is the combined panel, and equals `AxTone` when the sweeps are not
shared.

`AxSignal`, `AxSpectrum`, `AxTransfer`, `AxTone`, `AxClick`, `AxSweptSine`, `AxFilterTest`,
`AxBackground`, `AxLatency`, plus the five detail axes, plus `Engine` and `OwnsFigure`.

## Methods

| Method | Role |
|---|---|
| `attach(eng)` | Follow an engine's `LiveUpdate` event, and register with it |
| `detach()` | Stop following |
| `update(d)` | Render one `LiveUpdate` payload |
| `reset()` | Delete every graphics object **this monitor created** — and only those, so it can share axes with a host that draws its own static plots |
| `show()` | Raise the window it owns, if any |
| `show_engine_state(eng)` | Draw an engine's current response, outside a run |
| `show_calibration(eng)` | Draw the committed LUTs: one panel per stimulus, or all on the shared one |
| `show_filter_test(eng)` | Draw a recorded filter test |
| `show_background(eng)` | Draw a background analysis |
| `show_latency(lat)` | Draw a conduction-delay probe's diagnostics |
| `stage_panel(stage)` (static) | Map a `LiveUpdate.Stage` to a panel name |

## Performance

Graphics objects are **created once and then updated in place**, so a long sweep does not rebuild the
axes on every measurement, and updates are rate-limited to `MinInterval`.

Waveforms are drawn as a **min/max envelope** and spectra are **peak-held onto a log grid**, which
keeps redraw cost flat regardless of record length — a calibration record can be hundreds of
thousands of samples, and handing all of them to a line object costs more than the measurement did.

The envelope preserves the peak of every block, so a clipped or transient record still reads as one;
what it costs is the shape *within* a block, which at full-record zoom is below a pixel anyway.

> 🔑 **`DecimateWaveforms = false` is the setting for zooming in.** It only starts to matter once
> zoomed far enough that a block spans several pixels — which is exactly when to turn it off.

## Failure discipline

`update` **latches its own render errors** and re-arms the latch at the next `"start"` phase, so a
plotting bug is one log line per run rather than a warning per measurement. That is the third layer
of the guard described on
[Engine](stimgen.calibration.Engine-Class-Reference#live-updates); the sweep is never taken down by
the display.

`live_monitors_` on the Engine prunes deleted monitors on every read rather than trusting the list,
because a host GUI can be closed without detaching.

## Usage

```matlab
% Own window, driven by an engine run
eng = stimgen.calibration.Engine(adapter);
eng.set_configuration(ShowLivePlots=true);
mon = stimgen.calibration.LiveMonitor(eng);
eng.calibrate_tones();

% Into a host GUI's axes, sharing one transfer panel
mon = stimgen.calibration.LiveMonitor(eng, Axes=[axSig axSpec axXfer]);

% ... or with a panel per view
mon = stimgen.calibration.LiveMonitor(eng, ...
    Axes=[axSig axSpec axXfer axBackground axLatency]);

% ... or a panel per stimulus, with detail axes — the CalibrationGui form
mon = stimgen.calibration.LiveMonitor(eng, Axes=struct( ...
    'signal', axSig, 'spectrum', axSpec, ...
    'tone', axTone, 'tone_detail', axToneDetail, ...
    'click', axClick, 'swept_sine', axSwept, ...
    'filter_test', axFilt, 'background', axBg, 'latency', axLat));

mon.SpectrumUnits = "dB SPL/Hz";
mon.Weightings    = ["A" "C"];
```

## See also

- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — what broadcasts the stream
- [stimgen.calibration.LiveUpdate](stimgen.calibration.LiveUpdate-Class-Reference) — the payload
- [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) — the host that supplies the struct form
- [Calibrating Your Rig](Calibrating-Your-Rig), [Calibration Internals](Calibration-Internals)
- [Class Reference](Class-Reference)
