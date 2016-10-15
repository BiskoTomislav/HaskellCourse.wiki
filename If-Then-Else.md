## Boolean types

Boolean values in Haskell are _True_ and _False_.

## if ... then ... else ...

Conditions in Haskell are done with _if-then-else_ expression. 

Notice that in Haskell conditional construct _if-then-else_ is actually an expression that yields result, so both true and false branches need to yield result of the same type

`if <condition> then <expression1> else <expression2>`

_expression1_ and _expression2_ must be of the same type.

Example of if-then-else:

`absolute x = if x > 0 then x else x * (-1)`

Returning explicitly _True_ or _False_ should be avoided, instead we should return the whole Boolean
expression, it is more Haskellish. 

### Not equality

_not equal_ sign in Haskell is **/=**
