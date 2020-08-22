# Animation constants

For a general overview of how to use animations in uiZ, please see [**Animations in general**](animation)

There are quite a few functions and variables that require a animation constant.  
Animations can be used using the function "uiz_animation_getFunction".

To make ui look te best and to prevent visual artifacts, it is generally recommended to use an animation that doesn't "overshoot". (e.g. animations that don't cross their respective red boundaries.)

Here is a list of all constants:
<table>
<tr><td>uiz_straight</td><td><img src="animations/straight.png"></td></tr>

<tr><td>uiz_quadratic_in</td><td><img src="animations/quadratic_in.png"></td></tr>
<tr><td>uiz_quadratic_out</td><td><img src="animations/quadratic_out.png"></td></tr>
<tr><td>uiz_quadratic_inout</td><td><img src="animations/quadratic_inout.png"></td></tr>
<tr><td>uiz_quadratic_outin</td><td><img src="animations/quadratic_outin.png"></td></tr>

<tr><td>uiz_sin_in</td><td><img src="animations/sin_in.png"></td></tr>
<tr><td>uiz_sin_out</td><td><img src="animations/sin_out.png"></td></tr>
<tr><td>uiz_sin_inout</td><td><img src="animations/sin_inout.png"></td></tr>
<tr><td>uiz_sin_outin</td><td><img src="animations/sin_outin.png"></td></tr>

<tr><td>uiz_exponential_in</td><td><img src="animations/exponential_in.png"></td></tr>
<tr><td>uiz_exponential_out</td><td><img src="animations/exponential_out.png"></td></tr>
<tr><td>uiz_exponential_inout</td><td><img src="animations/exponential_inout.png"></td></tr>
<tr><td>uiz_exponential_outin</td><td><img src="animations/exponential_outin.png"></td></tr>

<tr><td>uiz_circular_in</td><td><img src="animations/circular_in.png"></td></tr>
<tr><td>uiz_circular_out</td><td><img src="animations/circular_out.png"></td></tr>
<tr><td>uiz_circular_inout</td><td><img src="animations/circular_inout.png"></td></tr>
<tr><td>uiz_circular_outin</td><td><img src="animations/circular_outin.png"></td></tr>

<tr><td>uiz_cubic_in</td><td><img src="animations/cubic_in.png"></td></tr>
<tr><td>uiz_cubic_out</td><td><img src="animations/cubic_out.png"></td></tr>
<tr><td>uiz_cubic_inout</td><td><img src="animations/cubic_inout.png"></td></tr>
<tr><td>uiz_cubic_outin</td><td><img src="animations/cubic_outin.png"></td></tr>

<tr><td>uiz_smoothstep</td><td><img src="animations/smoothstep.png"></td></tr>
<tr><td>uiz_spring</td><td><img src="animations/spring.png"></td></tr>
<tr><td>uiz_acceldecel</td><td><img src="animations/acceldecel.png"></td></tr>

<tr><td>uiz_bounce_</td><td>The following bouncing animations can have the amount of bounces specified.<br>
Please refer to: <a href="animation_bakeargument.md">uiz_animation_bakeargument(animation,argument)</a><br>
The default number of bounces is 3.</td></tr>
<tr><td>uiz_bounce_in</td><td><img src="animations/bounce_in.png"></td></tr>
<tr><td>uiz_bounce_out</td><td><img src="animations/bounce_out.png"></td></tr>
<tr><td>uiz_bounce_inout</td><td><img src="animations/bounce_inout.png"></td></tr>
<tr><td>uiz_bounce_outin</td><td><img src="animations/bounce_outin.png"></td></tr>

<tr><td>uiz_anticipate_in</td><td><img src="animations/anticipate_in.png"></td></tr>
<tr><td>uiz_anticipate_out</td><td><img src="animations/anticipate_out.png"></td></tr>
<tr><td>uiz_anticipate_inout</td><td><img src="animations/anticipate_inout.png"></td></tr>
<tr><td>uiz_anticipate_outin</td><td><img src="animations/anticipate_outin.png"></td></tr>

<tr><td>uiz_wigle</td><td><img src="animations/wigle.png"></td></tr>

<tr><td>uiz_elastic_in</td><td><img src="animations/elastic_in.png"></td></tr>
<tr><td>uiz_elastic_out</td><td><img src="animations/elastic_out.png"></td></tr>
<tr><td>uiz_elastic_inout</td><td><img src="animations/elastic_inout.png"></td></tr>
<tr><td>uiz_elastic_outin</td><td><img src="animations/elastic_outin.png"></td></tr>

<tr><td>uiz_one</td><td><img src="animations/one.png"></td></tr>
<tr><td>uiz_zero</td><td><img src="animations/zero.png"></td></tr>

</tr>
</table>