
<p><b>
</b><br>
Uiz has some controlling mouse scripts.<br>
Some of these scripts are called every step for "obj_uiZ_"  objects.<br>
They make sure that when the mouse hovers over an object, that only the object furthest to the front is selected, instead of all the objects behind that.<br>
Normally, we would have a mouse check in every object without uiz, and we would put the mouse over it, the object could run some code. This works for all objects.<br>
But if we have 2 objects overlapping each other, both objects might fire an event if the mouse is over it, while the user only intended one to be pressed.<br>
Uiz eliminates this problem by checking depth.<br>
The global variables: "global.mouseoverobject", "global.mouseoverframe" and "global.mouseover".<br>
The "global.mouseover" variable works for all uiz objects and returns the one with the lowest depth at the place of the mouse.<br>
The "global.mouseoverframe" variable works only for frames and returns the one with the lowest depth at the place of the mouse.<br>
The "global.mouseoverobject"  variable works for all uiz objects except frames and returns the one with the lowest depth at the place of the mouse.<br>
The normal mouseover variable is going to be the most useful to you, and is recommended to use in normal objects.<br>
</p>

<p><b>Common checks
</b><br>
Almost every uiz object has an uiz_beginstep() script in its begin step event.<br>
This script contains all of the important checks to be done for the mouse.<br>
<br>
Also a lot of object have the code "kmouseover=uiz_mouse_isonobject_leftcheck(id)" in their normal step event which gives a the objects a general variable to use in other scripts.<br>
A kmouseover of 0 means no mouse.<br>
A kmouseover of 1 means the mouse hovers over the object.<br>
A kmouseover of 2 means the mouse hovers over the object and the left mouse button is being held.<br>
A kmouseover of 3 means the mouse hovers over the object and the left mouse button has just been pressed.<br>
A kmouseover of 4 means the mouse hovers over the object and the left mouse button has just been released.<br>

</p>

<p><b>freezing the mouse
</b><br>
You have to be EXTEMELY careful when freezing the mouse, not correctly unfreezing it can cause issues like the mouse not working anymore.<br>
Setting the global.mousefrozen variable to true removes all uiz mousechecks and makes sure that the "global.mouseover" variables aren't changes anymore.<br>
No uiz object will react to the mouse anymore.<br>
The mouse needs to be unfrozen by setting this variable to false when you're done.<br>
If you have a hard time correctly unfreezing the mouse, or just want to be very sure, you can use "uiz_setmousesafety".<br>
This script needs to be called every step while the mouse should be frozen, and if it isn't called anymore then the mouse will automatically unfreeze.<br>
</p>

<p><b>Custom mouse sprites
</b><br>
Uiz sometime needs to change the mouse to something like a hand when the mouse hovers over a button.<br>
However, in your game you might have different sprites for your mouse. <br>
Therefore the script <a href="set_cursor.htm">uiz_set_cursor(constant)</a> was made.<br>
It takes the same constants as  "window_set_cursor" (refer to game maker manual).<br>
You can set a type of sprite for each constants using: global.uiz_cr_constanct_name.<br>
Uiz reset the mouse to cr_default in the beginning of every step.<br>
See <a href="set_cursor.htm">uiz_set_cursor(constant)</a> for more info.<br>
</p>
</BODY>
</HTML>
