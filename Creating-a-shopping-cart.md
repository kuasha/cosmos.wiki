Preparation
-----------

Run following commands to create basic application.

```
pip install cosmos
pip install payment
cosmos new-project adminpanel
cd app
bower install
```

Now create a local_settings.py file on root of project:

Put a few parameters here.

```
DB_NAME = "monohori"
LOG_DB_NAME = "monohori_log"

START_OBJECT_CHANGE_MONITOR = False
```

Look at settings.py for more configurable parameters. You should put all custom values in local_settings.py file. This will aloow you to upgrade the application later easily.


All objects
-----------

```
cosmos.applications
cosmos.forms
cosmos.globalsettings
cosmos.listconfigurations
cosmos.pages
cosmos.rbac.object.role
cosmos.singleitemconfig
cosmos.users
cosmos.widgets
monohori.orders
monohori.products
```

Global settings
---------------

Object: cosmos.globalsettings

```
[
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541dd40d1d61d8795e381793",
        "createtime": "2014-09-20 15:22:53.943860",
        "defaultappid": "2ffd756e73177b96ca77573644bb29bb"
    }
]
```


Applications
------------
Object: cosmos.applications

```
[
    {
        "website": "http://www.cosmosframework.com",
        "license": "MIT",
        "copyright": "(c) 2014, Maruf Maniruzzaman",
        "author": "Maruf Maniruzzaman",
        "title": "Cosmos Admin Application",
        "settings": {
            "indexPageId": "541dd4e01d61d8795e381795"
        },
        "createtime": "2014-09-20 15:23:41.286348",
        "contact": "marufm@cosmosframework.com",
        "version": "0.00.001.00",
        "modifytime": "2014-09-20 15:30:14.587724",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "path": "monohori",
        "_id": "541dd43d1d61d8795e381794",
        "id": "2ffd756e73177b96ca77573644bb29bb",
        "name": "cosmos.application.admin"
    }
]
```

Roles
-----

Object: cosmos.rbac.object.role

```
[
    {
        "name": "Anonymous",
        "role_items": [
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
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "cosmos.pages",
                "type": "object.RoleItem",
                "property_name": "*"
            },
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
                "object_name": "cosmos.listconfigurations",
                "type": "object.RoleItem",
                "property_name": "*"
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "monohori.products",
                "type": "object.RoleItem",
                "property_name": "*"
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "userfiles.products",
                "type": "object.RoleItem",
                "property_name": "*"
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "cosmos.singleitemconfig",
                "type": "object.RoleItem",
                "property_name": "*"
            },
            {
                "access": [
                    "INSERT"
                ],
                "object_name": "cosmos.users",
                "type": "object.RoleItem",
                "property_name": "*"
            }
        ],
        "sid": "a86976fe-e20c-4c30-ac27-0c9b2691bb8a",
        "modifytime": "2014-10-13 01:00:06.387252",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541df2891d61d87d8b246c16",
        "type": "object.Role",
        "createtime": "2014-09-20 17:32:57.509899"
    },
    {
        "name": "Logged in users",
        "role_items": [
            {
                "object_name": "monohori.orders",
                "type": "object.RoleItem",
                "owner_access": [
                    "READ",
                    "INSERT",
                    "WRITE"
                ],
                "property_name": "*"
            },
            {
                "access": [
                    "READ"
                ],
                "object_name": "cosmos.forms",
                "type": "object.RoleItem",
                "property_name": "*"
            }
        ],
        "sid": "08c6393a-72d8-4b0e-a6f4-8af45ccdd4b1",
        "modifytime": "2014-10-13 01:44:00.153080",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "543b20b61d61d84094885cc7",
        "type": "object.Role",
        "createtime": "2014-10-12 20:45:42.649445"
    }
]
```



List configurations
-------------------

Object: cosmos.listconfigurations

