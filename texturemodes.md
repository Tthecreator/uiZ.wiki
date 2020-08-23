# Texture modes

Throughout this documentation you might find multiple references to "uiz_texturemode_...". These constants define different ways of displaying and scaling textures.

For example: A texture might be 16 pixels wide, but at some point in your ui that texture has to stretch a width of 100 pixels. What should happen then? Should the texture just scale? Or tile? That's what these constants define.

<table border="1">
<tr><td>Original image</td><td>If the sprite didn't have to be resized in any way.</td><td><img src="texturemodes/tex_default.png"></td></tr>
<tr><td>uiz_texturemode_fill</td><td>Take the entire sprite and stretch it over the entire surface</td><td style="min-width:140px; min-height:140px"><img src="texturemodes/tex_default.png" width="140" height="140"></td></tr>
<tr><td>uiz_texturemode_edgeless</td><td>Take the sprite, cut off it's border and stretch it over the entire surface.<br>The reason this is used is to prevent certain smoothing issues from happening. Sometimes when a sprite is stretched a lot and blend interpolation is turned on in Game Maker, the edges of your sprite may blend with other textures, or transparent spots on the texture page.<br>Use this if you get weird gradients or transparency issues around your texture.<br>On your sprite you may need to add an extra border that suits the color of your sprite around it's edges.<br><b>This mode may not have been implemented correctly everywhere.</b></b></td><td style="min-width:140px; min-height:140px"><img src="texturemodes/tex_cutoff.png" width="140" height="140"></td></tr>
<tr><td>uiz_texturemode_tile</td><td>Take the entire sprite and tile it to fit. This may tile incomplete parts of sprite. The sprites will always be scaled at 100%</td><td style="min-width:140px; min-height:140px"><img src="texturemodes/tex_tile.png" width="140" height="140"></td></tr>
<tr><td>uiz_texturemode_tilefit</td><td>Take the entire sprite and tile it to fit. This will only draw whole sprites. The sprites may be slightly scaled to accomodate whole sprites.</td><td style="min-width:140px; min-height:140px"><img src="texturemodes/tex_tilefit.png" width="140" height="140"></td></tr>
</table>
