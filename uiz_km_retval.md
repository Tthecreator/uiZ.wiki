
# uiz_km_retval(defaultValue, mouseOnValue, mouseInValue)

Requires you to call this from a uiZ object. Returns a different value for when your mouse is over an object, and when it clicks an object, and it has a default value for when the mouse isn't over the object.

## Function

* **value = uiz_km_retval(defaultValue, mouseOnValue, mouseInValue):** Returns one of the arguments depending on the state of the mouse on an object.
  * **value:** The returned value of this function. This is always equal to one of the given arguments.
  * **defaultValue:** The value to be returned when the mouse is **not** hovering over the object.
  * **mouseOnValue:** The value to be returned when the mouse is hovering over the object.
  * **mouseInValue:** The value to be returned when the mouse is clicking the object.