```
[
    {
        "objectName": "monohori.products",
        "title": "Products",
        "widgetName": "monohori.basicproductlist.html",
        "modifytime": "2014-09-27 13:16:24.668062",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4dc31d61d80e487e6ae2",
        "createtime": "2014-09-21 18:14:27.379368",
        "columns": [
            {
                "showInList": true,
                "name": "title",
                "title": "Title"
            },
            {
                "showInList": true,
                "name": "list_price",
                "title": "List price"
            },
            {
                "showInList": true,
                "name": "current_price",
                "title": "Current price"
            },
            {
                "showInList": "",
                "name": "images",
                "title": "Images"
            },
            {
                "showInList": "",
                "name": "thumbnailimage",
                "title": "Thumbnail"
            }
        ]
    }
]
```

Single item config
------------------

Object: cosmos.singleitemconfig

```
[
    {
        "objectName": "monohori.products",
        "fields": [
            {
                "type": "widgethost",
                "value": "monohori.productpage"
            }
        ],
        "modifytime": "2014-09-27 00:59:04.170226",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "5425e6c61d61d82cc06e8a55",
        "createtime": "2014-09-26 18:20:54.866242",
        "columns": [
            {
                "name": "list_price"
            },
            {
                "name": "title"
            },
            {
                "name": "description"
            },
            {
                "name": "current_price"
            },
            {
                "name": "images"
            }
        ]
    }
]
```

Forms
-----

Object: cosmos.forms

```
[
    {
        "name": "products",
        "title": "Products",
        "fields": [
            {
                "type": "text",
                "name": "title",
                "title": "Title"
            },
            {
                "title": "Description",
                "type": "textarea",
                "options": {},
                "name": "description"
            },
            {
                "type": "text",
                "name": "list_price",
                "title": "List price"
            },
            {
                "type": "text",
                "name": "current_price",
                "title": "Your price"
            },
            {
                "fields": [
                    {
                        "type": "text",
                        "title": ""
                    }
                ],
                "title": "Images",
                "type": "array",
                "options": {
                    "primitive": true
                },
                "name": "images"
            }
        ],
        "onsuccess": {
            "type": "message",
            "value": "Product has been created"
        },
        "action": "/service/monohori.products",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541e39771d61d87f758e5d1a",
        "type": "form",
        "createtime": "2014-09-20 22:35:35.122731"
    },
    {
        "name": "listconfiguration",
        "title": "List configuration",
        "fields": [
            {
                "type": "text",
                "name": "title",
                "title": "Title"
            },
            {
                "type": "text",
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
                        "type": "text",
                        "name": "title",
                        "title": "Title"
                    },
                    {
                        "type": "text",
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
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4bdf1d61d80e487e6adb",
        "type": "form",
        "createtime": "2014-09-21 18:06:23.728445"
    },
    {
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
        },
        "action": "/service/cosmos.widgets/",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "542434821d61d82cc06e8a4f",
        "type": "form",
        "createtime": "2014-09-25 11:28:02.911996"
    },
    {
        "name": "orderForm",
        "title": "Order form",
        "fields": [
            {
                "type": "text",
                "name": "name",
                "title": "Name"
            },
            {
                "type": "text",
                "name": "phone",
                "title": "Phone"
            },
            {
                "fields": [
                    {
                        "type": "text",
                        "name": "street",
                        "title": "Street"
                    },
                    {
                        "type": "text",
                        "name": "line2",
                        "title": "Line 2"
                    },
                    {
                        "type": "text",
                        "name": "city",
                        "title": "City"
                    },
                    {
                        "type": "text",
                        "name": "state",
                        "title": "State"
                    },
                    {
                        "type": "text",
                        "name": "postcode",
                        "title": "ZIP/ Postal code"
                    },
                    {
                        "type": "text",
                        "name": "country",
                        "title": "Country"
                    }
                ],
                "title": "Address",
                "type": "composite",
                "options": {},
                "name": "address"
            }
        ],
        "onsuccess": {
            "type": "url",
            "value": "https://monohori.com/payment/awssimplepay/start/{{_id}}/"
        },
        "owner": "541dd27fcfa08fa8a1755a6f",
        "modifytime": "2014-10-11 16:27:24.144261",
        "action": "/service/monohori.orders/",
        "_id": "542874741d61d84565570584",
        "type": "form",
        "createtime": "2014-09-28 16:49:56.605222"
    }
]
```


