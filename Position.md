# Positioning and sizing

To define the position of an object you need to set two things: the position and the size. A position is not just a pixel value, but can be of a certain type like fc, dp, uiz_center or uiz_fill. After selecting a position, you can set a size which can also have a type like px, fc or dp. What these types mean is defined below. Note that for some types of position, the size cannot be changed. For example, if you use a position called "uiz_fill" then the size is going to fill up the screen (or the [**parent**](Parent)).

To set the position, you can either set some variables, or you can use functions to set those variables. (The latter is recommended as it leads to cleaner code and has GM autocomplete support when writing code.)

Another integral part of the positioning system about [**inner margins and boundaries is placed on a separate page**](margins_and_boundaries). These mostly focus on the changes to an object that affect it's children's position. However, the "outer margin" section on the page does affect the positioning of that object itself.

## Position variables

<details>
 <summary>Position variables</summary>

* **posinframex:** Defines the horizontal position type of an object. Scroll down for position constants.
* **posinframey:** Defines the vertical position type of an object. Scroll down for position constants.
* **posvalx:** A number defining the horizontal position of the object. What this means exactly (if it means anything at all) depends on the used posinframex value.
* **posvaly:** A number defining the vertical position of the object. What this means exactly (if it means anything at all) depends on the used posinframey value.
* **posvalwtype:** What type of width the object should have. May not be necessary to set for some posinframex values. Scroll down for size constants.
* **posvalytype:** What type of height the object should have. May not be necessary to set for some posinframey values. Scroll down for size constants.
* **posvalw:** A number defining the width of the object. What this means exactly (if it means anything at all) depends on the used posvalwtype value.
* **posvalh:** A number defining the width of the object. What this means exactly (if it means anything at all) depends on the used posvalhtype value.
* **setpointx:** Defines how a object is places around it's position. By defining a position with posinframex and posvalx, there are multiple ways to map that point onto the actual object. Does the position refer to the left side of the object? The middle? Or the right? You can set this with setpointx. By default this is set to uiz_auto, in which case this value is automatically picked depending on posinframex. You can set this manually to uiz_left, uiz_middle or uiz_right.
* **setpointy:** Defines how a object is places around it's position. By defining a position with posinframey and posvaly, there are multiple ways to map that point onto the actual object. Does the position refer to the top side of the object? The middle? Or the bottom? You can set this with setpointy. By default this is set to uiz_auto, in which case this value is automatically picked depending on posinframex. You can set this manually to uiz_top, uiz_middle or uiz_bottom.

</details>

## Positioning

To position your object you can use these functions:

* **uiz_position(instanceid, posX, posXType, posY, posYType):** Sets the position of an object in both the x and y direction.
  * **instanceid:** The id of any created uiZ object that you want to position.
  * **posX:** A number defining the horizontal position of the object. What this means exactly (if it means anything at all) depends on the used posinframex value.
  * **posXType:** Defines the horizontal position type of an object. Scroll down for position constants.
  * **posY:** A number defining the vertical position of the object. What this means exactly (if it means anything at all) depends on the used posinframey value.
  * **posYType:** Defines the vertical position type of an object. Scroll down for position constants.

* **uiz_position_t(instanceid, posXType, posYType):** Sets the position of an object in both the x and y direction but leaves out the posX and posY arguments. This is useful if you want to use constants like uiz_fill, which ignore this value.
  * **instanceid:** The id of any created uiZ object that you want to position.
  * **posXType:** Defines the horizontal position type of an object. Scroll down for position constants.
  * **posYType:** Defines the vertical position type of an object. Scroll down for position constants.

* **uiz_position_x(instanceid, posX, posXType, posY, posYType):** Sets the position of an object in the x direction.
  * **instanceid:** The id of any created uiZ object that you want to position.
  * **posX:** A number defining the horizontal position of the object. What this means exactly (if it means anything at all) depends on the used posinframex value.
  * **posXType:** Defines the horizontal position type of an object. Scroll down for position constants.

