# 📋 `stimgen.LogSink` Class Reference

The abstract contract that lets a host application take delivery of every message stimgen logs —
[+stimgen/LogSink.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/LogSink.m).

This page is the class card. For logging in context read
[Serialization and Conventions](Serialization-and-Conventions).

`stimgen` ships a self-contained logger so it can run standalone, but a host that already has one
ends up with **two log files describing one session**. A host supplies a concrete subclass, installs
it with `stimgen.util.logSink`, and from then on stimgen forwards instead of writing its own file.
Installing nothing leaves the built-in logger in charge, which is the standalone case.

This is the **third abstract seam**, alongside
[`stimgen.HardwareHost`](stimgen.HardwareHost-Class-Reference) and
[`stimgen.calibration.HwAdapter`](stimgen.calibration.HwAdapter-Class-Reference): stimgen owns the
abstract class, the host owns the implementation.

## Class diagram

```mermaid
classDiagram
    direction TB
    class LogSink {
        <<abstract>>
        +emit(level, red, msg, args)*
        +isEnabled(level)
    }
    class FcnLogSink {
        +Fcn
        +GateFcn
        +emit(level, red, msg, args)
        +isEnabled(level)
    }
    class HostLogBridge {
        <<host application>>
    }
    class vprintf {
        <<function>>
        stimgen.util.vprintf(level, red, msg, ...)
    }
    class logSink {
        <<function>>
        stimgen.util.logSink(sink)
    }

    LogSink <|-- FcnLogSink
    LogSink <|-- HostLogBridge
    vprintf ..> LogSink : forwards when installed
    logSink ..> LogSink : installs
```

## Inheritance

```matlab
classdef (Abstract) LogSink < handle
```

## What a subclass must define

```matlab
emit(obj, level, red, msg, args)
```

Called **only after the gate has passed**.

| Parameter | Contract |
|---|---|
| `level` | Numeric verbosity **as the call site passed it**: `-1` log only (record it, do not print), `0` critical, `1` info, `2` debug, `3` verbose, `4` trace. **Not clamped and not translated** — a host that wants its own scale maps it here |
| `red` | Logical scalar. A **flag** meaning *this is bad news*, never a stream number. stimgen normalizes any nonzero value to `true` |
| `msg` | The **raw** message: char row, string scalar, an `MException`, or a struct carrying `.message`. Never pre-formatted, never expanded |
| `args` | `1×N` cell of format values, `{}` when there are none |

### The three MUSTs

> ⚠️ **The implementation MUST NOT throw.** stimgen logs from inside `catch` blocks, and an exception
> raised while reporting an exception destroys the report. A sink that throws anyway is caught: the
> message falls back to the built-in logger, and a note goes to stderr **once**.

> ⚠️ **The implementation MUST treat an empty `args` as literal text.** With values, `msg` is a
> printf format string; with none, it *is* the message — so a runtime-built string such as
> `ME.message` or `'C:\new\data.mat'` survives instead of being mangled by `%` and `\n`.

> ⚠️ **The implementation MUST treat `level < 0` as log-only**, and SHOULD attribute the record to
> the **stimgen call site** rather than to its own adapter. It SHOULD also return promptly:
> `StimPlayer.update_buffer` logs at level 4 from the buffer-write path.

### Why the exception object is forwarded rather than its text

Passing the `MException` itself is what lets a host render the identifier, the stack and any nested
causes **its own way**. A sink that only ever received `ME.message` could not.

## The one optional hook

```matlab
function tf = isEnabled(~, level)
    tf = stimgen.util.verbosityGate(level);
end
```

**Concrete, with a safe default** — it defers to stimgen's own gate, which reads the `GVerbosity`
global. Override it when the host decides verbosity somewhere else: a preference, a per-rig setting,
a property.

> 🔑 **Overriding it is how a host keeps *one* reader of the verbosity setting across both code
> bases** instead of two that can disagree.

And it is concrete for the same reason `HardwareHost.sampleRate` is: **a new method added as abstract
would make every host's subclass unconstructable.**

## Verbosity levels

| Level | Meaning |
|---|---|
| `-1` | Log only — record it, do not print |
| `0` | Critical |
| `1` | Info |
| `2` | Debug |
| `3` | Verbose |
| `4` | Trace |

## Installing a sink

```matlab
s = stimgen.util.logSink()          % the current sink, [] when none is installed
    stimgen.util.logSink(sinkObj)   % install a host sink
    stimgen.util.logSink([])        % uninstall, back to the built-in logger
```

Once a sink is installed **stimgen writes nothing of its own** — one log per session instead of two.

Without one, `stimgen.util.vprintf` prints to the command window and appends to a daily log under
`fullfile(tempdir, 'stimgen_error_logs')`.

## Usage

```matlab
% Host application supplies the concrete implementation
stimgen.util.logSink(myapp.LogBridge());

% Or wrap a plain function
stimgen.util.logSink(stimgen.FcnLogSink(@(lvl,red,msg,args) disp(msg)));

% Back to the built-in logger
stimgen.util.logSink([]);
```

Writing one:

```matlab
classdef LogBridge < stimgen.LogSink
    properties
        Logger
    end
    methods
        function emit(obj, level, red, msg, args)
            try
                if isa(msg, 'MException')
                    obj.Logger.exception(level, msg);       % identifier + stack + causes
                elseif isempty(args)
                    obj.Logger.write(level, red, msg);      % literal text
                else
                    obj.Logger.write(level, red, sprintf(msg, args{:}));
                end
            catch
                % never throw
            end
        end

        function tf = isEnabled(obj, level)
            tf = obj.Logger.level >= level;                 % one reader, not two
        end
    end
end
```

## See also

- [stimgen.FcnLogSink](stimgen.FcnLogSink-Class-Reference) — the function-handle wrapper, for scripts and tests
- [Serialization and Conventions](Serialization-and-Conventions) — logging, error identifiers, persistence
- [stimgen.HardwareHost](stimgen.HardwareHost-Class-Reference), [stimgen.calibration.HwAdapter](stimgen.calibration.HwAdapter-Class-Reference) — the other two seams
- Repo docs: [stimgen_logging.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_logging.md)
- [Class Reference](Class-Reference)
