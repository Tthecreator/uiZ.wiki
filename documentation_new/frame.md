
<p><b>obj_uiZ_frame
</b><br>
This is one of the most basic objects in uiZ.<br>
It is made to give structure to your ui objects, and are also created and used by other structure objects.<br>
Usefull if you just want to create a canvas to put your objects in.<br>
Can be used for basic stuff, but has some advanced features to enable scrolling of frames.<br>
The scrolling can happen trough:<br>
-Mouse swipe movement.<br>
-Mouse scroll wheel movement.<br>
-Mouse scroll wheel press and mouse movement.<br>
-Scrollbars.(By default only enabled if on a non touchscreen device.)<br>
This object also react slightly different to the global mouse variables as other uiz objects. Here's how that works:<br>
-global.mouseoverobject: Gives the instance id of what object the mouse is over but leaves out any frames.<br>
-global.mouseoverframe: Gives the instance id of what frame the mouse is over but leaves out any other objects. (counts for obj_uiZ_frame, obj_uiZ_slideframe, obj_uiZ_windowholder and obj_uiZ_surfaceholder).<br>
-global.mouseover: Gives the instance id of whatever uiz object the mouse is on.<br>
</p>
<p><b>Settings
</b><br>
-mark[false]: marks the frame with a color.<br>
-markcolor[random color]: The color to mark the frame with if mark=true.<br>
-debugmark[false]: Draw a square (with the color of markcolor) at the positions of the frame for debug purposes. Also displays the frame's instance id.<br>
-scrolly[false]: Enable scroll features on the frame in the vertical direction.<br>
-scrollx[false]: Enable scroll features on the frame in the horizontal direction.<br>
-scrollyspeed[30]: Amount of pixels scrolled when scrolling vertically either by using the scrollwheel or a button on the scrollbar.<br>
-scrollxspeed[30]: Amount of pixels scrolled when scrolling horizontally either by using the scrollwheel or a button on the scrollbar.<br>
-scrollbary[!global.systemsupportstouch]: Whether to enable the vertical scrollbar. By default only on when the current platform doesn't support touch. Only has effect when scrolly=true.<br>
-scrollbarx[!global.systemsupportstouch]: Whether to enable the horizontal scrollbar. By default only on when the current platform doesn't support touch. Only has effect when scrollx=true.<br>
-autoupdatescrolly[false]: Whether to automatically check the amount that the frame is able to scroll vertically every step. If this is false you will need to "fix" the frame once after changing any object (or a set of objects at once) in the frame.<br>
-autoupdatescrollx[false]: Whether to automatically check the amount that the frame is able to scroll horizontally every step. If this is false you will need to "fix" the frame once after changing any object (or a set of objects at once) in the frame.<br>
-scrollbarsize[0.2]: The size both horizontal and vertical bars should be.<br>
-scrollbarsizetype[dp]: The size type both horizontal and vertical bars should be.<br>
-scrollbarsprite[spr_uiZ_scrollbar]: The sprite to use for the scrollbar. (See <a href="scrollbar.htm">obj_uiZ_scrollbar</a> for more information.)
-scrollbarcolor[c_white]: which color blend the sprite should get.(may not apply to all parts)<br>
-scrollbacktexturemode[uiz_texturemode_fill]: How sprites should be stretched/tiled. You can choose the constants: uiz_texturemode_fill, uiz_texturemode_fill_edgeless, uiz_texturemode_tile, uiz_texturemode_tilefit.<br>

</p>
<p><b>Functions
</b><br>
-uiz_frame_mark(instanceid,mark[false],markcolor[random color])<br>
-uiz_frame_debugmark(instanceid,debugmark[false],markcolor[random color])<br>
-uiz_frame_setscrollable(instanceid,scrollx[false],scrolly[false])<br>
-uiz_frame_setscrollspeed(instanceid,scrollxspeed[30],scrollyspeed[30])<br>
-uiz_frame_setscrollbar(instanceid,scrollbarx[!global.systemsupportstouch],scrollbary[!global.systemsupportstouch])<br>
-uiz_frame_setscrollbarsettings(instanceid,scrollbarsize[0.2],scrollbarsizetype[dp],scrollbarsprite[spr_uiZ_scrollbar],scrollbarcolor[c_white],scrollbacktexturemode[uiz_texturemode_fill)<br>
-uiz_frame_setscrollautoupdate(instanceid,autoupdatescrollx[false],autoupdatescrolly[false])<br>
</p>
<p><b>Readable variables
</b><br>
none
</p>

