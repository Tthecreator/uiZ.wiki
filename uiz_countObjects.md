# uiz_countObjects(inObject, lookFor, lookInside, lookInsideLookFor)

Returns the amount of objects of a given type inside another object.
If you want to do a global search, you can use "obj_uiZ_controller.id" as the first argument (no quote marks).

* **uiz_countObjects(inObject, lookFor, lookInside, lookInsideLookFor):**
  * **inobject:** In what object to search.
  * **lookfor:** What object to look for and count.
  * **lookinside:** If the script should seek inside other objects which are children of the object specified at argument 0.
  * **lookinsidelookfor:** If the script should look inside the objects given at argument 0.

Alternatively, if you just want to count the amount of instances globally, with the lookInside and lookInsideLookFor arguments set to true, you can also use instance_number(obj);
