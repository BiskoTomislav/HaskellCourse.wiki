The tuple in Haskell is a type that allows you to store and pass around multiple values within a single value. [2]

## Creating tuples

`pair = (1, 2)`

`pair = ("Vatroslav", "Lisinski")`

`triplet = (10, 1, 8)`

`triplet = ("Vatroslav", "Lisinski", 1819)`

List of pairs:

`pairs = [(1,2),(3,4),(5,6)]`

## Assigning values to tuples:

`(a,b) = (1,2)`

This way we will set a to 1 and b to 2.

## 'zip' function

Takes two list and makes pairs of elements at the same index from both lists.

`pairs = zip [1,2,3] "abc"`

This will yield _[(1, 'a'), (2, 'b'), (3, 'c')]_.

## 'zip3' function

Similar to zip, but takes three lists and produces list of triplets.

`triplets = zip3 [0..10] ['A'..] [100..]`