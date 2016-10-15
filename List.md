## List definition

One way of defining list is just putting list members separated with comma inside square brackets.

`listOfNumbers = [1, 2, 3]`

All elements in the list must be of the same type. We say that list in Haskell are homogeneous.

This wont work in Haskell:

`myList = [1,'a',3]`

### Cons operator ':'

Another way is to use so called _cons_ operator, it is binary operator that on the left side has one element of the list and on the right side has the remaining list.

`listOfNumbers' = (1:(2:(3:[])))`

which is equivalent to

`listOfNumbers'' = 1:2:3:[]`

We can use _cons_ operator to avoid limitation of concatenating character with string, to some extent.

This wont work:

`'H' ++ "askell"`

but, since String is a list of characters, we can concatenate it this way

`'H' : "askell"`

## Accessing element of the list through index with '!!'

We can access element of the list by index. Indexing starts from 0.

This will yield first element of the list:

`listOfNumbers !! 0`

In Haskell list are represented as trees. We need to consider it when accessing member of the list with index. This operation is more expensive than accessing member of the array data structure with index.

## Operations on the lists

### Concatenation '++'

We can concatenate two list with '++'

`[1, 2, 3] ++ [4, 5, 6]`

### Singleton list

It is useful sometimes to make a list of one single element

`listify x = [x]`

or

`listify' x = x : []`

### 'head' function

Returns first element of the list

`firstLetter = head "Haskell"`

``firstNumber` = head [1, 2, 3]``

### 'tail' function

Returns everything but first element of the list

`listTail = tail "Haskell"`

``listTail` = tail [1, 2, 3]``

### 'init' function

Returns everything but last element of the list

### 'last' function

Returns last element of the list

### 'take' function

Returns first n elements of the list

### 'drop' function

Drops first n elements of the list and returns list with remaining elements

### 'reverse' function

Returns list in reverse order.