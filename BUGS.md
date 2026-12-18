# Resiris bug log

A chronological record of defects in this repository, plus defects in shared
source files that were first observed in the device build. Entries are in
English, as in the rest of the project. When something breaks, add a row and a
short section explaining how it arose.

## Scope

This checkout builds the `resiris` CLI and the `libresiris` static library for a
desktop host. The ESP32 firmware embeds a copy of the same tokenizer, error
types and modules under `lib/Resiris/`, with the runtime glue in
`lib/GalenaRuntime`. A defect in a shared source file is therefore present in
both trees even if it was first seen on hardware.

## Shared-source check, 2026-12-17 (updated 2026-12-18)

| Issue | Present here? | Evidence |
|---|---|---|
| Token vector grows without a capacity hint → `std::bad_alloc` on constrained targets | **FIXED** | `src/tokenizer.cpp` now reserves capacity up front (`source.size() / 4 + 16`). The same defect was confirmed on the ESP32 device build before the fix. |
| `exception_name()` calls `dynamic_cast` on a foreign exception → `LoadProhibited` | **NO (hardened)** | The CLI catches `ResirisError`/`std::exception` separately; `exception_name()` now takes `const ResirisError&`, so it cannot be applied to foreign exceptions. The ESP32 runtime crash came from Galena's runtime path, not this CLI. |
| Wi-Fi scan makes a short serial capture look hung | **NO** | `src/modules/rsnetwork.cpp:30` `wifi_unavailable()` raises a `ModuleError` for every Wi-Fi method on the host; there is no scan call. |
| GPIO tests depend on physical jumpers | **NO** | `src/modules/rssignal.cpp` simulates pins. The input-only guard at line 65 is expected behaviour, not a defect. |

## Fix summary

| ID | Date found | Bug | Current solution | Status |
|---|---|---|---|---|
| F1 | 2026-12-17 | Large programs could fail during tokenization with `std::bad_alloc` on constrained targets. `Tokenizer::tokenize` grew `std::vector<Token>` without a reserve; on ESP32 the doubling step around ~1,018 tokens requested a 98,304 B contiguous block while the largest free block was only 81,908 B (~220 KB heap still free). | `src/tokenizer.cpp`: reserve token capacity up front (`source.size() / 4 + 16`) so the vector avoids a large doubling reallocation mid-tokenization. | Fixed 2026-12-18; verified on ESP32 device build (Galena) with `rsconvert_test.resy` PASS and `features.resy` booting without Guru Meditation. |
| F2 | 2026-12-17 | Non-Resiris exceptions could be misidentified through a `dynamic_cast` chain. In the Galena ESP32 runtime this masked `std::bad_alloc` and crashed in `__dynamic_cast`; in this CLI the catch structure was already safer, but `exception_name()` still accepted `std::exception`. | `src/cli.cpp`: `exception_name()` now takes `const ResirisError&` and handles `ModuleError`; Resiris/non-Resiris exceptions remain separated by catch blocks. | Fixed 2026-12-18 (defensive hardening in this repo; ESP32 crash verified/fixed in Galena). |
| F3 | 2026-12-17 (known risk; fixed 2026-12-18) | Long `+` chains evaluated recursively in `evaluate()`'s binary-expression case, one C++ call per operator. On ESP32 this can overflow the `loopTask` stack. | `src/interpreter.cpp`: flatten a left-associated `+` chain, evaluate the leftmost term once, then fold remaining right-hand terms iteratively with `apply_binary()`. Non-`+` operators keep the original path. | Fixed 2026-12-18 in source; host tests pass (730 assertions, 156 cases). ESP32 stack-stress retest still recommended for very long chains. |
| F4 | 2026-10-01 (device build) | Resiris recursion used too much native stack per call on ESP32, limiting usable recursion depth and risking `loopTask` stack overflow. `evaluate()` kept the union of expression-branch locals alive in one dispatch frame, `execute_block()` added a frame per call level, and parameter binding / argument-count diagnostics kept temporaries on recursive frames. | Galena `58ba4f3`: split `evaluate()` into per-kind `noinline` helpers, inlined the block loop into call frames, moved parameter binding/argument-count diagnostics out of line. ESP32 `-Os`: simple recursion 1152→816 B/call (-29%), binary recursion 1536→1296 B/call (-16%). | Fixed 2026-10-01 **in the Galena device tree only**. This host tree still has the single-switch `evaluate()` (`src/interpreter.cpp`); no equivalent change here. |
| F5 | 2026-10-03 (device build) | An ESP-only module could be handled incorrectly on PC: target choice was not enforced at compile time, and missing hardware calls had no safe return value. | Galena `7856b4a`: made `Module::target()` mandatory (`EspOnly`/`EspAndPc`), had the registry refuse ESP-only modules at `<include>` on host builds before any output, and added `program_name`/`host_build` to `RunOptions` for a clear error. | Fixed 2026-10-03 **in the Galena device tree only**. Not applicable here: this repo is host-only and has no ESP target flag; Wi-Fi/GPIO modules already raise `ModuleError` on PC. |
| F6 | 2026-10-06 (device build) | `tokenizer.cpp` used character-classification helpers without including `<cctype>`, so builds could fail depending on toolchain/header leakage. | Galena `a60dcf9`: added the missing `<cctype>` include (and missing standard includes in `pc/main.cpp`). | Fixed 2026-10-06 **in the Galena device tree only**. This repo's `src/tokenizer.cpp` has included `<cctype>` since the C++ source was introduced (2026-11-17), so the defect never occurred here. |
| F7 | 2026-11-25 (device build) | Host `make test` did not skip the device-only `programs/rsnetwork_dashboard.resy` (RSNetwork is portable, but its dashboard needs ESP32 Wi-Fi). | Galena `098f286`: added the program to `HOST_SKIP_PROGRAMS` and refreshed the generated program list/docs. | Fixed 2026-11-25 **in the Galena device tree only**. Not applicable here: this repo has no Makefile or `programs/` test harness. |

