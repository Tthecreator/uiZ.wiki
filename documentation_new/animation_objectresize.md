
<p><b>uiz_animation_objectresize(object,posinframex,posinframey,setpointx,setpointy,newx,newy,newwidth,newheight,animationtype,formulatype or animationtimepoints,speed)
</b><br>
0-object : the object this transformation applies to<br>
1-posinframex,posinframey : the transformationtype the object has to be, look at the macro's list for options<br>
2-setpointx, setpointy: To which point of the object posinframe should apply to. takes uiz_left,middle,right,top,bottom and auto. If unsure set to uiz_auto.<br>
3-newx,y,width,height : may nog be necessary for every posinframx, but for uiz_static this could be usefull if you need to set the object to specific coordinates.<br>
4-animationtype : uiz_animationtype_single or multi. Where this should be one formula defined by a macro, or a multipoint animation type. If this is a multipoint, use the variable graph to change settings to the animation but be sure to refer to this object.<br>
	For _single see: "Animations in general".<br>
	For _multi see: "Advanced animations" and look close to the information about "uiz_animation_applyto"<br>
	If unsure, use uiz_animationtype_single.<br>
5-formulatype if animationtype is uiz_animationtype_single: look in the macro's list for possible formulas.<br>
	If animationtype is uiz_animationtype_multi: the number of points in the animation. Any number above 0 is fine.<br>
6-speed : how fast the animation should go between 0 and 1. 0.1 means that it will take 10 steps to finish the animation and 1 means it will take one step. <br>
return : the resize instance id. Needed to call if (resizeinstanceid.isdone) then{}<br>

</p>


