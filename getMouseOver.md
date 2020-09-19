# uiz_getMouseOver(instanceid)

* **mouseState = uiz_getMouseOver(instanceid):** Use this function to get the state of the mouse compared to a uiZ object.
  * **mouseState:** What state the mouse is in on a uiZ object. This can be:
    * A mouseState of **uiz_nomouse**=0 means no interaction between the mouse or the instance.
    * A mouseState of **uiz_mouseover**=1 means the mouse is hovering over the instance.
    * A mouseState of **uiz_mouseclick**=2 means the mouse is hovering over the instance and the left mouse button is being held.
    * A mouseState of **uiz_mousepressed**=3 means the mouse is hovering over the instance and the left mouse button has just been pressed.
    * A mouseState of **uiz_mousereleased**=4 means the mouse is hovering over the instance and the left mouse button has just been released.
  * **instanceid:** What instance to check the mouse state on.
