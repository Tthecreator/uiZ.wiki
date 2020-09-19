# uiz_stringUntilNewline(string)

* **returnArray = uiz_stringUntilNewline(string):** Reads a string until a newline is found.
  * **returnArray:** An array with two indexes. At position 0, you get the string until a newline. At position 1, you get everything character after the first newline. If no newline was found, position 0 will contain every character of the string while position 1 will contain an empty string.
  * **string:** The string in which to search for a newline character.
