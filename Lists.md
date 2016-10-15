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

## Infinite functions on lists

In Haskell some of functions that work with lists create infinite lists. Functions like that if invoked on their own will run forever (or at least until run out of memory or until we forcefully interrupt it).

Why would functions like that ever be useful comes from Haskell property of being lazy. Haskell does prolongs evaluation until the moment it really needs to.

This gives us possibility to play with infinity. 

### 'repeat' function

Takes one element of any type as argument and creates list with infinite number of that elements, like we said if called on its own it will never stop. What we need is some bounds.

This will never stop and it will create ['a', 'a', 'a' ... ]:

`infLst = repeat 'a'`

### 'cycle' function

Similar as repeat except it takes some list as argument, and creates infinite list filling it in cycles with elements of provided list.

This will never stop and it will create [1, 2, 3, 1, 2, 3, 1, 2 ... ]:

`infLst = cycle [1, 2, 3]`

### 'replicate' function

As we said, we need some boundaries with functions that work into an infinity.

For example, we could write replicate function as follows:

`replicate' n x = take n $ repeat x`

We can think of it like this, as Haskell is really lazy, it doesn't want to work any more than it needs and it will constantly check if it can be done with work, once it realizes that it have had returned n elements, it will stop creating infinite list with _repeat_ function.

Actually, there is already replicate function in Haskell:

`boundedLst = replicate 10 'a'`

## List intervals

We can create lists in a one more way. By specifying its interval, for example:

`firstHundred= [1..100]`

Also we can specify interval step:

`stepLst = [1,3..999]`

It works with characters too:

`alphabet = ['a'..'z']`

### Infinity interval on list

Infinite interval can be defined, and laziness comes to the rescue again:

`myList = take 10 [1..]`

<pre><code>
blanks = repeat ' '
padTo10 s = s ++ take (10 - length s) blanks
</pre></code>

## List of lists

`lst= [[1,2,3],[4,5,6],[7,8,9,10]]`

List of lists of characters

`lst= ["red","green","blue"]`

### 'concat' function

Concatenating list of sublists:

`flatLst= concat [[1,2,3], [1,3,2], [1,2,3]]`

It will yield _[1, 2, 3, 1, 3, 2, 1, 2, 3]_

### 'maximum' function

Gives back maximum element of the list.

### 'minimum' function

Gives back minimum element of the list.

### 'sort' function

Sorts list.

`sortedLst= sort [1,4,5,6,1,2]`

### 'nub' function

Removes duplicates from the list. Name [nub](http://www.thefreedictionary.com/nub) means `essence'.

`essenceOfTheList = nub [1,2,3,1,1,2]`

### 'elem' function

Checks if the list contains element. Returns True or False.

`hasA = elem 'a' xs`

### 'notElem' function

Checks if the list does not contain element. Returns True or False.

`hasNotA = notElem 'a' xs`

### 'null' function

Function 'null' returns True if the list is empty, otherwise it returns False.

`isEmpty = null []`

Three ways to check whether a list is empty:

<pre><code>1. length xs == 0
2. xs == []
3. null xs</pre></code>

Third one is preferred. First one does not work with infinite lists.

## Logical operations

### 'and' function

Takes list of Boolean values and returns true if all elements are True.

`lst = and [True,True,False]`

### 'or' function

Takes list of Boolean values and returns true if at least on element is True.

`lst = or [True,True,False]`

## List comprehension

One more way to build lists is _list comprehensions_, also called list builders or set builder notation.

It is very simple and powerful way of creating lists.

In square brackets we define action done on list elements, we put | sign and then define one or more element generators, usually extracting elements from some list. After that we can define zero, one or more filters that will be applied to elements from generators.

_[action | generator, filter]_

`evenDoubles = [x*2 | x <- [1..100], even x]`