[Table of Contents](https://github.com/vdw/HideSeek/wiki/_pages)

***

### Default Options
```javascript
$('#search').hideseek({
      list:           '.hideseek-data',
      nodata:         '',
      attribute:      'text',
      matches:        false,
      highlight:      false,
      ignore:         '',
      navigation:     false,
      ignore_accents: false,
      hidden_mode:    false,
      min_chars:      1
});
```

***

### "_list_" option
* The list that holds the data
* options: _element class_

```javascript
$('#search').hideseek({
	list: '.hideseek-data'
});
```

***

### "_nodata_" option
* The text that appears when no results are available
* options: _plain text_

```javascript
$('#search').hideseek({
	nodata: ''
});
```

***

### "_attribute_" option
* Where to search
* options: _text_, _alt_, _title_

```javascript
$('#search').hideseek({
	attribute: 'text'
});
```

***

### "_matches_" option
* Matches user's query and data against regular expressions
* options: _hash object_

```javascript
$('#search').hideseek({
	matches: { '^ale$': 'male' }
});
```

***

### "_highlight_" option
* Highlight the matched portion of text (wraps with `<mark class="highlight">` tag)
* options: _false_, _true_

```javascript
$('#search').hideseek({
	highlight: false
});
```

***

### "_ignore_" option
* Ignore elements with specific class or id (`<li class="ignore-me">element</li>`)
* options: _class_name_

```javascript
$('#search').hideseek({
	ignore: '.ignore-me'
});
```

***

### "_navigation_" option
* Enables the selection by using the key arrows (up - down)
* and selects the item with the return key, if the item is a link
* the it redirects else fills the input with the item's text
* options: _false_, _true_

```javascript
$('#search').hideseek({
	navigation: false
});
```

***

### "_ignore_accents_" option
* Ignore accented characters (`<li>Michèle</li>`)
* options: _false_, _true_

```javascript
$('#search').hideseek({
	ignore_accents: true
});
```

***

### "_hidden_mode_" option
* Hides the list and shows only the query results
* options: _false_, _true_

```javascript
$('#search').hideseek({
	hidden_mode: true
});
```

***

### "_min_chars_" option
* Sets the minimum required characters to search
* options: _integer_
* default: 1

```javascript
$('#search').hideseek({
	min_chars: 3
});
```