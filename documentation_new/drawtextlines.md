
<p><b>obj_uiZ_drawtextlines
</b><br>
Good for multiple lines of text.<br>
The text is contained and any characters that don't fit into the width or height of the object are cut off.<br>
This object is not made for user input.<br>
A fairly fast object, since it only checks which characters fit into the objects when you call uiz_fixgeneralpos, instead of every step.<br>
</p>
<p><b>Settings
</b><br>
-color[c_black]: The color of the text.<br>
-text[""]: What text to draw.<br>
-center[true]: Whether to center the text inside the object.<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-marginw[3]: Adds a pixel margin where characters will be cut off. How higher this number is, the more characters might be cut off.<br>
-marginh[0]: Adds a pixel margin where lines will be cut off. How higher this number is, the more lines might be cut off.<br>
</p>
<p><b>Readable variables
</b><br>
-drawtext: A string containing all the characters and lines that do fit into the object.<br>
</p>
<p><b>Functions
</b><br>
-uiz_drawtextlines_setcolor(instanceid,color[c_black])<br>
-uiz_drawtextlines_settext(instanceid,text[""])<br>
-uiz_drawtextlines_setfont(instanceid,font[-1])<br>
-uiz_drawtextlines_setcenter(instanceid,center[true])<br>
-uiz_drawtextlines_setmargins(instanceid,marginw[3],marginh[0])<br>
</p>


