> [Wiki](Home) ▸ [[API Reference]] ▸ **Stream Statement**

<a name="stream" href="Stream#stream">#</a> **stream**(*func*)

Iterates through a stream for each *data* event until the stream emits a *close* or *error* event. A stream is created with a statement block for each data item. Once the stream closes or produces an error, the flow of control is passed to a the subsequent statement.

```js
  var collection = db.getCollection("users");
  var query = {..};

  begin().
    then(function() {
      mongodb.MongoClient.connect('mongodb://localhost/testdb', this);
    }).
    stream(function(db) { return db.collection('users').find(query).stream() }).
      then(function(doc) {
        fs.writeFile(path.join(basedir, doc._id + '.js', JSON.stringify(doc), 'utf8', this);
      }).
    end().
  end();
```

