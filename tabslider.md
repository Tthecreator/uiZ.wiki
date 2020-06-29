
# obj_uiZ_tabslider

This is a simple mobile android app style tab slider.
It has a little bar on the bottom showing what tab is selected.

This object only works horizontally.

This object can be combined with a <a href="sliderstruct.md">obj_uiZ_sliderstruct</a>.

This object doesn't have any type of background meaning that it is fully opaque in some places.

By default, all horizontal space given to this object is divided horizontally equally between all tablist items. However, should you want differently you could technically edit the "spacinglist" ds list and change the spacings of your slider. This is quite manual though.

## Settings

* **tablist[-1]:** Which ds list to use for the tabs(each item in this ds_list will be one item on the bar). This list must only contain strings. The number of tabs is decided by the size of this list.
* **textcolor[c_black]:** The color all text on the slider should have.
* **font[-1]:** The font to use, a value of -1 means font will be ignored.
* **halign[fa_center]:** The horizontal alignment of text in the space each tab is given.
* **valign[fa_center]:** The vertical alignment of text on the slider.
* **animationtime[0.25]:** The time in seconds the animation of moving the little bar on the bottom to a new tab takes.
* **placeanimation[uiz_circular_in]:** The animation of moving the little bar on the bottom to a new tab takes.
* **widthanimation[uiz_circular_in]:** The animation of resizing the little bar on the bottom to a new tab takes. Doesn't do much by default.
* **marksize[0.1]:** The size the little tab marks has on the bottom of the bar.
* **marksizetype[fc]:** The type of size the little tab marks has on the bottom of the bar.
* **markcolor[c_white]:** The color of the marker.
* **mouseoncolor[c_ltgray]:** The color of the square drawn when the mouse hovers over a tab.
* **mouseonalpha[0.2]:** The alpha of the square drawn when the mouse hovers over a tab.
* **mouseincolor[c_white]:** The color of the square drawn when the mouse clicks a tab.
* **mouseinalpha[0.2]:** The alpha of the square drawn when the mouse clicks a tab.

## Readable variables

* **value:** What tab the slider is on. 0 is the left most tab.
* **updated:** When a tab has been clicked.

## Functions

* **uiz_tabslider_setvalue(instance id,newvalue,[optional inanimation],[optional isdragging]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **newvalue:** What tab the slider should be on where 0 is the left most tab. Cannot be higher than the size of your tablist.
  * **inanimation:** Optional arguments stating how far the tabslider should be in its animation. 0 is at the beginning (this is the default of this optional paramter) while 1 is at the ending.
  * **isdragging:** setting this to true will disable the automatic animation of the tabslider for a single step.
* **uiz_tabslider_settablist(instanceid,ds list[-1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **ds list** Which ds list to use for the tabs(each item in this ds_list will be one item on the bar). This list must only contain strings. The number of tabs is decided by the size of this list.
* **uiz_tabslider_settextsettings(instanceid,color[c_black],font[-1],halign[fa_center],valign[fa_center]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **color:** The color all text on the slider should have.
  * **font:** The font to use, a value of -1 means font will be ignored.
  * **halign:** The horizontal alignment of text in the space each tab is given.
  * **valign:** The vertical alignment of text on the slider.
* **uiz_tabslider_setanimation(instanceid,place[uiz_circular_in],width[uiz_spring],time[0.25]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **place:** The animation of moving the little bar on the bottom to a new tab takes.
  * **width:** The animation of resizing the little bar on the bottom to a new tab takes. Doesn't do much by default.
  * **time:** The time in seconds the animation of moving the little bar on the bottom to a new tab takes.
* **uiz_tabslider_setmarkersettings(instanceid,size[0.1],sizetype[dp],color[c_white]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **size:** The size the little tab marks has on the bottom of the bar.
  * **sizetype:** The type of size the little tab marks has on the bottom of the bar.
  * **color:** The color of the marker.
* **uiz_tabslider_setmousesettings(instanceid,over color[c_ltgray],over alpha[0.2],click color[c_white],click alpha[0.2]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **over color[c_ltgray]:** The color of the square drawn when the mouse hovers over a tab.
  * **over alpha[0.2]:** The alpha of the square drawn when the mouse hovers over a tab.
  * **click color[c_white]:** The color of the square drawn when the mouse clicks a tab.
  * **click alpha[0.2]:** The alpha of the square drawn when the mouse clicks a tab.
* **value=uiz_tabslider_gettab(instanceid):**
  * **value:** What tab the slider is on. 0 is the left most tab.
  * **instanceid:** the instance id of the instance you want to modify

## Visuals

The tabslider on its own:
<img src="objects/tabslider.png">

The tabslider in template 1:
<img src="objects/tabslider.gif">
