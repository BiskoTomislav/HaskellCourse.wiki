## Strongly typed

Haskell is strongly typed, which means that restrictions are imposed to which type can be used where.

## Statically typed

Haskell is also statically typed or in other words, in Haskell the type of each expression is known at compile time and the code can be checked for type errors by the compiler or the interpreter.

## Checking types

We can check expression or function type in GHCi with ':type' or ':t' command.

`:type 'c'`

This will yield 'c' :: Char. We got value before :: sign and type name after.

Functions also have types. Function types will tell us what arguments function expects, of which type and what type function returns.

## Type annotation

It is a good habit always to provide the type of the function (a "type signature" or a "type annotation") above function definition.

<pre><code>addPairs :: [(Int, Int)] -> [Int]
addPairs xs = [ x + y | (x, y) <- xs]</pre></code>

Type annotations are not mandatory, but they are good practice because:

1. Type annotations serve as documentation.
2. Type annotations help us to clarify what function should actually do, before we even start writing it.
3. Type annotations enable us to detect type errors: if the type of the definition does not match against the provided type, the compiler will  complain, because the HM system will detect an inconsistency.