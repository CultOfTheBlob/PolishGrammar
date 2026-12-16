# Generics

Generics are one of the ways that Polish allows for polymorphism.

## Type Bounds

Generics in Polish can define a combination of different lower and upper bounds
to restric the range of types they include.

### Upper Bounds

```rs
proc add[T <: Add](lhs: T, rhs: T): T -> lhs + rhs
```

Here `T` is defined as `T <: Add` which means that `T` is a subtype of `Add`.
This means that either `T` is an [object](Objects.md) that implements `Add` or
an instance of `Add` exists for `T` in the current scope. Given `T <: U` these
can all be passed as `T`:

```rs
trait U { /* --- */ }

object T implements U { /* --- */ }
// anywhere this object is in scope

let T :: type /* --- */

implement U for T { /* --- */ }
// anywhere this implementation is in scope
```

Note that the `object T implements U` means that anywhere `T` is in scope, an
instance of `implement U for T` will also implicitly be in scope.

A generic type can also have multiple bounds like so:

```rs
T <: Add and Sub and Mul and Div
```

### Lower Bounds

Generics can also define lower bounds like so:

```rs
T >: U
```

Here T is a supertype of U, so given `T >: U` these can all be passed as `T`:

```rs
trait T { /* --- */ }

object U implements T { /* --- */ }
// anywhere this object is in scope

let U :: type /* --- */

implement T for U { /* --- */ }
// anywhere this implementation is in scope
```

### Combining Lower and Upper Bounds

Given this:

```rs
V >: T <: U
```

This means that `T` is a subtype of `U` and a supertype of `V`.

```rs
trait U { /* --- */ }
trait T requires U { /* --- */ }
object V implements T and U { /* --- */ }
```

## Variance

Polish supports three kinds of Variance in generic types.

### Invariance

```rs
T <: U

T -> ~(F[T] <: F[U]) ^ ~(F[T] >: F[U])
```

### Covariance

```rs
T <: U

+T -> F[T] <: F[U]
```

### Contravariance

```rs
T <: U

-T -> F[T] >: F[U]
```

## Higher Kinded Types

Higher kinded types are types that wrap other generic types, for example
`Maybe`, `Result`, `Array`, etc. Here is a Functor for example:

```rs
trait Functor[F[_]] {
  public proc map[T, U](fa: F[T], f: T -> U): F[U]
}
```

Lastly note that generic types can be defined for:

- Procedures
- Traits
- Objects
- Implementation Blocks

[ADTs](ADTs.md) **cannot** define generics.
