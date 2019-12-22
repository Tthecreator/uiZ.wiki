
<p><b>uiz_mouse_isonframe_(object)
</b><br>
Returns wether the mouse is over a certain frame.(only works for the object with the lowest depth, see "Mouse in general")<br>
Has some variants that also check if a certain button has been pressed like:<br>
-uiz_mouse_isonframe (only checks hovering)<br>
-uiz_mouse_isonframe_pressingleft (uses mouse_check_button, not mouse_check_pressed)<br>
-uiz_mouse_isonframe_pressingright (uses mouse_check_button, not mouse_check_pressed)<<br>
-uiz_mouse_isonframe_releasedleft (uses mouse_check_released)<br>
-uiz_mouse_isonframe_releasedright (uses mouse_check_released)<br>
For this to work, you need to find the frame in which your object is placed (if any).<br>
</p>

</BODY>
</HTML>
