> [Wiki](Home) ▸ [[API Reference]] ▸ **Then Statement**

```js
  begin().
    then(function() {
      fs.readdir(someDir, this);
    }).
    then(function(names) {
      console.log("File names:", names);
      return null;
    }).
  end();
```

*Then* statement calls a function with arguments from the result of previous statements and passes its results to subsequent statements. Statements are executed sequentially. 

