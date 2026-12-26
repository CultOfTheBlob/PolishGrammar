# Literals

## Numbers

Numerical literals are written similar to most other programming languages.

```rust
let x :: 1000000000 // one billion
let x :: 1_000_000_000 // one billion, underscores can be used to increase readabilty and are ignored
let x :: 1.0e9 // one billion, this is a floating point literal
let x :: 2i // two mulitiplied by the square root of -1, imaginary numbers can be denoted with the i suffix
let x :: 1 + 2i + 3j + 4k // the j and k suffixes also represent the two other imaginry numbers of quaternions
let x :: 0b1000 // eight, the 0b suffix represents a binary literal
let x :: 0o10 // eight, the 0o suffix represents an octal literal
let x :: 0x8 // eight, the 0x suffix represents a hexadecimal literal
let x :: 0h8 // eight, the 0x suffix represents a hexadecimal literal
```

Hexadecimal float literals are prefixed with `0h` and specify the exact bit
pattern of an IEEE-754 floating point value. The number of hexadecimal digits
determines how the bits are interpreted: 4 digits for `f16`, 8 digits for `f32`,
and 16 digits for `f64`.

```rust
let oneF16 : f16 : 0h3c00
let oneF32 : f32 : 0h3f80_0000
let oneF64 : f64 : 0h3ff0_0000_0000_0000
let inf    : f32 : 0h7f80_0000
```

This is very similar to numerical literals in [Odin](https://odin-lang.org/)

The type of numerical literals can also be specified like this:

```rust
let x := 16i // int
let x := 16i64 // i64

let x := 16u // uint
let x := 16u8 // u8

let x := 16f32 // f32

// note this does not work with complex numbers
```

## Strings

String literals are enclosed in double quotes and character literals in single
quotes. Special characters are escaped with a backslash `\`.

```rust
let helloWorld :: "Hello, world!"
let a :: 'A'
let newLine :: '\n' // newline character
```

Raw strings are denoted with the `@r` string macro.

```rust
let path :: @r"C:\Windows\notepad.exe"
```

All strings can span multiple lines.

```rust
let multilineString :: "
    line one
    line two
        line three
    " // Every non-blank line must start with the same indentation as the
      // closing delimiter, otherwise it is a compile time error.
```

### String Interpolation

String interpolation can be done with the `@s` string macro.

```rust
let name :: "John"
let age :: 42

let interpolatedString :: @s"$name is $age years old" // "John is 42 years old"

let interpolatedString :: @s"$name will be ${age + 1} years old next year"
// "John will be 43 years old next year",
// full expressions can be interpolated using {}
```

String literals are simply syntax sugar for creating a new `String` object like so:

```rs
let string := String::("Hello, world!")
```

## Zero-sized Types

### Nothing

the `nothing` type is a zero-sized type with only one valid instance: `()`. This
is useful for functions that don't return anything. This is the same as "unit
types" in [Rust](https://rust-lang.org/) and [Scala](https://scala-lang.org/).

```rust
let a : nothing : ()
```

### Never

the `never` type is a zero-sized type with no valid instances. This is useful
for procedures that never return. For example a procedure that runs in an
infinite loop and only returns if an error occurs can have type
`Result[never]`.

## Literal Types

In Polish, literals are all unique types that are subtypes of their respective type.

```rs
let a := 100
```

Here the type of `a` is `int`, however `100` is a literal type that is a subtype
of `int` so this is valid.

```rs
let a: 100 = 100
```

This is true for all other literals including strings.

```rs
let mut keys: "SPACE" | "ENTER" | "ESC" = "ESC"

// this is a compile time error:
keys = "some other string"

// this is valid:
keys = "SPACE"
```

Some operators also have compile time variants that apply to types so this is valid:

```rs
let a: 3 + 2 = 5
```
