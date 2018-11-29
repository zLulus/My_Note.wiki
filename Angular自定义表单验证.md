为年龄输入框添加了两个验证，并分情况填写了提示语    
```html
<form nz-form [formGroup]="validateForm">
  <nz-form-item>
    <nz-form-label [nzSpan]="3" nzRequired>年龄</nz-form-label>
    <nz-form-control [nzSpan]="8" nzHasFeedback>
      <input nz-input formControlName="age" placeholder="请输入年龄">
      <nz-form-explain *ngIf="validateForm.get('age').dirty && validateForm.get('age').errors">
        <ng-container *ngIf="validateForm.get('age').hasError('required')">请输入年龄</ng-container>
        <!--自定义验证  注意加单引号-->
        <ng-container *ngIf="validateForm.get('age').hasError('isMoreThanZero')">年龄必须为数字，且大于等于0</ng-container>
      </nz-form-explain>
    </nz-form-control>
  </nz-form-item>
</form>
```
[Validators.required, this.isMoreThanZero]为age字段的验证列表   
其中Validators.required是Validators提供的验证，this.isMoreThanZero是自定义验证    
```ts
this.validateForm = this.fb.group({
    age: [null, [Validators.required, this.isMoreThanZero]], // 年龄
});
```
自定义isMoreThanZero的验证规则    
```ts
/**
 * @description  自定义表单验证:是数字并且大于等于0
 */
isMoreThanZero = (control: FormControl) => {
    if (!control.value) {
        return { required: true };
    } else if (isNaN(Number(control.value)) || control.value < 0) {
        // 注意，这里返回的是isMoreThanZero，才能对应.hasError('isMoreThanZero')
        return {  isMoreThanZero: true };
    }
}
```

#### 示例代码
https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetCore/CoreNgAlain/src/app/routes/data-transfer
#### 参考资料
https://www.angular.cn/api/forms/Validators