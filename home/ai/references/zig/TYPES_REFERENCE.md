> Source: **Zig Language Reference 0.17.1** — https://ziglang.org/documentation/0.17.1/
> These are the official docs for the installed `zig 0.17.1` (`~/.local/bin/zig`). Read the
> relevant section BEFORE writing Zig; cross-references have been flattened to plain text.
> Verified-on-this-box gotchas and 0.17.1 API renames live in `NOTES.md`.

## Integers


### Integer Literals

integer\_literals.zig

```
const decimal_int = 98222;
const hex_int = 0xff;
const another_hex_int = 0xFF;
const octal_int = 0o755;
const binary_int = 0b11110000;

// underscores may be placed between two digits as a visual separator
const one_billion = 1_000_000_000;
const binary_mask = 0b1_1111_1111;
const permissions = 0o7_5_5;
const big_address = 0xFF80_0000_0000_0000;
```

### Runtime Integer Values

Integer literals have no size limitation, and if any Illegal Behavior occurs,
the compiler catches it.

However, once an integer value is no longer known at compile-time, it must have a
known size, and is vulnerable to safety-checked Illegal Behavior.

runtime\_vs\_comptime.zig

```
fn divide(a: i32, b: i32) i32 {
    return a / b;
}
```

In this function, values `a` and `b` are known only at runtime,
and thus this division operation is vulnerable to both Integer Overflow and
Division by Zero.

Operators such as `+` and `-` cause Illegal Behavior on
integer overflow. Alternative operators are provided for wrapping and saturating arithmetic on all targets.
`+%` and `-%` perform wrapping arithmetic
while `+|` and `-|` perform saturating arithmetic.

