
<p>
<b>uiz_popup_string(text,windowtext,blockbackground,default string,[optional]font)</b><br>
Takes either 3 or 4 arguments.<br>
Allows you to create a quick popup message with an "ok" button.<br>
The size of the popup will be automaticly adjusted depending on the string.<br>
Returns the id of a windowid or frameid, depending on the value of argument 2(block background).
0-text: The text to be displayed withing the message.<br>
1-windowtext: the name of the window displayed in the left top.<br>
2-block background: bool whether to create a halp opaque gray pane preventing any mouseclicks in the background.<br>
3-a default string to be put into the obj_uiZ_stringbox object.<br>
4-font: optional. Set the font of argument 0(text).<br>
</p>
<p>
<b>How to customize even further?</b><br>
The window exists out of the following objects:<br>
-obj_uiZ_windowholder;<br>
-obj_uiZ_drawtextlines;<br>
-obj_uiZ_popupok;<br>
-obj_uiZ_square if block background is on.<br>
-obj_uiZ_stringbox.<br>
<br>
In the examples below, "r" refers to the returned item by uiz_popup_ok().<br>
The obj_uiZ_windowholder object can always be accessed trough "r.window".<br>
The obj_uiZ_drawtextlines object can always be accessed trough "r.textlines".<br>
The obj_uiZ_popupok object can always be accessed trough "r.popup"<br>
The obj_uiZ_square can be accessed trough "r.square", but only if argument2 is true.<br>
The obj_uiZ_stringbox can be accessed trough "r.stringbox" and when ok has been pressed the value r.str will be set to the contents of the stringbox.<br>
The mainframe of the window can always be accessed trough "r.window.mainframe"<br>
Look at the other articles on how these objects work, and how they can be customized.<br>
obj_uiZ_popupok acts as the ok button has the following customizabilities:<br>
-color: the image blend of the sprite used for the button;<br>
-sprite: the sprite used for the button (img 0=normal,1=mouseover,2=mousein)<br>
-spraddto: if you have a sprite with multiple buttons in it you can set this to "3" for example to make: (img 3=normal,4=mouseover,5=mousein);<br>
-text: The text on the button, not in the window;<br>
-textcolor: the color of the text in the button;<br>
</p>
<p>
<b>Detecting when "ok" has been pressed</b><br>
this can be done using the following if statement in a step event:<br>
"if instance_exists(r) and r.indestroy=1 then{
string=r.str;
}"<br>
One thing to note is that the window needs to have an animation that takes at least one step, which is true by default.<br>
</p>
</BODY>
</HTML>

