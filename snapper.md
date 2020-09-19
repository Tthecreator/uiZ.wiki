# Snapper

The snapper is a small feature of uiZ, which draws a single 6x6px square, supposed to indicate when the mouse has middle clicked on a scrollable area, and that the object is now scrolling with mouse movement. The snapper implementation only draws the snapper, the actual movement implementation has to be done by objects themselves.

## Functions

These functions can be used:

* **uiz_snapper_enable(x,y):** Enable the snapper at a given position. It will be drawn every step until it is disabled again.
  * **x:** The x position to draw the snapper.
  * **y:** The y position to draw the snapper.
* **uiz_snapper_disable():** Disable the drawing of the snapper.