Widgets
-------

```
[
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4c921d61d80e487e6adc",
        "name": "cosmos.widget_error_banner.html",
        "template": "<div ng-show=\"hasError\" class=\"bg-warning\">\n    <button class=\"btn btn-xs btn-danger glyphicon glyphicon-remove pull-right\" ng-click=\"clearError();\"></button>\n    <div><label>Error code:</label><span ng-bind=\"status\" /></div> \n    <div ng-bind=\"status_data\"></div>\n</div>",
        "createtime": "2014-09-21 18:09:22.211523"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4ca01d61d80e487e6add",
        "name": "cosmos.basiclist.html",
        "template": "<div>\n<error ng-include=\" 'cosmos.widget_error_banner.html' \" />\n</div>\n<h3>{{listConfiguration.title}}</h3>\n<div class=\"left-col\">\n</div>\n<table class=\"table table-hover right-col\">\n    <thead>\n        <tr>\n            <th ng-repeat=\"column in listConfiguration.columns\" ng-if=\"column.showInList\">{{column.title}}</th>\n            <th ng-if=\"listConfiguration.editable && listConfiguration.itemeditor_id\">&nbsp;</th>\n        </tr>\n    </thead>\n    <tbody>\n        <tr ng-repeat=\"item in data\">\n            <td ng-repeat=\"column in listConfiguration.columns\" ng-click=\"showDetails('lg', item, listConfiguration)\" ng-if=\"column.showInList\">\n                <div ng-if=\"column.widget && column.widget.length>0\" ng-include=\"column.widget\">\n                </div>                \n                \n                <div ng-if=\"!column.widget\">\n                    {{item[column.name]}}\n                </div>\n                \n            </td>\n            <td ng-if=\"listConfiguration.editable &&listConfiguration.itemeditor_id\">\n                <a href=\"#/forms/{{listConfiguration.itemeditor_id}}/{{item._id}}\">Edit</a>\n            </td>\n        </tr>\n    </tbody>\n</table>",
        "createtime": "2014-09-21 18:09:36.974878"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4cae1d61d80e487e6ade",
        "name": "cosmos.editor-view.html",
        "template": "<div ui-ace class=\"editor\" readonly=\"readonly\" ng-model=\"item[column.name]\"></div>",
        "createtime": "2014-09-21 18:09:50.878011"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4cbc1d61d80e487e6adf",
        "name": "cosmos.listconfig-columns.html",
        "template": "<div ng-repeat=\"column in item.columns\">\n    {{column.title}} ({{column.name}})\n</div>",
        "createtime": "2014-09-21 18:10:04.111173"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4cca1d61d80e487e6ae0",
        "name": "cosmos.form_list_widget.html",
        "template": "<div ng-repeat=\"item in data\"><a href=\"#/forms/{{item['_id']}}\">{{item['title']}}</a> <a class=\"btn btn-xs btn-warning glyphicon glyphicon-edit pull-right\" href=\"#/formdesign/{{item['_id']}}\"></a></div>",
        "createtime": "2014-09-21 18:10:18.996785"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f4cd71d61d80e487e6ae1",
        "name": "cosmos.forms-list.html",
        "template": " <div>\n <error ng-include=\" 'cosmos.widget_error_banner.html' \" /></div>\n <h3>{{listConfiguration.title}}</h3> \n <div class=\"left-col\"></div><div class=\"right-col\" ng-include=\" 'cosmos.form_list_widget.html' \" ></div>\n <a class=\"btn btn-primary\" href=\"#/formdesign/\">New form</a>",
        "createtime": "2014-09-21 18:10:31.582099"
    },
    {
        "cssclass": "navbar-inner",
        "name": "monohori.cartlink",
        "template": "<a href='/#/a/monohori/page/542437fd1d61d82cc06e8a52/' ng-bind=\"'Cart ['+namedcolection.length('cart')+']';\"></a>",
        "modifytime": "2014-09-25 11:45:37.785832",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "542436bf1d61d82cc06e8a51",
        "createtime": "2014-09-25 11:37:35.455068"
    },
    {
        "name": "monohori.productdetailsview",
        "template": "<div>    \n    <img ng-src=\"/gridfs/userfiles.products/541f49ac1d61d80e487e6ad5\" />\n    <div><b>{{item['title']}}</b></div>\n    <div>List price: {{item['list_price']}}</div>\n    <div>Your price: {{item['current_price']}}</div>\n    <button class=\"btn btn-primary btn-xs\"  ng-click=\"namedcolection.append('cart', item);\">Add to cart</button>\n</div>\n",
        "modifytime": "2014-09-26 16:26:46.500539",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "5425ca371d61d82cc06e8a54",
        "createtime": "2014-09-26 16:19:03.653196"
    },
    {
        "name": "monohori.basicproductlist.html",
        "template": "<div class=\"product\" ng-repeat=\"item in data\">\n    <a ng-href=\"/#/a/monohori/view/5425e6c61d61d82cc06e8a55/{{item._id}}\"><img ng-src=\"{{item['thumbnailimage']}}\" /></a>\n    <div><a ng-href=\"/#/a/monohori/view/5425e6c61d61d82cc06e8a55/{{item._id}}\"><b>{{item['title']}}</b></a></div>\n    <div>List price: {{item['list_price']}}</div>\n    <div>Your price: {{item['current_price']}}</div>\n    <button class=\"btn btn-primary btn-xs\"  ng-click=\"namedcolection.append('cart', item);\">Add to cart</button>\n</div>\n",
        "modifytime": "2014-09-27 13:18:07.707592",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "541f704d1d61d80e6c150db5",
        "createtime": "2014-09-21 20:41:49.980230"
    },
    {
        "name": "monohori.productpage",
        "template": "<field item=\"{'type':'widgethost', 'value':'monohori.cartlink'}\" />\n    <img ng-src=\"/gridfs/userfiles.products/541f49ac1d61d80e487e6ad5\" />\n    <div><b>{{val['title']}}</b></a></div>\n    <div>List price: {{val['list_price']}}</div>\n    <div>Your price: {{val['current_price']}}</div>\n    <button class=\"btn btn-primary btn-xs\"  ng-click=\"namedcolection.append('cart', val);\">Add to cart</button>\n    \n    \n\n",
        "modifytime": "2014-09-27 01:45:40.972659",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "542644621d61d8353a80dea1",
        "createtime": "2014-09-27 01:00:18.479202"
    },
    {
        "name": "monohori.order_payment",
        "template": "<div  ng-init=\"orderId=hashtable.get('orderId')\">\n    <div ng-if=\"orderId\">\n        <a class=\"btn btn-primary\" ng-href=\"https://www.monohori.com/payment/awssimplepay/start/{{hashtable.get('orderId')}}/\">Pay with Amazon Payment</a>\n    </div>\n</div>",
        "modifytime": "2014-10-11 13:53:45.154248",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "543958301d61d8335aef0df4",
        "createtime": "2014-10-11 12:17:52.963208"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "543971361d61d8335a18abac",
        "name": "monohori.order_complete",
        "template": "<div>Your order has been placed.</div>",
        "createtime": "2014-10-11 14:04:38.264974"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "543972591d61d8335a18abae",
        "name": "monohori.order_error",
        "template": "<div>There was an error</div>",
        "createtime": "2014-10-11 14:09:29.444500"
    },
    {
        "name": "monohori.cartview",
        "template": "<div ng-if=\"!orderId\">\n    <div>Total items in cart: <span ng-bind=\"namedcolection.length('cart');\"></span></div>\n    <table class='table'>\n        <tr>\n            <td>Title</td>\n            <td>List pric</td>\n            <td>Your price</td>\n        </tr>\n        <tr ng-repeat=\"citem in namedcolection.getCollection('cart') track by $index\">\n            <td>{{citem.title}}</td>\n            <td>{{citem.list_price}}</td>\n            <td>{{citem.current_price}}</td>\n        </tr>\n        <tr>\n            <td colspan='2'>Total</td>\n            <td ng-bind=\"calculator.sumColumnValues(namedcolection.getCollection('cart'),'current_price')\"</td>\n        </tr>\n        \n    </table> \n\n    <button class=\"btn btn-primary\" ng-click=\"CosmosService.postWithArgs('/service/monohori.orders/', {'items':namedcolection.getCollection('cart'), 'total_price':calculator.sumColumnValues(namedcolection.getCollection('cart'),'current_price')},receiveServiceDataAs,{'name':'orderId', 'parse':true});\">Place Order</button>\n</div>\n    \n<div ng-if=\"orderId\">\n    <div>\n        <div>We have saved your cart items. Reference # {{orderId}}. We will need some more information.</div>\n        <field item='{\"type\":\"formref\", \"value\":{\"formId\":\"542874741d61d84565570584\"}}' val=\"orderId\"></field>\n    </div>\n</div>    \n",
        "modifytime": "2014-10-11 16:34:49.872151",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "542436b91d61d82cc06e8a50",
        "createtime": "2014-09-25 11:37:29.498629"
    }
]
```

