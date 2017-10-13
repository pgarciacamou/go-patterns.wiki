All patterns are constructed on the *go* and can be wrapped around each other (see [advance topics](#advance-topics)). All the patterns take in an optional options object that is used to create the pattern. The patterns return a *builder* object which is used to build the pattern class OR by other patterns for advanced functionality.

I realize that the pattern implementations in this library are very shallow and basic but that is the idea, something simple and trustworthy.

### Options [Object] (optional)

1. **constructor** [Function] (optional)
   * used as a constructor for when creating a new instance of the pattern.
   * note: although some transpilers will make it work, [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) and [method definitions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions) do not work as they do not have a `prototype` property.
2. **publics** [Object] (optional)
   * methods or props that will be appended as the prototype of the pattern constructor.
   * all new instances of the pattern will have access to anything defined within the object.
   * when wrapping patterns (see [advanced functionality](https://github.com/pgarciacamou/go-patterns/wiki/Wrapping-Patterns)) the **publics** object is applied to the outermost pattern *prototype* only.
3. **statics** [Object] (optional)
   * same as *publics* but everything within this object will be appended to the constructor rather than the prototype.
   * when wrapping patterns (see [advanced functionality](https://github.com/pgarciacamou/go-patterns/wiki/Wrapping-Patterns)) the **statics** object is applied to the outermost pattern *constructor* only.

```js
var options = {
  constructor: function() {},
  publics: {},
  statics: {}
};
var Pattern = pattern(options).build();
var instance = new Pattern();
```

# Patterns

Before we begin, please feel free to contribute to the core library as I'm open to any constructive ideas to improve it. That means, if the wiki is wrong, or you want to add a new pattern, or you have questions, or if you believe that a pattern is incorrect, could be simplified even further, could be improved, needs some fixes, or it is entirely wrong, please create an issue and/or PR.

Now, there are multiple examples (usually 3) per pattern, the **examples are based on made up problems** which can be exaggerated or simplified to function as mere illustrations on how to use each of the features of the pattern at hand and the *go-patterns* library. In other words, the example might not be a real-life solution for the problem illustrated.

## Creational

> Creational design patterns focus on handling object creation mechanisms where objects are created in a manner suitable for the situation we're working in. The basic approach to object creation might otherwise lead to added complexity in a project whilst these patterns aim to solve this problem by controlling the creation process.
> 
> Some of the patterns that fall under this category are Constructor, Factory, Abstract, Prototype, Singleton, and Builder.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

1. [Factory](./Factory-Pattern)
2. [Singleton](./Singleton-Pattern)

## Behavioral

> Behavioral patterns focus on improving or streamlining the communication between disparate objects in a system.
>
> Some behavioral patterns include Iterator, Mediator, Observer, and Visitor.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

1. [Command](./Command-Pattern)
2. [Mediator](./Mediator-Pattern)
3. [Memento](./Memento-Pattern)
4. [Publish Subscribe](./Publish-Subscribe-Pattern)
5. [Chain of Responsibility](./Chain-of-Responsibility-Pattern)

## Structural

> Structural patterns are concerned with object composition and typically identify simple ways to realize relationships between different objects. They help ensure that when one part of a system changes, the entire structure of the system doesn't need to do the same. They also assist in recasting parts of the system which don't fit a particular purpose into those that do.
>
> Patterns that fall under this category include Decorator, Facade, Flyweight, Adapter, and Proxy.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

1. [Flyweight](./Flyweight-Pattern)

## Architectural

The book does not provide a definition of architectural patterns, so here is a paraphrased sentence:

> Architectural design patterns encourage improved application organization through a separation of concerns.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

I believe creating a single pattern for each of them is difficult to abstract, so I created an MVW pattern that behaves almost exclusively like an MVVM pattern, except that you can modify its behavior.

1. [MVW](./MVW-Pattern)

# Advance topics

Abstracting the patterns can have drawbacks as is the fact that not every pattern implementation in this library will be attractive to you or behave the way you want them to behave. 

I designed this library thinking in future aggregations and enhancements by simply making the core functionality available from the outside. This way you can build your own patterns or improve the ones that are already there.

1. [Wrapping Patterns](./Wrapping-Patterns)
2. [Creating Custom Patterns](./Creating-Custom-Patterns)
3. [Customizing Patterns](./Customizing-Patterns)
