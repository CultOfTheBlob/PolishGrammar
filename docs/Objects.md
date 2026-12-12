# Objects

Objects in Polish are a way to couple data with functionality, they function
closest to classes in [Scala](https://scala-lang.org/), with some key
differences.

```polish
// this is how a basic object is defined:
object Player {
    //---
}
// all objects require a body

// defining fields of an object can be done like so:
object Player {
    let field health: u8
}
// fields cannot have default values assigned to them,
// that must be done in the objects constructor

// all fields are private by default, however they can be made public like so:
object Player {
    let field health: u8
    let public field attackDamage: u8
}
// note that fields in objects cannot be `protected` because objects cannot
// inherit from eachother, but the `protected` access modifier is available in [traits](Traits.md)

// all objects need explicit constructor procedures
// it can be defined like so:
object Player {
    let field health: u8
    let public field attackDamage: u8

    @constructor proc new(): Player -> {
        //---
    }
}
// the `@constructor` attribute marks this procedure as the objects constructor
// its requirements are that the procedure must be named `new`, be public,
// and that its return type must include an instance of the object in some form
// so this is valid for example:
@constructor public proc new(): Maybe[Player] -> //---

// the body of a constructor method might look something like this:
object Player {
    let field health: u8
    let public field attackDamage: u8

    @constructor public proc new(
        health: u8, attackDamage: u8 = 10
    )(using Alloc): Player -> {
        Player::init(health, attackDamage)
    }
}
// the init procedure is a private procedure generated automatically for every object

// this is its signature in this case:
@[requires(constructor), no_overload]
proc init(health: u8, attackDamage: u8)(using Alloc): Player -> //---
// this procedure requires to be called in a block
// marked by the `@constructor` attribute
// this procedure cannot be overloaded

// objects also need an explicit destructor method like this:
object Player {
    let field health: u8
    let public field attackDamage: u8

    @constructor public proc new(
        health: u8, attackDamage: u8 = 10
    )(using Alloc): Player -> {
        Player::init(health, attackDamage)
    }

    // the `sole` keyword marks that `self` must be the only reference to that object
    // the `take` keyword marks that `self` must be revoked
    // as it will no longer be a valid binding
    @destructor public proc drop(take sole self)(using Alloc): nothing -> {
        Allocator::destroy(self)
    }
}
// the `@destructor` attribute marks this procedure as the objects destructor
// its requirments are that the procedure must be named drop and must be public

// this is the signature of the destroy procedure defined in the Allocator module:
@require(destructor) public proc destroy[T: Ref](
    object: take sole T
)(using Alloc): nothing -> //---

// having explicit constructors and destructors allows for
// arbitrary code execution when initializing and destroying objects
// note that both the `new`, and `drop` procedures can be overloaded
```

Objects can define other arbitrary let bindings and procedures, here's an
example of a slightly more feature rich player:

```polish
object Player {
    let Position :: type [2]f32
    let State :: sum { Alive, Dead }

    let mut field health: u8
    let field state: State

    let mut position: Position := { 0, 0 }

    public proc position(self): [2]f32 -> self.position

    @constructor public proc new(health: u8)(using Alloc): Player -> {
        Player::init(health, State.Alive)
    }

    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)

    public proc takeDamage(mut self, damage: u8): nothing -> self.state match {
        .Alive => {
            self.health -= damage
            if self.health == 0 then self.state = .Dead
        }
        .Dead => println("Player died!")
    }

    public proc moveTo(mut self, position: [2]f32): nothing -> self.state match {
        .Alive => self.position = position,
        .Dead => println("Too dead to move!")
    }
}
```

Note that in this scenario using a sealed [trait](Traits.md) to manage state
would be more idiomatic.

An objects members that are not tied to a specific instance of the object can be
accessed by using the `::` syntax like so:

```polish
let Vector2 :: type [2]f32

// note that this is the syntax to instantiate an object,
// this simply calls the `new` procedure
let mut player := Player::(health = 100)

player position // { 0, 0 }

player.moveTo(Vector2 { 10, 10 })

player position // { 10, 10 }

player.takeDamage(100) // player.state == .Dead

player.moveTo(Vector2 { 20, 10 }) // prints: "Too dead to move!"
```

## Mono Objects

Mono objects in Polish are similar to static classes in other languages, their
functionality is closest to objects defined with the `object` keyword in
[Scala](https://scala-lang.org/).

```polish
mono object Game {
    let public Level :: sum {
        Tuturial,
        SwampLevel,
        FinalBoss,
    }

    let State :: sum {
        Played,
        Paused,
        Loading: type { level: Level },
    }

    let mut state := State.Paused

    public proc getLevel(): Maybe[Level] -> state match {
        .Loading(level) => Some::(level)
        _ => None
    }

    public proc printState()(using Io): nothing -> state match {
        .Played => println("Game is playing"),
        .Paused => println("Game is paused"),
        .Loading(level) => {
            let level := level match => {
                .Tuturial => "tutorial",
                .SwampLevel => "swamp level",
                .FinalBoss => "final boss"
            }

            println(@s"Game is loading $level")
        }
    }

    // the first parameter `mut` is equivalent to passing
    // `mut self` to a procedure of an object
    // except since there is only a single instance of a mono object the
    // `self` keyword can be omitted
    // this simply allows the procedure to mutate the objects members
    // and marks it as causing side effects to callers
    public proc pause(mut): nothing -> state = .Paused
    public proc play(mut): nothing -> state = .Played
    public proc load(mut, level: Level): nothing -> state = .Loading { level }
}

Game::printState() // prints: "Game is paused"

Game::Play()
Game::printState() // prints: "Game is play"

Game::load(Level.Tutorial)
Game::printState() // prints: "Game is loading tutorial"

Game::load(Level.SwampLevel)
Game::printState() // prints: "Game is loading swamp level"

Game::load(Game::Level.FinalBoss)
Game::printState() // prints: "Game is loading final boss"

Game getLevel // Some(FinalBoss)
Game::play()
Game GetLevel // None
```

Mono objects do not need constructors and destructors as there is only ever a
single instance of them throughout the programs runtime.
