---
title: Types & Operators
description: Primitives, integer widths, BigInt, symbols, type aliases, unions, intersections, enums, casts, and every operator in Zuv.
group: Language
---

# Types & Operators

Zuv is statically typed with type inference, explicit width integers, unions, intersections, enums, and modern safety operators.

## Primitive and special types

| Category | Types |
| :--- | :--- |
| General numeric | `num`, `int`, `float`, `f32` |
| Signed integers | `i8`, `i16`, `i32`, `i64`, `i128` |
| Unsigned integers | `u8`, `u16`, `u32`, `u64`, `u128` |
| Text & logic | `str`, `bool` (`true`, `false`) |
| Memory & pointers | `byte`, `ptr`, `*byte`, `*num` |
| Special | `void`, `any`, `nil`, `und` |

`nil` and `und` are distinct (`u != n`) and both are falsy.

## Number literals

```zv
dec = 42
flt = 3.14159

// Bases
hex = 0xFF
hexUpper = 0X10
bin = 0b1010
binUpper = 0B1111
oct = 0o755
octUpper = 0O10

// Scientific notation
s1 = 123e2
s2 = 1.5e2
s3 = 10e+3
s4 = 5e-1
s5 = 1E3

// Special floats
bad = nan
posInf = Infinity
negInf = 0 - Infinity

// Arbitrary-precision BigInt
big1 = 123n
big2 = 1234567890123456789012345n
big3 = BigInt "123"
big4 = BigInt 456
```

## Typed declarations and symbols

```zv
a: i8 = 42
newvari64: i64
numbers: num[] = [1, 2, 3]
user: User = { name: "Rohit", age: 25 }
matrix: Matrix[][] = [[10, 20]]

k = sym "key"
lg typ k // "sym"
```

## Type aliases, unions, intersections, and tuples

Both `typ` and `type` declare type aliases:

```zv
typ Address = {
    city: str
    zip: num
}
typ Matrix = num | i8 | bool | str | Address
typ Skill = [str]
typ Grid = [[str, str], [num, num]]

type User = Named & Aged
type UserWithId = Named & Aged & { id: num }
```

## Type inspection (`typ`) and casts (`as`)

```zv
lg typ "text"      // "str"
lg typ (1 == 1)    // "bool"
lg typ 42          // "num"

n = 3.7 as i32
p = 0 as *byte
roundtrip = 9.9 as i32 as num
```

## Enums

```zv
enum Status {
    Pending,
    Active,
    Archived
}

s = Status.Active
// typ Status == "obj", typ Status.Active == "i8", Status.Pending == 0
```

## Complete operator reference

| Category | Operators | Notes |
| :--- | :--- | :--- |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**` | `**` is right-associative (`2 ** 3 ** 2 == 512`); `+` coerces `str + num` |
| Inc / Dec | `++`, `--` | Prefix and postfix (`x++`, `++x`, `x--`, `--x`) |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `\|=`, `^=` | Direct `=` declares mutable binding unless `UPPER_CASE` |
| Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=` | `==`/`!=` are strict across types (except `bool` with `0`/`1`) |
| Logical | `&&`, `\|\|`, `!`, `and`, `or`, `not` | Both symbol and word forms supported |
| Bitwise | `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>` | Logical right shift with `>>>` |
| Conditional | `cond ? thenVal : elseVal` | Right-associative |
| Nullish | `??` | Triggers only on `nil` or `und` (right-associative) |
| Optional chaining | `?.`, `?.[ ]` | Returns `nil` when receiver is `nil`/`und` or out of bounds |
| Spread / rest | `...` | Arrays, objects, and rest parameters |
| Borrow / pointer | `&`, `&let`, `*` | Immutable borrow, mutable borrow, dereference |
| Layout size | `size byte`, `size i64`, `size ptr` | Byte size of type |

```zv
a = nil ?? 42
b = und ?? 7
c = nil ?? nil ?? 3

id = user?.profile?.id
item = list?.[0]

tier = score >= 90 ? "gold" : score >= 75 ? "silver" : "bronze"
```
