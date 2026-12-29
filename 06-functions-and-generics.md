---
title: Functions & Generics
description: Parenthesis-free and parenthesized functions, arrows, default/optional/rest parameters, multi-returns, and generics.
group: Language
---

# Functions & Generics

Functions in Zuv can be declared with or without parentheses, passed as values, written as concise arrows, and parameterized with generic type parameters `<T>`.

## Declarations and return types

- **Parenthesized declarations** use a single colon (`:`) for return types.
- **Parenthesis-free declarations** use a double colon (`::`) for return types.

```zv
// Parenthesized
add(a: num, b: num): num {
    -> a + b
}
sayHello(): void {
    lg "sayHello() invoked"
}
addNoTypes(a, b) {
    -> a + b
}

// Parenthesis-free
addPF a: num, b: num :: num {
    -> a + b
}
sayFree :: void {
    lg "sayFree invoked"
}
factorial n {
    if n <= 1 { -> 1 }
    -> n * factorial (n - 1)
}
```

Both `->` and `ret` return values, and functions can return multiple values unpacked via destructuring:

```zv
divmod a, b {
    -> qVal, rVal
}
q, r = divmod 10, 3

makePair<T, U>(x: T, y: U): [T, U] {
    ret [x, y]
}
```

## Calls and first-class functions

Parentheses are optional at call sites. Zero-argument functions can be invoked bare or with `()`, and functions can be assigned to variables:

```zv
r1 = add(10.5, 20.25)
r2 = addPF 3.45, 2.73
sayFree
w = workerTask()

alias = double
lg alias 21
```

## Default, optional, and rest parameters

```zv
print_user_default user: User, type: str='default' {
    lg type
}
print_user_optional user: User, type?: str {
    lg type
}
print_user_optional_without_type user, type? {
    lg type
}
print_user_optional_with_default user, type ='default' {
    lg type
}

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
```

## Arrow functions and lambdas

```zv
double n => n * 2
getAnswer => 42
greet name :: str => { -> "hi " + name }

multi a, b =>
    c = a * 2
    -> c + b

createUser name, age, role => {
    name: name,
    age: age,
    role: role,
    isActive: true
}

doubleFn = x => x * 2
addFn = (a, b) => a + b
variadic = ...args => {
    lg args.len
}
```

## Generics

Generic functions use angle brackets `<T>` / `<T, U>` with optional explicit type arguments at call sites:

```zv
identity<T> x: T :: T {
    -> x
}
v1 = identity<num> 777
v2 = identity 777

identity2<T>(x: T): T {
    -> x
}
v3 = identity2<num>(777)

pair<T, U>(x: T, y: U): [T, U] {
    ret [x, y]
}
```
