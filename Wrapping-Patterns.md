# WORK IN PROGRESS (DRAFT)

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

Notes:

1. a pattern needs another pattern without building.
2. there is no point if it is the same pattern (is possible but doesn't do anything).
3. Check [memento's advanced use case](./Memento-Pattern#advance-use-case-undo-redo).

All the patterns in the core library are created using the `createNew()` method exported with the API (see [advanced topics](https://github.com/pgarciacamou/go-patterns/wiki/Creating-Custom-Patterns)). `createNew()` returns a function that dynamically inherits from the options passed to the pattern. When this returned function is executed, it returns a builder object that contains everything needed to build the pattern's constructor.

For example, think about the following singleton:

```js
var patterns = require('go-patterns');

var options = {
  constructor: function() {},
  publics: {},
  statics: {}
};

var mySingletonBuilder = patterns.singleton(options);

var Singleton = mySingletonBuilder.build();
```

We are simply obtaining the builder object and executing the method `build()` to create the pattern's constructor, which then can be used to create instances of. This builder object has the exact same format that we send as options to the pattern with the added functionality of a method called `build()`:

```js
var patternBuilderObject = {
  constructor: function PatternConstructor() {},
  statics: { /* ... */ },
  publics: { /* ... */ },
  build() { /* ... */ }
};
```

Do you see the resemblance now? Again, keep in mind that the builder object contains everything the pattern needs to be created, which was designed to have the same format of the options needed to be passed to any of the patterns. In other words, we can pass this builder object to another pattern and expect it to build itself on top of the current one.

For example, if I were to have a single factory of objects, you could do something as simple as:

```js
var SingletonFactory = patterns.singleton(patterns.factory()).build();
```

Or more verbose:

```js
function SomeFunctionConstructor() {}

var factoryBuilder = patterns.factory({
  constructor: SomeFunctionConstructor,
  publics: {},
  statics: {}
});

var SingletonFactory = patterns.singleton(factoryBuilder).build();

var mySingletonFactoryInstance = new SingletonFactory();
```

Easy, right? Now, you might think that the building of a pattern is then completely recursive, but it is not recursion as the build method is not called for every pattern but once. Remember, the `build()` method assumes that the builder object has everything it needs within the options.

Now, how does the dynamic inheritance work? Well, it builds the pattern by inheriting from the options passed, meaning that the last pattern wrapping everything is the furthest most child.

And you can see that the dynamic inheritance works like a charm:

```js
mySingletonFactoryInstance instanceof SingletonFactory; // => true
mySingletonFactoryInstance instanceof SomeFunctionConstructor; // => true
```

Notice that the Factory was never actually built in that example, it was simply used as a basic __mean to an end__. So what if we needed to check if the instance was a child of Factory? There is still one thing you could do:

```js
mySingletonFactoryInstance instanceof factoryBuilder.constructor; // => true
```

Just do not be fooled by this, as it can lead you to believe that the pattern is already constructed, but it is still missing the static properties. Which raises the question; what if I still need to create the factory before the singleton, will I no longer be able to create the SingletonFactory? Well, as long as you have a hold on the builder object, you can pass it around and use it to create whatever meets your goals.

For example, if we were to have the following code instead:

```js
function SomeFunctionConstructor() {}

var factoryBuilder = patterns.factory({
  constructor: SomeFunctionConstructor,
  publics: {},
  statics: {}
});

var Factory = factoryBuilder.build();
```

But you realized you still need to create a singleton factory after that, you could simply:

```js
var SingletonFactory = patterns.singleton(factoryBuilder).build();

var mySingletonFactoryInstance = new SingletonFactory();
```

And now:

```js
mySingletonFactoryInstance instanceof SingletonFactory; // => true
mySingletonFactoryInstance instanceof SomeFunctionConstructor; // => true
mySingletonFactoryInstance instanceof Factory; // => true
```

**NOTE:** We basically used the `factoryBuilder` object to create two patterns, that is the `Factory` and the `SingletonFactory`. Be aware that using the same builder object to build multiple patterns has a very big caveat! The `build()` method does something extremely important, and that is: extending the `statics` object into the pattern's constructor. In this case, we just built to patterns that have the same static options.

One last thing, all this time I've mentioned that the builder object contains everything needed to build the pattern, but in reality, it contains anything needed in case it is needed to wrap it with a different pattern, meaning that it does not use the options within the object and actually holds a closure to each of the options needed. In other words, if you were to replace the options within the builder object, it wouldn't matter, but if you modify any of the options, as they point to the same object, it will be reflected in the pattern's definition.
