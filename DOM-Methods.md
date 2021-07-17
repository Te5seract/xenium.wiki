## attr(action, value)

The attr method sets, removes, gets and checks if an attribute exists.

_**action**_

The action parameter is completely case insensitive

"set", "setAttr", "setAttribute" or "apply" are all valid actions to set an attribute

"del", "delAttr", "deleteAttribute", "remove", "removeAttr" or "removeAttribute" are all valid actions to remove an attribute

"get", "getAttr" or "getAttribute" are all valid actions to get an attribute

_**value**_

The value is only used when setting an attribute, multiple attributes can be set within the one method, eg:

`x(".elem").attr("set", "id=elem, title=Title")`

Each attribute and its value must be separated by an "=".

**Returns - array or string**

In the case that multiple elements are selected, values will be returned as an array. Otherwise if a single element is selected a string will be returned.

***

## classList(action, value)

The classList method can add, remove, swap or check for a class.

_**action**_

The action parameter is completely case insensitive

"+" or "add" are all valid actions to add a class

"delete", "remove" or "-" are all valid actions to remove a class

"swap" or "switch" are all valid actions to swap a class

"has", "hasClass" or "contains" are all valid actions to check if a class exists

_**value**_

The value parameter is required

`x(".elem").classList("+", "new-class");` adds a class

`x(".elem").classList("-", "new-class");` removes a class

`x(".elem").classList("swap", "new-class >> old-class");` to swap a class (the replacement class appears before the ">>")

`x(".elem").classList("has", "new-class");` checks if "new-class" exists on the selected elements class list

**returns - any**

***

## css(css, append)

The css method applies css directly to the selected element. 

_**css**_

The css is written like normal css as a string value.

_**append (optional)**_

By default this parameter is set to false. If true, pre-existing css on the selected element will not be overwritten.

**returns - void**