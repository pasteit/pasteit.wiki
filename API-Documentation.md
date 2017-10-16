# **API Documentation**

Currently there are threefunctions you can call on the API

### /api (POST)
**Returns:** String "Hooray! Welcome to the RESTful-API"

### /api/create (POST)
**Parameters:** 
 - language
 - mime
 - paste

**Returns:** String with unique hash for the created paste

### /api/p (POST)
**Parameters:**
 - hash

**Returns:**
 - language
 - mime
 - paste

 
