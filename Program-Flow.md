One of the first things you're going to wonder is how the program works (or currently, how it _doesn't_ work). I'll do my best to describe the general program flow.

***

The program starts in Main. It _immediately_ creates a new Solve4x, which in effect gets the program rolling. Solve4x creates the GUI (in class GUI) The current GUI is mostly nonfunctional except for testing purposes. The user enters an equation and clicks "Build Lesson". The equation or expression is sent in the form of a string to the Validator class (TODO: soon it should be sent to the non-existent solver class instead). The Validator class checks to make sure the equation is valid. It then returns true or false.

***
What I presented to you above is pretty much how it currently works. Below I will attempt to diagram how it should work in the future. If you can't tell what some of the symbols mean, it's 'cause you're looking at some crude arrows. 

            Audio Visual 
           Lesson Generator
                 ^
                 |
                 v
    Solve4x --> GUI <---> Solver <---> Solving Strategies
                 ^        ^
                 |        |
                 v        v
               Input     Validator
              Handler

***
The main parts will be discussed below.

**Solve4x:** Handles debugging and starting the GUI. 
 
**GUI:** Puts everything on screen. Doesn't have a hard job; the dirty work is done by the A/V lesson generator.  

**Input Handler**: Processes all the input from the GUI to tell it what to do/what it means.  

**Solver:** Takes the equation or expression and solves or simplifies it.  

**Validator:** The first thing the Solver does is to ask the validator to check the equation or exprssion to makes sure it's valid.  

**Solving Strategies:** Lots of classes that hold different ways to solve. For example, there should be one for combining like terms, one for the quadratic formula, etc.  

**Audio Visual Lesson Generator:** Takes a solution and comes up with a way to render it on the screen.  

That's about it. If you have questions let me know.