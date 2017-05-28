# WORK IN PROGRESS

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

> The Command pattern aims to encapsulate method invocation, requests or operations into a single object and gives us the ability to both parameterize and pass method calls around that can be executed at our discretion. In addition, it enables us to decouple objects invoking the action from the objects which implement them, giving us a greater degree of overall flexibility in swapping out concrete classes (objects).
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

## How to use

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

Command = commandBuilder({
  publics: {
    run() {}
  }
}).build();
command = new Command();
command.execute('someMethod', 'test');
```

### Verbose Use Case

```js
import patterns from 'go-patterns';


```

### Advanced Use Case Example: .

```js
import patterns from 'go-patterns';


```
