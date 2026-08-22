# 📐 `stimgen.calibration.LiveUpdate` Class Reference

Payload broadcast by the `Engine` `LiveUpdate` event —
[+stimgen/+calibration/LiveUpdate.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/%2Bcalibration/LiveUpdate.m).

This page is the class card. For the emitter read
[stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference); for the renderer,
[stimgen.calibration.LiveMonitor](stimgen.calibration.LiveMonitor-Class-Reference).

One **immutable snapshot** of an in-progress calibration: the waveform just acquired, the span of it
that was actually measured, the run's partial lookup table, and the scalar metrics computed from that
measurement.

> 🔑 **Nothing here touches graphics.** Consumers render it — which is exactly what lets a host
> application listen to the stream to **log or forward** progress instead of plotting it.

## Class diagram

```mermaid
classDiagram
    direction LR
    class EventData {
        <<event.EventData>>
    }
    class LiveUpdate {
        +Stage
        +Phase
        +Fs
        +Excitation
        +Response
        +Span
        +Markers
        +MarkerLabels
        +Table
        +XLabel
        +XScale
        +XFactor
        +Index
        +Total
        +Repeat
        +RepeatTotal
        +Progress
        +Elapsed
        +Metrics
        +Context
        +Latency
        +default_table()$
        +default_metrics()$
        +default_latency()$
        +default_context()$
    }
    class Engine {
        -emit_live_(stage, phase, ...)
        -live_snapshot_(stage, phase, ...)
    }
    class LiveMonitor {
        +update(d)
    }
    EventData <|-- LiveUpdate
    Engine ..> LiveUpdate : constructs and notifies
    LiveUpdate ..> LiveMonitor : consumed by
```

## Inheritance

```matlab
classdef LiveUpdate < event.EventData
```

Every property is `SetAccess = immutable` — a snapshot cannot be edited after the fact.

## Properties

### What is happening

| Property | Type | Values |
|---|---|---|
| `Stage` | `(1,1) string` | `"reference"`, `"background"`, `"latency"`, `"tone"`, `"click"`, `"swept_sine"`, `"tone_test"`, `"filter_test"`, `"spot_check"`, `"manual"` |
| `Phase` | `(1,1) string` | `"start"`, `"measure"`, `"done"` — validated by the constructor |

### The record

| Property | Type | Meaning |
|---|---|---|
| `Fs` | `(1,1) double` | Sample rate of `Excitation`/`Response`, Hz |
| `Excitation` | `(1,:) double` | The waveform sent to the hardware, in volts |
| `Response` | `(1,:) double` | The microphone response recorded for it, in volts |
| `Span` | `(1,:) double` | `[first last]` sample index into `Response` that the measurement was computed over. **`[]` means the whole record** |
| `Markers` | `(1,:) double` | Frequencies of interest, e.g. `[f0 2*f0 3*f0]` |
| `MarkerLabels` | `(1,:) string` | One label per marker |

### The partial table

| Property | Meaning |
|---|---|
| `Table` | `x`, `measurement`, `spl_db`, `voltage`, `sd_db` — **`NaN` at points not yet measured** |
| `XLabel` | Axis label for `Table.x`, **already in display units** |
| `XScale` | `"log"` \| `"linear"` |
| `XFactor` | Multiply `Table.x` by this to reach display units |

`sd_db` is the across-repeat standard deviation of the level, `NaN` before a second pass exists to
compute one from. It is what the monitor draws as the convergence ribbon.

### Progress

| Property | Meaning |
|---|---|
| `Index` / `Total` | The point being measured, and how many there are |
| `Repeat` / `RepeatTotal` | The pass being measured, and how many there are |
| `Progress` | Fraction of the whole run complete, 0–1 |
| `Elapsed` | Seconds since the run started |

`Progress` is **inferred** when the caller does not pass it, by point-major counting:

```matlab
done = max(Index-1, 0) * max(RepeatTotal,1) + max(Repeat, 0);
p    = min(done / (Total * max(RepeatTotal,1)), 1);
```

> ⚠️ **A run whose measurement order is not point-major must pass `Progress` explicitly**, or the bar
> will be wrong.

### The three sub-structs

