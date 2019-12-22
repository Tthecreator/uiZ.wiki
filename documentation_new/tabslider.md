

<p><b>obj_uiZ_tabslider
</b><br>
This is a simple android style tab slider.<br>
It has a little bar on the bottom showing what tab is selected.<br>
Only works horizontally.<br>
Can be combined with a <a href="sliderstruct.htm">obj_uiZ_sliderstruct</a>.<br>
This object doesn't have any type of background meaning that it is fully opaque in some places.<br>
</p>
<p><b>Settings
</b><br>
-tablist[-1]: Which ds list to use for the tabs(each item in this ds_list will be one item inside inside the bar). Must contain strings. The number of tabs is decided by the size of this list<br>
-textcolor[c_black]: The color text should have.<br>
-font[-1]: The font to use, a value of -1 means font will be ignored.<br>
-halign[fa_center]: The horizontal alignment of text in the (invisible) square of the tab.<br>
-valign[fa_center]: The vertical alignment of text in the (invisible) square of the tab.<br>
-animationtime[0.25]: The time in seconds the animation of moving the little bar on the bottom to a new tab takes.<br>
-placeanimation[uiz_circular_in]: The animation of moving the little bar on the bottom to a new tab takes.<br>
-widthanimation[uiz_spring]: The animation of resizing the little bar on the bottom to a new tab takes.<br>
-marksize[0.1]: The size the little tab marks has on the bottom of the bar.<br>
-marksizetype[fc]: The type of size the little tab marks has on the bottom of the bar.<br>
-markcolor[c_white]: The color of the marker.<br>
-mouseoncolor[c_ltgray]: The color of the square drawn when the mouse hovers over a tab.<br>
-mouseonalpha[0.2]: The alpha of the square drawn when the mouse hovers over a tab.<br>
-mouseincolor[c_white]: The color of the square drawn when the mouse clicks a tab.<br>
-mouseinalpha[0.2]: The alpha of the square drawn when the mouse clicks a tab.<br>
<br><br>
</p>
<p><b>Readable variables
</b><br>
-value: What tab the slider is on.<br>
-updated: When a tab has been clicked.<br>
</p>
<p><b>Functions</b><br>
-<a href="tabslider_setvalue.htm">uiz_tabslider_setvalue(instance id,newvalue,[optional inanimation],[optional isdragging])</a>
-uiz_tabslider_settablist(instanceid,ds list[-1])<br>
-uiz_tabslider_settextsettings(instanceid,color[c_black],font[-1],halign[fa_center],valign[fa_center])<br>
-uiz_tabslider_setanimation(instanceid,place[uiz_circular_in],width[uiz_spring],time[0.25])<br>
-uiz_tabslider_setmarkersettings(instanceid,size[0.1],sizetype[dp],color[c_white])<br>
-uiz_tabslider_setmousesettings(instanceid,over color[c_ltgray],over alpha[0.2],click color[c_white],click alpha[0.2])<br>
-value=uiz_tabslider_gettab(instanceid)<br>
</p>

<p><b>Visuals
</b><br><br>(visual taken from template_1)<br>
The list looks like:<br>
tablist={"exampletab1","exampletab2","exampletab3"}<br>
<img src="objects/tabslider.png">
</p>
</BODY>
</HTML>




</BODY>
</HTML>

