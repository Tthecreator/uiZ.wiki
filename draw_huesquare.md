
# draw_hueSquare(x, y, w, h, value)

draws a hue square. On the horizontal axis, a change of hue is displayed while on the vertical axis a gradient of saturation is displayed.

Uses a shader that is compatible with the uiz contain model.
If shaders aren't compatible then it uses a sprite, which might look a bit pixilated.

## Parameters

* **draw_hueSquare(x, y, w, h, value):** Draws a hue square
  * **x:** The x position of the hue square.
  * **y:** The y position of the hue square.
  * **w:** The width of the hue square.
  * **h:** The height of the hue square.
  * **value:** How dark/light the entire hue square should be.
