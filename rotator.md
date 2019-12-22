
<p><b>obj_uiZ_rotator
</b><br>
This draws a sprite and rotates it using an animation.<br>
Sprite will always be made to a square and will be drawn as a square to prevent anything being drawn outside the object area.<br>
</p>
<p><b>Settings
</b><br>
-count[0]: How far rotated the object should be. Goes from 0 to 1 and is the value before an animation has been applied.<br>
-img[0]: which sprite image to use.<br>
-sprite[spr_uiZ_gear]: which sprite to use.<br>
-rotationtime[1]: how many seconds one rotation takes.<br>
-animation[uiz_straight]: What animation to use for the rotation.<br>
</p>
<p><b>Readable variables
</b><br>
-rotation: How far in degrees the sprite should rotate. Resets itself after 360 degrees.
</p>
<p><b>Functions
</b><br>
-uiz_rotator_setcount(instanceid,count[0] from 0 to 1)<br>
-uiz_rotator_setsprite(instanceid,sprite[-1],image[0])<br>
-uiz_rotator_setanimation(instanceid,animation[uiz_straight],time[1])<br>
-uiz_rotator_getrotation(instanceid)<br>
</p>
</BODY>
</HTML>
