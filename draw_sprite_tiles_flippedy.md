
<p><b>uiz_draw_sprite_tiles_flippedy(sprite,img,x1,y1,x2,y2,repeatx,repeaty,color,alpha)
</b><br>
Does the same as uiz_draw_sprite_tiles, but then flips the image in the y axis.<br>
A function drawing a flipped sprite an x number of times on a square/rectangle from point (x1,y1) to (x2,y2). <br>
Repeatx and repeaty must be numbers above 0, but can be a decimal number.<br> This means you can for example give repeatx a value of 2.5 and it will draw the sprite 2 times, and than another halve of that sprite will be added.<br>
It is recommended that you set texture_set_repeat to false, else artifacts may occur.
</p>




