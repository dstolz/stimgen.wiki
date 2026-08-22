# 📐 `stimgen.StimCalibration` Class Reference

The calibration object stimulus classes talk to —
[+stimgen/@StimCalibration/StimCalibration.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%40StimCalibration/StimCalibration.m).

This page is the class card. For the measurement engine behind it read
[stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference); for the workflow,
[Calibrating Your Rig](Calibrating-Your-Rig).

`StimCalibration` is a **thin headless wrapper** around an `Engine`, exposing proxy properties and
methods so that `stimgen.StimType` sees stable property names. It is also **the form a calibration
takes once serialized**: a `StimType` holds one, and `toStruct`/`saveobj` carry it into `.spl` banks
and host protocol files.

> 🔑 **This class is headless by design.** It once had a second window of its own; that was removed
> so there is a single GUI to maintain —
> [`stimgen.calibration.CalibrationGui`](stimgen.calibration.CalibrationGui-Class-Reference), which
> drives the same `Engine`.

## Class diagram

```mermaid
classDiagram
    direction LR

    class StimType {
        <<abstract>>
        +Calibration
        #apply_calibration()
    }
    class StimCalibration {
        +Engine
        +CalibrationData
        +MicSensitivity
        +ReferenceLevel
        +ReferenceFrequency
        +NormativeValue
        +ExcitationSignalVoltage
        +ToneLutSource
        +AdcGain
        +DacAttenuation
        +Notes
        +CalibrationTimestamp
        +Fs
        +compute_adjusted_voltage(type, value, level)
        +load_calibration(ffn)
        +save_calibration(ffn)
        +design_filter(...)
        +filter_level_reference(x)
        +test_filter(...)
        +test_tones(...)
        +test_clicks(...)
        +toStruct()
        +saveobj()
        +loadobj(s)$
    }
    class Engine {
        +CalibrationData
        +compute_adjusted_voltage(type, value, level)
        +set_configuration(options)
        +restore(s)
    }
    class HwAdapter {
        <<abstract>>
    }

    StimType "1" o-- "1" StimCalibration : Calibration
    StimCalibration "1" o-- "1" Engine : delegates everything
    Engine o-- "0..1" HwAdapter
```

## Inheritance

```matlab
classdef StimCalibration < handle & matlab.mixin.SetGet
```

## Properties

| Property | Access | Role |
|---|---|---|
| `Engine` | `SetAccess = protected` | The `stimgen.calibration.Engine` doing all the work |

Everything else is **`Dependent`** and delegates straight through:

| Property | Get | Set |
|---|---|---|
| `CalibrationData` | `Engine.CalibrationData` | *(read-only)* |
| `MicSensitivity` | ✔ | `Engine.set_configuration(MicSensitivity=…)` |
| `ReferenceLevel` | ✔ | via `set_configuration` |
| `ReferenceFrequency` | ✔ | via `set_configuration` |
| `NormativeValue` | ✔ | via `set_configuration` |
| `ExcitationSignalVoltage` | `Engine.ExcitationVoltage` | via `set_configuration` |
| `ToneLutSource` | ✔ | via `set_configuration` |
| `AdcGain`, `DacAttenuation` | ✔ | via `set_configuration` |
| `Notes` | ✔ | via `set_configuration` |
| `CalibrationTimestamp` | ✔ | *(read-only)* |
| `Fs` | `Engine.Fs` | *(read-only)* |

The setters go through `set_configuration` rather than assigning the Engine property directly,
because those properties are `SetAccess = protected` on the Engine — `set_configuration` is the one
supported writer.

### Why `Notes` is proxied

`Notes` is the operator's free text about the calibration — the speaker, the microphone, the
placement. It is proxied here for the same reason it is saved in the `.esgc`: **a calibration
carried into a `.spl` bank or a protocol file should carry what it was measured on with it.**

### Why `AdcGain` and `DacAttenuation` are here at all

