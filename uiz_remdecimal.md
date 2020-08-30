# uiz_removeDecimals(real)

Takes a number and "removes" the decimal point creating a whole number.
3.6 would become 36 and 76.9453 would become 769453.

## Function

* **return = uiz_removeDecimals(real):**
  * **return:** The given real, but without the decimal point. The decimal part is not removed, but appended to the whole number part in base 10.
  * **real:** The number from which the decimal point should be removed.
