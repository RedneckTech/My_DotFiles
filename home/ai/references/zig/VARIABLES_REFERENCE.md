> Source: **Zig Language Reference 0.17.1** — https://ziglang.org/documentation/0.17.1/
> These are the official docs for the installed `zig 0.17.1` (`~/.local/bin/zig`). Read the
> relevant section BEFORE writing Zig; cross-references have been flattened to plain text.
> Verified-on-this-box gotchas and 0.17.1 API renames live in `NOTES.md`.

## Variables


A variable is a unit of Memory storage.

It is generally preferable to use `const` rather than
`var` when declaring a variable. This causes less work for both
humans and computers to do when reading code, and creates more optimization opportunities.

Variables are never allowed to shadow Identifiers from an outer scope.

The `extern` keyword or @extern builtin function can be used to link against a variable that is exported
from another object. The `export` keyword or @export builtin function
can be used to make a variable available to other objects at link time. In both cases,
the type of the variable must be C ABI compatible.

See also:

* Exporting a C Library

### Namespace Level Variables

Namespace level variables have global lifetime and are
order-independent and lazily analyzed. The initialization value of
namespace level variables is implicitly comptime. If a namespace
level variable is `const` then its value is
`comptime`-known, otherwise it is runtime-known.

test\_namespace\_level\_variables.zig

```
var y: i32 = add(10, x);
const x: i32 = add(12, 34);

test "container level variables" {
    try expectEqual(46, x);
    try expectEqual(56, y);
}

fn add(a: i32, b: i32) i32 {
    return a + b;
}

const std = @import("std");
const expectEqual = std.testing.expectEqual;
```

Shell

```
$ zig test test_namespace_level_variables.zig
1/1 test_namespace_level_variables.test.container level variables...OK
All 1 tests passed.
```

Namespace level variables may be declared inside a struct,
union, enum, or opaque:

test\_namespaced\_variable.zig

```
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "namespaced container level variable" {
    try expectEqual(1235, foo());
    try expectEqual(1236, foo());
}

const S = struct {
    var x: i32 = 1234;
};

fn foo() i32 {
    S.x += 1;
    return S.x;
}
```

Shell

```
$ zig test test_namespaced_variable.zig
1/1 test_namespaced_variable.test.namespaced container level variable...OK
All 1 tests passed.
```

### Locally-Scoped Global Variables

It is also possible to have local variables with global lifetime by
using namespaces inside functions.

test\_locally\_scoped\_global\_variable.zig

```
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "static local variable" {
    try expectEqual(1235, foo());
    try expectEqual(1236, foo());
}

fn foo() i32 {
    const S = struct {
        var x: i32 = 1234;
    };
    S.x += 1;
    return S.x;
}
```

Shell

```
$ zig test test_locally_scoped_global_variable.zig
1/1 test_locally_scoped_global_variable.test.static local variable...OK
All 1 tests passed.
```

### Thread Local Variables

A variable may be specified to be a thread-local variable using the
`threadlocal` keyword,
which makes each thread work with a separate instance of the variable:

test\_thread\_local\_variables.zig

```
const std = @import("std");
const assert = std.debug.assert;

threadlocal var x: i32 = 1234;

test "thread local storage" {
    const thread1 = try std.Thread.spawn(.{}, testTls, .{});
    const thread2 = try std.Thread.spawn(.{}, testTls, .{});
    testTls();
    thread1.join();
    thread2.join();
}

fn testTls() void {
    assert(x == 1234);
    x += 1;
    assert(x == 1235);
}
```

Shell

```
$ zig test test_thread_local_variables.zig
1/1 test_thread_local_variables.test.thread local storage...OK
All 1 tests passed.
```

For Single Threaded Builds, all thread local variables are
treated as regular Namespace Level Variables.

Thread local variables may not be `const`.

### Local Variables

Local variables occur inside Functions, comptime
blocks, and labeled Blocks.

When a local variable is `const`, it means that after initialization, the variable's
value will not change. If the initialization value of a `const` variable is
comptime-known, then the variable is also `comptime`-known.

A local variable may be qualified with the `comptime` keyword. This causes
the variable's value to be `comptime`-known, and all loads and stores of the
variable to happen during semantic analysis of the program, rather than at runtime.
All variables declared in a `comptime` expression are implicitly
`comptime` variables.

test\_comptime\_variables.zig

```
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "comptime vars" {
    var x: i32 = 1;
    comptime var y: i32 = 1;

    x += 1;
    y += 1;

    try expectEqual(2, x);
    try expectEqual(2, y);

    if (y != 2) {
        // This compile error never triggers because y is a comptime variable,
        // and so `y != 2` is a comptime value, and this if is statically evaluated.
        @compileError("wrong y value");
    }
}
```

Shell

```
$ zig test test_comptime_variables.zig
1/1 test_comptime_variables.test.comptime vars...OK
All 1 tests passed.
```
