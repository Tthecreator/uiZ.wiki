# uiz_destroyObject_setDestroyAnimation(instanceid, xFunction, yFunction, alphaFunction, time)

Can change the results that occur when using the function [**uiz_destroyObject_animation_default(id)**](setdestroyanimation)
By default, if this function is never called on an object ,, the animation will be as if this function was ran:

```javascript
uiz_destroyObject_setDestroyAnimation(window,uiz_straight,uiz_straight,uiz_straight,0.5);
```

-id: The instance id of an object.<br>
-destroyxfunction: The animation for the width when the object is being destroyed.<br>
-destroyyfunction: The animation for the height when the object is being destroyed.<br>
-destroyafunction: The animation for the alpha when the object is being destroyed.<br>
-destroyspeed: The time in seconds the animation for destroying the object.<br>
