# uiz_mouse_getStateWithin(x1, y1, x2, y2)

Returns the state of the mouse, given a set of coordinates.

## Function

* **mouseState = uiz_mouse_getStateWithin(x1, y1, x2, y2):**
  * **mouseState:** Returns the state of the mouse within the given area. This can be any of these states:
    * **uiz_nomouse**
    * **uiz_mouseover**
    * **uiz_mouseclick**
    * **uiz_mousepressed**
    * **uiz_mousereleased**
  * **x1:** The x coordinate of the left side of your area.
  * **y1:** The y coordinate of the top side of your area.
  * **x2:** The x coordinate of the right side of your area.
  * **y2:** The y coordinate of the bottom side of your area.
