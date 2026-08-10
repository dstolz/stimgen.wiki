# Working with Sound Files

`stimgen.SoundFile` presents **pregenerated sound files** — vocalizations, phonemes,
natural scenes — as a first-class stimulus. Instead of synthesizing from parameters, it
owns a **catalog** of files and presents them the way a `Tone` presents a vector of
frequencies: the file index is a [variant](Working-with-Variants) axis, so a folder of
recordings drops straight into the ordinary Serial / Shuffle selection machinery.

## Quick start (GUI)

1. In the [StimPlayer](The-StimPlayer-GUI), select **SoundFile** in the type dropdown and
   click **Add Stim**.
2. Click **Browse…** in the parameter panel and multi-select your `.wav` files. They are
   added to the catalog and all of them are selected for presentation.
3. Set **Sound Level**, reps, ISI as usual. Use **Use All Files** to re-select the whole
   catalog after editing the File Index field.

The **File Index** field is an expression field — `1:8` presents files 1–8, `[2 5]` just
those two. Crossing with level (`SoundLevel = [50 60 70]`) works like any other variant.

## Quick start (code)

```matlab
s = stimgen.SoundFile;
s.add_folder('C:\vocalizations');    % default pattern "*.wav"
s.select_all;                         % FileIndex = 1:NFiles -> one variant per file
s.SoundLevel = [50 60 70];            % crossed -> NFiles × 3 variants
s.VariantSelectionMode = "ShuffleLeastUsed";
s.catalog_table                       % view the catalog as a table
```

Other catalog operations: `add_files(paths, labels)`, `remove_files("usv_b")`,
`set_label(3, "attack_call")`. Labels default to the file name without extension and are
kept unique. **Removing entries renumbers the rest.**

## Which sound just played?

```matlab
s.CurrentIndex, s.CurrentLabel, s.CurrentFileName   % active variant, read-safely
s.find_file("attack_call")                          % by index, label, or file name
s.file_info(3)                                      % full details for one entry
```

The StimPlayer's summary line above the plot leads with the same identity:
`File 3/8: attack_call (usv_c.wav), Sound Level=60.0 dB SPL`.

## Duration follows the file

`Duration` is derived from the selected file — it is not editable for this type. Variants
with different files therefore have different durations; if your paradigm needs a fixed
trial window, set the ISI to accommodate the longest sound. A gate window longer than the
sound raises an error rather than silently misbehaving.

## Sample rate and channels

Files are resampled to the stimulus `Fs` on load (default 97656.25 Hz, the TDT rate).
`Channel` selects a channel: `0` averages to mono, `n` takes channel *n* — and it is
vectorizable, so `Channel = [1 2]` presents left and right as separate variants.
Decoded audio is cached (keyed on file, modification time, channel, and rate), so editing
a source file on disk is picked up automatically.

## Portable banks: embed vs. reference

By default a catalog entry is a *reference* to a file on disk — banks stay small. To make
a bank self-contained (plays on a machine that has never seen the original files):

```matlab
s.embed          % store all samples inside the object
s.embed(1:3)     % or just some entries
s.unembed(1)     % back to a disk reference (errors if the file is gone)
```

Embedded samples round-trip through [`.spl` bank files](File-Formats).

## Calibrating complex sounds

A vocalization has no single frequency to look up in a tone calibration. `SoundFile`
offers three strategies via **Calibration Mode**:

| Mode | What it does | Use when |
| --- | --- | --- |
| `Filtered` (default) | Equalizes the whole spectrum with the measured FIR filter, then anchors level at the calibration reference frequency | Broadband material on an uncorrected speaker — flattening first is what makes a single anchor valid |
| `Direct` | No equalization; level anchored at `AnchorFrequency` (or the spectral centroid when 0) | The recording is already equalized, or its native spectrum matters |
| `None` | No calibration voltage — normalized signal only | Preview / uncalibrated use |

`Filtered` requires the calibration to include an equalization filter — run **Design
Filter** during [calibration](Calibrating-Your-Rig), or switch to `Direct`.

**Level Reference** chooses what `SoundLevel` means: `rms` (default — correct for natural
sounds, where peak level is a poor loudness description) or `peak`. With RMS referencing,
a high-crest-factor sound can clip while its RMS-derived voltage is still small —
`SoundFile` checks the actual peak and raises a clear error listing both numbers.

## Errors you might see

All of these are mapped to user-facing guidance in the StimPlayer:

| Meaning | Typical cause |
| --- | --- |
| File not found | A referenced file was moved or deleted — re-add it or `embed` beforehand |
| Index out of range | `FileIndex` exceeds the catalog (often after removing entries) |
| Invalid channel | `Channel` higher than the file's channel count |
| Window too long | Gate window exceeds the (short) sound — shorten **Window Duration** |
| No equalizer | `Filtered` mode with a calibration lacking a designed filter |
| Voltage out of range | Peak output would exceed 10 V — lower the level |

An *empty* catalog is never an error: a fresh SoundFile renders silence until files are
added.
