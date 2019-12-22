
<p><b>obj_uiZ_treelist
</b><br>
This is an object that requires some specific configuration which is not documented (yet).<br>
It needs an special type of memory list structure that can be created using the uiz_xml_ scripts.<br>
Because of this, a structure can be easily loaded using something like this:<br>
[CODE]<br>
uiz_xml_init()<br>
//create xml<br>
folders=uiz_xml_loadstring("<br>
&lt;C:&gt;<br>
&lt;some folder&gt;<br>
 &lt;some file&gt;</some file><br>
 &lt;workfolder/&gt;<br>
&lt;/some folder&gt;<br>
&lt;video's&gt;<br>
 &lt;fun/&gt;<br>
 &lt;random/&gt;<br>
&lt;/video's&gt;<br>
&lt;system files&gt;<br>
 &lt;important/&gt;<br>
 &lt;viruses/&gt;<br>
&lt;/system files&gt;<br>
&lt;what you looking at&gt;<br>
 &lt;nothing/&gt;<br>
 &lt;you/&gt;<br>
&lt;/what you looking at&gt;<br>
&lt;h*nt*i&gt;<br>
 &lt;tentacle/&gt;<br>
 &lt;ojiisama/&gt;<br>
&lt;/h*nt*i&gt;<br>
&lt;/C:&gt;<br>
")<br>
folderview=uiz_c(obj_uiZ_treelist)<br>
folderview.posinframey=uiz_fill;<br>
folderview.posinframex=uiz_left;<br>
folderview.posvalwtype=fc;<br>
folderview.posvalw=0.4;<br>
folderview.usexml=folders;<br>
uiz_fixgeneralpos(folderview)<br>
[/CODE]<br>
Also to prevent memory leaks and all kind of other stuff we need to put this code at the end of the object/room/game:<br>
[CODE]<br>
uiz_xml_unloadfile(folders)<br>
[/CODE]<br>
See uiz>uiz_designer>xml parser>.... for more functions concerning xml. These functions are undocumented though.<br>
</p>
<p><b>Settings
</b><br>
-usexml[0]: The reference to the xml file.<br>
-xmargin[3]: The margins used in multiple places.<br>
-ymargin[1]: The margins used in multiple places.<br>
-margin[1]: The margins used in multiple places.<br>
-foldermargin[15]: How far the tree has to be shifted to the right when an folder has been opened.<br>
-boxcolor[c_black]: The color of the extend/collapse buttons of folders.<br>
-boxoncolor[c_gray]: The color of the extend/collapse buttons of folders when the mouse hovers over it.<br>
-boxincolor[c_ltgray]: The color of the extend/collapse buttons of folders when the mouse clicks it.<br>
-boxemptyalpha[0.5]: The alpha of a button when its corresponding folder is empty.<br>
-boxsprite[spr_uiZ_plusminbox]: The sprite to use for the folders. Image 0 should be an extend button and image 1 a collapse button.<br>
-textcolor[c_black]: The color of text.<br>
-textoncolor[c_blue]: The color of text when the mouse hovers over it.<br>
-textselcolor[c_white]: The color of text when an item is selected.<br>
-backcolor[c_white]: The background color of an item.<br>
-backoncolor[c_black]: The background color of an item when the mouse hovers over it.<br>
-backincolor[c_black]: The background color of an item when it's selected.<br>
-backalpha[0]: The backgroundalpha of an item when the mouse hovers over it.<br>
-backonalpha[0.5]: The backgroundalpha of an item when it's selected.<br>
-scrollbarwidth[16]: The width of the scrollbar. (Only appears when items don't fit on screen)<br>
-scrollbarwidthtype[px]: The type of width of the scrollbar. (Only appears when items don't fit on screen)<br>
-scrollbarsprite[spr_uiZ_scrollbar]: The sprite to use for the scroll bar, see uiz_drawscrollbar_ for more information.<br>
-scrollbarbacktextmode[uiz_texturemode_fill]: How to draw the background. You can choose from uiz_texturemode_fill, texturemode_tile and texturemode_tilefit. See uiz_drawscrollbar_ for more information.<br>
-scrollbarcolor[c_white]: The color blend of the scrollbar.<br>
-showtags[true]: Whether to show the whole structure and tags (true) or just the basic structure (false).<br>
</p>
<p><b>Readable variables
</b><br>
-kmouseover: The state of the mouse.<br>
-selectxml: The reference to/position of the selected item inside the xml structure.<br>
-update: When an item is selected.<br>
-scroll: Scroll value, see <a href="scrollbar.htm">obj_uiZ_scrollbar</a> for information on how to read this variable.<br>
</p>
<p><b>XML customizability
</b><br>
The following attributes can be added to tags:<br>
-name: A string to give a custom name do display. The tag name will be used by default.<br>
-sprite: If you want to add a little icon you can do that. <br>
-image: The image number for the sprite.<br>
-enabled: Whether you want to show this tag on the list. (Only applies for this item not the ones below it in the xml-structure).<br>
</p>
<p><b>Functions
</b><br>
-uiz_treelist_setxml(instanceid,xml handle[0])<br>
-uiz_treelist_setmargin(instanceid,x[3],y[1],general[1],folder[15])<br>
-uiz_treelist_setboxsettings(instanceid,sprite[spr_uiZ_plusminbox],normal color[c_black],mouse over color[c_gray],mouse click color[c_ltgray],emptyalpha[0.5])<br>
-uiz_treelist_settextsettings(instanceid,normal color[c_black],mouse over color[c_blue],mouse click color[c_white])<br>
-uiz_treelist_setbackgroundsettings(instanceid,normal color[c_white],mouse over color[c_black],mouse click color[c_black],alpha[0],selected alpha[0.5])<br>
-uiz_treelist_setscrollbarsettings(instanceid,width[16],widthtype[px],sprite[spr_uiZ_scrollbar],texturemode[uiz_texturemode_fill],color[c_white])<br>
-uiz_treelist_settags(instanceid,show[true])<br>
-selectxml=uiz_treelist_getxmlpos(instanceid)<br>
</p>
</BODY>
</HTML>


