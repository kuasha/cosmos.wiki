```
[
    {
        "template": "<div ng-show=\"hasError\" class=\"bg-warning\">\n    <button class=\"btn btn-xs btn-danger glyphicon glyphicon-remove pull-right\" ng-click=\"clearError();\"></button>\n    <div><label>Error code:</label><span ng-bind=\"status\" /></div> \n    <div ng-bind=\"status_data\"></div>\n</div>",
        "_id": "541ae94c5ef0080002a0d8bb",
        "name": "cosmos.widget_error_banner.html",
        "createtime": "2014-09-18 14:16:44.800132",
        "owner": "53af74d48c66ab119e60c2d7"
    },
    {
        "template": "<div>\n<error ng-include=\" 'cosmos.widget_error_banner.html' \" />\n</div>\n<h3>{{listConfiguration.title}}</h3>\n<div class=\"left-col\">\n</div>\n<table class=\"table table-hover right-col\">\n    <thead>\n        <tr>\n            <th ng-repeat=\"column in listConfiguration.columns\" ng-if=\"column.showInList\">{{column.title}}</th>\n            <th ng-if=\"listConfiguration.editable && listConfiguration.itemeditor_id\">&nbsp;</th>\n        </tr>\n    </thead>\n    <tbody>\n        <tr ng-repeat=\"item in data\">\n            <td ng-repeat=\"column in listConfiguration.columns\" ng-click=\"showDetails('lg', item, listConfiguration)\" ng-if=\"column.showInList\">\n                <div ng-if=\"column.widget && column.widget.length>0\" ng-include=\"column.widget\">\n                </div>                \n                \n                <div ng-if=\"!column.widget\">\n                    {{item[column.name]}}\n                </div>\n                \n            </td>\n            <td ng-if=\"listConfiguration.editable &&listConfiguration.itemeditor_id\">\n                <a href=\"#/forms/{{listConfiguration.itemeditor_id}}/{{item._id}}\">Edit</a>\n            </td>\n        </tr>\n    </tbody>\n</table>",
        "_id": "541ae9585ef0080002a0d8bc",
        "name": "cosmos.basiclist.html",
        "createtime": "2014-09-18 14:16:56.794529",
        "owner": "53af74d48c66ab119e60c2d7"
    },
    {
        "template": "<div ui-ace class=\"editor\" readonly=\"readonly\" ng-model=\"item[column.name]\"></div>",
        "_id": "541ae9745ef0080002a0d8bd",
        "name": "cosmos.editor-view.html",
        "createtime": "2014-09-18 14:17:24.939851",
        "owner": "53af74d48c66ab119e60c2d7"
    },
    {
        "template": "<div ng-repeat=\"column in item.columns\">\n    {{column.title}} ({{column.name}})\n</div>",
        "_id": "541ae9825ef0080002a0d8be",
        "name": "cosmos.listconfig-columns.html",
        "createtime": "2014-09-18 14:17:38.760193",
        "owner": "53af74d48c66ab119e60c2d7"
    },
    {
        "template": "<div ng-repeat=\"item in data\"><a href=\"#/forms/{{item['_id']}}\">{{item['title']}}</a> <a class=\"btn btn-xs btn-warning glyphicon glyphicon-edit pull-right\" href=\"#/formdesign/{{item['_id']}}\"></a></div>",
        "_id": "541ae98e5ef0080002a0d8bf",
        "name": "cosmos.form_list_widget.html",
        "createtime": "2014-09-18 14:17:50.653593",
        "owner": "53af74d48c66ab119e60c2d7"
    },
    {
        "template": " <div>\n <error ng-include=\" 'cosmos.widget_error_banner.html' \" /></div>\n <h3>{{listConfiguration.title}}</h3> \n <div class=\"left-col\"></div><div class=\"right-col\" ng-include=\" 'cosmos.form_list_widget.html' \" ></div>\n <a class=\"btn btn-primary\" href=\"#/formdesign/\">New form</a>",
        "_id": "541ae9995ef0080002a0d8c0",
        "name": "cosmos.forms-list.html",
        "createtime": "2014-09-18 14:18:01.429671",
        "owner": "53af74d48c66ab119e60c2d7"
    }
]

```