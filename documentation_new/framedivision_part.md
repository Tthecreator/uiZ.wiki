
<p><b>The uiz_framedivision_part functions.
</b><br>
For advanced users only.<br>
Sometimes when you need have more frames than game maker allows arguments for and are thus unable to use uiz_framedivision horizontal/vertical,<br>
Or when you want to make a frameset that is dependent on other inputs you can use these part functions.<br>
What you'll have to do first is depending on the type of division, call either "uiz_framedivisionhorizontal_part_beg" or "uiz_framedivisionvertical_part_beg".<br>
Store the value returned by the "_beg" script inside a variable.<br>
Next, call the "uiz_framedivision_part_mid()" script for as many times as you need frames.<br>
The "mid" script only supports 4 arguments so for more frames you'd have to specify it multiple times<br>
Give the "mid" script the variable returned by the "_beg" script, the object(same as argument0 of your "_beg" script), and the size of the frame.<br>
Whenever you are done, depending on the type of division, call either "uiz_framedivisionhorizontal_part_end" or "uiz_framedivisionvertical_part_end" and supply it with<br>
the variable returned by the "_beg" script and the object(same as argument0 of your "_beg" script). <br>

</p>


