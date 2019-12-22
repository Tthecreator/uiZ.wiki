

<p><b>obj_uiZ_menubutton
</b><br>
A button showing the user a mousemenu when pressed.<br>
This requires a ds_list to be used, which cannot be set trough the designer and MUST be set trough code using the variable dslist.<br>
Can draw some optional text
</p>
<p><b>Settings
</b><br>
-dslist[-1]: Which ds list to use for the menu (each item in this ds_list will be one item inside inside the menu) can contain both strings and reals.<br>
-actionlist[-1]: A ds list that holds references to scripts that will be executed when the corresponding item in the menu has been clicked.<br>
-enabledlist[-1]:A list which should contain booleans which specify if an item in the list is either enabled or disabled.<br>
-textcolor[c_black]: The color text should have.<br>
-font[-1]: The font to use, a value of -1 means font will be ignored.<br>
-text[""]: What text to draw. Leave this empty if you don't want text.<br>
-menutemplate[-1]: Give a script which can act to change the style of the mousemenu if you desire this. One argument will be passed which is the instance id of the menuobject. Leave at -1 for no script and the default look of the mousemenu.<br>
<br><br>
<i>This object has a background, and all it's associated variables about which you can learn more <a href="backgrounds.htm">here</a><br>
These default values are used in this object:</i>
texturescript=uiz_back_sprite<br>
texturescript_over=-1<br>
texturescript_in=-1<br>
texturescript_out=-1<br>
<br>
sprite_normal=spr_uiZ_menudots<br>
color_normal=c_white<br>
margin_normal=0<br>
sprite_texturemode=uiz_texturemode_fill<br>
border_texturemode=-1<br>
<br>
sprite_over=-1<br>
color_over=c_ltgray<br>
margin_over=-1<br>

sprite_in=-1<br>
color_in=c_gray<br>
margin_in=-1<br>

sprite_out=-1<br>
color_out=c_dkgray<br>
margin_out=-1<br>
</p>
<p><b>Functions
</b><br>
-uiz_mousebutton_setlist(instanceid,list[-1],actionlist[-1],enabledlist[-1])<br>
-uiz_mousebutton_settext(instanceid,text)<br>
-uiz_mousebutton_settextsettings(instanceid,color,font)<br>
-uiz_mousebutton_setmenutemplate(instanceid,menutemplate[-1])<br>
</p>
<p><b>Readable variables
</b><br>
-meunuis: Whether the item selection menu is showing right now.<br>
-update: Whenever the user has clicked the button to open the menu.<br>
-updated: Whenever the user has clicked an item in the menu.<br>
-selected: The ds list position of the item that has been clicked in the menu.<br>
</p>
<p><b>Visuals
</b><br><br>
<img src="objects/menubutton.png">
</p>
</BODY>
</HTML>




</BODY>
</HTML>
