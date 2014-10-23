**NOTE: this information is completely outdated, but it's too soon to be rewritten. You can safely ignore it.**

This is a simple guide for creating a solving algorithm for Solve4x. You don't have to know much about how the solver works to work on the algorithms that power it. They're quite separate, and it is the solver's job to decide when to use an algorithm (of course, the individual algorithms give it a little info in order to make that decision). Let's get started. Don't be scared; we're not working on Blender's soft body physics engine!

***

### How an Algorithm Works
We're going to look at how an algorithm works in this section. The basics are quite simple, while advanced ones can be quite difficult. First of all every Algorithm implements com.github.nateowami.solve4x.solver.Algorithm, and every Algorithm should be in package com.github.nateowami.solve4x.algorithm. Algorithm has two abstract methods: getSmarts(Equation) and getStep(Equation). **Note:** Equation is in com.github.nateowami.solve4x.solver. The method getSmarts(Equation) needs to return an int in the range of 0 to 9. This simply tells the solver how "smart" it would be to use that algorithm in the present situation (the situation can be determined by working with the Equation that is passed as an argument). If the solver decides to use the algorithm, it will call getStep(Equation), which will create a new Step (com.github.nateowami.solver.Step). A Step simply represents one step in the solving of an equation. Don't worry if you don't understand all that. We can summarize with the following:
* public int getSmarts(Equation equation) determines if it's a good idea to use the algorithm in this situation
* public Step getStep(Equation equation) actually _uses_ the algorithm to solve one step of the equation

With that said, let's look at the bare-bones code for this:

    package com.github.nateowami.solve4x.algorithm;
    
    import com.github.nateowami.solve4x.Solve4x;
    import com.github.nateowami.solve4x.solver.Algorithm;
    import com.github.nateowami.solve4x.solver.Equation;
    //The following imports are optional, but will always be needed
    import com.github.nateowami.solve4x.solver.Expression;
    import com.github.nateowami.solve4x.solver.Step;
    import com.github.nateowami.solve4x.solver.Term;
    import com.github.nateowami.solve4x.solver.Number;
    
    /**
     * @author AuthorName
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
Fortunately you don't have to use regular expressions to write an algorithm, at least in most cases. The equation has already been parsed, and all you have to do is call the right methods. When either of the Algorithm's methods get called (getSmarts() or getStep()) an Equation is passed to it. Effectively writing an Algorithm requires understanding an Equation. First off, and Equation is not necessarily two expressions. It is one **or** any even number of expressions (for now we can just assume it's one or two). This allows the Equation to be passed from around whether the user entered an expression or an equation. And Equation is basically a wrapper around an array of Expressions. 
### The Expression
An Expression can be thought of as a wrapper around an array of Terms. That's basically all it is. It provides methods for getting specific terms, as well as the number of terms.
### The Term
Things get extra fun when you get to the Term, but it's also a bit more difficult to understand. First, we need to take a look at its fields.  

    boolean sign 
    String coeInt, coeFrac, expr 
The boolean variable "sign" tells if the term has a positive or negative value. coeInt is the coefficient of the Term. However, some coefficients may be something like "34&lt;45&gt;/&lt;56&gt;, in which case they may be difficult to parse. The Term helps out by dividing it in two parts: the int part and the fraction part, named "coeInt" and "coeFrac" respectively. expr is the expression part of the term. For example, if the term were "-2x2," the expression would be "x2." If the term were "2x(34&lt;3&gt;/&lt;5&gt;+45x5)2" the expression would be "(34&lt;3&gt;/&lt;5&gt;+45x5)2." Thankfully most Terms won't be this complicated. It would also be possible to parse the expression part to be and Expression. It is also possible that Term will be modified to support this by default.
### Documentation
It is _highly_ recommended that you at least take a quick look at the documentation for Equation, Expression, and Term (looking at Number would be a good idea as well). It will take only a moment and you will see the list of methods you can use. Documentation is posted at <http://nateowami.github.io/Solve4x/doc/>. For easy reference, all the above mentioned classes are in package com.github.nateowami.solve4x.solver. 
### A Basic Algorithm
We've looked at the structure of an Algorithm, we've looked at the methods available to it, but we haven't looked at the basic processing an Algorithm needs to do. Probably the simplest Algorithm would combine like terms. Given the equation "2x-x=5," it should notice that "2x" and "x" are like terms. Combining them it would get just plain "x." The final equation then would be "x=5." Note that it's completely incidental that the Algorithm completely solved the problem. Generally this will not be the case. When getSmarts is called, it would check the Expressions in the Equation a figure out which Expression has the most number of like terms. For example, if the Equation were "2x+3x=5x+2x-3x" it should simplify the right side instead (the left side can be simplified later). getSmarts() should return something like 6 for the smarts, telling the Solver that combining like terms is a pretty good idea in this case. When getStep() is called, the Algorithm again checks which expression needs simplifying the most (storing the value may be a good optimization since getStep() will always be called with the same Equation as the immediately preceding call to getSmarts()). When getStep() is called it needs to add the coefficients of the fractions with Number.add(Number, Number). This method takes fractions like 2.5<4>/<5>, but the denominators must be the same. Quoting the documentation for Number:
> Represents a number/fraction/mixed-number such as 35, 45/6, 56&lt;36&gt;&lt;32&gt;, and provides methods for adding, subtracting, multiplying, and dividing numbers. (TODO)  

Once all the coefficients are added we construct a Step. The constructor is `Step(String step[], String explanation, int difficulty)`, where 
* `step[]` is a list of stages (don't worry about this, for now it can be an array of length 1 containing a String form of the equation after applying this algorithm to it),
* `explanation` is a basic explanation of what was done in this step (don't worry about it too much for now), and 
* `difficulty` is the basic difficulty of the step (again, don't worry about this too much. Using 5 is usually good).
### Summery
That's pretty much it. getSmarts() tells how good of an idea it is to use the Algorithm in the specifc situation, and getStep returns a Step telling how to solve perform the step.  

### Making the Solver Use Your Algorithm
While writing an Algorithm it's a good idea have it working so you can test it. To do this, first figure out the function of your Algorithm. In the example of combining like terms, it could work on a single expression, or on an equation. Some Algorithm(s), however, would only be applicable to an equation (e.g. subtracting something from both sides of the equation). **You need to decide which of these categories your Algorithm falls under.** Go to com.github.nateowami.solve4x.solver.Solver. If your Algorithm can work on expressions, go to Solver.getSimplifyingList() and add `algorList.add((Algorithm) new MyAlgorithm());`. Otherwise add it to Solver.getSolvingList(). All we're doing here is adding the Algorithm to an ArrayList of Algorithms. 
**Note:** If you add your Algorithm to Solver.getSimplifyingList() it will be used for equations **and** expressions.
**Note 2:** If you have any trouble (or if you don't) it's a good idea to create a new issue and give it the "algorithm" tag.
### More resources. 
For an example of a working Algorithm, checkout com.github.nateowami.solve4x.solver.algorithm.CombineLikeTerms. 
### WARNING!!!
* **Some of the above information is likely to change. For example, Term will likely soon store the entire exponent in a Number object for easier use.**
* **Steps may soon require you to pass them a list of Equations, rather than an array of Strings.**
* **More could change. Keep in the loop for updates.**  

### Feedback
Feel free to edit this article or ask questions if it's not clear. The sole purpose of this wiki is to make things understandable, and if it fails to do that, speak up! Thanks for your attention. 