# uiz_replaceChars_

These functions are used to replace certain characters within a string.

## Functions

* **str = uiz_replaceChars(string, replaceWith, char1, char2...):** Will take the string and replace all given characters with another given character, then return the new string. Takes as many arguments as game maker can handle, any arguments more than 2 will be replaced in the given string.
  * **str:** The returned string with the replaced characters
  * **string:** The string in which to replace characters.
  * **replaceWith:** What to replace all occurrences of the given characters with. Make this argument an empty string if you want it to remove the characters.
  * **charN:** An argument that can be repeated as many times as you want. Every character of this type in your string will be replaced with replaceWith.
* **str = uiz_replaceChars_nonTextOrNumber(string, replaceWith):** Will take the string and replace all non letter (A-Z and a-z) and number (0-9) characters with another given character, then return the new string.
  * **str:** The returned string with the replaced characters
  * **string:** The string in which to replace characters.
  * **replaceWith:** What to replace all occurrences of symbol (or other non text or number) characters with. Make this argument an empty string if you want it to remove the characters.

## example

```javascript
var str = uiz_replaceChars("test","3","e");
sdbm(str);
```

The above code will output "t3st" in the game maker debug console.
