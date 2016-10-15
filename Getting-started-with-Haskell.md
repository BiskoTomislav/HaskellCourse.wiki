# Haskell Platform

To set up environment on your computer go to [https://www.haskell.org/platform/](https://www.haskell.org/platform/) and follow instructions for your operating system.

Once done, run GHCi (Glasgow Haskell Compiler in interactive mode) and your favorite text editor and you are set to start program in Haskell.

Make file with .hs prefix, for example practice.hs and load it into GHCi with _:l practice_ or _:load practice_ command, later when file is updated with new code reload it with _:r practice_ or _:reload practice_ command.

Once file is loaded, Haskell function we put in practice.hs file will be available for us to play with in GHCi.

# Defining values and functions

Setting up a value is very simply done as follows

`x = 2`

Now x will be associated with integer value 2 and we can use it as represent of number 2 in our code. For example:

`y = 40 + x` 

We define our functions in a similar way as values. 

`inc n = n + 1`

First, we state function name, then we put zero, one or more function arguments, all separated with spaces. After arguments there is equal sign = that is followed with function body. While doing all that we are trying to avoid parentheses as much as possible, to make it as Haskellish as possible.

In Haskell language functions are first class citizens, which means we can use them in the same way we would expect to use other data types such as integers, floats, strings or our own defined type. 

More precisely we can pass functions as arguments to other functions and get function as return value from another function. But more on that later.