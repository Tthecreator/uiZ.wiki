# uiz_addChar(string, position, newStr)

## Function

* **str = uiz_addChar(string, position, newStr):** Adds a character or string at the specified position in a string and returns the new string.
  * **str:** The returned string with the added characters
  * **string:** The string in which to add newStr.
  * **position:** At what position to add the characters. 0 means before the first character. This value cannot be higher than the string length.
  * **newStr:** What string or character to add to the string at the given position.

## Example

Consider the string: str="hello world".<br>
If we now call uiz_addchar(str,6,"under") it will return "hello underworld".
