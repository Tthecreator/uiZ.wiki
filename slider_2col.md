
# obj_uiZ_slider

A simple primitive square slider consisting of two separate gradients.
It gives you a value from 0 to 1 of how far the pointer of the slider has gone to the right.

## Property Variables

* **color1[c_green]:** The color on the top-left.
* **color2[c_red]:** The color on the top-right.
* **color3[c_blue]:** The color on the bottom-left.
* **color4[c_orange]:** The color on the bottom-right.
* **outline[true]:** Whether to draw a border around the slider or not.
* **outlinewidth[3]:** The size of the border around the slider (doesn't go outside the object's width and height).
* **coloroutline1[c_aqua]:** The color on the left side of the outline.
* **coloroutline2[c_orange]:** The color on the right side of the outline.
* **slidersize[0.1]:** The width of the slider button (in the specified type).
* **slidersizetype[fc]:** The type of width of the slider button.
* **sliderheight[1]:** The height of the slider button in the specified type.
* **slidersizeheight[fc]:** The height of size of the slider button.
* **slidercolor[c_green]:** The color the slider knob/button should be.
* **slidercoloron[c_olive]:** The color the slider knob/button should be when the mouse hovers over it.
* **slidercolorin[c_lime]:** The color the slider knob/button should be when the mouse is pressing it.
* **slideralpha[1]:** Alpha value for the slider knob which will be multiplied by the general alpha value. (See [built in object-variables](builtinvariables))
* **animationtype[uiz_quadratic_out]:** What animation the knob should have when you move it.
* **anicountspeed[0.1]:** How long the animation should take in seconds.

## Readable variables

* **value:** some value between 0 and 1 where 0 is when the slider is left and 1 is when the slider is to the right.
* **update:** When the slider moves, either by animation or mouse.
* **updated:** When the mouse unclicks or the new position of the slider is definite.

## Functions

* **uiz_slider_setvalue(instanceid,value from 0 to 1):**
  * **value:** some value between 0 and 1 where 0 is when the slider is left and 1 is when the slider is to the right.
  * **instanceid:** the instance id of the instance you want to modify
* **uiz_slider_2col_setcolor(instanceid,top-left[c_green],top-right[c_red],bottom-left[c_blue],bottom-right[c_orange]):**
  * **color1[c_green]:** The color on the top-left.
  * **color2[c_red]:** The color on the top-right.
  * **color3[c_blue]:** The color on the bottom-left.
  * **color4[c_orange]:** The color on the bottom-right.
* **uiz_slider_setoutline(instanceid,enabled[true]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **outline:** Whether to draw a border around the slider or not.
* **uiz_slider_setoutlinesettings(instanceid,width[3],color left[c_aqua],color right[c_orange]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **color left:** The color on the left side of the outline.
  * **color right:** The color on the right side of the outline.
* **uiz_slider_setbuttonsize(instanceid,width[0.1],widthtype[fc],height[1],heighttype[fc]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **width:** The width of the slider button (in the specified type).
  * **widthtype:** The type of width of the slider button.
  * **height:** The height of the slider button in the specified type.
  * **heighttype:** The height of size of the slider button.
* **uiz_slider_setbuttoncolor(instanceid,normal[c_green],mouse over[c_olive],mouse click[c_lime]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **normal:** The color the slider knob/button should be.
  * **mouse over:** The color the slider knob/button should be when the mouse hovers over it.
  * **mouse click:** The color the slider knob/button should be when the mouse is pressing it.
* **uiz_slider_setbuttonalpha(instanceid,alpha):**
  * **instanceid:** the instance id of the instance you want to modify
  * **slideralpha:** Alpha value for the slider knob which will be multiplied by the general alpha value. (See [built in object-variables](builtinvariables))
* **uiz_slider_setanimation(instanceid,animation[uiz_quadratic_out],time[0.1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **animation:** What animation the knob should have when you move it.
  * **time:** How long the animation should take in seconds.
* **value=uiz_slickslider_getvalue(instanceid):**
  * **value:** some value between 0 and 1 where 0 is when the slider is left and 1 is when the slider is to the right.
  * **instanceid:** the instance id of the instance you want to modify

## Visuals

<img src="objects/slider2col.png">
