# uiz_ds_list_resize(ds_list, newSize, addValue)

Takes a ds list and changes the size of the list by either deleting (if newSize > ds_list_size) or doing nothing (if newSize == ds_list_size).

Whenever newSize > ds_list_size new values will be added to the list, but you will need to specify with what value these spaces should be filled in. This is argument2, addValue.

Returns whether this script resized anything (true) or if the list were unchanged because the sized already match (false).

## Function

* **didChange = uiz_ds_list_resize(ds_list, newSize, addValue):**
  * **didChange:** Returns whether this script resized anything (true) or if the list were unchanged because the sized already match (false).
  * **newSize:** The desired size of the ds list.
  * **addValue:** If new positions should be added to the list, what default value they should get.
