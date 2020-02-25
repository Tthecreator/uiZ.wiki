
# obj_uiZ_colorbox

A square that allows the user to input a certain color.
This is a square colored with a selected color, that pops up a window when clicked.
The window shows a hue square, various sliders for hsv and rgb. It also displays recently used colors which the user can select.

## Property variables

* **value:** You can change this variable to show/make the square a different color. This should be a standard game maker color.

## Readable variables

* **update:** Will update whenever the value changes in anyway (so also during animations).
* **updated:** Will update whenever a new value has been entered and is only true for one single step.
* **h**: hue value of the color.
* **s**: saturation value of the color.
* **v**: value value of the color.
* **r**: red value of the color.
* **g**: green value of the color.
* **b**: blue value of the color.

## Functions

* **uiz_colorbox_setcolor(instanceid,color):**
  * **instanceid:**  the instance id of the instance you want to modify
  * **color[c_black]:** the color that the colorbox is displaying and/or selecting.
* **color = uiz_colorbox_getcolor(instanceid):**
  * **color:** what color the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify
* **hue = uiz_colorbox_gethue(instanceid):**
  * **hue:** the hue of the color that the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify
* **saturation = uiz_colorbox_getsaturation(instanceid):**
  * **saturation:** the saturation of the color that the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify
* **value (in hsv) = uiz_colorbox_getvalue(instanceid):**
  * **value:** the value (from hsv) of the color that the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify
* **red = uiz_colorbox_getred(instanceid):**
  * **red:** the red part of the color that the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify
* **green = uiz_colorbox_getgreen(instanceid):**
  * **green:** the green part of the color that the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify
* **blue = uiz_colorbox_getblue(instanceid):**
  * **blue:** the blue part of the color that the colorbox is currently displaying
  * **instanceid:**  the instance id of the instance you want to modify

## Visuals

Note: these visuals are outdated!(yet still representable of what this would look like)  
<img src="objects/colorbox.png">
