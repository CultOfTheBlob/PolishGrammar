## Arithmetic Operators
### Unary
```
+                          is 0 + x
-    negation              is 0 - x
~    bitwise complement    is m ~ x where m = "all bits set to 1" for unsigned x
			                   and m = -1 for signed x
```
### Binary
```
+     sum                    integers, floats, complex numbers, any type or object that implements or extends `Sum`
-     subtraction            integers, floats, complex numbers, any type or object that implements or extends `Sub`
*     multiplication         integers, floats, complex numbers, any type or object that implements or extends `Mul`
/     division               integers, floats, complex numbers, any type or object that implements or extends `Div`
%     modulo (truncated)     integers, any type or object that implements or extends `Mod`
%%    remainder (floored)    integers, any type or object that implements or extends `Rem`

|     bitwise or             integers
~     bitwise xor            integers
&     bitwise and            integers
&~    bitwise and-not        integers
<<    left shift             integer << integer >= 0
>>    right shift            integer >> integer >= 0
```
all of the above are saturating operators which means that when applied to `T`, they clamp to the maximum and minimum possible values of `T` to avoid overflowing. Checked versions of these operators are accessible by suffixing `?` to the operator, Checked operators return a `Maybe[T]`  instead of overflowing.
```
let a: u8 = 255
let b: u8 = a + 1 // 255 
let b: Maybe[u8] = a +? 1 // None 
```
Similar to checked operators, wrapping operators can be achieved with a `!` suffix:
```
let a: u8 = 255
let b: u8 = a +! 1 // 0
```
for these two to work on types or objects they must implement or extend both the `Max` and `Min` traits.
## Comparison Operators
```
==    equal
!=    not equal
<     less
<=    less or equal
>     greater
>=    greater or equal
&&    short-circuiting logical and
||    short-circuiting logical or
```
## Logical Operators
```
&&    conditional AND    a && b  is "b if a else false"
||    conditional OR     a || b  is "true if a else b"
!     NOT                !a      is "not a"
```
## Compound Binary Operators
```
+=     sum and assign                    a += b is a = a + b
-=     subtraction and assign            a -= b is a = a - b
*=     multiplication and assign         a *= b is a = a * b
/=     division and assign               a /= b is a = a / b
%=     modulo (truncated) and assign     a %= b is a = a % b
%%=    remainder (floored) and assign    a %%= b is a = a %% b

|=     bitwise or and assign             a |= b is a = a | b
~=     bitwise xor and assign            a ~= b is a = a ~ b
&=     bitwise and and assign            a &= b is a = a & b
&~=    bitwise and-not and assign        a &~= b is a = a &~ b
<<=    left shift and assign             a <<= b is a = a << b
>>=    right shift and assign            a >>= b is a = a >> b

&&=    conditional AND and assign        a &&= b is a = a && b
||=    conditional OR and assign         a ||= b is a = a || b
```
