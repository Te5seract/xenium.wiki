#Query Selector Flags

The Xenium library makes use of what I call _query flags_ these are used to give as much control over the query selecting as possible.

flags are written in the query selector between curly brackets, like so: "{all}"

Flags are also case insensitive and can also be used in selector groups!

```javascript
x(".elem1 {all}, .elem2 {2}, .elem3 {odd}");
```

***

## Document Flag

The document flag - although redundant for the main selector - will get the document.

### Methods
```javascript
x();

x("{#}");

x("{dom}");

x("{d}");
```

**Returns - _array_**

Each of these will return the document object.

***

## Body Flag

The body flag will return the body element

### Methods
```javascript
x("{body}"); 

x("{b}");
```

**Returns - _array_**
Each of these will return the body element

***

## Window Flag

The window flag returns the window object

### Methods
```javascript
x("{w}");
```

**Returns - _array_**
This will return the window object

***
## Head Flag

The head flag will return the document head

### Methods
```javascript
x("{head}"); 

x("{h}");
```

**Returns - _array_**
This will return the document's head element

## The Flags

The flags also work in conjunction with the query selector, eg:

```javascript
x(".elem {all}");
```

The above will return an array of all elements with the class "elem"

### Methods
**All**

`{all}` or `{*}`: fetch all elements

**Even**

`{even}` or `{evn}` : fetch all elements that are an even index in relation to the document or selected element

**Odd**

`{odd}` : fetch all elements that are an odd index in relation to the document or the selected element

**Direct**

`{1}` : fetch the first element in relation to the document or the selected element

**Last**

`{last}` : fetch the last element of its kind in relation to the document or selected element

**Range**

`{1 > 3}` : fetch all elements whose index (relative to the document or selected element) is the first through to the third

**Group**

`{1, 3, 5}` : fetch all elements whose index (relative to the document or selected element) is the first, third and fifth.

**Random**

The random flag includes a little logic to select a single random element:
`{rand = single}` or `{random = single}`

Select multiple random elements
`{rand = all}` or `{random = all}`










