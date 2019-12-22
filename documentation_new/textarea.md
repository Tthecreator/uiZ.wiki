
<p><b>obj_uiZ_textarea
</b><br>
The ultimate way for the user to input multiple lines of text like a comment on something.<br>
Allows the user to select text, and copy and paste that.<br>
As much possible keys have been added to this object.<br>
Will draw a vertical only scrollbar when there isn't enough space for all text to be drawn.<br>
</p>
<p><b>Settings
</b><br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-value[""]: What the text inside the box should be.<br>
-textcolor[c_black]: The color of the text.<br>
-selectbackcolor[c_blue]: The color of the selection indication.<br>
(For more information on the upcoming vars, look into <a href="drawscrollbar.htm">scrollbars</a>):<br>
-scrollbarsize[0.15]: The width of the scroll bar (if necessary).<br>
-scrollbarsizetype[dp]: The type of the width of the scroll bar.<br>
-scrollbarsprite[spr_uiZ_scrollbar]: The sprite to use for the scroll bar.<br>
-scrollbarcolor[c_white]: The color blend of the scroll bar.<br>
-scrollbartexturemode[uiz_texturemode_fill]: The texutremode to use to fill the background of hthe scrollbar.<br>
-scrollspeed[1]: The number of lines scrolled per scroll wheel input.<br>
-accountspeed[1]: Time in seconds of how long it will take before the string box enters "rapid mode" in which it continuously adds the character currently 
-accbetween[0.000001]: Time in seconds of how fast characters will appear in "rapid mode".<br>
-typeanimationin[uiz_exponential_in]: The animation when the "|" icon appears when typing.<br>
-typeanimationout[uiz_exponential_in]: The animation when the "|" icon disappears when typing.<br>
-countspeed[1]: The time in seconds the typeanimationin and typeanimationout will take.<br>
-typecolor[c_black] The color of the "|" icon that appears while typing.<br>
</p>
<p><b>Functions
</b><br>
-uiz_textarea_setfont(instanceid,font[-1])<br>
-uiz_textarea_setcolor(instanceid,text[c_black],selection back[c_blue],type indicator[c_black])<br>
-uiz_textarea_setvalue(instanceid,value[""])<br>
-uiz_textarea_setscrollbarsettings(instanceid,size[0.15],sizetype[dp],sprite[spr_uiZ_scrollbar],color[c_white],texturemode[uiz_texturemode_fill],speed[1])<br>
-uiz_textarea_setrapidmode(instanceid,time to activate[1],speed[0.000001])<br>
-uiz_textarea_setcursoranimation(instanceid,animation in[uiz_exponential_in],animation out[uiz_exponential_in],time[1])<br>
-value=uiz_textarea_getvalue(instanceid)<br>
</p>
</BODY>
</HTML>
