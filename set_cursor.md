
<p><b>uiz_set_cursor(constant)</b><br>
This script is a easy interface between uiz, and your game to make sure that there is one global type of mouse.<br>
It allows you to easily to either use the default windows mouse, or a custom sprite.<br>
This script is meant for use inside uiz objects, to SET the mouse to a type.<br>
If you want the change how, for example, "cr_hourglass" looks you can change the global variable "global.uiz_cr_hourglass"<br>
Here is a list of global variables:<br>
global.uiz_cr_none<br>
global.uiz_cr_default<br>
global.uiz_cr_arrow<br>
global.uiz_cr_cross<br>
global.uiz_cr_beam<br>
global.uiz_cr_size_nesw<br>
global.uiz_cr_size_ns<br>
global.uiz_cr_size_nwse<br>
global.uiz_cr_size_we<br>
global.uiz_cr_uparrow<br>
global.uiz_cr_hourglass<br>
global.uiz_cr_drag<br>
global.uiz_cr_appstart<br>
global.uiz_cr_handpoint<br>
global.uiz_cr_size_all<br>
<br>
These global variables can either refer to a sprite which will then be used, or to a value of -1 which will use the default windows versions of these sprites.
Also for this script you need to supply it with one of these mouse constants:
-cr_none<br>
-cr_default<br>
-cr_arrow<br>
-cr_cross<br>
-cr_beam<br>
-cr_size_nesw<br>
-cr_size_ns<br>
-cr_size_nwse<br>
-cr_size_we<br>
-cr_uparrow<br>
-cr_hourglass<br>
-cr_drag<br>
-cr_appstart<br>
-cr_handpoint<br>
-cr_size_all<br>
You can also look in the game maker manual on "window_set_cursor
" to get a better idea of these constants and global variables.<br>
Uiz reset the mouse to cr_default in the beginning of every step.<br>
</BODY>
</HTML>
