
<p>
The variables "posvalwtype" and "posvalhtype" affect the size of the object.<br>
How these variables affects the position is set by posinframex,posinframey,posvalwtype and posvalhtype.
</p>
<p><b>No minus functions (_nm)</b><br>
Some values of posvalw/htype have a subtraction operator in them.<br>
Some of these values have an equivalent that doesn't have such an operator.<br>
Examples are for the case: "ret=parent.width-argument0;"<br>
its _nm counterpart would look like: "ret=argument0;"<br>
</p>
<p><b>Adding your own</b><br>
Open the script "uiz_getposx" and "uiz_getposy".<br>
You can make a new constant of a value that hasn't been taken in the case statement, and add your own code.<br>
For this you must set ret to the value you want in to be.<br>
Don't forget "break;"!
</p>
<p>
In the codes in the table below "p." is referring to the parent and "spx" refers to a corresponding "setpointx/y" value.<br>
*These variables can differ with different combinations of posvalwtype and posvalhtype.<br>
** "all" refers only to the variables "posvalw" and  "posvalh". The first point also applies to **.<br>
Picking any other values that the given constants will default to a pixel value.<br>
There are a few constants this variable can be set to:<br>
</p>
<table border="1">

<tr><td>px</td><td>
Set the size of the object to an amount in pixels.<br>
Stands for "pixel".<br>
A value of 100 px will mean that the object will be 100px wide.<br>
A value of 0 px will mean the size will be 0, but this can give problems. <br>
Must be 0 or higher. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
**Enables all variables.**<br>
Calculated using: "ret=argument0;"
</td></tr>

<tr><td>pxmin</td><td>
Set the size of the object to the size of its parent minus an amount in pixels.<br>
Stands for "pixel minus".<br>
A value of 0 px will mean the size will be as big as its parent. <br>
Must be 0 or higher and lower that the parents width/height. ( 0&lt;posval&lt;=p.width/height )<br>
Can be set for both "posinframex" and "posinframey".<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0;"<br>
or: "ret=parent.height-argument0;"
</td></tr>

<tr><td>dp</td><td>
Set the size of the object relative to the display density.<br>
Short for "density pixels".<br>
2 displays may both have a resolution of 1920x1080, but one may be 5 inch and the other 27 inch. dp tries to make distances the same irl.<br>
Must be 0 or higher. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
**Enables all variables.**<br>
Calculated using: "ret=argument0*display_get_dpi_x();"<br>
or: "ret=argument0*display_get_dpi_y();"
</td></tr>

<tr><td>dpmin</td><td>
Set the size of the object to the size of its parent minus a relative value to the display density.<br>
Short for "density pixels minus".<br>
2 displays may both have a resolution of 1920x1080, but one may be 5 inch and the other 27 inch. dp tries to make distances the same irl.<br>
Must be 0 or higher and lower that the parents width/height. ( 0&lt;posval&lt;=p.width/height )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*display_get_dpi_x();"<br>
or: "ret=parent.height-argument0*display_get_dpi_y();"
</td></tr>

<tr><td>fc</td><td>
Set the size of the object relative to the size of the parent.<br>
Stands for "factor".<br>
A value of 1 fc will mean the object will be as big as its parent.<br>
A value of 0.5 fc will mean the object will be half as big as its parent.<br>
Must be  higher than 0. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
**Enables all variables.**<br>
Calculated using: "ret=round(argument0*parent.width);"<br>
or: "ret=round(argument0*parent.height);"
</td></tr>

<tr><td>fcx</td><td>
Set the size of the object relative to the width of the parent.<br>
Stands for "factor-x".<br>
About the same as fc, but forces the use of the width of the object.<br>
Has no difference  with fc if used on posvalwtype, but does make a difference  when used with posvalhtype.<br>
Must be  higher than 0. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
**Enables all variables.**<br>
Calculated using: "ret=round(argument0*parent.width);"<br>
or: "ret=round(min(argument0*parent.width,parent.height));"
</td></tr>

