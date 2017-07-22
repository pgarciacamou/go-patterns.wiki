> Whilst the Observer pattern is useful to be aware of, quite often in the JavaScript world, we'll find it commonly implemented using a variation known as the Publish/Subscribe pattern. Whilst very similar, there are differences between these patterns worth noting.
>
> The Observer pattern requires that the observer (or object) wishing to receive topic notifications must subscribe this interest to the object firing the event (the subject).
>
> The Publish/Subscribe pattern, however, uses a topic/event channel which sits between the objects wishing to receive notifications (subscribers) and the object firing the event (the publisher). This event system allows code to define application specific events which can pass custom arguments containing values needed by the subscriber. The idea here is to avoid dependencies between the subscriber and publisher.
>
> \- [Learning JavaScript Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book)

## How to use

### Instance Properties

`topics` (type: Object) Contains all the topics with the subscribers.

### Instance Methods

All the methods are chainable, meaning they return the instance of the pattern itself.

`subscribe(topic, subscriber)` Will create a topic and append the subscriber to the list.
  * `topic` (type: String) Name of the topic.
  * `subscriber` (type: Function) Method to be executed when publishing the specified topic.

`unsubscribe(topic, subscriber)` Removes the subscriber from the topic queue but does not delete the queue.
  * `topic` (type: String) Name of the topic.
  * `subscriber` (type: Function) Method to be removed.

`publish(topic, ...data)` Sends data to everyone subscribed to the topic (if any).
  * `topic` (type: String) Name of the topic.
  * `data` (type: Anything) Arguments to be sent to the subscribers of the specified topic.

`count(topic)` Returns the number of subscribers to a specific topic.
  * `topic` (type: String) Name of the topic.

`_getSubscribers(topic)` [private] Method used to get the list of subscribers for a specific topic.
  * `topic` (type: String) Name of the topic.

## Examples

### Basic Use Case

The most basic implementation, of all the patterns, do not require any options.

```js
var patterns = require('go-patterns');

var PublishSubscribe = patterns.publishSubscribe().build();
var publishSubscribe = new PublishSubscribe();

publishSubscribe.subscribe('subject', msg => console.log(msg));
publishSubscribe.publish('subject', 'message'); // => message
```

### Verbose Use Case

```js
var patterns = require('go-patterns');

var PublishSubscribe = patterns.publishSubscribe({
  constructor: function () {
    this.subscribers = 0;

    var subscribe = this.subscribe.bind(this);
    this.subscribe = (...args) => {
      if(this.subscribers < PublishSubscribe.maxSubscribers) {
        subscribe(...args);
        this.subscribers++;
      }
    };
  },
  statics: {
    maxSubscribers: 2
  },
  publics: {
    getNumOfSubscribers() {
      return this.subscribers;
    }
  }
}).build();

var publishSubscribe = new PublishSubscribe();

publishSubscribe.subscribe('subject', msg => console.log(msg));
publishSubscribe.subscribe('subject', msg => console.log(msg));
publishSubscribe.subscribe('subject', msg => console.log(msg));
publishSubscribe.publish('subject', 'message'); // => message (x2)
console.log(publishSubscribe.getNumOfSubscribers()); // => 2
```

### Advance Use Case: Queue as a stream.

This example takes advantage on 2 facts. First, subscribers are added and executed as FIFO. And second, JS objects are passed by reference, so we can modify the value being passed to the next subscriber.

```js
var patterns = require('go-patterns');

var PublishSubscribe = patterns.publishSubscribe().build();
var publishSubscribe = new PublishSubscribe();

publishSubscribe.subscribe('randomFilter', opts => opts.value = opts.value < 300 ? opts.value * 20 : opts.value);
publishSubscribe.subscribe('randomFilter', opts => opts.value = opts.value > 600 ? Math.floor(opts.value / 5) : opts.value);
publishSubscribe.subscribe('randomFilter', opts => console.log(opts.value)); // end of the queue

var stream = [645,1424,512,412,112,2,3,4];
stream.map(value => publishSubscribe.publish('randomFilter', {value})); // => [129,284,512,412,448,40,60,80]
```
