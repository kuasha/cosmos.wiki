Page control copies $routeParams in $scope.routeParams . So it is possible to access the routeParams values from a field.

```
<div ng-if="routeParams">
    <field item='{"type":"list", "config": {"objectName": "cosmos.pages", "filter":routeParams["filter"], "title": "Pages", "widgetName": "cosmos.basiclist.html","columns": [{"showInList": true, "name": "_id", "title": "Id"}, { "showInList": true, "name": "title","title": "Title"}]}}'>
</field>
</div>
```

Unfortunately we need to pass all required values for the list configuration.

Alternatively list configuration takes a parameter useQueryFilterParam which can be set to true and filter can be passed as query parameter. In this case parameter name must be filter. This options is available as a simple checkbox in the App Studio list designer.

