
# obj_uiZ_spritecounter

This object stacks sprites with numbers on every frame next to each other to create a number display.
Your sprite needs to have 10 images where image 0 contains a 0 and image 9 contains a 9. By supplying a different base (such as 16), the sprite requirements change accordingly.

Doesn't support decimals.

## Property variable

* **digits[3]:** Amount of digits.
* **base[10]:** The base in which this object should count. Set this to 16 to support hexadecimal numbers to be shown.
* **sprite[spr_uiZ_win31_counter]:** What sprite to use.
* **value[0]:** The value on the display.
* **color[c_white]:** The color blend of the sprite(s).
<i>This object has a background, and all its associated variables about which you can learn more <a href="backgrounds.md">here</a></i>

## Functions

* **uiz_spritecounter_settings(instanceid,sprite[spr_uiZ_win31_counter],color[c_white],digits[3],base[10]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **sprite:** What sprite to use.
  * **color:** The color blend of the sprite(s).
  * **digits:** Amount of digits.
  * **base:** The base in which this object should count. Set this to 16 to support hexadecimal numbers to be shown.
* **uiz_spritecounter_setvalue(instanceid,value[0]):**
  * **instanceid:** the instance id of the instance you want to modify
  * **value:** what value the spritecounter should display. This has to be a real number. (So not a string, a number which is both positive and doesn't have any decimal places.)

## Visuals

<img src="objects/spritecounter.png">
