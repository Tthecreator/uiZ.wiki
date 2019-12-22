
<p><b>Windows
</b><br>
Windows are a great features of uiz, and allow you to create user transformable, fully functional windows.<br>
A window is created using "uiz_window_create" and if you're a fancy person you can use "uiz_window_create_animation".<br>
During creation you predefine the size of the window (and animations).<br>
After you've created the window, you can set which buttons you'd like it to have.<br>
You can do this by setting the variables "button_cross", "button_maximize" and "button_minimize" to either true or false.<br>
Don't forget to call "uiz_window_resetbuttons" after you change the buttons, but DONT call the script if you haven't fixed the window for the first time yet. So if you already fixed the window once, you'll need to call this script. If you haven't fixed the window already than you should NOT call this script.<br>
The buttons can also be triggered manually using the following scripts, which NEED to be called inside a with construction using a windowholderid that you got from uiz_window_create(). It Should look like this (without the quote marks): "with(window){uiz_window_()}":<br>
-uiz_window_unmaximize<br>
-uiz_window_unminimize<br>
-uiz_window_maximize_frommin<br>
-uiz_window_switchmaximize<br>
-uiz_window_switchminimize<br>
-uiz_window_minimize<br>
-uiz_window_minimize_frommax<br>
<br>
It is recommended to use uiz_window_switchmaximize and uiz_window_switchminimize if you want it to act like an original window button as much as possible.<br>
</p>
<p><b>mainframe
</b><br>
To place objects inside the window, you'll first have to get a reference to the "main window frame".<br>
Normally, a windowholder object, returned by uiz_window_create, is the parent, of the top window bar, the edges and the cross, maximize, minimize buttons and the main window part.<br>
You can get the main window frame part, by using the code: <br>
"window=uiz_window_create(7,dp,4,dp)<br>
mframe=window.mainframe<br>
gradsq=uiz_c(obj_uiZ_gradientsquare)<br>
uiz_setparent(gradsq,mframe)<br>
gradsq=posinframex=uiz_fill<br>
gradsq=posinframey=uiz_fill<br>
uiz_fixgeneralpos(gradsq)<br>"
<br>
Also note that the default topmargin of the mainframe is set to 8px. You might want to change this in your window design:<br>
"<br>
mainframe.topmargintype=px//yourtypehere<br>
mainframe.topmargin=8//yoursizehere<br>
"<br>
</p>
<p><b>Writable variables/settings
</b><br>
-windowtext["window"]: What text should be displayed in the windowbar.<br>
-valign[fa_middle]: The vertical alignment of the windowtext.<br>
-halign[fa_left]: The horizontal alignment of the windowtext.<br>
-wholewidthalign[false]: Whether to make halign align to the entire topbar (wholewidthalign=true) or only to the non button piece (false).<br>
-windowtextcolor[c_black]: The color of the text displayed in the windowbar.<br>
-font[-1]: the font to use, a value of -1 means font will be ignored.<br>
-barsize[0.25]: How big the top bar should be.<br>
-barsizevaltype[dp]: The type of how big the bar should be.<br>
-maximizeanimation[uiz_elastic_inout]: The animation played when maximizing the window.<br>
-maximizeanimationspeed[0.3]: The time the animation played when maximizing the window takes.<br>
-unmaximizeanimation[uiz_elastic_inout]: The animation played when unmaximizing the window.<br>
-unmaximizeanimationspeed[0.2]: The time the animation played when unmaximizing the window takes.<br>
-minimizeanimation[uiz_wigle]: The animation played when minimizing the window.<br>
-minimizeanimationspeed[0.3]: The time the animation played when minimizing the window takes.<br>
-unminimizeanimation[uiz_wigle]: The animation played when unminimizing the window.<br>
-unminimizeanimationspeed[0.3]: The time the animation played when unminimizing the window takes.<br>
-doublemargins[true]: Add the margins from the normal background to the top_ background.<br>
-topbackuse[-1]: What type of backvalues to use for the top (0 for _normal, 1 for _over, 2 for _in and 3 for _out). Leave this at -1 for automatic selection.<br>
-button_cross[true]: If you want to have a cross button.<br>
-button_maximize[true]: If you want to have a maximizebutton.<br>
-button_minimize[true]: If you want to have a minimizebutton.<br>
-destroyxfunction[uiz_straight]: The animation for the width when the window is being closed.<br>
-destroyyfunction[uiz_straight]: The animation for the height when the window is being closed.<br>
-destroyafunction[uiz_straight]: The animation for the alpha when the window is being closed.<br>
-destroyspeed[0.5]: The time in seconds the animation for closing the window takes.<br>
-keepratio[false]: Whether too keep the window ratio when the user is resizing it.<br>
</p>
<p><b>Readable variables/objects
</b><br>
-fs: Refers to the main window frameset.<br>
-h: Refers to the first horizontal division of the window dividing the mainframe and the topbar up.<br>
-h2: Refers to the second vertical division dividing the textarea and the buttonsframe up.<br>
-topbar: The topbar on the top, containing text only by default.<br>
-buttons: Little frame on the righttop corner.<br>
-cross: The instance id of the cross easybutton if it's enabled.<br>
-maxim: The instance id of the maxim easybutton if it's enabled.<br>
-minim: The instance id of the minim easybutton if it's enabled.<br>
-mainframe: The main frame to put your objects in.<br>
-selected: Whether the window is selected.<br>
</p>
<p><b>Functions
</b><br>
-uiz_window_setwindowtext(instanceid,text["window"])<br>
-uiz_window_settextsettings(instanceid,halign[fa_left],valign[fa_middle],wholewidthalign[false],windowtextcolor[c_black],font[-1])<br>
-uiz_window_topbarsettings(instanceid,barsize[0.25],barsizevaltype[dp])<br>
-uiz_window_setanimation(instanceid,maximizeanimation[uiz_elastic_inout],maximizeanimationspeed[0.3],unmaximizeanimation[uiz_elastic_inout],unmaximizeanimationspeed[0.2],minimizeanimation[uiz_wigle],minimizeanimationspeed[0.3],unminimizeanimation[uiz_wigle],unminimizeanimationspeed[0.3])<br>
-uiz_window_settopbarBackgroundState(instanceid,topbackuse[-1])<br>
-uiz_window_setbuttons(instanceid,button_cross[true],button_maximize[true],button_minimize[true])<br>
-uiz_window_keepratio(instanceid,keepratio[false)<br>
</p>

<p>
<b>Backgrounds</b><br>
A window even has 2 backgrounds: One background covering the entire window, and another smaller one covering the top bar of the window.<br>
The big background can be accessed through the normal background variables on the window object. <br>
The prefixvalues used will be: _normal for a not selected window, _in for a selected window.<br>
The prefixvalues are different for maximized windows: _over for a not selected window and _out for a selected window.<br>
The small top bar background can be accessed by adding a "top_" prefix and then use the normal variables on the window object.<br> For example setting the texturescript of the topbar would be:<br>
"Window.top_texturescript=uiz_back_square;"

</p>

</BODY>
</HTML>
