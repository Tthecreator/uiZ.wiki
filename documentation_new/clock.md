
<p><b>obj_uiZ_clock
</b><br>
Draws a clock that consists out of two different sprites:<br>
-A sprite holding a big marking (image 0) and some sort of small marking (image 1). This sprites origin need to be centered.<br>
-A sprite holding the clock pointers. A second (image 0), minute (image 1) and hour (image 2) pointer. This sprite's origin need to be at the place you want the pointer to connect to the middle of your clock.<br>
<br><br>
All the animation can be set to uiz_zero to give the pointers a sudden "jump" instead of an animation.<br>
</p>
<p><b>Settings
</b><br>
-bigdots[12]: Number of big markings around the clock.<br>
-smalldots[4]: Number of small markings between two big markings.<br>
-dotsprite[spr_uiZ_win31_analogclock_dots]: The sprite to use for the markings.<br>
-pointersprite[spr_uiZ_win31_analogclock_pointer]: The sprite to use for the pointers.<br>
-pointersize[0.5]: How big the pointer should be.<br>
-pointersizetype[fcm]: The type of the size of the pointer.<br>
-pointercolor[c_white]: The color blend of the pointersprites in the clock.<br>
-time[-1]: A timecode holding the amount of seconds since 1970. If this is -1 then date_current_datetime(); will be used for this value.<br>
-seconds[true]: Whether to draw the seconds pointer.<br>
-minutes[true]: Whether to draw the minutes pointer.<br>
-hours[true]: Whether to draw the hour pointer.<br>
-secondanimation[uiz_exponential_in]: The animation the secondpointer has between 2 seconds.<br>
-minuteanimation[uiz_zero]: The animation the minutepointer has between 2 minutes.<br>
-houranimation[uiz_straight]: The animation the hourpointer has between 2 hours.<br>

<br><br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Functions
</b><br>
-uiz_clock_setdots(instanceid,bigdots[12],smalldots[4])<br>
-uiz_clock_setsprite(instanceid,dotsprite[spr_uiZ_win31_analogclock_dots],pointersprite[spr_uiZ_win31_analogclock_pointer])<br>
-uiz_clock_setpointercolor(instanceid,pointercolor[c_white])<br>
-uiz_clock_setpointersize(instanceid,size[0.5],sizetype[fcm])<br>
-uiz_clock_settime(instanceid,time[-1 for real time])<br>
-uiz_clock_enablepointers(instanceid,seconds[true],minutes[true],hours[true])<br>
-uiz_clock_setanimation(instanceid,secondsanimation[uiz_exponential_in],minutesanimation[uiz_zero],hoursanimation[uiz_straight])<br>
</p>
<p><b>Readable variables
</b><br>
-selected: What tab is selected, starting from 0.<br>
</p>
<p><b>Visuals
</b><br><br>
<img src="objects/tabs.png">
</p>




