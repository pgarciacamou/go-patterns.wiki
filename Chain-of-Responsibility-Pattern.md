# WORK IN PROGRESS

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

> A way of passing a request between a chain of objects to find the object that can handle the request.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

The book doesn't give an implementation or much of an introduction to this pattern, so I have to go off the road. As of version 3.x of *go-patterns*, the Chain of Responsibility pattern will work as a FIFO, contrary to LIFO which is the current behavior.

## How to use

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

let ChainOfResponsibility = patterns.chainOfResponsibility().build();
let chain = new ChainOfResponsibility();
let result = chain
  .add((next, t) => 'should not run')
  .add((next, t) => 2) // doesn't skip so this is the callback that is run.
  .add((next, t) => next()) // runs first and skips.
  .run(1);
console.log(result); // => 2
```

### Verbose Use Case

```js
import patterns from 'go-patterns';


```

### Advance Use Case: .

```js
import patterns from 'go-patterns';


```
