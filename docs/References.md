# References

Polish uses a reference counting garbage collector to manage memory. All
primitives are passed by value and implicitly copied, this is the same for
[product types and sum types](ADTs.md), if all of the data they contain are
primitives. all of these types automatically implement the `Copy`
[trait](Traits.md). This trait cannot be implemented manually on types. All
[objects](Objects.md) implement the `Ref` trait and are always passed by
reference (this trait cannot be implemented manually either). Their destruction
is usually left up to the garbage collector, however Polish has systems to
destroy objects manually in a safe manner.

```rust
// this is the signature for a basic destructor:
@destructor public proc drop(take sole self)(using Alloc): nothing -> {
    Allocator::destroy(self)
}

// `sole T` means that `T` is the only reference to the underlying object
// note that the `sole` keyword can only be used to refer to types that
// implement `Ref` this guarantees that when the `drop` procedure is called
// there will be no invalid references to the object the `take` keyword
// marks that the `self` binding must be revoked and will no longer be a valid reference
```

Usually the `drop` procedure is only called by the garbage collector when there
are no more references to an object. However Polish allows you to check if a
reference to an object is the only one using the `ifUnique` procedure like so:

```rust
let string: String = "some string"

// currently the `string` binding is the only reference to this object

string.ifUnique((_) -> { @debug("this reference is unique") })
// prints: "this reference is unique"
```

```rust
let string: String = "some string"
let secondRefToString: String = string

// currently the `string` binding is not the only reference to this object

string.ifUnique((_) -> {
    @debug("this reference is unique"))
} // closure does not execute

secondRefToString.ifUnique((_) -> {
    @debug("this reference is unique"))
} // same here
```

```rust
let string: String = "some string"
let secondRefToString: String = string

// the `revoke` procedure destroys a reference to an object:
secondRefToString.revoke()
// this binding is no longer a usable in this scope

// now string is the only reference to the object so:
string.ifUnique((_) -> {
    @debug("this reference is unique"))
} // prints: "this reference is unique"
```

This is the signature of the `ifUnique` procedure:

```rs
@no_overload public proc ifUnique(
    take self,
    then: (s: take sole Self) ?= Alloc -> nothing,
)(using Alloc): nothing -> ???
```

```rust
let string: String = "some string"

string.ifUnique(_.drop())
// the underlying object is now destroyed and no longer exists in memory
```

Note that trying to access a binding that has been revoked results in a compile
time error.

This is the `revoke` procedures signature:

```rust
@no_overload public proc revoke(take self): nothing -> ()
```

This procedure has no body.

The `isUnique` works similarly to `isUnique` but allows for code execution when
the reference is not unique.

```rs
let string := "some string"

string.isUnique() match {
    s: take sole String => s.drop(),
    String => @debug("This reference is not unique")
}
```

This is the signature of the `isUnique` procedure:

```rs
@no_overload public proc isUnique(take self)(using Alloc): take sole Self | Self -> ???
```
