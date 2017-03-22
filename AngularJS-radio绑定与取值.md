```html
<form action="" method="get">满意程度
    <!--设置每个radio的值，绑定给vm.evaluationGrade-->
    <!--ng-checked设置默认选中-->
    <label><input name="Satisfaction" type="radio" value="1" ng-checked="true" ng-model="vm.evaluationGrade"/>满意 </label>
    <label><input name="Satisfaction" type="radio" value="2" ng-model="vm.evaluationGrade"/>一般 </label>
    <label><input name="Satisfaction" type="radio" value="3" ng-model="vm.evaluationGrade"/>差评 </label>
</form> 
```

```js
var app = angular.module("InquiryDetailApp", []);
app.controller("InquiryDetailCtrl",
[
    "$scope", "$http", 
    function ($scope, $http) {
        var vm = this;
        //评价等级
        vm.evaluationGrade = 1;
        //评论
        vm.comment = function () {
            alert(vm.evaluationGrade);
        }
    }
]);
```