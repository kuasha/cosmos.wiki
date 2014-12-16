To update an existing file you may do something like:

```
    function updateFile (collectionName, fileId, content, contentType, fileName){
        var formData = new FormData();
        var content = '<a id="a"><b id="b">hey!</b></a>'; // the body of the new file...
        var blob = new Blob([content], { type: contentType});

        formData.append("uploadedfile", blob, "filename.xml");

        var request = new XMLHttpRequest();
        request.open("PUT", "/gridfs/"+collectionName+"/"+fileId+"/");
        request.send(formData);
    };
```

Call the function like this:

```
var collectionName = "cosmos.sourcefiles"
var fileId = "54906f8d8c66ab137c286154"
var content = '<html><body>Hello, World!</body></html>'; 
var contentType =  "text/html"
var fileName = "index.html"

updateFile (collectionName, fileId, content, contentType, fileName)

```

Please note that this operation is not atomic. The server deletes the file first and then create a new one with the same id. If the second operation fails the file remains deleted.
