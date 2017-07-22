> A way of passing a request between a chain of objects to find the object that can handle the request.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

The book doesn't give an implementation or much of an introduction to this pattern, so I have to go off the road. As of version 3.x of *go-patterns*, the Chain of Responsibility pattern works as a FIFO queue, contrary to LIFO which was the behavior on 2.x and bellow.

## How to use

### Instance Properties

`chain` (type: Array) Contains all the methods added to the instance.

### Instance Methods

`add(methodDefinition)` Pushes methods into the `chain` array.
  * `methodDefinition(next, ...args)` (type: Function) Method that is executed and the result will be returned to whoever runs the chain.
    * `next()` (type: Function) if executed, it will continue with the next method in the chain until there are no more.

`run(...args)` Executes methods within the chain.
  * `args` List of arguments passed to the methods.

`count()` Returns the number of methods in the chain.

`contains(methodDefinition)` Returns true if the method is found in the `chain` array.

## Examples

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
var patterns = require('go-patterns');

var ChainOfResponsibility = patterns.chainOfResponsibility().build();
var chain = new ChainOfResponsibility();
var result = chain
  .add((next, t) => next()) // runs first and skips.
  .add((next, t) => 2) // doesn't skip so this is the callback that is run.
  .add((next, t) => 'should not run')
  .run(1);
console.log(result); // => 2
```

### Advance Use Case: Method Overloading.

```js
var patterns = require('go-patterns');

var ChainOfResponsibility = patterns.chainOfResponsibility({
  statics: {
    left: 1,
    right: 2,
    down: 3,
    up: 4
  }
}).build();

var handleSwipe = new ChainOfResponsibility()
  .add((next, t) => {
    if(t.swipe_direction !== ChainOfResponsibility.left) { return next(); }
    return "left swipe";
  })
  .add((next, t) => {
    if(t.swipe_direction !== ChainOfResponsibility.right) { return next(); }
    return "right swipe";
  })
  .add((next, t) => {
    if(t.swipe_direction !== ChainOfResponsibility.down) { return next(); }
    return "down swipe";
  })
  .add((next, t) => {
    if(t.swipe_direction !== ChainOfResponsibility.up) { return next(); }
    return "up swipe";
  });

console.log(handleSwipe.run({ swipe_direction: ChainOfResponsibility.up })); // up swipe
console.log(handleSwipe.run({ swipe_direction: ChainOfResponsibility.down })); // down swipe
console.log(handleSwipe.run({ swipe_direction: ChainOfResponsibility.right })); // right swipe
console.log(handleSwipe.run({ swipe_direction: ChainOfResponsibility.left })); // left swipe
console.log(handleSwipe.run({ swipe_direction: 5 })); // undefined
```
