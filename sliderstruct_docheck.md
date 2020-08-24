
<p><b>uiz_sliderstruct_docheck(instance id)
</b><br>
This will take any sliderstruct and return -1 if nothing needs to happen and will return the frame number (where 0 is left/top) if a new frame needs to be created. (wont return an instance id)<br>
Is advised to be used in a switch statement like follows:<br><br>
[CODE]<br>
switch(uiz_sliderstruct_docheck(sliderstruct)){<br>
case -1:<br>
<br>
break;<br>
case 0:<br>
//left frame<br>
var fr=uiz_sliderstruct_getnewframe(sliderstruct)<br>
frameobject=uiz_c(obj_uiZ_rotator)<br>
uiz_setParent(frameobject,fr)<br>
frameobject.posinframex=uiz_fill;<br>
frameobject.posinframey=uiz_fill;<br>
uiz_fixgeneralpos(frameobject)<br>
break;<br>
case 1:<br>
//middle frame<br>
var fr=uiz_sliderstruct_getnewframe(sliderstruct)<br>
frameobject=uiz_c(obj_uiZ_drawloadingcirc)<br>
uiz_setParent(frameobject,fr)<br>
frameobject.posinframex=uiz_fill;<br>
frameobject.posinframey=uiz_fill;<br>
uiz_fixgeneralpos(frameobject)<br>
break;<br>
case 2:<br>
//right frame<br>
var fr=uiz_sliderstruct_getnewframe(sliderstruct)<br>
frameobject=uiz_c(obj_uiZ_sprbutton)<br>
uiz_setParent(frameobject,fr)<br>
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