* **uiz_position_y(instanceid, posX, posXType, posY, posYType):** Sets the position of an object in the y direction.
  * **instanceid:** The id of any created uiZ object that you want to position.
  * **posY:** A number defining the vertical position of the object. What this means exactly (if it means anything at all) depends on the used posinframey value.
  * **posYType:** Defines the vertical position type of an object. Scroll down for position constants.

### Positioning constants

<table border="1">
   <tr>
      <th><b>Variable Type</b></th>
      <th><b>Default "set point"</b></th>
      <th><b>uses position variables</b></th>
      <th><b>uses size variables</b></th>
      <th><b>Explanation</b></th>
   </tr>
   <tr>
      <td>uiz_snapleft</td>
      <td>uiz_left</td>
      <td>no</td>
      <td>yes</td>
      <td>
        Places the object on the left side of the parent (or the screen, if the parent is not set).<br>
        Only has effect on the x coordinates.<br>
        <b>NOT the same as uiz_left</b><br>
      </td>
   </tr>
   <tr>
      <td>uiz_snapright</td>
      <td>uiz_right</td>
      <td>no</td>
      <td>yes</td>
      <td>
        Places the object on the right side of the parent (or the screen, if the parent is not set).<br>
        Only has effect on the x coordinates.<br>
        <b>NOT the same as uiz_right</b><br>
      </td>
   </tr>
   <tr>
      <td>uiz_snaptop</td>
      <td>uiz_top</td>
      <td>no</td>
      <td>yes</td>
      <td>
        Places the object on the top side of the parent (or the screen, if the parent is not set).<br>
        Only has effect on the y coordinates.<br>
        <b>NOT the same as uiz_top</b><br>
      </td>
   </tr>
   <tr>
      <td>uiz_snapbottom</td>
      <td>uiz_bottom</td>
      <td>no</td>
      <td>yes</td>
      <td>
        Places the object on the bottom side of the parent (or the screen, if the parent is not set).<br>
        Only has effect on the y coordinates.<br>
        <b>NOT the same as uiz_bottom</b><br>
      </td>
   </tr>
   <tr>
      <td>uiz_center</td>
      <td>uiz_middle, uiz_middle</td>
      <td>no</td>
      <td>yes</td>
      <td>
        Places the object in the middle of the parent (or the screen, if the parent is not set).<br>
        <b>NOT the same as uiz_middle</b><br>
      </td>
   </tr>
   <tr>
      <td>uiz_fill</td>
      <td>setpoint has no effect on uiz_fill</td>
      <td>no</td>
      <td>no</td>
      <td>
        Fills the object in parent (or the screen, if the parent is not set).<br>
        The object will have the same size as the inner boundaries of the parent.
      </td>
   </tr>
   <tr>
      <td>px</td>
      <td>uiz_left, uiz_top</td>
      <td>yes</td>
      <td>yes</td>
      <td>
        Places the object an amount of pixels from the left or top edge of the parent.<br>
        Stands for "pixel".<br>
        A value of 100 px will mean the position will be 100 pixels to the right from the left/top side of the parent.  <br>
        A value of 0 px will mean the position will be on the left/top side of the parent.
      </td>
   </tr>
   <tr>
      <td>fc</td>
      <td>uiz_left, uiz_top</td>
      <td>yes</td>
      <td>yes</td>
      <td>
        Places the object relative to the size of the parent.<br>
        Stands for "factor".<br>
        The value is calculated like so: position = (parent inner width or height)*(given fc value). When this is used for horizontal positioning, the width is used. If this is used for vertical position, the height is used.<br>
        A value of 1 fc will mean the position will be on the right/bottom side of the parent<br>
        A value of 0 fc will mean the position will be on the left/top side of the parent.<br>
        A value of 0.5 fc will mean the position will be in the middle of the parent.<br>
        Must be 0 or higher, and 1 or lower. (0 &lt;= posval &lt;= 1)<br>
      </td>
   </tr>
   <tr>
      <td>fcx</td>
      <td>uiz_left, uiz_top</td>
      <td>yes</td>
      <td>yes</td>
      <td>
        Places the object relative to the width of the parent.<br>
        Stands for "factor-x".<br>
        The value is calculated like so: position = (parent inner width)*(given fc value). The difference between the normal fc and fcx is that fcx <b>always</b> uses the width of the parent, even when selecting the height. What you can do with this for example is making an object with a certain ratio.<br>
        When using this value for horizontal positioning, it is functionally the same as the normal fc type.
      </td>
   </tr>
   <tr>
      <td>fcy</td>
      <td>uiz_left, uiz_top</td>
      <td>yes</td>
      <td>yes</td>
      <td>
        Places the object relative to the height of the parent.<br>
        Stands for "factor-y".<br>
        The value is calculated like so: position = (parent inner height)*(given fc value). The difference between the normal fc and fcx is that fcx <b>always</b> uses the height of the parent, even when selecting the width. What you can do with this for example is making an object with a certain ratio.<br>
        When using this value for horizontal positioning, it is functionally the same as the normal fc type.
      </td>
   </tr>
   <tr>
      <td>fcm</td>
      <td>uiz_left, uiz_top</td>
      <td>yes</td>
      <td>yes</td>
      <td>
        Places the object relative to the width and height of the parent.  
        Stands for "factor-mean".<br>
        About the same as fc, but takes the average between the width and height of the object's parent.<br>
        Must be 0 or higher, and 1 or lower. (0 &lt;= posval &lt;= 1)<br>
        Calculated using: "x or y = mean((given fcm value) * (parent inner width), (given fcm value) * (parent inner height));"
      </td>
   </tr>
   <tr>
      <td>dp</td>
      <td>uiz_left, uiz_top</td>
      <td>yes</td>
      <td>yes</td>
      <td>
        Places the object relative to the display density.<br>
        Short for "density pixels".<br>
        2 displays may both have a resolution of 1920x1080, but one may be 5 inch in diameter and the other 27 inch. Dp tries to make distances the same as they appear in the physical world. One dp should roughly equal one inch in real life<br>
        This is very useful for making scalable, mobile-friendly and flexible ui that looks good on every type of display.<br><br>
        <i>It must be noted that not every dp value is reported properly, on some platforms the dpi might be unknown and set to something default. Other times the user may have changed their device's settings in such a way that the dp value is also reported incorrectly. This shouldn't scare you from using dp though, as it is a good approximation in the vast amount of cases.</i>
      </td>
   </tr>
   <tr>
      <td>uiz_static</td>
      <td>uiz_left, uiz_top</td>
      <td>no</td>
      <td>yes</td>
      <td>
        Doesn't do anything, allows you to specify your own x and y values without uiZ overwriting them.<br>
        This mode is quite a technical one and requires more in depth knowledge before being usable. In general, you should never have to use this mode unless you are putting this framework to it's limits.<br>
        Once this mode is selected, manually set the x and y variables (yes the gm built in ones) to position your object inside the parent.
      </td>
   </tr>
   <tr>
      <th><b>Variable Type</b></th>
      <th><b>Default "set point"</b></th>
      <th><b>uses position variables</b></th>
      <th><b>uses size variables</b></th>
      <th><b>Explanation</b></th>
   </tr>
