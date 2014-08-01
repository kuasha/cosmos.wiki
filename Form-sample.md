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