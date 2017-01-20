[Table of Contents](https://github.com/vdw/HideSeek/wiki/_pages)
## Setup instructions

### Include jQuery at your document's footer
```javascript
<script type="text/javascript" src="jquery-2.0.2.min.js">
```

### Include HideSeek
```javascript
<script type="text/javascript" src="jquery.hideseek.min.js">
```

### Create the following html structure
```html
<input id="search" name="search" placeholder="Start typing here" type="text" data-list=".list">
<ul class="list">
  <li>item 1</li>
  <li>...</li>
  <li><a href="#">item 2</a></li>
</ul>
```
or
```html
<input id="search" name="search" placeholder="Start typing here" type="text" data-list=".list">
<div class="list">
  <span>item 1</span>
  <span>...</span>
  <span>item 2</span>
</div>
```
or any similar structure... e.g. using [tables](https://github.com/vdw/HideSeek/issues/38).

### Initialize HideSeek using the following two ways

**Default way**
```javascript
$(document).ready(function() {
	$('#search').hideseek();
});
```

**Using a data attribute**
```html
<input id="search" name="search" type="text" data-toggle="hideseek" data-list=".list">
...
```