![States Are Bad. mmmkay?](https://github.com/waybeams/waybeams/blob/master/media/wiki/statesarebad.jpg)

Despite the warning, sometimes we need State and here's some info on how to get you some State in Waybeams.

A component State is a named bag of `ComponentOptions`, optionally including the `Children()` option to recompose a component when it enters the named State.

Any given state can be assigned using the `SetState` method on component or the `SetState` `ComponentOption`.

When a component enters a given state, the associated bag of options will be executed and the component will be invalidated so that updates can be rendered in the next frame.

If the component State is set back to "default," all of the options that were originally assigned to the component will be re-applied, very likely wasting lots of work. To avoid this, create a new State named "default" and only update those properties that your other states manipulate.

Here's an example of a component with some custom states and the "default" override:
```go
ColorBox := NewComponentFactory("CustomBox", NewComponent,
              Width(50), Height(50),
              State("default", BgColor(0xff0000ff),
              State("green", BgColor(0x00ff00ff)),
              State("blue", BgColor(0x0000ffff))

// Instantiate a 50x50 box with a green background.
ColorBox(NewBuilder(), SetState("green"))
```