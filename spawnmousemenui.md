
<p><b>uiz_spawnMouseMenu(ds_list,destroylist,[optional actionlist],[optional openinganimation xfunction,openinganimation yfunction, openinganimation alphafunction, openingtime])
</b><br>
Spawns in a obj_uiZ_mousemenu object and destroys any that already exist.<br>
If have argument 3 or higher filled in you will NEED to fill everything up until argument6 (openingtime).<br>
Some optional arguments of this object look like those of the <a href="setopeninganimation.md">uiz_animation_setOpeningAnimation</a> function.<br>
0-ds_list: A ds list containing all items that should be inside the menu.<br>
1-destroylist: Boolean value whether the given ds list(s) should be automatically destroyed when the mousemenu get destroyed.<br>
2-actionlist: A ds list containing scripts that should be executed when pressing an item on the menu. Leave this at -1 or empty if you don't want this.<br>
3-xfunction: The function for the width and x of the animation when the mousemenu is created.<br>
4-yfunction: The function for the height and y of the animation when the mousemenu is created.<br>
5-alphafunction: The function for the alpha of the animation when the mousemenu is created.<br>
6-openingtime: The time in seconds these above functions take to be executed.<br>
</p>
<p><b>Visuals
</b><br>
Here is some example code:<br><br>
var a=ds_list_create();<br>
ds_list_add(a,"hi","how","are","you?")<br>
uiz_spawnMouseMenu(a,true)<br>
<br><br><br>
<img src="objects/mousemenu.png">
</p>
</BODY>
</HTML>
