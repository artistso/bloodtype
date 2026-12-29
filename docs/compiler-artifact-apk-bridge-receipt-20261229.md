# Compiler artifact APK bridge receipt — 2026-12-29 UTC

**A link-only full Blood compiler candidate is packaged into an isolated Android preview. It has not been executed on Android.**

- Full compiler source pin (Blood v0.0.24 fork): `502d8667be1ac2c0f7a66bf3a992e948cf0c14f5`.
- [Verified full compiler cross-link](https://github.com/artistso/bloodtype/actions/runs/52445740658), exact [candidate archive](https://github.com/artistso/bloodtype/actions/runs/52445740658/artifacts/18113856904): ZIP SHA-256 `5e432163381572765e92ebcb83b87a12283dc498037f348e2d4b9f920d3353e8`; compiler SHA-256 `06e8af92305215997b258593bc3aaa1e49263d726cea8b0314e2b7b2346eea8c`.
- [Read-only artifact access test](https://github.com/artistso/bloodtype/actions/runs/52447397036) confirmed this repository's ephemeral GitHub Actions token with `actions: read` retrieves the exact archive without a new user secret, release or compiler rebuild. Anonymous REST archive retrieval returned HTTP 401. Exact platform shared-library dependencies: libm.so, libdl.so, libc.so; ELF interpreter /system/bin/linker64.
- Exact Plasma source: [85ab40b9c9c2a6c0a98d16dfb60490704fd5db54](https://github.com/artistso/Plasma-browser/commit/85ab40b9c9c2a6c0a98d16dfb60490704fd5db54).
- APK bridge workflow: `d4aeb6fe2756de9e851ea9cb5d3f84c1ef3a1b97`.
- **[Passing final CI](https://github.com/artistso/bloodtype/actions/runs/52448480519)** verified pinned exact-source checkout; staging tests; compiler ELF and all three upstream notices unchanged in final APK; nine JVM compiler tests with actual staged ELF and host subprocess fixtures; existing DNA hello and native inference library; 14 local model import tests; isolated preview variant; prior reading-flow checks; matched app/instrumentation signature and compiled tests.
- [Installable preview ZIP](https://github.com/artistso/bloodtype/actions/runs/52448480519/artifacts/18114526680), 51,589,104 bytes, ZIP SHA-256 `0f9c1ddab89b9c546fd65e589b6f895cd856d073fe53c77f285b0e06b6da60dd`. Contains `app-preview.apk`, SHA-256 `f9a17b60b0b02536d92ed4a7c527a35b8d98dcbd361ea1d5a3f81ac91295b917`.
- [Matched instrumentation APK pair](https://github.com/artistso/bloodtype/actions/runs/52448480519/artifacts/18113623105), receipt explicitly `execution=NOT_RUN`.
- Package `com.plasmabrowser.app.preview069`, launcher label **Plasma IV Preview 0.6.9**, AndroidX provider authority `com.plasmabrowser.app.preview069.androidx-startup`; compiled manifest shows no shared UID, no BROWSABLE handler, backup off, native extraction enabled. It is distinct from the ordinary app and prior preview068. Never uninstall or overwrite existing user data for this experiment.

## Device acceptance (no ADB)

1. On an authorized ARM64 Android 29+ test tablet, install the APK from the preview ZIP. It is a debug-signed side-by-side QA app; do not uninstall another variant if installation fails.
2. Open **Plasma IV Preview 0.6.9**. With no sensitive browsing data in this experimental profile, tap Tools → Forge → Run compiler version proof.
3. The fixed installed binary is verified by exact digest and ELF layout before `--version` only. The process runs with sanitized environment, private temporary working directory, bounded output and timeout. No user-chosen executable or arguments.
4. Success screen must explicitly say `PASS compiler version proof`, `Exit 0`, a clean `blood 0.0.24` version line, and actual elapsed process time. A failure or timeout is data; take a screenshot rather than bypassing Android execution protections.

Neither installed execution, native compiler `check/build`, self-hosting, nor production readiness is yet established. No model weights are in the APK. Anomaly/Blood, Context.dev/Blood Browser and other upstream MIT notices preserved.
