# Type Conversion

## Implicit

All [primitives](Primitives.md) that can be converted to a another larger
primitive without data loss are converted implicitly.

```polish
bool -> b8 -> b16 -> b32 -> b64

i8 -> i16 -> i32 -> i64
u8 -> u16 -> u32 -> u64

f16 -> f32 -> f64

complex32 -> complex64 -> complex128

quaternion32 -> quaternion64 -> quaternion128
```

## Explicit

These type conversions can also be done explicitly using the `<>` syntax like so:

```polish
let a: i32 = 16
let b: i64 = a<i64>
```

This explicit conversion also works between any `A` and `B` where `A: Into[B]`.

```polish
let a: A = //---
let b: B = A<B>
// the above is just syntactical sugar for this:
let b: B = A into[B]
```

If a conversion might fail, meaning that given `A` and `B` `A: TryInto[B]`. it
can be denoted with a `?` like so:

```polish
let a: A = //---
let b: B = A<?B>
// the above is just syntactical sugar for this:
let b: B = A tryInto[B]
```
