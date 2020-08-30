
<p>This article describes all variables that are included in uiZ objects which are of significance to the end user.<br>
Changes to most variables require a object-fixing script. Call uiz_fixgeneralpos() after setting variables.<br>
Please note that the standard game maker variables "x" and "y" are inside the "not to be changed" list.</p>
<p><b>The following variables are of significance to the user:</b><p>
<table border="1">

<tr><td>posinframex</td><td rowspan="2">
These variables affect in what way the variables posvalx, posvaly, posvalw, posvalh, topframemargin, leftframemargin, rightframemargin, frameframemargin react.<br>
They can also make these variables ineffective.<br>
You can use this to set the "mode" of how an object is placed.<br>
Functions:<br>
-uiz_position(instanceid,posvalx,posinframex,posvaly,posinframey)<br>
-uiz_position_t(instanceid,posinframex,posinframey)<br>
-uiz_position_x(instanceid,posvalx,posinframex)<br>
-uiz_position_y(instanceid,posvaly,posinframey)
</td></tr><tr><td>posinframey</td></tr>

<tr><td>posvalx</td><td rowspan="2">
You can use this to set the position of where an object is placed.<br>
How these variables affects the position is set by posinframex, posinframey, setpointx and setpointy.
Functions:<br>
-uiz_position(instanceid,posvalx,posinframex,posvaly,posinframey)<br>
-uiz_position_t(instanceid,posinframex,posinframey)<br>
-uiz_position_x(instanceid,posvalx,posinframex)<br>
-uiz_position_y(instanceid,posvaly,posinframey)
</td></tr><tr><td>posvaly</td></tr>

<tr><td>posvalw</td><td rowspan="2">
These variables affect the size of the object.<br>
How these variables affects the position is set by posinframex,posinframey,posvalwtype and posvalhtype.<br>
Functions:<br>
-uiz_size(instanceid,posvalw,posvalwtype,posvalh,posvalhtype)<br>
-uiz_size_w(instanceid,posvalw,posvalwtype)<br>
-uiz_size_h(instanceid,posvalh,posvalhtype)
</td></tr><tr><td>posvalh</td></tr>

<tr><td>posvalwtype</td><td rowspan="2">
These variables affect the way the variables posvalw and posvalh react.<br>
They can also make these variables ineffective.<br>
Functions:<br>
-uiz_size(instanceid,posvalw,posvalwtype,posvalh,posvalhtype)<br>
-uiz_size_w(instanceid,posvalw,posvalwtype)<br>
-uiz_size_h(instanceid,posvalh,posvalhtype)
</td></tr><tr><td>posvalhtype</td></tr>

<tr><td>setpointx</td><td rowspan="2">
These variables affect the point where posvalx and posvaly are mounted.<br>
Options include: uiz_auto(default), uiz_left/top, uiz_right/bottom and uiz_middle.<br>
Functions:<br>
-uiz_setpoint(instanceid,x,y)<br>
-uiz_setpoint_x(instanceid,x)<br>
-uiz_setpoint_y(instanceid,y)
</td></tr><tr><td>setpointy</td></tr>

<tr><td>topmargin</td><td rowspan="8">
These variables can add margins to an object, which can be used for it's children.<br>
If the child has an x coordinate of 5px and the margin of it's parent which has an leftmargin of 3px then the child will be placed on 5+3=8px.<br>
Functions:<br>
-uiz_margin(instanceid,left,lefttype,right,righttype,top,toptype,bottom,bottomtype)<br>
-uiz_margin_left(instanceid,left,lefttype)<br>
-uiz_margin_right(instanceid,right,righttype)<br>
-uiz_margin_top(instanceid,top,toptype)<br>
-uiz_margin_bottom(instanceid,bottom,bottomtype)
</td></tr><tr><td>rightmargin</td></tr>
</td></tr><tr><td>bottommargin</td></tr>
</td></tr><tr><td>leftmargin</td></tr>
</td></tr><tr><td>topmargintype</td></tr>
</td></tr><tr><td>rightmargintype</td></tr>
</td></tr><tr><td>bottommargintype</td></tr>
</td></tr><tr><td>leftmargintype</td></tr>
<tr><td>posvalhpxdif</td><td rowspan="2">
These values are pixel values allowing you to add additional pixel margins to your width or height.<br>
A value of 4 will mean you object will be 4 pixels bigger and a value of -2 will mean the object will be 2 pixels smaller.<br>
If you rather use dp values for this, then you can use the function: uiz_pxtodpx()/uiz_pxtodpy()
</td></tr><tr><td>posvalwpxdif</td></tr>
<tr><td>containposvx</td><td rowspan="2">
These variables define whether and how the posvalw and posvalh values should be contained within it's parent.<br>
Options include: uiz_auto/uiz_nocontainin(default), uiz_parentcontain and uiz_screencontain
</td></tr><tr><td>containposvy</td></tr>

