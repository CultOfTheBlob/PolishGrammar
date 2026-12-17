# Type Rules

In Polish, types can have arbitrary conditions attached to them that make
compile time guarantee about their underlying value.

```rs
let Natural :: type u64
```

Here, `Natural` is a type alias for `u64` so any `u64` is a `Natural` but not
any `Natural` is a `u64`. However, in mathematics zero is not a natural number so
an instance of `u64` that is `0` should not be of type `Natural`.

Polish can enforce this in the type system using the `where` keyword.

```rs
let Natural :: type u64 where @ > 0
// `@` is an alias for an instance of `u64`
```

This guarantees at compile time that any value of type `Natural` is a `u64` that
is greater than than zero. An instance of `Natural` can be created like so:

```rs
let someNumber: u64 = 12

// this line will result in a compile time error
// this is due to the type of `someNumber` being `u64`
// when `Natural` expects a `u64 where @ > 0`
let naturalNumber := Natural { someNumber }

let a: i32 = 4
let b: i64 = a

if let nat := someNumber > 0 then {
    // here the type of `nat` is `u64 where @ > 0`
    // that means we can now use it to instantiate a new `Natural`

    let naturalNumber := Natural { nat }
}
```

The type of `nat` can be specified like so:

```rs
let someNumber: u64 = 12

if let nat: u64 where @ > 0 = someNumber > 0 then {
    let naturalNumber := Natural nat
}
```

Note that type rules are stripped at compile time so they do not increase the
size of types.

Type rules are also applied to match expressions and loops that have gaurds.

```rs
let a: Maybe[i64] := Some::(4)

a match {
    Some(n) if n < 0 => (), // the type of n here is `i64 where @ < 0`
    None => ()
}

let Natural :: type i64 where @ > 0

let naturalNumbers := loop
        for i <- i64::Min..i64::Max
        if i > 0
    yield Natural { i }
```

These types also apply type conversions:

```rs
let i: int = 100000000

// this line will not compile:
let u := i<uint>

// however here:
if let i := i >= 0 then {
    // the type of `i` is `int where @ >= 0`
    // which means that it can fit into a `uint` without data loss
    // so this compiles:
    let u := i<uint>
}
```

Note that if an expected type is `i32 where @ > 0`, a value of type
`i32 where @ > 10` is accepted because the compiler treats `i32 where @ > 10` as
a subtype of `i32 where @ > 0`.

This is a porcedure that converts an `i64` into an `i8`:

```rs
proc smol(val: i64): Maybe[i8] -> {
    if let val := val < 127 && val > -128 then {
        return Some::(val<i8>)
    }

    return None::()
}
```
