
<p><b>
</b><br>
An object version of the uiz_drawscrollbar_horizontal/vertical script.<br>
<br>
Just having this object isn't enough to create a scrollable frame.<br>
Some code is required, but in principle you need to set a frame's addx/addy variables equal to the scroll of the scrollbar.<br>
</p>
<p><b>Settings
</b><br>
-scrollbarsprite[spr_uiZ_scrollbar]: which sprite to use. The sprite should follow a few rules, listen further down in this page.
-scrollbarcolor[c_white]: which color blend the sprite should get.(may not apply to all parts)<br>
-scrollbacktexturemode[uiz_texturemode_fill]: How sprites should be stretched/tiled. You can choose the constants: uiz_texturemode_fill, uiz_texturemode_fill_edgeless, uiz_texturemode_tile, uiz_texturemode_tilefit.<br>
-scrolllines[100]: How many steps the scrollbar has. If you're drawing out a list, then this would be:  "(your list size)-(how many list items fit on my object without scrolling)"<br>
-scrollspeed[1]: how many scrolllines the middle mouse scroll wheel and/or the buttons should scroll every time you interact with them.<br>
</p>
<p><b>Readable variables
</b><br>
-scroll: how far scrolled down the bar has. (a value between 0 and the amount of scrolllines). You don't have to use "uiz_drawscrollbar_getvalue".
</p>
<p><b>Functions
</b><br>
-uiz_scrollbar_settings(instanceid,sprite[spr_uiZ_scrollbar],color[c_white],backtexturemode[uiz_texturemode_fill],scrollspeed[1])<br>
-uiz_scrollbar_setlines(instanceid,lines[100])<br>
-scroll=uiz_scrollbar_getscroll(instanceid)<br>
</p>
<p>
A valid scrollbar sprite holds the following images:<br>
0. A button down sprite that also acts as a right button on horizontal scrollbars.<br>
1. The same as 0, but then when the mouse hovers over it.<br>
2. The same as 0, but then when the mouse clicks it.<br>
3. A button up sprite that also acts as a left button on horizontal scrollbars.<br>
4. The same as 3, but then when the mouse hovers over it.<br>
5. The same as 3, but then when the mouse clicks it.<br>
6.The top/left part of a scrollbar.<br>
7. The same as 6, but then when the mouse hovers over it.<br>
8. The same as 6, but then when the mouse clicks it.<br>
9.The bottom/right part of a scrollbar.<br>
10. The same as 9, but then when the mouse hovers over it.<br>
11. The same as 9, but then when the mouse clicks it.<br>
12.The middle part of a vertical scrollbar.<br>
13. The same as 12, but then when the mouse hovers over it.<br>
14. The same as 12, but then when the mouse clicks it.<br>
15: A sprite to put on the middle of the scrollbar.<br>
16: A background sprite for behind the scrollbar.<br>
17.The middle part of a horizontal scrollbar.<br>
18. The same as 17, but then when the mouse hovers over it.<br>
19. The same as 17, but then when the mouse clicks it.<br>
<br>
Note: you can use spr_uiZ_scrollbar as a reference.<br>
</p>

<p><b>Visuals
</b><br>
<img src="objects/scrollbar.png">
</p>

</BODY>
</HTML>
