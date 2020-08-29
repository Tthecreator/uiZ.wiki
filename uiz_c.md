# uiz_c(object_index)

A simple object creation script to create uiZ objects. This is also compatible with non uiz objects, which it puts at 0,0. The script just calls instance_create, but because uiZ has it's own positioning system, the coordinates are just passed as 0,0.

* **instanceid = uiz_c(object_index):**
  * **instanceid:** The instance id of the object just created.
  * **object_index:** The name of the object to create. (such as obj_uiZ_button)
