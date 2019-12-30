# Backgrounds

In UI, you might want to apply a certain style to your widgets/objects. Your checkbox might have the same border as your string input box. To make this happen uiZ utilizes a concept called "backgrounds". A background is just a standard template on which the rest of the object can be drawn.

In short "Object background & stitching" is just a collection of scripts and other code running on multiple objects within uiz to give these items a "background".  
This could be just a simple square, or a sprite or something.  
There are also methods which combine different parts of sprites together to create the desired effect.  
Here are some different types of object backgrounds, applied to a stringbox.  
<img src="objects/backgrounds1.png">

## Backgrounds in a nutshell

Basically a background can have these properties:

* sprite
* color
* margin
* texturemode

How these variables are interpreted exactly depends on the background type used. These types are available:

* uiz_back_square
* uiz_back_square_outlined
* uiz_back_spritestitch_horizontal
* uiz_back_spritestitch_vertical
* uiz_back_spritestitch_specialmargins
* uiz_back_spritestitch
* uiz_back_sprite
* uiz_back_circlestitch
* uiz_back_circlestitch_specialmargins
* uiz_back_circlestitch_horizontal
* uiz_back_spritestitch_4way
* uiz_back_spritestitch_4way_plus

Furthermore a background can be in any four states depending on how the mouse interacts with it:

* **normal:** the mouse is not over the object
* **over:** the mouse is hovering over the object but not clicking it
* **in:** the mouse is hovering over the object and clicking the left button
* **out:** object specific interpretation, see if your object supports this state. By default this state is not used.

Depending on the state of the object different background parameters and types can be selected.

## Stitching

"Stitching" refers to the "stitching of sprites".  
For example, a button might have seem like one single image, but it is in fact build up out of several sprites.
<img src="objects/backgrounds2.png">  
When these different  sprites are being combined into one sprite, that is called "stitching" in uiz.

## Variables

There are quite a few variables to control objects backgrounds and sprite stitching, but a lot of them are quite the same. This is basically the "Backgrounds in a nutshell chapter explained".

### Basic variables

* **texturescript[uiz_back_circlestitch]:** This is the variable that holds what technique/type of background should be used on this object. This should be a reference to a game maker script.  
You can use one of the build in uiz_back_ methods as shown above, or you can even create your own script.  
Just make a new script and you can now use all the uiZ object variables and your background is automatically contained (see ["**Containment in general**"](containment)).  
There is also a texturescript_over, _in and _out for the different mouse states. These are -1 by default meaning that the value of "texturescript' will be used. If you change the value of these scripts, a different background script will be used whenever the mouse interacts with your object in a different way.

* **sprite_texturemode[uiz_texturemode_fill]:** This can be either **uiz_texturemode_fill, _tile or _tilefit**.  
This always says something about the middle part of the sprite. If border_texturemode is set to -1, the sprite_texturemode also says something about the border.  
These are your options:

  * **Fill** will strech out the sprite.  
  * **Tile** will repeat the sprite where every pixel on the sprite will be a pixel on your screen.  
  * **Tilefit** will repeat the sprite, but it will make sure that no halves of sprites are used as can occur with the normal tile.  

  (Look at [**"texturemodes"**](texturemodes) for more info and pictures for each mode.)

* **border_texturemode[-1]:** This can be either uiz_texturemode_fill, _tile or _tilefit.  
Can also be -1 meaning that the texturemode of sprite_texturemode will be used.

### Basic functions

The above mentioned variables can also be set using these functions:

* **uiz_background_texturescript(instanceid,script)**
* **uiz_background_texturescript_ext(instanceid,normal,over,in,out)**
* **uiz_background_texturemode(instanceid,sprite[uiz_texturemode_fill],[border[-1]])**

### Normal variables

These variables are used when the mouse isn't interacting with the object in any way.  
*These values are also used when non normal values haven't been specified (e.g. are "-1". As an example: if color_in is set to -1 and color_normal is set to c_red, your object will have a red background when the mouse clicks your object, and when it isn't hovering over your object).*

* **sprite_normal[spr_uiZ_border1]:** What sprite to use.  
* **color_normal[c_white]:** What color the background should be.  
Can either be used as a plain color, or used to blend an image.  
* **margin_normal[5]:** This variable is required by some texturescripts. Its use can differ from texture script, but mostly refers to the size of your sprite or border.   Most objects obey this variable by making sure not to draw anything else outside the margin.  

### Normal functions

The above mentioned variables can also be set using these functions:

* **uiz_background_normal(instanceid,sprite,color,margin)**  
  
### Over variables

A set of variables doing the same thing as their normal counterparts, but these values are used instead of the normal ones when the mouse hovers over the object.  
Also, when making any of these values -1, the normal versions are using instead. (This is evaluated individually for every variable)  

* **sprite_over[spr_uiZ_border1_over]**
* **color_over[-1]**  
* **margin_over[-1]**

### Over functions

The above mentioned variables can also be set using these functions:

* **uiz_background_over(instanceid,sprite,color,margin)**  
  
### In variables

A set of variables doing the same thing as their normal counterparts, but these values are used instead of the normal ones when the mouse clicks the object.  
Also, when making any of these values -1, the normal versions are using instead. (This is evaluated individually for every variable)  

