# Query Selector Commands

The query selector takes 2 parameters, the second is optional. The second parameter takes an object.

`x([], {})`

## Contains

The contains command checks to see if the main selector contains a particular node.

The command can work with whatever is passed into the query selector. 

The value of contains can be an array, object, number or string

### Testing an array
`x([1, 2, 3, 4], {contains : 2})`

### Testing HTML Elements
`x(".elem1, .elem2, .elem3", {contains : x(".elem2")})`


**Returns - _Boolean_**

