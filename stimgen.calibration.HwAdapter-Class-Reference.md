# 🔌 `stimgen.calibration.HwAdapter` Class Reference

Abstract hardware adapter for calibration I/O —
[+stimgen/+calibration/HwAdapter.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/HwAdapter.m).

This page is the class card. For the seam in context read
[Hardware Integration](Hardware-Integration).

`HwAdapter` is **one of the three abstract seams** that keep `stimgen` free of any dependency on a
host application. It is consumed only by
[`stimgen.calibration.Engine`](stimgen.calibration.Engine-Class-Reference), and it is small on
purpose: two abstract methods and one concrete default.

> ⚠️ **New hardware support means a new `HwAdapter` subclass, never an edit inside `Engine`.**

## Class diagram

```mermaid
classDiagram
    direction TB
    class HwAdapter {
        <<abstract>>
        +sample_rate()*
        +play_and_record(signal)*
        +record(nSamples)
    }
    class WindowsSoundCardAdapter {
        +sample_rate()
        +play_and_record(signal)
    }
    class HostAdapter {
        <<host application>>
    }
    class Engine {
        +Adapter
        +play_and_capture(signal, options)
    }
    class HardwareHost {
        <<abstract>>
        +calibrationAdapter()
    }

    HwAdapter <|-- WindowsSoundCardAdapter
    HwAdapter <|-- HostAdapter
    Engine o-- "0..1" HwAdapter : Adapter
    HardwareHost ..> HwAdapter : calibrationAdapter returns
```

## Inheritance

```matlab
classdef (Abstract) HwAdapter < handle
```

## What a subclass must define

| Member | Contract |
|---|---|
| `Fs = sample_rate(obj)` | Return the hardware sample rate in Hz |
| `response = play_and_record(obj, signal)` | Play `signal` — a 1-D double, unit-amplitude, **already scaled by `ExcitationVoltage`** — through the hardware output and simultaneously record the microphone response. Returns `(1,:) double` |

> 🔑 **Implementations are expected to validate their required capabilities at construction time and
> error immediately if anything is absent.** Fail fast: a calibration that discovers halfway through
> a sweep that the input channel does not exist has wasted the operator's time and the rig's.

## The one concrete method

```matlab
function response = record(obj, nSamples)
    response = obj.play_and_record(zeros(1, nSamples));
end
```

`record` is concrete and defaults to a **silent** `play_and_record`, which is correct for any duplex
device — zeros go out while the input is captured. Override it when a backend can acquire without
arming its output.

This is what `Engine.calibrate_reference` uses, and why: **the reference tone comes from an acoustic
calibrator seated on the microphone, so playing anything would only contaminate the recording.**

> 🔑 **The reason it is concrete rather than abstract is the same rule that governs
> [`stimgen.LogSink`](stimgen.LogSink-Class-Reference) and
> [`stimgen.HardwareHost`](stimgen.HardwareHost-Class-Reference):** a new method added as abstract
> would make every existing subclass unconstructable overnight. A method a backend has not
> overridden must have a safe default.

## Implementations

| Subclass | Talks to | Where it lives |
|---|---|---|
| [stimgen.calibration.WindowsSoundCardAdapter](stimgen.calibration.WindowsSoundCardAdapter-Class-Reference) | Windows audio devices via Audio Toolbox `audioPlayerRecorder` | Shipped with the package |
| *host-specific* | Whatever the host's hardware layer addresses | The host application. EPsych supplies `stimbridge.InterfaceAdapter` |

A host builds its adapter behind
[`HardwareHost.calibrationAdapter()`](stimgen.HardwareHost-Class-Reference), because *selecting which
interface can drive calibration* is host-specific and the host owns that decision.

## Offline is a supported state

The adapter is **optional at construction** everywhere it appears. An `Engine` without one still does
`compute_adjusted_voltage`, `load`, `save` and `describe`; the GUIs still open, with speaker preview
still working and only the measurement actions unavailable.

```matlab
eng = stimgen.calibration.Engine();                    % offline
eng = stimgen.calibration.Engine(adapter);             % live
eng.set_adapter(adapter);                              % attach later
eng.set_adapter([]);                                   % detach
eng.Fs                                                 % 0 with no adapter
```

`Engine` raises `stimgen:calibration:Engine:noAdapter` from `assert_adapter_` when a measurement is
attempted without one, and `stimgen:calibration:Engine:badAdapter` when handed something that is not
a `HwAdapter`.

## Writing one

```matlab
classdef MyRigAdapter < stimgen.calibration.HwAdapter
    properties (Access = private)
        Fs_
        Device_
    end

    methods
        function obj = MyRigAdapter(fs)
            obj.Fs_ = fs;
            obj.Device_ = open_my_hardware(fs);     % validate now, not mid-sweep
            if ~obj.Device_.hasInput
                error('myrig:adapter:noInput', 'No input channel is available.');
            end
        end

        function Fs = sample_rate(obj)
            Fs = obj.Fs_;
        end

        function response = play_and_record(obj, signal)
            arguments
                obj
                signal (1,:) double {mustBeReal, mustBeFinite}
            end
            response = obj.Device_.duplex(signal);   % (1,:) double, same length
        end
    end
end
```

Checklist:

- Validate at construction, and raise with a `package:Class:Reason` identifier.
- Return a **row vector the same length as `signal`**.
- Do not scale the signal — it arrives already scaled by `ExcitationVoltage`.
- Override `record` only if the backend can capture without arming its output.
- Release hardware in `delete`.

## See also

- [Hardware Integration](Hardware-Integration) — the three seams, and the RPvds circuit contract
- [stimgen.calibration.WindowsSoundCardAdapter](stimgen.calibration.WindowsSoundCardAdapter-Class-Reference) — the shipped implementation, and a worked example
- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — the only consumer
- [stimgen.HardwareHost](stimgen.HardwareHost-Class-Reference) — the other hardware seam
- [stimgen.LogSink](stimgen.LogSink-Class-Reference) — the third seam, with the same safe-default rule
- Repo docs: [stimgen_calibration.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_calibration.md)
- [Class Reference](Class-Reference)
