s

<p><b>obj_uiZ_sliderstruct
</b><br>
This object is a type of structure but only shows a minimum of frames at a time.<br>
It allows you to create something like a "slideshow" of frames.<br>
There is a (either horizontal or vertical) row of frames that you can put stuff in.<br>
However, it only keeps the visible frames loaded (that normally only 1 frame or 2 frames if an animation is running).<br>
Because of this, you will need some extra code that recreates frames that have been unloaded before.<br>
</p>
<p><b>Settings
</b><br>
-frames[0]:The number of frames your object has. Setting this to 0 will still result in 1 frame.<br>
-animation[uiz_exponential_inout]: The animation used to switch between frames.<br>
-animationtime[0.25]: The time in seconds the animation used to switch between frames will last.<br>
-horizontal[true]: True if the frames should switch horizontally and false is they should be vertically stacked on top of each other.<br>
-mouseslide[true]: Allow the sides to "grab" the frame and swipe it to the next frame.<br>
-slideonwholeframe[false]: Allow the entire frame to be "grabbed" by the mouse. (Only has effect when mouseslide=true)<br>
-slidesize[0.3]: How big the areas on the side of the frames should be for "grabbing" the frames. (Only has effect when mouseslide=true and slideonwholeframe=false)<br>
-slidesizetype[dp]: The type of how big the areas on the side of the frames should be for "grabbing" the frames. (Only has effect when mouseslide=true and slideonwholeframe=false)<br>
-slidedist[1]: The minimum distance for a swipe to be registered and the frame to move to its new position even after the mouse has been released.<br>
-slidedisttype[dp]: The type for the minimum distance for a swipe to be registered and the frame to move to its new position even after the mouse has been released.<br>
-tabslider[0]: Allows you to chain a tabslider object to the sliderstruct. The objects will then react to each other. Leave to 0 for no tabslider.<br>

<br><br>
</p>
<p><b>Readable variables
</b><br>
-frame: The current frame being shown.<br>
-dir: The direction the frame is moving. -1 for left/top and 1 for right/bottom.<br>
-newframe: The newest created frame. (This frame should contain your objects)<br>
-linearvalue: How far the switch animation is activated. Ranges from 0 to 1.<br>
</p>
<p><b>Functions</b><br>
-<a href="sliderstruct_docheck.htm">uiz_sliderstruct_docheck(instance id)</a>
-<a href="sliderstruct_getnewframe.htm">uiz_sliderstruct_getnewframe(instance id)</a>
-<a href="sliderstruct_setframe.htm">uiz_sliderstruct_setframe(instance id, new frame number)</a>
-uiz_sliderstruct_setanimation(instanceid,animation[uiz_exponential_inout],time[0.25])<br>
-uiz_sliderstruct_setorientation(instanceid,horizonal[true])<br>
-uiz_sliderstruct_setmouse(instanceid,mouseslide[true],slideonwholeframe[false],slidesize[0.3],slidesizetype[dp],slidedist[1],slidedisttype[dp])<br>
-uiz_sliderstruct_settabslider(instanceid,tabslider instanceid[0])<br>
-frame=uiz_sliderstruct_getframe(instanceid)<br>

</p>
<p><b>Extra needed code
</b><br><br>
Because frames are destroyed after switching you will need to create the objects inside of it again.<br>
This can be done by using the following code:<br><br>
[CODE]<br>
switch(uiz_sliderstruct_docheck(sliderstruct)){<br>
case -1:<br>
<br>
break;<br>
case 0:<br>
//left frame<br>
var fr=uiz_sliderstruct_getnewframe(sliderstruct)<br>
frameobject=uiz_c(obj_uiZ_rotator)<br>
uiz_setparent(frameobject,fr)<br>
frameobject.posinframex=uiz_fill;<br>
frameobject.posinframey=uiz_fill;<br>
uiz_fixgeneralpos(frameobject)<br>
break;<br>
case 1:<br>
//middle frame<br>
var fr=uiz_sliderstruct_getnewframe(sliderstruct)<br>
frameobject=uiz_c(obj_uiZ_drawloadingcirc)<br>
uiz_setparent(frameobject,fr)<br>
frameobject.posinframex=uiz_fill;<br>
frameobject.posinframey=uiz_fill;<br>
uiz_fixgeneralpos(frameobject)<br>
break;<br>
case 2:<br>
//right frame<br>
var fr=uiz_sliderstruct_getnewframe(sliderstruct)<br>
frameobject=uiz_c(obj_uiZ_sprbutton)<br>
uiz_setparent(frameobject,fr)<br>
frameobject.posinframex=uiz_fill;<br>
frameobject.posinframey=uiz_fill;<br>
uiz_fixgeneralpos(frameobject)<br>
break;<br>
}<br>
[/CODE]<br><br>
This code uses a simple switch statement controller by a function uiz_sliderstruct_docheck(instance id) which you will need to give the instance id of a sliderstruct.<br>
Also, you will need to use uiz_sliderstruct_getnewframe(instance id) to get the frame that needs objects created in it.<br>
We are having a loose -1 case which gets activated when there is NO update. This has been added extra to prevent conflicts with potential default cases.<br>
</p>
</BODY>
</HTML>




</BODY>
</HTML>

