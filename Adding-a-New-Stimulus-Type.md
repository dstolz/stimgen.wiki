# Adding a New Stimulus Type

A new stimulus class with clean metadata appears in the StimPlayer's type dropdown, gets
a generated parameter panel, participates in variants, banks, and calibration — with **no
player-side changes**. This page is the recipe; the contract it applies is
[The StimType Contract](The-StimType-Contract).

## 1. Create the file — location matters

Add a **loose `.m` file** in `+stimgen/` (e.g. `+stimgen/Pulse.m`), *not* an `@Pulse/`
class folder. `stimgen.StimType.list()` discovers classes by globbing `*.m` in
`+stimgen/` and subtracting a hard-coded blacklist — class folders are never scanned, so
an `@Pulse/` folder would silently not appear in the dropdown. Names containing `Calib`
are filtered out of GUI lists.

## 2. Skeleton

```matlab
classdef Pulse < stimgen.StimType

    properties (SetObservable, AbortSet)
        Rate       (1,:) double {mustBePositive} = 10;   % vectorizable -> (1,:)
        PulseWidth (1,1) double {mustBePositive} = 0.001; % seconds (non-vectorizable -> (1,1))
    end

    properties (Constant)
        IsMultiObj      = false;       % ALL THREE constants are abstract in the base —
        CalibrationType = "click";     % omit one and the subclass stays abstract and
        Normalization   = "absmax";    % un-instantiable. "absmax" or "rms" in practice.
    end

    methods
        function obj = Pulse(varargin)
            % MUST be callable with no arguments (GUIs instantiate blind).
            % Defaults first, caller's pairs last, so a caller's value wins;
            % the superclass constructor attaches the property listeners.
            obj = obj@stimgen.StimType( ...
                'DisplayName', 'Pulse', ...
                'UserProperties', ["Rate","PulseWidth","SoundLevel","Duration"], ...
                varargin{:});
        end

        function update_signal(obj)
            if ~obj.variantCycleActive_               % the variant-cycle guard
                obj.call_update_signal_with_variant_cycle_();
                return
            end

            rate = obj.selected_value("Rate");        % NEVER obj.Rate (may be a vector)
            fs   = obj.Fs;                            % non-vectorizable: direct read OK
            n    = round(obj.selected_value("Duration") * fs);

            y = zeros(1, n);
            % ... synthesize into y ...

            obj.Signal = y;
            obj.apply_normalization;                  % fixed order:
            obj.apply_calibration;                    %   normalize -> calibrate -> gate
            obj.apply_gate;
        end
    end

    methods (Access = protected)
        function m = propMeta(obj)
            m.Rate = struct('label','Pulse Rate (Hz)', 'limits',[0.1 1000], ...
                'group','Waveform', 'order',10, ...
                'tooltip','Pulses per second. Vectorizable: a vector defines variants.');
            m.PulseWidth = struct('label','Pulse Width (ms)', 'format','%.2f ms', ...
                'limits',[0.01 100], 'scale',1000, 'group','Timing', 'order',20, ...
                'tooltip','Width of each pulse in ms.');
            m = stimgen.StimType.merge_prop_meta(m, propMeta@stimgen.StimType(obj));
        end
    end
end
```

## 3. The checklist

- [ ] **No-argument constructor.** `StimPlayer.add_stim` instantiates the class and
      immediately builds its panel and plot — a fresh object must be harmless (render
      silence rather than erroring if it has nothing to play yet; see `SoundFile`).
- [ ] **Variant guard + `selected_value`** in `update_signal`, as above.
- [ ] **Pipeline order** normalize → calibrate → gate — never reordered
      ([why](The-StimType-Contract#signal-update-lifecycle)).
- [ ] **Validate at assignment time** where possible (property validators, or checks in
      setters that throw `stimgen:Pulse:Reason` identifiers). Anything thrown inside
      `update_signal` is downgraded to a warning by the property listener
      ([details](Serialization-and-Conventions#errors)).
- [ ] **`propMeta` for every user property**, each with a one-line `tooltip`; time
      properties declare `'scale', 1000` and put the unit in the `label`
      ([display units](The-StimType-Contract#display-units)).
- [ ] **`UserProperties`** lists every property that must survive save/load — a property
      missing there silently fails to round-trip through `.spl` banks
      ([serialization](Serialization-and-Conventions)).
- [ ] **`CalibrationType`** matches how the stimulus should be calibrated: `"tone"`
      (single-frequency LUT lookup), `"click"` (keyed on duration), `"filter"` /
      `"swept_sine"` (broadband). A genuinely new mode needs coordinated edits in
      `Engine`, `apply_calibration`, and the constant —
      [Calibration Internals](Calibration-Internals#calibration-coupling).
- [ ] **User-facing errors** get a case in `StimPlayer.format_gui_error_message_` mapping
      the identifier to actionable guidance.
- [ ] **Docs**: add a row to the summary table and a section in
      `documentation/stimgen_StimTypes.md`, and update the wiki's
      [Stimulus Types](Stimulus-Types) page.

## 4. Verify in MATLAB

```matlab
clear classes                      % MATLAB caches old classdefs
p = stimgen.Pulse;  p.update_signal;  p.plot          % direct
p.Rate = [5 10 20]; p.get_variant_info                 % variants expand
s = p.toStruct;  q = stimgen.Pulse; q.fromStruct(s);   % round-trip
stimgen.StimPlayer                                     % appears in the dropdown;
                                                       % panel renders; add/edit/play
```

If the generated panel looks wrong, fix the class metadata — resist patching
`StimPlayer`.

## Special cases worth copying

- **Reading data instead of synthesizing** → study `SoundFile` (catalog pattern, derived
  `Duration` behind a listener guard, per-instance calibration/normalization overrides).
- **A stimulus that is a graph of parts** → that's [`Patch`](Patch-Internals)
  (pre-release, on the `feat/patch-composable-stimuli` branch); there, consider a new
  *component* instead of a new StimType.
- **Reinterpreting an inherited property** (like `Tone.WindowMethod` re-scoping
  `WindowDuration`) → per-mode `propMeta` override + `on_gui_changed` +
  `effective_window_duration_` seam
  ([GUI change hooks](The-StimType-Contract#gui-change-hooks)).
