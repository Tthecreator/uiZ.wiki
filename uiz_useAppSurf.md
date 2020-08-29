# uiz_useAppSurf(enabled)

UiZ can use the application surface internally to use up less VRAM. This is enabled by default.

If you aren't using the application surface, or need to use the application surface for other purposes, you need to disable the use of the application surface by uiZ.

* **uiz_useAppSurf(enabled):** Allow or disallow uiZ to reuse the application surface in the draw GUI event.
  * **enabled:** A boolean on whether to enable the use of the application surface to save VRAM.
  