# 📐 `stimgen.calibration.CalibrationGui` Class Reference

The interactive front end for the calibration package —
[+stimgen/+calibration/CalibrationGui.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/CalibrationGui.m).

This page is the class card. For the workflow and the step-by-step tour of the window, read
[Calibrating Your Rig](Calibrating-Your-Rig).

`CalibrationGui` is the **one** interactive front end for calibration —
[`stimgen.StimCalibration`](stimgen.StimCalibration-Class-Reference) once had a second window of its
own, which was removed so there is a single GUI to maintain.

## Table of contents

- [Class diagram](#class-diagram)
- [Public surface](#public-surface)
- [Constructor](#constructor)
- [Window layout](#window-layout)
- [The controls column](#the-controls-column)
- [The three settings windows](#the-three-settings-windows)
- [Display controls and their one writer](#display-controls-and-their-one-writer)
- [Session records](#session-records)
- [Preferences](#preferences)
- [Constants](#constants)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class CalibrationGui {
        +Engine
        +Monitor
        +QuickStartURL$
        +GuiGuideURL$
        +show()
        +set_adapter(adapter)
        +delete()
    }
    class Engine {
        +CalibrationData
        +set_configuration(options)
        +calibrate_tones(...)
        +describe()
        +save(ffn)
    }
    class LiveMonitor {
        +update(d)
        +show_calibration(eng)
        +SpectrumUnits
        +Weightings
    }
    class HardwareHost {
        <<abstract>>
        +loadProtocol(input)
        +connect()
        +calibrationAdapter()
    }
    class HwAdapter {
        <<abstract>>
    }

    CalibrationGui o-- "1" Engine : drives
    CalibrationGui o-- "1" LiveMonitor : supplies every axes
    CalibrationGui ..> HardwareHost : optional
    Engine o-- "0..1" HwAdapter
    Engine ..> LiveMonitor : LiveUpdate stream
```

## Inheritance

```matlab
classdef CalibrationGui < handle
```

## Public surface

Deliberately tiny — the window is driven by its own controls, not by an API.

| Member | Access | Role |
|---|---|---|
| `Engine` | `SetAccess = private` | The `stimgen.calibration.Engine` this window drives |
| `Monitor` | `SetAccess = private` | The `stimgen.calibration.LiveMonitor` that renders every axes |
| `show()` | public | Bring the window forward |
| `set_adapter(adapter)` | public | Attach or replace the acquisition hardware |
| `delete()` | public | Teardown |

Everything else is private: roughly a hundred `build_*`, `on_*`, `sync_*` and `run_*` helpers.

## Constructor

**Arguments are identified by type**, so an `Engine` and a `HardwareHost` may be passed in either
order, either one alone, or as `Engine=` / `Host=` pairs.

```matlab
gui = stimgen.calibration.CalibrationGui();              % offline, fresh engine
gui = stimgen.calibration.CalibrationGui(host);
gui = stimgen.calibration.CalibrationGui(eng);
gui = stimgen.calibration.CalibrationGui(eng, host);     % either order
gui = stimgen.calibration.CalibrationGui(Host=host);
```

| Parameter | Role |
|---|---|
| `eng` | An `Engine` with an adapter already attached. Omit to start with a fresh **offline** engine |
| `host` | A `stimgen.HardwareHost`. Required only for the runtime menu actions — omit when supplying an engine that already has an adapter, or when working offline |

When no engine is supplied an offline one is created automatically; hardware can be attached later
via **File ▸ Initialize Runtime From Protocol**.

## Window layout

The waveform and the spectrum are **always** on screen — they are the record being acquired — and
under them a **tab per measurement**:

| Tab | What it shows |
|---|---|
| **Tones** | The tone LUT against frequency, and beneath it the per-frequency distortion and SNR a tone sweep records |
| **Clicks** | The click LUT against **duration**, and the same quality figures against duration |
| **Swept Sine** | The swept-sine LUT, and beneath it the deconvolved flatness, the group delay and the impulse response |
| **Filter Test** | The two measured responses — as-is and through the equalizer — and each one's deviation from flat against the ripple tolerance it passes or fails on |
| **Background** | The noise-floor analysis |
| **Conduction Delay** | The delay probe's correlation curve |

Each has its own axes, so every one keeps what was last drawn on it: **switching between them costs
nothing and loses nothing.**

> 🔑 **The stimulus tabs are not one plot drawn three times.** Each carries its lookup table on the
> abscissa that table is keyed on — frequency, or click duration, which cannot share one axis
> honestly — and under it what only that stimulus measures. A sweep and the test that verifies its
> table both draw on that stimulus's tab, and starting either brings it up.

> 🔑 **The Filter Test tab is the one that verifies no table.** It measures the rig twice, so what it
> has to show is a comparison. On the Tones tab one of the two curves was always about to be
> overwritten by the other.

All drawing is done by the attached `LiveMonitor`: during a run it renders the engine's `LiveUpdate`
stream (gated by **Show Engine Live Plots**), and between runs the same renderer draws the committed
calibration and the last response.

## The controls column

| Section | Holds |
|---|---|
| **Microphone** | Everything about the microphone end of the rig: what the acoustic calibrator produces, the sensitivity measured from it, and the **conduction delay probe**. A probe draws its correlation curve on its own panel — the evidence one lag was chosen over another, which the waveform cannot show |
| **Calibration** | The sweeps, and the **Iterative Level Refinement** toggle, which follows each tone or click sweep with `Engine.refine_tones` / `refine_clicks`: the finished table is tested at its own points and corrected from the measured errors until every point lands within a target accuracy |
| **Verification** | The LUT and filter tests |
| **Display** | Mirrors of the overlay toggles |
| **Notes** | The operator's own account of the calibration — the speaker and microphone, where they stood, whatever the tables cannot state for themselves |

> ⚠️ **Notes belongs to the calibration, not to this window.** It is kept on the Engine and written
> into the `.esgc`, so it comes back with the calibration it describes. It is **not** a preference and
> does not follow the window to the next file — and a reset does not clear it.

## The three settings windows

All under the **Options** menu, all created on demand, all guarded on handle validity because their
handles are dead once closed. The settings themselves live on the Engine; each window is only a view
of them.

### Hardware and Analysis Settings

What is set **once per rig** rather than once per sweep: the output ceiling, AC coupling of the
acquired record, the ADC gain and DAC attenuation the rig is set to, and the analysis window and FFT
length every spectral measurement is made with.

The last two also govern the spectrum panel, **so the peak on screen is computed the same way as the
number written into the lookup table.**

> 🔑 **The two gains are the odd pair out: nothing reads them.** A sweep is measured through whatever
> gain the rig is set to, and applying it again would double-count it. They are typed here so the
> `.esgc` records the knob positions it was made at — the one thing a finished table cannot be
> checked against.

### Conduction Delay Settings

What the delay probe searches with, and the room's **Ambient Temperature** its result is read as a
distance through. The probe itself runs straight from its button, asking nothing.

> ⚠️ **Temperature is entered and displayed in degrees Fahrenheit throughout this window; the Engine
> holds it — and a `.esgc` records it — in Celsius.** The accepted range is
> `AmbientTempLimitsC = [-50, 60]`, stated on the class rather than on the field because a stored
> preference is validated against it before the field that would enforce it exists.

### Excitation Settings

The drive voltage every sweep plays at, and the per-edge rise/fall time every tone burst is gated
with. Both apply to **whichever sweep runs next**, like the two windows above, rather than to a step
of their own.

## Display controls and their one writer

How the panels draw — the overlays — is chosen from the toolbar's second group, mirrored by the
**View** menu and the **Display** section, since a display choice is made *while reading a plot*
rather than while setting a sweep up.

That state lives on the **Monitor**; every control is a mirror of it, and
`sync_display_controls_` is the **one writer** that keeps every mirror in step.

**Which** measurement is being read is the tab strip's own business: it selects and reports in one
place, and the private `TransferView_` follows it. The two view-selecting tools that used to sit in
the toolbar went with the panel they switched.

`TransferView_` carries one of the three sweep names, which are **also** `LiveMonitor`'s panel names
**and** the Engine's `CalibrationData` field names — that is what lets one string carry a view from a
tab callback through to the renderer.

## Session records

The window itself can be captured as a record of the session:

| Action | Produces |
|---|---|
| **File ▸ Save Screenshot…** | The entire window — controls column included — to an image file |
| **File ▸ Copy Window to Clipboard** (toolbar camera) | The same capture on the system clipboard. **Full-window copy is Windows-only**; elsewhere the plot area alone is copied |
| **File ▸ Print Calibration Summary** (toolbar page-of-text) | `Engine.describe` on the command window, where it can be copied into a notebook |

## Preferences

Remembered across MATLAB sessions as `StimCalibrationGui` preferences: the controls-column fields and
toggles, both settings windows' fields, the display state (spectrum unit, weighting overlays, ghost,
drive-voltage axis, log frequency axis), and the per-dialog measurement parameters.

> 🔑 **Values carried by a supplied engine, or by a loaded or in-progress calibration, always take
> precedence over remembered ones.** A preference is a starting point, never an override of measured
> fact. `Notes` is excepted entirely — it belongs to the calibration.

## Constants

| Constant | Value |
|---|---|
| `QuickStartURL` | `…/wiki/Calibrating-Your-Rig` — Help ▸ Calibration Quick Start |
| `GuiGuideURL` | `…/wiki/Calibrating-Your-Rig#gui-walkthrough-recommended` — Help ▸ Guide to This Window |

The same page deliberately: **the workflow and the window are documented together, because a control
is only explicable by the step it belongs to.** The two entry points differ in where they land — the
top for what calibration *is*, the anchor for what to *press* — so neither audience scrolls past the
other's half. The Help menu and the last two buttons of the toolbar's first group both open them.

## Usage

```matlab
% Offline — inspect or load a saved calibration, no hardware
gui = stimgen.calibration.CalibrationGui();

% Host-driven: attach hardware from File > Initialize Runtime From Protocol
gui = stimgen.calibration.CalibrationGui(host);

% Pre-built engine with an adapter already attached
eng = stimgen.calibration.Engine(adapter);
gui = stimgen.calibration.CalibrationGui(eng);

% From the player, which forwards its own Host
sp = stimgen.StimPlayer(HOST);
sp.open_calibration_gui;
```

## See also

- [Calibrating Your Rig](Calibrating-Your-Rig) — the workflow and the window walkthrough
- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — everything the window drives
- [stimgen.calibration.LiveMonitor](stimgen.calibration.LiveMonitor-Class-Reference) — the renderer, and the struct axes form this window supplies
- [stimgen.calibration.SpectralOptions](stimgen.calibration.SpectralOptions-Class-Reference) — what the analysis settings resolve through
- [stimgen.HardwareHost](stimgen.HardwareHost-Class-Reference) — the runtime menu's seam
- [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference) — opens this window
- Repo docs: [stimgen_CalibrationGui.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_CalibrationGui.md)
- [Class Reference](Class-Reference)
