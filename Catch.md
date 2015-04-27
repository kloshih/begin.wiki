> [Wiki](Home) ▸ [[API Reference]] ▸ **Catch Statement**

```js
  begin().
    then(function() { throw new Error("Bad news") }).
    catch(function(error) {
      console.log("Caught " + error); // Outputs: "Caught Error: Bad news"
      return null; // or `this();`
    }).
  end();
```

### How Catch Works

Catch statements may be placed anywhere inside a statement block and there's no limit to the number of blocks. A catch statement only catches errors from any statements earlier in the block. 

```js
  var condition = ...;
  begin()
    then(function() { }).
    catch(function(error) { console.log }).
    then(function() { }).
    then(function() { }).
    then(function() { }).
  end();
```

### Catch using Blocks

For more complicated [catch()](Catch) statements, especially ones where you may need to call asynchronous methods, [catch()](Catch) may be called with no arguments. When doing so, **begin** moves into a new statement block, ended with [end()](Block#end). 

```js
  var errorsMongoDBCollection = ...;
  begin().
    then(function() { throw new Error("Bad news") }).
    catch().
      then(function(error) {
        console.log("Caught " + error); // Outputs: "Caught Error: Bad news"
        var doc = {
          time: Date.now(), 
          message: error.message, 
          code: error.code, 
          stack: error.stack,
        };
        errorsMongoDBCollection.insert(doc, this);
      }).
      then(function(docs) {
        error.errorId = docs[0]._id;
        throw error; // rethrow error after we got an id
      });
    end().
  end();
```
