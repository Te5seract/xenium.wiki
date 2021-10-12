## events(types, callback)

The events method can group multiple different events under one umbrella.

_**types**_

Event types work like the first parameter you would pass into an event listener method in vanilla JavaScript.
You can group multiple events in one call. 
```javascript
// vanilla JS 
document.addEventListener("click", clickEvent);

// Xenium
x().events("click", (e, t) => {});

// grouping multiple events
x().events("click, mousemove, mousedown", (e, t) => {});
```

_**types:** string_

The type of events to perform

_**callback:** function_

The callback function can take 2 parameters, the `e` parameter is the event object.
The event object has a couple of extra methods added to it. 
See below documentation of e.isTarget() and e.isEvent()

**Returns - void**

***

## e.isTarget(identifier, callback)

The is target method checks to see if the clicked target contains the class or id that was passed into the isTarget method.

_**identifier:** string_

The selector identifier of the event target

_**callback:** function_

If the identifier has been found this callback function will execute. If this method is not used this method will return a boolean value.

**Returns - boolean or void**

***

## e.isEvent(eventType, callback)

Executes if the type of event performed is the same as the type of event passed into the isEvent method.

_**eventType:** string_

The event type to check for.

_**callback:** function_

If the event type has been found this callback function will execute. If this method is not used this method will return a boolean value.

**Returns - boolean or void**