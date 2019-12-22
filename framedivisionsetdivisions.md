
<p>
<b>uiz_framedivisionsetdivisions(divisionid,divisions,savechildren)</b><br>
</p>
Sets the amount of divisions of an anchor in a frameset.<br>
Needs to have a division already, is not able to make new divisions on its own.<br>
Can't set the frameset-size values of newly created frames, so you'll have to use: uiz_framedivision_setvalue.<br>
Will destroy frames if the amount of divisions already there is lower than the amount specified.<br>
0-divisionid: requires an anchor, not a frame or frameset.<br>
1-divisions: the amount of new divisions it should have.<br>
2-savechildren: Makes any children of frames that will be deleted children of the anchor, but not part of the frameset.<br>

