

<p><b>
</b><br>
A simple checkbox giving input for boolean values.<br>
The checkmark will be drawn by using a primitive unless a sprite is set.<br>
</p>
<p><b>Settings
</b><br>
-checkcolor[c_black] The color the checkmark will have.<br>
-checkoncolor[c_dkgray] The color the checkmark will have when the mouse is over the checkbox.<br>
-checkincolor[c_black] The color the checkmark will have when the mouse clicks the checkbox.<br>
-margin[2]: The distance in pixels between the edge of the object and the checkmark.<br>
-value[false]: Whether the checkbox should or shouldn't display a checkmark. This variable can also be read.<br>
-sprite[-1]: The sprite index of the checkmark that should be drawn. If this is equal to -1 then a primitive-checkmark will be drawn. If this is -2 only the background will be drawn.<br>
-spriteimg[0]: The image index of the sprite.<br>
-spritecolor[c_white]: The color blend of the sprite by default.<br>
-spriteoncolor[c_white]: The color blend of the sprite when the mouse hovers over it.<br>
-spriteincolor[c_white]: The color blend of the sprite when the mouse is pressing it.<br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Readable variables
</b><br>
-update: Whether the checkbox has just been clicked.<br>
-updated: Whether the checkbox has just been clicked.<br>
-value: Whether the checkmark is visible inside the box.<br>
</p>
<p><b>Functions
</b><br>
-uiz_checkbox_setcheckmarkcolor(instanceid,checkmark color,checkmark on color,checkmark in color)<br>
-uiz_checkbox_setcheckmarkmargin(instanceid,margin)<br>
-uiz_checkbox_setspritecolor(instanceid,sprite color,sprite on color,sprite in color)<br>
-uiz_checkbox_setvalue(instanceid,value)<br>
-uiz_checkbox_togglevalue(instanceid)<br>
-value=uiz_checkbox_getvalue(instanceid)<br>
-updated=uiz_checkbox_hasupdated(instanceid)<br>

</p>
<p><b>Visuals
</b><br>
<img src="objects/checkbox.png">
</p>


