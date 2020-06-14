
# obj_uiZ_tabs

Allows user to input data from a ds_list, using tabs.
Every tab gets it's own background.

## Property Variables

* **tablist[-1]:** This should refer to a ds list holding all the text that should be displayed on each tab. The mount of tabs displayed is based on the size of this list.
* **textcolor[c_black]:** The color text should be inside the tabs.
* **valign[fa_middle]:** Vertical text alignment inside the tabs.
* **halign[fa_left]:** Horizontal text alignment inside the tabs.
* **font[-1]:** What font to use for the text. Values of -1 will be ignored.

<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.md">here</a></i>

## Readable variables

* **selected:** What tab is selected, starting from 0. 0 is the left most tab.

## Functions

* **uiz_tabs_settablist(instanceid,ds list[-1]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **ds list:** This should refer to a ds list holding all the text that should be displayed on each tab. The mount of tabs displayed is based on the size of this list.
* **uiz_tabs_settextsettings(instanceid,color[c_black],font[-1],halign[fa_left],valign[fa_middle]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **textcolor[c_black]:** The color text should be inside the tabs.
  * **valign[fa_middle]:** Vertical text alignment inside the tabs.
  * **halign[fa_left]:** Horizontal text alignment inside the tabs.
  * **font[-1]:** What font to use for the text. Values of -1 will be ignored.

## Visuals

<img src="objects/tabs.png">
