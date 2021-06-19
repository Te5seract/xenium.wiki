#Query Selector Flags

The Xenium library makes use of what I call _query flags_ these are used to give as much control over the query selecting as possible.

flags are written in the query selector between curly brackets, like so: "{all}"

Flags are also case insensitive

***

## Document Flag

The document flag - although redundant for the main selector - will get the document.

### Methods
`x("{#}")` `x("{dom}")` `x("{d}")`

**Returns - _array_**

Each of these will return the document object.

***

## Body Flag

The body flag will return the body element

### Methods
`x("{body}")` `x("{b}")`

**Returns - _array_**
Each of these will return the body element

***

## Window Flag

The window flag returns the window object

### Methods
`x("{w}")`

**Returns - _array_**
This will return the window object

***
## Head Flag

The head flag will return the document head

### Methods
`x("{head}")` `x("{h}")`

**Returns - _array_**
This will return the document's head element



