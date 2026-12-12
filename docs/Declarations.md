# Declerations

The `let` keyword declares a new binding.

```polish
let constantValue :: 4 // this can be a constant
let value := 'a' // an immutable value
let mut mutableValue := false // a mutable value
```

The `let` keyword is also used to declare sum types and product types. The type
of a `let` binding can be specified as such:

```polish
let x : i32 : 4 // this is a constant 32-bit integer
let str: String = "Hello, world" // this is an immutable string
```

Types can be inferred by the compiler, but it is recommended to add them
manually when it may not be obvious by the bindings value.

If a binding is left unassigned, `let` bindings will use the types `Default`
value. If the type does not implement `Default` this will lead to a compile time
error.

```polish
let x: i32 // 0
let y: bool // false
let z: f32 // 0.0
let z: String // ""
```

the `Default` [trait](Traits.md) is implemented for all primitives and all
product types where all the fields implement default.

Multiple `let` bindings can be grouped together so long as they are all of the
same type.

```polish
let x, y := 3, 4 // x and y are both integers
let z, w := 2.8, "hello" // ERROR: z and w are not of the same type
let a, b: String // a and b are both an empty string
```

## Shadowing bindings

`let` bindings can be shadowed, this is preferred over declaring mutable bindings.

```polish
let x := 0
let x := "hello" // this is valid code

let y := 8
let y := y * 2 // shadowing a binding like this is preferred
               // over declaring mutable bindings

let mut y := 0
y = y * 2 // this is unidiomatic
```
