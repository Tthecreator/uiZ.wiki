
<p><b>
</b><br>
A simple radiobutton giving input for values for a list.<br>
You can use the variable "group" to a specific value, to make sure that all objects which also have that specific value for "group" will all be deselected.<br>
Once the radiobutton has been selected, it can't be deselected anymore until another radiobutton from the same group has been clicked.<br>
The selection circle in the middle will be drawn using draw_circle().<br>
</p>
<p><b>Settings
</b><br>
-checkcolor[c_black] The color the middle circel will have.<br>
-checkoncolor[c_dkgray] The color the checkmark will have when the mouse is over the checkbox.<br>
-checkincolor[c_black] The color the checkmark will have when the mouse clicks the checkbox.<br>
-outline[false]: Whether the selection circle should have an outline.<br>
-outlinecolor[c_black]: The color of the outline.<br>
-outlineoncolor[c_black]: The color of the outline when the mouse hovers over the object.<br>
-outlineoncolor[c_black]: The color of the outline when the mouse clicks the object.<br>
-circlesize[0.6]: The diameter of the selection circle.<br>
-circlesizetype[fc]: The type of distance for circlesize.<br>
-group[""]: A variable which can be both a string or a real number. This groups multiple radioboxes together who all have the same value for group.
<br>
-sprite[-1]: The sprite index of the checkmark that should be drawn. If this is equal to -1 then a primitive-checkmark will be drawn. If this is -2 only the background will be drawn.<br>
-spriteimg[0]: The image index of the sprite.<br>
-spritecolor[c_white]: The color blend of the sprite by default.<br>
-spriteoncolor[c_white]: The color blend of the sprite when the mouse hovers over it.<br>
-spriteincolor[c_white]: The color blend of the sprite when the mouse is pressing it.<br>
<br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
<br>
</p>
<p><b>Functions
</b><br>
-uiz_radiobox_setcheckcolor(instanceid,normal[c_black],mouse over[c_dkgray],mouse click[c_black])<br>
-uiz_radiobox_setoutlinecolor(instanceid,normal[c_black],mouse over[c_black],mouse click[c_black])<br>
-uiz_radiobox_setoutline(instanceid,enabled[false])<br>
-uiz_radiobox_setcirclesize(instanceid,size[0.6],type[fc])<br>
-uiz_radiobox_setgroup(instanceid,group[""] real or string)<br>
-uiz_radiobox_setsprite(instanceid,sprite[-1],image[0],color[c_white],mouse over color[c_white],mouse click color[c_white])<br>
-uiz_radiobox_setvalue(instanceid,value[false])<br>
-value=uiz_radiobox_getvalue(instanceid)<br>
</p>
<p><b>Readable variables
</b><br>
-update: Whether the radiobox has just been clicked.<br>
-updated: Whether the radiobox has just been clicked.<br>
-value: Whether the selection circle is visible inside the box.<br>
</p>
<p><b>Visuals
</b><br>
<img src="objects/radiobox.png">
</p>

</BODY>
</HTML>
