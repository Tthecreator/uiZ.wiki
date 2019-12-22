
<p><b>obj_uiZ_drawloadingcirc
</b><br>
A primitive based loading circle.<br>
Exists out of 2 animations:<br>
-An opening animation, creating a circle.<br>
-An closing animation, destroying that circle.<br>
After these animations have been finished the opening animation will start over.<br>
</p>
<p><b>Settings
</b><br>
-color[c_black]: The color of the loading circle.<br>
-precision[50]: How "smooth" the circle should be. The higher this number, the smoother the circle. <br>
 Anything above 20 looks good while you can't any differences anymore with anything above 50.<br>
 This number indicated how many point the circle exists of. a value of 4 would give a square.<br>
-thickness[4]: How many pixels thick the circle should be.<br>
-countspeed[0.5]: How long in seconds one animation should take.<br>
-graph1[uiz_acceldecel]: The circle creation animation.<br>
-graph2[uiz_quadratic_in]: The circle destruction animation.<br>
</p>
<p><b>Readable variables
</b><br>
none
</p>
<p><b>Functions
</b><br>
-uiz_drawloadingcirc_setcolor(instanceid,color[c_black])<br>
-uiz_drawloadingcirc_setprecision(instanceid,precision[50])<br>
-uiz_drawloadingcirc_setthickness(instanceid,thickness[4])<br>
-uiz_drawloadingcirc_setanimation(instanceid,time[0.5],animation1[uiz_acceldecel],animation2[uiz_quadratic_in])<br>
</p>
<p><b>Visuals
</b><br>
<img src="objects/drawloadingcirc.png">
</p>


