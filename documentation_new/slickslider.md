
<p><b>obj_uiZ_slickslider
</b><br>
A simple way of creating user input.<br>
It gives you a value from 0 to 1 of how far the pointer of the slider has gone to the right.<br> Object is a horizontal object.
<br>
Looks a little bit better than the obj_uiZ_slider, as it doesn't use a square gradient but rather a small line with a pointer on it, which is a <a href="backgrounds.htm">background</a> .<br> Setting/changin the background will thus only affect the knob on the slider.<br>
</p>
<p><b>Settings
</b><br>
-linethickness[3]: The thickness of the line.<br>
-linethicknesstype[px]:  The type of distance of linethickness.<br>
-sliderthickness[0.2]:  The thickness of the slider.<br>
-sliderthicknesstype[dp]:  The type of distance of sliderthickness.<br>
-slidermargin[4]: the distance between the top of the object, and the top of the slider. Also the distance between the bottom of the object, and the bottom of the slider.<br>
-slidermargintype[px]:  The type of distance of slidermargin.<br>
-linecolor[c_blue]: The color of the line.<br>
-linemargin[3]: A pixel only value which defines the distance between the left and right edges of the object and the line.<br>
-animation[uiz_acceldecel] The animation which plays when you click somewhere on the line.<br>
-animationtime[0.5] The time in seconds the animation takes.
<br><br>
<i>This object has a background (although slider exclusive), and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Readable variables
</b><br>
-value: some value between 0 and 1, where 0 is when the slider is left and 1 is when the slider is to the right.<br>
-update: When the slider moves, either by animation or mouse.<br>
-updated: When the mouse unclicks or the new position of the slider is definite.<br>
</p>
<p><b>Functions:
</b><br>
-<a href="slickslider_setvalue.htm">uiz_slickslider_setvalue</a>(id,value from 0 to 1).<br>
-uiz_slickslider_setlinethickness(instanceid,thickness[3],type[px])<br>
-uiz_slickslider_setsliderthickness(instanceid,thickness[3],type[px])<br>
-uiz_slickslider_setmargin(instanceid,margin[4],type[px],linemargin[3])<br>
-uiz_slickslider_setcolor(instanceid,linecolor[c_blue])<br>
-uiz_slickslider_setanimation(instanceid,animation[uiz_acceldecel],time[0.5])<br>
-value=uiz_slickslider_getvalue(instanceid)<br>
</p>

<p><b>Visuals
</b><br>
<img src="objects/slickslider.png">
</p>
</BODY>
</HTML>
