# 📘 Class Reference

Every class in the stimgen toolbox, grouped by subsystem and alphabetical within a group. Each one
has a **class-reference page**: a class diagram, its members, its contract, and the defaults that are
decisions rather than accidents.

> 🗺️ **This is the directory; [Developer Guide](Developer-Guide) is the map.** The guide shows how
> the three subsystems and the three abstract seams fit together. Reach for it when you do not know
> where a class sits; reach for this page when you know which class you need and want its members.

Three layers, in order of authority — read down when you need more, not up:

| Layer | Answers |
|---|---|
| [`documentation/`](https://github.com/dstolz/stimgen/tree/main/documentation) in the code repo | Why it works this way, at length. **Authoritative** |
| This index and the class pages under it | What the members are, how they relate, what the defaults mean |
| The guide pages ([The StimType Contract](The-StimType-Contract), [Calibration Internals](Calibration-Internals), …) | How to get a job done |

The toolbox is **three subsystems, three abstract seams, and one tool that spans them**:

```mermaid
graph TB
    subgraph gen["🔊 Stimulus generation"]
        ST["StimType (abstract)"]
        SUB["Tone · Noise · AMnoise · AttackModNoise<br/>FMtone · SweptSine · ClickTrain · TORC · SoundFile"]
        CS["CapturedSignal"]
        ST --- SUB
        ST --- CS
    end
    subgraph play["▶️ Playback"]
        SP["StimPlay"]
        SPL["StimPlayer"]
        SP --- SPL
    end
    subgraph cal["📐 Calibration"]
        ENG["calibration.Engine"]
        SC["StimCalibration"]
        CG["calibration.CalibrationGui"]
        LM["calibration.LiveMonitor"]
        ENG --- SC
        ENG --- CG
        ENG --- LM
    end
    subgraph insp["🔬 Inspection"]
        SI["StimInspector"]
        SPC["SpotCheck"]
    end

    gen --> play
    play -.->|"HardwareHost 🔌"| cal
    cal -.->|"HwAdapter 🔌"| HW["host hardware /<br/>WindowsSoundCardAdapter"]
    SPC --> ENG
    SPC --> CS
    SPC --> SI
    LOG["LogSink 📋"] -.->|"third seam"| gen
```

---

## Stimulus generation — `stimgen`

| Class | What it is |
|---|---|
| [stimgen.AMnoise](stimgen.AMnoise-Class-Reference) | Sinusoidally amplitude-modulated band-limited noise, with the Viemeister rms correction. |
| [stimgen.AttackModNoise](stimgen.AttackModNoise-Class-Reference) | Ramped/damped attack-modulated noise; `Z` trades attack against decay. |
| [stimgen.CapturedSignal](stimgen.CapturedSignal-Class-Reference) | A microphone record wearing the `StimType` interface. Nothing is done to the samples. |
| [stimgen.ClickTrain](stimgen.ClickTrain-Class-Reference) | Rectangular click train; reads the click LUT, keyed on duration. |
| [stimgen.FMtone](stimgen.FMtone-Class-Reference) | Frequency-modulated tone, `ModulationDepth` in Hz of peak deviation. |
| [stimgen.Noise](stimgen.Noise-Class-Reference) | Band-limited Gaussian noise; also the base class for the two modulated variants. |
| [stimgen.SoundFile](stimgen.SoundFile-Class-Reference) | A labelled catalog of sound files, presented as variants. Reads rather than synthesizes. |
| [stimgen.StimType](stimgen.StimType-Class-Reference) | **Abstract base for every stimulus.** Level, duration, gating, `Fs`, variants, serialization, GUI generation. |
| [stimgen.SweptSine](stimgen.SweptSine-Class-Reference) | Log-sine or linear chirp; also the excitation every swept-sine calibration plays. |
| [stimgen.Tone](stimgen.Tone-Class-Reference) | Pure tone, and the worked example of a variable-unit property (`WindowMethod`). |
| [stimgen.TORC](stimgen.TORC-Class-Reference) | Temporally Orthogonal Ripple Combination; recovers an STRF from one stimulus-response pair. |

---

## Playback — `stimgen`

| Class | What it is |
|---|---|
| [stimgen.StimPlay](stimgen.StimPlay-Class-Reference) | One bank item: a stimulus plus reps, ISI and selection order. |
| [stimgen.StimPlayer](stimgen.StimPlayer-Class-Reference) | The bank editor and player. Double-buffered hardware playback from its own timer. |

---

## Inspection and verification — `stimgen`

| Class | What it is |
|---|---|
| [stimgen.SpotCheck](stimgen.SpotCheck-Class-Reference) | Play one stimulus through the rig, record it, and compare what came back with what was asked for. |
| [stimgen.StimInspector](stimgen.StimInspector-Class-Reference) | Read-only detail window: waveform, envelope, spectrum, spectrogram, distortion, metrics. |

---

## Calibration — `stimgen.calibration`, plus one wrapper

| Class | What it is |
|---|---|
| [stimgen.calibration.CalibrationGui](stimgen.calibration.CalibrationGui-Class-Reference) | The one interactive front end. Drives an `Engine`; draws nothing itself. |
| [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference) | **All the measurement math**, the LUTs, the equalizer, and `.esgc` save/load. |
| [stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference) | 🔌 **Abstract seam.** `sample_rate` and `play_and_record`, plus a concrete `record`. |
| [stimgen.calibration.LiveMonitor](stimgen.calibration.LiveMonitor-Class-Reference) | The only thing in the package that draws. Renders the `LiveUpdate` stream. |
| [stimgen.calibration.LiveUpdate](stimgen.calibration.LiveUpdate-Class-Reference) | The immutable per-measurement payload. Touches no graphics, so a host can log it instead. |
| [stimgen.calibration.SpectralOptions](stimgen.calibration.SpectralOptions-Class-Reference) | The analysis window and transform length every spectral estimator resolves through. |
| [stimgen.calibration.WindowsSoundCardAdapter](stimgen.calibration.WindowsSoundCardAdapter-Class-Reference) | The one built-in `HwAdapter`, via Audio Toolbox `audioPlayerRecorder`. |
| [stimgen.StimCalibration](stimgen.StimCalibration-Class-Reference) | Headless wrapper around an `Engine`; the form a calibration takes once serialized. |

---

## The abstract seams — `stimgen`

These three are what keep the package free of any dependency on a host application. **A new method
added to any of them must be concrete with a safe default**, or every host's existing subclass
becomes unconstructable.

| Class | What it is |
|---|---|
| [stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference) | 🔌 Calibration I/O. Consumed only by `Engine`. |
| [stimgen.FcnLogSink](stimgen.FcnLogSink-Class-Reference) | 📋 A `LogSink` wrapping a plain function handle, for scripts and tests. |
| [stimgen.HardwareHost](stimgen.HardwareHost-Class-Reference) | 🔌 Protocol load, connect/release, `setMode`, `findParameter`, `calibrationAdapter`. |
| [stimgen.LogSink](stimgen.LogSink-Class-Reference) | 📋 Takes delivery of every message stimgen logs, so a host keeps one log per session. |

---

## Utilities — `stimgen.util`

Functions, not classes, so they have no class-reference page. Listed here because they are part of
the public surface.

| Function | What it does |
|---|---|
| `stimgen.util.assert_filter_rate(calData, fs)` | Refuse an equalization filter about to be run at a rate other than the one it was designed for. |
| `stimgen.util.filter_aligned(Hd, x, grpDelay)` | Filter `x` and undo the filter's group delay, returning a signal the same length. |
| `stimgen.util.isEnabled(level)` | True when a `vprintf` call at this level would produce output. |
| `stimgen.util.logSink(sink)` | Install, read, or uninstall the host [LogSink](stimgen.LogSink-Class-Reference). |
| `stimgen.util.parse_numeric_vector(text, label)` | Parse a GUI text entry into a positive numeric row vector. |
| `stimgen.util.read_audio(src, channel, targetFs)` | Read (or accept) an audio waveform, reduce to one channel, resample. |
| `stimgen.util.toolbar_icon(name)` | Procedurally-drawn flat glyph for a GUI toolbar button. |
| `stimgen.util.tooltip(source, key)` | **The only reader of `+stimgen/tooltips.json`.** Hover help for one parameter or control. |
| `stimgen.util.verbosityGate(level)` | stimgen's built-in gate, and the only place `GVerbosity` is read. |
| `stimgen.util.vprintf(level, [red], msg, ...)` | The logging entry point. Nothing in its path throws. |
| `stimgen.util.vprintfFallback(level, red, msg, args)` | The built-in logger behind it, when no sink is installed. |
| `stimgen.util.weighting_db(f, type)` | Standard A/B/C/D acoustic frequency weighting, in dB. |

---

## Conventions that cut across the classes

Each of these is stated in full on the page named, and is worth knowing before reading any class:

| Convention | Where |
|---|---|
| **Class-folder layout** — one method per file, plus a signature line in the classdef | [Developer Guide](Developer-Guide) |
| **`update_signal` must guard the variant cycle**, and read through `selected_value` | [stimgen.StimType](stimgen.StimType-Class-Reference#what-a-subclass-must-define) |
| **Subclass defaults are prepended to the superclass constructor**, never assigned after it | [stimgen.StimType](stimgen.StimType-Class-Reference#usage) |
| **Signal pipeline order is normalize → calibrate → gate** | [stimgen.StimType](stimgen.StimType-Class-Reference#the-signal-pipeline) |
| **Time is seconds in the object, milliseconds in the GUI** | [stimgen.StimType](stimgen.StimType-Class-Reference#time-is-seconds-in-the-object-milliseconds-in-the-gui) |
| **GUIs are generated from `propMeta`** — and two generators must both learn a new widget type | [stimgen.StimType](stimgen.StimType-Class-Reference#gui-generation) |
| **Tooltip text lives in one JSON file**, read only through `stimgen.util.tooltip` | [Serialization and Conventions](Serialization-and-Conventions) |
| **Class discovery is filename-based** — a class folder is how a subclass opts out | [stimgen.StimType](stimgen.StimType-Class-Reference#static-helpers) |
| **A vector property in `UserProperties` is a variant axis** | [stimgen.CapturedSignal](stimgen.CapturedSignal-Class-Reference#not-a-persistence-format) |
| **Reading a variant without advancing it** — `active_variant_values`, not `selected_value` | [stimgen.StimType](stimgen.StimType-Class-Reference#variant-machinery) |
| **The dB SPL scale is defined in exactly one place** | [stimgen.calibration.Engine](stimgen.calibration.Engine-Class-Reference#the-db-spl-scale-is-defined-here-once) |
| **Error identifiers follow `stimgen:Class:Reason`** | [Serialization and Conventions](Serialization-and-Conventions) |
| **Serialization persists only `UserProperties`** plus the core base-class set | [stimgen.StimType](stimgen.StimType-Class-Reference#serialization) |

---

## See also

- [Developer Guide](Developer-Guide) — architecture, subsystems, and the design rules
- [The StimType Contract](The-StimType-Contract) — the base-class lifecycle in prose
- [Adding a New Stimulus Type](Adding-a-New-Stimulus-Type) — the authoring recipe
- [The Variant System](The-Variant-System) — combination modes, selection modes, and the cache
- [Calibration Internals](Calibration-Internals) — the measurement chain and the LUT schema
- [Hardware Integration](Hardware-Integration) — the seams and the RPvds circuit contract
- [Serialization and Conventions](Serialization-and-Conventions) — persistence, error identifiers, logging
- [Stimulus Types](Stimulus-Types) — the same stimuli, described for someone building one
