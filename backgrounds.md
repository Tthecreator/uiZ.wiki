# Backgrounds

In UI, you might want to apply a certain style to your widgets/objects. Your checkbox might have the same border as your string input box. To make this happen uiZ utilizes a concept called "backgrounds". A background is just a standard template on which the rest of the object can be drawn.

<p><b>What does "Object background & stitching"?</b><br>
Great question!,<br>
In short it's just a collection of scripts and other code running on multiple objects within uiz to give these items a "background".<br>
This could be just a simple square, or a sprite or something.<br>
There are also methods which combine different parts of sprites together to create the desired effect.<br>
Here are some different types of object backgrounds, applied to a stringbox.<br>
<img src="objects/backgrounds1.png">
</p>
<p><b>Stitching</b>
"Stitching" refers to the "stitching of sprites".<br>
For example, a button might have seem like one single image, but it is in fact build up out of several sprites.<br>
<img src="objects/backgrounds2.png"><br>
When these different  sprites are being combined into one sprite, that is called "stitching" in uiz.<br>
<p/>
<p><br>Available background and stitching modes:</b>
Uiz comes with a few modes:<br>
<b>uiz_back_square</b><br>
Only uses the color values and just draws a unrounded square using those colors.<br>
Margins make the square smaller.<br>
<br>
<b>uiz_back_square_outlined</b><br>
Alike uiz_back_square, but this one has a single pixel black outline.<br>
<br>
<b>uiz_back_spritestitch_horizontal</b>: 
Uses the sprite and color values.<br>
Will stitch together a sprite which exists out of 3 parts: A left, middle and right part.<br>
The sprite can be defined in 3 ways: <br>
-As just one normal sprite existing out of 3 subimages which never changes color when the mouse goes over it.<br>
-As 3(or 4) separate sprites (a normal, over, in or rarely an out.) existing out of 3 subimages. This way the sprite changes when the mouse interacts with an object.<br>
-As 1 sprite containing either 9 or 12 subimages. This way of defining your sprite will require you to set sprite_over, sprite_in (and sprite_over) to "-1" . Once setup, subimages 0-2 will normally be used. <br>
When the mouse hovers over the object subimages 3-5 will be used. <br>
And when the mouse clicks the object, or the object is activated subimages 6-8 will be used.<br>
Optionally 9-12 can be used for some objects who need it.<br>
The sprites on the left and right will be drawn, but might be scaled to fit the object.<br>
The middle part will scale accordingly to sprite_texturemode which can be either "uiz_texturemode_fill", "uiz_texturemode_fill_edgeless", "uiz_texturemode_tile" or "uiz_texturemode_tilefit".<br>
When there isn't enough space to draw the sprites, the 2 sides will be drawn partially.<br><br>
<b>uiz_back_spritestitch_vertical</b>: 
The same as uiz_back_spritestitch_horizontal, but then rotated 90 degrees.<br>
It is worth to not that requires a sprite that is horizontal. Meaning that you can give this mode the exact same sprite as on the horizontal spritestitch variant.<br>
<br>
<b>uiz_back_spritestitch_specialmargins</b>: 
Almoast the same as uiz_back_spritestitch, but this allows you to have corners that are of different size than only the given margins that are needed for the other spritestitch functions.<br>
The edges must still be as wide as the margins and the rest of your border.<br>
You will need to define the size of your corners. You can do this by going into your sprite, pressing "Modify Mask" and click "Manual" on the Bounding Box. 
<br>Now browse to image 6 which should be the bottom-right corner, put on the top right of your sprite.<br>
Leave the Left and Top values to 0 but change the Right and Bottom values is such a way that The bounding box is inside the corner,<br>
but not on the border of the corner itself. Like this:<br>
<img src="objects/back_circlestitch_specialmargins.png">
<br>
<b>uiz_back_spritestitch</b>: 
This mode looks whether uiz_back_spritestitch_horizontal or uiz_back_spritestitch_vertical is better to use, and calls that function.<br>
<br>
<b>uiz_back_sprite</b>: 
Just draws a sprite, but sprite_texturemode still has effect on this background.<br>
<br>
<b>uiz_back_circlestitch</b>: <br>
Utilizes all background variables. (sprite_, color_, margin_, _texturemode)<br>
This mode starts out by drawing one background sprite in the middle, and then places other sprites around that, including different sprites in the corners.<br>
This way objects can have nice rounded corners and nicely textured corners.<br>
A sprite should be build up in this way:<br>
-image 0: the top bar.<br>
-image 1: the right bar.<br>
-image 2: the bottom bar.<br>
-image 4: the left-top corner.<br>
-image 5: the right-top corner.<br>
-image 6: the right-bottom corner.<br>
-image 7: the left-bottom corner.<br>
-image 8: the background image.<br>
<br>
Your sprite may be of any size, but it is recommended to keep this sprite around 32x32. <br>Also, because the sprite must contain both horizontal and vertical images, a lot of space will be left empty. (Just look at spr_uiZ_border and spr_uiZ_border1 to get an idea of how the sprite works.)<br> 
Another thing you mustn't forget is to set margin_in correctly. If the border should only be 4 pixels wide,<br> you will have to set margin_normal, or any other margin_ variable correctly.<br>
One flaw that _back_circlestitch has is that the edges of your window need to have the same size as the border of your window. What that means is that if the thinkness of your border is 4 pixels, the edge sprites must be the exact corner and also 4 px wide. If you do want a border that extends further then you will have to use _back_circlestitch_specialmargins, as shown below with the top two rows using back_circlestitch and the bottom row using _back_circlestitch_specialmargins.<br>
<img src="objects/circlestitch.png">
<b>uiz_back_circlestitch_specialmargins</b>: <br>
Like uiz_back_circlestitch, but will allow you to have the corner piece be a custom size, as demonstrated in the picture above.<br>
The margin_normal/over/in/out values still need to refer to the thickness of your border.<br>
However, you are required to set a custom bounding box to your sprite. This can be done seperately for the x and y if you want and you can use this formula:<br>
bounding_box=width_or_height_of_your_sprite - thickness_of_border - 1;<br>
Here is a visual representation of the formula:<br>
<img src="objects/circlestitch_specialmargins.png">
You then have to apply that formula to your sprite by going into your sprite, then clicking "Modify Mask", and then:<br>
-Set "Bounding Box" to "Manual";<br>
-Set Right and Bottom to the calculated value;<br>
-Setting the Shape to Rectangle.<br>
If you have taken those steps then you should be able to see something like this (try setting "Show" to 6):<br>
<img src="objects/back_circlestitch_specialmargins.png"><br>
<b>uiz_back_circlestitch_horizontal</b>: <br>
This does almost the same as the normal uiz_back_circlestitch, but then it doensn't draw any corners or top or bottom pieces.<br>
Margins around those areas are also ignored.<br>
<br>
<b>uiz_back_spritestitch_4way</b>: <br>
Utilizes the sprite_ and color_ variables.<br>
This takes a sprite containing 1 subimage and draws it into one square by rotating and drawing the sprite 4 times.
A sprite should be build up in this way:<br>
-image 0: the bottom-right piece.<br>
<b>uiz_back_spritestitch_4way</b>: <br>
Utilizes the sprite_, sprite_texturemode and color_ variables.<br>
This takes a sprite containing 1 subimage and draws it into one square by rotating and drawing the sprite 4 times.<br>
But when the sprite isn't a perfect square, the proportion of the corner pieces is kept 1:1 and the corners are connected through another sprite (subimage 1) which will draw accordingly to the sprite_texturemode .<br>
sprite_texturemode doesn't affect the corners.<br>
A sprite should be build up in this way:<br>
-image 0: the bottom-right piece. (Will be rotated)<br>
-image 1: the top straight piece.<br>
-image 2: the left straight piece.<br>
The sprite should also be a square. (The width and height should be the same)
</p>


