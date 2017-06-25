> Capture an object's internal state to be able to restore it later.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

The book doesn't give an implementation or much of an introduction to this pattern, so I have to go off the road. The memento implementation within *go-patterns* converts an object to/from JSON to be able to store it.

## How to use

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
import patterns from 'go-patterns';

let Memento = patterns.memento().build();
let memento = new Memento();
let key = memento.add({test: 'testing'});

console.log(memento.get(key)); // => { test: 'testing' }
```

### Verbose Use Case

```js
import patterns from 'go-patterns';

let OrgChat = patterns.mediator({
  constructor: function() {
    this.name = "Organization Chat";
  },
  publics: {
    unregister(name) {
      delete this.participants[name];
    }
  }
}).build();
let orgChat = new OrgChat();

orgChat.register('Human', (msg, sender) => console.log(msg, sender));
orgChat.unregister('Human');
orgChat.broadcast('Is anyone there?', '- God'); // no log.
```

### Advance Use Case: Undo Redo.

Using the *Memento* Pattern to hold a state, the [Command Pattern](./Command-Pattern) to run methods, and the [Chain Of Responsibility Pattern](./Chain-of-Responsibility-Pattern) to [Customize Patterns](./Customizing-Patterns) we can build an UndoManager. [Wrapping-Patterns](./Wrapping-Patterns) advanced functionality allows us to build a pattern on top of another.

```js
import patterns from 'go-patterns';

let { memento, command, chainOfResponsibility } = patterns;
let UndoManager = memento(command({
  constructor: function() {
    this.methods = {};
    this.state = {
      counter: 0
    };
    this.pit = UndoManager.node();

    let execute = this.execute.bind(this);
    this.execute = UndoManager.chainMethods(
      (next, ...args) => {
        execute('run', ...args);
        next();
      },
      this._onExecute.bind(this)
    );

    let add = this.add.bind(this);
    this.add = UndoManager.chainMethods(
      (next, method, obj) => {
        if(typeof method !== 'string') {
          return next();
        }
        this.methods[method] = obj;
      },
      (_, state) => add(state)
    );
    this.add(this.state);
  },
  statics: {
    node(index=0) {
      return {
        index,
        previous: null,
        next: null
      };
    },
    chainMethods(...args) {
      let ChainOfResponsibility = chainOfResponsibility().build();
      let overloader = new ChainOfResponsibility();
      args.reverse().forEach(overloader.add.bind(overloader));
      return overloader.run;
    }
  },
  publics: {
    _onExecute(next, _, ...args) {
      let o = UndoManager.node(this.add(this.state));
      this.pit.next = o;
      o.previous = this.pit;
      this.pit = o;
    },
    run(method, ...args) {
      return this.methods[method] && this.methods[method](this.state, ...args);
    },
    undo() {
      if(this.pit.previous === null) {
        return;
      }
      this.pit = this.pit.previous;
      this._updateState();
    },
    redo() {
      if(this.pit.next === null) {
        return;
      }
      this.pit = this.pit.next;
      this._updateState();
    },
    _updateState() {
      this.state = this.get(this.pit.index);
    }
  }
})).build();

let undoManager = new UndoManager();
undoManager.add('increase', (state, val) => {
  state.counter += val;
});
undoManager.execute('increase', 1);
console.log(undoManager.state.counter); // => 1
undoManager.execute('increase', 1);
console.log(undoManager.state.counter); // => 2
undoManager.undo();
console.log(undoManager.state.counter); // => 1
undoManager.redo();
console.log(undoManager.state.counter); // => 2
```