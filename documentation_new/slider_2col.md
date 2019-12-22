
<p><b>obj_uiZ_slider_2col
</b><br>
A simple way of creating user input.<br>
It gives you a value from 0 to 1 of how far the pointer of the slider has gone to the right.<br>
Has 2 different bars of colors
</p>
<p><b>Settings
</b><br>
-color1[c_green]: The color on the top-left.<br>
-color2[c_red]: The color on the top-right.<br>
-color3[c_blue]: The color on the bottom-left.<br>
-color4[c_orange]: The color on the bottom-right.<br>
-outline[true]: Whether to draw a border around the slider or not.<br>
-outlinewidth[3]: The size of the border around the slider (doesn't go outside the object width and height ).<br>
-coloroutline1[c_aqua]: The color on the left of the outline.<br>
-coloroutline2[c_orange]: The color on the right of the outline.<br>
-slidersize[0.1]: The width of the slider-button in the specified type.<br>
-slidersizetype[fc]: The type of width of the slider-button.<br>
-sliderheight[1]: The height of the slider-button in the specified type.<br>
-slidersizeheight[fc]: The height of size of the slider-button.<br>
-slidercolor[c_green]: The color the slider knob/button should be.<br>
-slidercoloron[c_olive]: The color the slider knob/button should be when the mouse hovers over it.<br>
-slidercoloron[c_lime]: The color the slider knob/button should be when the mouse is pressing it.<br>
-slideralpha[1]: Alpha value for the slider knob which will be multiplied by the general alpha value. (see built in object-variables)<br></p>
-animationtype[uiz_quadratic_out]: What animation the knob should have when you move it.<br>
-anicountspeed[0.1]: How long the animation should take in seconds.<br>
<p><b>Readable variables
</b><br>
-value: some value between 0 and 1, where 0 is when the slider is left and 1 is when the slider is to the right.<br>
-update: When the slider moves, either by animation or mouse.<br>
-updated: When the mouse unclicks or the new position of the slider is definite.<br>
</p>
<p><b>Functions:
</b><br>
-uiz_slider_setvalue(id,value from 0 to 1)
-uiz_slider_setcolor(instanceid,left[c_green],right[c_red])<br>
-uiz_slider_2col_setcolor(instanceid,top-left[c_green],top-right[c_red],bottom-left[c_blue],bottom-right[c_orange])<br>
-uiz_slider_setoutline(instanceid,enabled[true])<br>
-uiz_slider_setoutlinesettings(instanceid,width[3],color left[c_aqua],color right[c_orange])<br>
-uiz_slider_setbuttonsize(instanceid,width[0.1],widthtype[fc],height[1],heighttype[fc])<br>
-uiz_slider_setbuttoncolor(instanceid,normal[c_green],mouse over[c_olive],[c_lime])<br>
-uiz_slider_setbuttonalpha(instanceid,alpha)<br>
-uiz_slider_setanimation(instanceid,animation[uiz_quadratic_out],time[0.1])<br>
-value=uiz_slickslider_getvalue(instanceid)<br>
</p>
<p><b>Visuals
</b><br>
<img src="objects/slider2col.png">
</p>

</BODY>
</HTML>

