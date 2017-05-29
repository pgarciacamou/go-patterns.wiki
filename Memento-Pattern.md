# WORK IN PROGRESS

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

> Capture an object's internal state to be able to restore it later.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

The book doesn't give an implementation or much of an introduction to this pattern, so I have to go off the road. The memento implementation within *go-patterns* converts an object to/from JSON to be able to store it.

## How to use

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

let Memento = patterns.memento().build();
let memento = new Memento();
let key = memento.add({test: 'testing'});

console.log(memento.get(key)); // => { test: 'testing' }
```

### Advance Use Case: Undo Redo.

Using Memento to hold a state, Command to run methods, and ChainOfResponsibility to [](./Customize-Patterns) we can build an UndoManager. [](./Wrapping-Patterns) allow us to build a pattern on top of another.

```js
import patterns from 'go-patterns';


```