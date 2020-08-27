# Fixing and redrawing.

UiZ is designed to be as efficient as possible. To achieve this, uiZ needs to remember certain information about objects (such as size, position or other variables) instead of recalculating them every game step. Furthermore, uiZ only redraws what it needs to, when it needs to. A button is only redrawn for example when the mouse moves over it or clicks it. For these reasons, when changing the variables on an object you need to either "fix" it or "redraw" it.

## Fixing

Fixing in uiZ in the process of recalculating these variables:

* [**size**](Position)
* [**position**](Position)
* [**background**](backgrounds) settings
* alpha
* [**margins**](margins_and_boundaries)
* [**containment**](containment) variables
* Any additional object variables that may be changed when fixing.

So after you call scripts like uiz_size(), uiz_position(), etc.. you also need to call uiz_fix(instanceid). So why isn't this done by the functions themselves? That has to do with optimization. The fixing operation takes some time, so if you changed an object's position **and** size it would be more efficient to do this operation once instead of twice. Most of the time, when changing one thing, you are also often changing another. Compare these two examples, and see that having this one operation is faster:

```javascript
//slower example
uiz_position(testObject, 0.5, fc, 0.5, fc);
uiz_fix(testObject);//first call
uiz_size(testObject, 0.1, fc, 0.3, dp);
uiz_fix(testObject);//second call, two calls

//faster example
uiz_position(testObject, 0.5, fc, 0.5, fc);
uiz_size(testObject, 0.1, fc, 0.3, dp);
uiz_fix(testObject);//only a single call
```

Future versions may work towards speeding up or scheduling in this fixing so this function doesn't have be called every time. For now, this is a priority though.

Sometimes, when setting properties, you may run into bugs where your changes are not being applied. In such a case, when redrawing the object doesn't work (try that first) you should try to call uiz_fix. If that doesn't work, you should make an issue on GitHub.

When fixing an object, it will also be redrawn if it's position or size changes.

## Redrawing

In uiZ, objects are normally only drawn when their state changes. For example when the mouse moves over a button, or when a slider is in an animation. However, sometimes when changing properties like the color of an object or what value it should display, it doesn't always update. Therefore, it is sometimes required to redraw objects manually some times. You can redraw by calling the function uiz_redraw(instanceid). Note that the redrawing doesn't happen when calling the function. The function only schedules in the redrawing for it to happen later on in the uiZ drawing stack. Sometimes functions already ask for uiZ to redraw an object. In other cases they don't. If you experience that your object isn't redrawing after changing a property, you will need to call this function.

## Functions

These functions can be used to fix or draw an object:

* **uiz_fix(instanceid):** Recalculate the position and many other variables of an object.
  * **instanceid:** The instance to fix.

* **uiz_fixgeneralpos(instanceid):** Recalculate the position and many other variables of an object. It is still listed here as it is still used in some examples or scripts. *"uiz_fix"* is the new name of this script and should be used. There is no technical difference between the two functions, only a naming difference.
  * **instanceid:** The instance to fix.

* **uiz_fixChildren(object, toGrandChildren):** Recalculate the position and many other variables of the children of an object. Does not fix the object itself
  * **instanceid:** The instance who's children to fix.
  * **toGrandChildren:** Whether to also fix the children of the children. (and the children of the children of the children, etc...).

* **uiz_redraw(instanceid):** Mark an object for uiZ to redraw this step.
  * **instanceid:** The instance to redraw.
