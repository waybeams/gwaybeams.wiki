![States Are Bad. mmmkay?](https://github.com/waybeams/waybeams/blob/master/media/wiki/statesarebad.jpg)

Despite the dire warnings, sometimes we need State and here's some info on how to get you some State in Waybeams.

A component `State` is a named bag of `ComponentOptions`, even (optionally) including the `Children()` option to recompose a component when it enters the named State.

Any given state can be created using the `AddState` method (or option) on components.

Whichever state is added first, will automatically be applied when the component is instantiated. Unless another name is more appropriate, we usually name this the "default" state.

When a component enters a given state, the associated bag of options will be executed and the component will be invalidated so that updates can be rendered in the next frame.

Here's an example of a component with some custom states:
```go
ColorBox := NewComponentFactory("CustomBox", NewComponent,
              Width(50), Height(50),
              State("red", BgColor(0xff0000ff),
              State("green", BgColor(0x00ff00ff)),
              State("blue", BgColor(0x0000ffff))

// Instantiate a 50x50 box with a green background.
ColorBox(NewBuilder(), SetState("green"))
```