
# obj_uiZ_square

Simple square with optional outline and optional text.

## Property Variables

* **color[c_white]:** The color the square should be.
* **ouline[false]:** Whether there should have an one pixel wide outline.
* **outlinecolor[c_black]:** The color of the outline.
* **outlinealpha[1]:** Alpha of the outline of the square (which will be multiplied by the general alpha value.) (See [**built in object-variables and functions**](builtinvariables))
* **text[""]:** Optional text to draw on the left upper corner of the square.
* **font[-1]:** the font to use, a value of -1 means font will be ignored.
* **textcolor[c_black]:** the color of the text to draw.
* **textalpha[1]:** Alpha value for the text which will be multiplied by the general alpha value. (See [**built in object-variables and functions**](builtinvariables))

## Functions

* **uiz_square_setcolor(instanceid,color[c_white]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **color:** The color the square should be.
* **uiz_square_setoutline(instanceid,enabled[false],color[c_black],alpha[1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **enabled:** Whether there should have an one pixel wide outline.
  * **color:** The color of the outline.
  * **alpha:** Alpha of the outline of the square (which will be multiplied by the general alpha value.) (See [**built in object-variables and functions**](builtinvariables))
* **uiz_square_settext(instanceid,text[""]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **text:** Optional text to draw on the left upper corner of the square. Leave this "" for no text.
* **uiz_square_settextsettings(instanceid,font[-1],color[c_black],alpha[1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **font:** the font to use, a value of -1 means font will be ignored.
  * **color:** the color of the text to draw.
  * **alpha:** Alpha value for the text which will be multiplied by the general alpha value. (See [**built in object-variables and functions**](builtinvariables))

## Visuals

<img src="objects/square.png">
