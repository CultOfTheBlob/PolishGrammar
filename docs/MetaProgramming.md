# Meta Programming

Polish offers a variety of different meta programming features that allow for
extending the language and compiler.

## Compile Time Execution

The `@comptime` marks code to be executed at compile time. An expression marked
as `@comptime` will be directly executed before the program compiles.

```rs
@main proc main(): nothing -> {
    println("Ran after compilation")
}

@comptime @debug("Ran before compilation")
```

Expressions that are `@comptime` cannot rely on runtime values. So this is not valid:

```rs
@main proc main(): nothing -> {
    let i := 4

    @comptime @debug(i)
}
```

However this is valid:

```rs
@main proc main(): nothing -> {
    @comptime {
        let i := 4

        @debug(i)
    }
}
// this will print `4` before the program compiles
```

### Compile Time Procedures

Procedures marked with `@comptime` can be called directly on types instead of values.

```rs
@comptime proc add[Lhs <: Integer, Rhs <: Integer]: Lhs + Rhs -> Lhs + Rhs
// note that compile time procedures cannot have parameters
// also note that `Integer` is a trait implemented by all primitive `int` types
```

This procedure can then be called like so:

```rs
let a: 4 = add 2 2
// or this:
let a: add 2 2 = 4
```

A `@comptime` procedure that takes only two type arguments can also be written
like so:

```rs
let a: 4 = 2 add 2
// or this:
let a: 2 add 2 = 4
```

## Macros

Macros allow for generating and transforming code at compile time. A macro can
be defined with the `macro` keyword similar to a procedure.

```rs
macro my_macro
```

An empty macro like this is treated as an attribute macro and can be attached to
an expression without having any effect. The `@require` macro allows specifying
code that can only be called when a specific attribute macro is present.

```rs
macro my_macro

@main proc main(): nothing -> {
    myProc
}

@require(my_macro) proc myProc(): nothing -> ()
```

This code will not compile becuase `myProc` requires `@my_macro` to be present.
All the below examples compile:

```rs
macro my_macro

@main proc main(): nothing -> {
    @my_macro myProc
}

@require(my_macro) proc myProc(): nothing -> ()
```

```rs
macro my_macro

@main proc main(): nothing -> {
    @my_macro {
        myProc
    }
}

@require(my_macro) proc myProc(): nothing -> ()
```

```rs
macro my_macro

@my_macro @main proc main(): nothing -> {
    myProc
}

@require(my_macro) proc myProc(): nothing -> ()
```

```rs
macro my_macro

@[my_macro]
@main proc main(): nothing -> {
    myProc
}

@require(my_macro) proc myProc(): nothing -> ()
```

```rs
macro my_macro

@[my_macro, main]
proc main(): nothing -> {
    myProc
}

@require(my_macro) proc myProc(): nothing -> ()
```

Attribute macros can also be applied to entire modules.

```rs
macro my_macro

@[my_macro, main]
proc main(): nothing -> {
    let myModule :: import my_module

    myModule::myOtherProc
}

@my_macro module my_module {
    proc myOtherProc(): nothing -> {
        myProc
    }
}

@require(my_macro) proc myProc(): nothing -> ()
```

Macros can take arguments similar to procedures. Their first argument must be
named `expr`, this is the expression the macro will be attached to.

```rs
macro my_macro(expr: Expression)
```

The `Expression` type is the type of all expressions in Polish. The type of the
expression that a macro can be attached to can be narrowed down using these
other types:

- `Literal`: Any literal
- `Decleration`: Any `let` binding
- `Type`: Any type
- `Procedure`: any procedure
- `Object`: any object
- `Trait`: any trait
- `Module`: any module

the `expr` of a macro can also be of type `nothing` which means the macro does
not attach to any expression. Macros can have bodies like this:

```rs
macro my_macro(expr: Literal): {
    ???
}
```

Since macros have no return type the expression can be provided directly after
the `:`. The body of an expression must always evaluate to `Code`.

```rs
macro my_macro(expr: nothing): {
    @code {
        println("Hello, World")
    }
}
```

The `@code` macro creates an instance of `Code` and allows for variable substitutions.

```rs
macro my_macro(expr: nothing): {
    let i := 4

    @code {
        println("My favorite number is: #{i}")
    }
}
```

This macro can then be used like so:

```rs
macro my_macro(expr: nothing): {
    let i := 4

    @code {
        println("My favorite number is: #{i}")
    }
}

@main proc main(): nothing -> {
    @my_macro
    // this macro turns into this:
    println("My favorite number is: 4")
}
```

Macros can match over the `Expression` provided to them to narrow down its type.

```rs
macro my_macro(expr: Literal): {
    expr match {
        .String(s) => @code {
            println(#s)
        },
        .Number(n) => @invalid("This macro only works on string literals")
    }
}
```

The `@invalid` macro allows for failing in certain cases in a macro and
returning an error message.

```rs
macro my_macro(expr: Literal): {
    expr match {
        .String(s) => @code {
            println(#s)
        },
        .Number(n) => @invalid("This macro only works on string literals")
    }
}


@main proc main(): nothing -> {
    @my_macro "Hello, world!"
    // this macro turns into this:
    println("Hello, world!")

    @my_macro 4
    // this macro will not compile
}
```

The types of `s` and `n` here are `StringLiteral` and `NumberLiteral`
respectively. The specific type of a number literal can also be narrowed like
so:

```rs
macro my_macro(expr: Literal): {
    expr match {
        .Number(n) => n match {
            .Integer(i) => ???,
            .Float(f) => ???,
        },
        _ => ???
    }
}
```

String literals can be iterated over character by character like regular
strings. The `StringLiteral` type implements `Into[String]`. Number Literals of
the `Integer` variant and `Float` variant can be converted into an instances of
types that implement the `Integer` and `Float` traits respectively.

The `Expression` type implements `Iterator`, it will iterate over each symbol in
the given expression and return either a `Keyword`, a `Symbol`, or one of the
other expression types.

```rs
macro my_macro(expr: Expression): {
    let expr := expr map [_ match {
        s: Symbol => s match {
            .LBrac => Symbol.LParen
            .RBrac => Symbol.RParen
            other => other
        }
        other => other
    }] collect

    @code { #expr }
}
```

This macro replaces all the curly braces in an expression with parenthesis. It
can be used like so:

```rs
macro my_macro(expr: Expression): {
    let expr := expr map [_ match {
        s: Symbol => s match {
            .LBrac => Symbol.LParen
            .RBrac => Symbol.RParen
            other => other
        }
        other => other
    }] collect

    @code { #expr }
}

@main proc main(): nothing -> {
    @my_macro println{"Hello, world!"}
    // this turns into this:
    println("Hello, world!")
}
```

This code compiles and works like normal.

Macros can also define other parameters they can take as input the type of these
parameters can be of any type, however they cannot be expressions.

```rs
macro log(expr: nothing, msg: String, level: sum { Info, Warning, Error }): level match {
    .Info => @code { println("[INFO]: #msg") }
    .Warning => @code { println("[Warning]: #msg") }
    .Error => @code { println("[Error]: #msg") }
}

@main proc main(): nothing -> {
    @log("Something terrible has occured", .Error)
    // this turns into this:
    println("[ERROR]: Something terrible has occured")
}
```
