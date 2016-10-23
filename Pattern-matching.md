# Clauses with pattern matching

Function type definition followed with different function definitions for different argument pattern.

<pre><code>magicNumber3 :: Int -> String
magicNumber3 42 = "Yeah!"
magicNumber3 _  = "Nope, try again."
</pre></code>

In comparison with guards ... 

<pre><code>magicNumber :: Int -> String
magicNumber x | x == 42   = "Yeah!"
              | otherwise = "Nope, try again."
</pre></code>

## Order of the pattern definitions

When we call our function, the patterns will be checked from top to bottom until it finds one that matches.

_The most general case should come at the end._

## Pattern matching on tuples

<pre><code>fst' :: (a,b) -> a
fst' (x,_) = x
</pre></code>

## Pattern matching on lists

**Remember**: list is defined as a pair of a head and a tail.

<pre><code>head' :: [a] -> a
head' []    = error "No head to behead"
head' (x:_) = x
</pre></code>

Notice that pattern [x,y] matches list with exactly two elements, while pattern (x:y:_) will match list with two or more elements.

We can also do pattern match in list comprehensions.

All patterns within a list comprehension are irrefutable in the sense that they cannot cause an error. If an element doesn't match a pattern, it is simply skipped.

<pre><code>singletonElems :: [[a]] -> [a]
singletonElems xs = [x | [x] <- xs]</pre></code>

## Irrefutable patterns
Irrefutable patterns patterns that will always match, as opposite to refutable patterns that might fail to match.

If all listed patterns are not _irrefutable _, we must make sure that we cover all input cases, that our patterns are **exhaustive**.

"Non-exhaustive patterns" is one of the most common runtime errors in Haskell and one must be very careful for non-exhaustive patterns, specially when dealing with recursion.

For example this will always match:
<pre><code>leaves :: ((a, a), (a, a)) -> [a]
leaves ((x, y), (z, w)) = [x, y, z, w]
</pre></code>

## Underscore pattern '_'

Underscore pattern is the pattern which matches anything without binding.

## As pattern '@'

If we want to 'name' our pattern and access it as a whole later in the function we can do it with so called as-pattern.

<pre><code>spellFirst :: String -> String
spellFirst w@(c:_) = toUpper c : " as in " ++ w</pre></code>

In above example we can access whole string thorough _w_, and first character of the string through _c_.