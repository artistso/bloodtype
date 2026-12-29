# Android Bionic portability receipt — 2026-12-28/29

Upstream: Anomaly Blood v0.0.24, MIT. Isolated artistso/bloodtype branches only; no main changes.

## Established

1. [Original full cross-link](https://github.com/artistso/Blood-DNA/actions/runs/52340201963) failed at the native linker after 6:54.42 on four missing exports: copy_file_range, getloadavg, memfd_create, dlinfo. The [sixteen independent NDK probes](https://github.com/artistso/Blood-DNA/actions/runs/52342355587) measured their API availability; API 28 lacks all four.
2. [Optional stdlib source](https://github.com/artistso/bloodtype/commit/523114b10f8e95c1fc9293c3bdc2e8f33ae83f7f) uses real optional dynamic libc lookup and the pre-existing streaming-copy/None semantics, not fabricated success or fake telemetry. The raw FsSys.copy_file_range entry is removed; use the typed public wrapper or Fs.copy_file.
   - [Five passing native tests and API 28 AArch64 PIE](https://github.com/artistso/bloodtype/actions/runs/52443107812).
   - [Artifact](https://github.com/artistso/bloodtype/actions/runs/52443107812/artifacts/18112317005) probe SHA-256 `47555cff0cb1c2087d4106433de290b52d2128a169f462b5ac4125b584f31ca0`. Neither getloadavg nor copy_file_range is a static dynamic-symbol import.
   - Test-only tightened non-POSIX assertion also [passed](https://github.com/artistso/bloodtype/actions/runs/52443292568).
3. [Native-backend source](https://github.com/artistso/bloodtype/commit/502d8667be1ac2c0f7a66bf3a992e948cf0c14f5) uses the existing live sigaction-layout probe to decline Bionic/unknown Linux before dlinfo lookup or library opening. Loader exports remain optional and all existing mapped-file, link-map base, direct symbol owner, and poison-state checks remain. The normal external Clang path remains available only if its own toolchain validation succeeds. The Linux x86-64 JIT only looks up the real memfd_create on a supported host; missing entry returns typed fallback, with no raw syscall or permission-policy changes.
   - [Seven passing native tests, combined ABI28 PIE](https://github.com/artistso/bloodtype/actions/runs/52443773856): runtime classifier, unavailable and real memfd, existing SysV relocation, unavailable and actual dlinfo, and existing transitive-wrapper rejection.
   - [Combined probe artifact](https://github.com/artistso/bloodtype/actions/runs/52443773856/artifacts/18111832811), SHA-256 `8d01fe969c5f255c1e4e4c5b1eb2dff706e4b926dcb9df1a8278ab15b5877fa8`. Calls the real wrapper entry paths; dynamic imports include dlsym, not any of the four unavailable functions. Local pinned-seed type checks and 36-shard emitted Android28 IR also succeeded.
4. [One bounded full compiler attempt](https://github.com/artistso/bloodtype/actions/runs/52444453758) with checksum-pinned Blood seed and r27d NDK **timed out at 8:00.21 (exit 124)**, peak RSS 8,800,460 KiB (8.39 GiB). It emitted no candidate and no fresh linker diagnostic. [Raw receipt](https://github.com/artistso/bloodtype/actions/runs/52444453758/artifacts/18112223584). Do not describe this as a completed self-cross-link.

5. [Single monitored retry](https://github.com/artistso/bloodtype/actions/runs/52445740658), exact preflight source `502d8667be1ac2c0f7a66bf3a992e948cf0c14f5` checked out directly (workflow-only commit `ba57555049507586e62baf5b5fa1750d2d5f2280`), no restored cache, 14-minute bound. **Succeeded** in 9:02.56, exit 0, peak RSS 8,970,072 KiB (8.55 GiB).
   - Full compiler ELF: **43,261,544 bytes** (41.26 MiB), AArch64 position-independent executable, Android interpreter `/system/bin/linker64`, no undefined dynamic imports of copy_file_range/getloadavg/memfd_create/dlinfo.
   - ELF SHA-256: `06e8af92305215997b258593bc3aaa1e49263d726cea8b0314e2b7b2346eea8c`.
   - [Validated link-only candidate and upstream licenses](https://github.com/artistso/bloodtype/actions/runs/52445740658/artifacts/18113856904): ZIP 23,646,776 bytes, SHA-256 `5e432163381572765e92ebcb83b87a12283dc498037f348e2d4b9f920d3353e8`.
   - [Monitor, full build log, status, ELF headers and dynamic imports](https://github.com/artistso/bloodtype/actions/runs/52445740658/artifacts/18114300999): ZIP SHA-256 `d4dc55a7abcb8559ea1bd6226925d6cf9544cd6f63fe849f52d08e5a1e65d07a`.
   - Samples showed database/CPU activity during the long pre-object phase: object count 0 initially, 1 at 04:06:50 UTC, still 1 through 04:12:20, then 279 at 04:12:50. The eight-minute attempt was too short; the successful retry did **not** require code changes, raw syscalls, unsafe memory-policy bypasses, or a paid runner.
   - CI verified ELF, not execution. Do not describe this as a device-running compiler or native self-hosting.

## Remaining gates

- Full compiler **cross-link** now established. No Android device execution, on-device version output or native compilation established.
- Do not repeat the successful cold build without a real change. Continue with a compatibility-aware host target and device runtime tests.
- Default host detection currently maps AArch64 Linux to GNU/Linux under the public Linux family tag. Need a **positive** Bionic host classification for default Android target (not unknown => Android), preserving non-Android targets.
- Verify device-compatible external compiler backend, stdlib/cache locations, process execution from Android nativeLibraryDir with normal app sandbox, and on-device `--version` then tiny source `check`. Avoid writable executable locations, secret-bearing pages, and any W^X relaxation.
- No upstream PR or issue posted; all changes retain upstream license and attribution.