<tr><td>fcy</td><td>
Set the size of the object relative to the height of the parent.<br>
Stands for "factor-y".<br>
About the same as fc, but forces the use of the height of the object.<br>
Has no difference  with fc if used on posvalhtype, but does make a difference  when used with posvalwtype.<br>
Must be  higher than 0. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=round(min(argument0*parent.height,parent.width));"<br>
or: "ret=round(argument0*parent.height);"
</td></tr>

<tr><td>fcm</td><td>
Set the size of the object relative to the width and height of the parent.<br>
Stands for "factor-mean".<br>
About the same as fc, but takes the mean between the width and height of the object's parent.<br>
A mix between fcx and fcy.<br>
Must be  higher than 0. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=round(clamp(mean(argument0*parent.width,argument0*parent.height),0,parent.width))"<br>
or: "ret=round(min(mean(argument0*parent.width,argument0*parent.height),parent.height))"
</td></tr>


<tr><td>fcmin</td><td>
Set the size of the object relative to the width and height of the parent.<br>
Stands for "factor-minimum".<br>
This checks whether the width or height is the smallest, and uses that value to perform a factor operation.<br>
Either fcx or fcy is executed.<br>
Must be higher than 0. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
</td></tr>

<tr><td>fcmax</td><td>
Set the size of the object relative to the width and height of the parent.<br>
Stands for "factor-miximum".<br>
This checks whether the width or height is the largest, and uses that value to perform a factor operation.<br>
Either fcx or fcy is executed.<br>
Must be higher than 0. ( 0&lt;posval )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
</td></tr>


