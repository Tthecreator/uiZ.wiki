
<p><b>obj_uiZ_function
</b><br>
A horizontal function bar as seen in the uiz designer.<br>
Has some framework for tabs, but doesn't have a tabs function build in.<br>
This object requires some extra scripts to be setup properly
</p>
<p><b>Settings
</b><br>
-marginy[10]: how many pixels there should be between the items and the edge of the bar in the y direction.<br>
-marginx[10]: how many pixels there should be between the items and the edge of the bar in the x direction.<br>
-ratio[0.75]: a ratio of how wide the items should be compared to the height.<br>
-currenttab[0]: What tab you are on. If not sure how tabs work, leave at 0.<br>
-backcolor[c_white]: The color of the background, behind the items.<br>
-backalpha[1]: Alpha value for the background which will be multiplied by the general alpha value. (see built in object-variables)<br>
-graphtype:[uiz_exponential_out]:What animation the scrolling should have when you scroll the bar(only aviable when there are more items on the bar that fit on the screen.).<br>
-countspeed[0.1]: How long the animation should take in seconds.<br>
-coloringfactor[0.3]: How much colors should change when you mouse over an item.<br>
</p>
<p><b>Readable variables
</b><br>
-onitem: What item the mouse is over. -1 for no item. Even works when no items are present.<br>
</p>
<p><b>Functions:
</b><br>
-<a href="functionbar_additem.htm">uiz_functionbar_additem(functionbarid,text,sprite,clickedscript,menuscript,color,group,tab,enabled)</a><br>
-uiz_functionbar_setitem(functionbarid,itemid,text,sprite,clickedscript,menuscript,color,group,tab,enabled)<br>
-<a href="functionbar_setcolor_fortext.htm">uiz_functionbar_setcolor_fortext(barid,name,color)<br>
-<a href="functionbar_setenabled_fortext.htm">uiz_functionbar_setenabled_fortext(barid,name,bool enabled)<br>
-<a href="functionbar_setmenu_fortext.htm">uiz_functionbar_setmenu_fortext(barid,name,script)<br>
-<a href="functionbar_setclicked_fortext.htm">uiz_functionbar_setclicked_fortext(barid,name,script)<br>
-<a href="functionbar_setsprite_fortext.htm">uiz_functionbar_setsprite_fortext(barid,name,sprite)<br>
-<a href="functionbar_settext_fortext.htm">uiz_functionbar_settext_fortext(barid,name,string text)<br></a>
-uiz_functionbar_setmargins(x[10],y[10])<br>
-uiz_functionbar_setratio(ratio[0.75])<br>
-uiz_functionbar_settab(tab id[0])<br>
-uiz_functionbar_settings(backcolor[c_white],backalpha[1])<br>
-uiz_functionbar_setanimation(graphtype[uiz_exponential_out],countspeed[0.1],coloringfactor[0.3])<br>

</p>


<p><b>Visuals
</b><br>
Here is some example code:<br><br><br>
o=uiz_c(obj_uiZ_functionbar)<br>
o.posinframex=uiz_fill<br>
o.posinframey=px<br>
o.posvaly=100<br>
o.posvalh=100<br>
o.posvalhtype=px<br>
uiz_functionbar_additem(o,"test",spr_uiZ_gear,0,0,c_red)<br>
uiz_functionbar_additem(o,"test",spr_uiZ_save,0,0,c_blue)<br>
uiz_functionbar_additem(o,"test",spr_uiZ_folder,0,0,c_yellow)<br>
uiz_fixgeneralpos(o)<br>
<br><br><br>

<img src="objects/functionbar.png">
</p>


