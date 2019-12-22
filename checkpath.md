
<p>
<b>uiz_checkpath(filepath,base error string)</b><br>
A function made to check the validity of a filepath.<br>
It checks a FULL filepath with driveletter.<br>
It returns errors if:<br>
-there is no drive letter specified;<br>
-any invalid signs have been used.<br>
It returns a bool whether the file was valid. (0 for not valid, 1 for valid.)
It will create a local variable called uiz_returnerror that isn't returned but can be used in the object afterwards/<br>
uiz_returnerror has a string containing all the diffrent errors inside the filepath.<br>
Argument1(base error string): can be used to add a pre-message to the uiz_returnerror string like "A few errors occored:".<br>
</p>


