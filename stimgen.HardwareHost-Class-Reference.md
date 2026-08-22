# 🔌 `stimgen.HardwareHost` Class Reference

The abstract contract that lets stimgen GUIs drive experiment hardware —
[+stimgen/HardwareHost.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/HardwareHost.m).

This page is the class card. For the seam in context read
[Hardware Integration](Hardware-Integration).

`HardwareHost` is one of the **three abstract seams** that keep `stimgen` free of any dependency on a
host application. `stimgen` deliberately knows nothing about how protocols are stored or how hardware
is addressed: a host supplies a concrete subclass wrapping its own runtime and protocol objects, and
the stimgen GUIs talk only to this interface.

> ⚠️ **`stimgen` never references a host-application type.** Breaking that independence is the one
> thing a review should always reject.

## Class diagram

```mermaid
classDiagram
    direction LR

    class HardwareHost {
        <<abstract>>
        +loadProtocol(protocolInput)*
        +hasProtocol()*
        +protocolName()*
        +connect()*
        +release()*
        +setMode(modeName)*
        +findParameter(name)*
        +connectionState()*
        +calibrationAdapter()*
        +sampleRate()
    }
    class HostRuntimeHost {
        <<host application>>
    }
    class StimPlayer {
        +Host
        +HardwareAvailable
    }
    class CalibrationGui {
        +Host
    }
    class HwAdapter {
        <<abstract>>
    }

    HardwareHost <|-- HostRuntimeHost
    StimPlayer ..> HardwareHost : optional
    CalibrationGui ..> HardwareHost : optional
    HardwareHost ..> HwAdapter : calibrationAdapter returns
```

## Inheritance

```matlab
classdef (Abstract) HardwareHost < handle
```

## What a subclass must define

Every one of these is abstract. Omitting one makes the subclass unconstructable — at load time, not
mid-session.

| Method | Contract |
|---|---|
| `loadProtocol(obj, protocolInput)` | Load a protocol from a host-defined object or a filepath. **Throws** an `MException` on failure; stimgen catches and reports it through the GUI |
| `tf = hasProtocol(obj)` | True when a protocol is currently loaded |
| `name = protocolName(obj)` | A short `(1,1) string` naming it, for status text. `""` when none is loaded |
| `connect(obj)` | Connect every hardware interface the protocol defines. Throws if one fails |
| `release(obj)` | Release interfaces and clear runtime state. **Must be safe to call when nothing is connected** |
| `setMode(obj, modeName)` | Set the device mode for all interfaces: `"Preview"` or `"Idle"` |
| `p = findParameter(obj, name)` | Resolve a named hardware parameter to a handle exposing a gettable/settable `.Value`, or `[]` when absent. **Must not error when absent** |
| `state = connectionState(obj)` | `"None"` \| `"NotConnected"` \| `"Partial"` \| `"Ready"` |
| `adapter = calibrationAdapter(obj)` | Build a [`stimgen.calibration.HwAdapter`](stimgen.calibration.HwAdapter-Class-Reference) for the connected hardware. **Throws** if no connected interface can be adapted |

> 🔑 **`findParameter` returning `[]` rather than throwing is what makes the parameter contract a
> capability query.** `StimPlayer` resolves six names at Run time and falls back to speaker preview
> when any is missing; if a missing parameter threw, that graceful degradation would be an error
> dialog instead.

> 🔑 **`calibrationAdapter` is on the host because selecting *which* interface can drive calibration
> is host-specific.** A rack with three circuits, a sound card, and a camera — only the host knows
> which one has the speaker on it.

## The one optional hook

```matlab
function Fs = sampleRate(~)
    Fs = NaN;      % "unknown"
end
```

**Concrete, with a safe default.** Override it when the host can determine the rate its converters
run at, and stimgen GUIs will generate stimuli to match. `NaN` means *unknown*, which leaves the rate
under the operator's control.

> 🔑 **That is the rule for this hierarchy, and for
> [`stimgen.LogSink`](stimgen.LogSink-Class-Reference) and
> [`stimgen.calibration.HwAdapter`](stimgen.calibration.HwAdapter-Class-Reference) too:** a new
> method added as **abstract** would make every host's existing subclass unconstructable overnight. A
> hook a host has not overridden must mean "this host declines", never "assume all is well".

[`StimPlayer`](stimgen.StimPlayer-Class-Reference) calls it at Run time and rewrites the bank's `Fs`
when it gets a number, because a stimulus authored at one rate is the wrong duration and pitch on a
device running at another.

## Consumers

| Class | Uses the host for |
|---|---|
| [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference) | Protocol loading, connect/release, `setMode`, the six buffer/trigger parameters, `sampleRate`, and `calibrationAdapter` for hardware preview |
| [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) | The **File ▸ Initialize Runtime From Protocol** actions, and `calibrationAdapter` |

## Offline mode

**Passing no host is a supported state, not a degraded one.** The GUIs open, banks are edited,
stimuli are generated and inspected, saved calibrations are loaded and read; speaker preview still
works, and only hardware playback is disabled.

```matlab
player = stimgen.StimPlayer();                              % offline
player = stimgen.StimPlayer(stimbridge.RuntimeHost('my.eprot'));   % host-supplied
```

## The hardware parameter contract

A host that wants hardware-triggered playback from `StimPlayer` must expose these through
`findParameter`:

| Parameter | Purpose |
|---|---|
| `BufferData_0`, `BufferData_1` | Audio data buffers |
| `BufferSize_0`, `BufferSize_1` | Buffer length in samples |
| `x_Trigger_0`, `x_Trigger_1` | Playback trigger pulses |

These match the `StimGenCircuit.rcx` RPvds circuit template. Any one missing disables hardware
playback and falls back to speaker preview.

## Usage

```matlab
% A host application supplies the concrete implementation
player = stimgen.StimPlayer(stimbridge.RuntimeHost('my.eprot'));

% Offline: speaker preview only, no host required
player = stimgen.StimPlayer();

% A calibration driven through the same host
gui = stimgen.calibration.CalibrationGui(host);
```

Writing one:

```matlab
classdef MyHost < stimgen.HardwareHost
    methods
        function loadProtocol(obj, input), ... end
        function tf = hasProtocol(obj), ... end
        function name = protocolName(obj), ... end
        function connect(obj), ... end
        function release(obj), ... end             % safe when nothing is connected
        function setMode(obj, modeName), ... end
        function p = findParameter(obj, name)
            p = [];                                 % never error on absent
            ...
        end
        function state = connectionState(obj), ... end
        function adapter = calibrationAdapter(obj), ... end

        function Fs = sampleRate(obj)               % optional
            Fs = obj.rack.Fs;
        end
    end
end
```

## See also

- [Hardware Integration](Hardware-Integration) — the three seams and the RPvds circuit contract
- [stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference) — the calibration-I/O seam this returns
- [stimgen.LogSink](stimgen.LogSink-Class-Reference) — the logging seam, with the same safe-default rule
- [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference), [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) — the two consumers
- Repo docs: [stimgen_TDT_RPvds.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_TDT_RPvds.md)
- [Class Reference](Class-Reference)
