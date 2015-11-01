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