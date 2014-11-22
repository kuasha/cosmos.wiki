#Data structure

```
{
    "type": "form",
    "action": "/service/cosmos.widgets/",
    "name": "widgetEditor",
    "title": "Widget editor",
    "fields": [
        {
            "type": "text",
            "name": "name",
            "title": "Name"
        },
        {
            "title": "Template",
            "type": "codeeditor",
            "options": {},
            "name": "template"
        }
    ],
    "onsuccess": {
        "type": "message",
        "value": "Widget has been saved"
    }
}

```