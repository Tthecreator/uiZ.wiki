# uiz_string_digits(string)

Turn a string and use only digits. The difference with the default gml function and this one is that:

* it retains a "-", if the "-" is the first character.
* retains the first . it encounters.

## Function

* **return = uiz_string_digits(string):** Turn a string into a number represented by a string.
  * **return:** A string which contains a number represented by a string. This string only ever contains one single "." at most, one or no "-" at the beginning of the string, and any number of digits.
  * **string:** What string to turn into digits.
