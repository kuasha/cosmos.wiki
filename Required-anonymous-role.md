Save the following object into cosmos.rbac.object.role object.

```
 {
        "name": "Anonymous User",
        "role_items": [
            {
                "access": [
                    "READ"
                ],
                "object_name": "cosmos.widgets",
                "type": "object.RoleItem",
                "property_name": "*"
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "cosmos.globalsettings",
                "type": "object.RoleItem",
                "property_name": "*"
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "cosmos.applications",
                "type": "object.RoleItem",
                "property_name": "*"
            }
        ],
        "sid": "a86976fe-e20c-4c30-ac27-0c9b2691bb8a",
        "type": "object.Role"
    }

```