</table>

## Sizing

Once you have set a position for your object, it is time to give it a size. However, for some types of position the sizing is disabled. (Consider uiz_fill for example). To see if you need to size your object, check if your positioning mode has a "yes" in the "uses size variables" column in the "positioning constants" table above.

The following functions are available to size your object:

* **uiz_size(instanceid, width, widthType, height, heightType):** Sets the width and height of an object.
  * **instanceid:** The id of any created uiZ object that you want to size.
  * **width:** A number defining the width of the object. What this means exactly depends on the used widthType value.
  * **widthType:** Defines the horizontal size type of an object. Scroll down for sizing constants.
  * **height:** A number defining the width of the object. What this means exactly depends on the used widthType value.
  * **heightType:** Defines the horizontal size type of an object. Scroll down for sizing constants.

* **uiz_size_w(instanceid, width, widthType):** Sets the width of an object.
  * **instanceid:** The id of any created uiZ object that you want to size.
  * **width:** A number defining the width of the object. What this means exactly depends on the used widthType value.
  * **widthType:** Defines the horizontal size type of an object. Scroll down for sizing constants.

* **uiz_size_h(instanceid, height, heightType):** Sets the height of an object.
  * **instanceid:** The id of any created uiZ object that you want to size.
  * **height:** A number defining the width of the object. What this means exactly depends on the used widthType value.
  * **heightType:** Defines the horizontal size type of an object. Scroll down for sizing constants.

