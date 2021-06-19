# The Query Selector

The query selector is initialized by simply writing the following:

`x()`

This will return the Xenium object.

Anything can go into the query selector. However if passing a string do so between square brackets like so:

`x(["Hi!"])`

Console logging this will output `> Xenium ["Hi!"]`

## Selecting

`x(".elem")`

This will return an array with just one element within it, classes and ids do not require the "." or "#" to select the element - though it's probably best that css selectors are used for more precision. 

`x("elem")`

This will return an array with one element if it has the id or class of "elem".