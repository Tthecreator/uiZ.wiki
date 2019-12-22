
<p><b>obj_uiZ_template_tiles</b><br>
This is an object made for you to copy over, and add code to it yourself.<br>
This is meant for you to easily make stuff like inventory's, picturegrids, etc...<br>
It has support for scrolling.<br>
You can place your drawing code inside the premade script in the Draw GUI event right after the line //your code here".<br>
</p>
<p><b>Your own code:</b><br>
You'll be able to draw stuff per tile, and everything you do will automatically be contained within the object. (So nothing will be drawn outside it).<br>
For this you can use these variables:<br>
-ix: left side x coordinate<br>
-iy: top side y coordinate<br>
-ilx: right side x coordinate<br>
-ily: bottom side y coordinate<br>
-iw: width<br>
-ih: height<br>
-xc: column number<br>
-yc: row number<br>
-cell: cell number<br>
</p>
<p><b>Settings:</b><br>
-items[50]: How many items there should be in the grid.<br>
-itemwidth[0.4]: The width of an item.<br>
-itemwidthtype[dp]: The type of width of an item.<br>
-itemheight[0.4]: The height of an item.<br>
-itemheighttype[dp]: The type of height of an item.<br>
-marginwidth[20]: The width of the margins between items.<br>
-marginwidthtype[px]: The type of width of the margins between items.<br>
-marginheight[20]: The height of the margins between items.<br>
-marginheighttype[px]: The type of height of the margins between items.<br>
-minmargin[20]: The absolute minimum margin between two items.<br>
-minmargintype[px]:  The type of the absolute minimum margin between two items..<br>
-scrollway[uiz_vertical]: The orientation this object should scroll in.<br>
-keepratio[true]: Have the items always in the same ratio as specified at itemwidth and itemheight, even when items should be rescaled.<br>
-scaleup[false]: Whether to scale the margins (false) or whether to scale the items (true).<br>
-sortway[uiz_horizontal]: What orientation the cells should be ordered in. uiz_horizontal means that first a whole row is filled up before it start with the next column.<br>
-enablescrollbar[!global.systemsupportstouch]: Whether to enable the scrollbar or not. Scrolling useing the mouse will still work.<br>
-enablescroll[true]: Whether to enable scrolling.<br>
-scrollbarsize[0.2]: The size of the scrollbar.<br>
-scrollbarsizetype[dp]: The type of size of the scrollbar.<br>
-scrollbarsprite[spr_uiZ_scrollbar]: which sprite to use. The sprite should follow a few rules, listen on <a href="scrollbar.htm">this</a> page.
-scrollbarcolor[c_white]: which color blend the sprite of the scrollbar should get.(may not apply to all parts)<br>
-scrollbacktexturemode[uiz_texturemode_fill]: How sprites should be stretched/tiled. You can choose the constants: uiz_texturemode_fill, uiz_texturemode_fill_edgeless, uiz_texturemode_tile, uiz_texturemode_tilefit.<br>

</p>
<p><b>Visuals:</b><br>
<img src="objects/template_tiles.png">
</p>
</BODY>
</HTML>

