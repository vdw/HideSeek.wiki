### Default Options
```javascript
$('#search').hideseek({
      list:       '.hideseek-data',
      nodata:     '',
      attribute:  'text',
      highlight:  false,
      navigation: false
});
```

### "_list_" option
* The list that holds the data
* options: _element class_
```javascript
$('#search').hideseek({
	list: '.hideseek-data'
});
```

### "_nodata_" option
* The text that appears when no results are available
* options: _plain text_
```javascript
$('#search').hideseek({
	attribute: 'text'
});
```