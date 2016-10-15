## Strings in Haskell

Strings in Haskell are defined between double quotes:

`name = "Tomislav"`

### Concatenating with ++

String concatenation is done with double plus infix function:

`fullName = name ++ " " ++ Bisko`

### Char

In Haskell strings are actually lists of characters, single char is of _Char_ type.

With that said, we can then define our single char with single quotes:

`firstLetter = 'T'`

We cannot concatenate single character and string with ++ 

This wont work:

`'H' ++ "askell"`

