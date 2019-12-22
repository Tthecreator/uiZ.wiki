
<p><b>obj_uiZ_3waybutton
</b><br>
Button made with slightly better scaling in mind.<br>
Has the ability of putting a sprite's images together to infinitely stretch the sprite in the horizontal direction, without it getting blurry.<br>
Can have text on it which is only contained within the width of the button, not it's height.<br>
The sprites can still be stretched in height, which can give a poor result.<br>
This button looks the best if the buttons width is bigger than the buttons height.<br>
Square sprites with a even number for the width/height work the best.
</p>
<p><b>Settings
</b><br>
-color[c_white]: the blend of color the button should have.<br>
-text[""]: the text to draw inside the button.<br>
-textcolor[c_black]: the color of the text to draw, if any. <br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-sprite[spr_uiZ_3partbutton]: which sprite to use to draw the button. <br>
-spraddto[0]: If a sprite contains multiple buttons, this can be used to begin the drawing of the sprite at a certain image index.<br>
</p>
<p><b>Functions
</b><br>
-uiz_3waybutton_setcolor(id,color)<br>
-uiz_3waybutton_settext(id,text,textcolor,font)<br>
-uiz_3waybutton_setsprite(instanceid,sprite,spraddto)<br>
</p>
<p><b>Readable variables
</b><br>
-kmouseover: a value holding information about the mouse<br>
-update: this is 1 when the mouse presses the button, else it is 0.<br>
-updated: this is 1 when the mouse releases the button, else it is 0.<br>
</p>
<p><b>Visuals
</b><br>
*note: For the visuals, a red button and sprite has been used, as it is easier to see.<br>
<img src="objects/3waybutton.png">
</p>




