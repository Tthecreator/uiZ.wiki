
<p><b>obj_uiZ_surfaceholder
</b><br>
This is an object intended for advanced users.<br>
It creates a surface(see game maker manual), and forces all children to be placed within that surface.<br>
The code enabling this to happen is build into the uiz containment scripts, which should run every draw gui event using the code:<br><br>
if uiz_cntn() then{<br>
<br>
uiz_containend()<br>
}<br><br>
You can use this object to have an surface with objects on it and manipulate it in a way, may you desire that in your game.<br>
The surface's size is equal to the object's width and height, and the surface will be resized inside a fix script such as uiz_fixgeneralpos();<br>
</p>
<p><b>Settings
</b><br>
-draw: Whether to draw the surface or not.<br>
-clearsurface: Whether to clear the surface every begin draw event.<br>
</p>
<p><b>Readable variables
</b><br>
-surface: The surface id this objects holds.<br>
</p>

</BODY>
</HTML>
