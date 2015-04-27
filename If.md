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

<a name="if" href="If#if">#</a> **if**(*cond*) ... **end**()

Loops through a block while a condition is true. 

<a name="elseif" href="If#elseif">#</a> **elseif**(*cond*)

Loops through a block while a condition is true. 

<a name="else" href="If#else">#</a> **else**(*cond*)

Loops through a block while a condition is true. 

<a name="unless" href="If#unless">#</a> **unless**(*cond*) ... **end**()

Loops through a block while a condition is false. 
