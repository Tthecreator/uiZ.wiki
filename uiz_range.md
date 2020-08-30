# uiz_range_

Use this functions to check if a value is between certain specified values.

## Functions

* **between = uiz_range(value, min, max):**
  * **between:** returns if value is between the min and max.
  * **value:** The value to check for if it is inside the given range.
  * **min:** The minimum value. The value argument has to be higher than this.
  * **max:** The maximum value. The value argument has to be lower than this.
* **between = uiz_range_duo(value, min1, max1, min2, max2):**
  * **between:** returns if value is between the min1 and max1 **or** if the value is between min2 and max2.
  * **value:** The value to check for if it is inside the given range.
  * **min1:** The first minimum value. The value argument has to be higher than this, or between min2 and max2.
  * **max1:** The first maximum value. The value argument has to be lower than this, or between min2 and max2.
  * **min2:** The second minimum value. The value argument has to be higher than this, or between min1 and max1.
  * **max2:** The second maximum value. The value argument has to be lower than this, or between min1 and max1.
