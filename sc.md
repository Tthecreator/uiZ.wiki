
<p><b>uiz_sc(time in seconds)
</b><br>
Transfers a time in seconds to the amount you need to increase it per step to reach a value of 1 after x seconds.<br>
For example, the room_speed is set to 30 meaning it will take 30 steps for one second in real time to go by.<br>
Considering that, it would a counter exactly 1 second to reach a value of one if that timer whould increase by 1/30th every step.<br>
This funcitons gets that value.<br>
This function is extremely usefull for making timers.<br>
<br>
</p>
<p><b>Example:
</b><br>
//create:<br>
count=0 //a counting value<br>
counttime=5 //second<br>
//step:<br>
count+=uiz_sc(counttime)<br>
if count>=1 then{<br>
//run some flashy code<br>
}<br><br><br><br>
In this example it whould take 5 seconds for the "flashy code" to be run no matter what the room_speed whould be.
</p>


</BODY>
</HTML>
