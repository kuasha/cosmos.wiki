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

Interceptor definitions can be loaded from database. The default name for interceptor object is `cosmos.interceptors`. Here is a sample interceptor:

```
    {
        "interceptor_name": "after_order_insert",
        "interceptor_module": "orderprocessors",
        "app_id": "89811d60ea702d114fb3b258f2e309e2",
        "access": [
            "INSERT"
        ],
        "object_name": "orders",
        "interceptor_type": 1        
    }
```

All fields except the `app_id` is required. The `app_id` is used by designer to show and package interceptors for the app. When possible it is recommended that you use it. The field `interceptor_type` may have value 0 for pre-processor and 1 for post-processor. These are defines as:

```
OBSERVER_PRE_PROCESSOR = 0
OBSERVER_POST_PROCESSOR = 1
```

While the observers in this example are intuitively defined in a file those functions can be put in database. Look for sourcefiles topic in the wiki.