Scope(作用域) 是应用在 HTML (视图) 和 JavaScript (控制器)之间的纽带  
Scope 是一个对象，有可用的方法和属性  
创建控制器时，你可以将 $scope 对象当作一个参数传递  
当在控制器中添加 $scope 对象时，视图 (HTML) 可以获取了这些属性   
视图中，你不需要添加 $scope 前缀, 只需要添加属性名即可，如： {{carname}}    
scope 是模型  
scope 是一个 JavaScript 对象，带有属性和方法，这些属性和方法可以在视图和控制器中使用    

# 根作用域
所有的应用都有一个 $rootScope，它可以作用在 ng-app 指令包含的所有 HTML 元素中   
$rootScope 可作用于整个应用中。是各个 controller 中 scope 的桥梁。用 rootscope 定义的值，可以在各个 controller 中使用    

# 示例
```html
<div ng-app="myApp" ng-controller="myCtrl">

    <h1>姓氏为 {{lastname}} 家族成员:</h1>

    <ul>
       <!--从变量names里面循环变量x(x in names)-->
        <li ng-repeat="x in names">{{x}} {{lastname}}</li>
    </ul>

</div>
<p>注意 $rootScope 在循环对象内外都可以访问。</p>
<script>
    var app = angular.module('myApp', []);
    //传参里面，可以有$scope、$rootScope
    app.controller('myCtrl', function($scope, $rootScope) {
        $scope.names = ["Emil", "Tobias", "Linus","John"];
        $rootScope.lastname = "Refsnes";
    });
</script>
```