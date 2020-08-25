
# uiz_draw_squarebutton_

Draws a quick button without any text, at specified position.<br>
Normally returns false, but true when the mouse is released.<br>
**Only works for uiZ objects**, as it uses some code to check some things.<br>
There is a _indenpenent version, which can be called from a non-uiZ object.<br>

## parameters

* **uiz_draw_squarebutton_independent(x1, y1, x2, y2, color, oncolor, incolor, alpha):** Draws a square button, but doesn't require a uiZ object.
  * **x1:** The x coordinate of the left side of your button.
  * **y1:** The y coordinate of the top side of your button.
  * **x2:** The x coordinate of the right side of your button.
  * **y2:** The y coordinate of the bottom side of your button.
  * **color:** the normal color, when the mouse is not over the button.
  * **oncolor:** The color of the button when the mouse is over it.
  * **incolor:** The color of the button when the mouse is pressing it.
  * **alpha:** The alpha of the button.

* **uiz_draw_squarebutton(x1, y1, x2, y2, color, oncolor, incolor, alpha):** Draws a square button on a uiZ object.
  * **x1:** The x coordinate of the left side of your button.
  * **y1:** The y coordinate of the top side of your button.
  * **x2:** The x coordinate of the right side of your button.
  * **y2:** The y coordinate of the bottom side of your button.
  * **color:** the normal color, when the mouse is not over the button.
  * **oncolor:** The color of the button when the mouse is over it.
  * **incolor:** The color of the button when the mouse is pressing it.
  * **alpha:** The alpha of the button.

* **mouseState = uiz_draw_squareButton_differentMouse_step(mx1,my1,mx2,my2):** Tests if the mouse is hovering over the coordinates provided to this function
  * **mouseState:** returns:
    * **0:** When the mouse is not over the square.
    * **1:** When the mouse hovers over the square.
    * **2:** When the mouse clicks the square.
    * **3:** When the mouse releases it's click on the square.
  * **mx1:** The x coordinate of the left side of your button.
  * **my1:** The y coordinate of the top side of your button.
  * **mx2:** The x coordinate of the right side of your button.
  * **my2:** The y coordinate of the bottom side of your button.

* **uiz_draw_squareButton_differentMouse_draw(x1, y1, x2, y2, color, oncolor, incolor, alpha, mx1, my1, mx2, my2):** Tests if the mouse is hovering over the coordinates provided to this function
  * **x1:** The x coordinate of the left side of your button.
  * **y1:** The y coordinate of the top side of your button.
  * **x2:** The x coordinate of the right side of your button.
  * **y2:** The y coordinate of the bottom side of your button.
  * **color:** the normal color, when the mouse is not over the button.
  * **oncolor:** The color of the button when the mouse is over it.
  * **incolor:** The color of the button when the mouse is pressing it.
  * **alpha:** The alpha of the button.
  * **mx1:** The x coordinate of the left side of the area in which to check for the mouse.
  * **my1:** The y coordinate of the top side of the area in which to check for the mouse.
  * **mx2:** The x coordinate of the right side of the area in which to check for the mouse.
  * **my2:** The y coordinate of the bottom side of the area in which to check for the mouse.
