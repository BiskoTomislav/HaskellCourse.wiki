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

### 'toUpper' function

Turns character to upper case.

`toUpper 's'`

We need _import Data.Char_ for this function.

### 'isUpper' function

Checks if character is upper case.

`isUpper 's'`

We need _import Data.Char_ for this function.

### 'toLower' function

Turns character to lower case.

`toLower 's'`

We need _import Data.Char_ for this function.

### 'isLower' function

Checks if character is lower case.

`isLower 's'`

We need _import Data.Char_ for this function.

## Tokens

### 'words' function

Splits string into by spaces.

`ws = words "I think we agree, the past is over."`

### 'lines' function

Splits string by lines.

`ls = lines "First line\nSecond line"`

### 'unlines' function

Concatenating lines into a single string:

`stream = unlines ls`