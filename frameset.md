
<p><b>framesets
</b><br>
Framesets are flexible structures in uiz that allow you to have a structured ui.<br>
If you are familiar with framesets from languages from html, this can create about the same result, but in game maker you are working with functions instead of tags.<br>
A frameset is a collection of frames that have been placed in a certain structure which is made with "divisions".<br>
A divisions is a "cut" in a frame, which divides it up into multiple smaller frames. Divisions are either "horizontal" or "vertical"<br>
A divisions can exist out of multiple "cuts", and for example chopping one frame up into 3 frames for example.<br>
<br>
Every time you create a division, an anchor is placed, and all new frames will be the child of this "anchor".<br>
An anchor is just a "in between object" which allows the uiz code to identify where divisions took place.<br>
The anchor specifies the size of the frames it contains. If a frame is divided into 3 different parts that should all be the same size, the anchor remembers that these 3 parts should have the same size.<br>
Anchors are also often needed in certain functions as arguments, <br>
but NEVER call uiz_framedivision horizontal/vertical on a anchor, this needs to be done on a frame inside a frameset, or on the frameset object itself.<br>
You also have to use the anchors to get the ids of the new frames, for which you can use the frameat array with 0 being the left most cell.
<br>
Unlike other objects, a frameset is a structure and will always fill the entirety of its parent. So if you only want it to be a small part of the parent, you'd have to make a frame first.<br>
<br>
For structures, there is another usable constant next to px,dp and fc: the "xtra" constant.<br>
Any frame sized to xtra will be processed in the end when fixing the frames, and will be assigned any left space.<br>
Multiple frames can have this constant assigned, in which case any space will be divided according to the value coming alongside with xtra.<br>
If you have two frames, one sized 1 xtra and the other 2 xtra, then the second frame will have twice as much space as the first frame.<br>
The size of xtra is calculated using "(how many xtra)/(total amount of xtras)*(the amount of space left)"<br>
In the example above, for the first frame this would be: (1/3)*size left.<br>
</p>
<p><b>Code example:
</b><br>
frameset=uiz_frameset_create()//creating the frameset<br>
//"chop" the frame in pieces and make sure that the left frame is always 1 dp wide, the right frame always 0.1 fc wide and the middle frame whatever is left<br>
anchor_1=uiz_framedivisionhorizontal(frameset,1,dp,1,xtra,0.1,fc)<br>
Frame_left=anchor_1.frameat[0]//the id of a frame.<br>
Frame_middle=anchor_1.frameat[1]//the id of a frame.<br>
Frame_right=anchor_1.frameat[2]//the id of a frame.<br>
//We can now use these frames:<br>
grad=uiz_c(obj_uiZ_gradientsquare)<br>
uiz_setparent(grad,Frame_middle)<br>
grad.posinframex=uiz_fill;<br>
grad.posinframey=uiz_fill;<br>
//don't forget to fix;<br>
uiz_fixgeneralpos(frameset);<br>
uiz_fixgeneralpos(grad).
</p>

