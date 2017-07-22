In order to simplify the MV* patterns, the MVW pattern in this library tries to imitate the behavior of the MVVM pattern without creating observables of any kind. This behavior is achieved through the use of getters and setters that will take care of updating the model and vice-versa, keeping the performance of the algorithm to the maximum.

I realize that the pattern's implementation is very shallow and basic but that is the idea, something simple and trustworthy. Else you could jump to a more robust architecture as is React, Backbone, Polymer or maybe even just Observables polyfill.

## How to use

### Instance Properties

`model` (type: Object).

### Instance Methods

`add(propertyName, propertyOptions)` Method to add properties into the model. This method creates a getter and a setter used as proxies to update the model.
  * `propertyName` (type: String).
  * `propertyOptions` (type: Object):
    * `shouldModelUpdate()` Runs every time before updating the model, it should return true or false and it is used to evaluate if the model should be updated.
    * `modelWillUpdate()` Called before the model is updated.
    * `modelDidUpdate()` Called after the model was updated.
    * `handleViewUpdate(propertySetter)` Called once for every new property added into the model.
      * `propertySetter` (type: Function) Setter that allows updating the model, this method is useful for when attaching event listeners or any other view related handlers that should update the model upon change.

## Examples 

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
var patterns = require('go-patterns');

var MVW = patterns.mvw().build();
var mvw = new MVW();

mvw.add('test', {
  defaultValue: 'init', // => init
  modelDidUpdate(val) {
    console.log(val);
  },
  // handleViewUpdate() runs once at the beginning.
  // Use this method to set up event listeners to update the model.
  // This method receives a callback that can be used to update
  // the value of the prop within the model.
  handleViewUpdate(setValue) {
    var times = 3;
    setTimeout(function loop() {
      setValue(times); // => 3 2 1
      if(--times > 0) setTimeout(loop, 0);
    }, 0);
  }
});

mvw.model.test.value = 'init'; // nothing, value hasn't changed
mvw.model.test.value = 0; // => 0

// in order => [init, 0, 3, 2, 1]
```

### Verbose Use Case

```js
var patterns = require('go-patterns');

var MVW = patterns.mvw().build();
var mvw = new MVW();

// Unfortunately, observing properties within an object can
// be very expensive, so this pattern just observe the first
// level of the model, anything else is not received.
//
// add() creates a new entry in the model
mvw.add('test', {
  // will update the value from undefined to 'init'
  // running the stack of callbacks once.
  defaultValue: 'init',

  // When this returns false, the value won't be updated,
  // by default it always returns true.
  shouldModelUpdate() { return true; },

  // This callback is run before the value is updated in the model.
  modelWillUpdate(newValue, oldValue) {},

  // This callback is run after the value is updated in the model.
  modelDidUpdate(val) {},

  // This callback only runs once and it receives a setter that you
  // can run with a new value when needed.
  // 
  // This callback is very useful to attach event listeners to
  // the view that should update the model.
  handleViewUpdate(setValue) {}
});

mvw.model.test = 'some value';
```

### Advance Use Case: Using events to update the model.

```js
var patterns = require('go-patterns');

var MVW = patterns.mvw().build();
var app = new MVW();

function dispatchEvent(element, eventName, eventData) {
  var ev = document.createEvent("Event");
  ev.data = eventData;
  ev.initEvent(eventName, true, true);
  element.dispatchEvent(ev);
}

app.add('state', {
  defaultValue: 1,
  modelWillUpdate(newVal, oldVal) {
    document.body.classlist.remove("state-" + oldVal);
    document.body.classlist.add("state-" + newVal);
  },
  handleViewUpdate(setValue) {
    document.body.addEventListener('click', function () {
      setValue(app.model.state + 1);
    }, false);
  }
});

dispatchEvent(document.body, 'click');
```
