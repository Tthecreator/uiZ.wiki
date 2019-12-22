
<p><b>obj_uiZ_spriteanimationbutton
</b><br>
This is a object is just a button for inputting boolean values, but it uses a sprite driven animation.<br>
The sprite exists out of two parts: one opening and one closing animation.<br>
These two parts can be of different lengths but the total sprite size should be a minimal of 3 images.<br>
The animation of the sprite should preferably be a linear animation because uiz adds animations afterwards.<br>
There is a frame called the "endframe". When the value of the button is "true" and all animation are finished then the endframe in the sprite will be displayed.<br>
When the value of the button is "false" and all animation are finished then frame 0 in the sprite will be displayed.<br>
The first part of the sprite should be the "on animation" or the button becoming "true" while it was "false" before.<br>
Then an endframe should come.<br>
After the endframe there should be the closing animation.<br>
<br>
By default the sprite is a menu button that changes into a back button.<br>
</p>
<p><b>Settings
</b><br>
-sprite[spr_uiz_menuanimationbutton]: The sprite to use.<br>
-color[c_white]: The color blend at which the sprite should be drawn.<br>
-endframe[75]: This should be the sprite number at which the opening animation is done. And the sprite which gets displayed when the value of the button is true.<br>
-value[false]: The value of the button. Can be changed in runtime and the animaiton will be displayed as if the mouse was clicking it.<br>
-animationin[uiz_acceldecel]: The animation to use for when the button is being set to "true".<br>
-animationintime[1]: The time in seconds it will take for "animationin" to happen.<br>
-animationout[uiz_acceldecel]: The animation to use for when the button is being set to "false".<br>
-animationouttime[1]: The time in seconds it will take for "animationout" to happen.<br>
</p>
<p><b>Readable variables
</b><br>
-update: Whenever an animation is going on, this will be true.<br>
-updated: Whenever the user has clicked the button, this will be true but only for one step.<br>
-value: Boolean holding the value of the button.<br>
</p>
<p><b>Functions
</b><br>
-uiz_spriteanimationbutton_getintervalue(instance id): Gives a interpolated but not animated value of the state of the button, ranging from 0 to 1.<br>
-uiz_spriteanimationbutton_getintervalue_animation(instance id): Gives a interpolated and animated value of the state of the button, ranging from 0 to 1.<br>
-uiz_spriteanimationbutton_isinanimation(instance id): Returns bool whether the button is in an animation.<br>
-uiz_spriteanimationbutton_setvalue(instance id,linearvalue,tovalue,update): Change the state of the button and it's animation.<br>
-uiz_spriteanimationbutton_setcolor(instanceid,color[c_white])<br>
-uiz_spriteanimationbutton_setsprite(instanceid,sprite[spr_uiz_menuanimationbutton],endframe[75])<br>
-uiz_spriteanimationbutton_setanimation(instanceid,animationin[uiz_acceldecel],animationintime[1],animationout[uiz_acceldecel],animationouttime[1])<br>
-value=uiz_spriteanimationbutton_getvalue(instanceid)<br>
</p>
</BODY>
</HTML>
