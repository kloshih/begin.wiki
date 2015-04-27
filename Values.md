> [Wiki](Home) ▸ [[API Reference]] ▸ **Values**

Statements that accept values as arguments are flexible. 

The following statements accept arguments, some with special cases: [then()](Then), [if()](If), [elseif()](If#elseif), [unless()](If#unless), [case()](Case) [when()](Case#when), [while()](While), [until()](While#until), [each()](Each), [split()](Split), [stream()](Stream), [wait()](Wait), [retry()](Retry), [catch()](Catch), [finally()](Finally).

### Values

Values provided to statements may be one of the following:

- A **value**,
- A **promise** which results in a *value*,
- A **function** which results in a *value* or *promise*. A function return a *value* or *promise* 
  - Synchronously by using return, for example, `return valueOrPromise;` so long as *valueOrPromise* is not `undefined`. 
  - Synchronously by calling `this()`, for example, `this(null, valueOrPromise);`
  - Asyncronously by causing `this()` to be called later, for example, `setTimeout(this, 1000, null, valueOrPromise);`
- Not given to use the results of a previous statement

For example, 

```js
  // As an example, here's an each statement which outputs 
  //   0. A
  //   1. B
  begin().
    each(['A', 'B']).
      then(function(item, index) { console.log(index + ". " + item) }).
    end().
  end();

  /* 
   * This each statement above could be rewritten as any one the following are
   * functionally equivalent. They all create an each statement which iterates
   * over an array.
   */
  var promise = new Promise(function(resolve, reject) { resolve(['A', 'B']) });

  each(['A', 'B']).                                              // value
  each(promise).                                                 // promise
  each(function() { return ['A', 'B'] }).                        // function returning a value synchronously
  each(function() { return promise }).                           // function returning a promise synchronously
  each(function() { this(null, ['A', 'B']) }).                   // function calling value synchronously
  each(function() { this(null, promise) }).                      // function calling promise synchronously
  each(function() { setTimeout(this, 1000, null, ['A', 'B']) }). // function producing value asynchronously
  each(function() { setTimeout(this, 1000, null, promise) }).    // function producing promise asynchronously

```

#### Function Return Values 

To support both synchronous return values and asynchronous calls, *begin* detects return values that are not `undefined`. When implementing a function for *begin* to call which intends to return a value. Remember to check the return value. 

```js
  // WARNING: may appear to be async if undefined
  then(function() { return possiblyUndefined }).

  // OK: Will safely be synchronous
  then(function() { return possiblyUndefined || null }).
```

<a name="Values#sync" href="Values#sync">#</a> *statement*.**sync**(...)

To assist with this, most statements also include a version of the statement which assumes the result is synchronous, ie. that the statement will always return a value but uninvertently return an `undefined` value. 

```js
  // OK: Will safely by synchronous 
  then.sync(function() { return possiblyUndefined ).
```

Note that if the function does attempt to return an asynchronous result, it will be ignored. A null result will always occur first and the asynchronous result will be ignored. 

```js
  // WARNING: This will result in null, any results later will be ignored
  then.sync(function() { setTimeout(this, 1000, null, "will be ignored") });
```

The following statements have a sync version. 

- [then.sync](Then)
- [if.sync](If), [elseif.sync](If#elseif) and [unless.sync](If#unless)
- [case.sync](Case) and [when.sync](Case#when)
- [while.sync](While) and [until.sync](Until)
- [each.sync](Each)
- [stream.sync](Stream)
- [wait.sync](Wait)
- [catch.sync](Catch)
- [finally.sync](Finally)
