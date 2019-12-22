
<p><b>Grids
</b><br>
Framesets are flexible structures in uiz that allow you to have a structured ui.<br>
Grids are like tables in html, word or a lot of different programs that use tables.<br>
They are structures with a certain amount of rows(horizontal) and columns(vertical).<br>
Grids are less flexible than framesets since they only allow a size to be set for an entire row/col, not for a singe cell.<br>
The cells grids create are just obj_uiZ_frame, which you can get using uiz_gridobject().<br>
</p>
<p><b>Setup
</b><br>
Setup is fairly easy and you need to do the following:<br>
-create grid base/controller object.<br>
-create all the objects/frames that make up the grid.<br>
-decide how big all the objects/frames that make up the grid should be.<br>
-fix the grid.<br><br>
-To create the base object use uiz_grid_create().<br>
-To create all the objects/frames in the grid you need to either use the script uiz_setgridframes(), uiz_setgridobject() or uiz_setgrid_custom().<br>
-To resize items in the grid use uiz_gridsize_row() and uiz_gridsize_row().<br>
-Fix the grid using uiz_fixgridpos() or uiz_fixgeneralpos().<br>
</p>
<p><b>Setup
</b><br>
Grids have the following variables build in:<br>
-marginl[0]: A pixel value of margins to add to the left side of the grid (not the individual cells themselves.)
-marginr[0]: A pixel value of margins to add to the right side of the grid (not the individual cells themselves.)
-margint[0]: A pixel value of margins to add to the top side of the grid (not the individual cells themselves.)
-marginb[0]: A pixel value of margins to add to the bottom side of the grid (not the individual cells themselves.)
-margincellw[0]: A pixel value of margins give the cell size both on the left and right. (so a value of 3 will add a margin to the left and right size.)<br>
-margincellh[0]: A pixel value of margins give the cell size both on the top and bottom. (so a value of 3 will add a margin to the top and bottom size.)<br>
-marginsonsideslr[false]: Whether there should be margins on the left side of the very left cell and margins on the right side of the very right cell of the grid.<br>
-marginsonsidestb[false]: Whether there should be margins on the top side of the very top cell and margins on the bottom side of the very bottom cell of the grid.<br>
</p>