Pages
-----

```
[
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "fields": [
            {
                "href": "/gridfs/userfiles.products/541fa1601d61d80e6c150db8/",
                "type": "cssref"
            },
            {
                "brandtitle": "Monohori",
                "type": "menu",
                "brandhref": "/#/a/",
                "fields": [
                    {
                        "cssclass": "navbar-search pull-right",
                        "type": "widgethost",
                        "value": "monohori.cartlink"
                    }
                ]
            },
            {
                "type": "listref",
                "value": {
                    "listId": "541f4dc31d61d80e487e6ae2"
                }
            }
        ],
        "_id": "541dd4e01d61d8795e381795",
        "createtime": "2014-09-20 15:26:24.706944",
        "modifytime": "2014-09-25 11:41:39.235186"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "fields": [
            {
                "type": "widgethost",
                "value": "monohori.productdetailsview"
            }
        ],
        "_id": "5425c9d81d61d82cc06e8a53",
        "createtime": "2014-09-26 16:17:28.153695"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "fields": [
            {
                "type": "widgethost",
                "value": "monohori.order_payment"
            }
        ],
        "_id": "543958831d61d8335aef0df5",
        "createtime": "2014-10-11 12:19:15.375022"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "fields": [
            {
                "type": "widgethost",
                "value": "monohori.order_complete"
            }
        ],
        "_id": "543971111d61d8335a18abab",
        "createtime": "2014-10-11 14:04:01.300667"
    },
    {
        "owner": "541dd27fcfa08fa8a1755a6f",
        "fields": [
            {
                "type": "widgethost",
                "value": "monohori.order_error"
            }
        ],
        "_id": "543972401d61d8335a18abad",
        "createtime": "2014-10-11 14:09:04.149695"
    },
    {
        "fields": [
            {
                "type": "widgethost",
                "value": "monohori.cartview"
            }
        ],
        "loginRequired": true,
        "modifytime": "2014-10-12 20:16:44.890286",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "_id": "542437fd1d61d82cc06e8a52",
        "createtime": "2014-09-25 11:42:53.562826"
    }
]

```


