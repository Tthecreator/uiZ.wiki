
<p><b>obj_uiZ_stringbox
</b><br>
A nice little input box for strings.<br>
When typing there will be a "|" character on the place the user is typing at with a breathing effect defined by you.<br>
This object has some custom <a href="backgrounds.htm">background</a> code, making all the _in variables activated when the user is typing inside the stringbox.
</p>
<p><b>Settings
</b><br>
-value[empty string]: You can just set the value the valuebox displays.<br>
-textcolor[c_black]: The color the text indicating the current value should be.<br>
-selectbackcolor[c_blue]: The color the background should be in selected text.<br>
-selecttextcolor[c_white]: The color the text should be in selected text.<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-accountspeed[2]: Time in seconds of how long it will take before the string box enters "rapid mode" in which it continuously adds the character currently 
-accbetween[2]: Time in seconds of how fast characters will appear in "rapid mode".<br>
-typeanimationin[uiz_exponential_in]: The animation when the "|" icon appears when typing.<br>
-typeanimationout[uiz_exponential_in]: The animation when the "|" icon disappears when typing.<br>
-countspeed[1]: The time in seconds the typeanimationin and typeanimationout will take.<br>
-maxlength[0]: How many characters are allowed in the stringbox. A value of 0 means infinite characters.
-messagetext["Enter a value"]: Will be what's shown in the messagebox when you are on a platform which doesn't support a keyboard.
<br><br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Functions
</b><br>
-uiz_stringbox_setvalue(stringbox,value)<br>
-uiz_stringbox_setcolor(instanceid,text[c_black],selected background[c_blue],selected text[c_white])<br>
-uiz_stringbox_setfont(instanceid,font[-1])<br>
-uiz_stringbox_setrapidmode(instanceid,time to activate[2],speed[2])<br>
-uiz_stringbox_setcursoranimation(instanceid,animation in[uiz_exponential_in],animation out[uiz_exponential_in],time[1])<br>
-uiz_stringbox_setmaxlength(instanceid,maximum length[0] 0 means infinite)<br>
-uiz_stringbox_setmessage(instanceid,messagetext["Enter a value"])<br>
-value=uiz_stringbox_getvalue(stringbox)<br>
</p>
<p><b>Readable variables
</b><br>
-update: Whenever the user in typing in the box and adds a character.<br>
-updated: Whenever the user is done typing.<br>
-value: The string that has been typed inside the box.<br>
</p>
<p><b>Visuals
</b><br>
<img src="objects/stringbox.png">
</p>

</BODY>
</HTML>

