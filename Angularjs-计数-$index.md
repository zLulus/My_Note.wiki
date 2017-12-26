$index可以在ng-repeat直接使用，从0开始计数    
```
<div ng-repeat="item in vm.data">
    <!--从0开始计数-->
    {{$index}}
</div>
```