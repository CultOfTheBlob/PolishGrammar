## Conditional Expressions
```
let powerLevel := 8999

if powerLevel > 9000 then {
	println("ITS OVER NINE THOUSAND!!!")
}
else if powerLevel <= 9000 && powerLevel > 4000 then {
	println("Ok you can fight nappa")
}
else println("well this is a bit awkward..")

// the above code is valid, however since if conditions are expressions, it can be better written as such

let response := if powerLevel > 9000 then {
	"ITS OVER NINE THOUSAND!!!"
}
else if powerLevel <= 9000 && powerLevel > 4000 then {
	"Ok you can fight nappa"
}
else "well this is a bit awkward.."

println(response)
```
## Loops
Here is a basic for loop that loops 10 times:
```
loop for i <- 0..10 do println(i)
// the expression p <- e generates a binding of p for each iteration of e
```
A loop can have multiple "for generators" over various bindings:
```
let Width :: 1920
let Height :: 1080

loop
	for x <- Width
	for y <- Height
do println("position: [$x $y]")
```
Loops can also contain guards:
```
loop
	for i <- 1..10
	if i % 2 == 0
do println(i)
```
Generators are not required in a loop.
```
loop do println("This is an infinite loop")
// the above loops infinitely
// gaurds can be added like so:

loop if !shouldTerminate do //---
```
Thus Polish has no while keyword.

Loops can also be expressions that yield values by replacing the `do` keyword with the `yield` keyword.
```
let divisableBySix := loop
		for i <- 1..=36
		if i % 2 == 0 && i % 3 == 0
	yield i

divisableBySix // 6, 12, 18, 24, 30, 36
```
Polish also supports breaking out of a loop prematurely with the `break` keyword, `break` must return a something if used within a loop expression. Note that there is now `continue` keyword in Polish as its functionality can be achieved more concisely with guards.
```
 let value := loop for i <- 1..100 yield {
	if i == 16 then break "Ah thats my favorite number thats far enough"
	i.toString()
 } // "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "Ah thats my favorite number thats far enough"
```
A loops "for generators" can also have tags that `break` can target specifically like this:
```
loop
	:outer for i <- 10
	:inner for j <- 10
do if i == 5 then break :outer
// this breaks out of both the loops completely

// this also works for nested loops

loop :outer for i <- 10 do {
	// do some stuff
	
	loop :inner for j <- 10 do {
		if i == 5 then break :outer
	}
}
```
## Defer
the `defer` keyword defers the line execution of an expression until the end of the scope its in.
```
{
	println("start of scope")
	defer println("1")
	defer println("2")
	defer println("3")
	println("end of scope")
}
// prints:
// "start of scope"
// "end of scope"
// "3"
// "2"
// "1"
```
## When
A `when` is a compile time version of `if`:
- Each condition must be a constant expression.
- The statements within a branch do not create a new scope
- The compiler checks the semantics and code **only** for statements that belong to the first condition that is `true`
- `when` statements are allowed at file scope
