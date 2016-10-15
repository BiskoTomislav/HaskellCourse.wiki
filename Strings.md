Strings in Haskell are defined between double quotes:

`name = "Tomislav"`

### Concatenating with ++

String concatenation is done with double plus infix function:

`fullName = name ++ " " ++ Bisko`

### Length

We can use _length_ function to get length of string, or any list for that matter.

`length "Haskell is functional programming language!"`

### Char

In Haskell strings are actually lists of characters, single char is of _Char_ type.

With that said, we can then define our character with single quotes:

`firstLetter = 'T'`

However, we cannot concatenate single character and string with ++ 

This wont work:

`'H' ++ "askell"`

