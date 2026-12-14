# Control Flow

## Conditional Expressions

```rust
let powerLevel := 8999

if powerLevel > 9000 then {
    println("ITS OVER NINE THOUSAND!!!")
}
else if then powerLevel <= 9000 && powerLevel > 4000 then {
    println("Ok you can fight nappa")
}
else println("well this is a bit awkward..")

// the above code is valid, however since if conditions are expressions,
// it can be better written as such

let response := if powerLevel > 9000 then {
    "ITS OVER NINE THOUSAND!!!"
}
else if then powerLevel <= 9000 && powerLevel > 4000 then {
    "Ok you can fight nappa"
}
else "well this is a bit awkward.."

println(response)
```

Conditional Expressions can match to patterns like so:

```rust
let maybeString: Maybe[String] = Some::("this is a string")

if let Some(s) := maybeString then {
    println(@s"whoa the string was: $s")
}

// here the type of `s` is `Some[String]`. it can be specified like so:
if let Some(s): Some[String] = maybeString then {
    println(@s"whoa the string was: $s")
}
```

Patterns can also have else conditions.

```rs
let either: Either[String, int] = Right::(4)

if let Left(s) := either then {
    println(@s"the string was $s")
} else if let Right(i) := either then {
    println(@s"the integer was $i")
}
// in this specific scenarion using a `match` would be better

// however else conditions can be used for early returns like so:
proc stringLength(in: Maybe[String]): int -> {
    let Some(string) := in else {
        return 0
    }

    string len
}

// this is more readable than something like this:
proc stringLength(in: Maybe[String]): int -> {
    if let Some(string) := in then {
        return string len
    }

    0
}
```

## Loops

Here is a basic for loop that loops 10 times:

```rust
loop for i <- 0..10 do println(i)
// the expression p <- e generates a binding of p for each iteration of e
```

A loop can have multiple "for generators" over various bindings:

```rust
let Width :: 1920
let Height :: 1080

loop
    for x <- Width
    for y <- Height
do println("position: [$x $y]")
```

Loops can also contain guards:

```rust
loop
    for i <- 1..10
    if i % 2 == 0
do println(i)
```

Generators are not required in a loop.

```rust
loop do println("This is an infinite loop")
// the above loops infinitely
// gaurds can be added like so:

loop if !shouldTerminate do //---
```

Thus Polish has no while keyword.

Loops can also be expressions that yield values by replacing the `do` keyword
with the `yield` keyword.

```rust
let divisableBySix := loop
        for i <- 1..=36
        if i % 2 == 0 && i % 3 == 0
    yield i

divisableBySix // 6, 12, 18, 24, 30, 36
```

Polish also supports breaking out of a loop prematurely with the `break`
keyword, `break` must return a something if used within a loop expression. Note
that there is now `continue` keyword in Polish as its functionality can be
achieved more concisely with guards.

```rust
 let value := loop for i <- 1..100 yield {
    if i == 16 then break "Ah thats my favorite number thats far enough"
    i.toString()
} // "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14",
  // "15", "Ah thats my favorite number thats far enough"
```

A loops "for generators" can also have tags that `break` can target specifically
like this:

```rust
loop
    :outer for i <- 10
    :inner for j <- 10
do if i == 5 then break :outer
// this breaks out of both the loops completely

// this also works for nested loops

loop :outer for i <- 10 do {
    // do some stuff

    loop :inner for j <- 10 do {
        if i == 5 then break :outer
    }
}
```

## Defer

the `defer` keyword defers the line execution of an expression until the end of
the scope its in.

```rust
{
    println("start of scope")
    defer println("1")
    defer println("2")
    defer println("3")
    println("end of scope")
}
// prints:
// "start of scope"
// "end of scope"
// "3"
// "2"
// "1"
```

## When

A `when` is a compile time version of `if`:

- Each condition must be a constant expression.
- The statements within a branch do not create a new scope
- The compiler only checks the code for expression in the first `true` condition
- `when` statements are allowed at file scope

## Pattern Matching

The `match` keyword in Polish is very versatile, however, in its simplest use
case it can work like a switch in other languages.

