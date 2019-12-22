
<p><b>uiz_destroyobject_animation_default(id)
</b><br>
Safely destroys an uiZ object, but does it with style.<br>
It is similar in function as uiz_destroyobject_animation, but it uses a default animation of uiz_straight over a timespan of half a second.<br>
You can change the destroy animation by using the function <a href="setdestroyanimation.htm">uiz_setdestroyanimation.</a><br>
By default this would be: uiz_setdestroyanimation(window,uiz_straight,uiz_straight,uiz_straight,0.5);<br>
It is important you use this script instead of the normal instance_destroy() script, as this script removes the reference to this object from its parent.<br>
If the normal instance_destroy script is called, crashes are likely to occur.<br>
Also deletes ALL CHILDREN and GRANDCHILDREN of the object being deleted.<br>
If you don't want everything to be deleted you can use uiz_children_adopt() to place the children somewhere else.<br>
The object is still accessible until the animation is over, then it will be destroyed.<br>
For information on how the animation part works, see "uiz_setopeninganimation" and "Animations in general".<br>
</p>



