```
@gen.coroutine
def before_insert_update_products(object_service, object_name, data, access_type):
    logging.debug("Processing before_insert_update_delete_products.")

    assert object_name == "monohori.products"
    assert access_type == AccessType.INSERT or access_type == AccessType.UPDATE
    assert isinstance(data, collections.Iterable)
```

```
observers = [
    {
        "function": before_insert_update_products,
        "object_name": "monohori.products",
        "access" : [AccessType.INSERT, AccessType.UPDATE],
        "type": OBSERVER_PRE_PROCESSOR
    }
]
```