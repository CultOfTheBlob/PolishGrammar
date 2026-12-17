# Traits

Traits are a way to compose behavior into small components that can then be
implemented by other types. They are closest in functionality to the traits in
[Scala](https://scala-lang.org/). Note that Polish does not support inheritance
so composition is the standard for abstracting out behavior.

```rust
// a trait can be defined simply with the `trait` keyword:
trait Area {}
```

Traits can define any members that objects can define with the exception of fields.

```rust
trait Area {
    let Pi :: 3.14

    public proc area(self): f32 // a procedure with no body must be defined by the types that implement it
}
```

To implement a trait for an [object](Objects.md), the `implements` keyword is used.

```rust
trait Area {
    let Pi :: 3.14

    public proc area(self): f32
}

object Circle implements Area {
    let public field radius: f32

    @constructor public proc new(radius: f32)(using Alloc): Circle -> Circle::init(radius)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)

    public proc area(self): f32 -> radius * radius * Pi
}
```

Traits can also define default definitions for their members.

```rust
trait Health {
    let mut health: u8

    public proc takeDamage(mut self, damage: u8): nothing -> self.health -= damage
    public proc heal(mut self, health: u8): nothing -> self.health += health
}

object WeakPlayer implements Health {
    // note that the override keyword can be used to mark a binding as a `field` like so:
    override let mut field health: u8

    @constructor public proc new(health: u8)(using Alloc): WeakPlayer -> WeakPlayer::init(health)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)

    override public proc takeDamage(mut self, damage: u8): nothing -> self.health -= damage * 2
    override public proc heal(mut self, health: u8): nothing -> self.health += health / 2
}
```

An object can implement multiple traits.

```rust
// ignore the fact that `Pi` should probably be defined in `Circle` and not these two traits
// treat it as a learning experience

trait Area {
    let Pi :: 3.14

    public proc area(self): f32
}

trait Circumference {
    let Pi :: 3.14

    public proc circumference(self): f32
}

object Circle implements Area and Circumference {
    // note that since `Pi` is a member of both traits, it is ambiguous to the compiler
    // to resolve this it must be overwritten in this objects body like so:
    let Pi :: Area::Pi
    // note that `Area::Pi` is not public but can be accessed here since `Circle` implements `Area`

    let public field radius: f32

    @constructor public proc new(radius: f32)(using Alloc): Circle -> Circle::init(radius)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)

    public proc area(self): f32 -> radius * radius * Pi
    public proc circumference(self): f32 -> radius * Pi * 2
}
```

## Trait Requirements

Traits can also require other traits to be implemented on an object like so:

```rust
trait Height {
    let height: f32
}

trait Width {
    let width: f32
}

trait Area requires Width and Height {
    public proc area(self): f32 -> self.width * self.height
}

// note that not implementing `Height` and `Width` will result in a compile time error
object Rectangle implements Area and Height and Width {
    override let field height: f32
    override let field width: f32

    @constructor public proc new(width: f32, height: f32)(using Alloc): Rectangle -> Rectangle::init(width, height)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)
}

// we can use these same traits to implement a square aswell
object Square implements Area and Height and Width {
    let field sideLength: f32

    let height: f32 = sideLength
    let width: f32 = sideLength

    @constructor public proc new(sideLength: f32)(using Alloc): Square -> Square::init(sideLength)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)
}
```

Traits with different requirements are treated as different, even if they have
the same name.

```rust
trait Height {
    let height: f32
}

trait Width {
    let width: f32
}

trait Area requires Width and Height {
    public proc area(self): f32 -> self.width * self.height
}

trait Radius {
    let radius: f32
}

trait Area requires Radius {
    let Pi :: 3.14

    public proc area(self): f32 -> self.radius * self.radius * Pi
}


object Rectangle implements Area and Height and Width {
    //---
}

object Square implements Area and Height and Width {
    //---
}

object Circle implements Area and Radius {
    let field radius: f32

    @constructor public proc new(radius: f32)(using Alloc): Circle -> Circle::init(radius)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)
}
```

Note that this is an incredibly over-complicated way to model shapes with areas.
A more idiomatic and simpler way to model the above would be with
[product types](ADTs.md#product-types) like so:

```rust
trait Area {
    public proc area(self): f32
}

let Rectangle :: type { height: f32, width: f32 }
let Square :: type { sideLength: f32 }
let Circle :: type { radius: f32 }

// note that these types cannot directly implement traits using the `implements` keyword
// traits can be implemented for types outside of their own definitions like so:
implement Area for Rectangle {
    public proc area(self): f32 -> self.height * self.width
}

implement Area for Square {
    public proc area(self): f32 -> self.sideLength * self.sideLength
}

implement Area for Circle {
    let Pi :: 3.14

    public proc area(self): f32 -> self.radius * self.radius * Pi
}
```

## External Implementations

As seen above, the `implement` keyword allows you to define implementations of
traits for types outside of the types body. The below examples use product types
but the same can be done with objects.

```rust
let Vector3 :: [3]f32

// a simple implementation that defines some arbitrary members looks like this:
implement Vector3 {
    let public Zero :: Vector3 { 0, 0, 0 }

    public proc dot(self, rhs: Vector3): Vector3 -> {
        (self.x * self.x) + (self.y * self.y) + (self.z * self.z)
    }
}

// it can be used like so:
let vec := Vector { 1, 1, 1 }
let dot := vec dot Vector3::Zero // { 0, 0, 0 }
```

Implementing a specific trait the for a type can be done like so:

```rust
trait Area {
    public proc area(self): f32
}

let Circle :: type { radius: f32 }

implement Area for Circle {
    let Pi :: 3.14

    public proc area(self): f32 -> self.radius * self.radius * Pi
}

// this is the same example from above
```

Note that an external implementation must be in scope for its members to be
available. This is to avoid conflicting definitions.

External implementations cannot be defined for objects in the same module as the
objects definition. This would defeat the purpose of an external implementation.
To mark that an object cannot have any external implementations, the `sealed`
keyword can be used like so:

```rust
sealed object Player {
    //---
}
// this object cannot be extended with external implementations
```

Note that an object annotated with the `final` keyword cannot have external implementations.

## Sealed Traits

Sealed traits are traits that can only be implemented in the same module as the
trait, this allow the compiler to infer all of the traits sub-types and allows
for exhaustive pattern matching, for example:

```rust
sealed trait Either[+L, +R] {
    public proc isLeft(self): bool -> self match {
        Left(_) => true,
        Right(_) => false
    }

    public proc isRight(self): bool -> self match {
        Left(_) => false,
        Right(_) => true
    }
}

object Left[+L, +R] implements Either[L, R] {
    let field value: L

    @constructor public proc new(value: L)(using Alloc): Left -> Left::init(value)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)
}

object Left[+L, +R] implements Either[L, R] {
    let field value: R

    @constructor public proc new(value: R)(using Alloc): Right -> Right::init(value)
    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)
}

// sealed traits automatically implement `Deconstruct` for their sub-types
// so we can pattern match on an instance of `Either` like so:

let either: Either[String, int] = Left::("some string")

let unwrapped := either match {
    Left(string) => string,
    Right(_) => ""
} // "some string"

let either: Either[String, int] = Right::(0)

let unwrapped := either match {
    Left(string) => string,
    Right(_) => ""
} // ""
```

## Self Type

In a trait, the `Self` type is a type alias for whatever type is implementing
the trait.

```rust
trait Add {
    public proc add(self, rhs: Self): Self
}

// This trait can be implemented like so:
let Number :: type i32

implement Add for Number {
    public proc add(self, rhs: Number): Number -> self + rhs
}
```

## Type Aliases

Traits can define type aliases that are then filled in by the types that
implement them.

```rs
trait SomeTrait {
    alias Return

    public proc returnSomething(): Return
}
```

When implementing this trait, the type alias must be replaced with a concrete type.

```rs
object SomeObject implements SomeTrait {
    alias Return :: String

    public proc returnSomething(): Return -> "some string"
}
```

Type aliases can also have [type bounds](Generics.md#type-bounds). Here is an
example of the "Subject Observer" pattern:

```rs
trait SubjectObserver {
    alias S <: Subject
    alias O <: Observer

    trait Subject requires S {
        let mut observers: Array[O] = Array::()

        public proc subscribe(mut self, observer: O): nothing -> {
            self.observers = self.observers :: observer
        }

        public proc publish(self) {
            loop for observer <- self.observers do observer notify self
        }
    }

    trait Observer {
        public proc notify(sub: S): nothing
    }
}
```
