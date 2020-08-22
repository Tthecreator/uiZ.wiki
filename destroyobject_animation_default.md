
# uiz_destroyobject_animation_default(istanceid)

Safely destroys an uiZ object, but does it with style.

It is similar in function as uiz_destroyObject_animation, but it uses a default animation of uiz_straight over a timespan of half a second. You can change the destroy animation by using the function [**uiz_destroyObject_setDestroyAnimation**](setdestroyanimation).
By default this would be: 

```javascript
uiz_destroyObject_setDestroyAnimation(window,uiz_straight,uiz_straight,uiz_straight,0.5);
```

It is important you use this script instead of the normal instance_destroy() script, as this script removes the reference to this object from its parent. If the normal instance_destroy script is called, crashes are likely to occur.

This function also deletes ALL CHILDREN and GRANDCHILDREN of the object being deleted. If you don't want everything to be deleted you can use uiz_children_adopt() to place the children somewhere else.The object is still accessible until the animation is over, then it will be destroyed.
For information on how the animation part works, see [**uiz_animation_setOpeningAnimation**](setopeninganimation) and [**Animations in general**](animation).



