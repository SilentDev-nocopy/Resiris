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

## Shared-source check, 2026-12-17

| Issue | Present here? | Evidence |
|---|---|---|
| Token vector grows without a capacity hint → `std::bad_alloc` on constrained targets | **YES** | `src/tokenizer.cpp:161` declares `std::vector<Token> tokens;` with no `reserve()`. `include/resiris/token.hpp` is byte-identical to the device copy, and `src/tokenizer.cpp` differs from it only in include paths and explicit `int64_t` casts. |
| `exception_name()` calls `dynamic_cast` on a foreign exception → `LoadProhibited` | **NO** | `src/cli.cpp:81` is only reached from `catch (const ResirisError&)` at line 467; the generic `catch (const std::exception&)` at line 471 prints a fixed name. `rethrow_with_prefix` in `src/interpreter.cpp:39` also takes only `const ResirisError&`. |
| Wi-Fi scan makes a short serial capture look hung | **NO** | `src/modules/rsnetwork.cpp:30` `wifi_unavailable()` raises a `ModuleError` for every Wi-Fi method on the host; there is no scan call. |
| GPIO tests depend on physical jumpers | **NO** | `src/modules/rssignal.cpp` simulates pins. The input-only guard at line 65 is expected behaviour, not a defect. |

## [1] Tokenizer grows the token vector without a capacity hint

**Status:** open. Latent in this host build, confirmed failure on the ESP32
device build.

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

**Ideas to investigate**

- Reserve capacity from the source length, or grow by a fixed chunk instead of
  doubling, so no single large contiguous block is required.
- Reduce `Token`'s footprint; the `std::variant` dominates its 48 B.
- Keep the original exception text visible when an allocation fails.

## Adding an entry

Add a row to the check table or a timestamped row under an issue, with the
unmodified error string and the mechanism rather than a guess. Mark anything
whose cause is unconfirmed as `INCOMPLETE` or `INCONCLUSIVE` and update it once
the cause is known. Hardware-only observations should name the build they came
from, since this repository is the host build.
