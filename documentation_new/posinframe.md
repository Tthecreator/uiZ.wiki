
<p>
These variables affect in what way the variables posvalx, posvaly, posvalw, posvalh, topframemargin, leftframemargin, rightframemargin, frameframemargin react.<br>
They can also make these variables ineffective.<br>
You can use this to set the "mode" of how an object is placed.
</p>
<p>
In the codes in the table below "p." is referring to the parent and "spx" refers to a corresponding "setpointx/y" value.<br>
*These variables can differ with different combinations of posinframex and posinframey.<br>
** "all" refers only to the variables  "posvalx", "posvaly", "posvalw", "posvalwtype", "posvalh" and "posvalhtype" . The first point also applies to **.<br>
Picking any other values that the given constants can result in an error which will be given inside the compile log. Will behave like uiz_static in that case.<br>
These constants do not all apply to "posvalwtype" and "posvalhtype".
There are a few constants this variable can be set to:<br>
<table border="1">
<tr><td>uiz_snapleft</td><td>

Places the object on the left side of the parent (not of the screen, unless no parent is set).<br>
Obeys the "leftframemargin" variable that needs to be set on the object that should obey it.<br>
Only has effect on the x coordinates.<br>
Disables the variable "posvalx" variable, but enables the "posvalw" and "posvalwtype" variables.<br>
NOT the same as uiz_left<br>
Default setpointx=uiz_left (applies if set to uiz_auto)<br>
Calculated using: "leftframemargin-width*spx"
</td></tr>

<tr><td>uiz_snapright</td><td>
Places the object on the right side of the parent (not of the screen, unless no parent is set).<br>
Obeys the "rightframemargin" variable that needs to be set on the object that should obey it.<br>
Only has effect on the x coordinates.<br>
Disables the variable "posvalx" variable, but enables the "posvalw" and "posvalwtype" variables.<br>
NOT the same as uiz_right<br>
Default setpointx=uiz_right (applies if set to uiz_auto)<br>
Calculated using: "p.width-rightframemargin-width*spx"
</td></tr>

<tr><td>uiz_snaptop</td><td>
Places the object on the top side of the parent (not of the screen, unless no parent is set).<br>
Obeys the "topframemargin" variable that needs to be set on the object that should obey it.<br>
Only has effect on the y coordinates.<br>
Disables the variable "posvaly" variable, but enables the "posvalh" and "posvalhtype" variables.<br>
NOT the same as uiz_top<br>
Default setpointy=uiz_top (applies if set to uiz_auto)<br>
Calculated using: "topframemargin-height*spx"
</td></tr>

<tr><td>uiz_snapbottom</td><td>
Places the object on the bottom side of the parent (not of the screen, unless no parent is set).<br>
Obeys the "bottomframemargin" variable that needs to be set on the object that should obey it.<br>
Only has effect on the y coordinates.<br>
Disables the variable "posvaly" variable, but enables the "posvalh" and "posvalhtype" variables.<br>
NOT the same as uiz_bottom<br>
Default setpointy=uiz_bottom (applies if set to uiz_auto)<br>
Calculated using: "p.height-bottomframemargin-height*spx"
</td></tr>

<tr><td>uiz_center</td><td>
Places the object in the middle of the parent (not of the screen, unless no parent is set).<br>
Can be set for both "posinframex" and "posinframey".<br>
*Disables the variable "posvalx" and "posvaly" variable, but enables the "posvalw", "posvalwtype", "posvalh" and "posvalhtype" variables.*<br>
NOT the same as uiz_middle<br>
Default setpointx=uiz_middle (applies if set to uiz_auto)<br>
Default setpointy=uiz_middle (applies if set to uiz_auto)<br>
Calculated using: "p.height-bottomframemargin-height*spx"
</td></tr>

