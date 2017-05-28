# WORK IN PROGRESS

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

> The Singleton pattern is thus known because it restricts instantiation of a class to a single object. Classically, the Singleton pattern can be implemented by creating a class with a method that creates a new instance of the class if one doesn't exist. In the event of an instance already existing, it simply returns a reference to that object.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

## How to use

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

let Singleton = patterns.singleton().build();
let singleton = new Singleton();
singleton.key = 'value';

console.log(new Singleton() === singleton) // => true
console.log(singleton.key) // => value
```

### Verbose Use Case

```js
import patterns from 'go-patterns';

let Collection = patterns.singleton({
  constructor: function() {
    this.numOfMethods = 0;
  },
  publics: {
    addMethod(name, fn, ctx) {
      if(this[name] || this.numOfMethods >= Collection.maxMethods) {
        return;
      }
      this[name] = (ctx && fn.bind(ctx)) || fn;
      this.numOfMethods++;
    }
  },
  statics: {
    maxMethods: 2
  }
}).build();

let collection = new Collection();

collection.addMethod('double', x => x * 2);
collection.addMethod('sqr', x => x * x);
collection.addMethod('notAdded', () => {});

console.log(collection.numOfMethods); // => 2
console.log(collection.double(2)); // => 4
console.log(collection.sqr(3)); // => 9
console.log((new Collection()).numOfMethods) // => 2
```

### Advanced Use Case Example: Singleton.

```js
import patterns from 'go-patterns';


```