### Sizing constants

<table border="1">
<tr>
      <th><b>Variable Type</b></th>
      <th><b>Explanation</b></th>
   </tr>
<tr>
   <td>px</td>
   <td>
      Set the size of the object to an amount in pixels.<br>
      Stands for "pixel".<br>
      A value of 100 px will mean that the object will be 100px wide.<br>
      A value of 10 px will mean the size will be 10.<br>
   </td>
</tr>
<tr>
   <td>pxmin</td>
   <td>
      Set the size of the object to the size of its parent minus an amount in pixels.<br>
      Stands for "pixel minus".<br>
      A value of 0 px will mean the size will be as big as its parent.<br>
      A value of 100 px will mean the size will 100 pixels smaller than its parent.<br>
      Must be 0 or higher and lower that the parents width/height. (0&lt; posval &lt;= parent width/height)<br>
   </td>
</tr>
<tr>
   <td>dp</td>
   <td>
      Sizes the object relative to the display density.<br>
      Short for "density pixels".<br>
      2 displays may both have a resolution of 1920x1080, but one may be 5 inch in diameter and the other 27 inch. Dp tries to make distances the same as they appear in the physical world. One dp should roughly equal one inch in real life<br>
      This is very useful for making scalable, mobile-friendly and flexible ui that looks good on every type of display.<br><br>
      <i>It must be noted that not every dp value is reported properly, on some platforms the dpi might be unknown and set to something default. Other times the user may have changed their device's settings in such a way that the dp value is also reported incorrectly. This shouldn't scare you from using dp though, as it is a good approximation in the vast amount of cases.</i>
   </td>
</tr>
<tr>
   <td>dpmin</td>
   <td>
      Set the size of the object to the size of its parent minus a relative value to the display density.<br>
      Short for "density pixels minus".<br>
      A value of 0 dp will mean the size will be as big as its parent.<br>
      A value of 10 dp will mean the size will roughly 10 inches smaller than its parent.<br>
      See "dp" for more information.
   </td>
</tr>
<tr>
   <td>fc</td>
   <td>
      Set the size of the object relative to the size of the parent.<br>
      Stands for "factor".<br>
      The size is calculated like so: position = (parent inner width or height)*(given fc value). When this is used for horizontal positioning, the width is used. If this is used for vertical position, the height is used.<br>
      A value of 1 fc will mean the object will be as big as its parent.<br>
      A value of 0.5 fc will mean the object will be half as big as its parent.<br>
      Must be 0 or higher, and 1 or lower. (0 &lt;= posval &lt;= 1)<br>
   </td>
</tr>
<tr>
   <td>fcx</td>
   <td>
      Sets the size of the object relative to the width of the parent.<br>
      Stands for "factor-x".<br>
      About the same as fc, but forces the use of the width of the object.<br>
      The value is calculated like so: position = (parent inner width)*(given fc value). The difference between the normal fc and fcx is that fcx <b>always</b> uses the width of the parent, even when selecting the height. What you can do with this for example is making an object with a certain ratio.<br>
      When using this value for horizontal positioning, it is functionally the same as the normal fc type.<br>
   </td>
</tr>
<tr>
   <td>fcy</td>
   <td>
      Sets the size of the object relative to the height of the parent.<br>
      Stands for "factor-y".<br>
      About the same as fc, but forces the use of the height of the object.<br>
      The value is calculated like so: position = (parent inner height)*(given fc value). The difference between the normal fc and fcy is that fcy <b>always</b> uses the height of the parent, even when selecting the width. What you can do with this for example is making an object with a certain ratio.<br>
      When using this value for vertical positioning, it is functionally the same as the normal fc type.<br>
   </td>
