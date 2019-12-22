
<p><b>obj_uiZ_cover
</b><br>
An object made to cover things up when menus are open for example or stuff like that.<br>
Default adddepth=900 instead of the regular 0.<br>
THIS OBJECT CAN DESTROY ITSELF. YOU SHOULD ALWAYS DO CHECKS IF IT STILL EXISTS.<br>
When destroyonclick=true the object will destroy itself when the mouse click it at this point you should do a check and close your menu for example.<br>
The cover is just a square being drawn.<br>
</p>
<p><b>Settings
</b><br>
-color[c_black]:The color the cover should be<br>
-enabled[true]: Whether the cover is enabled or not. If it isn't enabled then the mouse will be completely ignored (pass through the object) and nothing will be drawn.<br>
-disablemouse[true]:Whether the object should allow mouse clicks to pass or not. True for not letting clicks pass(actually normal uiz object behavior) behind the cover, and false for letting pass.<br>
-ignorecontain[false]: Whether to disable any containment by uiz.<br>
-destroyonclick[true]: Whether to destroy the object when you click it. (With an animation though)<br>
-destroyalphaanimation[uiz_cubic_inout]: The animation to use when the object gets destroyed.<br>
-destroyalphaanimationtime[uiz_cubic_inout]: The time  in seconds the destroyalphaanimation takes.<br>

</p>
<p><b>Readable variables
</b><br>
-update: Whenever this object is being pressed. (kmouseover=2) <br>
-updated: Whenever this object is in its destroy animation.<br>
</p>
<p><b>Functions
</b><br>
-uiz_cover_setcolor(instanceid,color[c_black])<br>
-uiz_cover_settings(instanceid,disablemouse[true],ignorecontain[false],destroyonclick[true])<br>
-uiz_cover_setanimation(instanceid,destroyalphaanimation[uiz_cubic_inout],destroyalphaanimationtime[uiz_cubic_inout])<br>
</p>


