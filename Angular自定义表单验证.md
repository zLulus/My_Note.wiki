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
```ts
this.validateForm = this.fb.group({
    age: [null, [Validators.required, this.isMoreThanZero]], // 年龄
});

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