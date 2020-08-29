# get max and min positions in an object.

The functions outlined in this page help you to get the minimum and maximum positions in a frame. This is often useful when making scrollable content, or when checking of objects fit within a certain boundary.

* **minX = uiz_getMinXInObject(instance id):** This will take an object and will get the lowest rx value of all the objects children.
  * **minX:** The highest occurring rlx value inside the given instance.
  * **instance id:** What instance's children should be searched for the lowest rx. The instance itself if not checked.

* **minY = uiz_getMinYInObject(instance id):** This will take an object and will get the lowest ry value of all the objects children.
  * **minY:** The highest occurring rlx value inside the given instance.
  * **instance id:** What instance's children should be searched for the lowest ry. The instance itself if not checked.

* **maxX = uiz_getMaxXInObject(instance id):** This will take an object and will get the highest rlx value of all the objects children.
  * **maxX:** The highest occurring rlx value inside the given instance.
  * **instance id:** What instance's children should be searched for the highest rlx. The instance itself if not checked.

* **maxY = uiz_getMaxYInObject(instance id):** This will take an object and will get the highest rly value of all the objects children.
  * **maxY:** The highest occurring rly value inside the given instance.
  * **instance id:** What instance's children should be searched for the highest rly. The instance itself if not checked.

* **scrollWidth = uiz_getMaxXScrollInObject(instance id):** This will take an object and calculate how much scrollable horizontal space there is in the object. This is calculated by taking the amount of possible space in the object and subtracting the amount of already visible space in the object from it.
  * **scrollWidth:** The amount of scrollable horizontal space in the object.
  * **instance id:** Inside what instance to get the scrollable space of.

* **scrollHeight = uiz_getMaxYScrollInObject(instance id):** This will take an object and calculate how much scrollable vertical space there is in the object. This is calculated by taking the amount of possible space in the object and subtracting the amount of already visible space in the object from it.
  * **scrollWidth:** The amount of scrollable vertical space in the object.
  * **instance id:** Inside what instance to get the scrollable space of.
