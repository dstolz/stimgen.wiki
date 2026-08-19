# The StimPlayer GUI

`stimgen.StimPlayer` is the stimulus-bank editor and player: a lightweight stimulus
workstation for assembling a reusable bank of stimuli, editing one item at a time,
previewing signals locally, and (with hardware attached) driving hardware-triggered
playback.

![StimPlayer window: waveform plot at top, stimulus bank list on the left, parameter editor on the right](images/StimPlayer.png)

*A bank of three stimuli with the AM noise selected: its gated 5 Hz AM waveform in the
plot, its parameters in the editor, and the status bar reporting "speaker preview only"
with no calibration loaded.*

```matlab
sp = stimgen.StimPlayer;          % offline: speaker preview only
sp = stimgen.StimPlayer(host);    % with a stimgen.HardwareHost for hardware playback
```

If you are new here, the [Tutorial](Tutorial-Your-First-Stimulus-Session) walks through
this window step by step.

## The window

### Signal plot (top)

Shows the waveform of the selected bank entry (time axis in ms), with the bank label and
the current parameter summary as its title. It refreshes on bank selection, parameter
edits, variant stepping, and during playback. The toolbar above it gives one-click access
to Load Protocol, Load/Save Bank, the Calibration GUI, Add/Remove Stimulus,
**Inspect Stimulus**, and **Play Selected**.

### Stimulus bank (bottom left)

- **Type dropdown + Add Stim** — instantiates the chosen stimulus type and adds it to the
  bank; the list shows each entry as `Tone_1  [Tone]`. Every stimulus class in the
  package appears in the dropdown automatically.
- **Remove** — deletes the selected entry.
- **Reps** — target number of presentations for the selected entry. Variants are stepped
  *within* those presentations; they do not multiply them.
- **ISI (ms)** — global inter-stimulus interval; enter a scalar or a `min max` range for
  randomized intervals. (Stored in seconds on the object; entered in ms.)
- **Sample Rate** — the bank-wide sample rate every entry is generated at. Editing it
  regenerates the whole bank, all-or-nothing: if any entry cannot render at the new rate,
  the old rate is restored. When hardware is attached the host's rate is adopted
  automatically.
- **Order** — `Serial` or `Shuffle` across bank entries.
- **`<` / `>` + `Combo: n / m`** — step through the selected entry's
  [variant](Working-with-Variants) combinations (the left/right arrow keys do the same).
