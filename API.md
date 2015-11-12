# 	Bookmarks API
<!-- API Operation:
Parameters:
Returns:
HTTP Method:
Examples:  -->

## 	Get all bookmarks
####	/bookmarks?action=index
* 	**Method**: GET
* 	**Parameters**:
	* 	**id** (optional) - a tag id
* 	**Returns**:
	```javascript
	[
		{
			"url":"",
			"name":"",
			"tags":[
				{"name":"","id":""},
				...
			]
		},
		...
	]
	```

## 	Create a new bookmark
####	/bookmarks?action=create
* 	**Method**: POST
* 	**Parameters**:
	* 	**name** - name of the bookmark
	* 	**url** - url for the bookmark
	* 	**tags** -  array of tag ids
* 	**Returns**: ```nil```

## 	Update a bookmark
####	/bookmarks?action=update
* 	**Method**: POST
* 	**Parameters**:
	* 	**id** (required)
	* 	**name** (optional) - name of the bookmark
	* 	**url** (optional) - url for the bookmark
	* 	**tags** (optional) -  array of tag ids
* 	**Returns**: ```nil```

## 	Delete a bookmark
####	/bookmarks?action=delete
* 	**Method**: POST
* 	**Parameters**:
	* 	**id**
* 	**Returns**: ```nil```

## 	Get all tags
####	/tags?action=index
* 	**Method**: GET
* 	**Parameters**: none
* 	**Returns**:
	```javascript
	[
		{"name":"","id":""},
		...
	]
	```

## 	Create a tag
####	/tags?action=create
* 	**Method**: POST
* 	**Parameters**:
	* **name** - name of the tag
* 	**Returns**: ```nil```

## Update a tag
####	/tags?action=update
* 	**Method**: POST
* 	**Parameters**:
	* **id** (required)
	* **name** - new name for the tag
*	**Returns**: ```nil```

## Delete a tag
####	/tags?action=delete
* 	**Method**: POST
* 	**Parameters**:
	* **id** (required)
*	**Returns**: ```nil```
