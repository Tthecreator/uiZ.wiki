
<p><b>obj_uiZ_drawsprite
</b><br>
An object that simply draws a sprite.<br>
The sprite is streched accordingly to the posvalw and posvalh values.<br>
The color value will have no effect on black sprites.<br>
</p>
<p><b>Settings
</b><br>
-spraddto[0]: A value that will be added to the image index of the sprite to draw. Can be used as image_index if image_speed is set to 0.<br>
-image_speed[0]: How fast the sprite should animate. 0 for no movement, 1 for 1 frame per step. See the game maker manual for more info.<br>
-sprite[spr_uiz_designerlogo]: What sprite to use.<br>
-color[c_white]: The color to blend the sprite with.(c_white for no blending).<br>
</p>
<p><b>Readable variables
</b><br>
none
</p>
<p><b>Functions
</b><br>
-uiz_drawsprite_setcolor(instanceid,color[c_white])<br>
-uiz_drawsprite_setsprite(instanceid,sprite[spr_uiz_designerlogo,image[0])<br>
-uiz_drawsprite_setspeed(instanceid,image_speed[0])<br>
</p>
<p><b>Visuals
</b><br>
<img src="objects/drawsprite.png">
</p>


