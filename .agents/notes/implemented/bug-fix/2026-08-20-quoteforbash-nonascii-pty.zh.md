# Agent Note: 持久 bash 在 PTY 写入前转义非 ASCII

Status: implemented

[English](2026-08-20-quoteforbash-nonascii-pty.md) | 中文

## Problem

macOS 默认 shell 是 bash 3.2，其 readline 会损坏经 PTY 快速写入的非 ASCII（多字节 UTF-8）字节（node-pty issue #833）。`dsh-tool-bash-persistent` 用随机的开始/结束完成标记包裹每条命令，把整条包裹后的字符串一次写入 PTY，然后等待结束标记。当命令包含中文、emoji 或组合字符时，原始 UTF-8 字节可能在 bash 解析前被损坏；命令或标记随之乱码，结束标记不再打印，调用空转到 300 秒期限并报 `PERSISTENT_BASH_TIMEOUT`。超时是症状而非故障本身。`quoteForBash` 此前已转义 `\`、`'`、CR 和 LF，但把所有 >= 0x80 的字节原样送进了 PTY。

## Decision

`quoteForBash` 现在在传输边界序列化：在既有转义之后，它逐字节遍历命令的 UTF-8 字节，ASCII 字节原样通过，每个 >= 0x80 的字节在既有的 `$'…'` 引号内编码为 ANSI-C 的 `\xHH` 转义。因此跨过 PTY 的字符串是纯 ASCII，bash 3.2 在执行前把 `\xHH` 解码回原始字节。执行的命令逐字节不变，变化的只是传输编码。

## Alternatives considered

**调大 `timeoutMs`。** 被拒绝：只是更久地等待一个永不出现的标记，仍会丢失命令；缺陷是损坏而非缓慢。

**把非 ASCII 命令走一次性本地执行路径。** 被拒绝：把单一工具拆成两条传输路径，丢失持久 shell 的当前目录与环境，并回避而非修复每个持久 send 都要经过的边界缺陷。

**要求换用更新版本的 bash profile。** 被拒绝：平台默认就是 bash 3.2，harness 不应在默认环境下损坏命令；这只是把失败转嫁给每个保留系统默认 shell 的用户。

**对整个命令做 base64。** 被拒绝：`$'…'` 内的 `\xHH` 是原装 shell 即可解码的最小纯 ASCII 形式；base64 需要引入 shell 内解码器，并让命令在 `ps` 与 shell 历史中不可读。

## Consequences

中文、emoji、组合字符、引号与换行现在都能在 macOS bash 3.2 上完整穿过 PTY 写入；完成标记总会到达，工具返回真实输出而不是 300 秒超时。回归测试经 stub 后端捕获精确的 PTY 写入，断言其为纯 ASCII，且包含中文、emoji 与组合字符的 `\xHH` 编码，以及被转义的引号与换行。

代价是线长：每个非 ASCII 字节变为四个字符 `\xHH`，这只影响传输行，不影响执行的命令或捕获的输出。纯 ASCII 命令与之前逐字节相同。该修复是 `quoteForBash` 内的序列化边界改动，因此也覆盖嵌入命令的伪标记文本：该文本留在 `$'…'` 参数内，不可能与随机完成标记混淆。
