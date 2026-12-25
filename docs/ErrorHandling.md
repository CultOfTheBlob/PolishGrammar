# Error Handling

Code that can fail is always explicit in Polish and can be expressed using the
`Error` a `Result` traits. A procedure that may fail can return a `Result`.
`Result` is a sealed trait with two subtypes, `Ok` and `Err`, for example:

```rs
// the error trait can be implemented automatically for sum types using the @error macro
let StringError :: @error sum { EmptyString }

proc stringLength(string: String): Result[int] -> {
    if string.len == 0 then return Err::(StringError.EmptyString)

    Ok::(string.len)
}
// this procedure will return an error if `string` is empty
```

There are two ways to use a procedure that returns a `Result`.

## Returning The Result

The `!` symbol can be placed after the name of a procedure that returns a
`Result` to indicate that the caller wants that `Result` regardless of if its an
error or not.

```rs
let result: Result[int] = stringLength! "hello"
```

The caller can now manage unwrapping the result in any way they want.

## Returning On Error

The `?` operator can be placed after the name of a procedure that returns a
`Result` to indicate that, if the procedure returns an `Err`, the caller wants
to return that `Err` immediately.

```rs
proc doThings(string: String): Result[String] -> {
    // here if `stringLength` returns an `Err` the procedure will return that `Err`
    // so the type of `length` is `int`
    let length: int = stringLength? string

    Ok::(@s"No errors here, the string was $length characters long")
}
```

The `?` operator is available to all types that implement `Unwrap` such as `Maybe`.

```rs
proc getFirst(array: Array[String]): Maybe[String] -> {
    array at? 0
}
```

## Error Trait

The error trait can only be implemented on [sum types](ADTs.md#sum-types) using
the `@error` macro. Any `Error` also implements `Into[String]`, a custom string
can be provided for each variant like so:

```rs
let ConnectionError :: @error sum {
    @[string(@s"Connection timed out after $time seconds")]
    TimedOut: { time: uint },

    @[string("Connection refused by server")]
    Refused,
}
```
