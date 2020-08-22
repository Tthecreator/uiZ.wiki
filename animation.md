
# Animations

An integral part of any gui library is how it handles animations. uiZ allows you to add animations when an object is created, destroyed or when you change the object's position. Some ui objects also have custom properties that require an animation. For example, the [**string box**](stringbox) allows you to change the way the cursor fades in and out by using the function *uiz_stringbox_setcursoranimation(instanceid,animation in[uiz_exponential_in],animation out[uiz_exponential_in],time[1])*.

Most animations in uiZ have both a tweening type component and a time component. For a list of animation types uiZ supports, see [**animation constants**](animation_constants)

## functions

### Creating and destroying objects

* **uiz_animation_setOpeningAnimation(instanceid, xFunction, yFunction, alphaFunction, speed, changeDestroy):** If this is called on an uiZ object right after the object has been created, the object will be created using this animation. It will appear to grow and fade in. If one of those two effects is undesired, use the uiz_one constant to disable the x, y or alpha effect. See [**animation constants**](animation_constants) for a list of valid values for the function fields.
  * **instanceid:** The instance id of any uiZ object.
  * **xFunction[uiz_straight]:** The function to apply to the width of the object.
  * **yFunction[uiz_straight]:** The function to apply to the height of the object.
  * **alphaFunction[uiz_straight]:** The function to apply to the alpha (head_alpha specifically) of the object.
  * **speed[0.5]:** The time in seconds the animation should last for.
  * **changeDestroy[false]:** Whether to use the same animation as the opening animation when destroying the object using *uiz_destroyobject_animation_default(instanceid)*.
* **[uiz_destroyObject_animation_default(instanceid)](destroyobject_animation_default):** Safely destroys an uiZ object, but does it with style. The animation is set by *[uiz_destroyObject_setDestroyAnimation](setdestroyanimation)*. This function also destroys all children of the instanceid after the animation is complete.
  * **instanceid:** The instance id of any uiZ object.
* **[uiz_destroyObject_animation(instanceid, xFunction, yFunction, alphaFunction, time)](destroy_animation):** Destroys an object using a specific animation. This function also destroys all children of the instanceid after the animation is complete.
  * **instanceid:** The instance id of any uiZ object.
  * **xFunction[uiz_straight]:** The function to apply to the width of the object.
  * **yFunction[uiz_straight]:** The function to apply to the height of the object.
  * **alphaFunction[uiz_straight]:** The function to apply to the alpha (head_alpha specifically) of the object.
  * **speed[0.5]:** The time in seconds the animation should last for.
* **[uiz_destroyObject_setDestroyAnimation(instanceid, xFunction, yFunction, alphaFunction, time)](setdestroyanimation):** Changes how an object is destroyed when uiz_destroyObject_animation_default is called.
  * **instanceid:** The instance id of any uiZ object.
  * **xFunction[uiz_straight]:** The function to apply to the width of the object.
  * **yFunction[uiz_straight]:** The function to apply to the height of the object.
  * **alphaFunction[uiz_straight]:** The function to apply to the alpha (head_alpha specifically) of the object.
  * **speed[0.5]:** The time in seconds the animation should last for.

### Moving objects

* **uiz_animation_capture_oldState(instanceid):** This function is used to capture the state of what uiZ should animate your object from. When you want an object to change it's position using an animation, first you "capture" it's current position using this function. After that you can freely change the position of the object (by using *uiz_size* or *uiz_position*), start the animation and finally fix the object. It will now interpolate from your captured position to the currently setup position.
  * **instanceid:** The instance id of any uiZ object.
* **uiz_animation_start(instanceid):** Tells uiZ that you have captured and then changed the position of an object, and that uiZ should now animate that object to it's new position.
  * **instanceid:** The instance id of any uiZ object.
* **uiz_animation_setFunction(instanceid, x, y, width, height, alpha, time):** Specifies what animation functions to use when the object changes positions. See [**animation constants**](animation_constants) for a list of valid values.
  * **instanceid:** The instance id of any uiZ object.
  * **x:** The function to apply to the x position of the object.
  * **y:** The function to apply to the y position of the object.
  * **width:** The function to apply to the width of the object.
  * **height:** The function to apply to the height of the object.
  * **alpha:** The function to apply to the alpha (specifically the head_alpha) of the object. This alpha applies to the object and it's children.
  * **time:** How many seconds the animation should take.
