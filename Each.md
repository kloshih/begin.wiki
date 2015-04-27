> [Wiki](Home) ▸ [[API Reference]] ▸ **Each Statement**

<a name="each" href="Each#each">#</a> **each**(*func*)

Iterates through items in an array, key value pairs in an object or counts up to a number from 0. 

```js
  begin().
    each([0, 1, 2]).
      then.sync(function(value) {
        console.log(value);
      }).
    end().
  end();
```

The above begin block logs each item in the array.
