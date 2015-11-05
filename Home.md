Welcome to the begin wiki!

[[API Reference]]

```js
var begin = require('begin');
var fs = require('fs');
var StringDecoder = require('string_decoder').StringDecoder;

function countLinesInFile(file, callback) {
  return begin().
    then(function() {
      fs.stat(file, this);
    }).
    if(function(stat) {
      return stat.isFile;
    }).
      stream(function() {
        this.lineCount = 0;
        this.decoder = new StringDecoder({encoding:'utf8'});
        this.buffer = '';
        return fs.createReadStream(file);
      }).
        then(function(data) {
          this.buffer += this.decoder.write(data);
          var lines = this.buffer.split(/\r?\n/);
          this.buffer = lines.pop();
          this.lineCount += lines.length;
          return null;
        }).
      end().
      then(function() {
        if (this.buffer)
          this.lineCount++;
        return this.lineCount;
      }).
    end().
  end(callback);
}

/* Used as a promise */
countLinesInFile("/path/to/some/file").then(function(lineCount) {
  console.log(lineCount + " lines in file");
}).catch(function(err) {
  console.log("error:", err);
});

/* Used as a callback */
countLinesInFile("/path/to/some/file", function(err, lineCount) {
  if (err)
    console.log("error:", err);
  else
    console.log(lineCount + " lines in file");
});
```


```js
var begin = require('begin');
var MongoClient = require('mongodb').MongoClient;

begin().
  // Connect to MongoDB
  then(function() {
    MongoClient.connect('mongodb://localhost:27017/mydb', this);
  }).

  // Get the collections. The thenSync() can also be written as:
  // then(function() { ...; return null; })
  thenSync(function(db) {
    this.db = db;
    this.fooColl = this.db.collection('foo');
    this.barColl = this.db.collection('bar');
  }).

  // Drop the collections
  parallel().
    then(function() {
      this.fooColl.drop(this);
    }).
    then(function() {
      this.barColl.drop(this);
    }).
  end().

  // Ensure indexes and plug in some data
  parallel().
    then(function() {
      this.fooColl.ensureIndex('x', {x:1}, this);
    }).
    then(function() {
      this.barColl.ensureIndex('y', {y:1}, this);
    }).
    each(100).
      then(function(val) {
        this.fooColl.insertOne({x:val}, {w:1}, this);
      }).
    end().
  end().

  // Stream the foo collection, copy and transform every other doc into then bar collection
  stream(function() { return this.fooColl.find().stream() }).
    then(function(doc) {
      if ((doc.x % 2) == 1)
        return null;
      this.barColl.insertOne({ y:doc.x / 2 }, {w:1}, this);
    }).
  end().

  /* Log all of the bar documents */
  then(function() {
    this.barColl.find().toArray(this);
  }).
  then(function(docs) {
    console.log(docs);
    return null;
  }).

  // When everything's finished, close the db
  then()
    this.db.close(false, this);
  }).
end();
```