# Type cursor

UiZ has a built in drawing system for a type cursor. A type cursor is a little vertical line "|" that appears at whatever position the user is typing. Only one can exist at a time. The type cursor is not bound to a single object. This means that no constant updating and redrawing of objects is needed when the type cursor is displayed. The downside is that occlusions don't always work perfectly.

## Functions

* **uiz_typecursor_register(x1, y1, x2, y2, color, cursorWidth):** Starts drawing the type cursor at the given position.
  * **x1:** The left position of the type cursor.
  * **y1:** The top position of the type cursor.
  * **x2:** The right position of the type cursor.
  * **y2:** The bottom position of the type cursor.
  * **color[c_black]:** What color the type cursor should have.
  * **cursorWidth[3]:** What width the type cursor should have.

* **uiz_typecursor_deregister():** Stops drawing the type cursor.

* **uiz_typecursor_setalpha(alpha):** Sets the transparency of the type cursor.
  * **alpha:** What alpha the type cursor should have.
