
# obj_uiZ_easybutton

A simple to setup button. Can take simple small text like "ok", "yes" or "no". Draws a sprite stretched over the size of the object, but if that sprite is strechted too far then results can be poor.

## Property variables

* **color[c_white]:** the blend of color the button should have.
* **text[""]:** the text to draw inside the button.
* **textcolor[c_black]:** the color of the text to draw, if any. 
* **sprite[spr_uiZ_buttons]:** which sprite to use to draw the button. 
* **spraddto[0]:** If a sprite contains multiple buttons, this can be used to begin the drawing of the sprite at a certain image index.

## Readable variables

* **kmouseover:** a value holding information about the mouse

## Functions

* **uiz_easybutton_setcolor(instanceid,color,textcolor):**
  * **instanceid:** the instance id of the instance you want to modify
  * **color[c_white]:** the blend of color the button should have.
  * **textcolor[c_black]:** the color of the text to draw, if any.
* **uiz_easybutton_settext(instanceid,text):**
  * **instanceid:** the instance id of the instance you want to modify
  * **text[""]:** the text to draw inside the button.
* **uiz_easybutton_setsprite(instanceid,sprite,imageaddto):**
  * **instanceid:** the instance id of the instance you want to modify
  * **sprite[spr_uiZ_buttons]:** which sprite to use to draw the button. 
  * **imageaddto[0]:** If a sprite contains multiple buttons, this can be used to begin the drawing of the sprite at a certain image index.

## Visuals

<img src="objects/easybutton.png">