* **sprite_in[spr_uiZ_border1_in]**
* **color_in[-1]**
* **margin_in[-1]**

### In functions

The above mentioned variables can also be set using these functions:

* **uiz_background_in(instanceid,sprite,color,margin)**  

### Out variables

A set of variables doing the same thing as their normal counterparts, but these values are used some rare occasions when an object might be "activated" and a different sprite should be used when hovering over that object. This requires the object to have some custom code specifying when "out" can be used.  
Also, when making any of these values -1, the normal versions are using instead.(This is evaluated individually for every variable)  

* **sprite_out[spr_uiZ_border1_in]**
* **color_out[-1]**
* **margin_out[-1]**

### Out functions

The above mentioned variables can also be set using these functions:

* **uiz_background_out(instanceid,sprite,color,margin)**

## Available backgrounds and stitching modes

Uiz comes with a few background types:

### uiz_back_square

Only uses the color values and just draws a unrounded square using those colors.  
Margins make the square smaller.

### uiz_back_square_outlined

Alike uiz_back_square, but this one has a single pixel black outline.

### uiz_back_spritestitch_horizontal

Uses the sprite and color values.  
Will stitch together a sprite which exists out of 3 parts: A left, middle and right part.  
The sprite can be defined in 3 ways:

* As just one normal sprite existing out of 3 subimages which never changes color when the mouse goes over it.
* As 3(or 4) separate sprites (a normal, over, in or rarely an out.) existing out of 3 subimages. This way the sprite changes when the mouse interacts with an object.
* As 1 sprite containing either 9 or 12 subimages. This way of defining your sprite will require you to set sprite_over, sprite_in (and sprite_over) to "-1" . Once setup, subimages 0-2 will normally be used.
When the mouse hovers over the object subimages 3-5 will be used.  
And when the mouse clicks the object, or the object is activated subimages 6-8 will be used.  
Optionally 9-12 can be used for some objects who need it.  
The sprites on the left and right will be drawn, but might be scaled to fit the object.  
The middle part will scale accordingly to sprite_texturemode which can be either "**uiz_texturemode_fill**", "**uiz_texturemode_fill_edgeless**", "**uiz_texturemode_tile**" or "**uiz_texturemode_tilefit**".  
When there isn't enough space to draw the sprites, the 2 sides will be drawn partially.

### uiz_back_spritestitch_vertical

The same as uiz_back_spritestitch_horizontal, but then rotated 90 degrees.  
It is worth to not that requires a sprite that is horizontal. Meaning that you can give this mode the exact same sprite as on the horizontal spritestitch variant.  

### uiz_back_spritestitch_specialmargins

Almoast the same as uiz_back_spritestitch, but this allows you to have corners that are of different size than only the given margins that are needed for the other spritestitch functions.  
The edges must still be as wide as the margins and the rest of your border.  
You will need to define the size of your corners. You can do this by going into your sprite, pressing "Modify Mask" and click "Manual" on the Bounding Box.

Now browse to image 6 which should be the bottom-right corner, put on the top right of your sprite.  
Leave the Left and Top values to 0 but change the Right and Bottom values is such a way that The bounding box is inside the corner,
but not on the border of the corner itself. Like this:

<img src="objects/back_circlestitch_specialmargins.png">

### uiz_back_spritestitch

This mode looks whether uiz_back_spritestitch_horizontal or uiz_back_spritestitch_vertical is better to use, and calls that function.

### uiz_back_sprite

Just draws a sprite, but sprite_texturemode still has effect on this background.

### uiz_back_circlestitch

This draws a background which is made up of 9 different sprites: 4 corners, 4 edges and a center. The advantage of this approach is that your can make your object any size, while still having it look good. To learn how to use this mode you will have to check out it's seperate page [**here**](backgrounds/circlestitch).

### uiz_back_circlestitch_specialmargins

Like uiz_back_circlestitch, but will allow you to have the corner piece be a custom size. To learn how to use this mode you will have to check out it's seperate page [**here**](backgrounds/circlestitch_specialmargins).

### uiz_back_circlestitch_horizontal

This does almost the same as the normal uiz_back_circlestitch, but then it doensn't draw any corners or top or bottom pieces.  
Margins around those areas are also ignored.

### uiz_back_spritestitch_4way

Utilizes the sprite_ and color_ variables.  
This takes a sprite containing 1 subimage and draws it into one square by rotating and drawing the sprite 4 times.
A sprite should be build up in this way:

* **image 0:** the bottom-right piece.

### uiz_back_spritestitch_4way_plus

Utilizes the sprite_, sprite_texturemode and color_ variables.  
This takes a sprite containing 1 subimage and draws it into one square by rotating and drawing the sprite 4 times.  
But when the sprite isn't a perfect square, the proportion of the corner pieces is kept 1:1 and the corners are connected through another sprite (subimage 1) which will draw accordingly to the sprite_texturemode .  
sprite_texturemode doesn't affect the corners.  
A sprite should be build up in this way:

* **image 0:** the bottom-right piece. (Will be rotated)
* **image 1:** the top straight piece.
* **image 2:** the left straight piece.

The sprite should also be a square. (The width and height should be the same)
