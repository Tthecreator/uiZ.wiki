
<p><b>uiz_mouse_isonobject_(object)
</b><br>
Returns whether the mouse is over a certain object and excludes frames.(only works for the object with the lowest depth, see "Mouse in general")<br>
Has some variants that also check if a certain button has been pressed like:<br>
-uiz_mouse_isonobject (only checks hovering)<br>
-uiz_mouse_isonobject_pressingleft (uses mouse_check_button, not mouse_check_pressed)<br>
-uiz_mouse_isonobject_pressingright (uses mouse_check_button, not mouse_check_pressed)<<br>
-uiz_mouse_isonobject_releasedleft (uses mouse_check_released)<br>
-uiz_mouse_isonobject_releasedright (uses mouse_check_released)<br>
If you want to check for the object you're working on, you can use "uiz_mouse_isonobject_(id)"

</p>

</BODY>
</HTML>

