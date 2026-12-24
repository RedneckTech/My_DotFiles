> Source: **Zig Language Reference 0.17.1** — https://ziglang.org/documentation/0.17.1/
> These are the official docs for the installed `zig 0.17.1` (`~/.local/bin/zig`). Read the
> relevant section BEFORE writing Zig; cross-references have been flattened to plain text.
> Verified-on-this-box gotchas and 0.17.1 API renames live in `NOTES.md`.

---

# Zig in 60 seconds (0.17.1)

A single-file program with the pieces you will use constantly. Every line here
compiles on the installed `zig 0.17.1`.

```zig
const std = @import("std");

pub fn main(init: std.process.Init) !void {          // init.io = the Io dispatcher
    const io = init.io;

    // ---- values ----
    const x: u32 = 5;                // const = immutable
    var y: u32 = 10;                 // var = mutable (a var MUST be mutated,
    y += 1;                          //   or the compiler errors)
    const s: []const u8 = "hi";      // string literal = slice of u8
    const opt: ?u32 = null;          // optional
    const got = opt orelse 42;       // unwrap with default

    // ---- errors ----
    const v = try mayFail(3);        // try = propagate error upward

    // ---- output (std.Io, NOT std.io) ----
    try std.Io.File.stdout().writeStreamingAll(io, "Hello, World!\n");
    std.debug.print("{s} {d} {d} {d}\n", .{ s, v, x + y, got });  // formatted print

    // ---- arrays / slices ----
    const arr = [_]u8{ 1, 2, 3 };    // array literal
    const slice: []const u8 = &arr;  // &array coerces to slice
    _ = slice;

    // ---- control flow ----
    for (arr) |item| std.debug.print("{d}\n", .{item});
    if (v > 0) { } else { }
    switch (v) { 1 => {}, else => {} }
    defer std.debug.print("deferred (LIFO at scope exit)\n", .{});
}

const MyError = error{ NotFound, TooBig };
fn mayFail(n: u32) MyError!u32 {
    if (n == 0) return error.NotFound;
    return n;
}

test "a test block" {
    try std.testing.expectEqual(mayFail(0) catch 99, 99);
}
```

- Generic code = **`comptime`** parameters: `fn max(comptime T: type, a: T, b: T) T`.
- Allocation: `std.heap.DebugAllocator(.{}){}` (the old GeneralPurposeAllocator),
  or `std.heap.page_allocator`, or `std.heap.ArenaAllocator`.
- Dynamic arrays: `std.array_list.Managed(T).init(alloc)` (the old `std.ArrayList`).
- Build: `zig build-exe f.zig`, `zig run f.zig`, `zig test f.zig`, `zig build`.

Full detail: `README.md` (index), `NOTES.md` (verified gotchas + 0.17 renames),
and the topic docs below.

---

## Introduction


