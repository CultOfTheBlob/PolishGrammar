# Procedure Literals

Procedure literals are anonymous procedures that can be passed to other
procedures and assigned to let bindings.

```polish
proc apply(x: int, f: int -> int): int -> f(x)
// this procedure takes an argument `f`,
// the type of which is a procedure that takes an int and returns an int
// `f` can be used like any othe procedure within the the body of `apply`

// calling `apply` looks like this:
let a := apply 4 (x: int): int -> x * 2 // 8

// here the compiler can the type of x and the return type of the procedure
// so they can be removed:
let a := apply 4 (x) -> x * 2 // 8

// the parenthesis can also be removed as there is only a single argument:
let a := apply 4 x -> x * 2 // 8

// since the body is simply calling a procedure on the single parameter
// passed into it, the name x can also be removed and simplified to this:
let a := apply 4 _ * 2 // 8
// since the compiler knows `_` can only be the one argument of type `int`
// passed into the procedure it can infer all of this information

// this procedure literal can also be extracted into a seperate let binding,
// however this means the compiler can no longer infer any information about it
// this is best for longer more complicated procedure literals:
let f := (x: int): int -> x * 2
let a := apply 4 f // 8

// the type of `f` can be manually supplied to regain the simpler syntax:
let f : int -> int = _ * 2
let a := apply 4 f // 8
// however it is always better to write out a procedure literals full signature
// when it is assigned to a let binding
```

Note that the compiler tries to infer the type of an expression as a procedure
literal, only as a last resort. For example:

```polish
(x) -> x * 2
// this expression is only evaluated as a procedure literal if
// it is being passed to a binding that expects one
// otherwise it is evaluated as calling the `->` procedure of `x` and
// passing `x * 2` as its first parameter
// in this case that would construct a tuple
```

Procedure literals support all the syntax that procedures do like so:

```polish
let f: Alloc ?= (take sole String, mut Array) -> Maybe[[2]f32 | [2]i32] = //---
// this procedure takes a contextual parameter of type `Alloc`
// it takes the `sole` reference to a `String` that will be invalid after its execution
// it takes a mutable reference to an `Array`
// and returns a type that contains two `f32`'s or two `i32`'s, or returns nothing
// I have no idea what this procedure does, but it definitely does something

// note that procedure literals do not support having `self` as an argument
// as they cannot be defined on a type
```

Note that procedures that conform to the signature of an expected procedure
literal can be passed in instead, for example:

```polish
proc apply(x: int, f: int -> int): int -> f(x)

proc f(x: int): int -> x * 2

let a := apply 4 f // 8
```
