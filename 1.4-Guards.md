Guards are similar to math concept of [piecewise-defined function](https://en.wikipedia.org/wiki/Piecewise)

We use it in function definitions. For example to define intervals for score grading:

<pre><code>grade score 
| score < 50 = 1
| score < 63 = 2
| score < 76 = 3
| score < 89 = 4 
| otherwise = 5</code></pre>

**otherwise** is Haskell's keyword.