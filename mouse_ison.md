# uiz_mouse_ison_(object)

Returns whether the mouse is over a certain object. (only works for the object with the lowest depth, see [**mouse in general**](mouse) and [**depth**](Depth))
Has some variants that also check if a certain button has been pressed.

## Functions

* **isOver = uiz_mouse_isOver(instanceid):** Checks if the mouse is over any uiZ object.
  * **isOver:** A boolean value for if the mouse is hovering over the object or not.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_pressingLeft(instanceid):**
  * **return:** Returns if the mouse is over any uiZ object and is pressing the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_pressingRight(instanceid):**
  * **return:** Returns if the mouse is over any uiZ object and is pressing the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_releasedLeft(instanceid):**
  * **return:** Returns if the mouse is over any uiZ object and has just released the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_releasedRight(instanceid):**
  * **return:** Returns if the mouse is over any uiZ object and has just released the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **isOver = uiz_mouse_isOver_frame(instanceid):** Checks if the mouse is over a [**obj_uiZ_frame**](frame) or [**obj_uiZ_slideframe**](sliderframe) object.
  * **isOver:** A boolean value for if the mouse is hovering over the frame or not. This returns true even when there is another non-frame object in front of the frame.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_frame_leftCheck(instanceid):**
  * **return:** Returns the state of the mouse of a [**obj_uiZ_frame**](frame) or [**obj_uiZ_slideframe**](sliderframe) object. These states are available:
    * **uiz_nomouse:** The mouse is not clicking the frame nor hovering over it.
    * **uiz_mouseover:** The mouse is hovering over the frame but not clicking it.
    * **uiz_mousepressed:** The mouse is hovering over the frame and has just been clicked. (only counts for one single step)
    * **uiz_mouseclick:** The mouse is hovering over the frame and holding the mouse button.
    * **uiz_mousereleased:** The mouse is hovering over the frame and has just been released. (only counts for one single step)
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_frame_pressingLeft(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_frame**](frame) or [**obj_uiZ_slideframe**](sliderframe) object and is pressing the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_frame_pressingRight(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_frame**](frame) or [**obj_uiZ_slideframe**](sliderframe) object and is pressing the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_frame_releasedLeft(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_frame**](frame) or [**obj_uiZ_slideframe**](sliderframe) object and has just released the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_frame_releasedRight(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_frame**](frame) or [**obj_uiZ_slideframe**](sliderframe) object and has just released the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **isOver = uiz_mouse_isOver_canvas(instanceid):** Checks if the mouse is over a [**obj_uiZ_canvas**](canvas) object.
  * **isOver:** A boolean value for if the mouse is hovering over the frame or not. This returns true even when there is another non-frame object in front of the frame.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_canvas_leftCheck(instanceid):**
  * **return:** Returns the state of the mouse of a [**obj_uiZ_canvas**](canvas) object. These states are available:
    * **uiz_nomouse:** The mouse is not clicking the canvas nor hovering over it.
    * **uiz_mouseover:** The mouse is hovering over the canvas but not clicking it.
    * **uiz_mousepressed:** The mouse is hovering over the canvas and has just been clicked. (only counts for one single step)
    * **uiz_mouseclick:** The mouse is hovering over the canvas and holding the mouse button.
    * **uiz_mousereleased:** The mouse is hovering over the canvas and has just been released. (only counts for one single step)
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_canvas_pressingLeft(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_canvas**](canvas) object and is pressing the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_canvas_pressingRight(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_canvas**](canvas) object and is pressing the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_canvas_releasedLeft(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_canvas**](canvas) object and has just released the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_canvas_releasedRight(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_canvas**](canvas) object and has just released the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **isOver = uiz_mouse_isOver_object(instanceid):** Checks if the mouse is over a non frame, canvas or window like object.
  * **isOver:** A boolean value for if the mouse is hovering over the object or not. This returns true even when there is another non-frame object in front of the frame.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_object_leftCheck(instanceid):**
  * **return:** Returns the state of the mouse of a non frame or window like object. These states are available:
    * **uiz_nomouse:** The mouse is not clicking the object nor hovering over it.
    * **uiz_mouseover:** The mouse is hovering over the object but not clicking it.
    * **uiz_mousepressed:** The mouse is hovering over the object and has just been clicked. (only counts for one single step)
    * **uiz_mouseclick:** The mouse is hovering over the object and holding the mouse button.
    * **uiz_mousereleased:** The mouse is hovering over the object and has just been released. (only counts for one single step)
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_object_pressingLeft(instanceid):**
  * **return:** Returns if the mouse is over a non frame or window like object and is pressing the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_object_pressingRight(instanceid):**
  * **return:** Returns if the mouse is over a non frame or window like object and is pressing the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_object_releasedLeft(instanceid):**
  * **return:** Returns if the mouse is over a non frame or window like object and has just released the left mouse button.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_object_releasedRight(instanceid):**
  * **return:** Returns if the mouse is over a non frame or window like object and has just released the right mouse button.
  * **instanceid:** What instance to check the mouse for.

* **isOver = uiz_mouse_isOver_window(instanceid):** Checks if the mouse is over a [**obj_uiZ_window**](windows) object.
  * **isOver:** A boolean value for if the mouse is hovering over the window or not. This returns true even when there is another non-window object in front of the window.
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_window_leftCheck(instanceid):**
  * **return:** Returns the state of the mouse of a [**obj_uiZ_window**](windows) object. These states are available:
    * **uiz_nomouse:** The mouse is not clicking the window nor hovering over it.
    * **uiz_mouseover:** The mouse is hovering over the window but not clicking it.
    * **uiz_mousepressed:** The mouse is hovering over the window and has just been clicked. (only counts for one single step)
    * **uiz_mouseclick:** The mouse is hovering over the window and holding the mouse button.
    * **uiz_mousereleased:** The mouse is hovering over the window and has just been released. (only counts for one single step)
  * **instanceid:** What instance to check the mouse for.

* **return = uiz_mouse_isOver_window_pressingLeft(instanceid):**
  * **return:** Returns if the mouse is over a [**obj_uiZ_window**](windows) object and is pressing the left mouse button.
  * **instanceid:** What instance to check the mouse for.