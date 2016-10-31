## Ground rules

* Set up edge case(s)
* Make recursive steps that will move closer to edge step(s)

_Edge_ case is some scenario where a recursive application doesn't make sense. 

* With lists, the edge case is most often the empty list. 
* With trees, the edge case is usually a node that doesn't have any children.

Often the edge case value turns out to be an identity. 

* The identity for multiplication is 1 because if you multiply something by 1, you get that something back.
* The identity for sums of lists, we define the sum of an empty list as 0 and 0 is the identity for addition.

Example:
<pre><code>
maximum' :: (Ord a) => [a] -> a  
maximum' [] = error "maximum of empty list" -- edge case
maximum' [x] = x                            -- edge case
maximum' (x:xs)                             -- step
    | x > maxTail = x  
    | otherwise = maxTail  
    where maxTail = maximum' xs             -- recursion call
</pre></code>

Recurring pattern in the recursive functions: 

<pre><code>foo ...                          <-- edge case
foo (x:xs) = f x `operator` foo xs  <-- general case</pre></code>

Very common idiom when doing recursion with lists is to use pattern matching to split a list into a head and a tail.

`(x:xs)`, `(x:y:xs)` or `(x:y:_)` etc.

## Structural recursion
Processing a data structure (something we would do using a loop in an imperative language).

Recurse down the structure by gradually **decomposing** it using **pattern matching**, and **combining** the results

### Context variables
Arguments that remain unchanged throughout the recursive calls serve merely to store the state.

But if required, we can change the variables in each recursive call.

<pre><code>incIncList :: Num a => a -> [a] -> [a]
incIncList _ []     = []
incIncList n (x:xs) = x + n : incIncList **(n+1)** xs</pre></code>

### Wrapper function
Implemented as recursive step with initial value for context variable. This way user does not have to provide initial value.

<pre><code>incIncList' :: Num a => [a] -> [a]
incIncList' xs = inc **0** xs
  where inc _ []     = []
        inc n (x:xs) = x + n : inc (n+1) xs</pre></code>

## Explicitly recursive functions
Recurse down until we "hit" the base case, and then build up the result incrementally as we return from the recursive calls. 

_The result is built up while on our way back._

<pre><code>fact1 :: (Eq a, Num a) => a -> a
fact1 0 = 1
fact1 x = **x * fact1 (x-1)** -- x has bounded itself to subsequent recursive calls</pre></code>

## Accumulator-style recursive functions
Recurse down and **accumulate** the solution incrementally as we descend. When we "hit" the base case, we
simply return the solution accumulated thus far. 

_There is no need to go back on all the previous recursive steps._

<pre><code>fact2 :: (Eq a, Num a) => a -> a -> a   -- the second arg. is the accumulator
fact2 0 n = n
fact2 x n = fact2 (x-1) (x*n)           -- nothing is bounded to our recursive call</pre></code>

* Accumulator-style definitions are of less complexity (space complexity, but sometimes also time complexity).

## Tail recursion

### Non-tail recursive functions
When a recursive call is a part of a larger expression (x bounded to recursive call in explicitly recursive example), to be able to compute the value of the expression we first have invoke the recursive function. 

`fact1 x = x * fact1 (x-1)`

It is only after the recursive call returns that we can compute the value of the whole expression.

<pre><code>fact1(5)
5 * fact1(4)
5 * (4 * fact1(3))
5 * (4 * (3 * fact1(2)))
5 * (4 * (3 * (2 * fact1(1))))
5 * (4 * (3 * (2 * 1)))         <- Only now we can start calculating the result!
15</pre></code>

Expression can be reduced only after we've reached the base case. This is accomplished by storing the **context** and the **return address** on **stack** for each recursive call. 

Usually it is explicitly recursive style functions that are non-tail recursive, intermediate result is combined with return value of the subsequent recursion call.

* If there is only one recursive call, and it's invoked 'n' times, then the space complexity will be O(n)

### Tail recursive functions
Brent Yorgey
> A recursive function is tail recursive if the final result of the recursive call is the final result of the function itself.  If the result of the recursive call must be further processed (say, by adding 1 to it, or consing another element onto the beginning of it), it is not tail recursive.

When a recursive call is NOT a part of a larger expression, then no structure is built as we recurse down.

There is nothing that is waiting to be computed AFTER the recursive call is completed. In this case, we don't even need to store the return address on stack. Instead, we can simply make the recursive call with new parameters. That allows to the compiler to detect that a function is tail recursive and optimize the code, so called _Tail call optimization_.

* Nothing has to be stored on stack, the space complexity is constant, O(1)

This is usually achived with accumulator-style recursive functions. We pass intermediate result (accumulator) as function argument to each new recursive call.

Because Haskell is lazy, the accumulator will not be fully evaluated and might grow gradually in memory, causing a MEMORY LEAKAGE. Using accumulators only makes sense if they are STRICT.