<tr><td>addx</td><td rowspan="2">
Doesn't directly affect it's own object but it's children.<br>
Specifies a pixel value of how it's children should move within the frame.<br>
Useful for scrolling.<br>
Functions:<br>
-uiz_add(addx,addy)<br>
-uiz_addx(addx)<br>
-uiz_addy(addy)
</td></tr><tr><td>addy</td></tr>

<tr><td>containin</td><td>
Specifies the object in which to contain the object.<br>
If this value is 0, the parent will be used. 0 is the default value.
</td></tr>

<tr><td>uiz_shader</td><td>
Specifies whether shaders should be used as a containment method.<br>
Will use surfaces if 0. The default value is 1.
Functions:<br>
-uiz_shader_object(instanceid,enabled)<br>
</td></tr>

<tr><td>adddepth</td><td>
Can bring an object to the fore or background.<br>
Values should be kept under a few hundred, else problems may occur with objects like windows.<br>
Is the inverse of that game maker depth value, a minus value with adddepth means to the background and a positive to the foreground.<br>
Functions:<br>
-uiz_adddepth(instanceid,adddepth)
</td></tr>

<tr><td>kmouseover</td><td>
Gives you a value of the left mouse button, with tested occlusion.<br>
Yes there is supposed to be a K in the front.<br>
Not supported by every object, check step event for any code.<br>
The value can also be generated using: "uiz_mouse_isOver_object_leftCheck(id)"<br>
0 or uiz_nomouse - mouse not over object.<br>
1 or uiz_mouseover - mouse over object<br>
2 or uiz_mouseclick - mouse over object and being pressed<br>
3 or uiz_mousepressed - mouse over object and just pressed(only works for one tick)<br>
4 or uiz_mousereleased - mouse over object and just released(only works for one tick)<br>
Functions:<br>
-kmouseover = uiz_getmouseover(instanceid)<br>
-kmouseover=uiz_mouse_isOver_object_leftCheck(id)
</td></tr>

<tr><td>head_alpha</td><td>
Has an impact on the alpha of an object and over the children of an object.<br>
Influences the alpha value.<br>
Functions:<br>
uiz_alpha(instanceid,head_alpha,image_alpha)
</td></tr>

<tr><td>image_alpha</td><td>
Has an impact on the alpha of an object but not over the children of an object.<br>
Influences the alpha value.<br>
Is actually a built in game maker value.<br>
Functions:<br>
uiz_alpha(instanceid,head_alpha,image_alpha)
</td></tr>

<tr><td>keepupdating</td><td>
Be careful with this one.<br>
Will update an object, and potentially all of it's children for every step.<br>
Can have a negative impact on performance if set to true.
</td></tr>

</table>
<p><b>The following variables are not to be changed unless posinframex/y is set to uiz_static:</b><p>
<table>
<tr>x</tr>
<tr>y</tr>
<tr>width</tr>
<tr>height</tr>
</table>

<p><b>The following variables are not to be changed(at least not directly):</b><p>
<table>
<tr>destroy</tr>
<tr>destroyxfunction</tr>
<tr>destroyyfunction</tr>
<tr>destroyafunciton</tr>
<tr>parent</tr>
<tr>lx</tr>
<tr>ly</tr>
<tr>rlx</tr>
<tr>rly</tr>
<tr>inframe</tr>
<tr>containinframe</tr>
<tr>incontainframe</tr>
<tr>ucontainin</tr>
<tr>cntnx</tr>
<tr>cntny</tr>
<tr>cntnlx</tr>
<tr>cntnly</tr>
<tr>ucontainin</tr>
<tr>kmouseover</tr>
<tr>main_alpha</tr>
<tr>alpha</tr>
<tr>updatenextstep</tr>
<tr>fixedthisstep</tr>
<tr>x</tr>
<tr>y</tr>
</table>

