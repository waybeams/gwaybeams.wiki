# April 28, 2018
![](https://github.com/lukebayes/epiphyte/blob/master/media/screens/ScreenRec-2018-04-28.gif)
* Introduced TextInput and preliminary text handling
* Fixed button states
* Fixed button events
* Introduced focus support
* Fixed/Introduced cursor handling
* Introduced CircleCI integration
* Added OpenTestWindow() to support testing visual components

# April 23, 2018
![](https://github.com/lukebayes/epiphyte/blob/master/media/screens/ScreenShot-2018-04-23.png)
* Introduced Focusable (interactive) interface
* Implemented Focusable on Component
* Introduced preliminary support for mouse movement in NanoWindow and Component
* Introduced preliminary support for Gutter layout spacing
* Introduced preliminary support for QuerySelector and QuerySelectorAll
* Introduced fake Time package for testing temporal features (like animations)
* Introduced preliminary event system with support for bubbling


# April 15, 2018
![](https://raw.githubusercontent.com/lukebayes/epiphyte/master/media/screens/ScreenShot-2018-04-15.png)
* Introduced Traits system that allows us to apply bags of property values to slices of the component tree
* Introduced Transition system, still very sparse (no orchestration and not working across Recompose() calls
* Introduced Fake Time package to make testing simpler
* Moved Frame Loop into Builder and out of concrete window (still work to do extracting platform stuff out of concrete window implementations)

## Current Considerations
* Whether concrete platform implementation code belongs in functions or objects (Glfw, Nano, Android, etc.)
* Implementation details on component reuse across Recompose() calls
* Ideas for breaking up Component mega struct
* Ideas for creating packages for implementation code in module while avoiding circular dependencies

# April 9, 2018
![](https://raw.githubusercontent.com/lukebayes/epiphyte/master/media/screens/ScreenShot-2018-04-09.png)
* Flexible box layouts are mostly working. Still need:
   * Fix rounding issues that make resizing jumpy
   * Add gutter support
   * Containers without flex should draw to their children's dimensions + padding
   * More...
* Switched backend from Cairo to Nanovgo: Wasn't able to get Pango installed/wired up at all, and Cairo felt too heavy without it.
* Working on async invalidation/dirty-marking of components. Not there yet.
* Working on component definition patterns. Not there yet.
* Decided that instead of Styles, to implement "Traits." Any component property can be assigned, need to figure out how to manage heritable properties.
* Basic text is rendering on screen
* Improved layout implementations. Not there yet.