---
title: Numbers & BigInt
description: Deep dive into num, float, f32, fixed-width integers (i8–u128), number bases, scientific notation, NaN/Infinity, BigInt, and casts.
group: Deep Dive
---

# Numbers & BigInt

Zuv supports general floating-point numbers, explicit fixed-width signed and unsigned integers, alternate bases, scientific notation, IEEE 754 special values, and arbitrary-precision `BigInt`.

## Numeric types

| Category | Types |
| :--- | :--- |
| General | `num`, `int`, `float`, `f32` |
| Signed integers | `i8`, `i16`, `i32`, `i64`, `i128` |
| Unsigned integers | `u8`, `u16`, `u32`, `u64`, `u128` |
| Byte | `byte` |

```zv
a: i8 = 42
n64: i64
f: f32 = 1.5
x = 100.1
```

`typ` reports the exact runtime type string (`"num"`, `"i8"`..`"u128"`, `"f32"`, `"bigint"`).

## Number bases

Hexadecimal, binary, and octal literals accept both lowercase and uppercase prefixes:

```zv
h1 = 0xFF
h2 = 0X10
b1 = 0b1010
b2 = 0B1111
o1 = 0o755
o2 = 0O10
```

## Scientific notation

```zv
s1 = 123e2
s2 = 1.5e2
s3 = 10e+3
s4 = 5e-1
s5 = 1E3
```

## Special float values (`nan`, `Infinity`)

```zv
notANum = nan
posInf = Infinity
negInf = 0 - Infinity
```

## Arbitrary-precision `BigInt`

Use the `n` suffix or the `BigInt` constructor:

```zv
b1 = 123n
b2 = 1234567890123456789012345n
b3 = BigInt "123"
b4 = BigInt 456
lg typ b1 // "bigint"
```

## Casting (`as`) and layout size (`size`)

```zv
i = 3.7 as i32
p = 0 as *byte
back = 9.9 as i32 as num

sb = size byte
si = size i64
sp = size ptr
```

## Related standard library

See [Math (`mth`)](/docs/std-math/) for rounding, trigonometry, powers, logarithms, constants, and random numbers.
