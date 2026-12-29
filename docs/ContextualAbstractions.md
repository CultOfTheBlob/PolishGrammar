# Contextual Abstractions

In Polish, implementations and types can be contextually available in certain scopes.

## Contextual Parameters

Procedures can take contextual parameters, which are instances of types or
implementations that must be contextually available wherever the procedure is
called.

```rs
let Widgets :: ???

let Config :: type { theme: String, configDir: String }

proc renderWidgets(widgets: Widgets, config: Config): nothing -> {
    widgets foreach widget -> renderWidget widget config
}

proc renderWidget(widget: Widget, config: Config): nothing -> ???

proc runApp(): nothing -> {
    let widgets: Widgets = ???

    let config := Config {
        theme = "Nord",
        configDir = "~/.config/my_cool_app",
    }

    renderWidgets widgets config
}
```

This code is cumbersome to work with as `Config` must be passed around
everywhere. Config can be defined as a contextual parameter like so:

```rs
proc renderWidgets(widgets: Widgets)(using config: Config): nothing -> {
    widgets foreach widget -> renderWidget widget // `config` no longer needs to be provided manually
}

proc renderWidget(widget: Widget)(using config: Config): nothing -> ???

proc runApp(): nothing -> {
    let widgets: Widgets = ???

    let config := Config {
        theme = "Nord",
        configDir = "~/.config/my_cool_app",
    }

    given Config = config

    renderWidgets widgets
}
```

The `given` keyword specifies `config` as the instance to be provided whenever
one is required. This code can be simplified slightly.

```rs
// `Config` does not need to be named as it is only passed along to `renderWidget`
proc renderWidgets(widgets: Widgets)(using Config): nothing -> {
    widgets foreach widget -> renderWidget widget
}

proc renderWidget(widget: Widget)(using config: Config): nothing -> ???

proc runApp(): nothing -> {
    let widgets: Widgets = ???

    // `config` is also not used directly in `runApp` so it can be removed
    given Config = Config {
        theme = "Nord",
        configDir = "~/.config/my_cool_app",
    }

    renderWidgets widgets

    // note that a procedures contextual parameters can also be overridden at its call site like so:
    renderWidgets widgets(using Config = Config {
        theme = "Gruvbox",
        configDir = "~/.config/my_cool_app",
    })
}
```

### Mutable Contextual Parameters

These procedures currently cannot modify any state. Assuming our applications
screen data is stored in a `Canvas` type, that type can be provided contextually
to our procedures as a mutable parameter.

```rs
let Canvas :: ???

proc renderWidgets(widgets: Widgets)(using Config, mut Canvas): nothing -> {
    widgets foreach (widget) -> { renderWidget(widget) }
}

proc renderWidget(widget: Widget)(using config: Config, canvas: mut Canvas): nothing -> ???

proc runApp(): nothing -> {
    let mut canvas: Canvas = ???

    let widgets: Widgets = ???

    given Config = Config {
        theme = "Nord",
        configDir = "~/.config/my_cool_app",
    }

    given mut Canvas = canvas

    renderWidgets(widgets)
}
```

Contextual parameters are also used to mark
[side effects](Procedures.md#side-effects) and for general dependency injection.

```rs
trait Input   { ??? }
trait Physics { ??? }
trait Mesh    { ??? }

object Player {
    let field input:   Input
    let field physics: Physics
    let field mesh:    Mesh

    @constructor public proc new()(using Alloc, input: Input, physics: Physics, mesh: Mesh): Player -> {
        Player::init(input, physics, mesh)
    }

    @destructor public proc drop(take sole self)(using Alloc): nothing -> Allocator::destroy(self)
}

object InputSystem   implements Input   { ??? }
object PhysicsEngine implements Physics { ??? }
object MeshRenderer  implements Mesh    { ??? }

@main proc main(): nothing -> {
    given Input   = InputSystem::()
    given Physics = PhysicsEngine::()
    given Mesh    = MeshRenderer::()

    let player := Player::()
}
```
