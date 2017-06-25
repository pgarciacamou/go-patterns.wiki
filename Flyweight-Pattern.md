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

console.log(flyweight.flyweights['someObject'].test); // => testing
console.log(flyweight.flyweights['someObject'] === someObject); // => true
console.log(flyweight.flyweights['someObject'] === sameObject); // => true
```

### Verbose Use Case

This little example shows memoization with a factorial algorithm using flyweight.

```js
import patterns from 'go-patterns';

let FactorialMemoizationFlyweight = patterns.flyweight({
  constructor: function() {
    // shadowing
    this.create = this.create.bind(this);
  },
  publics: {
    heuristic(val) {
      return this.flyweights[`${val}`] = this.flyweights[`${val}`] || this.factorial(val);
    },
    factorial(val) {
      if(val <= 1) return 1;
      return val * this.factorial(val - 1);
    }
  }
}).build();

factorialMemoizationFlyweight = new FactorialMemoizationFlyweight();

[2, 3, 4, 4].forEach(factorialMemoizationFlyweight.create);

console.log(factorialMemoizationFlyweight.flyweights); // => { '2': 2, '3': 6, '4': 24 }
```

### Advanced 