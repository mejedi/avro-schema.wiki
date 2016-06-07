## Overall Design

Data transformation like `flatten` is a 3-step process:
  1. *preprocessing* — MsgPack input converted to another format easily digestible by Lua code;
  2. *transformation* – performed by generated Lua code;
  3. *post processing* — the inverse of step #1.

Pre- and post processing is performed by a C code. Generated Lua code JIT-s well.

[![flatten-benchmark](https://gist.githack.com/anonymous/75d93b0649c2104deb4608ca5765b1f6/raw/39c30d8b7990ddde97318663882a6f008500c59d/g.svg)](https://gist.githack.com/anonymous/75d93b0649c2104deb4608ca5765b1f6/raw/39c30d8b7990ddde97318663882a6f008500c59d/g.svg)

Profiling reveals that pre- and post processing together are responsible for <30% execution time. Some 60% are spent executing JIT-ed Lua code. No garbage produced — no GC. Less than 1% was spent in the interpretor. For safety, the resulting MsgPack is returned as a Lua string. Remarkably, 10% are spent in `lj_str_new` converting raw memory buffer to a Lua string.