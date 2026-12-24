# Zig 0.17.1 — Language Reference & Learning Docs

Authoritative, live-verified reference for the Zig language on this box.
Generated from the official **Zig Language Reference 0.17.1**
(https://ziglang.org/documentation/0.17.1/), which matches the installed
compiler exactly. `master` (0.18.0-dev) has diverged — see `NOTES.md`.

## Start here

1. **`NOTES.md`** — version facts, the std.Io rewrite, every 0.17 API rename,
   and the live-verified gotchas. **Read this first, and re-read it whenever a
   build fails.** It is the corrections layer over the official docs.
2. **`LANGUAGE_REFERENCE.md`** — intro, Hello World, comments, namespace,
   identifiers, plus a "Zig in 60 seconds" cheat sheet.
3. The topic doc for whatever feature you are writing (table below).

## The doc set

| Doc | Covers |
|---|---|
| `NOTES.md` | **verified gotchas + 0.17.1 renames + version facts (read first)** |
| `LANGUAGE_REFERENCE.md` | intro, Hello World, comments, namespace, identifiers, cheat sheet |
| `VALUES_REFERENCE.md` | primitive types/values, string literals, escape sequences, multiline strings, assignment, `undefined`, destructuring |
| `TYPES_REFERENCE.md` | integers, floats, operators (full operator table + precedence) |
| `VARIABLES_REFERENCE.md` | container-level, static-local, thread-local, local variables |
| `ARRAYS_VECTORS_REFERENCE.md` | arrays, multidimensional, sentinel-terminated, destructuring; vectors |
| `POINTERS_SLICES_REFERENCE.md` | pointers, volatile, alignment, allowzero, sentinel-terminated pointers, slices |
| `STRUCTS_TUPLES_REFERENCE.md` | struct, default fields, extern/packed struct, anonymous structs, tuples |
| `ENUMS_REFERENCE.md` | enum, extern enum, enum literals, non-exhaustive enum |
| `UNIONS_OPAQUE_REFERENCE.md` | union, tagged union, extern/packed union, anonymous unions, opaque |
| `CONTROL_FLOW_REFERENCE.md` | blocks, switch, while, for, if, defer, unreachable, noreturn, labels |
| `FUNCTIONS_REFERENCE.md` | functions, pass-by-value, param type inference, inline fn, reflection |
| `ERRORS_REFERENCE.md` | error sets, error union, catch, try, errdefer, merging/inferred sets, return traces |
| `OPTIONALS_REFERENCE.md` | `?T`, `null`, `orelse`, `.?`, optional pointers |
| `CASTING_REFERENCE.md` | type coercion (all rules), explicit casts, peer type resolution, zero-bit types, `void`, result location semantics |
| `COMPTIME_REFERENCE.md` | comptime: parameters, variables, expressions, generic data structures, `print` case study |
| `BUILTINS_REFERENCE.md` | every `@`-builtin function, alphabetical |
| `MEMORY_REFERENCE.md` | choosing an allocator, heap allocation, recursion, lifetime & ownership |
| `BUILD_SYSTEM_REFERENCE.md` | `build.zig`, optimization modes, compile variables, compilation model, entry point, panic handler |
| `C_INTEROP_REFERENCE.md` | importing C headers, translate-c, C pointers/variadics, exporting a C library, mixing object files |
| `SAFETY_REFERENCE.md` | illegal behavior: all runtime safety checks and their crashes |
| `PLATFORM_REFERENCE.md` | inline assembly, atomics, async, WebAssembly, targets |
| `APPENDIX_REFERENCE.md` | source encoding, keyword reference, containers, grammar, Zen |
| `STYLE_GUIDE.md` | official Zig style guide (naming, whitespace, doc comments) |

## How to compile and test (also in `NOTES.md`)

```bash
zig build-exe hello.zig     # compile
zig run hello.zig           # compile + run
zig test verify.zig         # run test blocks
zig build                   # project build (build.zig)
zig init                    # scaffold a new project
```

The compiler is `zig 0.17.1` at `~/.local/bin/zig`, language server `zls
0.17.1` at `~/.local/bin/zls`.

## Trust order

When sources disagree, trust in this order:

1. **The compiler itself** (write a tiny `zig test` and see).
2. **`NOTES.md`** — the live-verified corrections.
3. **These topic docs** (official 0.17.1 reference).
4. Never: `master` docs (0.18.0-dev) or pre-0.17 tutorials, whose `std.io` /
   `std.fs` / `GeneralPurposeAllocator` / `ArrayList` / `@typeInfo` APIs are
   wrong on this box.
