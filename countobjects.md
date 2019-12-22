
<p><b>uiz_countobjects(inobject,lookfor,lookinside,lookinsidelookfor)</b>
This objects will count up the amount of objects for a given type inside another object.<br>
If you want to do a global search, you can use "obj_uiZ_controller.id" as the first argument (no quote marks).<br>
0-inobject: In what object to search.<br>
1-lookfor: What object to look for and count.<br>
2-lookinside: If the script should seek inside other objects which are children of the object specified at argument 0.<br>
3-lookinsidelookfor: If the script should look inside the objects given at argument 0.<br>
</p>
<p><b>Alternatives</b>
If you just want to count the amount of instances globally, with the lookinside and lookinsidelookfor arguments set to true, you can also use instance_number(obj);
</p>

