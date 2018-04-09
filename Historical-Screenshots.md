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