* **uiz_animation_setFunction_xywh(instanceid, x, y, width, height):** Specifies what animation functions to use when the object changes positions. See [**animation constants**](animation_constants) for a list of valid values.
  * **instanceid:** The instance id of any uiZ object.
  * **x:** The function to apply to the x position of the object.
  * **y:** The function to apply to the y position of the object.
  * **width:** The function to apply to the width of the object.
  * **height:** The function to apply to the height of the object.
* **uiz_animation_setFunction_xy(instanceid, x, y):** Specifies what animation functions to use when the object changes positions. See [**animation constants**](animation_constants) for a list of valid values.
  * **instanceid:** The instance id of any uiZ object.
  * **x:** The function to apply to the x position of the object.
  * **y:** The function to apply to the y position of the object.
* **uiz_animation_setFunction_wh(instanceid, width, height):** Specifies what animation functions to use when the object changes positions. See [**animation constants**](animation_constants) for a list of valid values.
  * **instanceid:** The instance id of any uiZ object.
  * **width:** The function to apply to the width of the object.
  * **height:** The function to apply to the height of the object.
* **uiz_animation_setFunction_alpha(instanceid, alpha):** Specifies what animation functions to use when the object changes positions. See [**animation constants**](animation_constants) for a list of valid values.
  * **instanceid:** The instance id of any uiZ object.
  * **alpha:** The function to apply to the alpha (specifically the head_alpha) of the object. This alpha applies to the object and it's children.
* **uiz_animation_setFunction_time(instanceid, time):** Specifies how long animation functions should take when the object changes positions.
  * **instanceid:** The instance id of any uiZ object.
  * **time:** How many seconds the animation should take.
* **uiz_animation_updateChildren(instanceid, updateChildren):** Whether uiZ should update the children of the given object when it is being animated. This is enabled by default. You can disable this to get a performance improvement, if you are manually fixing the children anyways.
  * **instanceid:** The instance id of any uiZ object.
  * **updateChildren:** Automatically fix the children when the position of the object given by the instanceid changes it position due to an animation.
* **uiz_animation_capture_newState(instanceid):** This function is used to capture the state of what uiZ should animate your object to. **You normally should not have to call this, it is done automatically by uiZ.** In edge cases, or when experiencing bugs, you may need this function.
  * **instanceid:** The instance id of any uiZ object.

### Custom functions

* **return = uiz_animation_getFunction(factor,graphType):**
  * **return:** A number between 0 and 1 which holds the state of the animation. It is the factor argument with the graphType function applied to it. When factor is 0, this also returns 0. When factor is 1, this also returns 1. Any values in between differ unless using uiz_straight.
  * **factor:** A number between 0 and 1 which says how far the animation has progressed.
  * **graphType:** What animation type should be applied to the factor. See [**animation constants**](animation_constants) for a list of valid values.
* **return = uiz_animation_getFunction_twoWay(factor, graphType_oneWay, graphType_otherWay):** Works much like *uiz_animation_getFunction*, but instead uses two separate animations. Tis function first uses an animation to interpolate between 0 and 1 (factor<.5). After it has done that it will interpolate back to 0 using another animation (factor>.5).
  * **return:** A number between 0 and 1 which holds the state of the animation. It is the factor argument with the graphType function applied to it. When factor is 0, this also returns 0. When factor is .5, this returns 1. When factor is 1, this returns 0. Any values in between differ unless using uiz_straight.
  * **factor:** A number between 0 and 1 which says how far the animation has progressed.
  * **graphType_oneWay:** What animation type should be applied to the factor when it is below 0.5. See [**animation constants**](animation_constants) for a list of valid values.
  * **graphType_otherWay:** What animation type should be applied to the factor when it is above 0.5. See [**animation constants**](animation_constants) for a list of valid values.
* **factor = uiz_animation_revertFunction(animationFactor, graphType):** This function is the reverse of the *uiz_animation_getFunction* function. By giving this function the return value of the *uiz_animation_getFunction* function and the original graphType used, it should return the original factor value. However, **be wary of using this script**. Some functions are very hard to reverse and thus only have approximations. Other functions have problems with float rounding errors. The more simple formulas for which every return value only occurs once work mostly just fine.
  * **return:** A number between 0 and 1 which holds the progression of the animation. It is the factor argument with the inverted graphType function applied to it. When factor is 0, this also returns 0. When factor is 1, this also returns 1. Any values in between differ unless using uiz_straight.
  * **factor:** A number between 0 and 1 which says how far the animation has progressed, with the graphType function applied.
  * **graphType:** What animation type should be applied to the factor. See [**animation constants**](animation_constants) for a list of valid values.
