![States Are Bad. mmmkay?](https://github.com/waybeams/waybeams/blob/master/media/wiki/statesarebad.jpg)

Despite the warning, sometimes we need State and here's some info on how to get you some State in Waybeams.

A component State is a named bag of `ComponentOptions`, optionally including the `Children()` option to recompose a component when it enters the named State.

Any given state can be assigned using the `SetState` method on component or the `SetState` `ComponentOption`.

When a component enters a given state, the associated bag of options will be executed and the component will be invalidated so that updates can be rendered in the next frame.

Here's the rub.

Because we don't know what your named bag of options did to a given component, you'll need to define the special "default" state to undo whatever your custom state options did when we entered that state. If you provide a state named, "default", the Builder will call SetState("default") when the component is initialized. This is also how you would return your component to it's "default" state.

Here's an example of a component with some custom states:
```go
ColorBox := NewComponentFactory("CustomBox", NewComponent,
              Width(50), Height(50),
              State("default", BgColor(0xff0000ff),
              State("green", BgColor(0x00ff00ff)),
              State("blue", BgColor(0x0000ffff))

// Instantiate a 50x50 box with a green background.
ColorBox(NewBuilder(), SetState("green"))
```