```rust
let day: String = i match {
    0 => "Sunday",
    1 => "Monday",
    2 => "Tuesday",
    3 => "Wednesday",
    4 => "Thursday",
    5 => "Friday",
    6 => "Saturday",
    _ => "invalid day" // matches must be exhaustive so if all cases are not covered,
                       // a default case must be provided.
                       // Removing this line would result in a compile time error
}
// the _ in the default case is simply a binding that throws the value away,
// if you need access to the value it can be bound to another name

let day: String = i match {
    0 => "Sunday",
    1 => "Monday",
    2 => "Tuesday",
    3 => "Wednesday",
    4 => "Thursday",
    5 => "Friday",
    6 => "Saturday",
    day => @s"$day is invalid"
}
// note that matches are expressions and all branches
// must evaluate to the same type

let a := i match {
    0 => "Zero",
    i => i
} // this is invalid as i is an `int` and "Zero" is a `String`

// however this is valid:
let a: String | int = i match {
    0 => "Zero",
    i => i
} // Here this bindings type is specified to be an anonymous union of either
  // `String` or `int`, the compiler does not try to infer this
  // to avoid unintended behaviour.

// note that bindings defined in match expressions
// cannot shadow constants that are in scope
let N :: 42
let a := i match {
    0 => println("1"),
    1 => println("2"),
    N => println("42"), // this case matches when i == N
    n => println(@s"You gave me: $n")
}

// match expressions can also include guards like loops
let a := i match {
    1 => println("one, a lonely number"),
    x if x == 2 || x == 3 => println("two’s company, three’s a crowd"),
    x if x > 3 => println("4+, that’s a party"),
    _ => println("i’m guessing your number is zero or less")
}

// multiple patterns can be grouped into one case
let a := i match
  1 | 3 | 5 | 7 | 9 => println("odd"),
  2 | 4 | 6 | 8 | 10 => println("even"),
  _ => println("some other number")
```

That was the basic syntax of the `match` keyword, however its only use is not to
match over numbers. Any type that implements the `Ordered` [trait](Traits.md)
can be matched with a `Range` like so:

```rust
let a := i match {
    a @ 0..9 => println(@s"0-9 range: $a"),
    b @ 10..19 => println(@s"10-19 range: $b"),
    c @ 20..29 => println(@s"20-29 range: $c"),
    _ => println("This is an unsolved computer science problem")
} // notice that Polish supports `@` bindings,
  // they allow you to define a binding matched to a specific pattern
  // and use it later
```

Any type that implements the `Deconstruct` trait can also be matched. These
types implement `Deconstruct` automatically:

- [product types][adts] can be deconstructed into tuples
- [sum types][adts] can be matched based on their variants and the data they hold
- [anonymous unions][union] can be matched based on their types
- [sealed traits][traits] can be matched based on the objects that implement them

[traits]: Traits.md
[adts]: ADTs.md
[union]: UnionAndIntersectionTypes.md

Here are a few examples:

```rust
let Player :: sum {
    Dead,
    Alive: type {
        health: u8,
        position: [3]f32,
        powerUp: sum { None, Speed, Strength }
    }
}

let player := Player.Alive {
    health = 100,
    position = { 0, 0, 0 }
    powerUp = .Strength
}

player match {
    .Dead => println("player has a skill issue"),
    .Alive(_, _, .None) => println("player got gud"),
    .Alive(_, _, .Speed | .Strength) => println("powerups are cheating!!!"),
    .Alive(health, _, _) if health < 10 => println("I'm at the edge of my seat"),
    .Alive(_) => println("I can't think of more things to say")
}
```

```rust
let Direction :: sum {
    North,
    East,
    South,
    West,
}

let overcomplicatedUnion: String | int | Either[Direction, Array[int]] = Right::(Array::(1, 2, 3))

overcomplicatedUnion match {
    s: String => println(@s"Sonic says: $s"),
    i: int => println(@s"this is bad joke number: $i"),
    Left(.North) => println("if we keep going north we're gonna fall of the edge of the earth"),
    Left(.East) => println("if we keep going north we're gonna fall of the edge of the earth"),
    Left(.South) => println("if we keep going north we're gonna fall of the edge of the earth"),
    Left(.West) => println("if we keep going north we're gonna fall of the edge of the earth"),
    Right(array) => println(@s"oooh scary numbers: $array")
}
```
