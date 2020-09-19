# Alpha

In uiZ you can give objects a certain alpha. There are however, multiple ways of setting alpha to an object:

* **head_alpha:** This is the alpha the object gets. The objects children also inherit this alpha. (See [**parenting**](Parent)).
* **image_alpha:** This (built in Game Maker) variable sets the alpha the object is displayed with, but this only applies to the object itself.

All of these alpha's are multiplied with each other:

```javascript
//pseudo code of how alpha is handled in uiZ.
final_head_alpha = parent.final_head_alpha * head_alpha;
final_alpha = final_head_alpha * image_alpha;
```

The head alpha is inherited. This means that if you have a parent with a head alpha of 0.5 that the child's alpha is also multiplied by 0.5. If you then also give the child a head_alpha of 0.5, it's alpha will effectively be 0.25. If you then give the child an image_alpha of 0.5, the child's effective alpha will be 0.125. Setting the image_alpha of the parent to 0.5 will result in the parent's alpha being changed to 0.25 while the child's alpha will not be affected.

## Function

* **uiz_alpha(instanceid, head_alpha, image_alpha):** Use this function to set the alpha of an object. You may need to call uiz_fix, uiz_fixChildren or uiz_redraw to actually calculate new alpha values.
  * **instanceid:** What instance's alpha to change
  * **head_alpha:** What the head alpha of the object should be. Children also inherit this alpha.
  * **image_alpha:** What the image alpha of the object should be. Children **dont** inherit this alpha.
