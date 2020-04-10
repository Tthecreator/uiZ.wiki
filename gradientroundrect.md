# obj_uiZ_gradientroundrect

Draws a rectangle with rounded corners of the given radius, colouring it with a gradient of two colours. (-gm manual)
Uses the draw_roundrect_colour_ext function.
color3 is the center color of the outline, which has no effect.

## Settings

* **color1[c_white]:** The color in the middle.
* **color2[c_black]:** The color around the edge.
* **outline[true]:** Whether to draw an outline.
* **color4[c_aqua]:** The color of the outline around the edge.
* **radx[20]:** The radius of the curve along the x axis from the rectangle corners.(-gm manual)
* **rady[20]:** The radius of the curve along the y axis from the rectangle corners.(-gm manual)

## Functions

* **uiz_gradientroundrect_setcolor(instanceid,middle[c_white],outside[c_black]):**Set the color of the inner roundrect (so excluding the border)
  * **instanceid:** the instance id of the instance you want to modify
  * **middle[c_white]:** The color in the middle.
  * **outside[c_black]:** The color around the edge.
* **uiz_gradientroundrect_setoutline(instanceid,enable[true],color[c_aqua]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **enable[true]:** Whether to draw an outline.
  * **color[c_aqua]:** The color of the outline around the edge.
* **uiz_gradientroundrect_setcorners(instanceid,radiusX[20],radiusY[20]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **radiusX[20]:** The radius of the curve along the x axis from the rectangle corners.(-gm manual)
  * **radiusY[20]:** The radius of the curve along the y axis from the rectangle corners.(-gm manual)

## Visuals

<img src="objects/gradientroundrect.png">
