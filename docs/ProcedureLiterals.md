# Procedure Literals

Procedure literals are anonymous procedures that can be passed to other
procedures and assigned to let bindings.

```rust
proc apply(x: int, f: int -> int): int -> f x
// this procedure takes an argument `f`,
// the type of which is a procedure that takes an int and returns an int
// `f` can be used like any othe procedure within the the body of `apply`

// calling `apply` looks like this:
let a := apply 4 (x: int): int -> { x * 2 } // 8
// note that braces are required for the body of procedure literals to avoid ambiguity

// here the compiler can infer the type of x and the return type of the procedure
// so they can be removed:
let a := apply 4 (x) -> { x * 2 } // 8

// since the body is simply calling a procedure on the single parameter
// passed into it, the name x can also be removed and simplified to this:
let a := apply 4 [_ * 2] // 8
// since the compiler knows `_` can only be the one argument of type `int`
// passed into the procedure it can infer all of this information
// note that simplified procedure literals like this require parenthesis to avoid ambiguity


// this procedure literal can also be extracted into a seperate let binding,
// however this means the compiler can no longer infer any information about it
// this is best for longer more complicated procedure literals:
let f := (x: int): int -> { x * 2 }
let a := apply 4 f // 8

// the type of `f` can be manually supplied to regain the simpler syntax:
let f: int -> int = [_ * 2]
let a := apply 4 f // 8
// however it is always better to write out a procedure literals full signature
// when it is assigned to a let binding
```

Procedure literals support all the syntax that procedures do like so:

```rust
let f: (take sole String, mut Array) ?= Alloc -> Maybe[[2]f32 | [2]i32] = ???
// this procedure takes the `sole` reference to a `String` that will be invalid after its execution
// it takes a mutable reference to an `Array`
// it takes a contextual parameter of type `Alloc`
// and returns a type that contains two `f32`'s or two `i32`'s, or returns nothing
// I have no idea what this procedure does, but it definitely does something

// note that procedure literals do not support having `self` as an argument
// as they cannot be defined on a type
```

Note that procedures that conform to the signature of an expected procedure
literal can be passed in instead, for example:

```rust
proc apply(x: int, f: int -> int): int -> f x

proc f(x: int): int -> x * 2

let a := apply 4 f // 8
```

## Closures

Procedure literals can also act as closures and capture values. To capture a
value it must be specified like so:

```rs
let j := 4
let f := |j| (i: int): int -> { i * j }
```

Here since `j` implements `Copy` its value is copied and used in the closure.

```rs
let s := "Hello, world!"
let f := |s| (): int -> { s len }
```

Here since `s` implements `Ref` a reference to its underlying value is copied
and used in the closure. So if `s` is mutated the closure will reflect that.

```rs
let mut s := "Hello, world!"
let f := |s| (): int -> { s len }

f() // 13
s = "Thirteen is a below average number"
f() // 34
```

If `f` needs to mutate `s` it can capture a mutable reference to `s` like so:

```rs
let s := "Hello, world!"
let f := |mut s| (): int -> {
    s = "some string"
    s len
}

s len // 13
f()   // 11
s len // 13
```

Closures must always be called with parenthesis as they rely on external state.
A procedure literal can be marked as a closure like so:

```rs
proc call(f: |_| () -> int): int -> { f() }

let mut s := "Hello, world!"
let f := |s| (): int -> { s len }

call f // 13
s = "Thirteen is a below average number"
call f // 34
```

Procedure literals are treated as subtypes of closures so they can be passed
where a closure is expected.
