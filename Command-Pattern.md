> The Command pattern aims to encapsulate method invocation, requests or operations into a single object and gives us the ability to both parameterize and pass method calls around that can be executed at our discretion. In addition, it enables us to decouple objects invoking the action from the objects which implement them, giving us a greater degree of overall flexibility in swapping out concrete classes (objects).
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

## How to use

### Instance Methods

`execute(methodName, ...args)` Runs a method within the instance. If a method doesn't exist it will return undefined.
  * `methodName` (type: String) Method that will be executed.
  * `args` List of arguments passed to the method being executed.

## Examples

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
var patterns = require('go-patterns');

var Command = patterns.command().build();
var command = new Command();
command.run = () => 'running';
console.log(command.execute('run')); // => running
```

### Verbose Use Case

```js
var patterns = require('go-patterns');

var Command = patterns.command({
  publics: {
    run: () => 'running',
    stop: () => 'stopped'
  }
}).build();
var command = new Command();
console.log(command.execute('run')); // => running
console.log(command.execute('stop')); // => stopped
```

### Advanced Use Case Example: Undo-Redo.

This implementation also uses the [Customizing Patterns](./Customizing-Patterns) advanced functionality, which requires you to fully understand how a pattern inner implementation works to be able to modify it. This UndoManager could extend go-patterns as an extra pattern, which you can see in [Creating Custom Patterns](./Creating-Custom-Patterns).

```js
var patterns = require('go-patterns');

var UndoManager = patterns.command({
  constructor: function() {
    this.pit = new UndoManager.Node();
    this.methods = {};

    // shadow original method
    var execute = this.execute.bind(this);
    this.execute = (...args) => {
      execute('run', ...args);
      this._onExecute(...args);
    };
  },
  statics: {
    Node: function(data) {
      this.data = data;
      this.previous = null;
      this.next = null;
    },
    implementsIUndoRedo: (function () {
      var IUndoRedo = ['run', 'undo', 'redo'];
      return obj => IUndoRedo.map(method => obj[method] instanceof Function).reduce((a, b) => a && b);
    })()
  },
  publics: {
    _onExecute(...args) {
      var pit = new UndoManager.Node(args);
      pit.previous = this.pit;
      this.pit.next = pit;
      this.pit = pit;
    },
    add(method, obj) {
      if(UndoManager.implementsIUndoRedo(obj)) {
        this.methods[method] = obj;
      }
    },
    run(method, ...args) {
      return this.methods[method] && this.methods[method].run(...args);
    },
    undo() {
      if(this.pit.previous === null) {
        return;
      }
      var methodName = this.pit.data[0];
      this.methods[methodName] && this.methods[methodName].undo.apply(null, this.pit.data.slice(1));
      this.pit = this.pit.previous;
    },
    redo() {
      if(this.pit.next === null) {
        return;
      }
      this.pit = this.pit.next;
      var methodName = this.pit.data[0];
      this.methods[methodName] && this.methods[methodName].redo.apply(null, this.pit.data.slice(1));
    }
  }
}).build();
var undoManager = new UndoManager();

var x = 0;
undoManager.add('increaseCounterBy', {
  run: (val) => x += val,
  redo: (val) => x += val,
  undo: (val) => x -= val
});
undoManager.execute('increaseCounterBy', 1);
console.log(x); // => 1
undoManager.undo();
console.log(x); // => 0
undoManager.redo();
console.log(x); // => 1
```
