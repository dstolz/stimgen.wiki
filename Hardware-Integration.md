# Hardware Integration

stimgen never references a host-application type. All hardware coupling goes through two
abstract classes; implement them to drive stimgen from your experiment framework. Both
are optional — omitted, every GUI runs in offline mode with speaker preview.

## Seam 1: `stimgen.HardwareHost`

Consumed by `StimPlayer` and `CalibrationGui`. The contract:

| Member | Purpose |
| --- | --- |
| `loadProtocol(path)` | Load a host protocol file (`.eprot`) describing circuits/connections |
| `connect()` / release | Bring interfaces up/down |
| `setMode(mode)` | Device mode, e.g. `"Preview"` |
| `findParameter(name)` | Resolve a named circuit parameter for read/write |
| `connectionState` | Current connectivity |
| `hasProtocol` / `protocolName` | Whether a protocol is loaded, and what to call it in status text |
| `calibrationAdapter()` | Build and return a working `HwAdapter` for a calibration-capable device |
| `sampleRate()` *(optional override)* | The hardware rate; when it reports one, the StimPlayer adopts it for the **whole bank** on hardware preview or Run |

```matlab
sp  = stimgen.StimPlayer(host);                                        % hardware playback
gui = stimgen.calibration.CalibrationGui(stimgen.calibration.Engine(), host);
```

Protocols can also be loaded later from either GUI's **File** menu — the GUIs delegate to
the host and hold no runtime or protocol state of their own.

## Seam 2: `stimgen.calibration.HwAdapter`

Consumed by `calibration.Engine`, and by the `StimPlayer`'s hardware preview as its
fallback route when the playback parameters below are absent. Two abstract methods, plus
one concrete:

```matlab
fs = adapter.sample_rate();          % Hz, must be nonzero
rec = adapter.play_and_record(sig);  % play sig, return the synchronized recording
rec = adapter.record(nSamples);      % concrete: silent acquisition (plays zeros) —
                                     % how the reference and background are recorded
```

`WindowsSoundCardAdapter` is the one built-in implementation. **Supporting a new device
means a new `HwAdapter` subclass — never an edit inside `Engine`.**

## StimPlayer playback parameter contract

At **Run** time, `StimPlayer` resolves these parameter names through
`host.findParameter` and disables hardware playback (falling back to speaker preview) if
any are missing:

```
BufferData_0   BufferData_1     audio data buffers
BufferSize_0   BufferSize_1     buffer length in samples
x_Trigger_0    x_Trigger_1      playback trigger pulses
```

These match the stimgen RPvds circuit template (`StimGenCircuit.rcx`) that a TDT-based
host's hardware circuit must expose. The player ping-pongs between buffer 0 and buffer 1
on successive trials: write waveform → set size → toggle the matching trigger.

A hardware **preview** (Play / Play All with `Output = Calibrated HW`) prefers this same
contract, pinned to slot 0, so it exercises the exact route a Run uses; it falls back to
`host.calibrationAdapter()` only when the playback parameters are absent. A circuit
typically exposes one contract or the other.

## Calibration adapter requirements

For `host.calibrationAdapter()` to build a working adapter (what
**File ▸ Initialize Runtime From Protocol…** needs in the CalibrationGui):

1. The protocol loads through `host.loadProtocol(path)` and exposes ≥ 1 interface.
2. At least one interface connects via `host.connect()`.
3. A connected interface exposes parameters equivalent to: `BufferSize` (write),
   `BufferOut` (write), `x_Trigger` (write), `BufferIndex` (read), `BufferIn` (read).
4. The interface reports a nonzero sample rate through `HwAdapter.sample_rate()`.

If several interfaces qualify, *which* one drives calibration is the host's choice —
`calibrationAdapter()` may scan in any order.

Failure identifiers surfaced in the GUI status bar / alert are host-specific but
representative: `noRuntimeInterfaces`, `attachAdapterFailed`, `missingParameter`,
`noSampleRate`, `connectFailed`. The GUI's own is
`stimgen:calibration:CalibrationGui:noHost` (runtime menu action with no host).

## Offline behavior (the fallback you get for free)

| Without | You still get |
| --- | --- |
| `HardwareHost` | Full bank editing, speaker preview, `.spl` save/load; CalibrationGui can load/inspect `.esgc` files |
| `HwAdapter` | Everything except live calibration measurement |

This is deliberate: the GUIs must open and be useful with no hardware present, so
integration bugs degrade to preview mode rather than hard failures.

## Legacy TDT file types

- `.eprot` — host protocol files; loaded only through `HardwareHost.loadProtocol`.
- `StimGen.prot` / `StimGen.ecfg` — assets from earlier tooling generations; they
  deserialize into host-specific objects and are not used by current stimgen save/load
  paths (`.esgc` / `.spl`).
