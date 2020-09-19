# uiz_getTextLines_contained_

These scripts handle multi line strings, unlike [**uiz_getText_contained_**](gettext_contained) which only handles a single line.
It puts newlines at places where the string would normally exceed the given width limit. These scripts don't have a font parameter. If you need to set a font, use draw_set_font.

## Functions

* **return = uiz_getTextLines_contained(string, width, height):** Returns string contained in the width and height. Anytime your string draws beyond the given width, a newline character is inserted. If possible, the newline character is placed at a desirable position like after a " ", "-", "_", "/", "\", "(" or ")" character. Any line of text beyond the height is removed from the string.
  * **return:** The returned string which is withing the given width or height limit.
  * **string:** What string should be contained in the given width or height
  * **width:** How wide your string may be.
  * **height:** How high your string may be.

* **return = uiz_getTextLines_contained_infY(string, width):** Returns string contained in the width. The height is not contained. Anytime your string draws beyond the given width, a newline character is inserted. If possible, the newline character is placed at a desirable position like after a " ", "-", "_", "/", "\", "(" or ")" character.
  * **return:** The returned string which is withing the given width or height limit.
  * **string:** What string should be contained in the given width or height
  * **width:** How wide your string may be.
  