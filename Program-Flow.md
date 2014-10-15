One of the first things you're going to wonder is how the program works (or currently, how it _doesn't_ work). I'll do my best to describe the general program flow.

### Current Implementation
The program starts in `Main`. It _immediately_ creates a new `Solve4x`, which in effect gets the program rolling. `Solve4x` creates the GUI (in package `ui`; class `GUI`). The GUI is mostly done, and just needs some color changes, or some texturing (Thank you, Tribex!). When a user clicks "Build Lesson" the equation is sent to the solver. If the equation/expression is not valid it throws an exception. If it is valid it doesn't do anything at the moment.

### Intended Implementation
What I presented to you above is pretty much how it currently works. Below I will attempt to diagram how it should work in the future. If you can't tell what some of the symbols mean, it's 'cause you're looking at some crude arrows. 

           Graphical and 
          textual renderers 
                 ^           
                 |            
                 v           
    Solve4x --> GUI <---> Solver <---> Solving Algorithms

### Major Parts
The main parts will be discussed below.

**Solve4x:** Handles debugging and starting the GUI. 
 
**GUI:** Puts everything on screen. Loads the Synth Look and Feel made by Tribex.

**Solver:** Takes the equation or expression and solves or simplifies it.  

**Solving Algorithms:** Lots of classes that hold different algorithms for solving. For example, there should be one for combining like terms, one for the quadratic formula, etc.  

**Graphical and textual renderer:** Takes a solution and comes up with a way to render it on the screen.

The above correspond quite closely to the packages in the project (those that exist, that is), so it shouldn't be too hard to find your way around after reading this.