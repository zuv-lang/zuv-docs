---
title: Strings (str)
description: Reference for Zuv's std/str module — .len, .contains, .sub, .slice, .chr, .concat, .eq, indexing, and templates.
group: Standard Library
---

# Strings (`std/str`)

Import with `imp str`.

## Methods & properties

| Member | Example | Description |
| :--- | :--- | :--- |
| `.len` | `text.len` | String length |
| `.contains` | `text.contains "Zuv"` | Substring presence check |
| `.sub` | `text.sub 6, 3` | Substring `(start, len)` |
| `.slice` | `text.slice 0, 5` | Slice `(start, end)` |
| `.chr` | `text.chr 0` | Character at index |
| `.concat` | `text.concat " - Fast"` | Return concatenated string |
| `.eq` | `text.eq "Hello"` | String equality check |

## Full example

```zv
imp str

text = "Hello Zuv Standard Library"

l1 = text.len
has1 = text.contains "Zuv"
s1 = text.sub 6, 3
sl1 = text.slice 0, 5
c1 = text.chr 0
c2 = text.chr 6
res1 = text.concat " - Fast"
match1 = text.eq "Hello Zuv Standard Library"
mismatch = text.eq "Other String"

// Bracket indexing
greeting = "hello"
char0 = greeting[0]
char1 = greeting[1]

// Template literals, multiline, and interpolation
quoted = `He's often called "Johnny"`
multi = `Line 1
Line 2
Line 3`
dog = "bulldog"
age = 4
interp = `The quick brown fox jumps over the lazy ${dog} of age ${age + 1}`

// Uninitialized string defaults to nil
newstr
if newstr == nil {
    prnt "newstr is nil"
}
newstr = "Hello Zuv"
prnt newstr
```

See also: [Strings & Templates Deep Dive](/docs/strings/).
