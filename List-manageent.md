Lists are defined using normal object. Currently it is being stored in <code>userdata.listconfigurations</code> object. Here is the minimum required structure:

```
[
    {
        "objectName": "cosmos.rbac.object.role",
        "title": "Roles",
        "widgetName": "list-detail.html",
        "columns": [
            {
                "name": "name",
                "title": "Name"
            },
            {
                "name": "sid",
                "title": "SID"
            }
        ]
    }
]
```

The list refers to <code>cosmos.rbac.object.role</code> object and <code>list-detail.html</code> template. The template itself is referring two other templates. Here are all three templates from the <code>userdata.widgets</code> object.

```

{
    "name": "list-detail.html",
    "template": " \
    <div> \
        <error ng-include=\" 'widget_error_banner.html' \" /></div> \
       <h3>{{listConfiguration.title}}</h3> \
       <div class=\"left-col\"></div><div class=\"right-col\" ng-include=\" 'widget_role.html' \" > \
    </div>"
}

{
    "name": "widget_role.html",
    "template": "<div ng-repeat=\"column in listConfiguration.columns\">{{item[column.name]}}</div>"
}

{
    "name": "widget_error_banner.html",
    "template": " \
    <div ng-show=\"hasError\" class=\"bg-warning\">
        <button class=\"btn btn-xs btn-danger glyphicon glyphicon-remove pull-right\" ng-click=\"clearError();\"/> \
        <div><label>Error code:</label><span ng-bind=\"status\" /></div> <div ng-bind=\"status_data\"></div> \
    </div>"
}
```

The list configuration data is stored in <code>$scope.listConfiguration</code> which can be referred from the templates.

List creation form
------------------

Here is the form to create a list from UI:

```
{
    "name": "listconfiguration",
    "title": "List configuration",
    "fields": [
        {
            "type": "input",
            "name": "title",
            "title": "Title"
        },
        {
            "type": "input",
            "name": "objectName",
            "title": "Object name"
        },
        {
            "type": "lookup",
            "options": {
                "saveValueOnly": true,
                "lookups": [
                    {
                        "url": "/service/cosmos.widgets/?columns=name",
                        "ref": "widget",
                        "lookupname": "Template",
                        "value": "name",
                        "title": "name"
                    }
                ],
                "hideRefType": true
            },
            "name": "widgetName",
            "title": "List Widget"
        },
        {
            "fields": [
                {
                    "type": "input",
                    "name": "title",
                    "title": "Title"
                },
                {
                    "type": "input",
                    "name": "name",
                    "title": "Name"
                },
                {
                    "type": "lookup",
                    "options": {
                        "saveValueOnly": true,
                        "lookups": [
                            {
                                "url": "/service/cosmos.widgets/?columns=name",
                                "ref": "widget",
                                "lookupname": "Template",
                                "value": "name",
                                "title": "name"
                            }
                        ],
                        "hideRefType": true
                    },
                    "name": "widget",
                    "title": "Widget"
                },
                {
                    "type": "checkbox",
                    "options": {},
                    "name": "showInList",
                    "title": "Show in list"
                }
            ],
            "type": "array",
            "options": {},
            "name": "columns",
            "title": "Columns"
        }
    ],
    "onsuccess": {
        "type": "message",
        "value": "List configuration has been saved"
    },
    "action": "/service/cosmos.listconfigurations",
    "type": "form"
}
```