# uiz_string_copy(string, from, to)

much alike the normal string_copy function, but this one copies from a position to a position instead of a certain amount of characters after a position.

## Function

* **return = uiz_string_copy(string, from, to):**
  * **return:** A part of the string returned. (from "from" to "to")
  * **string:** The string to copy a bit from
  * **from:** From what string position to start copying from.
  * **to:** To what string position to copy until.

## Example

uiz_string_copy("hello world",3,5) would return "llo" since l is the third position and o the fifth.