Each is filled from its `default_*` static via `fill_defaults_`, so **a caller may pass a partial
struct and a renderer can still index every field**.

#### `Metrics` — `default_metrics()`

| Field | Meaning |
|---|---|
| `spl_db`, `voltage` | The measurement itself |
| `snr_db`, `thd_db`, `h2_db`, `h3_db` | Noise and distortion |
| `peak_v`, `rms_v` | Amplitude |
| `dc_v` | The offset **still in** `Response` |
| `dc_removed_v` | The offset AC coupling took **off** it — `NaN` when the record was not coupled |
| `ac_coupled_hz` | The corner it was high-passed at — `NaN` likewise |
| `full_scale_v`, `clipping` | Headroom verdict, from the same `estimate_headroom_` test whose result is stored in the calibration metrics, so the warning on screen and the flag in the saved file cannot disagree |

The DC pair is reported together so the waveform panel can **say** which of the two it is showing,
rather than leaving it to be judged by eye.

#### `Context` — `default_context()`

Engine parameters a renderer needs to convert volts to dB SPL, to judge whether a required drive
voltage is reachable, and to transform the record the same way the engine measured it:

`ReferenceLevel` (94), `MicSensitivity` (1), `NormativeValue` (80), `ExcitationVoltage` (1),
`MaxOutputV` (10), `SpectralWindow` (`"auto"`), `SpectralFftLength` (0).

> 🔑 **The spectral settings ride along on purpose.** A renderer that re-transforms `Response` then
> reproduces the engine's own number rather than computing a second, differing one — so the peak
> drawn on the spectrum panel *is* the number that went into the LUT, which is the whole point of
> drawing it.

#### `Latency` — `default_latency()`

Conduction-delay diagnostics, populated only by the `"latency"` stage:

`fs`, `lag_ms`, `corr`, `corr_threshold`, `probe_v`, `probe_lag0_ms`, `delay_ms`, `bound_ms`,
`peak_v`, `noise_v`, `at_bound`, `valid`, `temperature_c`, `speed_of_sound_ms`, `path_m`.

> 🔑 **A renderer tests `lag_ms` for emptiness rather than the stage name**, so a payload that names
> no correlation simply does not draw one.

## Construction

```matlab
d = stimgen.calibration.LiveUpdate(stage, phase, Name=Value, ...)
```

Every field beyond `stage` and `phase` is optional and defaults to empty/NaN, so a caller supplies
only what it actually knows.

The Engine builds these in `live_snapshot_`, which fills in everything derivable from the engine
itself — sample rate, the excitation/response pair, the parameters needed to turn volts into dB SPL,
elapsed run time — so a call site supplies only what is specific to the measurement it just took.

> 🔑 **A caller's `Metrics` struct is *merged onto* the engine-derived one, not substituted for it**,
> so naming `spl_db` does not silently discard `peak_v` and the clipping flag.

## Listening to the stream

```matlab
eng = stimgen.calibration.Engine(adapter);
eng.set_configuration(ShowLivePlots=true);      % the gate

lh = addlistener(eng, 'LiveUpdate', @(~, d) fprintf( ...
    '%s/%s  point %d/%d  rep %d/%d  %.1f dB SPL  %.0f%%\n', ...
    d.Stage, d.Phase, d.Index, d.Total, d.Repeat, d.RepeatTotal, ...
    d.Metrics.spl_db, 100*d.Progress));

eng.calibrate_tones();
delete(lh)
```

> ⚠️ **`ShowLivePlots` gates the broadcast, not just the drawing.** A headless run pays nothing for a
> payload it would not render — but it also emits nothing for a listener to log. Set it true even
> when you are logging rather than plotting.

## See also

- [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) — `ShowLivePlots`, `emit_live_`, and the failure discipline around it
- [stimgen.calibration.LiveMonitor](stimgen.calibration.LiveMonitor-Class-Reference) — the shipped renderer
- [stimgen.calibration.SpectralOptions](stimgen.calibration.SpectralOptions-Class-Reference) — what `Context.SpectralWindow` resolves through
- [Calibration Internals](Calibration-Internals)
- [Class Reference](Class-Reference)
