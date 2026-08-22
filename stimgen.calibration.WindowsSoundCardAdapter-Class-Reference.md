# 🔌 `stimgen.calibration.WindowsSoundCardAdapter` Class Reference

Audio Toolbox-backed calibration adapter for Windows sound devices —
[+stimgen/+calibration/WindowsSoundCardAdapter.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/WindowsSoundCardAdapter.m).

This page is the class card. For the contract it implements read
[stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference).

The **one built-in `HwAdapter` implementation**. It provides blocking duplex playback/recording
through `audioPlayerRecorder`, returning a mono microphone response sized to match the requested
excitation vector.

> ⚠️ **Requires the Audio Toolbox.** It is the only part of `stimgen` that does; everything else needs
> only the Signal Processing Toolbox.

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
        +delete()
        -create_device_()
        -validate_stream_()
    }
    class Engine {
        +Adapter
    }
    HwAdapter <|-- WindowsSoundCardAdapter
    Engine o-- "0..1" WindowsSoundCardAdapter
    note for WindowsSoundCardAdapter "Wraps audioPlayerRecorder (Audio Toolbox)"
```

## Inheritance

```matlab
classdef WindowsSoundCardAdapter < stimgen.calibration.HwAdapter
```

`record(nSamples)` is **not** overridden — the inherited silent `play_and_record` is exactly right
for a duplex device.

## Construction

```matlab
a = stimgen.calibration.WindowsSoundCardAdapter();
a = stimgen.calibration.WindowsSoundCardAdapter(Name=Value);
```

| Option | Type / default | Role |
|---|---|---|
| `SampleRate` | positive double = `48000` | Hz |
| `Device` | string = `""` | Device name; empty uses the system default |
| `InputChannel` | positive integer = `1` | Which channel to extract from the recording |
| `SamplesPerFrame` | positive integer = `1024` | Frame size for streaming I/O |

All four are stored privately (`Fs_`, `Device_`, `InputChannel_`, `SamplesPerFrame_`) — the adapter
exposes no settable properties, because changing any of them mid-session would invalidate the
validated stream.

## Fail-fast validation

The constructor does two things beyond storing options, and **both can throw**:

| Step | Raises |
|---|---|
| `create_device_` — construct the `audioPlayerRecorder` | `stimgen:calibration:WindowsSoundCardAdapter:initFailed` |
| — and check the device honoured the requested rate | `…:sampleRateMismatch` |
| `validate_stream_` — push one silent frame through | `…:duplexUnavailable`, `…:noInputData`, `…:badInputChannel` |

> 🔑 **This is the `HwAdapter` fail-fast rule in practice.** A rig whose sound card silently
> resampled, or whose input channel does not exist, is discovered at construction — not two minutes
> into a tone sweep. The device is released before every one of those errors is raised.

## Methods

| Method | Role |
|---|---|
| `Fs = sample_rate()` | The configured rate |
| `response = play_and_record(signal)` | Blocking duplex pass (below) |
| `delete()` | `release` the device, ignoring failures during teardown |

### `play_and_record`

```matlab
response = a.play_and_record(signal);   % (1,:) double in, (1,:) double out
```

1. **Clamps** the signal to `[-1, +1]`. A sound card's converter has no headroom above full scale, so
   anything beyond it would clip in hardware anyway; clamping makes that explicit.
2. Streams it frame by frame at `SamplesPerFrame`, zero-padding the final partial frame.
3. Extracts `InputChannel` from each returned frame into a mono record.
4. Returns a row vector **the same length as `signal`**.

An empty `signal` returns immediately. Errors along the way:

| Identifier | When |
|---|---|
| `…:streamFailure` | The `audioPlayerRecorder` call threw mid-stream |
| `…:badInputChannel` | The device returned fewer channels than `InputChannel` |
| `…:nonFiniteData` | The record contains non-finite values — *check device configuration* |

> ⚠️ **The signal arrives already scaled by `Engine.ExcitationVoltage`.** The adapter does not scale
> it; a sound card's `[-1, 1]` full scale and the engine's `MaxOutputVoltage` are related by whatever
> the analog chain does, which is exactly what the calibration measures.

## Where it fits

| Use | How |
|---|---|
| A calibration on a laptop or a bench sound card | `Engine(a)` — the ordinary standalone path |
| A spot check | `stimgen.SpotCheck(a)` |
| A rig whose hardware is addressed by a host application | **Not this class.** The host supplies its own adapter through `HardwareHost.calibrationAdapter()` |

## Usage

```matlab
a   = stimgen.calibration.WindowsSoundCardAdapter(SampleRate=48000);
eng = stimgen.calibration.Engine(a);

eng.calibrate_reference();      % goes through the inherited record()
eng.calibrate_tones([], 3);

% Naming a device and an input channel explicitly
a = stimgen.calibration.WindowsSoundCardAdapter( ...
        SampleRate=96000, Device="Focusrite USB ASIO", InputChannel=2);

% Spot check on the same hardware
sc = stimgen.SpotCheck(a);
```

## See also

- [stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference) — the contract, and how to write another
- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — the consumer
- [stimgen.SpotCheck](stimgen.SpotCheck-Class-Reference)
- [Hardware Integration](Hardware-Integration), [Calibrating Your Rig](Calibrating-Your-Rig)
- [Getting Started](Getting-Started) — toolbox requirements
- [Class Reference](Class-Reference)