<tr><td><</td><td>
Set the size of the object to the size of its parent minus twice an amount in pixels.<br>
Stands for "same as pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
A value of 0 px will mean the size will be as big as its parent. <br>
Must be 0 or higher and lower that the parents width/height divded by 2. ( 0&lt;posval&lt;=(p.width or height) div 2 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*2;"<br>
or: "ret=parent.height-argument0*2;"
</td></tr>

<tr><td>sax_px</td><td>
Set the size of the object to the width of its parent minus twice an amount in pixels.<br>
Stands for "same as X pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Forces the use of the width to calculate the size/<br>
A value of 0 px will mean the size will be as big as its parent.<br>
Must be 0 or higher and lower that the parents width divided by 2. ( 0&lt;posval&lt;=(p.width) div 2 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*2;"<br>
or: "ret=clamp(parent.width-argument0*2,0,parent.height);"
</td></tr>

<tr><td>say_px</td><td>
Set the size of the object to the height of its parent minus twice an amount in pixels.<br>
Stands for "same as Y pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Forces the use of the height to calculate the size/<br>
A value of 0 px will mean the size will be as big as its parent. <br>
Must be 0 or higher and lower that the parents height divded by 2. ( 0&lt;posval&lt;=(p.height) div 2 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.height-argument0*2,0,parent.width);"<br>
or: "ret=parent.height-argument0*2;"
</td></tr>









<tr><td>sa_fc</td><td>
Set the size of the object to the size of its parent minus twice a factor.<br>
Stands for "same as factor".<br>
The main use for this is to be able to create an object with equal margins on both sides.<br>
A value of 0 px will mean the size will be as big as its parent. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*parent.width*2;"<br>
or: "ret=parent.height-argument0*parent.height*2;"
</td></tr>

<tr><td>sax_fc</td><td>
Set the size of the object to the width of its parent minus twice a factor.<br>
Stands for "same as X factor".<br>
The main use for this is to be able to create an object with equal margins on both sides.<br>
Forces  the use of the width to calculate the size<br>
A value of 0 fc will mean the size will be as big as its parent. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*parent.width*2;"<br>
or: "ret=clamp(parent.width-argument0*parent.width*2,0,parent.height);"
</td></tr>

<tr><td>say_fc</td><td>
Set the size of the object to the height of its parent minus twice a factor.<br>
Stands for "same as Y factor".<br>
The main use for this is to be able to create an object with equal margins on both sides.<br>
Forces the use of the height to calculate the size<br>
A value of 0 fc will mean the size will be as big as its parent. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.height-argument0*parent.height*2,0,parent.width);"<br>
or: "ret=parent.height-argument0*parent.height*2;"
</td></tr>


<tr><td>saxh_fc</td><td>
Set the size of the object to the height of its parent minus twice a X-factor(a factor calculated from width).<br>
Stands for "same as X height factor".<br>
The main use for this is to be able to create an object with equal margins on both sides.<br>
Forces the use of the width to calculate the factor, and forces the use of the parent's height  to be used.<br>
A value of 0 fc will mean the size will be as big as its parent's height. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.height-argument0*parent.width*2,0,parent.width);"<br>
or: "ret=clamp(parent.height-argument0*parent.width*2,0,parent.height);"
</td></tr>

<tr><td>sayw_fc</td><td>
Set the size of the object to the width of its parent minus twice a Y-factor(a factor calculated from height).<br>
Stands for "same as Y width factor ".<br>
The main use for this is to be able to create an object with equal margins on both sides.<br>
Forces the use of the height to calculate the factor, and forces the use of the parent's width  to be used.<br>
A value of 0 fc will mean the size will be as big as its parent's width. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*parent.height*2;"<br>
or: "ret=clamp(parent.width-argument0*parent.height*2,0,parent.height);"
</td></tr>









<tr><td>sa_dp</td><td>
Set the size of the object to the size of its parent minus twice a density pixel.<br>
Stands for "same as density pixel".<br>
The main use for this is to be able to create an object with equal margins on both sides.<br>
A value of 0 dp will mean the size will be as big as its parent. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*display_get_dpi_x()*2;"<br>
or: "ret=parent.height-argument0*display_get_dpi_y()*2;"
</td></tr>

<tr><td>sax_dp</td><td>
Set the size of the object to the width of its parent minus twice a density pixel.<br>
Stands for "same as X density pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Forces  the use of the width to calculate the size<br>
A value of 0 dp  will mean the size will be as big as its parent's width. br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*display_get_dpi_x()*2;"<br>
or: "ret=clamp(parent.width-argument0*display_get_dpi_x()*2,0,parent.height);"
</td></tr>

<tr><td>say_dp</td><td>
Set the size of the object to the height of its parent minus twice a density pixel.<br>
Stands for "same as Y density pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Forces the use of the height to calculate the size<br>
A value of 0 dp will mean the size will be as big as its parent's height. br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "clamp(parent.height-argument0*display_get_dpi_y()*2,0,parent.width);"<br>
or: "ret=parent.height-argument0*display_get_dpi_y()*2;"
</td></tr>


<tr><td>saxh_dp</td><td>
Set the size of the object to the height of its parent minus twice a X-density(x and y density are almoast always the same).<br>
Stands for "same as X height density pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Forces the use of the dpi_x function, and forces the use of the parent's height  to be used.<br>
A value of 0 dp will mean the size will be as big as its parent's height. <br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.height-argument0*display_get_dpi_x()*2,0,parent.width);"<br>
or: "ret=clamp(parent.height-argument0*display_get_dpi_x()*2,0,parent.height);"
</td></tr>

<tr><td>sayw_dp</td><td>
Set the size of the object to the width of its parent minus twice a Y-density(x and y density are almoast always the same).<br>
Stands for "same as Y width density pixel".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Forces the use of the dpi_y function, and forces the use of the parent's width  to be used.<br>
A value of 0 dp will mean the size will be as big as its parent's width. <br>
Must be 0 or higher, and 1 or lower. ( 0&lt;=posval&lt;=1 )<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-argument0*display_get_dpi_y()*2"<br>
or: "ret=clamp(parent.width-argument0*parent.height*2,0,parent.height);"
</td></tr>


<tr><td>saa</td><td>
Set the size of the object to its parents size minus the calculated position of "posinframex","posinframey","posvalx" and "posvaly".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another".<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-uiz_getposx_simple(posvalx,posinframex)"<br>
or: "ret=parent.height-uiz_getposy_simple(posvaly,posinframey);"
</td></tr>

<tr><td>saax</td><td>
Set the size of the object to its parents width minus the calculated position of "posinframex" and "posvalx".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another x".<br>
Forces calculations to happen exclusively using x and width values.<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvy is set to uiz_auto, not for containposvx.<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-uiz_getposx_simple(posvalx,posinframex)"<br>
or: "ret=clamp(parent.width-uiz_getposy_simple(posvalx,posinframex),0,parent.height);"
</td></tr>

<tr><td>saay</td><td>
Set the size of the object to its parents height minus the calculated position of "posinframey" and "posvaly".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another y".<br>
Forces calculations  to happen exclusively using y and height values.<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx is set to uiz_auto, not for containposvy.<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.height-uiz_getposy_simple(posvaly,posinframey),0,parent.width)"<br>
or: "ret=clamp(parent.width-uiz_getposy_simple(posvaly,posinframey),0,parent.height);"
</td></tr>

