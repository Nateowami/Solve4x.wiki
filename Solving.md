I'll do my best to explain how the solver is supposed to work. You can find all solver classes in com.github.nateowami.solve4x.solver. The Solver class does coordinating of the solving. I think most of us know computers aren't very smart, and even solving an equation myself it's often hard to tell which way to go when there's a fork in the road. Therefore, the Solver class has the difficult job of taking _every_ fork. OK, not _every_ fork. When it's possible to go one way or another, the solving strategy/algorithm (each one is its own class) will tell the Solver approximately how "smart" it would be to use that strategy. For example, in the expression 4x+5x+35x+2x2 it would report that it's "really smart" to combine the like terms (the first three terms). "Smartness" is represented by a number from from 0-9. Nine is the smartest; and the example above should say the "smartness level" is about seven or eight. Predicting smartness will get really complicated when things like the quadratic formula come into play, so if unsure it will go both ways when at a fork in the road. The solving algorithm (Strategy) also needs to report and explanation of the action it's taking so it can be explained to the user. The Solver's ArrayList of solutions (which are just ArrayLists of steps) will keep growing longer as it goes. It will iterate through each one trying to find an acceptable solving strategy(ies) for it. And that will be another fork in the road. When it finds that one of the equations is solved, or that it can't go farther, it returns the Solution that has the least steps/lowest difficulty (it needs to take both into account).

One last thing I should mention is the basic structure while the Solver is working. The Solver holds a list of Solutions, the Solutions hold lists of Steps (solving steps), and Steps hold an explanation as well as a list of stages. Stages won't be used a whole lot; they're just represented by strings. The idea is that a single step can look different at different times. For example, consider the following:

Stage 1:

3x(3x+1)  
————   
2y(3x+1)  

Stage 2:

3x <del>(3x+1)</del>  
————   
2y <del>(3x+1)</del>

Anyway, that's what the different stages in a Step are for. 

As a side not, when the solver is run it creates a new Equation (the Equation class should be able to hold equations _and_ expressions), which in turn creates one or two Expression(s) which is composed of Term(s). It is an Equation object that is passed to a solving algorithm. 