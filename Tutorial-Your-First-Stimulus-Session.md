# Tutorial: Your First Stimulus Session

This walkthrough takes you from an empty MATLAB session to a saved, playable stimulus bank
containing a tone series and a noise burst — entirely through the GUIs. Allow 20–30
minutes. No hardware is needed; everything previews through the computer speakers.

**Prerequisite:** stimgen installed and verified — see [Getting Started](Getting-Started).

---

## Step 1 — Open the StimPlayer

```matlab
stimgen.StimPlayer
```

A window opens with three areas:

![StimPlayer window: waveform plot at top, stimulus bank list on the left, parameter editor on the right](images/StimPlayer.png)

- **Top** — the signal plot for the currently selected bank entry
- **Bottom left** — the *stimulus bank*: the list of stimuli you are assembling
- **Right** — the *parameter editor* for the selected entry (rebuilt per stimulus type)

Because we opened it without hardware, the player is in offline mode: the **Play**
button previews through your speakers, and **Run** would fall back to preview as well.

## Step 2 — Add a tone

1. In the bank panel, find the stimulus-type dropdown and select **Tone**.
2. Click **Add Stim**. A new entry appears in the bank list as `Tone_1  [Tone]` and is
   selected, and the parameter editor fills with the tone's properties, grouped into
   sections: *Waveform*, *Level*, *Timing*, and *Variant*.
3. In the *Waveform* section, set **Frequency** to `2000`.
4. In the *Timing* section, set **Duration** to `200`. Note the label — the GUI works in
   **milliseconds**, so this is a 200 ms tone.
5. Click **Play** (button or toolbar) to hear it.

> [!TIP]
> Hover over any label or field: every parameter has a tooltip explaining what it does.

## Step 3 — Turn the tone into a frequency series (variants)

Numeric fields in the editor accept *expressions and vectors*, not just single numbers.

1. In the **Frequency** field, type:

   ```
   [1000 2000 4000 8000]
   ```

   (You can equally type `1000*2.^(0:3)` — the text is evaluated as a MATLAB expression.)

2. The tone now has **four variants** — one per frequency. The *Variant* section of the
   editor controls how they are traversed:
   - **Variant Selection Mode** — `Serial` steps through them in order;
     `ShuffleUniform`/`ShuffleLeastUsed` randomize.
   - **Variant Combination Mode** — how *multiple* vectorized properties combine
     (Cartesian product vs. paired), see below.

3. Use the **`<` / `>` buttons in the bank panel** (the `Combo: n / m` label between them
   shows where you are) — or the left/right arrow keys — to step through the variants and
   watch the waveform change.

Now cross frequency with level: set **Sound Level** to `[50 60 70]`. With the default
`Cartesian` combination mode you now have a 4 × 3 = 12-condition grid. See
[Working with Variants](Working-with-Variants) for the full story.

## Step 4 — Add a noise stimulus

1. Select **Noise** in the type dropdown and click **Add Stim** — `Noise_1` appears.
2. Set **High Pass** to `4000` and **Low Pass** to `16000` (a 4–16 kHz band).
3. Set **Duration** to `300` ms and preview it.

Notice the editor panel rebuilt itself for the new type — the panel is generated from
each stimulus class's own metadata, so every type edits the same way.

## Step 5 — Inspect a stimulus closely

With `Noise_1` selected, click **Inspect Stimulus** in the toolbar (or
**Tools ▸ Inspect Stimulus**, `Ctrl+I`).

The [Stimulus Inspector](The-Stimulus-Inspector) opens: a read-only window with tabs for
the **Waveform** (with its envelope in dB — the best way to check your onset/offset ramp),
the **Spectrum** (verify the noise band is where you set it), a **Spectrogram**, and a
**Distortion** analysis, plus a table of measured signal metrics (RMS, crest factor, THD…).

Leave it open — it follows the player: selecting another bank entry or editing a parameter
refreshes it automatically.

## Step 6 — Compose a stimulus with the Patch Editor (pre-release)

> [!IMPORTANT]
> This step requires the **Patch** feature, which is still on the
> `feat/patch-composable-stimuli` branch and not yet on `main`. If **Patch** does not
> appear in your type dropdown, skip to Step 7 — the rest of the tutorial does not
> depend on it.

