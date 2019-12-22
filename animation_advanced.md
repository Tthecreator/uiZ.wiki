
<p><b>Advanced animation
</b><br>
Most uses of animations in uiz will use the uiz_animation_getfunction function, which only supports one formula, and always takes and returns a value from 0 to 1.<br>
Advanced animation can hold more formulas, and can have more steps.<br>
It can be used on any objects(even non-uiz objects) and requires the uiz_animation_init() to be called.<br>
Using these animation scripts generates a few local variables and arrays for the object which you called the function from.<br>
<br>
Once you've initialized the animation script, you can create an animation using uiz_animation_create().<br>
Uiz_animation_create(animationtimepoints) takes one argument, the number of "points" the animation should have.<br>
An animation of one point can only has a start and a finish point, while an animation of 100 points, will have 100 places at which you can manipulate it.<br>
You can call the "uiz_animation_create" script as many times as you want and create have as many animations run simultaniousely as you want, just dont call the "uiz_animation_init" script multiple times.<br>
<br>
To take a point on the animation timeline and manipulate it you can call "uiz_animation_add(animationid,attime,value,optional curvetype)"<br>
It takes an animationid returnd by "uiz_animation_create" and a an attime value, which is above zero and below (or equal to) the value given to uiz_animation_create().<br>
The value is how "high" the point should be.(Look at the images below for clarification)<br>
"optional curvetype" is an optional value in which you can specify a formula for the graph, which you can find in the "Animations in general" page.<br>
<br>
Later, if you have a point, but want to change it, you can do this by using "uiz_animation_setpoint(animationid,attime,value,optional curvetype)".<br>
It takes the same type of arguments as "uiz_animation_add" and changes the value and curvetype of a point at the specified attime.<br>
You cannot change a points attime value after it has been created nor can you delete it.<br>
<br>
If you want to change the animations of other objects, you can use the "uiz_animation_applyto(objectid)" function, which requires an object id.<br>
After this has been called al the uiz_animation functions will be executed from the given object.<br>
You won't be able to change or create any animations on your original object which applyto was called from, and so you'll have to use "uiz_animation_applyto(id)" to reset it.<br>
<br>
Once you've got all your animations in place, you can use "uiz_animation_get(animationid,attime)", to get your animation at any point in time,<br>
that is bigger (or equal to) 0 and lower (or equal to) the initial "points" value of "uiz_animation_create".<br>
<br><br>
</p>
<p><b>Visual representation of graphs
</b><br>Example 1:
<table>
<tr>
<td>
uiz_animation_init()<br>
anim=uiz_animation_create(100)<br>
uiz_animation_addpoint(anim,33,1,uiz_circular_in)<br>
uiz_animation_addpoint(anim,66,0.5,uiz_wigle)<br>
</td>
<td>
<img src="animations/example1.png">
</td>
<td>
You can see a few problems with this graph, the first and last path.<br>
By default graphs will start at 0 and stop at 1.<br>
These are straight formulas, and if you don't want this, you'll need to override them as shown in example 2.
</td>
</tr>
</table>

<table>
<tr>
<td>
uiz_animation_init()<br>
anim=uiz_animation_create(100)<br>
uiz_animation_setfirstpoint(anim,25,uiz_exponential_inout)<br>
uiz_animation_addpoint(anim,33,100,uiz_circular_in)<br>
uiz_animation_addpoint(anim,66,50,uiz_wigle)<br>
uiz_animation_addlastpoint(anim,80)<br>
</td>
<td>
<img src="animations/example2.png">
</td>
<td>
This graph starts at 24 and ends at 80.<br>
</td>
</tr>
</table>



</p>


