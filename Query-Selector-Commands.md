# Query Selector Commands

The query selector takes 2 parameters, the second is optional. The second parameter takes an object.

`x([], {});`

## Contains

The contains command checks to see if the main selector contains a particular node.

The command can work with whatever is passed into the query selector. 

The value of contains can be an array, object, number or string

### Testing an array
`x([1, 2, 3, 4], {contains : 2});`

### Testing HTML Elements
`x(".elem1, .elem2, .elem3", {contains : x(".elem2")});`


**Returns - _Boolean_**

***

## Node

The node command overrides the query selector, it can return either an array (if multiple nodes are selected) or the node itself.

`x([], {node : ".elem");` output: `<div class="elem"></div>`

`x([], {node : ".elem {all}");` output: _array_

***

## Value

If an input is selected the value command will set the value of the input, it can work with multiple inputs.

`x(".input", {value: "New Value"});`

**Returns _void_**

## Replace

The replace command replaces the selected element or elements with the type of element passed into the selector.

_before_

`<div class="elem"></div>`

`x(".elem", {replace : "textarea");`

_after_

`<textarea class="elem"></textarea>`