[Zig](https://ziglang.org) is a general-purpose programming language and toolchain for maintaining
**robust**, **optimal**, and **reusable** software.

Robust
:   Behavior is correct even for edge cases such as out of memory.

Optimal
:   Write programs the best way they can behave and perform.

Reusable
:   The same code works in many environments which have different
    constraints.

Maintainable
:   Precisely communicate intent to the compiler and
    other programmers. The language imposes a low overhead to reading code and is
    resilient to changing requirements and environments.

Often the most efficient way to learn something new is to see examples, so
this documentation shows how to use each of Zig's features. It is
all on one page so you can search with your browser's search tool.

The code samples in this document are compiled and tested as part of the main test suite of Zig.

This HTML document depends on no external files, so you can use it offline.


## Zig Standard Library


The [Zig Standard Library](https://ziglang.org/documentation/0.17.1/std/) has its own documentation.

Zig's Standard Library contains commonly used algorithms, data structures, and definitions to help you build programs or libraries.
You will see many examples of Zig's Standard Library used in this documentation. To learn more about the Zig Standard Library,
visit the link above.

Alternatively, the Zig Standard Library documentation is provided with each Zig distribution. It can be rendered via a local webserver with:

Shell

```
zig std
```


## Hello World


hello.zig

```
const std = @import("std");

pub fn main(init: std.process.Init) !void {
    try std.Io.File.stdout().writeStreamingAll(init.io, "Hello, World!\n");
}
```

Shell

```
$ zig build-exe hello.zig
$ ./hello
Hello, World!
```

Most of the time, it is more appropriate to write to stderr rather than stdout, and
whether or not the message is successfully written to the stream is irrelevant.
Also, formatted printing often comes in handy. For this common case,
there is a simpler API:

hello\_again.zig

```
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, {s}!\n", .{"World"});
}
```

Shell

```
$ zig build-exe hello_again.zig
$ ./hello_again
Hello, World!
```

In this case, the `!` may be omitted from the return
type of `main` because no errors are returned from the function.

See also:

* Values
* Tuples
* @import
* Errors
* Entry Point
* Source Encoding
* try


## Comments


There are three types of comments. Normal comments are ignored, while Doc Comments
and Top-Level Doc Comments are used by the compiler to generate
the package documentation.

comments.zig

```
const print = @import("std").debug.print;

pub fn main() void {
    // Comments in Zig start with "//" and end at the next LF byte (end of line).
    // The line below is a comment and won't be executed.

    //print("Hello?", .{});

    print("Hello, world!\n", .{}); // another comment
}
```

Shell

```
$ zig build-exe comments.zig
$ ./comments
Hello, world!
```

There are no multiline comments. Zig has the property that each line
of code can be tokenized independently.

### Doc Comments

A doc comment is one that begins with exactly three slashes (i.e.
`///` but not `////`);
multiple doc comments in a row are merged together to form a multiline
doc comment. The doc comment documents whatever immediately follows it.

doc\_comments.zig

```
/// A structure for storing a timestamp, with nanosecond precision (this is a
/// multiline doc comment).
const Timestamp = struct {
    /// The number of seconds since the epoch (this is also a doc comment).
    seconds: i64, // signed so we can represent pre-1970 (not a doc comment)
    /// The number of nanoseconds past the second (doc comment again).
    nanos: u32,

    /// Returns a `Timestamp` struct representing the Unix epoch; that is, the
    /// moment of 1970 Jan 1 00:00:00 UTC (this is a doc comment too).
    pub fn unixEpoch() Timestamp {
        return Timestamp{
            .seconds = 0,
            .nanos = 0,
        };
    }
};
```

Doc comments are only allowed in certain places; it is a compile error to
have a doc comment in an unexpected place, such as in the middle of an expression,
or just before a non-doc comment.

invalid\_doc-comment.zig

```
/// doc-comment
//! top-level doc-comment
const std = @import("std");
```

Shell

```
$ zig build-obj invalid_doc-comment.zig
/home/alexrp/Sources/ziglang/zig/doc/langref/invalid_doc-comment.zig:1:16: error: expected type expression, found 'a document comment'
/// doc-comment
               ^
```

unattached\_doc-comment.zig

```
pub fn main() void {}

/// End of file
```

Shell

```
$ zig build-obj unattached_doc-comment.zig
/home/alexrp/Sources/ziglang/zig/doc/langref/unattached_doc-comment.zig:3:1: error: unattached documentation comment
/// End of file
^~~~~~~~~~~~~~~
```

Doc comments can be interleaved with normal comments, which are ignored.

### Top-Level Doc Comments

A top-level doc comment is one that begins with two slashes and an exclamation
point: `//!`; it documents the type which owns the containing
Namespace.

It is a compile error if a top-level doc comment is not placed at the start
of a namespace, before any expressions.

tldoc\_comments.zig

```
//! Provides functions for retrieving the current date and time with varying
//! degrees of precision and accuracy.

const S = struct {
    //! Top level comments are allowed inside namespaces other than the
    //! implicit struct created by files, but it is not very useful. Currently,
    //! when producing the package documentation, these comments are ignored.
};
```


## Namespace


A namespace in Zig is created by struct, enum, union, and opaque.

They contain Namespace Level Variables,
function declarations, and comptime blocks.

Although namespaces use curly braces to surround their definition,
they should not be confused with blocks or function bodies.

**Every Zig source file is implicitly a struct**, with the keyword
`struct` and curly braces omitted.


## Identifiers


Identifiers must start with an alphabetic character or underscore and may be followed
by any number of alphanumeric characters or underscores.
They must not overlap with any keywords. See Keyword Reference.

### String Identifier Syntax

If a name that does not fit these requirements is needed, such as for
linking with external libraries, the `@""` syntax
may be used.

identifiers.zig

```
const @"identifier with spaces in it" = 0xff;
const @"1SmallStep4Man" = 112358;

const c = @import("std").c;
pub extern "c" fn @"error"() void;
pub extern "c" fn @"fstat$INODE64"(fd: c.fd_t, buf: *c.Stat) c_int;

const Color = enum {
    red,
    @"really red",
};
const color: Color = .@"really red";
```
