#### 实现效果
form表单控件的实时更新

#### 关键代码
```typescript
// 这里有一个控件数组，包含控件的显示名称、属性名和控件类型（输入框、图片上传、富文本编辑器等等）
this.properties=[
  {nameChain:'属性名'，controlType:0,displayName:'显示名称'}
]
// 先清理之前的控件
this.validateForm.clearValidators();
this.properties.forEach(property => {
  // 根据新控件数组，插入控件
  this.validateForm.addControl(property.nameChain, this.fb.control(null, Validators.required));
});
```
前端循环properties，填充控件即可
```html
// 这里不是使用的form
<div *ngFor="let property of properties">
    <label>{{property.displayName}}</label>
    <!--输入框-->
    <div *ngIf="property.controlType==0">
        <input nz-input type="text" class="form-control" name="{{property.nameChain}}" [(ngModel)]="this.dataObj[property.nameChain]">
    </div>
</div>
```

#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetCore/CoreNgAlain/src/app/routes/form-set-dynamic-control

#### 参考资料
https://stackoverflow.com/questions/36627573/angular2-form-controlgroup-who-hold-an-undefined-number-of-control/36641967#36641967