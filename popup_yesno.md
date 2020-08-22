
<p>
<b>uiz_popup_yesno(text,windowtext,blockbackground,[optional]font)</b><br>
Takes either 3 or 4 arguments.<br>
Allows you to create a quick popup message with a "yes" and a "no" button.<br>
The size of the popup will be automaticly adjusted depending on the string.<br>
Returns the id of a windowid or frameid, depending on the value of argument 2(block background).
0-text: The text to be displayed withing the message.<br>
1-windowtext: the name of the window displayed in the left top.<br>
2-block background: bool whether to create a halp opaque gray pane preventing any mouseclicks in the background.<br>
3-font: optional. Set the font of argument 0(text).<br>
</p>
<p>
<b>How to customize even further?</b><br>
The window exists out of the following objects:<br>
-obj_uiZ_windowholder;<br>
-obj_uiZ_drawtextlines;<br>
-obj_uiZ_square if block background is on.<br>
-two "obj_uiZ_3waybutton", one for "yes" and one for "no"<br>
<br>
In the examples below, "r" refers to the returned item by uiz_popup_ok().<br>
The obj_uiZ_windowholder object can always be accessed trough "r.window".<br>
The obj_uiZ_drawtextlines object can always be accessed trough "r.textlines".<br>
The obj_uiZ_square can be accessed trough "r.square", but only if argument2 is true.<br>
The yes and no obj_uiz_3waybuttons can be accessed trough "r.nobutton" and "r.yesbutton".<br>
The mainframe of the window can always be accessed trough "r.window.mainframe"<br>
Look at the other articles on how these objects work, and how they can be customized.<br>
There is no obj_uiZ_popupok object for a yes/no window.<br>
</p>
<p>
<b>Detecting when "yes" or "no" has been pressed</b><br>
this can be done using the following if statement in a step event:<br>
"if instance_exists(r.yesbutton) and r.yesbutton.kmouseover=2 then{<br>
//yes!<br>
CODE A<br>
}else{<br>
if instance_exists(r.nobutton) and r.nobutton.kmouseover=2 then{<br>
//no!<br>
CODE A<br>
}<br>
}"<br>
<br>
CODE A changes depending on whether you are using a background (if  argument2=true).
if argument2=true then this code is used:<br>
uiz_destroyObject_animation(r,uiz_zero,uiz_zero,uiz_acceldecel,1)<br>
uiz_destroyObject_animation_default(r.window)<br>
else this code is used(argument2=false):<br>
uiz_destroyObject_animation_default(r)<br>
</p>
</BODY>
</HTML>


