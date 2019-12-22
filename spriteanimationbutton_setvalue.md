
<p><b>uiz_spriteanimationbutton_setvalue(instance id,linearvalue,tovalue,update)
</b><br>
Takes a spriteanimationbutton and sets the value of that button, with ability to have to set it somewhere in the middle of an animation.<br>
0-instance id: The instance id of a spriteanimationbutton.<br>
1-linearvalue: A value from 0 to 1 showing how far the button should be in it's animation. Set to 0 if you want the entire animation to be ran and set to 1 if you want no animation.<br>
2-tovalue: The new value that should be used and that the animation has to work to. Making this -1 will use whatever the button is doing at that moment.<br>
3-update: Whether to send out an "update" signal. Setting this to false doesn't set update=true, while setting this to true does.<br>
</p>

</BODY>
</HTML>



