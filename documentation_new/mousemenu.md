
<p><b>obj_uiZ_mousemenu
</b><br>
A simple and quick menu that you can add to things when for example you press right mouse button on them.<br>
Requires you to make a ds_list containing all the items. The size of your ds list will determine the number of items that will appear in the menu.<br>
You can easily use the uiz_spawnmousemenu(ds list) script to easily spawn this object, at the right position and it will automatically fix everything for you<br>
This object will try to place itself in the foreground of every other object.<br>
You are not supposed to give this object a parent.<br>
Every item in the menu can be enabled/disabled, for this you need to specify an enabledlist.<br>
If an item is disabled the text color will be changed to the specified on in textcolordisabled.<br>
Also the background of the items with the "_out" suffixes will be used when an item is disabled.<br>
It is your responsibility to manage the ds list, DONT FORGET TO DESTROY THE DS_LIST after the mousemenu has been destroyed, or after your game/room ends, if destroylist is not true.<br>
</p>
<p><b>Settings
</b><br>
-backcolor[c_blue]: The background color of the mouse menu.<br>
-backalpha[0.5]: The alpha of the background of the mouse menu.<br>
-itemcolor[c_white]: The main color each box in the menu has.<br>
-itemoncolor[c_ltgray]: The main color a box in the menu has when the mouse hovers over it.<br>
-itemincolor[c_ltgray]: The main color a box in the menu has when the mouse clicks it.<br>
-itemalpha[1]: The alpha each box in the menu should have.<br>
-margin[3]: The distance between two menu entries.<br>
-textmargin[1]: The distance between the left side of an item background and the beginning of the text.<br>
-uselist[-1]: Which ds list to use for the menu.<br>
-actionlist[-1]: A ds list containing scripts that should be executed when pressing an item on the menu. Leave this at -1 if you don't want this.<br>
-enabledlist[-1]: A list which should contain booleans which specify if an item in the list is either enabled or disabled.<br>
-destroylist[false]: Whether to automatically destroy the given ds and action list when destroying this object.<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-textcolor[c_black]: The color of the text.<br>
-textcolordisabled[c_ltgray]: The color of the text when an item is disabled.<br>
<br><br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Backgrounds
</b><br>
This object has multiple backgrounds. One general background for the entire menu which uses the normal background variables.<br>
Besides that background, every single item has its own background. All of these backgrounds use values with an item_ prefix.<br>
The default values for the backgrounds are here:<br><br>
texturescript=uiz_back_circlestitch<br>
sprite_normal=spr_uiZ_border1<br>
color_normal=c_white<br>
margin_normal=5<br>
sprite_texturemode=uiz_texturemode_fill<br>
border_texturemode=-1<br>
<br>
sprite_over=spr_uiZ_border1_over<br>
color_over=-1<br>
margin_over=-1<br>
<br>
sprite_in=spr_uiZ_border1_in<br>
color_in=-1<br>
margin_in=-1<br>
<br>
sprite_out=spr_uiZ_border1_in<br>
color_out=-1<br>
margin_out=-1<br>
<br>
<br>
item_texturescript=uiz_back_circlestitch_horizontal<br>
item_sprite_normal=spr_uiZ_border0<br>
item_color_normal=c_white<br>
item_margin_normal=5<br>
item_sprite_texturemode=uiz_texturemode_fill<br>
item_border_texturemode=-1<br>
<br>
item_sprite_over=-1<br>
item_color_over=c_ltgray<br>
item_margin_over=-1<br>
<br>
item_sprite_in=-1<br>
item_color_in=c_gray<br>
item_margin_in=-1<br>
<br>
item_sprite_out=-1<br>
item_color_out=c_dkgray<br>
item_margin_out=-1<br>
</p>
<p><b>Readable variables
</b><br>
-selected: Only returns something when updated=true. Returns the item selected with 0 being the first item and -1 being no item.<br>
-updated: Whenever a menu item has been pressed. Only true for one step, the object is destroyed after.<br>
</p>
<p><b>Visuals
</b><br>
Here is some example code:<br><br>
var a=ds_list_create();<br>
ds_list_add(a,"hi","how","are","you?")<br>
uiz_spawnmousemenu(a,true)<br>
<br><br><br>
<img src="objects/mousemenu.png">
</p>

</BODY>
</HTML>
