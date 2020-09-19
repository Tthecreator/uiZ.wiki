# uiz_string_fromReal(real)

Be careful with this function! Some numbers rounded in specific ways may result in weird behavior due to rounding errors.

## Function

* **return = uiz_string_fromReal(real):** Turns a real into a string preserving all decimal positions. This function works different from the build in GM function as it doesn't pad itself with zeroes.
  * **return:** A number represented as a string.
  * **real:** A real number to be converted.
