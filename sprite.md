
# obj_uiZ_sprite

An object that simply draws a sprite.
The sprite is streched accordingly to the posvalw and posvalh values.
The color value will have no effect on black sprites.

## Settings

* **image_spf[0]:** How fast the sprite should animate in seconds per frame. 0 for no movement, 1 for 1 frame per second. 2 for 0.5 fps.
* **sprite_index[spr_uiz_designerlogo]:** What sprite to use.
* **image_index[0]:** What frame to use from the given sprite.
* **image_blend[c_white]:** The color to blend the sprite with.(c_white for no blending).

## Functions

* **uiz_drawsprite_setcolor(instanceid,color):**
  * **instanceid:** the instance id of the instance you want to modify
  * **color[c_white]:** The color to blend the sprite with.(c_white for no blending).
* **uiz_drawsprite_setsprite(instanceid,sprite,image):**
  * **instanceid:** the instance id of the instance you want to modify
  * **sprite[spr_uiz_designerlogo]:** What sprite to use.
  * **image[0]:** What frame to use from the given sprite.
* **uiz_drawsprite_setspeed(instanceid,image_speed):**
  * **instanceid:** the instance id of the instance you want to modify
  * **image_speed[0]:** How fast the sprite should animate in seconds per frame. 0 for no movement, 1 for 1 frame per second. 2 for 0.5 fps.

## Visuals

<img src="objects/drawsprite.png">
