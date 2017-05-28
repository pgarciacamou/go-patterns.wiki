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

let Command = patterns.command().build();
let command = new Command();
command.run = () => 'running';
console.log(command.execute('run')); // => running
```

### Verbose Use Case

```js
import patterns from 'go-patterns';

let Command = patterns.command({
  publics: {
    run: () => 'running',
    stop: () => 'stopped'
  }
}).build();
let command = new Command();
console.log(command.execute('run')); // => running
console.log(command.execute('stop')); // => stopped
```

### Advanced Use Case Example: Undo-Redo.

This implementation also uses the [Customizing Patterns](../Customizing-Patterns) advanced functionality.

```js
import patterns from 'go-patterns';

let UndoManager = patterns.command({
  constructor: function() {
    this.methods = {};
    this.pit = new UndoManager.Node();

    // shadow original method
    let execute = this.execute.bind(this);
    this.execute = (...args) => {
      execute(...args);
      this._onExecute(...args);
    };
  },
  statics: {
    Node: function(data) {
      this.data = data;
      this.previous = null;
      this.next = null;
    }
  },
  publics: {
    _onExecute(_, ...args) {
      if(_ !== 'run') {
        return this.execute('run', _, ...args);
      }
      let pit = new UndoManager.Node(args);
      pit.previous = this.pit;
      this.pit.next = pit;
      this.pit = pit;
    },
    add(method, obj) {
      this.methods[method] = obj;
    },
    run(method, ...args) {
      return this.methods[method] && this.methods[method].run(...args);
    },
    undo() {
      if(this.pit.previous === null) {
        return;
      }
      let methodName = this.pit.data[0];
      this.methods[methodName] && this.methods[methodName].undo.apply(null, this.pit.data.slice(1));
      this.pit = this.pit.previous;
    },
    redo() {
      if(this.pit.next === null) {
        return;
      }
      this.pit = this.pit.next;
      let methodName = this.pit.data[0];
      this.methods[methodName] && this.methods[methodName].redo.apply(null, this.pit.data.slice(1));
    }
  }
}).build();
let undoManager = new UndoManager();

let x = 0;
undoManager.add('test', {
  run: (val) => x += val,
  redo: (val) => x += val,
  undo: (val) => x -= val
});
undoManager.execute('test', 2);
console.log(x); // => 2
undoManager.undo();
console.log(x); // => 0
undoManager.redo();
console.log(x); // => 2
```
