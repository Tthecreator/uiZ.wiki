
<p><b>
</b><br>
A simple way of displaying lists with multiple sets of data.<br>
There are two ways of defining data in the list:<br>
The first is to have a single ds list with the names of the column rows (will appear in a top bar),<br>and then have a ds_grid to hold your information where the width defines columns and the height the rows.<br>
The second one is to have every column defined in a separate ds_list, and there are 2 ds_lists binding these other ds_lists together:<br>
the mainlist which holds the names of the columns and the listlist which holds the list id indexes of all the column ds_lists.<br>
The first option is preferred over the second and a grid will be used over grids if you defined both.<br>
If should put strings inside your ds_lists and ds_grids, it will draw text in a certain cell. If you put a number inside your ds_list/ds_grid then it will attempt to draw a sprite in that specific cell.<br>
If you put a real number 0 inside a cell, then it won't draw anything there. And if you put a real number 1 inside a cell then it will attempt to draw the same thing that is in the mainlist.<br>
(make sure that you don't have any sprites with index 0 or 1 to draw in the grid)
</p>
<p><b>Settings
</b><br>
-mainlist[-1]: The ds_list holding the names of your columns which will be displayed at the top.<br>
-maingrid[-1]: The ds_grid holding all cell information, but not column names.<br>
-listlist[-1]: A ds_list holding the ds_list indexes to your ds_lists which hold the data for what should be inside your columns. You need to manage these lists yourself.<br>
-destroylists[true]: Whether to destroy all the ds lists and grids, when destroying the gridlist object or when the game/room ends.<br>
-barsize[20]: The size of top bar above a column.<br>
-barsizetype[px]: The size type of top bar above a column.<br>
-textmargin[3]: A pixel value holding the distance between the left of a column divider and the text in a cell.<br>
-minbarsize[20]: The minimum size a column can be.<br>
-minbarsizetype[px]: The type of the minimum size a column can be.<br>
-listheightmargin[2]: Pixel value how much extra height you want to cell to have, besides the text height.<br>
-drawdivider[true]: Wether to draw a divider on the top bar between two columns. Independent of drawdivider.<br>
-dividercolor[c_black]: The color the little topbar column divider line should have.<br>
-enabledivider[true]: Whether the mouse should be able to interact with the divider. Independent of drawdivider.<br>
-cellcolor[c_ltgray]: The color of the lines that make the grid.<br>
-textcolor[c_black]: The color of your text. Works on all text in the object.<br>
-font[-1]: the font to use for all text in the object, a value of -1 means font will be ignored.<br>

-scrollbarwidth[16]: The width in pixels of the scrollbar.<br>
-scrollbarsprite[spr_uiZ_scrollbar]: The sprite to use for the scroll bar, see uiz_drawscrollbar_ for more information.<br>
-scrollbarbacktextmode[uiz_texturemode_fill]: How to draw the background. You can choose from uiz_texturemode_fill, texturemode_tile and texturemode_tilefit. See uiz_drawscrollbar_ for more information.<br>
-scrollspeed[1]: How many grid entries to scroll every time you scroll the scroll wheel or press the scrollbar buttons.<br>
-enablescroll[true]: Whether to allow the scrollbar to be enabled.<br>

-normalcolor[c_white]: The color of a cell when the mouse isn't interacting with it.<br>
-selectiononcolor[c_ltgray]: The color of a cell which has the mouse over it.<br>
-selectionincolor[c_gray]: The color of a cell which has the mouse clicked.<br>
-selectionmode[2]: What should be selected when the mouse hovers over the object.<br> You can choose for the following modes:<br>
&#09;-0: Nothing will be selected.<br>
&#09;-1: A single cell will be selected.<br>
&#09;-2: A single row will be selected.<br>
&#09;-3: A single column will be selected.<br>
-keepselected[false]: Whether to keep the selection from selectionmode selected. The clickedx/y variables will still work if this is disabled.<br>
<i>This object has a background, and all it's associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Functions
</b><br>
-uiz_gridlist_setgrid(instanceid,columnlist[-1],maingrid[-1])<br>
-uiz_gridlist_autodestroy_datastructures(instanceid,enabled[true])<br>
-uiz_gridlist_setbarsize(instanceid,barsize[20],barsizetype[px],minbarwidth[20],minbarwidthtype[px])<br>
-uiz_gridlist_settextsettings(instanceid,margin[3],color[c_black],font[-1])<br>
-uiz_gridlist_setmargin(instanceid,listheightmargin[2])<br>
-uiz_gridlist_setdivider(instanceid,enable mouse[true], draw[true],color[c_black])<br>
-uiz_gridlist_setcolors(instanceid,lines[c_ltgray],cell normal[c_white],cell over[c_ltgray],cell click[c_gray])<br>
-uiz_gridlist_selectionmode(instanceid,selectionmode[2],keepselection[false])<br>
-uiz_gridlist_enablescrollbar(instanceid,enabled[true])<br>
-uiz_gridlist_setscrollbar(instanceid,scrollbarwidth[16],scrollbarsprite[spr_uiZ_scrollbar],scrollbarbacktexmode[uiz_texturemode_fill],scrollspeed[1])<br>
</p>
<p><b>Readable variables
</b><br>
-selectedx: The column of the selected cell, starting from 0. Has a value of -1 at the beginning, when nothing is selected<br>
-selectedy: The row of the selected cell, starting from 0. Has a value of -1 at the beginning, when nothing is selected<br>
-clickedx: The column of the last clicked cell, starting from 0. Has a value of -1 at the beginning, when nothing is selected<br>
-clickedy: The row of the last clicked cell, starting from 0. Has a value of -1 at the beginning, when nothing is selected<br>
-kmouseover: Info about the mouse.<br>
</p>
<p><b>Example & Visuals
</b><br>
Here is some example code:<br>
[CODE]<br>
list=uiz_c(obj_uiZ_gridlist)
list.posinframex=uiz_fill
list.posinframey=uiz_fill
list.mainlist=ds_list_create()
ds_list_add(list.mainlist,"HELLOW!!","something else","other information")
list.listlist=ds_list_create()
ds_list_add(list.listlist,ds_list_create(),ds_list_create(),ds_list_create())
ds_list_add(list.listlist[| 0],"opetion1","2","3","4")
ds_list_add(list.listlist[| 1],"unoopetion1","dos","tres","amievenspellingthisright?")
ds_list_add(list.listlist[| 2],"1 panty","2 panties","3 panties","4 panties")
uiz_fixgeneralpos(list)
[/CODE]<br>
<img src="objects/gridlist.png">
</p>


