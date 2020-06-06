
# obj_uiZ_mousemenu

A simple and quick popup menu. This can be used for example as a right-click menu.

The menu requires you to make a ds_list containing all the items. The size of your ds list will determine the number of items that will appear in the menu.
Every item in the menu can be enabled/disabled, for this you need to specify an enabledlist.
If an item is disabled the text color will be changed to the property textcolordisabled.
The background of the items with the "_out" suffixes will be used when an item is disabled.
If destroylist is set to false, it is your responsibility to manage the ds list, don't forget to destory your lists after the mousemenu has been destroyed or after your game/room ends. (as long as destroylist is set to false, which it is by default)

You can use the uiz_spawnmousemenu(ds list) script to easily spawn this object at the given position. The script will then automatically size and fix everything for you.

This object will try to place itself in the foreground of every other object.
You are not supposed to give this object a parent.

## Settings

* **itemalpha[1]:** The alpha each box in the menu should have.
* **margin[3]:** The distance between two menu entries.
* **textmargin[1]:** The distance between the left side of an item background and the beginning of the text.
* **uselist[-1]:** Which ds list to use for the menu.
* **actionlist[-1]:** A ds list containing scripts that should be executed when pressing an item on the menu. Leave this at -1 if you don't want this.
* **enabledlist[-1]:** A list which should contain booleans which specify if an item in the list is either enabled or disabled.
* **destroylist[false]:** Whether to automatically destroy the given ds and action list when destroying this object.
* **font[-1]:** the font to use, a value of -1 means font will be ignored.
* **textcolor[c_black]:** The color of the text.
* **textcolordisabled[c_ltgray]:** The color of the text when an item is disabled.

<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.md">here</a></i>

## Functions

* **uiz_spawnmousemenu(ds_list,destroylist,[optional actionlist],[optional openinganimation xfunction,openinganimation yfunction, openinganimation alphafunction, openingtime]):** Spawns in a obj_uiZ_mousemenu object and destroys any that already exist. If have argument 3 or higher filled in you will NEED to fill everything up until argument6 (openingtime). Some optional arguments of this object look like those of the [uiz_setopeninganimation](setopeninganimation) function.
  * **ds_list:** A ds list containing all items that should be inside the menu.
  * **destroylist:** Boolean value whether the given ds list(s) should be automatically destroyed when the mousemenu get destroyed.
  * **actionlist:** A ds list containing scripts that should be executed when pressing an item on the menu. Leave this at -1 or empty if you don't want this.
  * **xfunction:** The function for the width and x of the animation when the mousemenu is created.
  * **yfunction:** The function for the height and y of the animation when the mousemenu is created.
  * **alphafunction:** The function for the alpha of the animation when the mousemenu is created.
  * **openingtime:** The time in seconds these above functions take to be executed.
* **uiz_mousemenu_setListenerScript(instanceid, listen id, listener_script):** a listener script is a script that will be called after the user has selection an item in the mouse menu and before the menu is destroyed. The listener_script should take 2 arguments in order: (menu id, listen id)
  * **instanceid:** the instance id of the mousemenu you want to modify
  * **listen id:** Any data id you may need in your logic to identify this (type of) mousemenu. You could for instance point this to a controller object or a data structure.
  * **listener_script:** A reference to a game maker script to be executed when the user has selected an item.
* **uiz_mousemenu_setItemAlpha(instanceid,itemalpha[1]):**
  * **instanceid:** the instance id of the mousemenu you want to modify
  * **itemalpha:** The alpha each box in the menu should have.
* **uiz_mousemenu_setMargins(instanceid, margin[3], textmargin[1]):**
  * **instanceid:** the instance id of the mousemenu you want to modify
  * **margin:** The distance between two menu entries.
  * **textmargin:** The distance between the left side of an item background and the beginning of the text.
* **uiz_mousemenu_setLists(instanceid, uselist[-1], actionlist[-1], enabledlist[-1], destroylist[false]):**
  * **instanceid:** the instance id of the mousemenu you want to modify
  * **uselist[-1]:** Which ds list to use for the menu.
  * **actionlist[-1]:** A ds list containing scripts that should be executed when pressing an item on the menu. Leave this at -1 if you don't want this.
  * **enabledlist[-1]:** A list which should contain booleans which specify if an item in the list is either enabled or disabled.
  * **destroylist[false]:** Whether to automatically destroy the given ds and action list when destroying this object.
* **uiz_mousemenu_setTextSettings(instanceid, font[-1], textcolor[c_black], textcolordisabled[c_ltgray]):**
  * **font[-1]:** the font to use, a value of -1 means font will be ignored.
  * **textcolor[c_black]:** The color of the text.
  * **textcolordisabled[c_ltgray]:** The color of the text when an item is disabled.

## Backgrounds

This object has multiple backgrounds. One general background for the entire menu which uses the normal background variables.
Besides that background, every single item has its own background. All of these backgrounds use values with an item_ prefix.
The default values for the backgrounds are here:

```javascript
texturescript = texturescript
sprite_normal = sprite_normal
color_normal = color_normal
margin_normal = margin_normal
sprite_texturemode = sprite_texturemode
border_texturemode = border_texturemode

sprite_over = sprite_over
color_over = color_over
margin_over = margin_over

sprite_in = sprite_in
color_in = color_in
margin_in = margin_in

sprite_out = sprite_out
color_out = color_out
margin_out = margin_out


item_texturescript = item_texturescript
item_sprite_normal = item_sprite_normal
item_color_normal = item_color_normal
item_margin_normal = item_margin_normal
item_sprite_texturemode = item_sprite_texturemode
item_border_texturemode = item_border_texturemode

item_sprite_over = item_sprite_over
item_color_over = item_color_over
item_margin_over = item_margin_over

item_sprite_in = item_sprite_in
item_color_in = item_color_in
item_margin_in = item_margin_in

item_sprite_out = item_sprite_out
item_color_out = item_color_out
item_margin_out = item_margin_out
```

## Readable variables

* **selected:** Only returns something when updated=true. Returns the item selected with 0 being the first item and -1 being no item.
* **updated:** Whenever a menu item has been pressed. Only true for one step, the object is destroyed after.

<p><b>Visuals
</b>
Here is some example code:
var a = ds_list_create();
ds_list_add(a,"hi","how","are","you?")
uiz_spawnmousemenu(a,true)

<img src="objects/mousemenu.png">
</p>

</BODY>
</HTML>
