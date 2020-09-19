# uiz_charCanHaveAddon(char, addon)

Gets a character sign like a,e,b,p,i and checks if that character can be combined with an addon like: ',",~,^ etc...

A character like a and an addon " could be combined to ä. The function would then return true.

This function has a lot of rules for a lot of different characters, you can check inside the script itself for more info about them.
If you want to create a combined character, you can use [**uiz_returncharaddon**](returncharaddon).

## Function

* **return = uiz_charCanHaveAddon(char, addon):** Gets a character sign like a,e,b,p,i and checks if that character can be combined with an addon like: ',",~,^ etc...
  * **return:** Returns a boolean value on whether a character can have an addon.
  * **char:** What base character to check for
  * **addon:** For what addon to check if the char supports it.
