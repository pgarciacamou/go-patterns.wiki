> The Factory pattern is another creational pattern concerned with the notion of creating objects. Where it differs from the other patterns in its category is that it doesn't explicitly require us to use a constructor. Instead, a Factory can provide a generic interface for creating objects, where we can specify the type of factory object we wish to be created.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

## How to use

### Instance Properties

`__classes` (type: Object) [private] Object that holds all the constructors.

### Instance Methods

`add(name, constructor)` Will attach a new constructor to the __classes object based on the string. Throws error if the name is repeated.
  * `name` (type: String) Alias to be given to the constructor in the __classes object.
  * `constructor` (type: Function) Used to create new instances.

`create(name, ...args)` Will create a new instance from the constructor.
  * `name` (type: String) Alias of the constructor to be instantiated.
  * `args` (type: Anything) Arguments to be passed to the constructor.

## Examples

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
var patterns = require('go-patterns');

var Factory = patterns.factory().build();
var factory = new Factory();
factory.add('product', function (arg) {
  this.test = arg;
});
console.log(factory.create('product', 'testing')); // => { test: 'testing' }
```

### Verbose Use Case

```js
var patterns = require('go-patterns');

class Car {
  constructor(vin, make, type) {
    this.vin = vin;
    this.make = make;
    this.type = type;
  }
}

var CarFactory = patterns.factory({
  constructor: function(id, name, location) {
    this.factoryName = name;
    this.factoryId = id;
    this.factoryLocation = location;
  },
  publics: {
    getFactoryName() {
      return `${this.factoryName} #${this.factoryId}`;
    }
  },
  statics: {
    carTypes: {
      truck: 1,
      sedan: 2,
      sport: 3
    }
  }
}).build();

class Mazda3 extends Car {
  constructor(vin, type, doors) {
    super(vin, 'Mazda', type);
    this.name = 'mazda3';
    this.doors = doors;
  }
}

var mazdaFactory = new CarFactory(1, 'Mazda', 'San Diego, CA, United States');
mazdaFactory.add('mazda3', Mazda3);
var yourMazda = mazdaFactory.create('mazda3', 'vin1', CarFactory.carTypes.sedan, 4);

console.log(mazdaFactory.getFactoryName());
// => Mazda #1
console.log(yourMazda);
// => Mazda3 { vin: 'vin1', make: 'Mazda', type: 2, name: 'mazda3', doors: 4 }
```

### Advanced Use Case Example: Factory of factories.

```js
var patterns = require('go-patterns');

var { factory } = patterns;
var CarFactory = factory().build();
var FactoryOfCarFactories = factory().build();

var factoryOfCarFactories = new FactoryOfCarFactories();
factoryOfCarFactories.add('car-factory', CarFactory);

class Civic {
  constructor(vin) {
    this.vin = vin;
  }
}

var honda = factoryOfCarFactories.create('car-factory');
honda.add('civic', Civic);

console.log(honda.create('civic', 'vin2')); // => Civic { vin: 'vin2' }
```
