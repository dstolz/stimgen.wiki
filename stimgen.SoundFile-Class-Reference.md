# 🔊 `stimgen.SoundFile` Class Reference

Playback of pregenerated sound files from a labelled catalog —
[+stimgen/SoundFile.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/SoundFile.m).

This page is the class card. For the task-oriented guide read
[Working with Sound Files](Working-with-Sound-Files); for the base-class lifecycle,
[stimgen.StimType](stimgen.StimType-Class-Reference).

`SoundFile` is the exception that **reads rather than synthesizes**. One object owns a catalog of
sound files — vocalizations, phonemes, natural scenes — and presents them exactly the way
`stimgen.Tone` presents a vector of frequencies: `FileIndex` is a vectorizable property, so
`FileIndex = 1:8` produces eight variants that cycle under the usual selection modes and cross with
`SoundLevel` like any other axis.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [The catalog](#the-catalog)
- [Duration is derived, not set](#duration-is-derived-not-set)
- [Calibration modes](#calibration-modes)
- [Level reference](#level-reference)
- [Methods](#methods)
- [GUI metadata](#gui-metadata)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB
    class StimType {
        <<abstract>>
    }
    class SoundFile {
        +FileIndex
        +Channel
        +CalibrationMode
        +AnchorFrequency
        +LevelReference
        +Catalog
        +NFiles
        +Labels
        +FileNames
        +CurrentIndex
        +CurrentLabel
        +CurrentFileName
        +update_signal()
        +add_files(paths, labels)
        +add_folder(folder, pattern)
        +remove_files(sel)
        +set_label(sel, label)
        +embed(sel)
        +unembed(sel)
        +select_all()
        +browse_files()
        +find_file(sel)
        +file_info(sel)
        +catalog_table()
        +current_parameter_summary()
        +empty_catalog()$
        #apply_normalization()
        #apply_calibration()
        #onPropertyChanged(src, event)
        #propMeta()
    }
    StimType <|-- SoundFile
```

## Inheritance

```matlab
classdef SoundFile < stimgen.StimType
```

## Properties

`SetObservable, AbortSet` — assignment regenerates `Signal`.

| Property | Type / default | Role |
|---|---|---|
| `FileIndex` | `(1,:) double` positive integer = `1` | **The variant axis.** Which catalog entry to present |
| `Channel` | `(1,:) double` nonneg integer = `0` | Channel to extract; `0` mixes to mono. Vectorizable |
| `CalibrationMode` | `"Filtered"` \| `"Direct"` \| `"None"` = `"Filtered"` | How a spectrotemporally complex sound is calibrated (below). Scalar only |
| `AnchorFrequency` | `(1,1) double` nonneg = `0` | Hz for `"Direct"` mode; `0` means the waveform's spectral centroid |
| `LevelReference` | `"rms"` \| `"peak"` = `"rms"` | What `SoundLevel` refers to |

`SetObservable` (no `AbortSet`):

| Property | Type | Role |
|---|---|---|
| `Catalog` | `(1,1) struct` | The catalog itself (below) |

### Dependent

| Property | Returns |
|---|---|
| `NFiles` | Number of catalog entries |
| `Labels`, `FileNames` | String arrays over the catalog |
| `CurrentIndex`, `CurrentLabel`, `CurrentFileName` | The entry the active variant selects |

### Constants

| Constant | Value | Consequence |
|---|---|---|
| `IsMultiObj` | `false` | One object, one waveform at a time |
| `CalibrationType` | `"filter"` | **Names the LUT family only.** It routes `compute_adjusted_voltage` to the tone LUT, which both `Filtered` and `Direct` need; `apply_calibration` is overridden, so this constant does not decide the mode |
| `Normalization` | `"rms"` | **Base value only.** `apply_normalization` is overridden to honour `LevelReference`, which cannot be a `Constant` |
| `MaxCachedWaveforms` | `64` (private) | Decoded-waveform cache size |

## The catalog

`Catalog` is a **scalar struct of parallel 1×N arrays**, with fields:

| Field | Meaning |
|---|---|
| `Label` | Display name, unique within the catalog |
| `Path` | Absolute path on disk |
| `SourceFs` | Native sample rate |
| `NativeSamples` | Length at the native rate |
| `NChannels` | Channels in the file |
| `Embedded` | Whether the samples live in the object |
| `Data` | Those samples, when embedded |

Three deliberate properties of that shape:

- **Scalar**, so `get_variant_source_values_` can never mistake it for a variant axis — a struct
  array of 40 entries would otherwise become 40 combinations.
- **Absent from `propMeta`**, so no widget is generated for it. The `Browse...` and `Use All Files`
  buttons manipulate it instead.
- **Present in `UserProperties`**, so it — and any embedded samples — survive
  `toStruct`/`fromStruct` and a `.spl` bank.

Each entry is stored either as a **reference** to a file on disk (the default) or with its samples
**embedded**, so a saved bank is self-contained. `embed`/`unembed` move an entry between the two.

## Duration is derived, not set

`Duration` is slaved to the selected file, so:

- it is **removed** from `propMeta` (`base = rmfield(base,'Duration')`) rather than shown read-only,
  because there is no read-only widget; and
- it is written from inside `update_signal` behind the `syncingDuration_` guard flag, which
  suppresses the `SetObservable` listener for that one write so the update does not re-enter.

This is the same device [`stimgen.CapturedSignal`](stimgen.CapturedSignal-Class-Reference) uses, for
the same reason.

## Calibration modes

`CalibrationType` is a `Constant`, so mode selection could not be expressed through it —
`apply_calibration` is overridden instead. **Nothing in `stimgen.calibration` changes**: both
calibrated modes reach the tone LUT through the existing
`compute_adjusted_voltage("filter", value, level)` entry point, which substitutes
`ReferenceFrequency` when `value` is not finite.

| Mode | What happens | Use it for |
|---|---|---|
| `"Filtered"` | Equalize the whole spectrum with the calibration FIR, then apply a scalar level anchored at `ReferenceFrequency` (the right anchor once the spectrum is flat) | Broadband material |
| `"Direct"` | No equalization. Scalar level taken from the tone LUT at `AnchorFrequency`, or at the waveform's spectral centroid when that is `0` | Preserving a recording's native spectrum |
| `"None"` | Normalize only; no calibration voltage applied | Relative-level work |

`"Filtered"` raises `stimgen:SoundFile:NoEqualizer` when the loaded calibration has no filter —
run `design_filter` during calibration, or switch to `"Direct"`.

> ⚠️ **Filter taps realize their designed response only at the rate they were fitted for, and a
> mismatch is invisible in the output.** `stimgen.util.assert_filter_rate` checks it, and on failure
> the waveform is **dropped** (`obj.Signal = []`) as well as the error raised — the same discipline
> as `StimType.apply_calibration`. A stale signal that looks plausible is worse than none.

Equalization uses `stimgen.util.filter_aligned`, which undoes the FIR's group delay in place so the
recording keeps its length and its onset sample.

## Level reference

`apply_normalization` is overridden so `SoundLevel` can mean either of two things:

| `LevelReference` | `SoundLevel` refers to |
|---|---|
| `"rms"` | The long-term rms of the recording — right for continuous or repeating material |
| `"peak"` | Its absolute peak — right for a transient whose rms understates what the speaker has to deliver |

## Methods

### Catalog management

| Method | Role |
|---|---|
| `add_files(paths, labels)` | Add entries by path, with optional labels; labels are made unique |
| `add_folder(folder, pattern)` | Add every match in a folder |
| `remove_files(sel)` | Remove by index, label, or filename |
| `set_label(sel, label)` | Rename an entry |
| `embed(sel)` / `unembed(sel)` | Move samples into / out of the object |
| `select_all()` | `FileIndex = 1:NFiles` — the whole catalog becomes the variant axis |
| `browse_files()` | The `Browse...` button's callback; opens a file dialog |
| `find_file(sel)` | Resolve index, label or filename to an index |
| `file_info(sel)` | One entry as a struct |
| `catalog_table()` | The whole catalog as a `table`, for reading at the command line |
| `empty_catalog()` (static) | A correctly-shaped empty catalog struct |

### Overrides

| Method | Why |
|---|---|
| `update_signal()` | Loads (or reads from cache) the selected file's samples, reduces to one channel, resamples to `Fs`, and syncs `Duration` |
| `apply_normalization()` | Honours `LevelReference` |
| `apply_calibration()` | Implements the three calibration modes |
| `onPropertyChanged()` | Guards the derived `Duration` write |
| `current_parameter_summary()` | Leads with the file, since that is what identifies the stimulus |

Reading and resampling go through `stimgen.util.read_audio`. Decoded waveforms are cached, keyed on
(index, channel, target rate), up to `MaxCachedWaveforms` entries.

## GUI metadata

Two of the entries are **actions rather than properties** — `SoundFile` is the class that
demonstrates the `button` widget type, whose field name is only a widget `Tag` and need not name a
real property:

| Group / order | Field | Widget | Notes |
|---|---|---|---|
| Waveform 1 | `BrowseFiles` | button | caption `Browse...`, callback `browse_files` |
| Waveform 2 | `UseAllFiles` | button | caption `Use All Files`, callback `select_all` |
| Waveform 10 | `FileIndex` | expression field | vectorizable |
| Waveform 20 | `Channel` | Channel (0 = mix) | |
| Level 5 | `CalibrationMode` | dropdown | Filtered / Direct / None |
| Level 6 | `AnchorFrequency` | Anchor Freq (Hz, 0 = auto) | |
| Level 7 | `LevelReference` | dropdown | rms / peak |
| — | `Duration` | **removed** | derived from the file |

> 🔑 A `button` entry declares `text` (caption) and `callback` (a **public no-argument method on the
> stimulus object**). Both GUI generators have to exclude it from the `ValueChangedFcn` wiring they
> apply to every other widget, because a `uibutton` has no such callback.

## Usage

```matlab
s = stimgen.SoundFile;
s.add_folder('C:\vocalizations');
s.select_all;                     % FileIndex = 1:NFiles
s.SoundLevel = [50 60 70];        % 3 * NFiles variants
s.VariantSelectionMode = "ShuffleLeastUsed";
s.catalog_table

% Preserve each recording's own spectrum, anchored at its centroid
s.CalibrationMode = "Direct";
s.AnchorFrequency = 0;

% Make the bank self-contained before saving
s.embed(1:s.NFiles);
```

## See also

- [Working with Sound Files](Working-with-Sound-Files) — the task-oriented guide
- [stimgen.StimType](stimgen.StimType-Class-Reference) — the base class, `UserProperties`, and variant axes
- [stimgen.CapturedSignal](stimgen.CapturedSignal-Class-Reference) — the other class that carries samples rather than synthesizing them
- [Calibrating Your Rig](Calibrating-Your-Rig) — designing the equalization filter `"Filtered"` needs
- [File Formats](File-Formats) — what a `.spl` bank carries
- Repo docs: [stimgen_SoundFile.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SoundFile.md)
- [Class Reference](Class-Reference)
