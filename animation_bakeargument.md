
<p>
<b>uiz_animation_bakeargument(animation,argument)</b><br>
Most animation's don't take any arguments and are just animations.<br>
The _bounce_ animations do take a single argument, which you'll need this function for.<br>
The argument supplied must be a positive, round number.<br>
On the _bounce_ animations it will change the amount of bounces. The default amount of bounces is 3.<br>
Having an argument of 0 will resort to default values.<br>
If you have an object in which you can specify an animation using the variable "animation" then you could say:<br>
animation=uiz_animation_bakeargument(uiz_bounce_in,2);<br>
Of couse this would still be valid:<br>
animation=uiz_bounce_in;<br>
In that case a bounce value of 3 will be used.
</p>




