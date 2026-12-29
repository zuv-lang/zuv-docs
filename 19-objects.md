---
title: Objects & obj Types
description: Deep dive into anonymous objects, shorthand fields, structured obj declarations, methods, self, static calls (::), new, and external methods.
group: Deep Dive
---

# Objects & `obj` Types

Zuv supports lightweight anonymous object literals as well as structured `obj` definitions with typed fields, methods, `self`, static calls, and external method attachment.

## Anonymous objects and shorthand

```zv
pt = { x: 12, y: 34 }
pt.x = 99

name = "Ada"
age = 30
user = { name, age }
```

## Structured `obj` definitions

Define typed fields, inline arrow or static methods, and shorthand method bindings:

```zv
obj User {
    name: str,
    age: num,
    fullLabel: ::str => { -> self.name },
    create: n, a => { -> User{ name: n, age: a } },
    arrowMethod: i => users[i],
    greet,
    hello: greet
}
```

## External method and property attachment

Attach new methods or function properties after declaring the `obj`:

```zv
User.bumpAge a: num {
    self.age = self.age + a
    -> self
}

User.sayBye = sayBye
```

## Instantiation forms and `new`

```zv
u0 = User{ name: "Alice", age: 30 }
u1 = new User{ name: "Alice", age: 28 }
u2 = new User("Bob", 35)
u3 = new User "Charlie", 42
u4 = new User()
u5 = new User({ name: "Alice", age: 28 }).save
u6 = User::create "Ada", 30
```

## Method calls

Zero-argument methods can be invoked without `()`, and static calls use `::`:

```zv
lbl = u2.fullLabel
User.add "Ada", 30, true, 1001
```

## Decorators and attributes on `obj`

```zv
@derive(Debug, Clone)
obj Point { x: num, y: num }

@LogClass
obj Service { name: str }
```

See also: [Destructuring & Spread](/docs/destructuring-and-spread/) and [Error Handling & Meta](/docs/error-handling-and-meta/).
