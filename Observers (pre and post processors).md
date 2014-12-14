To create an observer we first need a function that accepts object_service, object name, data and access_type. Here is an example observer function:

```
from tornado import gen
from cosmos.rbac.object import AccessType
import logging

@gen.coroutine
def before_insert_update_products(object_service, object_name, data, access_type):
    logging.debug("Processing before_insert_update_delete_products.")

    assert object_name == "monohori.products"
    assert access_type == AccessType.INSERT or access_type == AccessType.UPDATE
    assert isinstance(data, collections.Iterable)
```

Then we need to insert an entry in the observers array in settings.py or preferably in local_settings.py file. Make sure that you do not overwrite previously defined observers:
 

```
from cosmos.rbac.object import AccessType
from cosmos.service import OBSERVER_PRE_PROCESSOR, OBSERVER_POST_PROCESSOR

observers = [
    {
        "function": before_insert_update_products,
        "object_name": "monohori.products",
        "access" : [AccessType.INSERT, AccessType.UPDATE],
        "type": OBSERVER_PRE_PROCESSOR
    }
]
```