Zig supports arbitrary bit-width integers, referenced by using
an identifier of `i` or `u` followed by digits. For example, the identifier
`i7` refers to a signed 7-bit integer. The maximum allowed bit-width of an
integer type is `65535`. For signed integer types, Zig uses a
[two's complement](https://en.wikipedia.org/wiki/Two%27s_complement) representation.

See also:

* Wrapping Operations


## Floats


Zig has the following floating point types:

* `f16` - IEEE-754-2008 binary16
* `f32` - IEEE-754-2008 binary32
* `f64` - IEEE-754-2008 binary64
* `f80` - IEEE-754-2008 80-bit extended precision
* `f128` - IEEE-754-2008 binary128
* `c_longdouble` - matches `long double` for the target C ABI

### Float Literals

Float literals have type `comptime_float` which is guaranteed to have
the same precision and operations of the largest other floating point type, which is
`f128`.

Float literals coerce to any floating point type,
and to any integer type when there is no fractional component.

float\_literals.zig

```
const floating_point = 123.0E+77;
const another_float = 123.0;
const yet_another = 123.0e+77;

const hex_floating_point = 0x103.70p-5;
const another_hex_float = 0x103.70;
const yet_another_hex_float = 0x103.70P-5;

// underscores may be placed between two digits as a visual separator
const lightspeed = 299_792_458.000_000;
const nanosecond = 0.000_000_001;
const more_hex = 0x1234_5678.9ABC_CDEFp-10;
```

There is no syntax for NaN, infinity, or negative infinity. For these special values,
one must use the standard library:

float\_special\_values.zig

```
const std = @import("std");

const inf = std.math.inf(f32);
const negative_inf = -std.math.inf(f64);
const nan = std.math.nan(f128);
```

### Floating Point Operations

By default floating point operations use `.strict` mode,
but you can switch to `.optimized` mode on a per-block basis:

float\_mode\_obj.zig

```
const std = @import("std");
const big = @as(f64, 1 << 40);

export fn foo_strict(x: f64) f64 {
    return x + big - big;
}

export fn foo_optimized(x: f64) f64 {
    @setFloatMode(.optimized);
    return x + big - big;
}
```

Shell

```
$ zig build-obj float_mode_obj.zig -O fast
```

For this test we have to separate code into two object files -
otherwise the optimizer figures out all the values at compile-time,
which operates in strict mode.

float\_mode\_exe.zig

```
const print = @import("std").debug.print;

extern fn foo_strict(x: f64) f64;
extern fn foo_optimized(x: f64) f64;

pub fn main() void {
    const x = 0.001;
    print("optimized = {}\n", .{foo_optimized(x)});
    print("strict = {}\n", .{foo_strict(x)});
}
```

Shell

```
$ zig build-exe float_mode_exe.zig float_mode_obj.o -O fast
$ ./float_mode_exe
optimized = 0.001
strict = 0.0009765625
```

See also:

* @setFloatMode
* Division by Zero


## Operators


There is no operator overloading. When you see an operator in Zig, you know that
it is doing something from this table, and nothing else.

### Table of Operators

| Name | Syntax | Types | Remarks | Example |
| --- | --- | --- | --- | --- |
| Addition | ``` a + b a += b ``` | * Integers * Floats | * Can cause overflow for integers. * Invokes Peer Type Resolution for the operands. * See also @addWithOverflow. | ``` 2 + 5 == 7 ``` |
| Wrapping Addition | ``` a +% b a +%= b ``` | * Integers | * Twos-complement wrapping behavior. * Invokes Peer Type Resolution for the operands. * See also @addWithOverflow. | ``` @as(u32, 0xffffffff) +% 1 == 0 ``` |
| Saturating Addition | ``` a +| b a +|= b ``` | * Integers | * Invokes Peer Type Resolution for the operands. | ``` @as(u8, 255) +| 1 == @as(u8, 255) ``` |
| Subtraction | ``` a - b a -= b ``` | * Integers * Floats | * Can cause overflow for integers. * Invokes Peer Type Resolution for the operands. * See also @subWithOverflow. | ``` 2 - 5 == -3 ``` |
| Wrapping Subtraction | ``` a -% b a -%= b ``` | * Integers | * Twos-complement wrapping behavior. * Invokes Peer Type Resolution for the operands. * See also @subWithOverflow. | ``` @as(u8, 0) -% 1 == 255 ``` |
| Saturating Subtraction | ``` a -| b a -|= b ``` | * Integers | * Invokes Peer Type Resolution for the operands. | ``` @as(u32, 0) -| 1 == 0 ``` |
| Negation | ``` -a ``` | * Integers * Floats | * Can cause overflow for integers. | ``` -1 == 0 - 1 ``` |
| Wrapping Negation | ``` -%a ``` | * Integers | * Twos-complement wrapping behavior. | ``` -%@as(i8, -128) == -128 ``` |
| Multiplication | ``` a * b a *= b ``` | * Integers * Floats | * Can cause overflow for integers. * Invokes Peer Type Resolution for the operands. * See also @mulWithOverflow. | ``` 2 * 5 == 10 ``` |
| Wrapping Multiplication | ``` a *% b a *%= b ``` | * Integers | * Twos-complement wrapping behavior. * Invokes Peer Type Resolution for the operands. * See also @mulWithOverflow. | ``` @as(u8, 200) *% 2 == 144 ``` |
| Saturating Multiplication | ``` a *| b a *|= b ``` | * Integers | * Invokes Peer Type Resolution for the operands. | ``` @as(u8, 200) *| 2 == 255 ``` |
| Division | ``` a / b a /= b ``` | * Integers * Floats | * Can cause overflow for integers. * Can cause Division by Zero for integers. * Can cause Division by Zero for floats in FloatMode.optimized Mode. * Signed integer operands must be comptime-known and positive. In other cases, use   @divTrunc,   @divFloor,   @divCeil, or   @divExact instead. * Invokes Peer Type Resolution for the operands. | ``` 10 / 5 == 2 ``` |
| Remainder Division | ``` a % b a %= b ``` | * Integers * Floats | * Can cause Division by Zero for integers. * Can cause Division by Zero for floats in FloatMode.optimized Mode. * Signed or floating-point operands must be comptime-known and positive. In other cases, use   @rem or   @mod instead. * Invokes Peer Type Resolution for the operands. | ``` 10 % 3 == 1 ``` |
| Bit Shift Left | ``` a << b a <<= b ``` | * Integers | * Moves all bits to the left, inserting new zeroes at the   least-significant bit. * `b` must be   comptime-known or have a type with log2 number   of bits as `a`. * See also @shlExact. * See also @shlWithOverflow. | ``` 0b1 << 8 == 0b100000000 ``` |
| Saturating Bit Shift Left | ``` a <<| b a <<|= b ``` | * Integers | * See also @shlExact. * See also @shlWithOverflow. | ``` @as(u8, 1) <<| 8 == 255 ``` |
| Bit Shift Right | ``` a >> b a >>= b ``` | * Integers | * When LHS is unsigned, performs a **logical   shift**, moving all bits to the right, inserting zeroes at   the most-significant bit. * When LHS is signed, performs an **arithmetic   shift**, moving all bits to the right, inserting ones at   the most-significant bit if and only if the most significant bit   is one. * `b` must be   comptime-known or have a type with log2 number   of bits as `a`. * See also @shrExact. | ``` 0b1010 >> 1 == 0b101 ``` |
| Bitwise And | ``` a & b a &= b ``` | * Integers | * Invokes Peer Type Resolution for the operands. | ``` 0b011 & 0b101 == 0b001 ``` |
| Bitwise Or | ``` a | b a |= b ``` | * Integers | * Invokes Peer Type Resolution for the operands. | ``` 0b010 | 0b100 == 0b110 ``` |
| Bitwise Xor | ``` a ^ b a ^= b ``` | * Integers | * Invokes Peer Type Resolution for the operands. | ``` 0b011 ^ 0b101 == 0b110 ``` |
| Bitwise Not | ``` ~a ``` | * Integers |  | ``` ~@as(u8, 0b10101111) == 0b01010000 ``` |
| Defaulting Optional Unwrap | ``` a orelse b ``` | * Optionals | If `a` is `null`, returns `b` ("default value"), otherwise returns the unwrapped value of `a`. Note that `b` may be a value of type noreturn. | ``` const value: ?u32 = null; const unwrapped = value orelse 1234; unwrapped == 1234 ``` |
| Optional Unwrap | ``` a.? ``` | * Optionals | Equivalent to:  ``` a orelse unreachable ``` | ``` const value: ?u32 = 5678; value.? == 5678 ``` |
| Defaulting Error Unwrap | ``` a catch b a catch |err| b ``` | * Error Unions | If `a` is an `error`, returns `b` ("default value"), otherwise returns the unwrapped value of `a`. Note that `b` may be a value of type noreturn. `err` is the `error` and is in scope of the expression `b`. | ``` const value: anyerror!u32 = error.Broken; const unwrapped = value catch 1234; unwrapped == 1234 ``` |
| Forwarding Error Unwrap | ``` try a ``` | * Error Unions | Equivalent to:  ``` a catch |err| return err ``` | ``` const value: anyerror!u32 = 5678; try value == 5678 ``` |
| Logical And | ``` a and b ``` | * bool | If `a` is `false`, returns `false` without evaluating `b`. Otherwise, returns `b`. | ``` (false and true) == false ``` |
| Logical Or | ``` a or b ``` | * bool | If `a` is `true`, returns `true` without evaluating `b`. Otherwise, returns `b`. | ``` (false or true) == true ``` |
| Boolean Not | ``` !a ``` | * bool |  | ``` !false == true ``` |
| Equality | ``` a == b ``` | * Integers * Floats * bool * type * packed struct | Returns `true` if a and b are equal, otherwise returns `false`. Invokes Peer Type Resolution for the operands. | ``` (1 == 1) == true ``` |
| Null Check | ``` a == null ``` | * Optionals | Returns `true` if a is `null`, otherwise returns `false`. | ``` const value: ?u32 = null; (value == null) == true ``` |
| Inequality | ``` a != b ``` | * Integers * Floats * bool * type | Returns `false` if a and b are equal, otherwise returns `true`. Invokes Peer Type Resolution for the operands. | ``` (1 != 1) == false ``` |
| Non-Null Check | ``` a != null ``` | * Optionals | Returns `false` if a is `null`, otherwise returns `true`. | ``` const value: ?u32 = null; (value != null) == false ``` |
| Greater Than | ``` a > b ``` | * Integers * Floats | Returns `true` if a is greater than b, otherwise returns `false`. Invokes Peer Type Resolution for the operands. | ``` (2 > 1) == true ``` |
| Greater or Equal | ``` a >= b ``` | * Integers * Floats | Returns `true` if a is greater than or equal to b, otherwise returns `false`. Invokes Peer Type Resolution for the operands. | ``` (2 >= 1) == true ``` |
| Less Than | ``` a < b ``` | * Integers * Floats | Returns `true` if a is less than b, otherwise returns `false`. Invokes Peer Type Resolution for the operands. | ``` (1 < 2) == true ``` |
| Lesser or Equal | ``` a <= b ``` | * Integers * Floats | Returns `true` if a is less than or equal to b, otherwise returns `false`. Invokes Peer Type Resolution for the operands. | ``` (1 <= 2) == true ``` |
| Array Concatenation | ``` a ++ b ``` | * Arrays | * Only available when the lengths of both `a` and `b` are compile-time known. | ``` const mem = @import("std").mem; const array1 = [_]u32{1,2}; const array2 = [_]u32{3,4}; const together = array1 ++ array2; mem.eql(u32, &together, &[_]u32{1,2,3,4}) ``` |
| Pointer Dereference | ``` a.* ``` | * Pointers | Pointer dereference. | ``` const x: u32 = 1234; const ptr = &x; ptr.* == 1234 ``` |
| Address Of | ``` &a ``` | All types |  | ``` const x: u32 = 1234; const ptr = &x; ptr.* == 1234 ``` |
| Error Set Merge | ``` a || b ``` | * Error Set Type | Merging Error Sets | ``` const A = error{One}; const B = error{Two}; (A || B) == error{One, Two} ``` |

### Precedence

```
x() x[] x.y x.* x.?
a!b
x{}
!x -x -%x ~x &x ?x try
* / % *% *| ||
+ - ++ +% -% +| -|
<< >> <<|
& ^ | orelse catch
== != < > <= >=
and
or
= *= *%= *|= /= %= += +%= +|= -= -%= -|= <<= <<|= >>= &= ^= |=
```
