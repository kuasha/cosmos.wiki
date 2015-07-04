Cosmos can load sourcefiles directly from database. For mongodb the file can be stored in gridfs. 

To make this happen we need to create a gridfs file inside the gridfs store and then create a definition of source module so that cosmos can find it during startup.

The default object name inside gridfs is `cosmos.sourcefiles`. You may POST the file at the default endpoint for gridfs at '/gridfs/cosmos.sourcefiles/'. The HTTP form should have a file upload field namesd `uploadedfile`. Set the content type to "cosmos/source":

```
Content-Disposition: form-data; name="uploadedfile"; filename="test.py"
Content-Type: cosmos/source
```

The return of the POST request will contain a file_id which we will need to create a source definition. 

Now we need to crate a definition for source module like this: 

```

{ 
    "type":"gridfile",
    "filename":"test.py",
    "fullname":"test",
    "file_id":"559856641357e4530566da4c",
    "app_id":"89811d60ea702d114fb3b258f2e309e2"
}

```

Now save the definition into the `cosmos.sourcemodules` object and cosmos will load this during startup and load the source file.

For security reason it is recommended that the object `cosmos.sourcemodules` be accessible only by SYSTEM user. Otherwise any code may be injected into your system.