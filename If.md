> [Wiki](Home) ▸ [[API Reference]] ▸ **If Statement**

```js
  begin().
    if(function() { fs.exists('/some/path', this.bind(this, null)) }).
      then(function() {
        fs.read
      }).
    else().
      then(function() {
        throw new Error("No file");
      }).
    end();
  end();
```

<a name="if" href="If#if">#</a> **if**( [*cond*] ) ... ( **elseif**(*cond*) ... )* [ **else**() ... ] **end**()

Evalutes subsequent statements if the *cond* results in a truey value. If the *cond*

- Is not given, the previous statement's result is used. For example

    ```js
    var name = 'Henry';
    begin().
      then(function() { return name.match(/H/) }).
      if().                                         // <--- No cond given, using previous value
        thenSync(function() { console.log('Yes') ).
      else().
        thenSync(function() { console.log('No') ).
      end();
    end();
    ```

<a name="elseif" href="If#elseif">#</a> **elseif**(*cond*)

Opens a block of statements to be evaluted if the *cond* evaluates to be truey. You may add as many **elseif** statements and are evaluated in order.

<a name="else" href="If#else">#</a> **else**(*cond*)

Evaluates the subsequent statement block should none the **if** nor **elseif** conditions evaluate to be true.

<a name="unless" href="If#unless">#</a> **unless**(*cond*) ... **end**()

Evaluates a statement block if the *cond* is falsy.

-----

#### Conditions

According to [[Values]], *cond* may be not given, a value, a synchronous or asyncronous function returning a value, a promise of a value or a synchronous or asyncronous function return a promise of a value.

```js
  if()                                                            // not given, use the previous result
  if(true)                                                        // a value
  if(function() { return true })                                  // synchronous function returning a value
  if(function() { setTimeout(this, 100, true) }).                 // asynchronous function returning a value
  if(function() { return Promise.resolve(true) ).                 // synchronous function returning promise
  if(function() { setTimeout(this, 100, Promise.resolve(true)) ). // asynchronous function returning a promise
```

