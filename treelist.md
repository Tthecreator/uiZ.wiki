
# obj_uiZ_treelist

This is an object that can be used to display some sort of tree structure. The user can navigate this structure using a +/- box to collapse or extend certain "branches" of the tree.
The object structure can be read from and xml file or string. To see this in action, please look at the example section. Unfortunately, all of the xml functions in uiZ aren't documented very well (yet). To get a list of xml functions, go to scripts > uiz > uiz > xml parser in a game maker project which has uiz imported.

It needs an special type of memory list structure that can be created using the uiz_xml_ scripts.
Because of this, a structure can be easily loaded using something like this:<br>


## Property Variables

* **usexml[0]:** The reference to the xml file.
* **xmargin[3]:** The margins used in multiple places.
* **ymargin[1]:** The margins used in multiple places.
* **margin[1]:** The margins used in multiple places.
* **foldermargin[15]:** How far the tree has to be shifted to the right when an folder has been opened.
* **boxcolor[c_black]:** The color of the extend/collapse buttons of folders.
* **boxoncolor[c_gray]:** The color of the extend/collapse buttons of folders when the mouse hovers over it.
* **boxincolor[c_ltgray]:** The color of the extend/collapse buttons of folders when the mouse clicks it.
* **boxemptyalpha[0.5]:** The alpha of a button when its corresponding folder is empty.
* **boxsprite[spr_uiZ_plusminbox]:** The sprite to use for the folders. Image 0 should be an extend button and image 1 a collapse button.
* **textcolor[c_black]:** The color of text.
* **textoncolor[c_blue]:** The color of text when the mouse hovers over it.
* **textselcolor[c_white]:** The color of text when an item is selected.
* **backcolor[c_white]:** The background color of an item.
* **backoncolor[c_black]:** The background color of an item when the mouse hovers over it.
* **backincolor[c_black]:** The background color of an item when it's selected.
* **backalpha[0]:** The backgroundalpha of an item when the mouse hovers over it.
* **backonalpha[0.5]:** The backgroundalpha of an item when it's selected.
* **scrollbarwidth[16]:** The width of the scrollbar. (Only appears when items don't fit on screen)
* **scrollbarwidthtype[px]:** The type of width of the scrollbar. (Only appears when items don't fit on screen)
* **scrollbarsprite[spr_uiZ_scrollbar]:** The sprite to use for the scroll bar, see uiz_drawscrollbar_ for more information.
* **scrollbarbacktextmode[uiz_texturemode_fill]:** How to draw the background. You can choose from uiz_texturemode_fill, texturemode_tile and texturemode_tilefit. See uiz_drawscrollbar_ for more information.
* **scrollbarcolor[c_white]:** The color blend of the scrollbar.
* **showtags[true]:** Whether to show the whole structure and tags (true) or just the basic structure (false).

## Readable variables

* **selectxml:** The reference to/position of the selected item inside the xml structure.
* **update:** When an item is selected.
* **scroll:** Scroll value, see <a href="scrollbar.md">obj_uiZ_scrollbar</a> for information on how to read this variable.

## XML customizability

The following attributes can be added to tags:
* **name:** A string to give a custom name do display. The tag name will be used by default.
* **sprite:** If you want to add a little icon you can do that. 
* **image:** The image number for the sprite.
* **enabled:** Whether you want to show this tag on the list. (Only applies for this item not the ones below it in the xml-structure).

## Functions

* **uiz_treelist_setxml(instanceid,xml handle[0]):**
* **uiz_treelist_setmargin(instanceid,x[3],y[1],general[1],folder[15]):**
* **uiz_treelist_setboxsettings(instanceid,sprite[spr_uiZ_plusminbox],normal color[c_black],mouse over color[c_gray],mouse click color[c_ltgray],emptyalpha[0.5]):**
* **uiz_treelist_settextsettings(instanceid,normal color[c_black],mouse over color[c_blue],mouse click color[c_white]):**
* **uiz_treelist_setbackgroundsettings(instanceid,normal color[c_white],mouse over color[c_black],mouse click color[c_black],alpha[0],selected alpha[0.5]):**
* **uiz_treelist_setscrollbarsettings(instanceid,width[16],widthtype[px],sprite[spr_uiZ_scrollbar],texturemode[uiz_texturemode_fill],color[c_white]):**
* **uiz_treelist_settags(instanceid,show[true]):**
* **selectxml=uiz_treelist_getxmlpos(instanceid):**

## Example

``` javascript
uiz_xml_init()
//create xml
folders=uiz_xml_loadstring("
<C:>
<some folder>
 <some file></some file>
 <workfolder/>
</some folder>
<video's>
 <fun/>
 <random/>
</video's>
<system files>
 <important/>
 <viruses/>
</system files>
<what you looking at>
 <nothing/>
 <you/>
</what you looking at>
<homework>
 <tentacle/>
</homework>
</C:>
")
folderview=uiz_c(obj_uiZ_treelist)
folderview.posinframey=uiz_fill;
folderview.posinframex=uiz_left;
folderview.posvalwtype=fc;
folderview.posvalw=0.4;
folderview.usexml=folders;
uiz_fixgeneralpos(folderview)
```

Also to prevent memory leaks and all kind of other stuff we need to put this code at the end of the object/room/game:
```javascript
uiz_xml_unloadfile(folders)
```

