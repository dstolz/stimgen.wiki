# Calibrating Your Rig

Calibration measures the relationship between the voltage your hardware outputs and the
actual sound pressure level (SPL) produced at the speaker or earphone. Without it, there
is no reliable way to know what level a stimulus will be in dB SPL. The result of a
calibration session is an **`.esgc` file**; once attached to your stimuli, requested
levels are delivered accurately.

![CalibrationGui in offline mode: controls disabled on the left, empty plots on the right, "No adapter attached" status](images/CalibrationGui.png)

## What you need

**Hardware**

- A **measurement microphone** positioned where sound levels matter (at the animal's
  ear, or inside a sound delivery tube).
- A **calibrator** (pistonphone / sound level calibrator) producing a known SPL at a known
  frequency — most commonly 94 dB SPL at 1000 Hz — to measure microphone sensitivity.
- The **speaker or earphone** you will use experimentally, driven through the same
  amplifier chain as in experiments.

**Software**

- Lab hardware (TDT etc.): a host application protocol file (`.eprot`) with a
  calibration-capable hardware interface.
- Windows sound card: no protocol needed — use the programmatic workflow below.

---

## GUI walkthrough (recommended)

### 1. Open the GUI

```matlab
stimgen.calibration.CalibrationGui
```

All calibration buttons are disabled until hardware is connected — the status bar tells
you the next step.

### 2. Connect hardware

**File ▸ Initialize Runtime From Protocol…** and select your `.eprot` file. The GUI
connects the hardware interface and attaches a calibration adapter automatically. On
success the status bar reads *"Adapter attached. Ready for live calibration."* and the
buttons enable.

If the buttons stay disabled, the protocol doesn't meet the hardware requirements — see
[Troubleshooting](#troubleshooting) below.

### 3. Set parameters

| Field | Meaning | Typical value |
| --- | --- | --- |
| Reference Level | SPL your calibrator produces | 94 dB |
| Reference Frequency | Frequency your calibrator uses | 1000 Hz |
| Mic Sensitivity | Measured automatically in the next step | leave as-is |
| Normative Level | Target SPL the system is calibrated to reach | 80 dB |
| Excitation Voltage | Amplitude used during calibration sweeps | 1 V |

### 4. Measure reference

Place the calibrator on the microphone, turn it on, and click **Measure Reference**. The
software plays the reference tone, records the mic, and computes microphone sensitivity
(V/Pa). Then **remove the calibrator** and position the microphone at your experimental
measurement point.

### 5. Calibrate tones

Click **Calibrate Tones**. The dialog asks for a frequency vector (e.g.
`logspace(2, 4, 50)`; blank = default 50-point log sweep to Nyquist) and a repeat count
(1 by default; 3–5 in noisy environments). A transfer curve appears when the sweep
completes.

### 6. Optional extras

- **Calibrate Clicks** — sweep across click durations (needed for `ClickTrain` stimuli;
  durations entered in **ms**).
- **Calibrate Swept Sine** — fast broadband transfer-function measurement using a
  log-sine chirp (low crest factor, one-shot full-spectrum coverage).
- **Design Filter** — designs the equalization FIR from the tone data. Required for
  `Filtered`-mode calibration of [sound files](Working-with-Sound-Files) and broadband
  patches; requires tone calibration first.

All methods can be combined in the same `.esgc` file; the GUI overlays the available
curves.

### 7. Save

**File ▸ Save .esgc**. Use a name that identifies the rig and date, e.g.
`Rig3_earphone_2026-08-10.esgc`.

---

## Using the calibration

**In the GUIs:** in the [StimPlayer](The-StimPlayer-GUI), **File ▸ Calibration** attaches
the `.esgc`; enable **Apply Calibration** per stimulus.

**In code:**

```matlab
cal = stimgen.StimCalibration();
cal.load_calibration('Rig3_earphone_2026-08-10.esgc');

tone = stimgen.Tone;
tone.Frequency = 4000;  tone.SoundLevel = 70;
tone.Calibration = cal;  tone.ApplyCalibration = true;
tone.update_signal;                 % waveform now scaled to the calibrated voltage
```

Different stimulus types use the calibration data differently — tones look up their
frequency, clicks their duration, broadband stimuli the filter/swept-sine data. That is
automatic; you just attach the calibration.

---

## Programmatic workflow (scripting / sound card)

Use this to script calibration or to use a Windows sound card (which the GUI menu does
not currently drive).

```matlab
% 1. Adapter — Windows sound card:
adapter = stimgen.calibration.WindowsSoundCardAdapter( ...
    SampleRate=48000, Device="", InputChannel=1);
% ...or from a host application: adapter = host.calibrationAdapter();

% 2. Engine:
eng = stimgen.calibration.Engine(adapter);
eng.set_configuration(ReferenceLevel=94, ReferenceFrequency=1000, ...
    NormativeValue=80, ExcitationVoltage=1, ShowLivePlots=true);

% 3. Reference (calibrator on the mic):
eng.calibrate_reference();          % updates MicSensitivity; remove calibrator after

% 4. Measurements:
eng.calibrate_tones();                            % default 50-point log sweep
eng.calibrate_tones(logspace(log10(500), log10(20000), 40), 3);  % custom, 3 averages
eng.calibrate_clicks([0.05 0.1 0.2 0.5 1]./1000, 3);             % durations in seconds
eng.calibrate_swept_sine(1, [], 4);               % 1 s chirp, 4 averages
eng.design_filter();                              % equalization FIR (needs tone data)

% 5. Save / use:
eng.save('Rig3_earphone_2026-08-10.esgc');
V = eng.compute_adjusted_voltage("tone", 4000, 70);   % volts for 4 kHz @ 70 dB SPL
```

---

## Troubleshooting

- **Calibration buttons stay disabled** — no adapter is attached. The protocol must load,
  connect, and expose the required buffer/trigger/readback parameters with a valid sample
  rate; see [Hardware Integration](Hardware-Integration#calibration-adapter-requirements)
  for the exact contract. Offline you can still **File ▸ Load .esgc** to inspect a saved
  calibration.
- **Clipping warnings during sweeps** — reduce Excitation Voltage.
- **Noisy/irreproducible measurements** — raise the repeat count, lengthen the swept-sine
  chirp (2 s), and check mic placement.
- **THD > 3 % during swept sine** — lower excitation voltage, or raise the start
  frequency if the driver distorts at low frequencies.
- **`Filtered` calibration errors on sound files** — the `.esgc` has no designed filter;
  run **Design Filter** or use `Direct` mode.

More background: the repo docs cover the
[swept-sine method in depth](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_SweptSineCalibration.md)
and the [engine internals](Calibration-Internals).
