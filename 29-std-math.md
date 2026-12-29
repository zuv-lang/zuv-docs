---
title: Math (mth)
description: Reference for Zuv's built-in math intrinsics (mth / Math / bare) — rounding, sqrt/pow, trig, logs, rand, and constants.
group: Standard Library
---

# Math (`mth` / `Math`)

Math intrinsics are available bare or via the `mth.` prefix.

## Functions

| Category | Functions |
| :--- | :--- |
| Rounding & sign | `abs`, `ceil`, `floor`, `round`, `trunc` |
| Powers & roots | `sqrt`, `pow` |
| Bounds | `max`, `min` |
| Trigonometry | `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2` |
| Logs & exp | `log`, `exp` |
| Random | `mth.rand` (returns value in `[0, 1)`) |

## Constants

- `PI` / `mth.PI` / `Math.PI`
- `E` / `mth.E`
- `mth.SQRT2`

## Example

```zv
a1 = abs -42
a2 = mth.abs -15.5
c1 = ceil 3.2
f1 = floor 3.8
r1 = round 3.6
t1 = trunc -3.9

s1 = sqrt 16
s2 = mth.sqrt 25
p1 = pow 2, 3
p2 = mth.pow 3, 2

mx = max 10, 20
mn = mth.min 5, 3

sn = sin 0
cs = cos 0
tn = tan 0
asn = asin 0
acs = acos 1
atn = atan 0
atn2 = atan2 0, 1

l1 = log 1
e1 = exp 0
rnd = mth.rand
```

See also: [Numbers & BigInt Deep Dive](/docs/numbers/).
