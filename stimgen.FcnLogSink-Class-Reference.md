# 📋 `stimgen.FcnLogSink` Class Reference

A `LogSink` that forwards to a plain function handle —
[+stimgen/FcnLogSink.m](https://github.com/dstolz/stimgen/blob/main/%2Bstimgen/FcnLogSink.m).

This page is the class card. For the contract it implements read
[stimgen.LogSink](stimgen.LogSink-Class-Reference).

The logging contract is a **class** so it can grow new methods with safe defaults. That is the right
shape for a host application, but it is heavy for a script, a test, or a quick *"show me what stimgen
is saying"* session. This wrapper gives those the one-liner **without weakening the contract**.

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
    LogSink <|-- FcnLogSink
```

## Inheritance

```matlab
classdef FcnLogSink < stimgen.LogSink
```

## Properties

| Property | Type / default | Role |
|---|---|---|
| `Fcn` | `function_handle` = `@(level,red,msg,args) []` | Called as `Fcn(level, red, msg, args)` — the same four arguments `LogSink.emit` receives |
| `GateFcn` | `[]` | Optional handle called as `GateFcn(level) -> logical`. **Empty leaves the inherited `GVerbosity` gate in charge** |

## Methods

| Method | Behaviour |
|---|---|
| `FcnLogSink(fcn)` | Construct with a forwarding function |
| `FcnLogSink(fcn, gateFcn)` | …and a custom verbosity gate |
| `emit(level, red, msg, args)` | `obj.Fcn(level, red, msg, args)` |
| `isEnabled(level)` | `GateFcn(level)` when one is set, otherwise `isEnabled@stimgen.LogSink` |

## The contract still applies

`FcnLogSink` is a convenience, **not an exemption**. The function handed to it inherits every MUST
from [`LogSink.emit`](stimgen.LogSink-Class-Reference#what-a-subclass-must-define):

- **It must not throw.** stimgen logs from inside `catch` blocks. A sink that throws is caught and
  the message falls back to the built-in logger, but the reporting path has still been damaged.
- **It must treat an empty `args` as literal text.** `msg` is a printf format string *only* when
  values accompany it; with none, `sprintf(msg)` would mangle a Windows path or an `ME.message`
  containing `%`.
- **`msg` may be an `MException`** or a struct carrying `.message`, not only a string.

A safe minimal handler:

```matlab
sink = stimgen.FcnLogSink(@(lvl, red, msg, args) local_write(lvl, red, msg, args));

function local_write(lvl, red, msg, args)
    try
        if isa(msg, 'MException')
            txt = msg.message;
        elseif isempty(args)
            txt = char(msg);                    % literal — do NOT sprintf
        else
            txt = sprintf(msg, args{:});
        end
        fprintf('[%d]%s %s\n', lvl, repmat(' !', 1, red), txt);
    catch
        % never throw
    end
end
```

## Usage

```matlab
% Capture the last message into the base workspace
stimgen.util.logSink(stimgen.FcnLogSink(@(l,r,m,a) ...
    assignin('base', 'lastLogMessage', m)));

% Everything to the command window, with a custom gate
sink = stimgen.FcnLogSink(@(l,r,m,a) disp(m), @(l) l <= 2);
stimgen.util.logSink(sink);

% Collect messages during a test
log = strings(0);
stimgen.util.logSink(stimgen.FcnLogSink(@(l,r,m,a) evalin('base', ...
    sprintf('log(end+1) = "%s";', string(m)))));

% Back to the built-in logger
stimgen.util.logSink([]);
```

## See also

- [stimgen.LogSink](stimgen.LogSink-Class-Reference) — the contract, and what a host implements instead
- [Serialization and Conventions](Serialization-and-Conventions) — logging in context
- Repo docs: [stimgen_logging.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_logging.md)
- [Class Reference](Class-Reference)
