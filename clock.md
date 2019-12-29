# obj_uiZ_clock

Draws a clock that consists out of two different sprites:

* A sprite holding a big marking (sprite index 0) and some sort of small marking (sprite index 1). This sprites origin need to be centered. This represents the numbers on the clock.
* A sprite holding the clock pointers. A second (sprite index 0), minute (sprite index 1) and hour (sprite index 2) pointer.

This sprite's origin need to be at the place you want the pointer to connect to the middle of your clock.

This clock has a "windows 3.1" look by default, because it was originally made for the windows 3.1 example

All the animation can be set to uiz_zero to give the pointers a sudden "jump" instead of an animation.

## Settings

* **bigdots[12]:** Number of big markings around the clock.
* **smalldots[4]:** Number of small markings between two big markings.
* **dotsprite[spr_uiZ_win31_analogclock_dots]:** The sprite to use for the markings.
* **pointersprite[spr_uiZ_win31_analogclock_pointer]:** The sprite to use for the pointers.
* **pointersize[0.5]:** How big the pointer should be.
* **pointersizetype[[fcm](posinframe)]:** The [type of the size](posinframe) of the pointer.
* **pointercolor[c_white]:** The color blend of the pointersprites in the clock.
* **time[-1]:** A timecode holding the amount of seconds since 1970. If this is -1 then date_current_datetime(); will be used for this value.
* **seconds[true]:** Whether to draw the seconds pointer.
* **minutes[true]:** Whether to draw the minutes pointer.
* **hours[true]:** Whether to draw the hour pointer.
* **secondanimation[uiz_exponential_in]:** The animation the secondpointer has between 2 seconds.
* **minuteanimation[uiz_zero]:** The animation the minutepointer has between 2 minutes.
* **houranimation[uiz_straight]:** The animation the hourpointer has between 2 hours.

<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.md">here</a></i>
</p>
<p><b>Functions
</b>
-uiz_clock_setdots(instanceid,bigdots[12],smalldots[4])
-uiz_clock_setsprite(instanceid,dotsprite[spr_uiZ_win31_analogclock_dots],pointersprite[spr_uiZ_win31_analogclock_pointer])
-uiz_clock_setpointercolor(instanceid,pointercolor[c_white])
-uiz_clock_setpointersize(instanceid,size[0.5],sizetype[fcm])
-uiz_clock_settime(instanceid,time[-1 for real time])
-uiz_clock_enablepointers(instanceid,seconds[true],minutes[true],hours[true])
-uiz_clock_setanimation(instanceid,secondsanimation[uiz_exponential_in],minutesanimation[uiz_zero],hoursanimation[uiz_straight])
</p>
<p><b>Readable variables
</b>
-selected: What tab is selected, starting from 0.
</p>
<p><b>Visuals
</b>
<img src="objects/clock.png">
</p>




