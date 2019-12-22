
<p><b>scroll=uiz_drawscrollbar_horizontal/vertical(rx,ry,rlx,rly,scrollbarsprite,scrollbarcolor,scrollbarbacktexturemode,scroll,scrolllines,middlemousescroll,scrollspeed)
</b><br>
Will draw a scrollbar.<br>
The "scroll=" part is important, see argument 7<br>
Can create some weird effects if the vertical versions width is bigger than its height, and also if the height is bigger than then width for the horizontal version.<br>
If not sure of the size use "uiz_drawscrollbar" which does a check which direction the scrollbar fits the best.
0-3: position: From where to where the bar would be drawn, in real x coordinates.<br>
4-scrollbarsprite: which sprite to use. The sprite should follow a few rules, listen further down in this page.
5-scrollbarcolor: which color blend the sprite should get.(may not apply to all parts)<br>
6-scrollbacktexturemode: How sprites should be stretched/tiled. You can choose the constants: uiz_texturemode_fill, uiz_texturemode_fill_edgeless, uiz_texturemode_tile, uiz_texturemode_tilefit.<br>
7-scroll: A special value that should be the same variable as returned by the draw_scrollbar_ function. This is value that holds mouse data, and scrolldata.<br>
On the scroll variable you can use "uiz_scrollbar_setvalue" and "uiz_scrollbar_getvalue" (same as "uiz_positify").<br>
8-scrolllines: How many steps the scrollbar has. If you're drawing out a list, then this would be:  "(your list size)-(how many list items fit on my object without scrolling)"<br>
9-middlemousescroll: A bool value whether you want scrolling to be enabled. There is no mouse position checking for this value, so you'll have to program that yourself.<br>
10-scrollspeed: how many scrolllines the middle mouse scroll wheel and/or the buttons should scroll every time you interact with them.<br>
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

