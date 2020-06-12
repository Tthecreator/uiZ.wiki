# obj_uiZ_squarebutton

Very simple and basic button based on simple primitives. It consists of a square with an outline and some text centered in the middle.

## Settings

* **color[c_white]:** the color the square should have.
* **oncolor[c_ltgray]:** the color the square should have when the mouse hovers over it.
* **incolor[c_gray]:** the color the square should have when it is pressed.
* **outline[true]:** whether the square should have an one-pixel outline.
* **outlinecolor[c_black]:** the color the outline should have.
* **outlineoncolor[c_gray]:** the color the outline should have when the mouse hovers over it.
* **outlineincolor[c_white]:** the color the outline should have when it is pressed.
* **outlinealpha[1]:** Alpha value for the outline which will be multiplied by the general alpha value. (See [**built in object-variables and functions**](builtinvariables))
* **text[""]:** the text to draw in the middle of the square.
* **font[-1]:** the font to use, a value of -1 means font will be ignored.
* **textcolor[c_black]:** the color of the text to draw.
* **textalpha[1]:** Alpha value for the text which will be multiplied by the general alpha value. (See [**built in object-variables and functions**](builtinvariables))

## Functions

* **uiz_squarebutton_setcolor(instanceid,normal[c_white],mouse over[c_ltgray],mouse click[c_gray]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **normal:** the color the square should have.
  * **mouse over:** the color the square should have when the mouse hovers over it.
  * **mouse click:** the color the square should have when it is pressed.
* **uiz_squarebutton_setoutlinecolor(instanceid,enabled[true],normal[c_white],mouse over[c_ltgray],mouse click[c_gray],alpha[1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **enabled:** whether the square should have an one-pixel outline.
  * **normal:** the color the outline should have.
  * **mouse over:** the color the outline should have when the mouse hovers over it.
  * **mouse click:** the color the outline should have when it is pressed.
  * **alpha:** Alpha value for the outline which will be multiplied by the general alpha value. (See [**built in object-variables and functions**](builtinvariables))
* **uiz_squarebutton_settext(instanceid,text[""]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **text:** the text to draw in the middle of the square.
* **uiz_squarebutton_settextsettings(instanceid,font[-1],color[c_black],alpha[1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **font[-1]:** the font to use, a value of -1 means font will be ignored.
  * **color[c_black]:** the color of the text to draw.
  * **alpha[1]:** Alpha value for the text which will be multiplied by the general alpha value. (See [**built in object-variables and functions**](builtinvariables))

## Visuals

<img src="objects/squarebutton.png">
