
<p><b>obj_uiZ_swipicon
</b><br>
This object is an icon/button that can be moved around by the end user.<br>
Kind of like a windows desktop icon.<br>
It also has some text under the icon which has a background. This background has an out value which will be activated if the icon is selected.<br>
You as a developer can still change the position of it, but right after that's done these variables will be changed to:<br>
posinframex=uiz_static;
posinframey=uiz_static;
<br>
uiz_static means that the object will be put in a state where the value compute layer of uiz will be removed, <br>
meaning that the variables x,y,width,height now have to be used for manipulating the object which is normally not the way to change the object.<br>
If you do want to change the objects position after you have initially set it you can use code like this (a refers to an instance of this object):<br>
[CODE]<br>
a.posinframex=dp;<br>
a.posinframey=px;<br>
a.posvalx=3;<br>
a.posvaly=50;<br>
[/CODE]<br>
If you want to change the width/height of the object a code like this should be used:<br>
[CODE]<br>
a.posinframex=px;<br>
a.posinframey=px;<br>
a.posvalx=a.x;<br>
a.posvaly=a.y;<br>
a.posvalwtype=dp;<br>
a.posvalhtype=fc;<br>
a.posvalw=0.5;<br>
a.posvalh=0.5;<br>
[/CODE]<br>
</p>
<p><b>Settings
</b><br>
-sprite[spr_uiZ_buttons]: The sprite to use as the icon. Image 0 should be the normal icon. Image 1 should be the mouse over icon and Image 2 should be the move icon.<br>
-keepratio[true]: Whether to keep the same ratio for the sprite even if the object has a different ratio. The sprite will not draw outside the object.<br>
-color[c_white]: The color blend of the icon.<br>
-spraddto[0]: The amount to add to the image index of the sprite (if this would be 3 then image 3 would be used in place of image 0)<br>
-text[""]: If you want text under the icon.<br>
-textcolor[c_black]: The color of the text.<br>
-textselectcolor[c_black]: The color of the text when the icon is selected.<br>
-font[-1]: What font to use for the text. If -1 is used then the font is ignored.<br>
-keepinsidemode[1]: The mode to use to contain the icon: 0 for free swiping even outside the parent's area. 1 for containing the icon inside the whole parent. 2 for containing the icon inside the visible parts of the parent.(So disallow placement in parts where the parent is outside the parent's parent.)<br>
<i>This object has a background, and all it's associated variables about which you can learn more <a href="backgrounds.htm">here</a></i>
These background values are different from the default:<br>
-margin_normal[1];
-color_out[c_blue];
</p>
<p><b>Readable variables
</b><br>
-kmouseover: The state of the mouse.<br>
-selected: If the object is selected.<br>
-hasmouse: If the icon is being moved.(Manually changing this value will give problems with the mouse being frozen)<br>
-update: same as hasmouse.<br>
-updated: Whenever the item is double clicked on. Only true for a single step at a time<br>
</p>
<p><b>Functions
</b><br>
-uiz_swipicon_setcolor(instanceid,color[c_white])<br>
-uiz_swipicon_setsprite(instanceid,sprite[spr_uiZ_button],addtoimage[0],keepratio[true])<br>
-uiz_swipicon_settext(instanceid,text[""])<br>
-uiz_swipicon_settextsettings(instanceid,color[c_black],selection color[c_black],font[-1])<br>
-uiz_swipicon_keepinsidemode(instanceid,keepinside[1])<br>
-selected=uiz_swipicon_getselected(instanceid)<br>
-updated=uiz_swipicon_getdoubleclick(instanceid)<br>
</p>
</BODY>
</HTML>

