# uiz_getValidVariableName(variable)

* **return = uiz_getValidVariableName(variable):** Takes a string and returns a version of that string that would be considered a valid variable name by game maker.
  * **return:** A valid GM variable name. If there is no possible way to turn the given string into a valid variable the funciton will return "random_"+string(irandom(9999))
  * **variable:** A string which contains the name of a potential variable name.