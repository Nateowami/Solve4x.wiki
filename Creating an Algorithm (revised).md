This is a simple guide for creating a solving algorithm for Solve4x. You don't have to know much about how the solver works to work on the algorithms that power it. They're quite separate, and it is the solver's job to decide when to use an algorithm (of course, the individual algorithms give it a little info in order to make that decision). It's not as difficult as it sounds; we're not working on Blender's soft body physics engine!

***

## How an Algorithm Works
We're going to look at how an algorithm works in this section. The basics are quite simple, while advanced ones can be quite complex. First of all every Algorithm implements `com.github.nateowami.solve4x.solver.Algorithm`, and should be in package `com.github.nateowami.solve4x.algorithm`. `Algorithm` has two abstract methods: `getSmarts(Equation)` and `getStep(Equation)`. The method `getSmarts(Equation)` needs to return an `int` in the range of 0 to 9. This simply tells the solver how "smart" it would be to use that algorithm in the present situation (the situation can be determined by working with the `Equation` that is passed as an argument). If the solver decides to use the algorithm, it will call `getStep(Equation)`, which will create a new `Step` (`com.github.nateowami.solver.Step`). A `Step` simply represents one step in the solving of an equation. Don't worry if you don't understand all that. We can summarize with the following:
* `public int getSmarts(Equation)` determines if it's a good idea to use the algorithm in this situation
* `public Step getStep(Equation)` actually _uses_ the algorithm to solve one step of the equation

With that said, let's look at the bare-bones code for this:

    package com.github.nateowami.solve4x.algorithm;
    
    //more imports may be necessary, but the following will suffice for now
    import com.github.nateowami.solve4x.Solve4x;
    import com.github.nateowami.solve4x.solver.Algorithm;
    import com.github.nateowami.solve4x.solver.Equation;
    import com.github.nateowami.solve4x.solver.Expression;
    import com.github.nateowami.solve4x.solver.Step;
    import com.github.nateowami.solve4x.solver.Term;
    import com.github.nateowami.solve4x.solver.Number;
    
    /**
     * @author <your name>
     */
    public class AlgorithmName implements Algorithm{
    
    	@Override
    	public Step getStep(Equation equation) {
    	
    	}
    
    	@Override
    	public int getSmarts(Equation equation) {
    		
    	}
    
    	//Other "helper" methods can go here
    }

### The Equation
Fortunately you don't have to use regular expressions to write an algorithm (at least in most cases). The equation has already been parsed, and all you have to do is call the right methods. When either of the `Algorithm`'s methods get called (`getSmarts()` or `getStep()`) an` Equation` is passed to it. Writing an algorithm requires a little understanding `Equation`. First off, an `Equation` is a wrapper around one or two expressions (actually `AlgebraicParticle`s, to be more precise). This allows the equation to be passed around whether the user entered an expression or an equation.   

### The Expression
An Expression can be thought of as a wrapper around an array of terms (actually `AlgebraicPartilce`s, to be more precise). It provides methods for getting specific terms, as well as the number of terms.

### The Term
Term is basically a list of `AlgebraicParticle`s just like `Expression`, except that each part is multiplied, rather than added or subtracted.

### Documentation
It is recommended that you at least take a quick look at the documentation for `AlgebraicParticle`, `Expression`, and `Term` (looking at `Number`, `Fraction`, `MixedNumber`, `Variable`, and `Root` would be good as well!). It will take only a moment and you will see the list of methods you can use. Documentation is posted at <http://nateowami.github.io/Solve4x/doc/>. For easy reference, all the above mentioned classes (as well as others) are in package `com.github.nateowami.solve4x.solver`. 

## A Basic Algorithm
We've looked at the structure of an algorithm, we've looked at the methods available to it, but we haven't looked at the basic processing an algorithm needs to do. Probably the simplest algorithm would combine like terms. Given the equation `2x-x=5`, it should notice that `2x` and `x` are like terms. Combining them it would give just plain `x.` The final equation then would be `x=5.` Note that it's just incidental that the algorithm completely solved the problem. Generally this will not be the case. When `getSmarts(Equation)` is called, it would check the `AlgebraicParticle`s in the `Equation` and find terms that can be combined. `getSmarts()` should return something in the range of 0-9 for the smarts, telling the solver if it's good idea to combine terms in this case. When `getStep()` is called, the algorithm again checks which expressions need simplifying (storing a value may be a good optimization since `getStep()` will always be called with the same `Equation` as the immediately preceding call to `getSmarts()`). When `getStep()` is called it needs to add the coefficients of the fractions with `Number.add(Number, Number)`.

Once all the coefficients are added we construct a `Step`. The constructor is `Step(Equation eq, String explanation, int difficulty)`, where 
* `eq` is the equation after being manipulated by the algorithm
* `explanation` is a basic explanation of what was done in this step (don't worry about it too much for now)
* `difficulty` is the basic difficulty of the step, on a scale 0-9

Don't worry about getting the "smarts" perfect. If your algorithm can't run, return 0. If it _really_ should run, return 7-9. If it should maybe run, 3-4. These values are actually barely used in the current implementation.

## Making the Solver Use Your Algorithm
While writing an algorithm it's a good idea have it working so you can test it. To do this, first figure out the function of your algorithm. In the example of combining like terms, it could work on a single expression, or on an equation. Some `Algorithm`s, however, would only be applicable to an equation (e.g. subtracting something from both sides of the equation). **You need to decide which of these categories your Algorithm falls under.** Go to `com.github.nateowami.solve4x.solver.Solver#ArrayList<Algorithm> getAlgorithms(SolveFor selection)`. There is a switch statement there. Make sure your algorithm is added to the `ArrayList` in that method only if your algorithm is applicable for the argument passed. 

## Resources & Feedback
* It may be a good idea to open a GitHub issue for your algorithm so it can be discussed and you can get help if necessary. You can use the `algorithm` tag.
* For an broken example an Algorithm, checkout `com.github.nateowami.solve4x.solver.algorithm.CombineLikeTerms`. 
* Finally, feel free to edit this article and/or ask questions if it's not clear. The sole purpose of this wiki is to make things understandable, and if it fails to do that, speak up!