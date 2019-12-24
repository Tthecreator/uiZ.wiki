
# obj_uiZ_button

Just a simple background which acts as a button.

## Property variables

* **text[""]**: Text to draw on the button. *(see uiz_button_settext function)*
* **textcolor[c_black]**: Color of the text to draw on the button. *(see uiz_button_settext function)*
* **font[-1]**: What [**font**](font) to use for the text on the button. *(see uiz_button_settext function)*

*This object has a background, and all its associated variables about which you can learn more [**here**](backgrounds)*

## Functions

* **uiz_button_settext(id, text, \[textcolor, \[font\]\]):** Set the text on the button, together with the text properties. The third and fourth arguments are optional. Not supplying the first two arguments will result in an error.
  * **id:** the instance id of the instance you want to modify
  * **text, textcolor, font:** *see property variables*

## Readable variables

* [**kmouseover:**](mouse) a value holding information about the mouse
