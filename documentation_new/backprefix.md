
Sometimes, objects require multiple backgrounds to be used.<br>
However, the uiz_back and the uiz_back_at function are both limited to the default local variables.<br>
For this reason, some objects have a double set of local variables with a certain prefix. <br>
The prefix "topbar_" would use variables like "topbar_texturescript" and "topbar_margin_in".<br> In that case, the script which needs to be called is either uiz_back_topbar or uiz_back_at_topbar.<br>
Here is a list of prefixes, and their associated background scripts:<br>
-prefix: script_name(s) {Used in object(s)}<br>
-topbar: uiz_back_topbar, uiz_back_at_topbar. {obj_uiZ_gridlist}<br>
-item: uiz_back_item, uiz_back_at_item. {obj_uiZ_mousemenu}

