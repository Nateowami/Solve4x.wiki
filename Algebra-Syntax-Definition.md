There has been a great need to formally define the grammar for algebra accepted by Solve4x. I say "great need" because I've had to constantly rewrite the solver because I wrote it wrong. 
>Note to myself and everyone else: don't even think about starting a project like this without making a definition of the grammar supported, even if you know what's accepted. You still have define what is what.  

### Equation
`An array of expressions, with length 1 or 2, in the latter case separated by and = sign.` Think of it as a wrapper for expressions and equations, so whether we solve or simplify, you use the same wrapper. In the future equations may also support systems of equations and inequalities (technically not equations, but similar enough to use the same wrapper). Equations are represented by the class `com.github.nateowami.solve4x.solver.Equation`.  

### Expression
`A list of algebraic particles each beginning with a - or + sign (unless it is the first, in which cast the + may be inferred) with length 1 or greater.` Not all + and - signs (hereafter called simply "signs") mark the beginning of a new term. In particular, an expression may start with one, but may never end with one. Secondly, if a sign is nested in parentheses, it should not be taken into account. Expressions are represented by the class `com.github.nateowami.solve4x.solver.Expression`.

### Term
`A list of algebraic particles.` This is where it starts to get painful. Fortunately, decimals, expressions, fractions, roots, and variables, (aka algebraic particles) will be handled by their respective classes, each inheriting from `AlgebraicParticle`. Multiplication by each of theses is implied. Terms will be represented by the class `com.github.nateowami.solve4x.solver.Term`.

### Algebraic Particle
`A term, decimal, expression, fraction, root, or variable, optionally followed a superscript exponent.` The ambiguity is is due to the fact that algebraic particles will be the super class of the mentioned miscellaneous particles. An algebraic particle should be able to statically tell you whether a string can be parsed as an algebraic particle by calling the class's `parseable()` method. It will then query all the sub-classes' respective static `parseable()` methods to see if it is a valid algebraic particle. The same goes for constructing algebraic particles. Call the `getInstance()` method of `AlgebraicParticle` and it will find the correct sub-class that can construct it. Algebraic particles are represented by the class `com.github.nateowami.solve4x.solver.AlgebraicParticle`.

### Number
`Optionally a - sign, followed by at least one digit (may only start with 0 digit if number of digits in this section is 1), optionally followed by a '.' and one or more digits.` Kinda wordy, but you get the idea. Minus sign optional. Needs at least one digit before the decimal sign; if there's a decimal sign at least one digit following it. Decimals are represented by the class `com.github.nateowami.solve4x.solver.Number`.

### Fraction
`Two algebraic particles each surrounded by parentheses and separated by a fraction sign (/).` That's really all there is too it. Fractions are represented by `com.github.nateowami.solve4x.solver.Fraction`.

### Root
`An (optional) non-zero non-zero-starting positive subscript followed by `√` and an algebraic particle surrounded by parentheses.`

### Variable
`Any single letter a to z.` That's all there is too it. As with all other algebraic particles, it it can have a power which is held in its super-class (`AlgebraicParticle`).

### MixedNumber
`A whole number followed by a fraction of which top and bottom contain whole numbers.` Basically: 5(6)/(7).

TODO: Work out how decimals/numbers/mixed numbers work together.