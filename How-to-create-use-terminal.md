Terminal is a built in page in 'Admin Panel' application. It supports REST operations on any object. 

The terminal page has 5 fields:

Service URL (relative) *

Columns [GET]

Filter [GET]

Data [* POST|PUT]

Result

and 4 buttons for GET, POST, PUT and DELETE operations.

###Service URL

The value of this field is mandatory. Its format is:

```
/service/<object_name>/<object_id>
```

Object name is mandatory for all operations and object id is mandatory for PUT and DELETE operations. If object id is present in GET operation there must be exactly one object with that id otherwise system throws a Not Found (404) exception. 

###Data

This field is required for POST and PUT operations. Data should be in JSON format.


###Result

Operations from all outputs are copied to this field. 

###GET Operation
For get operation if object id is not provided the result is always an array. Only access denied exception is thrown. There will be no 404 exception. If object id is provided the result is a single object if exists or an NOT Found (404) is thrown.


###POST operation

POST operation creates an entry using the data provided.

### PUT operation

PUT operation updates an entry provided an object id in service URL.


### DELETE operation

Removes an object from database given an object id.