Products
--------
Object: monohori.products
```
[
    {
        "list_price": "150",
        "description": "নক্শী কাঁথা - হাতে সেলাই করা বিছানার চাদর",
        "title": "নক্শী কাঁথা - হাতে সেলাই করা বিছানার চাদর",
        "thumbnailimage": "/gridfs/userfiles.products/541f49ac1d61d80e487e6ad5",
        "owner": "541dd27fcfa08fa8a1755a6f",
        "images": [
            "/gridfs/userfiles.products/541f49ac1d61d80e487e6ad5",
            "/gridfs/userfiles.products/541f49ac1d61d80e487e6ad7"
        ],
        "modifytime": "2014-09-27 13:04:09.026276",
        "current_price": "70",
        "_id": "541f4b2d1d61d80e487e6ada",
        "createtime": "2014-09-21 18:03:25.130789"
    }
]
```

Payment views
-------------

```
import payment  #pip install payment
from payment.amazon.simplepay import *

from tornado import gen
from cosmos.service.requesthandler import RequestHandler
from cosmos.rbac.object import * #pip install cosmos
from cosmos.service.utils import MongoObjectJSONEncoder

DEBUG = True

if DEBUG:
    ACCESS_KEY = "<amazon simple pay access key>"
    SECRET_KEY = "<amazon simple pay secret key>"


REQUEST_URL = "https://authorize.payments-sandbox.amazon.com/pba/paypipeline"
FPS_URL = "https://fps.sandbox.amazonaws.com/"
SIMPLE_PAY_SUCCESS_URL = "https://monohori.com/payment/awssimplepay/success/" #match your endpoint
SIMPLE_PAY_FAILED_URL = "https://monohori.com/payment/awssimplepay/failed/" #match your endpoint

ORDER_OBJECT_NAME = 'monohori.orders'
TOTAL_PRICE_FIELD = 'total_price'

ORDER_COMPLETE_URL = "https://monohori.com/#/a/monohori/page/543971111d61d8335a18abab/"
ORDER_FAILEDE_URL = "https://monohori.com/#/a/monohori/page/543972401d61d8335a18abad/"


class AwsSimplePayHandler(RequestHandler):
    @gen.coroutine
    def get(self, order_id):

        if order_id == "0000":
            order_id = self.get_cookie("orderId")

        print("Starting AWS payment for orderId: "+order_id)

        obj_serv = self.settings['object_service']
        columns = [TOTAL_PRICE_FIELD]
        cursor = obj_serv.load(SYSTEM_USER, ORDER_OBJECT_NAME, order_id, columns)
        order  = yield cursor
        if not order:
            raise tornado.web.HTTPError(404, "Not found")


        sp = payment.amazon.simplepay.SimplePay(ACCESS_KEY, SECRET_KEY, REQUEST_URL, FPS_URL)
        form_inputs = sp.create_form_inputs(order[TOTAL_PRICE_FIELD],                    # Amount
                                            "Test order",           # Description
                                            order['_id'],               # Reference Id
                                            1,                      # Immediate Return
                                            SIMPLE_PAY_SUCCESS_URL,
                                            SIMPLE_PAY_FAILED_URL,
                                            None,                   # Process Immediate

        output_form = sp.generate_form(form_inputs, REQUEST_URL)
        self.write(output_form)


class AwsSimplePaySuccessHandler(RequestHandler):
    @gen.coroutine
    def get(self):
        data = {k: ''.join(v) for k, v in self.request.arguments.iteritems()}
        order_id = data['referenceId']
        obj_serv = self.settings['object_service']
        columns = [TOTAL_PRICE_FIELD]
        cursor = obj_serv.load(SYSTEM_USER, ORDER_OBJECT_NAME, order_id, columns)
        order  = yield cursor
        if not order:
            raise tornado.web.HTTPError(404, "Not found")

        encoded_data = urllib.urlencode(data)
        sp = payment.amazon.simplepay.SimplePay(ACCESS_KEY, SECRET_KEY, REQUEST_URL, FPS_URL)
        result = sp.verify_success_return(encoded_data, SIMPLE_PAY_SUCCESS_URL)

        if result == 'Success':
            save_data = {"owner":SYSTEM_USER, "payment": {"type": "AWS_SIMPLE_PAY", "data": data, "status": result}}

            promise = obj_serv.update(SYSTEM_USER, ORDER_OBJECT_NAME, order_id, save_data)
            result = yield promise
            data = MongoObjectJSONEncoder().encode({"error": result.get("err"),  "n":result.get("n"), "ok": result.get("ok"), "updatedExisting": result.get("updatedExisting")})
            self.redirect(ORDER_COMPLETE_URL)
        else:
            self.redirect(ORDER_FAILEDE_URL)
```


Additional endpoints
---------------------
```

    (r"/payment/awssimplepay/start/(.*)/", AwsSimplePayHandler),
    (r"/payment/awssimplepay/success/", AwsSimplePaySuccessHandler),

```



