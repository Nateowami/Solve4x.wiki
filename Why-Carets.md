Carets (<>) aren't used in normal algebra, but they are in this program. That's because algebra problems are 2d, while strings are 1d. Look at the following example:

    4x+5
    ----
    3x-5

Now convert it to a one-dimensional string:

    4x+5/3x-5

Now this string could just as easily be interpreted (wrongly) as the following:

        5 
    4x+--- -5
       3x

To end the confusion we will use carets as parentheses:

    <4x+5>/<3x-5>

Why didn't we use parentheses? Well, it turns out that there is a certain inconvenient rule in algebra that says when you nest parentheses you should nest in the following order: {[()]}. They all mean the same thing; it's just a matter of style. Since we don't want the parentheses we added to be shown to the user, we use carets to distinguish which ones should be shown. I hope this makes sense.

All that said, the validator currently does not enforce carets. Expressions will simply be interpreted as meaning... well, see the example below.

        5 
    4x+--- -5
       3x

If we need to enforce the carets rule, we'll need to update the validator.