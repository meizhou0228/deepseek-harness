# Agent Note: Persistent bash escapes non-ASCII before the PTY write

Status: implemented

English | [中文](2026-08-20-quoteforbash-nonascii-pty.zh.md)

## Problem

On macOS the default shell is bash 3.2, whose readline corrupts non-ASCII (multi-byte UTF-8) bytes written quickly through a PTY (node-pty issue #833). `dsh-tool-bash-persistent` wraps every command with random start/end completion markers, sends the whole wrapped string in one PTY write, and then waits for the end marker. When a command contained Chinese, emoji, or combining marks, the raw UTF-8 bytes could be damaged before bash parsed them; the command or marker was garbled, the end marker never printed, and the call ran to the 300 s deadline and reported `PERSISTENT_BASH_TIMEOUT`. The timeout was the symptom, not the failure. `quoteForBash` already escaped `\`, `'`, CR, and LF, but it forwarded every byte >= 0x80 to the PTY unmodified.

## Decision

`quoteForBash` now serializes at the transport boundary: after the existing escapes, it walks the UTF-8 bytes of the command and passes ASCII bytes through unchanged while encoding every byte >= 0x80 as an ANSI-C `\xHH` escape inside the existing `$'…'` quoting. The string that crosses the PTY is therefore pure ASCII, and bash 3.2 decodes `\xHH` back to the original bytes before execution. The executed command is byte-identical; only the transport encoding changed.

## Alternatives considered

**Raise `timeoutMs`.** Rejected because it waits longer for a marker that never arrives and still loses the command; the defect is corruption, not slowness.

**Run non-ASCII commands through a one-shot local execution path.** Rejected because it splits one tool into two transports, drops the persistent shell's current directory and environment, and papers over the PTY defect instead of fixing it at the boundary every persistent send crosses.

**Require a newer bash profile.** Rejected because the platform default is bash 3.2 and the harness must not corrupt commands on defaults; this would only move the failure to every user who keeps the stock shell.

**Base64-encode the whole command.** Rejected because `\xHH` inside `$'…'` is the smallest pure-ASCII form the stock shell already decodes; base64 adds an in-shell decoder and makes the command opaque in `ps` and shell history.

## Consequences

CJK, emoji, combining marks, quotes, and newlines now survive the PTY write on macOS bash 3.2; the completion markers always arrive, so the tool returns real output instead of a 300 s timeout. A regression test captures the exact PTY write through the stub backend and asserts it is pure ASCII and contains the `\xHH` encodings for CJK, emoji, and a combining mark, plus escaped quotes and an escaped newline.

The cost is wire length: each non-ASCII byte becomes the four characters `\xHH`, which only affects the transport line, not the executed command or captured output. Pure-ASCII commands are byte-identical to before. The fix is a serializer-boundary change inside `quoteForBash`, so it also covers marker-like text embedded in a command: that text stays inside the `$'…'` argument and cannot be confused with the random completion markers.
