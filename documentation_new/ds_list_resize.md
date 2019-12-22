
<p><b>uiz_ds_list_resize(dslist,newsize,addvalue)
</b><br>
Takes a ds list and changes the size of the list by either deleting (if newsize<ds_list_size) or adding (if newsize>ds_list_size) or doing nothing (if newsize=ds_list_size).<br>
Whenever newsize>ds_list_size new values will be added to the list, but you will need to specify with what value these spaces should be filled in. This is argument2, addvalue.<br>
Returns whether this script resized anything (true) or if the list were unchanged because the sized already match (false).<br>
</p>




