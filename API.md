# 	Bookmarks

## 	Get all bookmarks
####	/bookmarks?action=index
* 	**Method**: GET
* 	**Parameters**:
	* 	**id** (optional) - a tag id
* 	**Returns**:

	```javascript
	[
		{
			"id":"",
			"name":"",
			"url":"",
			"tags":[1,2 ...] // tag ids
		},
		...
	]
	```

* 	**Example**:
	* **Request**: `GET from '/bookmarks?action=index&id=3'`
	* **Response**:

	```javascript
	[
		{
			"id":"1",
			"name":"github",
			"url":"https://github.com/",
			"tags":[2,3] // tag ids
		},
		{
			"id":"5",
			"name":"gitlab",
			"url":"https://about.gitlab.com/",
			"tags":[3,5]
		},
	]
	```

## 	Create a new bookmark
####	/bookmarks?action=create
* 	**Method**: POST
* 	**Parameters**:
	* 	**name** - name of the bookmark
	* 	**url** - url for the bookmark
	* 	**tags** -  array of tag ids
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/bookmarks?action=update&name=bookmarks%20api&url=https%3A%2F%2Fgithub.com%2Fhillam%2Fbookmarks%2Fwiki%2FAPI'`
	* **Response**:
	```javascript
	{"status":"success"}
	```

## 	Update a bookmark
####	/bookmarks?action=update
* 	**Method**: POST
* 	**Parameters**:
	* 	**id** (required)
	* 	**name** (optional) - name of the bookmark
	* 	**url** (optional) - url for the bookmark
	* 	**tags** (optional) -  array of tag ids
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/bookmarks?action=update&name=bookmarks%20api&url=https%3A%2F%2Fgithub.com%2Fhillam%2Fbookmarks%2Fwiki%2FAPI'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

## 	Delete a bookmark
####	/bookmarks?action=delete
* 	**Method**: POST
* 	**Parameters**:
	* 	**id**
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/bookmarks?action=delete&id=2'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

#Tags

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

* 	**Example**:
	* **Request**: `GET from '/tags?action=index'`
	* **Response**:

	```javascript
	[
		{"name":"news","id":"2"},
		{"name":"funny","id":"3"}
	]
	```

## 	Create a tag
####	/tags?action=create
* 	**Method**: POST
* 	**Parameters**:
	* **name** - name of the tag
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/tags?action=create&name=news'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

## Update a tag
####	/tags?action=update
* 	**Method**: POST
* 	**Parameters**:
	* **id** (required)
	* **name** - new name for the tag
*	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/tags?action=update&id=2&name=newname'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

## Delete a tag
####	/tags?action=delete
* 	**Method**: POST
* 	**Parameters**:
	* **id** (required)
*	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/tags?action=delete&id=2'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

# Users

## Get all users (admin only)
#### 	/users?action=index
*	**Method**: GET
* 	**Parameters**: none
* 	**Returns**:

	```javascript
	[{"id":"","username":""}, ...]
	```

* 	**Example**:
	* **Request**: `GET from '/users?action=index'`
	* **Response**:

	```javascript
	[
		{"id":"1","username":"austin"},
		{"id":"2","username":"bogus"}
	]
	```

## Create new user
#### 	/users?action=create
*	**Method**: POST
* 	**Parameters**:
	* **username**
	* **password** - will be encoded
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/users?action=create&username=austin&password=12345'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

## Log in user
#### 	/users?action=login
*	**Method**: POST
* 	**Parameters**:
	* **username**
	* **password**
* 	**Example**:
	* **Request**: `POST to '/users?action=login&username=austin&password=12345'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

## Log out user
#### 	/users?action=logout
*	**Method**: POST
* 	**Parameters**: none
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/users?action=logout'`
	* **Response**:

	```javascript
	{"status":"success"}
	```

## Delete user (admin only)
#### 	/users?action=logout
*	**Method**: POST
* 	**Parameters**: none
* 	**Returns**:

	```javascript
	{"status":"success"} // or "failure"
	```

* 	**Example**:
	* **Request**: `POST to '/users?action=logout'`
	* **Response**:
	
	```javascript
	{"status":"success"}
	```
