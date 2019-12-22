
<p><b>uiz_destroyobject(id)
</b><br>
Safely destroys an uiZ object.<br>
It is important you use this script instead of the normal instance_destroy() script, as this script removes the reference to this object from its parent.<br>
If the normal instance_destroy script is called, crashes are likely to occur.<br>
Also deletes ALL CHILDREN and GRANDCHILDREN of the object being deleted.<br>
If you don't want everything to be deleted you can use uiz_children_adopt() to place the children somewhere else.<br>
</p>


