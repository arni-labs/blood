# Build targets

Pass a short name or an LLVM triple to `--target` on `blood build`, `blood run` or `blood profile`.
The compiler reads every target from `TARGET_PROFILES` in
[`compiler/codegen/target_profile.blood`](../compiler/codegen/target_profile.blood).

## Supported targets

| Short name | Canonical LLVM triple | Outputs (`--emit`) | Status |
| --- | --- | --- | --- |
| `macos-arm64` | `aarch64-apple-darwin` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Tested in CI (macOS 15.0 floor); release binary |
| `macos-x64` | `x86_64-apple-darwin` | `exe`, `cdylib`, `dylib`, `ir` | Cross-compile only (15.0 floor; no `staticlib`, no CI) |
| `linux-x64` | `x86_64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Tested in CI (Ubuntu 24.04); release binary |
| `linux-arm64` | `aarch64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Release CI (cross-built, QEMU-smoked) |
| *(triple only)* | `x86_64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (needs `musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| *(triple only)* | `aarch64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (needs `musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| `windows-x64` | `x86_64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental; tested in CI (`windows.yml`) |
| `windows-arm64` | `aarch64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental, cross-compile only (ABI checks only) |
| `wasm32-unknown` | `wasm32-unknown-unknown` | `exe`, `cdylib`, `ir` | Tested in CI (`ui-preview`); needs `wasm-ld` |
| `wasm32-wasi` | `wasm32-wasip1` | `exe`, `cdylib`, `ir` | Cross-compile (no syscalls linked); needs `wasm-ld` |
| `ios-arm64` | `arm64-apple-ios17.4` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `ios-sim-arm64` | `arm64-apple-ios17.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `maccatalyst-arm64` | `arm64-apple-ios17.4-macabi` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `tvos-arm64` | `arm64-apple-tvos17.4` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `tvos-sim-arm64` | `arm64-apple-tvos17.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `visionos-arm64` | `arm64-apple-xros1.1` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `visionos-sim-arm64` | `arm64-apple-xros1.1-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `watchos-arm64` | `arm64-apple-watchos26.0` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK; 26.0+ only) |
| `watchos-sim-arm64` | `arm64-apple-watchos10.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `uefi-arm64` | `aarch64-unknown-uefi` | `ir` | No operating system; run on QEMU and EC2 (see [UEFI](#uefi)) |
| `android-arm64` | `aarch64-unknown-linux-android28` | `exe`, `cdylib`, `dylib`, `ir` | Cross-compile (Android NDK API 28+, no `staticlib`) |

## Other accepted spellings

- **WebAssembly aliases:** `wasm32` maps to `wasm32-unknown-unknown`; `wasi` and `wasip1` map to `wasm32-wasip1`.
- **Linux triples:** Vendor tokens from `clang -dumpmachine`, `amd64`, and `arm64` are accepted.
- **Apple triples:** Omitted or newer versions normalize to the floor (macOS 15.0 / `darwin24`); lower `macos`/`macosx`, `darwin<N>` and Apple app versions are refused. Override macOS with `MACOSX_DEPLOYMENT_TARGET` ([defaults](blood-defaults.md#macos-version)). `arm64_32`, `arm64e` and 32-bit Apple targets are unsupported.
- **Android triples:** `android` defaults to API 28; `android<N>` is accepted for `N >= 28`. Set `ANDROID_NDK_HOME`, `ANDROID_HOME` or `BLOOD_CC` when linking.

## UEFI

`--target uefi-arm64 --emit ir` writes a program that UEFI firmware starts directly. There is no C
library and no kernel: [`compiler/llvm/runtime/uefi.blood`](../compiler/llvm/runtime/uefi.blood) supplies the
entry point, the allocator, the memory primitives and the text output the runtime asks for. Compile
every `.ll` file with `clang --target=aarch64-pc-windows-msvc -march=armv8.2-a+dotprod+lse+crc+crypto` and
link with `lld-link /subsystem:efi_application /entry:efi_main /nodefaultlib`.

- The program must `@export` `blood_efi_write(text: [u8])` and `blood_efi_exit(code: i32)`, and list
  `"blood_efi_*"` in `ffi.symbols`.
- An `extern service` may bind `blood_efi_image`, `blood_efi_system_table` and `blood_efi_state` (each
  `() -> u64`) and `blood_efi_heap(base: u64, len: u64)`, which lends the allocator memory. Until then
  allocations come from 1 MiB inside the image. Lend it once: freed blocks join their neighbours again, so
  memory freed in small pieces can serve a large request. `blood_efi_heap_live() -> u64` says how much is in use.
- The runtime runs on as many cores as the program starts. `blood_efi_thread_size() -> u64` bytes at a multiple of
  64, filled by `blood_efi_thread(at: u64)`, are a new core's thread block: point its `x18` there before it runs any
  Blood code, and have it call `blood_efi_heap` with memory of its own before it allocates. Each core then has its
  own heap and its own thread-local state. A value belongs to the core that made it: hand over bytes, not values.
- Set `BLOOD_CPU` to the CPU the program will run on (for example `neoverse-n1`). Without it the program
  uses no AES, SHA-2 or carry-less multiply instructions, because nothing here can ask for them at run time.
- `x18` is the runtime's thread pointer. Save it around a firmware call.
- Device registers and instructions are [`@asm` ops](guide/ffi.md#machine-instructions-asm).
- `std.sys` services that need an operating system are not available.

## Notes

- `staticlib` works only for arm64 Apple and Linux ELF (glibc/musl) targets.
- Linux glibc cross-builds: if Clang lacks a sysroot, set `BLOOD_CC` to a wrapper named `clang` or `<triple>-clang` (no `.sh` suffix) passing `--target=<triple> --sysroot=<dir>` (optional `-B<gcc-dir>`).
- Linux musl isolates `c_sources` via `-nostdlibinc -isystem` (`musl-dev`, native musl, or `BLOOD_MUSL_SYSROOT`); `--emit ir` is host-free.
- Apple app targets (iOS, Mac Catalyst, tvOS, visionOS, watchOS) emit only `staticlib` and `ir`.
- `dylib` (`--emit dylib`) is a hot-reload image paired with a native `--export-rt` host built by the same Blood version.
- WebAssembly links (`exe`, `cdylib`; not `ir`) need `wasm32` Clang and `wasm-ld`; on macOS, `brew install llvm lld` or set `BLOOD_CC`/`BLOOD_WASM_LD`.
- See [`guide/ffi.md`](guide/ffi.md) for C library, Apple SDK and WebAssembly details, and [`windows-bootstrap.md`](windows-bootstrap.md) for Windows builds.
