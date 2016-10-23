# Clauses with pattern matching

Function type definition followed with definitions for that match specific argument pattern.

<pre><code>magicNumber3 :: Int -> String
magicNumber3 42 = "Yeah!"
magicNumber3 _  = "Nope, try again."
</pre></code>

In comparison with guards ... 

<pre><code>magicNumber :: Int -> String
magicNumber x | x == 42   = "Yeah!"
              | otherwise = "Nope, try again."
</pre></code>

## Pattern matching on tuples

<pre><code>fst' :: (a,b) -> a
fst' (x,_) = x
</pre></code>

## Irrefutable patterns
Patterns that will always match, as opposite to refutable patterns that might fail to match.

For example:
<pre><code>leaves :: ((a, a), (a, a)) -> [a]
leaves ((x, y), (z, w)) = [x, y, z, w]
</pre></code>