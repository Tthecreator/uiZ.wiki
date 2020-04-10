
# obj_uiZ_gradientsquare

An square with different colors in every corner.
Can also have a single pixel border around it, also of diffrent colors for every corner.

## Property variables

* **color1[c_white]:** the color of the left-top.
* **color2[c_black]:** the color of the right-top.
* **color3[c_aqua]:** the color of the left-bottom.
* **color4[c_purple]:** the color of the right-bottom.
* **outline[true]:** wether to draw an one-pixel wide outline.
* **color5[c_maroon]:** the color of the left-top of the outline.
* **color6[c_red]:** the color of the right-top of the outline.
* **color7[c_yellow]:** the color of the left-bottom of the outline.
* **color8[c_orange]:** the color of the right-bottom of the outline.
* **istext[false]:** whether to draw the specified text.
* **text[I'm a unicorn]:** the text to draw on the left upper corner of the square.
* **font[-1]:** the font to use, a value of -1 means font will be ignored.

## Functions

* **uiz_gradientsquare_setcolors(instanceid,top-left,top-right,bottom-left,bottom-right):**
  * **instanceid:** the instance id of the instance you want to modify
  * **top-left[c_white]:** the color on the top-left of the square infill.
  * **top-right[c_black]:** the color on the top-right of the square infill.
  * **bottom-left[c_aqua]:** the color on the bottom-left of the square infill.
  * **bottom-right[c_purple]:** the color on the bottom-right of the square infill.
* **uiz_gradientsquare_setoutline(instanceid,enable,top-left,top-right,bottom-left,bottom-right):**
  * **instanceid:** the instance id of the instance you want to modify
  * **top-left[c_maroon]:** the color on the top-left of the square outline.
  * **top-right[c_red]:** the color on the top-right of the square outline.
  * **bottom-left[c_yellow]:** the color on the bottom-left of the square outline.
  * **bottom-right[c_orange]:** the color on the bottom-right of the square outline.
* **uiz_gradientsquare_settext(instanceid,enable[false],text[""],font[-1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **text[I'm a unicorn]:** the text to draw on the left upper corner of the square.
  * **font[-1]:** the font to use, a value of -1 means font will be ignored.

## Visuals

<img src="objects/gradientsquare.png">
