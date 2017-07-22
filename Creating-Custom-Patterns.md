To create a new pattern for your own stack, you can use the `createNew` method that is shipped with the go-patterns API. This helper is in charge of 99% of the dynamic inheritance, the other 1% needs to be taken care within the pattern's implementation. Take a look at previously created patterns, you will notice that `createNew` is simply called `createPatternBuilder` within the library. This is the core functionality of go-patterns and it is exactly why the patterns need to be abstracted.

`createNew` takes in a function that needs to return the pattern's constructor. With this, `createNew` will then return a "_builder_" object which will be used to, either, extend the pattern's constructor when the pattern is built or use for [advanced functionality, to wrap around other patterns](https://github.com/pgarciacamou/go-patterns/wiki/Wrapping-Patterns). 

For example, let's create a pattern that for some reason returns a random unrepeated integer from 0 to 100, but this pattern can be extended to also update those limits:

```js
import patterns from 'go-patterns';

// Pattern Definition
let unrepeatedNumbersBuilder = patterns.createNew(options => {
  // private functionality
  function randomIntFromInterval(min,max) {
    return Math.floor(Math.random()*(max-min+1)+min);
  }

  function UnrepeatedNumbers(...args) {
    this._prevNumbers = [];
    for(let lB = this.lowerBound, uB = this.upperBound; lB <= uB; lB++) {
      this._prevNumbers.push(lB);
    }

    // ** Last 1% of dynamic inheritance mentioned above.
    // This needs to be done at the end because the user could want to overwrite
    // the functionality of the pattern in different ways.
    options.constructor.apply(this, args);
  }

  UnrepeatedNumbers.prototype.lowerBound = 0;
  UnrepeatedNumbers.prototype.upperBound = 100;
  UnrepeatedNumbers.prototype.genNumber = function() {
    if(this._prevNumbers.length === 0) {
      return null;
    }

    let index = randomIntFromInterval(0, this._prevNumbers.length - 1);
    return this._prevNumbers.splice(index, 1)[0];
  };

  return UnrepeatedNumbers;
});

// How to build the pattern.
let UnrepeatedNumbers = unrepeatedNumbersBuilder({
  // We can also see how to extend it.
  constructor: function(lowerBound=this.lowerBound, upperBound=this.upperBound) {
    this.lowerBound = lowerBound;
    this.upperBound = upperBound;
  }
}).build();

// How to use it:
let A = new UnrepeatedNumbers(2, 5);
let B = new UnrepeatedNumbers();

console.log(A.genNumber()); // unrepeated random number #1
console.log(A.genNumber()); // unrepeated random number #2
console.log(A.genNumber()); // unrepeated random number #3
console.log(A.genNumber()); // unrepeated random number #4
console.log(A.genNumber()); // null (out of numbers)

console.log(B.genNumber()); // unrepeated random number from 0 to 100

// It will be immediately compatible with the rest of the patterns:
let SingletonUnrepeatedNumbers = patterns.singleton(unrepeatedNumbersBuilder()).build();

console.log(new SingletonUnrepeatedNumbers() === new SingletonUnrepeatedNumbers()); // true
```

NOTE: `createNew` will return the pattern BUT it won't add it to the API. If you want to add new patterns to this library, PRs are welcomed and don't forget to add the respective unit tests for quality purposes.