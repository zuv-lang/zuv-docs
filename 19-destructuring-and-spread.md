---
title: Destructuring, Spread & Rest
description: Deep dive into object/array/multi-return destructuring, spread syntax on arrays and objects, and rest parameters.
group: Deep Dive
---

# Destructuring, Spread & Rest

Zuv makes unpacking objects, arrays, and multi-return values concise, and supports `...` for both spreading and variadic rest parameters.

## Object and array destructuring

```zv
u = { name: "Ada", age: 30 }
{ name, age } = u

coords = [12, 34]
[x, y] = coords
```

## Multi-value return unpacking

Functions can return multiple values separated by commas:

```zv
divmod a, b {
    -> qVal, rVal
}

q, r = divmod 10, 3
```

## Spread syntax (`...`)

Spread works in both array and object literals. Spreading `nil` inside an array is safe:

```zv
other = [3, 4]
combined = [1, 2, ...other, 5]
safe = [9, ...nil]

admin = { ...user, role: "admin" }
```

## Rest parameters (`...params`)

Collect extra call arguments into an array inside functions or lambdas:

```zv
sumAll ...nums {
    total = 0
    fr n of nums {
        total = total + n
    }
    -> total
}

sumPref a, ...rest {
    acc = a
    fr n of rest {
        acc = acc + n
    }
    -> acc
}

variadic = ...args => {
    lg args.len
}
```
