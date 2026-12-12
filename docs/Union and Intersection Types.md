# Union and Intersection Types

## Unions

Polish does not support named unions as [sum types](ADTs.md) already achieve
that functionality and are more versatile. However anonymous unions are defined
with the `|` operator:

```polish
let mut stringOrInt: String | int = "some string"
stringOrInt = 16
stringOrInt = "some other string"
// this is all valid

proc f(t: String | int): nothing -> {
    t match {
        s: String => println(@s"was this your string: $s"),
        i: int if i == 16 => println(@s"What a wonderful number $i is")
        i: int => println(@s"$i isn't a very good number is it?")
    }
}
```

## Intersections

Intersection types are similar to unions, they also cannot be named types. An
intersection type is defined with the `&` operator:

```polish
let mut stringAndInt: String & int
// Since no types can be both a String and an int the only valid instance of
// this type would be `never` and `never` has no valid instances so this
// results in a compile time error

proc takesStringAndInt(input: String & int): nothing -> //---
// this procedure is valid and does not result in a compile time error,
// however to call it an instance of `never` must be passed to it,
// and since no valid instances of `never` exist calling this procedure impossible

proc neverReturns(): never -> //---

takesStringAndInt neverReturns
// this is also valid, however since `neverReturns` can never return
// and must be some form of an infinite loop,
// `takesStringAndInt` can still never be called
```

This is an actual use case for an intersection type:

```polish
proc addAndSubtract(mut n: Sum & Sub): nothing -> {
    n = n + 8
    n = n - 4
} // this procedure can take any type that implements both the `Sum` and `Sub` [traits](Traits.md)

// like this:
let a := addAndSubtract(12) // 16

// or this:
let vector: [2]f32 := addAndSubtract({ 4, 12 }) // { 8, 16 }
```
