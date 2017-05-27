# WORK IN PROGRESS

**NOTE:**

* The documentation is still on going.
* The examples can be wrong and change at any time.
--------

> The Factory pattern is another creational pattern concerned with the notion of creating objects. Where it differs from the other patterns in its category is that it doesn't explicitly require us to use a constructor. Instead, a Factory can provide a generic interface for creating objects, where we can specify the type of factory object we wish to be created.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book/#categoriesofdesignpatterns)

## How to use

### Basic

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

let Factory = patterns.factoryBuilder().build();
let factory = new Factory();
factory.add('object', arg => ({test: arg}));

factory.create('product', 'testing'); // {test: 'testing'}
```

### Medium

```js
import patterns from 'go-patterns';

class Car {
  constructor(vin, make, type) {
    this.vin = vin;
    this.make = make;
    this.type = type;
  }
}

let CarFactory = patterns.factoryBuilder({
  constructor(id, name, location) {
    this.factoryName = name;
    this.factoryId = id;
    this.factoryLocation = location;
  },
  publics: {
    getFactoryName() {
      return this.factoryName;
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
    this.name = 'mazda3';
    super(vin, 'Mazda', type);
    this.doors = doors;
  }
}

let mazdaFactory = new CarFactory(1, 'Mazda', 'San Diego, CA, United States');
mazdaFactory.add('mazda3', Mazda3);
mazdaFactory.getFactoryName(); // Mazda
mazdaFactory.create('mazda3', 'vin1', CarFactory.carTypes.sedan, 4); // Car { name: 'mazda3', vin: 'vin1', make: 'Mazda', type: 2, doors: 4 }
```

### Hard

