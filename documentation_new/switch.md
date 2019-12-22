
<p><b>obj_uiZ_switch
</b><br>
This is an object for inputting boolean values, trough something that looks like a switch.<br>
This is a sprite or a circle moving from left to right or from top to bottom.<br>
This does mean that YOUR OBJECT CAN'T BE SQUARE, IT HAS TO BE A RECTANGLE.<br>
</p>
<p><b>Settings
</b><br>
-value[false]: The value of the switch. Can also be read.<br>
-switchtime[1]: Time in seconds it takes for the switch knob to move from one side to the other.<br>
-animation[uiz_straight]: The animation used for moving the switch knob from one side to the other.<br>
-sprite[-1]: The sprite index of the switch knob that should be drawn. If this is equal to -1 then a circle will be drawn. If this is -2 only the background will be drawn.<br>
-spriteimg[0]: The image index of the sprite.<br>
-spritecolor[c_white]: The color blend of the sprite by default. Also the color of the circle when sprite=-1.<br>
-spriteoncolor[c_white]: The color blend of the sprite when the mouse hovers over it. Also the color of the circle when sprite=-1.<br>
-spriteincolor[c_white]: The color blend of the sprite when the mouse is pressing it. Also the color of the circle when sprite=-1.<br>
-knobsize[0.7]: The size of the know relative to the width or height (the smallest out of these 2 will be used). Diameter=min(width,height)*knobsize. Also applies to both the circle-drawn knob and the sprite knob.<br>
<br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
-texturescript[uiz_back_spritestitch_4way_plus]<br>
-sprite_normal[spr_uiZ_4way]<br>
-color_normal[c_white]<br>
-margin_normal[5]<br>
-sprite_texturemode[uiz_texturemode_fill]<br>
-border_texturemode[-1]<br>

-sprite_over[spr_uiZ_4way_over]<br>
-color_over[-1]<br>
-margin_over[-1]<br>

-sprite_in[spr_uiZ_4way_in]<br>
-color_in[-1]<br>
-margin_in[-1]<br>

-sprite_out[spr_uiZ_4way_in]<br>
-color_out[-1]<br>
-margin_out[-1]<br>

<br>
</p>
<p><b>Readable variables
</b><br>
-update: Whether the radiobox has just been clicked.<br>
-updated: Whether the radiobox has just been clicked.<br>
-value: Whether the selection circle is visible inside the box.<br>

</p>
<p><b>Functions
</b><br>
-uiz_switch_setvalue(instanceid,value[false])<br>
-uiz_switch_setknobsize(instanceid,knobsize[0.7])<br>
-uiz_switch_setanimation(instanceid,animation[uiz_straight],time[1])<br>
-uiz_switch_setsprite(instanceid,sprite[-1] -1 for primitive circle, image[0])<br>
-uiz_switch_setcolor(instanceid,sprite normal[c_white],sprite mouse over[c_white],sprite mouse click[c_white])<br>
-value=uiz_switch_getvalue(instanceid)<br>
</p>
</BODY>
</HTML>
