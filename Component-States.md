# States'r bad. m'kay.

A component State is a named bag of `ComponentOptions` and can even include the `Children()` option to recompose a component when it enters the named State.

Any given state can be assigned using the `SetState` method on component or the `SetState` `ComponentOption`.

When a component enters a given state, the associated bag of options will be executed and the component will be invalidated so that updates can be rendered in the next frame.
