
Create form list:

```

{
    "objectName": "cosmos.forms",
    "title": "Forms",
    "widgetName": "forms-list.html",
    "columns": [
        {
            "name": "_id",
            "title": "Id"
        },
        {
            "name": "title",
            "title": "Title"
        }
    ]
}

```

Create form list templates:

```

{
        "name": "forms-list.html",
        "template": " <div><error ng-include=\" 'widget_error_banner.html' \" /></div><h3>{{listConfiguration.title}}</h3> <div class=\"left-col\"></div><div class=\"right-col\" ng-include=\" 'form_list_widget.html' \" ></div>"
}

{
        "name": "form_list_widget.html",
        "template": "<div ng-repeat=\"item in data\"><a href=\"#/forms/{{item['_id']}}\">{{item['title']}}</a> <a class=\"btn btn-xs btn-warning glyphicon glyphicon-edit pull-right\" href=\"#/formdesign/{{item['_id']}}\"></a></div>"
}

```