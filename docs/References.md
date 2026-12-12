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

```polish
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

```polish
let string: String = "some string"

// currently the `string` binding is the only reference to this object

string.ifUnique((sole self) -> println("this reference is unique"))
// prints: "this reference is unique"
```

```polish
let string: String = "some string"
let secondRefToString: String = string

// currently the `string` binding is not the only reference to this object

string.ifUnique((sole self) -> {
    println("this reference is unique"))
} // closure does not execute

secondRefToString.ifUnique((sole self) -> {
    println("this reference is unique"))
} // same here

// the `revoke` procedure destroys a reference to an object

secondRefToString.revoke() // this binding is no longer a reference to the object

// now string is the only reference to the object so:
string.ifUnique((sole self) -> {
    println("this reference is unique"))
} // prints: "this reference is unique"
```

```polish
let string: String = "some string"

string.ifUnique((sole self) -> self.drop())
// the underlying object is now destroyed and no longer exists in memory
```

Note that trying to access a binding that has been revoked results in a compile
time error. Furthermore passing a `sole T` to a procedure automatically revokes
that binding to prevent accessing memory that was destroyed. if the `ifUnique`
procedure does not pass `sole self` to any other procedures it is returned back
up and the binding remains valid.

This is the `revoke` procedures signature:

```polish
@no_overload public proc revoke(take self): nothing -> ()
```

This procedure has no body.
