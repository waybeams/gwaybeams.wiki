# In Go, embed is not equal to extend, and failure to understand this fact is harmful!

No matter how many times Rob Pike tries to tell me this, I keep failing to hear him. Perhaps this has mostly to do with my own obstinance (I do have an oversupply from birth). Whatever the reason, I keep getting bit by this, so I'm publishing here for my future self and for posterity.

Despite the syntactical sugar that can make an instance of `type A` look like it might be a `type B`, struct embedding in Go is NOT inheritance. 

All embedded methods that directly access the embedded struct receive ONLY the embedded struct, and not what is typically viewed as the concrete (or in Go parlance, embedd-ing) struct.

```golang
type BaseType struct {}

func (t *BaseType) StoreMe() {
  // t is precisely what it says it is, and it will never,
  // ever, ever be a reference to any Composing struct.
  t.ref = t
}
```
When I embed that Base type and call StoreMe(), I don't get a reference to my embedding type, I get a reference to the embedded base type.
```golang
type SubType {
  BaseType
}

func (s *SubType) DoSomething() {
   s.StoreMe() // Stores a *BaseType, not a *SubType.
}
```

This example makes it look pretty obvious, but if you're experienced with just about any other C-like language, you might like to think you can implement some abstract functionality in one place and then embed it into some collection of more concrete implementations.

This. is. not. the. case.

The implication here is that every time I treat Go embed sugar as if it works like inheritance, I eventually find myself operating on what I thought was a concrete (outer) type, but is instead an instance of (what I think of as) the abstract base type. After much digging, it turns out some helper function deep in the bowels of the system is assigning a reference and that reference is not what I thought it would be.

In conclusion, don't pretend you can design an OO Composite structure out of abstract base types that are composed by things that are more specific. You have to invert the composition relationship and build some tree structure that then composes your concrete/specific types.

Here's a [Playground example](https://play.golang.org/p/BoQyjPbCK_P) of my most recent failure
 (and as a [Gist](https://gist.github.com/lukebayes/ae7eb488a30130cb84cc6f43b4c29629), just in case).

When the Go gods tell us, "[Go is about composition](https://commandcenter.blogspot.com/2012/06/less-is-exponentially-more.html)," they do not mean "about" in some gentle, fuzzy kind-hearted, post-modern, subjective, do-what-feels-right kind of way.

What they mean is:

## Thou shalt use composition and should ye consider any single thing as heritable, ye shall be struck down (sometime in the distant future) and then burned for all eternity!