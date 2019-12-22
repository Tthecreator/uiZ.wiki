
<p><b>obj_uiZ_slideframe
</b><br>
This is an advanced version of the <a href="frame.htm">obj_uiZ_frame</a> object.<br>

It is made to give structure to your ui objects, by giving the ability to "slide" the frame from a corner.<br>
This object has some strict requirements of how it should be set up. It should follow these rules:<br>
-This menu can be either on the left, right, top or bottom side of another frame,object or screen and nowhere else. To do this you either need to:<br>
a) Make posinframex=uiz_snapleft; and posinframey=uiz_fill; or,<br>
b) Make posinframex=uiz_snapright; and posinframey=uiz_fill; or,<br>
c) Make posinframey=uiz_snaptop; and posinframex=uiz_fill; or,<br>
d) Make posinframey=uiz_snapbottom; and posinframex=uiz_fill;<br>
-Setpointx and setpointy MUST remain UNTOUCHED.<br>
-The frame,object or window this object is in must be bigger than the size of the menu.<br>
-The frame,object or window this object is in must be bigger than the size of the mouse grabbing point.<br>
-This object can automatically handle an obj_uiZ_spriteanimationbutton, and an obj_uiZ_cover. But you must create and define these objects yourself.<br><br>
This object also react slightly different to the global mouse variables as other uiz objects just like frame do. Here's how that works:<br>
-global.mouseoverobject: Gives the instance id of what object the mouse is over but leaves out any frames.<br>
-global.mouseoverframe: Gives the instance id of what frame the mouse is over but leaves out any other objects. (counts for obj_uiZ_frame, obj_uiZ_slideframe, obj_uiZ_windowholder and obj_uiZ_surfaceholder).<br>
-global.mouseover: Gives the instance id of whatever uiz object the mouse is on.<br>
</p>
<p><b>Settings
</b><br>
-mark[false]: marks the frame with a color.<br>
-markcolor[random color]: The color to mark the frame with if mark=true.<br>
-debugmark[false]: Draw a square (with the color of markcolor) at the positions of the frame for debug purposes. Also displays the frame's instance id.<br>
-menubutton[0]: Should be the instance id of a obj_uiZ_spriteanimationbutton that you have to create and placed in a good position. The slideframeobject will do the rest of the work for you. Make this 0 if you don't have a menubutton.<br>
-blackframe[0]: Should be the instance id of a obj_uiZ_cover that you have created and placed on top of some content.<br>The slideframeobject will do the rest of the work for you, also making sure that any content behind the cover will be clickable when the menu is contracted.<br> Having a cover will gray out any content that's not part of the menu.<br>
-blackframeanimation[uiz_circular_out]: The animation with which the covers alpha should increase/decrease.<br>
-blackframealpha[0.4]: The maximum alpha the blackframe should be.<br>
-blackframeformouse[true]: Whether the menu should be contracted when the blackframe cover object has been clicked (blackframeformouse=true), or<br> if the menu should be contracted when any other place on the screen except for the sliderframe has been clicked.<br>
-snaptime[0.25]: The time in seconds it takes for the frame to move from one side to the other. (Used when the user slides the frame and released it in the middle)<br>
-menumousecoversize[0.5]: The size of the clickable mouse area.(Half of this area will be placed on the inside of the frame and half of it on the outside.)
-menumousecoversizetype[dp]: The type of size for the clickable mouse area. (Half of this area will be placed on the inside of the frame and half of it on the outside.)
-mouseborderoutside[true]: Whether the mouse should be able to grab the frame on the outside. If this is enabled than other objects near the sliderframe might be (partly) impressable.<br>
-mouseborderinside[true]: Whether the mouse should be able to grab the frame on the inside.<br>
</p>
<p><b>Readable variables
</b><br>
-inanim: Value from 0 to 1 of how far the slider has been extended.<br>
-value: Boolean value of whether the slider has been extended.<br>
</p>
<p><b>Scripts
</b><br>
-<a href="sliderframe_setvalue.htm">uiz_sliderframe_setvalue(instance id,boolean value)</a>
-uiz_slickslider_setmark(instanceid,mark[false],color[random color])<br>
-uiz_slickslider_setdebugmark(instanceid,debugmark[false])<br>
-uiz_slickslider_setmenubutton(instanceid,spriteanimationbutton instance id[0])<br>
-uiz_slickslider_setblackframe(instanceid,cover instanceid[0],animation[uiz_circular_out],alpha[0.4])<br>
-uiz_slickslider_setmousesettings(instanceid,coversize[0.5],coversizetype[dp],borderoutside[true],borderinside[true],snaptime[0.25])<br>
-value=uiz_slickslider_getextended(instanceid)<br>
</p>

</BODY>
</HTML>

