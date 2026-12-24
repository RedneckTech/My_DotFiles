# Zig on this box — version facts and verified gotchas

Everything here was **confirmed against the installed `zig 0.17.1`** on this
machine (not copied from memory or from the `master` docs). This file is the
"trust this over anything else" layer for Zig, the same role
`MANUAL_ERRATA_FOR_DEV.md` + `NOTES.md` play for TIMESHARING BASIC.

## Version facts

- Compiler: **`zig 0.17.1`** at `/home/jpfeiff/.local/bin/zig` (verified
  `zig version`). Stdlib at `/home/jpfeiff/.local/lib/zig/std/`.
- Language server: **`zls 0.17.1`** at `/home/jpfeiff/.local/bin/zls`.
- These docs are generated from the **0.17.1** language reference
  (https://ziglang.org/documentation/0.17.1/), which matches the installed
  compiler. Do NOT trust https://ziglang.org/documentation/master/ for code
  samples — `master` is **0.18.0-dev** and has already diverged (see below).
- A backup of the previous 0.16.0 install lives at
  `~/.local/bin/zig-0.16.0`, `~/.local/bin/zls-0.16.0`,
  `~/.local/lib/zig-0.16.0/`.

## master vs 0.17.1: the trap

`master` is 0.18.0-dev. If GenDev reads `master` docs (or web-searches Zig and
lands on master), it will write code that does not compile on this box. Known
divergences:

- `packed struct` / `packed union` → renamed to **`bitpack struct`** /
  **`bitpack union`** in 0.18. On 0.17.1 the keyword is still **`packed`**
  (verified: `packed struct` compiles, `bitpack struct` is a parse error).
- New 0.18 builtins not present in 0.17.1 (`@deprecated`, `@freeze`,
  `@divCeil`, `@SpirvType`, etc.) — do not use them here.
- Build-mode terms changed (`Debug/ReleaseFast/...` → `debug/fast/safe/small`
  in 0.18). 0.17.1 uses `-O Debug|ReleaseFast|ReleaseSafe|ReleaseSmall`.

## The std.Io rewrite (0.17.x) — the biggest API change

0.17 replaced the old `std.io`/`std.fs` surface with **`std.Io`**. On this
box `std.io` does **not exist** (`std` has no member `io` — verified compile
error) and `std.fs` is a tiny deprecated shim. Use `std.Io`:

- Entry point takes the Io object: `pub fn main(init: std.process.Init) !void`
  and you get the dispatcher from `init.io` (call it `const io = init.io;`).
- Write to stdout/stderr:
  `try std.Io.File.stdout().writeStreamingAll(init.io, "Hello\n");`
- Open/create/read/write files **relative to a `Dir`** (verified pattern):

```zig
const std = @import("std");
pub fn main(init: std.process.Init) !void {
    const io = init.io;
    const cwd = std.Io.Dir.cwd();

    var f = try std.Io.Dir.createFile(cwd, io, "out.txt", .{});
    defer f.close(io);
    try f.writeStreamingAll(io, "hello from std.Io\n");

    var g = try std.Io.Dir.openFile(cwd, io, "out.txt", .{});
    defer g.close(io);
    var buf: [64]u8 = undefined;
    const n = try g.readStreaming(io, &.{buf[0..]});
    std.debug.print("read {d} bytes: {s}\n", .{ n, buf[0..n] });
}
```

  Note `File.close(file, io)` takes `io` and is called `f.close(io)`.
  `readStreaming` takes `[]const []const u8` (an array of buffer slices).
  Helpers also exist: `std.Io.Dir.readFile(dir, io, path, buffer)`,
  `openFileAbsolute`, `createFileAbsolute`.

## Stdlib renames in 0.17 (verified live)

These WILL bite anyone working from pre-0.17 examples/tutorials:

| Pre-0.17 | 0.17.1 on this box |
|---|---|
| `std.heap.GeneralPurposeAllocator(.{}){}` | **`std.heap.DebugAllocator(.{}){}`** — `.allocator()` and `.deinit()` return `std.heap.Check` (`ok`/`leak`) |
| `std.ArrayList(T)` (managed, `init`/`deinit`) | **`std.array_list.Managed(T)`** with `.init(gpa)`. `std.ArrayList(T)` still exists but is now **unmanaged** (`array_list.Aligned(T, null)`): use `empty`/`initCapacity`, deinit with `deinit`/`toOwnedSlice` — it has **no `.init(gpa)`** |
| `std.ArrayListAligned(T, a)` | deprecated alias → `std.array_list.Aligned(T, a)` |
| `@typeInfo(T)` returns `std.builtin.Type` | **`std.lang.Type`**; the `.@"struct"` payload has **`field_names` / `field_types` / `field_attrs`** (parallel slices) — there is **no `.fields` list anymore** |
| `@enumFromInt(E, n)` (2-arg) | deprecated, **1-arg** `@enumFromInt(n)` with the enum type inferred from context; prefer **`@fromBackingInt(n)`** (also 1-arg, inferred) |
| (new in 0.17) | **`@backingInt(x)`** — takes a **value** (enum/packed struct/packed union/tagged union), returns its backing int type: `@backingInt(E.b)` → `u8`. Passing the *type* (`@backingInt(E)`) is a compile error |
| `std.fs.cwd().readFileAlloc(...)` | `std.Io.Dir.cwd()` + `std.Io.Dir.readFileAlloc` (std.Io, above) |

`@intFromEnum(e)` still works unchanged. `std.testing.expectEqualStrings`
still exists (import it explicitly).

## Language gotchas (verified)

- **No implicit numeric coercion.** `u32 + i32` is a compile error
  ("unsigned 32-bit int cannot represent all possible signed 32-bit values").
  Match integer types exactly, or cast with `@intCast`/`@as`. Verified live.
- **A `var` must actually be mutated** or the compiler errors ("local
  variable is never mutated" — use `const`). Unlike C, Zig is strict here.
- **`errdefer` runs only when the scope exits with an error.** If you swallow
  the error with `catch {}` (or `catch |_| {}`), the `errdefer` does **not**
  run. Verified: a block ending in `_ = mayFail(0) catch {};` leaves its
  `errdefer` unfired. To make cleanup fire, let the error propagate.
- **`defer` runs at scope exit, in LIFO order.** If you `deinit()` an
  allocator while a `defer alloc.free(buf)` is still pending, the allocator
  reports a leak. Free everything (or scope the allocator tighter) before
  `deinit()`.
- **Slice coercion:** `&arr` where `arr` is a `var [_]T` coerces to `[]T`
  (mutable slice). But `&.{1,2,3}` is a `*const [3]T` (pointer to const
  array) and does **not** coerce to `[]T` — use a `var` array or `@constCast`.
- **`comptime` parameters make functions and types generic** (there are no
  separate generics). Verified: `fn max(comptime T: type, a: T, b: T) T`,
  and a `fn Vec(comptime T: type) type` returning an anonymous `struct` with a
  method using `@This()`.
- **`inline for`** over a tuple type-list runs at compile time (verified with
  `.{ u8, u16, u32 }` summing `@sizeOf`).
- **Sentinel-terminated slices/arrays:** `[:0]const u8` for C strings;
  `"hello"` as `[:0]const u8` has `.len == 5` and element `[5] == 0`.
- **`packed struct`** gives bit-level layout (`@sizeOf == 1` for two `u4`
  fields, verified). Keyword is `packed` (not `bitpack`) in 0.17.1.
- **Error sets and unions:** `error{...}`, `E!T`, `try`, `catch |err|`,
  `errdefer` all work as documented (see ERRORS_REFERENCE.md). An error
  set merges with `||`; `anyerror` is the global set.

## Build / test / run (the exact commands)

```bash
zig version                     # 0.17.1
zig build-exe hello.zig         # compile an executable
./hello
zig run hello.zig               # compile + run in one step
zig test verify.zig             # compile + run all `test` blocks
zig test verify.zig --test-filter optionals   # run one test by name
zig build                       # run build.zig (project build)
zig std                         # open std-lib docs in a browser
zig init                        # scaffold a new project (build.zig + build.zig.zon)
```

`zig test` on a freshly-installed compiler spends its first invocation
populating the global cache (`~/.cache/zig`) — later runs are sub-second.
Compile is done with LLVM; a full-stdlib debug build can take tens of seconds
the first time.

## Where the full detail lives

`README.md` (index) → topic `*_REFERENCE.md` files. The topic docs are the
official 0.17.1 language reference, split by feature; the facts above are the
verified corrections/additions layered on top. If a topic doc and this file
disagree, **this file wins** (it is the live-compiler-checked layer).
