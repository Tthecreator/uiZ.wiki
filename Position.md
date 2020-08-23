# Positioning and sizing

To define the position of an object you need to set two things: the position and the size. A position is not just a pixel value, but can be of a certain type like fc, dp, uiz_center or uiz_fill. After selecting a position, you can set a size which can also have a type like px, fc or dp. What these types mean is defined below. Note that for some types of position, the size cannot be changed. For example, if you use a position called "uiz_fill" then the size is going to fill up the screen, or the [**parent**](Parent).

To set the position, you can either set some variables, or you can use functions to set those variables. (The latter is recommended as it leads to cleaner code and has GM autocomplete support when writing code.)

## Position variables