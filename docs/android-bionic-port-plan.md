# Artistso Android/Bionic compiler port work — 2026-12-28

## Scope

Isolated bloodtype fork branch based on upstream Blood v0.0.24 commit
`41b020de0f8213cccfbd1d538d937ca0eb4b9c1a`.
This is a seed-compatible, diagnostic-first step, not a runnable Android compiler.
No libc function, dynamic loader identity check or executable-memory policy is
stubbed or weakened.

The [full upstream compiler cold cross-link](https://github.com/artistso/Blood-DNA/actions/runs/52340201963)
for Android API 28 ran for 6:54.42 before failing at native link on four symbols.
The [NDK r27d audit](https://github.com/artistso/Blood-DNA/actions/runs/52342355587)
measured libc/libdl exports and independently cross-linked 16 C probes. Six
links succeeded, ten failed specifically on their expected unavailable symbol.
No generated executable was run.

| Symbol | First tested public Bionic API | Actual finding |
|---|---:|---|
| getloadavg | 29 | Missing at API28 |
| memfd_create | 30 | Missing at 28/29 |
| copy_file_range | 34 | Missing at 28/29/30 |
| dlinfo | Not public NDK | Missing at 28/29/30/34 from both libc/libdl |

See [Bionic API history](https://android.googlesource.com/platform/bionic/+/HEAD/docs/status.md)
and [public libdl map](https://android.googlesource.com/platform/bionic/+/refs/heads/main/libdl/libdl.map.txt).
The table is not a comprehensive ABI catalogue.

## Canonical target correction

The current parser accepts `android<N>` for numeric API >=28, but validates
the number only and then selects a single `LlvmTarget.Aarch64Android` plus
`ParsedEnv.Android`. `ParsedTarget.triple()` projects the same machine profile
for every accepted spelling, whose canonical triple is
`aarch64-unknown-linux-android28`. This is deliberately asserted by the existing
upstream target-profile and driver tests. Passing `--target
aarch64-linux-android34` **does not raise the link API** on this release.
The proposed diagnostics state that rather than suggesting a command that
retains API 28.

## First implementation

`TargetProfile.bionic_api_floor()` and `TargetProfile.bionic_abi_blocker()`
provide a typed, target-specific fact model (`RequiresApi` or `NotPublic`)
derived only for Android. A missing result means unclassified, not guaranteed
availability. In the actual linker failure hint route, exact LLD
undefined-symbol lines are matched against these facts only after first checking
NDK prerequisite failures. Non-Android targets and unrelated link diagnostics
are unchanged. The linker remains authoritative: no user-provided symbol is
preemptively rejected or supplied by a fabricated stub.

The focused test in `compiler/drive_core/toolchain/link_toolchain_tests.blood`
checks the API34 spelling's actual canonical API28, all four blockers,
case-sensitive exact symbol names, de-duplication, Linux GNU/musl and Darwin
no-op behavior, unknown symbols and false-positive note/warning input, and
missing-NDK hint precedence. CI uses the pinned upstream 0.0.24 seed and a
staged source closure, without rebuilding or running an Android compiler.

## Next capability/port stage (not implemented here)

- Existing `target_linux`, `target_os`, and `target_os_enum` all share the
  Linux tag for Android. `TargetProfile.os` and Bionic errno profile distinguish
  Android internally, but ordinary Blood source cannot yet compile-time prune
  the needed distinct libc branches. Introduce a focused capability intrinsic
  or explicit Android/Bionic target-mask facet; preserve the existing Linux
  family tag for Linux-common behavior. Test old seed host compatibility before
  using the new intrinsic: a host stage0-built compiler must understand it before
  stage1 Android-targeted source can use it. Exercise front-end intrinsic schema,
  BIR serialization/cache, interpreter, target pruning/reachability and
  LLVM/native emit paths. Do not change public OS enums casually.
- If the API suffix should select a real higher deployment floor, preserve it
  through parsed target, canonical triple, artifacts/cache identity, linker/sysroot
  selection and tests as a separate deliberate change. Merely accepting
  `android34` is insufficient.
- For copy-file-range, invoke the existing real streaming fallback when the
  target API does not provide the acceleration. For load average, use the
  existing unavailable/None contract below API 29. Do not fake valid numbers
  or swallow actual I/O errors.
- The Linux x86-64 JIT arena is not an Android AArch64 backend; prune its
  reachability at compile time, not via a dummy memfd implementation or
  relaxed executable-storage protections.
- The in-process GNU/Linux libLLVM loader uses `dlinfo(RTLD_DI_LINKMAP)` to
  verify the handle's own module identity against symbol origin. Android lacks
  this public API. Implement a separate, tested Bionic loader identity contract,
  or explicitly decline in-process LLVM on Android and use a trusted,
  device-compatible external compiler backend only where available.
- Before another full compiler cross-link, prove the targeted feature pruning
  with minimal programs, then validate Android host target selection, compatible
  standard-library store, file/cache permissions, and real device smoke checks.

This branch is a proposal for Steven/Atlas review, not an upstream submission.