The fixed classes cover the standard recipes. For *combinations* — a modulator driving a
carrier, a pulse train gating noise, several sources mixed — use a **Patch**.

1. Select **Patch** in the type dropdown and click **Add Stim**.
2. In the parameter panel, click **Edit Graph…**. The [Patch Editor](The-Patch-Editor)
   opens, showing a component palette (left), the signal graph canvas (center), an
   inspector (right), and preview/output plots (bottom).
3. From the **Preset** dropdown at the bottom, choose **PulsedTone**. The canvas now shows
   a `PulseTrain` node wired into the `Amplitude` input of an oscillator node, which feeds
   the **OUT** terminal.
4. Click the `PulseTrain` node — the inspector shows its parameters. Change **Rate** to
   `10` (10 pulses per second). The output plot updates live; click **Play** under it to
   listen.
5. Try rewiring: drag from a node's output port (right side) to another node's input port
   (left side) to create a connection; drag a node's output port onto **OUT** to make that
   node the stimulus output. Select a wire and press `Delete` to remove it.
6. Click **Close**. Back in the StimPlayer, the patch's parameters now appear in the
   editor panel as `<Node>_<Parameter>` fields (e.g. `Osc1_Frequency`) — they behave like
   any other stimulus parameter, including accepting vectors for variants.

## Step 7 — Set up the session schedule

In the bank panel:

- **Reps** — how many times the selected bank *entry* is presented in a run (its variants
  are stepped within those presentations, they do not multiply them). Set each entry to
  `10`.
- **ISI (ms)** — the inter-stimulus interval, shared across the bank. Enter a range like
  `800 1200` for a random 0.8–1.2 s interval.
- **Order** — `Serial` plays bank entries in order; `Shuffle` randomizes across entries.

Two scheduling layers are at work: the *player* picks which bank entry is next, and each
entry steps its own variants using its Variant settings from Step 3.

**Run** plays that whole schedule; offline it previews through the speakers. (**Play All**
is something narrower: it steps through the *selected* entry's variant combinations once,
which is handy for auditioning a grid.) With hardware attached, **Run** drives the
hardware playback circuit instead — see
[The StimPlayer GUI](The-StimPlayer-GUI#hardware-playback).

## Step 8 — Save the bank

**File ▸ Save Bank** (or the toolbar button) writes a `.spl` file containing every
stimulus definition, its name and reps, the ISI, and the play order.

Load it back anytime with **File ▸ Load Bank**. One caveat: a loaded bank restores each
item's own embedded calibration, but not a player-level one — reattach that from
**Calibration ▸ Load Calibration** (see Step 9).

## Step 9 — Where calibration fits (optional)

So far all levels are relative — `SoundLevel = 60` only means "60 dB SPL" once the system
knows what voltage produces what SPL on *your* speaker. That mapping is measured once per
rig with the [Calibration GUI](Calibrating-Your-Rig) and saved as an `.esgc` file:

```matlab
stimgen.calibration.CalibrationGui
```

Offline (no hardware) you can still open the GUI and **File ▸ Load .esgc** to inspect an
existing calibration. Once you have an `.esgc` file, attach it in the StimPlayer via
**Calibration ▸ Load Calibration** (`Ctrl+C`) and enable **Apply Calibration** in a
stimulus's *Level* section; requested dB SPL levels are then delivered accurately. The
status bar's calibration label tells you at a glance whether the levels you hear are the
calibrated ones — green when they are, amber when a speaker preview is normalizing them
away, red when no calibration is loaded.

## Where to go next

- [Stimulus Types](Stimulus-Types) — what every built-in stimulus does and its parameters
- [Working with Variants](Working-with-Variants) — parameter grids, combination and
  selection modes
- [The Patch Editor](The-Patch-Editor) — the full editor reference, presets, and
  connection modes (pre-release, on the `feat/patch-composable-stimuli` branch)
- [Working with Sound Files](Working-with-Sound-Files) — presenting vocalizations and
  other recordings
- [Calibrating Your Rig](Calibrating-Your-Rig) — the full calibration walkthrough
