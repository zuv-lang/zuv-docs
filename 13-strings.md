---
title: Strings & Templates
description: Deep dive into string literals, template interpolation, multiline strings, indexing, implicit coercion, symbols, nil, and und.
group: Deep Dive
---

# Strings & Templates

Strings in Zuv support double quotes, single quotes, multiline backtick templates, expression interpolation, bracket indexing, and fluent dot methods.

## Literal forms

```zv
dbl = "Hello Zuv"
sgl = 'default'
quoted = `He's often called "Johnny"`

multi = `Line 1
Line 2
Line 3`
```

## Template interpolation (`${...}`)

Any expression can be interpolated inside backticks:

```zv
dog = "bulldog"
age = 4
interp = `The quick brown fox jumps over the lazy ${dog} of age ${age + 1}`
label = `name: ${u.name}`
```

## Implicit `str + num` coercion

Concatenating a string and number with `+` coerces automatically in either order:

```zv
a = "Hello " + 2000000
b = 5 + " cats"
```

## Bracket indexing and length

```zv
greeting = "hello"
ch0 = greeting[0]
ch1 = greeting[1]
len = greeting.len
```

## Interned symbols (`sym`)

Symbols create unique interned string identifiers:

```zv
k = sym "key"
lg typ k // "sym"
```

## `nil` vs `und`

Uninitialized variables default to `nil`. `nil` and `und` are distinct values (`u != n`) and both are falsy:

```zv
newstr
if newstr == nil {
    prnt "newstr is nil"
}
```

## Related standard library

See [Strings (`std/str`)](/docs/std-str/) for `.len`, `.contains`, `.sub`, `.slice`, `.chr`, `.concat`, and `.eq`.
