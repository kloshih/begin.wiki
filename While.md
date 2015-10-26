> [Wiki](Home) ▸ [[API Reference]] ▸ **While Statement**

```js
  var redis = require('redis');
  var done = false;
  function streamForMessage(msg) {...}

  begin().
    then(function() {
      this.client = redis.createClient({...});
    }).
    while(function() { return !done }).
      then(function() {
        this.client.brpop("my queue", 1, this);
      }).
      then(function(params) {
        var key = params[0], value = params[1];
        if (value == 'quit') {
          done = true;
          return null;
        }
        var stream = streamForMessage(value);
        stream.write(value, 'utf8', this);
      }).
    end().
  end();
```

<a name="while" href="While#while">#</a> **while**(*cond*) ... **end**()

Loops through a block while a condition is true. 

<a name="until" href="Until#until">#</a> **until**(*cond*) ... **end**()

Loops through a block while a condition is false. 
