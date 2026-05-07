# Build

The gateway is built with the native NonStop TAL compiler and bound
with `eld`.  See `build/build.tacl` for the canonical build sequence.

```
TACL> RUN BUILD/BUILD.TACL
```

The build produces three object files: `NUNTMGR`, `NUNTSRV` and
`NUNTLNK`.  All three link against the common runtime in
`src/common/*.tal`.

The TAL sources rely on a few standard EXTDECS:

* `EXTDECS0` — file system, time, process control
* `EXTDECS1` — TMF
* `EXTDECS2` — Pathway requester / replier glue
* `CEXTDECS` — selected C-runtime helpers (memcpy, snprintf)