* **factor += uiz_sc(time in seconds):**
Transfers a time in seconds to the amount you need to increase a value per step to increase it's value by 1 after x seconds.
For example, the room_speed is set to 30 meaning it will take 30 steps for one second in real time to go by.
Considering that, it would take a counter exactly 1 second to reach a value of one if that timer would increase by 1/30th every step.
This functions gets that value.
This function is extremely useful for making timers. See the example below
  * **time in seconds:** After how many seconds all output numbers by this function should be 1 if added up together.
* **new_count = uiz_animation_increaseCounter(current_count, animationTime):** An animation counter is a variable that holds the progression of an animation. It is a number between 0 and 1, used as 'factor' for other animation functions. Once the factor passes 1, it will be reset back to 0.
  * **new_count:** a new counter value, to be resupplied to current_count later on.
  * **animationTime:** the time in seconds it takes to get from 0 to 1.
* **graphType = uiz_animation_bakeArgument(animationType, argument):** Used to give one single argument to an animation type if required. Right now, only the uiz_bounce(_xxx) animation types take a single argument.
  * **animationType:** For a list of types see [**animation constants**](animation_constants).
  * **argument:** A real number that has to be positive and whole (so no fractions).

## Examples

### Create an object with an animation

```javascript
testSquare = uiz_c(obj_uiZ_square);//make the object
//set the test square to the desired end position
uiz_position(testSquare, 0, uiz_center, 0, uiz_center);//we use uiz_center here. Because we didn't specify a custom setpointx or y, our square is going to grow from the center as is default behaviour for uiz_center.
uiz_size(testSquare, 0.5, fc, 0.5, fc);//fill half of the display
//setup and start the opening animation.
uiz_animation_setOpeningAnimation(testSquare, uiz_smoothstep, uiz_smoothstep, uiz_smoothstep, 5, false);
//no need to fix here, because setOpeningAnimation already does so for us.
```

result:

<img src="animations/AnExample0.gif">

### Destroy and object with an animation

```javascript
///create event
testSquare = uiz_c(obj_uiZ_square);//make the object
//set the test square to the desired end position
uiz_position(testSquare, 0, uiz_center, 0, uiz_center);
uiz_size(testSquare, 0.5, fc, 0.5, fc);//fill half of the display
uiz_fixgeneralpos(testSquare);
```

```javascript
///space release event
uiz_destroyobject_animation_default(testSquare);
```

After pressing the space bar, this happens:

<img src="animations/AnExample1.gif">

### Moving an object

```javascript
///create event
testSquare = uiz_c(obj_uiZ_square);//make the object
//set the test square to the desired end position
uiz_position(testSquare, 0, uiz_center, 0, uiz_center);
uiz_size(testSquare, 0.5, fc, 0.5, fc);//fill half of the display
uiz_fixgeneralpos(testSquare);
```

```javascript
///space released event
//remember old position
uiz_animation_capture_oldState(testSquare);
//set new position
uiz_position(testSquare, 0, uiz_snapright, 0, uiz_center);//move the object tot he right edge
uiz_size(testSquare, 0.3, fc, 0.7, fc);
//setup animation
uiz_animation_setFunction(testSquare, uiz_smoothstep, uiz_straight, uiz_acceldecel, uiz_smoothstep, uiz_one, 3);
uiz_animation_start(testSquare);
//fix
uiz_fixgeneralpos(testSquare);
```

After pressing the space bar, this happens:

<img src="animations/AnExample2.gif">

*The flickering you may see is due to faulty gif conversion, my pardon.*

### custom timer

Consider the following code:

```javascript
//create:
count = 0 //a counting value
countTime = 5 //seconds
```

```javascript
//step:
count += uiz_sc(countTime)
if count >= 1 then{
  //run some flashy code
}
```

This shows how to use the uiz_sc function to make a time.

### custom property

Consider the following code:

```javascript
//create:
count = 0; //a counting value
countTime = 5; //seconds
animationFunction = uiz_smoothstep; //any of the animation constants
```

```javascript
//step:
count = uiz_animation_increaseCounter(count, countTime);
property = uiz_animation_getFunction(count, animationFunction);
//handle the property here further.
```

This shows how to make use of uiZ tweening in your own code.