
<p><b>obj_uiZ_text_background
</b><br>
Alike the <a href="drawtext">obj_uiZ_drawtext</a> object, but this one supports all types of halign and valign.<br>
The original drawtext object had to be kept for compatibility reasons.<br>
Good for a SINGLE LINE of text.<br>
The text is contained and any characters that don't fit into the width of the object are cut off.<br>
A uiz background will be drawn behind the text.<br>
</p>
<p><b>Settings
</b><br>
-color[c_black]: The color of the text.<br>
-text[""]: What text to draw.<br>
-halign[fa_left]: How to draw the text. A halign of fa_left means that the object will be on the left side of the object, fa_middle/center means the text is centered on the middle of the object and fa_right means that the object will be drawn from the right of the object.<br>
-valign[fa_left]: How to draw the text. A halign of fa_top means that the object will be on the top side of the object, fa_middle/center means the text is centered on the middle of the object and fa_bottom means that the object will be drawn from the bottom of the object.<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Readable variables
</b><br>
none
</p>
<p><b>Functions
</b><br>
-uiz_text_setcolor(instanceid,color[c_black])<br>
-uiz_text_setfont(instanceid,font[-1])<br>
-uiz_text_settext(instanceid,text[""])<br>
-uiz_text_setalign(instanceid,halign[fa_left],valign[fa_top])<br>
</p>

</BODY>
</HTML>


