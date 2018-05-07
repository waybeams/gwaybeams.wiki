In Go's type system, structs are more generalizable than the functions that create them.

I can define a function that accepts any concrete struct that implements an expected interface.
```golang
type DoSomething interface {
  Something()
}

type foo struct {}

func (f *foo) Something() {
  fmt.Println("foo.Something")
}

type bar struct {}

func (f *bar) Something() {
  fmt.Println("bar.Something")
}
```
I can then send a foo or a bar to this method:
```golang
func CallSomething(s DoSomething) {
  s.Something()
}

CallSomething(&foo{}) // foo.Something
CallSomething(&bar{}) // bar.Something
```
In idiomatic go, we're encouraged to create factory functions that return the concrete type that we're dealing with.
```golang
func NewFoo() *foo {
  return &foo{}
}

func NewBar() *bar {
  return &bar{}
}

// This works just fine, because these structs meet the
// requirements of the DoSomething interface.
CallSomething(NewFoo()) // foo.Something
CallSomething(NewBar()) // bar.Something
```
The trouble comes when we want to generalize the creation step.

```golang
func NewSomething(constr func() Something) Something {
   return constr()
}
// Fails to compile with:
// cannot use NewFoo (type func() *foo) as type func() DoSomething in argument to NewSomething
one := NewSomething(NewFoo)
```
I get it, a `*foo` is not the same as a `DoSomething`.

But if I can substitute a `*foo` for a `DoSomething` in an argument, why can't I substitute one in a function signature?

I recognize that the `NewFoo()` and `NewBar()` functions could return a `DoSomething` and will then work as expected, but generalizing at that location is explicitly not "idiomatic" and feels wrong to boot.

The Go Gods have spoken thusly:
## Thou may speak generally about things that exist, but creation shall forever remain explicit!