<tr><td>uiz_fill</td><td>
Fills the object in parent (not of the screen, unless no parent is set).<br>
*Obeys the "leftframemargin", "rightframemargin", "topframemargin" and "bottomframemargin" variable that needs to be set on the object that should obey it.*<br>
Can be set for both "posinframex" and "posinframey".<br>
*Disables the variable "posvalx", "posvaly", "posvalw", "posvalwtype", "posvalh" and "posvalhtype"  variables.*<br>
NOT the same as uiz_middle<br>
setpointx/y have no effect on uiz_fill<br>
Calculated using: "x=leftframemargin; width=p.width-rightframemargin-leftframemargin;"<br>
or: "y=topframemargin; height=p.height-bottomframemargin-topframemargin;"
</td></tr>

<tr><td>px</td><td>
Places the object an amount of pixels inside the parent..<br>
Stands for "pixel".<br>
A value of 100 px will mean the position will be 100 pixels away from the left/top side of the parent.<br>
A value of 0 px will mean the position will be on the left/top side of the parent.<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "x=posvalx-width*spx;"<br>
or: "y=posvaly-height*spx;"
</td></tr>

<tr><td>fc</td><td>
Places the object relative to the size of the parent.<br>
Stands for "factor".<br>
A value of 1 fc will mean the position will be on the right/bottom side of the parent.<br>
A value of 0 fc will mean the position will be on the left/top side of the parent.<br>
A value of 0.5 fc will mean the position will be in the middle of the parent.<br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "x=posvalx*p.width-width*spx;"<br>
or: "y=posvaly*p.height-height*spx;"
</td></tr>

<tr><td>fcx</td><td>
Places the object relative to the width of the parent.<br>
Stands for "factor-x".<br>
About the same as fc, but forces the use of the width of the object.<br>
Has no difference  with fc if used on posinframex, but does make a difference  when used with posinframey.<br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "x=posvalx*p.width-width*spx;"<br>
or: "y=posvaly*p.width-height*spx;"
</td></tr>

<tr><td>fcy</td><td>
Places the object relative to the height of the parent.<br>
Stands for "factor-y".<br>
About the same as fc, but forces the use of the height of the object.<br>
Has no difference  with fc if used on posinframey, but does make a difference  when used with posinframex.<br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "x=posvalx*p.height-width*spx;"<br>
or: "y=posvaly*p.height-height*spx;"
</td></tr>

<tr><td>fcm</td><td>
Places the object relative to the width and height of the parent.<br>
Stands for "factor-mean".<br>
About the same as fc, but takes the mean between the width and height of the object's parent.<br>
A mix between fcx and fcy.<br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "x=mean(posvalx*p.width-width*spx,posvaly*p.height-height*spy);"<br>
or: "y=mean(posvalx*p.width-width*spx,posvaly*p.height-height*spy);"
</td></tr>

<tr><td>dp</td><td>
Places the object relative to the display density.<br>
Short for "density pixels".<br>
2 displays may both have a resolution of 1920x1080, but one may be 5 inch and the other 27 inch. dp tries to make distances the same irl.<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "x=posvalx*display_get_dpi_x()-width*spx;"<br>
or: "y=posvaly*p.width-width*spx;"
</td></tr>

<tr><td>uiz_snapparentrx</td><td>
Will place the object at the position of it's parent's rx value.<br>
Setpointx and setpointx still have effect.<br>
Can be only set for "posinframex".<br>
</td></tr>

<tr><td>uiz_snapparentry</td><td>
Will place the object at the position of it's parent's ry value.<br>
Setpointx and setpointy still have effect.<br>
Can be only set for "posinframey".<br>
</td></tr>

<tr><td>uiz_snapparentrlx</td><td>
Will place the object at the position of it's parent's rx value.<br>
Setpointx and setpointx still have effect.<br>
Can be only set for "posinframex".<br>
</td></tr>

<tr><td>uiz_snapparentrly</td><td>
Will place the object at the position of it's parent's rly value.<br>
Setpointx and setpointy still have effect.<br>
Can be only set for "posinframey".<br>
</td></tr>

<tr><td>uiz_static</td><td>
Doesn't do anything, allows you to specify your own x,y.<br>
**Disables all variables.**<br>
Not calculated<br>
</td></tr>

</table>
</p>
</BODY>
</HTML>