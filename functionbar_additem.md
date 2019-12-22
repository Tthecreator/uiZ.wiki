
<p><b>uiz_functionbar_additem(functionbarid,text,sprite,clickedscript,menuscript,color,group,tab,enabled)
</b><br>
This function can be used on the object "obj_uiZ_functionbar". You'll need to create one of these objects and get the instance id before using this function.<br>
0-functionbarid: The instance id of a function bar object.<br>
1-text: The text on the top of the item.<br>
2-sprite: the sprite that the function bar should have. The sprite doesn't have to be a specific size, but something square will give the best results.<br>
3-clickedscript: this should be a script you created, whenever you click on the item, this script will be executed. Set to 0 for no script.<br>
4-menuscript: this should be a script you created, whenever you click on the little arrow below the item, this script will be executed. Set to 0 for no script.<br>
5-color: this will set the tone/color of the item buttons. The color to what the item changes when the mouse goes over it is automatically generated.<br>
6-group: you can leave this empty. This will group items into segment within one tab. CURRENTLY HAS NO IMPLEMENTATION<br>
7-tab: you can leave this empty. This will put items in tabs, you will need to make a tabbar yourself, if unsure set to 0, or leave argument empty.<br>
8-enabled: you can leave this empty. This will enable, disable, or gray out an item. 0=disabled, 1=grayed out, 2=enabled.<br>
</p>
p><b>Visuals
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