- **Output** — where **Play** and **Play All** audition the stimulus: `Speakers` (the
  computer sound card) or `Calibrated HW` (the attached host's hardware). See
  [Preview output](#preview-output-and-the-calibration-status) below.
- **Play / Play All** — preview the selected entry once, or step through all of its
  variant combinations in turn (the button becomes **Stop** mid-cycle).

### Parameter editor (right)

Rebuilt for whichever entry is selected, with a **Bank Label** rename field at the top.
Properties are grouped into sections in a fixed order — **Waveform**, **Level**,
**Timing**, **Variant** — and every label/widget has a hover tooltip. Vectorizable
parameters are expression fields: type vectors or MATLAB expressions directly
([Working with Variants](Working-with-Variants)).

Timing fields are in **milliseconds**. Some stimuli add action buttons here (e.g.
SoundFile's **Browse…**).

### Status bar (bottom)

From left to right: the protocol/hardware state (`Protocol: none | HW: speaker preview
only`, or the loaded protocol and its rate), the **calibration status label**, a
computing lamp, the latest status message, and the session's presented/total counter.

The calibration label is the at-a-glance answer to "am I hearing calibrated levels?":

| Color | Text | Meaning |
| --- | --- | --- |
| 🔴 red | `No calibration` | No calibration loaded at all |
| 🟠 amber | `Cal: <name> (speakers)` | A calibration is loaded, but the speaker preview normalizes the signal — its levels are **not** reproduced |
| 🟢 green | `Cal: <name> > HW` | The preview output plays the calibrated waveform verbatim |

Its tooltip carries the calibration's source path and timestamp, how many bank items
apply it, and a warning when the calibration's sample rate differs from the bank's.

## Menus

| Menu | Items |
| --- | --- |
| **File** | Load Protocol (`Ctrl+P`), Recent Protocols, Load Bank (`Ctrl+L`), Save Bank (`Ctrl+S`), Recent Stimulus Banks |
| **Calibration** | Load Calibration (`Ctrl+C`), Recent Calibrations, Open Calibration GUI |
| **Tools** | Inspect Stimulus (`Ctrl+I`), Export Signal to Workspace, Export All Signals to Workspace, Export Bank as StimType Objects |

The three **Recent** submenus remember the nine most recent files each, across MATLAB
sessions; picking an entry skips the file dialog.

The **Tools** exports put the current work into the base workspace: `y` (the displayed
signal), `signals` (a struct array with `.Fs`, `.signal`, `.parameters` for every
combination of every entry), and `stimBank` (deep-copied `StimType` objects, one per
combination) — the escape hatch from GUI to script.

## The Stimulus Inspector

**Inspect Stimulus** (toolbar, or **Tools ▸ Inspect Stimulus**, `Ctrl+I`) opens a
read-only analysis window on the current selection — waveform + envelope, spectrum,
spectrogram, distortion, and measured signal metrics. It tracks the player selection and
never modifies the stimulus. Details: [The Stimulus Inspector](The-Stimulus-Inspector).

## Playback

Two distinct actions:

- **Play / Play All** — preview the selected entry (or all of its variant combinations in
  turn) through the selected **Output**. Preview only: it does not advance the run
  counter.
- **Run** — starts the session timer: repetitions, ISI, and ordering across the whole
  bank. With hardware attached it writes waveforms into the hardware's double buffers and
  toggles triggers; without hardware it logs that hardware output is unavailable and
  previews instead.

While running, bank-editing controls are locked; **Pause**/**Resume** and **Stop** control
the session. The player logs presentation order and trigger times.

### Preview output and the calibration status

The **Output** dropdown routes Play / Play All:

- **Speakers** — the computer sound card, with the signal normalized to unit peak.

> [!WARNING]
> A speaker preview never reproduces calibrated levels — the normalization discards them.
> The calibration status label turns **amber** to say so. To *hear* calibrated levels,
> switch Output to `Calibrated HW`.

- **Calibrated HW** — the attached host's hardware, playing the generated waveform
  verbatim, so a calibrated stimulus is heard at its calibrated level. Requires the
  player to have been opened from a host application; selecting it without one reverts
  the dropdown with an error.

A hardware preview takes the **same route a Run takes** when it can: it prefers the
playback parameters (`BufferData_0`, `BufferSize_0`, `x_Trigger_0`) and falls back to the
host's calibration adapter (`BufferOut`/`BufferIn`) only when they are absent — so what
you audition is what the experiment will play. Two guards apply: the waveform's peak must
stay within ±10 V, and the stimulus sample rate must match the hardware's.

Hardware playback cannot be cut off mid-waveform, so during a hardware **Play All**,
Stop takes effect once the current combination finishes.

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

**Calibration ▸ Load Calibration** (`Ctrl+C`) attaches a saved `.esgc` calibration to the
bank, so entries with **Apply Calibration** enabled are scaled to true dB SPL. New
entries added afterwards pick it up too — the whole bank shares one calibration state.
**Calibration ▸ Open Calibration GUI** opens the
[calibration window](Calibrating-Your-Rig) directly.

> [!NOTE]
> After **Load Bank**, each item's own *embedded* calibration is restored, but a
> player-level calibration is cleared (it belonged to the previous bank) — reattach it
> from **Calibration ▸ Load Calibration**.

## Saving and loading banks

**File ▸ Save Bank** / **Load Bank** persist the bank as a [`.spl` file](File-Formats):
every stimulus definition (including embedded sound files), names, reps, ISI, and play
order.

## For host applications

An application embedding the player can hide session controls it owns itself:

```matlab
sp.set_control_visibility(ISI=false, Reps=false, PlayMode=false)
sp.set_control_visibility(SampleRate=false, Output=false)
sp.set_control_visibility(All=false, Run=true)      % everything hidden but Run
sp.playback_control("Run")                          % drive playback from code
```

Hidden controls collapse their layout row; the underlying state stays fully scriptable.
