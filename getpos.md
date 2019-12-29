# uiz_getpox/y

This a generic function used to calculate the position or size of an object.

This function changes a position/distance from a value and valuetype pair to a usable single pixel value.  
uiz_getposx(1,fc) will return the objects width and uiz_getposx(0.5,fc) half of the parent's objects width.
Useful if you are programming your own uiz objects.

## arguments

**uiz_getposx/y(value, valuetype[px dp fc or sa_]):**  

* **value:** What position/length should be calculated in combination with the valuetype
* **valuetype:** What type of value the first value is. This accepts:
  * px
  * pxmin
  * dp
  * dpmin
  * fc
  * fcx
  * fcy
  * fcm
  * fcmin
  * fcmax
