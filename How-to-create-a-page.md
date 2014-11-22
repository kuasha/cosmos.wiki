A page has following data structure

```
{
    "type": "page"
    "title": "Test page",
    "loginRequired": false,
    "fields": [
        {
            "type": "menuref",
            "value": {
                "menuId": "544d4e14edb0583b75dbe299"
            }
        },
        {
            "blocktype": "h2",
            "type": "htmlblock",
            "value": "Welcome to my cool site"
        },
        {
            "type": "chartref",
            "value": {
                "chartId": "545834888c66ab322e3865f0"
            },
            "title": "Cool Chart"
        },
        {
            "title": "Form",
            "type": "formref",
            "value": {
                "formId": "544be3efedb05831be77e534"
            }
        },
        {
            "type": "twocolumn",
            "leftcolumn": [
                {
                    "blocktype": "p",
                    "type": "htmlblock",
                    "options": {},
                    "value": "Hello <world>",
                    "title": "Html"
                }
            ],
            "rightcolumn": [
                {
                    "blocktype": "p",
                    "type": "htmlblock",
                    "options": {},
                    "value": "world!",
                    "title": "Html"
                }
            ]
        },
        {
            "type": "threecolumn",
            "leftcolumn": [
                {
                    "blocktype": "p",
                    "type": "htmlblock",
                    "value": "col1 paragraph content"
                }
            ],
            "midcolumn": [
                {
                    "blocktype": "p",
                    "type": "htmlblock",
                    "value": "col2 paragraph content"
                }
            ],
            "rightcolumn": [
                {
                    "blocktype": "p",
                    "type": "htmlblock",
                    "value": "col3"
                }
            ]
        }
    ]
}

```

A page contains title that is set as page title and put in the head section of rendered page. You may set the page to require login using ```loginRequired``` field. Page SHOULD contain one or more fields.

The example page above will show a menu bar, a title, a chart, a form and two static blocks- one showing how to use a two column structure and another showing how to create a three columns structure in a page when rendered. [TODO: Add a list]. 

##Page fields


Page allows following field types. While it all field types allowed by a form if a form is required it should be created as form and put inside the page as reference.

###Menu reference

It will render a menu bar. The menu bar must be created first and id should be set to value.menuId

```
        {
            "type": "menuref",
            "value": {
                "menuId": "544d4e14edb0583b75dbe299"
            }
        }
```

so that the page viewer can find the menu in the system.

##Page designer

To make the page design easy there is a drag-drop page designer.


