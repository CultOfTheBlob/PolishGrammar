# Operators

Note that in Polish all operators are actually [procedures](Procedures.md) that
are defined by [traits](Traits.md). These can be implemented for types manually
by implementing the relevant traits.

## Arithmetic Operators

### Unary

```rust
+                          is 0 + x
-    negation              is 0 - x
~    bitwise complement    is m ~ x where m = "all bits set to 1" for unsigned x
                              and m = -1 for signed x
```

### Binary

```rust
+     sum                    `T <: Sum`
-     subtraction            `T <: Sub`
*     multiplication         `T <: Mul`
/     division               `T <: Div`
%     modulo (truncated)     `T: Mod`
%%    remainder (floored)    `T: Rem`

|     bitwise or             `T <: BitwiseOr`
~     bitwise xor            `T <: BitwiseXor`
&     bitwise and            `T <: BitwiseAnd`
&~    bitwise and-not        `T <: BitwiseAndNot`
<<    left shift             int where @ >= 0
>>    right shift            int where @ >= 0
```

all of the above are saturating operators which means that when applied to `T`,
they clamp to the maximum and minimum possible values of `T` to avoid
overflowing. Checked versions of these operators are accessible by suffixing `?`
to the operator, Checked operators return a `Maybe[T]` instead of overflowing.

```rust
let a: u8 = 255
let b: u8 = a + 1 // 255
let b: Maybe[u8] = a +? 1 // None
```

Similar to checked operators, wrapping operators can be achieved with a `!` suffix:

```rust
let a: u8 = 255
let b: u8 = a +! 1 // 0
```

The checked and wrapped variations of these procedures are implemented on any
type that implements `Max` and `Min` alongside the relevant [traits](Traits.md).

## Comparison Operators

```rust
==    equal                           T <: Eq
!=    not equal                       T <: Neq
<     less                            T <: Ord
<=    less or equal                   T <: Eq and Ord
>     greater                         T <: Ord
>=    greater or equal                T <: Eq and Ord
&&    short-circuiting logical and    bool
||    short-circuiting logical or     bool
```

## Logical Operators

```rust
&&    conditional AND    a && b  is "b if a else false"
||    conditional OR     a || b  is "true if a else b"
!     NOT                !a      is "not a"
```

## Compound Binary Operators

```rust
+=     sum and assign                    a += b   is a = a + b
-=     subtraction and assign            a -= b   is a = a - b
*=     multiplication and assign         a *= b   is a = a * b
/=     division and assign               a /= b   is a = a / b
%=     modulo (truncated) and assign     a %= b   is a = a % b
%%=    remainder (floored) and assign    a %%= b  is a = a %% b

|=     bitwise or and assign             a |= b   is a = a | b
~=     bitwise xor and assign            a ~= b   is a = a ~ b
&=     bitwise and and assign            a &= b   is a = a & b
&~=    bitwise and-not and assign        a &~= b  is a = a &~ b
<<=    left shift and assign             a <<= b  is a = a << b
>>=    right shift and assign            a >>= b  is a = a >> b

&&=    conditional AND and assign        a &&= b  is a = a && b
||=    conditional OR and assign         a ||= b  is a = a || b
```

This relation holds for any [pure procedure](Procedures.md#side-effects) defined
on `T` with a special name, that returns `T`. For example:

```rs
let T :: type int

implement T {
    public proc ***(self, amount: int): T -> self + amount
}

let mut t := T { 4 }

// this:
t ***= 4
// is syntactical sugar for this:
t = t *** 4
```
