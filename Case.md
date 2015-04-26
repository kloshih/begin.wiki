> [Wiki](Home) ▸ [[API Reference]] ▸ **Case Statement**

```js
begin().
  case(function() { setTimeout(this, 100, null/*error*/, "b"); }).
    when('a').
      then(function() { console.log("got a"); return null }).
    when('b').
      then(function() { console.log("got b"); return null }).
    else(val).
      then(function() { console.log("got " + val); return null }).
  end().
end();
```

The **case** statement provides *case* or *switch* flow control.

<a name="control-fn" href="Case#control-fn">#</a> <b>case</b>(<i>fn</i>)

Opens a cast statement with a function expression.  

-----

<a name="control-expr" href="Case#control-expr">#</a> <b>case</b>(<i>expr</i>)

```js
var value = ...;
begin().
  case(value).
    ...
  end().
end();
```
Opens a cast statement with an expression.  

<a name="control-empty" href="Case#control-empty">#</a> <b>case</b>()

<a name="control-expr" href="Case#control-expr">#</a> <b>case</b>(<i>expr</i>)
#### case(*expr*)

#### case(*fn*)

#### case()

#### when(*expr*)