## [1] Tokenizer grows the token vector without a capacity hint

**Status:** fixed (2026-12-18). Latent in this host build before the fix;
confirmed failure on the ESP32 device build.

**Observed on hardware (UTC+1, 2026-12-17):**

| Time | Observation | How it arises |
|---|---|---|
| 15:15:45 | `Guru Meditation Error: Core 1 panic'ed (LoadProhibited)`, `EXCVADDR=0x00000000` | First seen with `features.resy`; root cause unknown at the time. |
| 15:17:38 | `std::bad_alloc` | The real exception was hidden behind the crash. |
| 15:18:42 | 295,800 B free before tokenization | Startup and module setup are healthy. |
| 15:21:49 | `tokens=1018 heap=219992 largest=81908` | ~220 KB free in total, but only 81,908 B contiguous. |
| 15:22:56 | `std::bad_alloc` → `Guru Meditation (LoadProhibited)` | Vector growth needs 98,304 B contiguous; only 81,908 B available. |
| 15:27:22 | Same crash with `features.resy` | 3,517 B / 164 lines is already enough on the device. |
| 15:19:28 / 15:26:49 | `test.resy` and `recursion_depth.resy` pass | Not a stack problem: five recursion levels complete. |

**How it arises**

1. `Tokenizer::tokenize` appends to `std::vector<Token> tokens;` without an
   upfront `reserve()` or a fixed growth step.
2. A `Token` occupies 48 B, so a 1,024-element vector occupies 49,152 B.
3. Around token 1,018 the vector doubles to 2,048 elements, which needs one
   contiguous 98,304 B block.
4. Heap fragmentation on the device leaves only 81,908 B contiguous even
   though ~220 KB is free. `malloc` fails and `std::bad_alloc` is thrown.

The desktop build has virtual memory, so the same growth usually succeeds
there. The defect is in the shared source, however, so any memory-constrained
port of this library hits it.

**Fix**

- `src/tokenizer.cpp`: reserve capacity up front from the source length
  (`source.size() / 4 + 16`), so the vector does not need a large doubling
  reallocation mid-tokenization.
- `src/cli.cpp`: `exception_name()` only accepts `ResirisError` and handles
  `ModuleError`; non-Resiris exceptions are printed via `what()` in their own
  catch block, never passed through `dynamic_cast`.
- `src/interpreter.cpp`: flatten left-associated `+` chains and fold them
  iteratively (F3), so a long string chain does not recurse once per operator.

**Verification:** `cmake --build build -j` and `./build/resiris-tests` pass
(730 assertions in 156 test cases). The original hardware evidence and the
ESP32 verification of the shared fixes live in the Galena bug log (F1/F2/F3).

## Adding an entry

Add an `Fn` row to **Fix summary** when a defect is fixed, using the next free
number; keep the same number for that defect in the Galena bug log so the two
tables stay cross-referenceable. For an observation, add a row to the check
table or a timestamped row under an issue, with the unmodified error string and
the mechanism rather than a guess. Mark anything whose cause is unconfirmed as
`INCOMPLETE` or `INCONCLUSIVE` and update it once the cause is known.
Hardware-only observations should name the build they came from, since this
repository is the host build.
