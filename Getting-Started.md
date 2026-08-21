# Getting Started

This page gets stimgen installed and verified. When you are done, continue with the
[Tutorial: Your First Stimulus Session](Tutorial-Your-First-Stimulus-Session).

## Requirements

- **MATLAB R2021a or newer**
- **Signal Processing Toolbox** — required (calibration filter design and spectral analysis)
- **Audio Toolbox** — only needed to run a *calibration* through a Windows sound card
  (`WindowsSoundCardAdapter`). Speaker preview and `play` use core MATLAB `audioplayer`
  and need no toolbox.

No hardware is required to use stimgen. All GUIs open in *offline mode* without it: you can
build stimuli, preview them through the computer speakers, and inspect saved calibrations.
Hardware playback and live calibration additionally require a host application that
implements the stimgen hardware interfaces (see [Hardware Integration](Hardware-Integration)).

## Installation

Clone the repository:

```
git clone https://github.com/dstolz/stimgen.git
```

Then add the repository **root** to the MATLAB path — *not* the `+stimgen` folder itself,
which MATLAB resolves as a package namespace:

```matlab
addpath('C:\src\stimgen')
```

```
stimgen/            <- add this folder to the path
  +stimgen/         <- the package; do NOT add this directly
  documentation/
  README.md
```

To make this permanent, add the `addpath` line to your `startup.m`, or use
**Home ▸ Set Path** in the MATLAB desktop.

## Verify the installation

```matlab
t = stimgen.Tone;
t.Frequency = 4000;
t.update_signal;
t.plot
```

A figure should appear showing a gated 4 kHz tone with its time axis in milliseconds.
If you have speakers:

```matlab
t.play
```

## The main GUIs

| Command | Opens | Use it for |
| --- | --- | --- |
| `stimgen.StimPlayer` | [The StimPlayer GUI](The-StimPlayer-GUI) | Building and playing banks of stimuli |
| `stimgen.calibration.CalibrationGui` | [Calibrating Your Rig](Calibrating-Your-Rig) | Measuring and saving speaker calibrations |
| `stimgen.SpotCheck` | [Spot-Checking a Stimulus](Spot-Checking-a-Stimulus) | Playing one stimulus through the rig and measuring what came back |

All three open with no arguments and no hardware — offline, `SpotCheck` can still load and
inspect a stimulus; only its **Run** is unavailable. The [Stimulus Inspector](The-Stimulus-Inspector)
opens from inside the StimPlayer (**Tools ▸ Inspect Stimulus**, `Ctrl+I`).

> [!NOTE]
> A third GUI, the drag-and-drop [Patch Editor](The-Patch-Editor) for composable stimuli,
> is a pre-release feature: it lives on the `feat/patch-composable-stimuli` branch and is
> not yet on `main`.

## A note for scripting users

Every stimulus is an ordinary MATLAB object; the GUIs are optional. For example:

```matlab
n = stimgen.Noise;
n.HighPass = 4000;          % Hz
n.LowPass  = 16000;         % Hz
n.Duration = 0.5;           % seconds — object properties are ALWAYS in seconds
n.SoundLevel = 65;          % dB SPL (meaningful once a calibration is attached)
n.update_signal;
n.plot
n.play
```

> [!IMPORTANT]
> **Units:** time-valued properties (`Duration`, `WindowDuration`, `ISI`, …) are stored in
> **seconds** on the objects. The GUIs display and accept **milliseconds**. Keep this in
> mind when switching between scripting and the GUIs.

## Common first-run problems

- **`Unrecognized function or variable 'stimgen'`** — the repository *root* is not on the
  path, or you added `+stimgen` itself. Add the parent folder.
- **Changes to a class file appear to have no effect** — MATLAB caches class definitions.
  Run `clear classes` (or restart MATLAB) after editing any stimgen source file.
- **No sound from `play`** — `play` uses MATLAB's built-in `audioplayer`; check your
  default output device.

More in [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
