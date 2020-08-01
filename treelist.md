
# obj_uiZ_treelist

This is an object that can be used to display some sort of tree structure. The user can navigate this structure using a +/- box to collapse or extend certain "branches" of the tree.
The object structure can be read from and xml file or string. To see this in action, please look at the example section. Unfortunately, all of the xml functions in uiZ aren't documented very well (yet). To get a list of xml functions, go to scripts > uiz > uiz > xml parser in a game maker project which has uiz imported.

## Property Variables

* **margin[1]:** The margins used in multiple places.
* **boxcolor[c_black]:** The color of the extend/collapse buttons of folders.
* **boxoncolor[c_gray]:** The color of the extend/collapse buttons of folders when the mouse hovers over it.
* **boxincolor[c_ltgray]:** The color of the extend/collapse buttons of folders when the mouse clicks it.
* **boxsprite[spr_uiZ_plusminbox]:** The sprite to use for the folders. Image 0 should be an extend button and image 1 a collapse button.
* **font[-1]:** the [**font**](font) to use, a value of -1 means font will be ignored (any random font will be used).
* **textcolor[c_black]:** The color of text.
* **textoncolor[c_blue]:** The color of text when the mouse hovers over it.
* **textselcolor[c_white]:** The color of text when an item is selected.
* **backcolor[c_white]:** The background color of an item.
* **backoncolor[c_black]:** The background color of an item when the mouse hovers over it.
* **backselcolor[c_black]:** The background color of an item when it's selected (e.g. the mouse clicks on it).
* **backdragcolor[$ffd1ab]:** The background color of an item when it's being dragged.
* **backalpha[0]:** The background alpha of an item when the mouse hovers over it.
* **backonalpha[0.5]:** The background alpha of an item when the mouse is hovering over it.
* **backselalpha[1]:** The background alpha of an item when it's selected (e.g. the mouse clicks on it).
* **backdragalpha[0.5]:** The background alpha of an item when it's being dragged.
* **updateXML[true]:** Whether to automatically update the given xml file when any changes to the tree list are made. If set to false, your xml file is unchanged. Use xml functions like uiz_xml_toString or uiz_xml_savefile to handle the updated XML file.
* **updateXMLBoxState[true]:** Whether to also automatically update extended/collapsed state changes in the xml file. This refers to the user clicking the + or - box next to an entry. This parameter only has effect when updateXML is also set to true.
* **hierarchyLines[true]:** Whether to show lines to indicate structure, or just indents. In the example below, the hierarchy lines are enabled. Hierarchy lines start off relatively thick (at hierarchyLineMaxWidth), and get thinner (by hierarchyLineDecreaseWidth) the deeper the hierarchy goes, until a minimum thickness is reached (hierarchyLineMinWidth).
* **hierarchyLineMaxWidth[5]:** The maximum thickness of the hierarchy lines, used for items close to the root of the tree structure.
* **hierarchyLineMinWidth[1]:** The minimum thickness of the hierarchy lines, used for items far away from the root of the tree structure.
* **hierarchyLineDecreaseWidth[1]:** By how much the width of the hierarchy lines should decrease for each level of depth in the tree structure.
* **hierarchyLineColor[c_black]:** What color the hierarchy lines should have.
* **scrollbarwidth[16]:** The width of the scrollbar. (Only appears when items don't fit on screen)
* **scrollbarwidthtype[px]:** The type of width of the scrollbar. (Only appears when items don't fit on screen)
* **scrollbarsprite[spr_uiZ_scrollbar]:** The sprite to use for the scroll bar, see uiz_drawscrollbar_ for more information.
* **scrollbarbacktextmode[uiz_texturemode_fill]:** How to draw the background. You can choose from uiz_texturemode_fill, texturemode_tile and texturemode_tilefit. See uiz_drawscrollbar_ for more information.
* **scrollbarcolor[c_white]:** The color blend of the scrollbar.
* **onDragScript[uiz_treelist_dragScript_move]:** What script to call when the user drags a tree item over an other tree item. The arguments given to this script are:
  * **argument0:** id of the tree list calling the script
  * **argument1:** the handle/id of the item being dragged
  * **argument2:** destinationItem, the handle/id of the item the mouse is currently over
  * **argument3:** a float between 0 and 1 of how far the mouse is currently over the destinationItem.

## Readable variables

* **usexml[0]:** The reference to the xml file used by this treelist.
* **update:** When an item is selected.
* **scroll:** Scroll value, see <a href="scrollbar.md">obj_uiZ_scrollbar</a> for information on how to read this variable.

## XML customizability

The following attributes can be added to tags:

* **name:** A string to give a custom name do display. The tag name will be used by default. This is useful if your name should contain spaces or xml syntax characters.
* **sprite:** If you want to add a little icon you can do that.
* **image:** The image number for the sprite.
* **enabled:** Whether you want to show this tag on the list. (Only applies for this item not the ones below it in the xml-structure).
* **boxState:** Whether this item is collapsed, extended or doesn't how an +/- icon at all. There are three states:
  * **0 (default):** (equal to uiz_treelist_boxState_noBox), for no +/- box.
  * **1:** (equal to uiz_treelist_boxState_collapsed), for a box with a - on it. All children of this node **aren't** visible.
  * **2:** (equal to uiz_treelist_boxState_extended), for a box with a + on it. All children of this node **are** visible.

## Functions

* **uiz_treelist_setxml(instanceid,xml handle[0]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **usexml[0]:** The reference to the xml file used by this treelist. Use a function like uiz_xml_loadstring or uiz_xml_loadfile to get a reference. See the example below to understand how to do this.
* **uiz_treelist_setmargin(instanceid, margin):**
  * **instanceid:** the instance id of the instance you want to modify
  * **margin[1]:** The margins used in multiple places.
* **uiz_treelist_setboxsettings(instanceid, sprite, normal color, mouse over color, mouse click color):**
  * **instanceid:** the instance id of the instance you want to modify
  * **sprite[spr_uiZ_plusminbox]:** The sprite to use for the folders. Image 0 should be an extend button and image 1 a collapse button.
  * **normal color[c_black]:** The color of the extend/collapse buttons of folders.
  * **mouse over color[c_gray]:** The color of the extend/collapse buttons of folders when the mouse hovers over it.
  * **mouse click color[c_ltgray]:** The color of the extend/collapse buttons of folders when the mouse clicks it.
* **uiz_treelist_settextsettings(instanceid,normal color, mouse over color, mouse click color, font):**
  * **instanceid:** the instance id of the instance you want to modify
  * **normal color[c_black]:** The color of text.
  * **mouse over color[c_blue]:** The color of text when the mouse hovers over it.
  * **mouse click color[c_white]:** The color of text when an item is selected.
  * **font[-1]:** the [**font**](font) to use, a value of -1 means font will be ignored (any random font will be used).
* **uiz_treelist_setbackgroundsettings(instanceid, normal color, mouse over color, mouse click color, mouse drag color, normal alpha, mouse over alpha, mouse in alpha, mouse drag alpha):**
  * **instanceid:** the instance id of the instance you want to modify
  * **normal color[c_white]:** The background color of an item.
  * **mouse over color[c_black]:** The background color of an item when the mouse hovers over it.
  * **mouse click color[c_black]:** The background color of an item when it's selected.
  * **mouse drag color[$ffd1ab]:** The background color of an item when it's being dragged.
  * **alpha[0]:** The background alpha of an item when the mouse hovers over it.
  * **mouse over alpha[0.5]:** The background alpha of an item when the mouse is hovering over it.
* **mouse in alpha[1]:** The background alpha of an item when it's selected (e.g. the mouse clicks on it).
* **mouse drag alpha[0.5]:** The background alpha of an item when it's being dragged.
* **uiz_treelist_setXMLSettings(instanceid,updateXML,updateXMLBoxState):**
  * **instanceid:** the instance id of the instance you want to modify
  * **updateXML[true]:** Whether to automatically update the given xml file when any changes to the tree list are made. If set to false, your xml file is unchanged. Use xml functions like uiz_xml_toString or uiz_xml_savefile to handle the updated XML file.
  * **updateXMLBoxState[true]:** Whether to also automatically update extended/collapsed state changes in the xml file. This refers to the user clicking the + or - box next to an entry. This parameter only has effect when updateXML is also set to true.
* **uiz_treelist_setHierarchyLinesSettings(instanceid, hierarchyLines, hierarchyLineMaxWidth, hierarchyLineMinWidth, hierarchyLineDecreaseWidth, hierarchyLineColor):**
  * **hierarchyLines[true]:** Whether to show lines to indicate structure, or just indents. In the example below, the hierarchy lines are enabled. Hierarchy lines start off relatively thick (at hierarchyLineMaxWidth), and get thinner (by hierarchyLineDecreaseWidth) the deeper the hierarchy goes, until a minimum thickness is reached (hierarchyLineMinWidth).
  * **hierarchyLineMaxWidth[5]:** The maximum thickness of the hierarchy lines, used for items close to the root of the tree structure.
  * **hierarchyLineMinWidth[1]:** The minimum thickness of the hierarchy lines, used for items far away from the root of the tree structure.
  * **hierarchyLineDecreaseWidth[1]:** By how much the width of the hierarchy lines should decrease for each level of depth in the tree structure.
  * **hierarchyLineColor[c_black]:** What color the hierarchy lines should have.
* **uiz_treelist_setscrollbarsettings(instanceid, width, widthtype, sprite,texturemode, color):**
  * **instanceid:** the instance id of the instance you want to modify
  * **width[16]:** The width of the scrollbar. (Only appears when items don't fit on screen)
  * **widthtype[px]:** The type of width of the scrollbar. (Only appears when items don't fit on screen)
  * **sprite[spr_uiZ_scrollbar]:** The sprite to use for the scroll bar, see uiz_drawscrollbar_ for more information.
  * **texturemode[uiz_texturemode_fill]:** How to draw the background. You can choose from uiz_texturemode_fill, texturemode_tile and texturemode_tilefit. See uiz_drawscrollbar_ for more information.
  * **color[c_white]:** The color blend of the scrollbar.
* **uiz_treelist_onDrag(instanceid, dragScript):** Set what has to happen when the user drags a tree item over another tree item.
  * **instanceid:** the instance id of the instance you want to modify
  * **onDragScript[uiz_treelist_dragScript_move]:** What script to call when the user drags a tree item over another tree item. The arguments given to this script are:
    * **argument0:** id of the tree list calling the script
    * **argument1:** the handle/id of the item being dragged
    * **argument2:** destinationItem, the handle/id of the item the mouse is currently over
    * **argument3:** a float between 0 and 1 of how far the mouse is currently over the destinationItem.

## Example

``` javascript
uiz_xml_init()
//create xml
folders=uiz_xml_loadstring('
<C name="C:\">
<some_folder>
 <workfolder/>
</some_folder>
<video'+"'"+'s>
 <fun/>
 <random/>
</video'+"'"+'s>
<system_files>
 <important/>
 <viruses/>
</system_files>
<what_you_looking_at>
 <nothing/>
 <you/>
</what_you_looking_at>
<homework>
 <tentacle/>
</homework>
</C>
')
folderview=uiz_c(obj_uiZ_treelist);
uiz_setparent(folderview,win);
folderview.posinframey=uiz_fill;
folderview.posinframex=uiz_fill;
uiz_treelist_setxml(folderview,folders);//set and load the xml
uiz_fixgeneralpos(folderview)
```

Also to prevent memory leaks you need to put this code at the end of the object, room or game:

```javascript
uiz_xml_unloadfile(folders)
```

## Visuals

Given the code in the section above, this result is achieved:

<img src="objects/treelist.gif"/>
