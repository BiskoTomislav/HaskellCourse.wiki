## Curried form

**Functions in Haskell always take just one argument.**

Functions that seem to take more than one argument are _curried functions_. That means that function takes one argument and returns a new function, this new function then takes another argument and returns new function and so on, until all arguments have been applied and final result has been returned. 

## Partial application

All the intermediate functions described in the step above are partially applied functions. Partially applying a function we obtain a new function that expects the next argument.

This makes it possible to define many specific functions using one more generic function:

`atLeast100 = max 100`

### Eta reduction

We could have defined our partially applied function like this:

`atLeast100' x = max 100 x`

We can drop naming argument. No need to write same thing twice.

Also, the order with which the arguments are defined is relevant. Arguments that vary least should come first.

### Sections

Partially applying infix functions is done with sections, we put infix function in parenthesis.

`addTwo = (+2) `

## Higher order functions

_A higer-order function is a function that returns a function and/or takes a function as argument._

<pre><code> 
applyTwice :: (a -> a) -> a -> a
applyTwice f x = f (f x)
</code></pre>