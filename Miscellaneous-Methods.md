## value(type)

The value method gets the value of an element or multiple elements. 
This method cannot be chained. If the main selector has many elements selected then this method will return an array. If the main selector only has a single element selected only a single boolean is returned.

_**type:** string (optional)_

(optional) the type of value to get. If this parameter is not used then 
it's assumed that the value is for an input node

get attribute values:

use the attribute name, eg: `"class"`

get text content: `"text"` or `"textContent"`

get html content: `"html"` or `"innerHTML"`

get outer html content: `"outer"` or `"outerHTML"`

**Returns - array or string**

***

## checked()

The checked method returns the checkbox input if it has been checked.

If a single element has been selected in this method will return a single boolean value. If multiple elements have been selected multiple values will be returned in an array format.

**Returns - array or boolean**

***

## copy(text)

The copy method copies text to the clipboard.

_**text:** string_

The text to copy to the clipboard.

**Returns void**

***

## unravelArray(array)

The unravel array method unravels arrays that are unnecessarily nested, eg: `[[[1, 2, 3]]] to [1, 2, 3]`

_**array:** array_

The array to unravel.

**Returns void**

***

## htmlToString(array)

This method turns an HTML node array into an array of strings.

_**array:** array (optional)_

If this parameter is blank this method will look to the main selector for a node list.

**Returns - string**

***

## strEscape(text)

This method escapes regular expression sensitive characters.

_**text:** string_

The text to escape.

**Returns void**

***

## foreach(callback)

iterates through arrays or objects

_**callback:** function_

the callback function takes two parameters. 

_**Param 1:** the iterated item_

_**Param 2:** the iterated item index_

**Returns void**