</tr>
<tr>
   <td>fcm</td>
   <td>
      Sets the size of the object relative to the width and height of the parent.<br>
      Stands for "factor-mean".<br>
      About the same as fc, but takes the average between the width and height of the object's parent.<br>
      Must be 0 or higher, and 1 or lower. (0 &lt;= posval &lt;= 1)<br>
      Calculated using: "width or height = mean((given fcm value) * (parent inner width), (given fcm value) * (parent inner height));"
   </td>
</tr>
<tr>
   <td>fcmin</td>
   <td>
      Set the size of the object relative to the width and height of the parent.<br>
      Stands for "factor-minimum".<br>
      This checks whether the parent's inner width or height is the smallest, and uses that value to perform a factor operation. Either fcx or fcy is executed (fcx when the parent's inner width is the smallest or fcy when the parent's inner height is the smallest).<br>
   </td>
</tr>
<tr>
   <td>fcmax</td>
   <td>
      Set the size of the object relative to the width and height of the parent.<br>
      Stands for "factor-maximum".<br>
      This checks whether the parent's inner width or height is the largest, and uses that value to perform a factor operation. Either fcx or fcy is executed (fcx when the parent's inner width is the largest or fcy when the parent's inner height is the largest).<br>
   </td>
</tr>
<tr>
      <th><b>Variable Type</b></th>
      <th><b>Explanation</b></th>
   </tr>
</table>

## set point

When choosing a position (let's consider x = 100px and y = 100px), you define a single point. However, the object you are trying to place is not a single point (unless it's size is 1x1px of course). Let's say you want a button at (100px, 100px) then what does that actually mean? Do you want the position to define where the top-left of the button should go? Do you want to define where the middle of the button should go? UiZ has something it calls a "set point". This is a point on your object which is mapped to the chosen position.

Normally, you don't actually have to worry about the set point. By default, it is set to uiz_auto meaning that the position type defines what set point to use. Look at the "Default set point" column in the "positioning constants" table above.

For the set point, you can use these functions:

* **uiz_setPoint(instanceid, x, y):**
  * **instanceid:** what object's set point you want to change
  * **x:** The horizontal component of the set point. Please see the "set point constants" table below.
  * **y:** The vertical component of the set point. Please see the "set point constants" table below.
* **uiz_setPoint_x(instanceid, x):**
  * **instanceid:** what object's set point you want to change
  * **x:** The horizontal component of the set point. Please see the "set point constants" table below.
* **uiz_setPoint_y(instanceid, y):**
  * **instanceid:** what object's set point you want to change
  * **y:** The vertical component of the set point. Please see the "set point constants" table below.
  

### set point constants

<table border="1">
<tr>
      <th><b>Constant</b></th>
      <th><b>Applicable to</b></th>
      <th><b>Internal value</b></th>
      <th><b>Explanation</b></th>
   </tr>
   <tr>
   <td>uiz_auto</td>
   <td>x, y</td>
   <td>-1</td>
   <td>The mode chosen is defined by the position type. Look at the "Default set point" column in the "positioning constants" table above.</td>
   </tr>
   <tr>
   <td>uiz_middle</td>
   <td>x, y</td>
   <td>0.5</td>
   <td>The center of your object is mapped to the position of your object.<br>
   <b>Not to be confused with uiz_center!</b></td>
   </tr>
   <tr>
   <td>uiz_left</td>
   <td>x</td>
   <td>0</td>
   <td>The left edge of your object is mapped to the horizontal position of your object.</td>
   </tr>
   <tr>
   <td>uiz_right</td>
   <td>x</td>
   <td>1</td>
   <td>The right edge of your object is mapped to the horizontal position of your object.</td>
   </tr>
   <tr>
   <td>uiz_top</td>
   <td>y</td>
   <td>0</td>
   <td>The top edge of your object is mapped to the vertical position of your object.</td>
   </tr>
   <tr>
   <td>uiz_bottom</td>
   <td>y</td>
   <td>1</td>
   <td>The bottom edge of your object is mapped to the vertical position of your object.</td>
   </tr>
</table>

Alternatively, you can use any value between 0 or 1 to select any arbitrary point on your object.

