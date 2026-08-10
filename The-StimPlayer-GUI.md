# The StimPlayer GUI

`stimgen.StimPlayer` is the stimulus-bank editor and player: a lightweight stimulus
workstation for assembling a reusable bank of stimuli, editing one item at a time,
previewing signals locally, and (with hardware attached) driving hardware-triggered
playback.

![StimPlayer window: waveform plot at top, stimulus bank list on the left, parameter editor on the right](images/StimPlayer.png)

```matlab
sp = stimgen.StimPlayer;          % offline: speaker preview only
sp = stimgen.StimPlayer(host);    % with a stimgen.HardwareHost for hardware playback
```

If you are new here, the [Tutorial](Tutorial-Your-First-Stimulus-Session) walks through
this window step by step.

## The three areas

### Signal plot (top)

Shows the waveform of the selected bank entry (time axis in ms). It refreshes on bank
selection, parameter edits, variant stepping, and during playback. The toolbar above it
gives one-click access to Load/Save Bank, Load Protocol, the Calibration GUI, Add/Remove
Stimulus, **Inspect Stimulus**, and **Play Selected**.

### Stimulus bank (bottom left)

- **Type dropdown + Add Stim** — instantiates the chosen stimulus type and adds it to the
  bank with a default name (`Tone_1`, …). Every class in the package appears here
  automatically, including **Patch**.
- **Remove** — deletes the selected entry.
- **Reps** — target number of presentations for the selected entry.
- **ISI (ms)** — global inter-stimulus interval; enter a scalar or a `min max` range for
  randomized intervals. (Stored in seconds on the object; entered in ms.)
- **Order** — `Serial` or `Shuffle` across bank entries.

### Parameter editor (right)

Rebuilt for whichever entry is selected. Properties are grouped into sections in a fixed
order — **Waveform**, **Level**, **Timing**, **Variant** — and every label/widget has a
hover tooltip. Vectorizable parameters are expression fields: type vectors or MATLAB
expressions directly ([Working with Variants](Working-with-Variants)).

Timing fields are in **milliseconds**. Some stimuli add action buttons here (e.g.
SoundFile's **Browse…**, Patch's **Edit Graph…**).

## The Stimulus Inspector

**Inspect Stimulus** (toolbar, or **File ▸ Inspect Stimulus**, `Ctrl+I`) opens a
read-only analysis window on the current selection — waveform + envelope, spectrum,
spectrogram, distortion, and measured signal metrics. It tracks the player selection and
never modifies the stimulus. Details: [The Stimulus Inspector](The-Stimulus-Inspector).

## Playback

Two distinct actions:

- **Play Stim / Play Selected** — previews the selected entry once through the computer
  speakers (works offline).
- **Run** — starts the session timer: repetitions, ISI, and ordering across the whole
  bank. With hardware attached it writes waveforms into the hardware's double buffers and
  toggles triggers; without hardware it logs that hardware output is unavailable and
  previews instead.

While running, bank-editing controls are locked; **Pause**/**Resume** and **Stop** control
the session. The player logs presentation order and trigger times.

### Scheduling model

Two layers compose:

1. **Across entries** — the player's **Order** control picks which bank entry plays next,
   until every entry reaches its **Reps** target.
2. **Within an entry** — each entry steps its own [variant](Working-with-Variants) cycle
   (or its multi-object children) using the stimulus's own Variant settings.

So you can, e.g., shuffle across three named stimuli while each one serially sweeps its
own frequency grid.

### Hardware playback

Hardware output requires a host application ([Hardware Integration](Hardware-Integration))
whose circuit exposes the buffer/trigger parameters `BufferData_0/1`, `BufferSize_0/1`,
and `x_Trigger_0/1`. A protocol can be loaded from **File ▸ Load Protocol**. If any
parameter is missing the player falls back to speaker preview — the GUI still works.

## Calibration

**File ▸ Calibration** attaches a saved `.esgc` calibration to the bank, so entries with
**Apply Calibration** enabled are scaled to true dB SPL. See
[Calibrating Your Rig](Calibrating-Your-Rig).

> After **Load Bank**, reattach the calibration — loaded banks do not restore it
> automatically.

## Saving and loading banks

**File ▸ Save Bank** / **Load Bank** persist the bank as a [`.spl` file](File-Formats):
every stimulus definition (including Patch graphs and embedded sound files), names, reps,
ISI, and play order.

## For host applications

An application embedding the player can hide session controls it owns itself:

```matlab
sp.set_control_visibility(ISI=false, Reps=false, PlayMode=false)
sp.set_control_visibility(All=false, Run=true)     % everything hidden but Run
sp.playback_control("Run")                          % drive playback from code
```

Hidden controls collapse their layout row; the underlying state stays fully scriptable.
