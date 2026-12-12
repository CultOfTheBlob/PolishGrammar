# ADTs

## Product Types

Polish has no notion of a struct, however product types achieve the same
functionality with added benefits such as pattern matching. The `type` keyword
is used to create a new product type like so:

```polish
let Person :: type {
    name: String,
    age: u8,
}
```

Product types must be constant bindings so this is not allowed:

```polish
let Person := type {
    name: String,
    age: u8,
}
```

Here the type of `Person` is `Person`, its type can be specified but doing so is
useless.

```polish
let Person : Person : type {
    name: String,
    age: u8,
}
```

Product types can also be created like this:

```polish
let Vector4 :: type [4]f32
```

Here `Vector4` has four fields that can be accessed in various ways.

```polish
let vector := Vector4 { 1, 2, 3, 4 }

// xyzw, this is only supported for types with <= 4 fields
let fieldOne: f32 = vector.x
let fieldTwo: f32 = vector.y
let fieldThree: f32 = vector.z
let fieldFour: f32 = vector.w

// rgba, this is only supported for types with <= 4 fields
let fieldOne: f32 = vector.r
let fieldTwo: f32 = vector.g
let fieldThree: f32 = vector.b
let fieldFour: f32 = vector.a

// indexing
// note that these types cannot be indexed by variables and cannot be iterated
// if an out of bounds index is provided it will result in a compile time error
let fieldOne: f32 = vector.0
let fieldTwo: f32 = vector.1
let fieldThree: f32 = vector.2
let fieldFour: f32 = vector.3
```

These types also support swizzling.

```polish
let vector := Vector4 { 1, 2, 3, 4 }

let a: [2]f32 = vector.xy
let b: [2]f32 = a + vector.zw // { 4, 6 }
```

Notice that the types of `a` and `b` are `[2]f32`, the type of `vector` here is
`Vector` but it can also be of a broader type `[4]f32`.

```polish
let vector: [4]f32 = Vector4 { 1, 2, 3, 4 }
// however the opposite is not valid
let vector: Vector = { 1, 2, 3, 4 }
```

Initialization of a product type can also use the fields explicit or implicit
names like so:

```polish
let Person :: type {
    name: String,
    age: u8,
}

let person := Person { name = "John", age = 26 }

let Rgba :: type [4]f32

let color := Rgba { r = 255, g = 255, b = 255, a = 255 }
let color := Rgba { x = 255, y = 255, z = 255, w = 255 }
let color := Rgba { 0 = 255, 1 = 255, 2 = 255, 3 = 255 }
```

Note that in the previous examples `Vector4` and `Rgba` are not equivalent
types, however they can both be treated as a generic `[4]f32` if needed.

Product types can also be multi-dimensional.

```polish
let Matrix :: type [3, 3]f32

let matrix := Matrix {
    { 1, 2, 3 },
    { 4, 5, 6 },
    { 7, 8, 9 },
}

let a := matrix.2.3 // 6
```

## Newtypes

Polish supports the newtype pattern through defining product types like so:

```polish
let Age :: type u8

// `Age` can be instantiated like this:
let age := Age { 10 }
// or this:
let age: Age = 10
```

In the above example `Age` is a super-type of `u8`, so it can be passed where a
`u8` is expected, but a `u8` cannot be passed where an `Age` is expected.

## Sum Types

```polish
let Age :: type int

let vec := Vector4 { 1, 2, 3, 4 }
let vec : [2]f32 = vec.xy * vec.zw
```

Sum types are similar to enums in other programming languages like
[Odin](https://odin-lang.org/), however they can also store actual types like
the enums in [Rust](https://rust-lang.org/). a sum type can be created using the
`sum` keyword.

```polish
let Directions :: sum {
    North,
    East,
    South,
    West,
}
// note that like product types, sum types must also be constant bindings
```

an instance of this sum type looks like this:

```polish
let south := Direction.North

// when the type of a sum type is known,
// a shorthand can be used to refer to a specific instance of it
let west: Direction = .West

// the above code is unidiomatic, however this shorthand is useful in
// pattern matching (discussed in another section) and situations like below:
let mut changingDirection := Direction.North
changingDirection = .East
```

A sum type with types attached to its variants looks like this:

```polish
let Player :: sum {
    Dead,
    Alive: type { health: u8 },
}

let player := Player.Alive { health = 100 }
let health := player.health

// note that the below code is invalid and will result in a compile time error
let player := Player.Dead
let health := player.health
```

## Mixing Sum Types and Product Types

Here's an example of a basic player:

```polish
let PowerUp :: sum {
    None,
    Speed,
    Strength,
}

let PlayerData :: type {
    health: u8,
    position: [3]f32,
    powerUp: PowerUp,
}

let Player :: sum {
    Dead,
    Alive: PlayerData,
}

// this can also be composed into a single binding

let Player :: sum {
    Dead,
    Alive: type {
        health: u8,
        position: [3]f32,
        powerUp: sum { None, Speed, Strength }
    }
}

// this is an instance of `Player`
let player := Player.Alive {
    health = 100,
    position = { 0, 0, 0 }
    powerUp = .Strength
}
```
