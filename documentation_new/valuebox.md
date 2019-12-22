
<p><b>obj_uiZ_valuebox
</b><br>
A nice little input box for numbers only.<br>
Has a plus and minus button on the right side.<br>
When typing there will be a "|" character on the place the user is typing at with a breathing effect defined by you.<br>
This object has some custom <a href="backgrounds.htm">background</a> code, making all the _in variables activated when the user is typing inside the stringbox.
</p>
<p><b>Settings
</b><br>
-value[0]: You can just set the value the valuebox displays.<br>
-plusbuttoncolor[c_green]: The color the little plus button should have.<br>
-plusbuttononcolor[c_olive]: The color the little plus button should have when the mouse hovers over it.<br>
-plusbuttonincolor[c_lime]: The color the little plus button should have when the mouse clicks it.<br>
-minbuttoncolor[c_red]: The color the little minus button should have.<br>
-minbuttononcolor[c_orange]: The color the little minus button should have when the mouse hovers over it.<br>
-minbuttonincolor[c_yellow]: The color the little minus button should have when the mouse clicks it.<br>
-iconcolor[c_white]: The color of the plus and minus signs on the buttons.<br>
-textcolor[c_black]: The color the text indicating the current value should be.<br>
-butmargin[2]: The space around the plus and minus buttons.<br>
-butrightmargin[0]: The distance from the plus and minus buttons to the right edge of the bar .<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-butsteps[0.5]: Time in seconds of how long it will take before the plus or minus button enters "rapid mode".<br>
-valuespeed[1]: How much the valuebox value should go up when you press a plus or minus button.<br>
-valuefastspeed[180]: How much the valuebox value should go up per second when you press a plus or minus button.<br>
-typeanimationin[uiz_exponential_in]: The animation when the "|" icon appears when typing.<br>
-typeanimationout[uiz_exponential_in]: The animation when the "|" icon disappears when typing.<br>
-countspeed[1]: The time in seconds the typeanimationin and typeanimationout will take.<br>
-allowdec[true]: Whether to allow decimal numbers or not.<br>
-maxvalue[10000]: The largest value allowed in the valuebox anything typed above this number wil be clamped down.<br>
-minvalue[-10000]: The smallest value allowed in the valuebox anything typed above this number wil be clamped up.
-messagetext["Enter a value"]: Will be what's shown in the messagebox when you are on a platform which doesn't support a keyboard.
<br><br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Readable variables
</b><br>
-update: Whenever the user in typing in the box and adds a character or presses the plus or minus button.<br>
-updated: Whenever the user is done typing or presses the plus or minus button.<br>
-value: What number is inside the box<br>
</p>
<p><b>Functions
</b><br>
-uiz_valuebox_setvalue(instanceid,value[""])<br>
-value=uiz_valuebox_getvalue(instanceid)<br>
-uiz_valuebox_setcolor(instanceid,textcolor[c_black],plusbuttoncolor[c_green],plusbuttononcolor[c_olive],plusbuttonincolor[c_lime],minbuttoncolor[c_red],minbuttononcolor[c_orange],minbuttonincolor[c_yellow],iconcolor[c_white])<br>
-uiz_valuebox_setmargin(instanceid,button knob margins[2], button right margin[0])<br>
-uiz_valuebox_setfont(instanceid,font[-1])<br>
-uiz_valuebox_setbuttonspeed(instanceid,increase amount[1], rapid speed[180], rapid time[0.5])<br>
-uiz_valuebox_setcursoranimation(instanceid,animation in[uiz_exponential_in],animation out[uiz_exponential_in],time[1])<br>
-uiz_valuebox_setcriteria(instanceid,max[10000],min[-10000],decimals[true])<br>
-uiz_valuebox_setmessagetext(instanceid,text["Enter a value"])<br>
</p>
<p><b>Visuals
</b><br>
<img src="objects/valuebox.png">
</p>

</BODY>
</HTML>
