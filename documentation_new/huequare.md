
<p><b>obj_uiZ_huesquare
</b><br>
An object version of the draw_huesquare script, but the obect has some input options.<br>
Adds little pointer square that can be dragged to any position on the square to return a color.<br>
</p>
<p><b>Settings
</b><br>
-h[0]: The hue value (0 for left, 255 for right) of where the pointer is. This setting can be changed by user input.<br>
-s[0]: The saturation value (0 for bottom, 255 for top) of where the pointer is. This setting can be changed by user input.<br>
-v[255]: The value value (from 0 to 255) of what the square should be. This setting can NOT be changed by user input.<br>
-squaresize[3]: How big the pointer square should be, from the center to the closest edge. A value of 3 whould mean a size of 6x6 pixels.<br>
-animation[true]: whether animations on this object should be enabled.<br>
-hanimationtype[uiz_quadratic_out]: What animation the pointer should have for the h value when you move it.<br>
-sanimationtype[uiz_quadratic_out]: What animation the pointer should have for the s value when you move it.<br>
-rgbanimationtype[uiz_quadratic_out]: What animation the inr, inb and ing value should have.<br>
-anicountspeed[0.1]: How long the animation should take in seconds.<br>
</p>
<p><b>Functions
</b><br>
-uiz_huesquare_setcolor_hsv(instanceid,h[0],s[0],v[255])<br>
-color=uiz_huesquare_getcolor(instanceid)<br>
-uiz_huesquare_setpointersettings(instanceid,size[3])<br>
-uiz_huesquare_setanimation(instanceid,enabled[true],hanimation[uiz_quadratic_out],sanimation[uiz_quadratic_out],rgbanimation[uiz_quadratic_out],time[0.1])<br>
-uiz_huesquare_setvalues(instanceid,h,s,v)<br>
</p>
<p><b>Readable variables
</b><br>
-anicount: A value from 0 to one indicating how far an animation is with playing.<br>
-h: A value indicating the hue value of where the pointer is. Animations are ignored and this value will change instantly when the user presses somewhere on the huesquare.<br>
-inh: This is a hue value that is constantly updated during animations.<br>
-fromh: The old hue value of where the hue used to be during an animation.<br>
-s: A value indicating the saturation value of where the pointer is. Animations are ignored and this value will change instantly when the user presses somewhere on the huesquare.<br>
-ins: This is a saturation value that is constantly updated during animations.<br>
-froms: The old saturation value of where the saturation used to be during an animation.<br>
-color: Which color the user selected(a game maker color code).<br>

-tor: Will give you a converted red color value. Animations are ignored and this value will change instantly when the user presses somewhere on the huesquare.<br>
-inr: Will give you a converted red color value which updates during animations.<br>
-fromr: The old red value of what the old red value was before an animation, while an animation is going on.<br>

-tob: Will give you a converted blue color value. Animations are ignored and this value will change instantly when the user presses somewhere on the huesquare.<br>
-inb: Will give you a converted blue color value which updates during animations.<br>
-fromb: The old blue value of what the old blue value was before an animation, while an animation is going on.<br>

-tog: Will give you a converted green color value. Animations are ignored and this value will change instantly when the user presses somewhere on the huesquare.<br>
-ing: Will give you a converted green color value which updates during animations.<br>
-fromg: The old green value of what the old green value was before an animation, while an animation is going on.<br>

-incolor: Will give you a color value which updates during animations.<br>
-icolor: Which color the little pointer square has.<br>
-update: Whenever any value changes during an animation.<br>
-updated: Whenever the color changes, but it ignores animations, and is only true for one step.<br>

</p>
<p><b>Visuals
</b><br>
<img src="objects/huesquare.png">
</p>


