# The Query Selector

The query selector is initialized by simply writing the following:

```javascript
x();
```

This will return the document.

Anything can go into the query selector. However if passing a string do so between square brackets like so:

```javascript
x(["Hi!"]);
```

Console logging this will output `> Xenium ["Hi!"]`

## Selecting

```javascript
x(".elem");
````

This will return an array with just one element within it, classes and ids do not require the "." or "#" to select the element - though it's probably best that css selectors are used for more precision. 

```javascript
x("elem");
```

Queries can also be grouped: 

```javascript
x(".elem1, .elem2, .elem3")
```
