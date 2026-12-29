# Procedures

Procedures in Polish are similar to functions or methods in other languages,
however their access to various features of the language is very tightly
controlled by their signature. A procedure can be defined using the `proc`
keyword like so:

```rs
proc returnEight(): int -> 8
// note that this procedure has no return statement
// the last line in a procedure is always implicitly returned in Polish
// this procedure can be called like so:
let a := returnEight // 8
// note that since this procedure takes no arguments and produces no side effects,
// parenthesis must be omitted at the call site
```

A procedure that takes parameters can be written like so:

```rs
proc plusTwo(x: int): int -> x + 2
// this procedure can be called like so:
let a := plusTwo 6 // 8
// note that since this procedure only takes a single parameter and
// produces no side effects, parenthesis must be omitted at the call site

// if a procedure takes multiple parameters and produces no side effects like so:
proc add(x: int, y: int): int -> x + y
// it can be called like so:
let a := add 4 12
// differentiating between procedures that do and dont produce
// side effects is always explicit in Polish
```

Procedures can span multiple lines like so:

```rs
proc doMath(x: int, y: int): int -> {
    let x := x * 2
    let y := y - 4
    x + y
}
// note that since everything in Polish is an expression
any other expression can also be passed in as the body of a procedure

let a := doMath 4 12 // 16
// explicitly naming arguments of procedures is also valid like this:
let a := doMath (x = 4) (y = 12)
```

## Optional Parameters

parameters of a procedure can have default values, making them optional at the
call site.

```rs
proc maybeDouble(x: int, y: int, double: bool = false): int -> if double then
  (x + y) * 2 else x + y

// note that the type of optional arguments cannot be inferred,
// this is to insure readability

let a := maybeDouble 4 12 // 16
let aButDoubled := maybeDouble 4 12 true // 32
```

## Mutable Parameters

Procedure parameters, just like [let bindings](Declarations.md), are immutable
by default. A mutable parameter must be denoted explicitly with the `mut`
keyword.

```rs
proc double(x: mut int): nothing -> x *= 2
// note that expressions like the body of this procedure return `nothing`
// `nothing` is similar to the `void` keyword in other languages,
// except that `nothing` is an actual type

let mut x := 8
double(x)
x == 16 // true
// note that since double produces side effects, namely mutating x,
// all of its parameters must be placed in parenthesis
// if double had multiple parameters they would be comma seperated,
// and their names could also be given explicitly
// for example:

proc mutableAdd(x: mut int, y: mut int): nothing -> x = x + y

let mut x := 8
mutableAdd(x, y = 8)
x == 16 // true
```

## Side Effects

Procedures that cause side effects, such as IO operations, must explicitly
mention that in their signature. This is achieved using context parameters,
these are parameters that are not explicitly given to a procedure but must be
contextually available at its call site. To make this more clear, here's the
signature for the `println` procedure:

```rs
proc println[T <: ToString](arg: T)(using Io): nothing -> ???
// println requires that an instance of Io is
// available in the context of its call site

// this means that the below code is invalid:
proc myPrint(s: String): nothing -> println(s)
// this results in a compile time error because
// there is no given instance of Io in this procedures scope

// to solve this we can modify its signature to this:
proc myPrint(s: String)(using Io): nothing -> println(s)
// now this compiles
```

Some other context parameters that are used to control side effects throughout
the standard library are:

```rs
Io     // reading and writing to the standard inputs and outputs of the program
Fs     // reading from and writing to files in the filesystem
Alloc  // allocating and dealocating memory, specificly for instantiating objects
Thread // creating and manipulating threads on the cpu
Async  // performing asynchronous operations
```

All of these types implement `Effect`. Any procedure that takes a subtype of
`Effect` as a parameter is considered impure. The `Effect` trait has no
members and is simply a marker trait.

## Variadic Parameters

Procedures in Polish support variadic parameters using the `..` syntax like so:

```rs
proc doubleAll(xs: ..int): Array[int] -> for x <- xs yield x * 2

let a := doubleAll (1) (2) (3) // Array(2, 4, 6)
```

Variadic arguments are `Iterable` and can be implicitly deconstructed from any
other `Iterable`. If a procedure has multiple variadic parameters, or a mix of
variadic and other parameters, it would look like this:

```rs
proc doSomethingReallyComplicated(
    a: int,
    bs: ..int,
    c: int,
    ds: ..int,
): int -> ???

let x := doSomethingReallyComplicated (0) (1, 2, 3) (4) (5, 6, 7)

// if this procedure also produces side effects:
proc doSomethingEvenMoreComplicated(
    a: int,
    bs: ..int,
    c: int,
    ds: ..int,
)(using Io): nothing -> ???

// it can be called like so:
doSomethingEvenMoreComplicated(0, (1, 2, 3), 4, (5, 6, 7))
// notice that in both examples the variadic arguments are provided as
// tuples that are implicitly deconstructed
```

## Procedure Overloading

Polish supports procedure overloading like so:

```rs
proc add(x: i32, y: i32): i32 -> x + y
proc add(x: f32, y: f32): f32 -> x + y

let a: i32 = add(3 + 5) // 8
let a: f32 = add(2.5 + 5.5) // 8
// however in this specific case its better to use generics
```

So long as their input parameters are different. multiple procedures can have
the same name.

## Methods

A method in Polish, is simply a procedure that takes an instance of the type it
is defined on, as its first parameter.

```rs
let Vector3 :: type [3]f32

impl Vector3 {
    proc add(self, rhs: Vector3): Vector3 -> Vector3 {
        self.x + rhs.x
        self.y + rhs.y
        self.z + rhs.z
    }
}

// it can then be used like so:
let vecOne := Vector3 { 1, 2, 3 }
let vecTwo := Vector3 { 4, 5, 6 }

let vecThree := vecOne add vecTwo // Vector3 { 5, 7, 9 }
// note that this method is called like a normal pure procedure,
// except the `self` argument must be passed behind it

// this is not valid:
let vecThree := add vecOne vecTwo

The `self` parameter can also be mutable like so:
impl Vector3 {
    proc double(mut self): Vector3 -> {
        self.x *= 2
        self.y *= 2
        self.z *= 2
    }
}

let mut vec := Vector3 { 1, 2, 3 }
vec.double()
// note that since this method produces side effects, calling it looks like this
// the same applies to methods that take context parameters

vec // Vector3 { 2, 4, 6 }
```

## Procedure Naming

Polish supports special characters in procedure names, for example `+` is
actually a procedure with a signature like this:

```rs
// this procedure is part of the `Add` trait
proc +[T](self, rhs: T): nothing -> ???

// which means this is just calling the add procedure of `a` on `b`
a + b
```

It is important to note that procedures with special names like this **cannot**
have side effects.

## Passing Expressions to Proedures

Expressions cannot be passed directly to procedures to avoid ambiguities in
syntax. To pass an expression to a procedures parameter it must be wrapped in
curly braces.

```rs
let a := 4
let b := 8
let c := 16

a + { b - c } // the expression `b - c` is being passed as the input of `+`

a + b - c // this is interpreted as calling `+` on a and passing `b` to it
          // then calling `-` on the result of that and passing `c` to it
```

## Main Procedure

The main procedure is the entry point of the program, it gives you access to the
one and only instances of the above side effect parameters. The main procedure
must be denoted with the `@main` attribute like so:

```rs
@main proc main(): nothing -> ???
// the name of this prcedure must be "main"
// note that here the @main attribute hides the context parameters of this procedure

// if explicitly written out its signature would look like this:
@main proc main()(using Io, Fs, Alloc, Thread, Async): nothing -> ???
```
