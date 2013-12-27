## Program Flow

One of the first things you're going to wonder is how the program works (or currently, how it _doesn't_ work). I'll do my best to describe the general program flow.

***

The program starts in Main. It _immediately_ creates a new Solve4x, which in effect gets the program rolling. Solve4x creates the GUI (in class GUI) The current GUI is temporary for testing purposes. The user enters an equation and clicks "Evaluate." The equation or expression is sent in the form of a string to the Validator class (TODO: soon it should be sent to the non-existent solver class instead). The Validator class checks to make sure the equation is valid. It then returns true or false.

***
What I presented to you above is pretty much how it currently works. Below I will attempt to diagram how it should work in the future.

AND... that's as far as I got today. Sorry! I'll try to finish this Saturday December 28th.