# uiz_changeChar(string, position, newChar)

## Function

* **uiz_changeChar(string, position, newChar):** Replaces a character at the specified position in a string and returns the new string.
  * **str:** The returned string with the replaced characters
  * **string:** The string in which to replaced newStr.
  * **position:** At what position to replaced a character with newStr. 0 means before the first character. This value cannot be higher than the string length.
  * **newStr:** What string or character to replaced in the string at the given position.

## Example

Consider the string: str="hello world" <br>
If we now call uiz_changechar(str,6,"_") it will return "hello_world".