<p><b>Variables</b><br>
There are quite a few variables to control objects backgrounds and sprite stitching, but a lot of them are quite the same.<br>
<br>
<b>Basics:</b>
-texturescript[uiz_back_circlestitch]: This should be a reference to a game maker script. <br>You can use one of the build in uiz_back_ methods as shown above, or you can even create your own script.<br> Just make a new script and you can now use all the uiZ object variables and your background is automatically contained(see "Containment in general"). <br>
There is also a texturescript_over, _in and _out for the different mouse states. These are -1 by default meaning that the value of "texturescript' will be used.<br>
-sprite_texturemode[uiz_texturemode_fill]: This can be either uiz_texturemode_fill, _tile or _tilefit.<br>
This always says something about the middle part of the sprite, but not about the border if border_texturemode is not set to -1.
Fill will strech out the sprite. <br>
Tile will repeat the sprite where every pixel on the sprite will be a pixel on your screen.<br>
Tilefit will repeat the sprite, but it will make sure that no halves of sprites are used as can occur with the normal tile.<br>
-border_texturemode[-1]: This can be either uiz_texturemode_fill, _tile or _tilefit.<br>
Can also be -1 meaning that the texturemode of sprite_texturemode will be used.<br>
Functions:<br>
-uiz_background_texturescript(instanceid,script)<br>
-uiz_background_texturescript_ext(instanceid,normal,over,in,out)<br>
-uiz_background_texturemode(instanceid,sprite[uiz_texturemode_fill],[border[-1]])<br>
<br>
<b>Normal:</b>
These variables are used when the mouse isn't interacting with the object in any way.<br>
These values are also used when non normal values haven't been specified (e.g. are "-1").<br>
-sprite_normal[spr_uiZ_border1]: What sprite to use.<br>
-color_normal[c_white]: What color the background should be.<br>
Can either be used as a plain color, or used to blend an image.<br>
-margin_normal[5]: This variable is required by some texturescripts. Its use can differ from texture script, but mostly refers to the size of your sprite or border.<br> Most objects obey this variable by making sure not to draw anything else outside the margin.<br>
Functions:<br>
-uiz_background_normal(instanceid,sprite,color,margin)<br>
<br>
<b>Over:</b>
A set of variables doing the same thing as their normal counterparts, but these values are used instead of the normal ones when the mouse hovers over the object.<br>
Also, when making any of these values -1, the normal versions are using instead. (This is evaluated individually for every variable)<br>
-sprite_over[spr_uiZ_border1_over]<br>
-color_over[-1]<br>
-margin_over[-1]<br>
Functions:<br>
-uiz_background_over(instanceid,sprite,color,margin)<br>
<br>
<b>in:</b>
A set of variables doing the same thing as their normal counterparts, but these values are used instead of the normal ones when the mouse clicks the object.<br>
Also, when making any of these values -1, the normal versions are using instead. (This is evaluated individually for every variable)<br>
-sprite_in[spr_uiZ_border1_in]<br>
-color_in[-1]<br>
-margin_in[-1]<br><br>
Functions:<br>
-uiz_background_in(instanceid,sprite,color,margin)<br>
<b>out:</b>
A set of variables doing the same thing as their normal counterparts, but these values are used some rare occasions when an object might be "activated" and a different sprite should be used when hovering over that object. This requires the object to have some custom code specifying when "out" can be used.<br>
Also, when making any of these values -1, the normal versions are using instead.(This is evaluated individually for every variable)<br>
-sprite_out[spr_uiZ_border1_in]<br>
-color_out[-1]<br>
-margin_out[-1]<br>
Functions:<br>
-uiz_background_out(instanceid,sprite,color,margin)<br>
</p>

