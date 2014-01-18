One of the first things you're going to wonder is how the program works (or currently, how it _doesn't_ work). I'll do my best to describe the general program flow.

***

The program starts in Main. It _immediately_ creates a new Solve4x, which in effect gets the program rolling. Solve4x creates the GUI (in package ui; class GUI). The GUI is mostly done, and just needs a little tuning (Thank you, Tribex!). When the user clicks "Build Lesson" the equation is sent to the solver. If the equation/expression is not valid it throws an exception. (NOTE: at the time of writing this just got broken. It should be easily and quickly fixed). If it is valid it doesn't do anything. Not much at least.

***

What I presented to you above is pretty much how it currently works. Below I will attempt to diagram how it should work in the future. If you can't tell what some of the symbols mean, it's 'cause you're looking at some crude arrows. 

          Audio Visual 
         Lesson Generator  Validator
                 ^           ^
                 |           | 
                 v           v
    Solve4x --> GUI <---> Solver <---> Solving Strategies
                 ^
                 |
                 v
            Audio-Visual
             Coordinator

***
The main parts will be discussed below.

**Solve4x:** Handles debugging and starting the GUI. 
 
**GUI:** Puts everything on screen. Loads the Synth Look and Feel made by Tribex.

**Audio-Visual Coordinator**: Processes all the input from the GUI to start/stop the audio and graphics. Takes care of making sure window resizing is dealt with, and tells the A/V generator how to render the graphics so they will fit right. 

**Solver:** Takes the equation or expression and solves or simplifies it.  

**Validator:** The first thing the Solver does is to ask the validator to check the equation or expression to makes sure it's valid.  

**Solving Strategies:** Lots of classes that hold different algorithms for solving. For example, there should be one for combining like terms, one for the quadratic formula, etc.  

**Audio Visual Lesson Generator:** Takes a solution and comes up with a way to render it on the screen.  
Generates audio.

That's about it. If you have questions let me know.