<tr><td>saaw</td><td>
Set the size of the object to its parents width minus the calculated position of "posinframex","posinframey","posvalx" and "posvaly".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another width".<br>
Forces calculations to happen using the parent's width and the x or y values depending on whether you're setting posvalwtype or posvalhtype.<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvy is set to uiz_auto, not for containposvx.<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-uiz_getposx_simple(posvalx,posinframex)"<br>
or: "ret=clamp(parent.width-uiz_getposy_simple(posvaly,posinframey),0,parent.height);"
</td></tr>

<tr><td>saah</td><td>
Set the size of the object to its parents height minus the calculated position of "posinframex","posinframey","posvalx" and "posvaly".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another width".<br>
Forces calculations to happen using the parent's width and the x or y values depending on whether you're setting posvalwtype or posvalhtype.<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Enables value-clamping if containposvx is set to uiz_auto, not for containposvy.<br>
Has a _nm value.<br>
**Enables all variables.**<br>
Calculated using: "ret=parent.width-uiz_getposx_simple(posvalx,posinframex)"<br>
or: "ret=clamp(parent.width-uiz_getposy_simple(posvaly,posinframey),0,parent.height);"
</td></tr>

<tr><td>saayw</td><td>
Set the size of the object to its parents width minus the calculated position of "posinframey" and "posvaly".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another y width".<br>
Forces calculations to happen using the parent's width and the object's y values.
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.width-uiz_getposy_simple(posvaly,posinframey),0,parent.width)"<br>
</td></tr>

<tr><td>saaxh</td><td>
Set the size of the object to its parents height minus the calculated position of "posinframex" and "posvalx".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another x height".<br>
Forces calculations to happen using the parent's height and the object's x values.
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.height-uiz_getposx_simple(posvalx,posinframex),0,parent.height)"<br>
</td></tr>

<tr><td>saam</td><td>
Set the size of the object to its parents size minus the calculated mean of "posinframex","posinframey","posvalx" and "posvaly".<br>
only compatible with "posinframe" of type "px","dp","fc","fcx","fcy","fcm". If incompatible, a pixel value is used.<br>
Stands for "same as another width".<br>
Forces calculations to happen using the parent's size and mean of the object's x and y values.<br>
The main use for this is to be able to create proportional objects with equal margins on both sides.<br>
Can be set for both "posvalwtype" and "posvalhtype".<br>
Has a _nm value.<br>
Enables value-clamping if containposvx/y is set to uiz_auto.<br>
**Enables all variables.**<br>
Calculated using: "ret=clamp(parent.width-mean(uiz_getposx_simple(posvalx,posinframex),uiz_getposy_simple(posvaly,posinframey))*2,0,parent.width)"<br>
or: "ret=clamp(parent.height-mean(uiz_getposx_simple(posvalx,posinframex),uiz_getposy_simple(posvaly,posinframey))*2,0,parent.height);"
</td></tr>

</BODY>
</HTML>