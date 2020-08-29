
# debug messages

The dbm (DeBug Message) and sdbm (Show DeBug Message) functions can be used to output multiple variables or strings of debug information. dbm and gives a popup window showing any values given to it. Multiple arguments of any type can be passes to this script and every argument will appear on a new line inside the message. The sdbm does this for the debug console. This function doesn't use newlines, but instead prints a "#" sign between arguments.

**For debugging purposes only!**

* **dbm(var1, var2, ...):** Show a debug popup
  * **varN:** The variable to display. Every variable is turned into a string and displayed with a newline.

* **sdbm(var1, var2, ...):** Show a debug message in the compile console.
  * **varN:** The variable to display. Every variable is turned into a string and separated with a "#".
