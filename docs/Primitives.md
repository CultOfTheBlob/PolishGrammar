Primitives are passed by value and implicitly copied.
```
// zero-sized types
nothing // the only valid instance of `nothing` is ()
never // there are no valid instances of `never`

// booleans
bool, b8, b16, b32, b64

// integers
int, i8, i16, i32, i64
uint, u8, u16, u32, u64

// floating point numbers
f16, f32, f64

// complex numbers
complex32, complex64, complex128

// quaternion numbers
quaternion32, quaternion64, quaternion128

// Unicode code point
glyph // a signed 32-bit integer
	  // is a distinct type from `i32`
```
