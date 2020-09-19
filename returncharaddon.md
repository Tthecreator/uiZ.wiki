# uiz_returnCharAddon(char, addon)

Gets a character sign like a,e,b,p,i and checks if that character can be combined with an addon like: ',",~,^. If it can, then it will return the combined character. A character like a and an addon " could be combined to ä. The function would then return ä.
It returns combined character if one exists. If one doesn't exist, then it will return the addon plus the character. (It will return a string of 2 characters).
This function has a lot of rules for a lot of different characters, you can check inside the script itself for more info about them.

## Function

* **return = uiz_returnCharAddon(char, addon):** Combine a character like a,e,i, etc.. and combine it with an addon like ',",~,^, etc..
  * **return:** If a valid char and addon combination exists, a single character (a combination of the char and addon) is returned. If one doesn't exist, then it will return the addon plus the character. (It will return a string of 2 characters).
  * **char:** What base character to combine
  * **addon:** What addon should be put onto the base character.
