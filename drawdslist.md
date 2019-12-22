
<p><b>obj_uiZ_drawdslist
</b><br>
Draws a ds_list out into a little scrollable area as a list.<br>
This object isn't a structure, yet you still can't give it a manual position due to the inner workings of the object.<br>
It will always default to: "posinframex/y=uiz_fill". If you want this to be in a specific position, you'll need to put it into a frame.<br>
You can't disable the scroll bar.<br>
This object cannot be fully utilized from the designer.<br>
An object made very early on, that's why it might not follow all the naming schemes that are applied to other objects.<br>
</p>
<p><b>Settings
</b><br>
-uselist[-1]: What ds list to use for drawing the text items. This is your main list, and the number of items in the final list will depend on the items in your uselist. -1 means no list.<br>
-usesprlist[-1]: This list adds little sprites on the left of your items. This list HAS to be the same size (or bigger) as the normal uselist. -1 means no list, and no sprites will be drawn. If a single item is -1 then no sprite will be drawn for that item.<br>
-useimglist[-1]: This list defines the image index of the little sprites on the left of your items. This list HAS to be the same size (or bigger) as the normal uselist. -1 means no list, and all image indexes will be 0.<br>
-color[c_white]: the default color of every item in the list.<br>
-oncolor[c_white]: the color of an item in the list when the mouse is over it.<br>
-clickcolor[c_white]: the color of an item in the list when the mouse clicks it.<br>
-margin[2]: The space in pixels between 2 items.<br>
-scrollbarwidth[16]: The width in pixels of the scrollbar.<br>
-scrollbarsprite[spr_uiZ_scrollbar]: The sprite to use for the scroll bar, see uiz_drawscrollbar_ for more information.<br>
-scrollbarbacktextmode[uiz_texturemode_fill]: How to draw the background. You can choose from uiz_texturemode_fill, texturemode_tile and texturemode_tilefit. See uiz_drawscrollbar_ for more information.<br>
-countspeed[0.1]: Time in seconds of how long the "snap animation" should take when scrolling.<br>
-graph[uiz_sin_inout]: What animation type to use for the "snap animation" when scrolling.<br>
-keepselection[false]: Whether to keep something selected when the mouse releases something.<br>
-scrollspeed[100]: How many pixels to scroll every time you scroll the scroll wheel or press the scrollbar buttons.<br>
<br>
</p>
<p><b>Readable variables
</b><br>
-sel: A number giving what item the mouse is pressing. -1 if nothing is selected.<br>
-selected: A number giving what item the mouse has pressed last. -1 if nothing has ever been selected.<br>
</p>
<p><b>Functions
</b><br>
-uiz_drawdslist_setlist(instanceid,uselist[-1],usesprlist[-1],useimglist[-1])<br>
-uiz_drawdslist_setcolor(instanceid,color[c_white],oncolor[c_white],clickcolor[c_white])<br>
-uiz_drawdslist_setmargin(instanceid,margin[2])<br>
-uiz_drawdslist_setscrollbar(instanceid,scrollbarwidth[16],scrollbarsprite[spr_uiZ_scrollbar],scrollbarbacktexmode[uiz_texturemode_fill],countspeed[0.1],graph[uiz_sin_inout],scrollspeed[100])<br>
-uiz_drawdslist_keepselection(instanceid,keepselection[false])<br>
-sel=uiz_drawdslist_getselection(instanceid)<br>
-selected=uiz_drawdslist_getselected(instanceid)<br>
</p>
<p><b>Visuals
</b><br>
Here is some example code:<br><br><br>
f=uiz_c(obj_uiZ_frame)<br>
f.posinframex=px<br>
f.posinframey=px<br>
f.posvalx=100<br>
f.posvaly=100<br>
f.posvalw=100<br>
f.posvalh=400<br>
f.posvalwtype=px<br>
f.posvalhtype=px<br>
uiz_fixgeneralpos(f)<br>
o=uiz_c(obj_uiZ_drawdslist)<br>
uiz_setparent(o,f)<br>
o.posinframex=uiz_fill<br>
o.posinframey=uiz_fill<br>
<br>
uselist=ds_list_create()<br>
ds_list_add(uselist,"hello","this","is","an","item")<br>
o.uselist=uselist<br>
<br>
usesprlist=ds_list_create()<br>
ds_list_add(usesprlist,spr_uiZ_button,spr_uiZ_buttons_load,spr_uiZ_folder,-1,spr_uiZ_buttons_switch)<br>
o.usesprlist=usesprlist<br>
<br>
uiz_fixgeneralpos(o)<br>
<br><br><br>
<img src="objects/drawdslist.png">
</p>


