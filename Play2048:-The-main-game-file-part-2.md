So we have the basic figure. Now we will create the 4x4 array of boxes that the numbers appear in.

First, though, I will explain a little bit how my game actually works.

* First, I initiate an empty 4x4 array within Matlab. This stores numbers that my other function can manipulate.
* This is separate from the 4x4 Textbox array in the figure window. Each of those have a text box that has a background color based on the number in the box's string. I keep the arrays separate because you can manipulate an array easier and input that into external functions instead of collecting the strings from all 16 textboxes every time.
* After the game is loaded, an external function will randomly insert either 1 or 2 numbers into the array. Those are then loaded into the correct textbox. That is all done within the myTileGenerator file, more on that later. 
* The game is now ready to play. 

Now that you see that, lets go into how this is made:



