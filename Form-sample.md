```
        $scope.form_sample = {
            "title": "Test form",
            "fields": [
                {
                    "fields": [
                        {
                            "type": "text",
                            "name": "fname",
                            "title": "First name"
                        },
                        {
                            "type": "text",
                            "name": "lname",
                            "title": "Last name"
                        }
                    ],
                    "type": "composite",
                    "name": "name",
                    "title": "Name"
                },
                {
                    "type": "text",
                    "name": "email",
                    "title": "Email"
                },
                {
                    "title": "Gender",
                    "type": "radiogroup",
                    "options": { "choices":[
                        {
                            "value": "male",
                            "title": "Male"
                        },
                        {
                            "value": "female",
                            "title": "Female"
                        }
                    ]},
                    "name": "gender"
                },
                {
                    "title": "Nationality",
                    "type": "select",
                    "options":{ "choices": [
                        {
                            "value": "BD",
                            "title": "Bangladesh"
                        },
                        {
                            "value": "US",
                            "title": "United States"
                        }
                    ]},
                    "name": "nationality",
                    "nullable": true
                },
                {
                    "type": "checkbox",
                    "name": "subscribe",
                    "title": "Subscribe to newsletter"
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
                            "name": "city",
                            "title": "City"
                        },
                        {
                            "type": "text",
                            "name": "zip",
                            "title": "Zip/Postal Code"
                        }
                    ],
                    "type": "composite",
                    "name": "address",
                    "title": "Address"
                },
                {
                    "type": "textarea",
                    "name": "notes",
                    "title": "Notes"
                }
            ],
            "id": "myform",
            "createtime": "2014-07-19 13:21:06.842626",
            "owner": "53b8d4408c66ab04ba0aef98",
            "modifytime": "2014-07-19 13:46:30.429590",
            "action": "/service/userdata.person/",
            "_id": "53cad3328c66ab6922b9c47f",
            "method": "POST"
        };

```

Form having array field:

```
{'name': 'form', "title": "Test form", 'type': 'composite',
            'fields': [
                {'name': 'name', "title": "Name", 'type': 'text'},
                {'name': 'address', "title": "Address", 'type': 'composite',
                    'fields': [
                        {'name': 'street', "title": "Street", 'type': 'textarea'},
                        {'name': 'city', "title": "City", 'type': 'text'},
                        {'name': 'zip', "title": "Zip/Postal", 'type': 'text'},
                        {'name': 'state', "title": "State", 'type': 'text'},
                        {'name': 'members', "title": "Members", 'type': 'array',
                            'fields': [
                                {'name': 'name', "title": "Name", 'type': 'text'}
                            ]
                        }
                    ]
                },
                {
                    "title": "Nationality",
                    "type": "select",
                    "options": { "choices": [
                        {
                            "value": "BD",
                            "title": "Bangladesh"
                        },
                        {
                            "value": "US",
                            "title": "United States"
                        }
                    ]},
                    "name": "nationality",
                    "nullable": true
                },
                {
                    "title": "Created by",
                    "type": "lookup",
                    "options": {
                        "lookups": [
                            {
                                "url": "/service/cosmos.users/?columns=username",
                                "lookupname": "Users",
                                "ref":"user",
                                "value": "_id",
                                "title": "username"
                            },
                            {
                                "url": "/service/cosmos.users/?columns=username",
                                "lookupname": "Organizations",
                                "ref":"organization",
                                "value": "_id",
                                "title": "username"
                            }
                        ]
                    },
                    "name": "createdby"
                },
                {
                    "title": "Gender",
                    "type": "radiogroup",
                    "options": { "choices": [
                        {
                            "value": "male",
                            "title": "Male"
                        },
                        {
                            "value": "female",
                            "title": "Female"
                        }
                    ]},
                    "name": "gender"
                },
                {"name": "subscribe", "title": "Subscribe to newsletter", "type": "checkbox"},
                {'name': 'assets', "title": "Assets", 'type': 'array',
                    'fields': [
                        {'name': 'type', "title": "Type", 'type': 'text'},
                        {'name': 'price', "title": "Price", 'type': 'text'},
                        {'name': 'brand', "title": "Brand", 'type': 'composite',
                            'fields': [
                                {'name': 'name', "title": "Name", 'type': 'text'},
                                {'name': 'locations', "title": "Locations", 'type': 'array',
                                    'fields': [
                                        {'name': 'city', "title": "City", 'type': 'text'}
                                    ]
                                }
                            ]
                        }
                    ]
                }
            ]
        }

```
