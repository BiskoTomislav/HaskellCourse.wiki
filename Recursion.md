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
maximum' [x] = x                            -- base case
maximum' (x:xs)                             -- step
    | x > maxTail = x  
    | otherwise = maxTail  
    where maxTail = maximum' xs             -- recursion call
</pre></code>

Very common idiom when doing recursion with lists is to use pattern matching to split a list into a head and a tail.

`(x:xs)`, `(x:y:xs)` or `(x:y:_)` etc.

## Explicitly recursive

## Accumulator-style recursive