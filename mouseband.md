
<p><b>obj_uiZ_mouseband
</b><br>
This object is made for advanced use. It's an object made for use with swipable frames and all kinds of things.<br>
The object is invisible and has some variables that keep track of mouse movement.<br>
Also this object is able to switch between acting like a normal object (and thus be a part of the mouse checking meaning that if this object is in a valid place behind other objects it will not count as if the mouse is over it), and between a mode where the mouse ignores any containment methods through the object.<br>
This object freezes the mouse when it is pressed, until the left mouse button is released.<br>
</p>
<p><b>Settings
</b><br>
-disablemousecontain[true]: Whether to still count the mouse as hovering over/clicking the object, if the mouse is doing that at places where the object shouldn't be.<br>
</p>
<p><b>Readable variables
</b><br>
-movedx: How much the mouse x coordinate has changed since the mouse pressed the button. (Doesn't update when the mouse isn't interacting with this object)
-movedy: How much the mouse x coordinate has changed since the mouse pressed the button. (Doesn't update when the mouse isn't interacting with this object)
-oldx: The starting position of the mouse the moment when this object was pressed.<br>
-oldy: The starting position of the mouse the moment when this object was pressed.<br>
-hasmouse: Whether this object has frozen the mouse or not.<br>
-updated: Whenever the mouse presses or releases the object.<br>
</p>
<p><b>Scripts
</b><br>
-uiz_mouseband_releasemouse(instance id): Makes the mouseband release the mouse if the mouse has been frozen by that object.<br>
</p>
</BODY>
</HTML>


