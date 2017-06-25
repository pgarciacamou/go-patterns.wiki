# WORK IN PROGRESS DRAFT

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

> The Flyweight pattern is a classical structural solution for optimizing code that is repetitive, slow and inefficiently shares data. It aims to minimize the use of memory in an application by sharing as much data as possible with related objects (e.g application configuration, state and so on).
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

## How to use

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

let Flyweight = patterns.flyweight().build();
let flyweight = new Flyweight();
let someObject = flyweight.create('someObject', { test: 'testing' });
let sameObject = flyweight.create('someObject', { test: 'should not overwrite previous object' });

console.log(flyweight.flyweights['someObject'].test); // testing
console.log(flyweight.flyweights['someObject'] === someObject); // true
console.log(flyweight.flyweights['someObject'] === sameObject); // true
```

### Verbose Use Case

```js
import patterns from 'go-patterns';


```