They are recorded **for the log only**. Nothing in `stimgen` reads them: a calibration measures the
chain as it stands, so the hardware gain is already inside every voltage the tables hold, and
applying it a second time would double-count it. They are here so a saved calibration states the rig
settings it was taken at. Both are dB and default to `0`, the neutral setting — which is also how a
calibration saved before these fields existed restores.

## Methods

| Method | Role |
|---|---|
| `compute_adjusted_voltage(type, value, level)` | **The one method `StimType.apply_calibration` calls.** Proxy to the Engine |
| `load_calibration(ffn)` | Load a `.esgc` into the Engine; prompts when `ffn` is omitted. Legacy `.sgc` is not supported |
| `save_calibration(ffn)` | Write the Engine's data to a `.esgc` |
| `design_filter(...)` | Proxy — arguments and all, so the Engine's design options apply unchanged. Results land in `CalibrationData.filter` |
| `test_filter(...)` | Proxy → `CalibrationData.filterTest` |
| `test_tones(...)` | Proxy → `CalibrationData.toneTest` |
| `test_clicks(...)` | Proxy → `CalibrationData.clickTest` |
| `filter_level_reference(x)` | Proxy. The factor that brings the filtered source to `NormativeValue`, and the dB SPL the unscaled source produces at unity hardware gain — for running the FIR in hardware, where nothing renormalizes after it |

Each proxy forwards `varargin` verbatim, so the Engine's documentation for that method is the
documentation for this one.

## Serialization

| Method | Produces |
|---|---|
| `toStruct()` | A plain struct for protocol persistence: `Class`, `version`, `CalibrationData`, `MicSensitivity`, `NormativeValue`, `ReferenceLevel`, `ReferenceFrequency`, `ExcitationSignalVoltage`, `ToneLutSource`, `AdcGain`, `DacAttenuation`, `Notes`, `CalibrationTimestamp`, `Fs` |
| `saveobj()` | The same set, for MATLAB session saves |
| `loadobj(s)` (static) | Constructs an **offline** `StimCalibration` (no adapter) and calls `Engine.restore(s)` |

`version = 2` — **the same schema version as a `.esgc`, and for the same reason**: a calibration
carried into a `.spl` bank or a protocol file has to say which level scale its tables were built on.
Version 2 is the 20 µPa-only scale; see
[`Engine.volts_to_spl`](stimgen.calibration.Engine-Class-Reference#the-db-spl-scale-is-defined-here-once).

> 🔑 **`loadobj` goes through `restore`, not property assignment.** The Engine's measurement
> properties are `SetAccess = protected`, so they cannot be written from here; `restore` is the
> supported entry point and tolerates a partial struct — which is what lets an older saved
> calibration load at all.

## Usage

```matlab
% Attached to a stimulus
cal = stimgen.StimCalibration();          % offline
cal.load_calibration('rigB.esgc');

t = stimgen.Tone('Frequency', 4000, 'SoundLevel', 70);
t.Calibration = cal;                      % StimType.apply_calibration now has a LUT
t.update_signal;

% The lookup a stimulus performs
v = cal.compute_adjusted_voltage("tone", 4000, 70);

% With hardware, for the verification steps
cal = stimgen.StimCalibration(adapter);
cal.load_calibration('rigB.esgc');
cal.test_tones();
cal.design_filter();
cal.save_calibration('rigB.esgc');
```

## See also

- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — everything this delegates to
- [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) — the one interactive front end
- [stimgen.StimType](stimgen.StimType-Class-Reference) — `Calibration`, `CalibrationType`, `apply_calibration`
- [Calibrating Your Rig](Calibrating-Your-Rig), [Calibration Internals](Calibration-Internals)
- [File Formats](File-Formats) — `.esgc` and `.spl`
- Repo docs: [stimgen_StimCalibration.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimCalibration.md)
- [Class Reference](Class-Reference)
