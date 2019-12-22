
<p><b>obj_uiZ_dropdown
</b><br>
A dropdown menu giving the user some input choice.
It has a little dropdown arrow on the side which is being drawn using primitives.
This requires a ds_list to be used, which cannot be set trough the designer and MUST be set trough code using the variables uselist and masklist.
</p>
<p><b>Settings
</b><br>
-buttoncolor[c_white]: The color the button should be.<br>
-buttononcolor[c_gray]: The color the button should have when the mouse hovers over it.<br>
-buttonincolor[c_black]: The color the button should have when the mouse clicks it.<br>
-buttontrianglecolor[c_black]: The color the triangle inside the button should be.<br>
-buttontriangleoncolor[c_dkgray]: The color the triangle inside the button should be when the mouse hovers over it.<br>
-buttontriangleincolor[c_white]: The color the triangle inside the button should be when the mouse clicks it.<br>
-buttonmargin[1]: The space between the button inside the dropdown box and the edge of the entire box.<br>
-trianglemargin[1]: The space between the triangle inside the button and the edge of the entire button itself.<br>
-uselist[-1]: Which ds list to use for the menu (each item in this ds_list will be one item inside inside the dropdown box) can contain both strings and reals.<br>
-masklist[-1]: If you have items inside your uselist that you want to use inside your code, but want your user to see something different inside the list, you can create an optional masklist which should the same size as your uselist.<br>
-textcolor[c_black]: The color text should have.<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-containtext[true]: Whether to run some code making sure that text isn't displayed outside the object.<br><br>
<b>There are also some variables to control the mouse menu: (see obj_uiZ_mousemenu for more info)</b><br>
-mousebackcolor[c_blue]: The background color of the mouse menu.<br>
-mousebackalpha[0.5]: The alpha of the background of the mouse menu.<br>
-mouseitemcolor[c_white]: The main color each box in the menu has.<br>
-mouseitemoncolor[c_ltgray]: The main color a box in the menu has when the mouse hovers over it.<br>
-mouseitemincolor[c_ltgray]: The main color a box in the menu has when the mouse clicks it.<br>
-mouseitemalpha[1]: The alpha each box in the menu should have.<br>
-mousemargin[3]: The distance between two menu entries.<br>
-mousefont[-1]: the font to use inside the mouse menu, a value of -1 means font will be ignored.<br>
-mousetextcolor[c_black]: The color of the text inside the mouse menu.<br>
<br><br>
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
</p>
<p><b>Readable variables
</b><br>
-maskvalue: A variable holding the current value of what the user can see inside the dropdownbox.<br>
-value: A variable holding the current value of the selected value inside the uselist. This is always a string.<br>
-menuis: Whether the item selection menu is showing right now.<br>
-updated: Whenever the user has entered a new value inside the box, this will be true.<br>
-select: The item number the mouse is currently over.<br>
-selected: The item number currently selected.<br>
</p>
<p><b>Functions
</b><br>
-uiz_dropdown_setbuttoncolor(instanceid,color[c_white],mouseon color[c_gray],mousein color[c_black])<br>
-uiz_dropdown_setbuttontrianglecolor(instanceid,color[c_black],mouseon color[c_dkgray],mousein color[c_white])<br>
-uiz_dropdown_setmargins(instanceid,buttonmargin[1],trianglemargin[1])<br>
-uiz_dropdown_setlist(instanceid,uselist[-1],masklist[-1])<br>
-uiz_dropdown_settextsettings(instanceid,color[c_black],font[-1],containtext[true])<br>
-uiz_dropdown_setmenusettings(instanceid,mousebackcolor[c_blue],mousebackalpha[0.5],mouseitemcolor[c_white],mouseitemoncolor[c_ltgray],mouseitemincolor[c_ltgray],mouseitemalpha[1],mousemargin[3],mousefont[-1],mousetextcolor[c_black])<br>
-uiz_dropdown_setvalue(instanceid,value)<br>
-uiz_dropdown_setvalue(instanceid,list pos)<br>
-value=uiz_dropdown_getuselistvalue(instanceid)<br>
-maskvalue=uiz_dropdown_getmasklistvalue(instanceid)<br>
-selected=uiz_dropdown_getselected(instanceid)<br>
-uiz_dropdown_showsmenu(instanceid)<br>
</p>
<p><b>Visuals
</b><br><br>
<img src="objects/dropdown.png">
</p>



