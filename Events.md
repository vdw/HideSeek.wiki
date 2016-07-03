[Table of Contents](https://github.com/vdw/HideSeek/wiki/_pages)

### The "_after_each_" method

Triggers an action after the search of each list element

```javascript
$('.search').on("_after_each", function() {
  alert('after_each');
});
```

### The "_after_" method

Triggers an action after the search of all elements

```javascript
$('.search').on("_after", function() {
  alert('after');
});
```

### The "_after_nodata_" method

Triggers an action after the "no results" message.

```javascript
$('.search').on("_after_nodata", function() {
  alert('after_nodata');
});
```
