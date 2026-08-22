# stimgen

**stimgen** is a MATLAB toolbox (R2021a+) for auditory stimulus generation, playback, and
speaker/microphone calibration. It builds precisely parameterized acoustic stimuli — tones,
noise, AM/FM sounds, click trains, swept sines, ripple stimuli, and sound-file catalogs
(with freely composed signal graphs on the way 🚧) — manages banks of them for playback,
and converts requested dB SPL levels into hardware voltages via a measured calibration.

stimgen runs standalone, with no dependency on any host application. Host applications
integrate through two abstract interfaces (`stimgen.HardwareHost` and
`stimgen.calibration.HwAdapter`); without them every GUI still works in offline
speaker-preview mode.

---

## Choose your path

The wiki is organized in two branches. Pick the one that matches what you are here to do.

### 🎧 I want to *use* stimgen — the User Guide

For experimenters who work primarily through the GUIs: building stimuli, assembling banks,
previewing and playing sounds, and calibrating a rig.

**Start here → [Getting Started](Getting-Started)**, then follow the
**[Tutorial: Your First Stimulus Session](Tutorial-Your-First-Stimulus-Session)** — a
complete walkthrough from an empty MATLAB session to a saved, playable stimulus bank.

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Requirements, installation, verifying the install |
| [Tutorial: Your First Stimulus Session](Tutorial-Your-First-Stimulus-Session) | Guided walkthrough of the whole toolbox |
| [Stimulus Types](Stimulus-Types) | Catalog of every built-in stimulus and its parameters |
| [Working with Variants](Working-with-Variants) | Turning one stimulus into a frequency × level grid |
| [The StimPlayer GUI](The-StimPlayer-GUI) | The stimulus-bank editor and player |
| [The Stimulus Inspector](The-Stimulus-Inspector) | Waveform, spectrum, spectrogram, and distortion analysis |
| [Spot-Checking a Stimulus](Spot-Checking-a-Stimulus) | Play one stimulus through the rig, record it, and compare what came back with what was asked for |
| [The Patch Editor](The-Patch-Editor) 🚧 | Drag-and-drop editor for composable stimuli (pre-release branch) |
| [Working with Sound Files](Working-with-Sound-Files) | Playing vocalizations, phonemes, and other recordings |
| [Calibrating Your Rig](Calibrating-Your-Rig) | Step-by-step speaker/microphone calibration: reference, background, tones, clicks, swept sine, equalizer, and the tests that verify them |
| [File Formats](File-Formats) | What `.esgc`, `.spl`, `.spatch`, and `.eprot` files are |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Common problems and their fixes |

### 🛠 I want to *extend or integrate* stimgen — the Developer Guide

For developers adding stimulus types or patch components, integrating stimgen with an
experiment framework, or working on the package itself.

**Start here → [Developer Guide](Developer-Guide)** for the architecture and the two
abstract seams that keep the package standalone.

| Page | What it covers |
| --- | --- |
| [Developer Guide](Developer-Guide) | Architecture, subsystems, and design rules |
| [The StimType Contract](The-StimType-Contract) | Base-class lifecycle, `propMeta`, GUI generation, display units |
| [Adding a New Stimulus Type](Adding-a-New-Stimulus-Type) | Recipe for a new stimulus class |
| [The Variant System](The-Variant-System) | Combination modes, selection modes, and the cache |
| [Patch Internals](Patch-Internals) 🚧 | The signal graph, property flattening, and writing components (pre-release branch) |
| [Calibration Internals](Calibration-Internals) | `Engine`, `StimCalibration`, the measurement chain behind every method, and the LUT schema |
| [Hardware Integration](Hardware-Integration) | `HardwareHost`, `HwAdapter`, and the RPvds circuit contract |
| [Serialization and Conventions](Serialization-and-Conventions) | Persistence, error identifiers, logging, and pitfalls |
| [Class Reference](Class-Reference) | Every class in the toolbox, each with its own page: diagram, members, contract, defaults |

Looking for one specific class rather than a subsystem? Go straight to
**[Class Reference](Class-Reference)** — it lists all of them, grouped and linked.

---

## Quick smoke test

```matlab
addpath('C:\src\stimgen')      % the repo ROOT — never the +stimgen folder itself

t = stimgen.Tone;
t.Frequency = 4000;
t.update_signal;
t.plot                          % a gated 4 kHz tone appears

stimgen.StimPlayer              % bank editor/player (offline = speaker preview)
stimgen.SpotCheck               % load/inspect a stimulus; Run needs an adapter
```

## Links

- [Repository](https://github.com/dstolz/stimgen)
- [Per-class reference docs in the repo](https://github.com/dstolz/stimgen/tree/main/documentation)
- License: GNU GPL v3.0

Daniel Stolzberg, PhD — daniel.stolzberg@gmail.com
