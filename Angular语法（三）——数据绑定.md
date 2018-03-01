## 绑定类型
绑定类型可以按照数据流的方向分为三类：从源到视图，从视图到源，以及双向序列     
![1](https://user-images.githubusercontent.com/19277908/36829709-69ac4060-1d5b-11e8-989a-dbb06d7013ba.png)
#### 示例
```html
<!-- Bind button disabled state to `isUnchanged` property -->
<button [disabled]="isUnchanged">Save</button>
```

## 绑定对象
![1](https://user-images.githubusercontent.com/19277908/36829970-71fb7992-1d5c-11e8-8789-2d503c6c1f3c.png)     
#### 不要忘记方括号
正确的写法
```html
<app-hero-detail [hero]="currentHero"></app-hero-detail>
```
错误的写法
```html
<!-- ERROR: HeroDetailComponent.hero expects a
     Hero object, not the string "currentHero" -->
  <app-hero-detail hero="currentHero"></app-hero-detail>
```
HeroDetail组件的hero属性需要一个Hero对象，这正是您在属性绑定中发送的内容：括号告诉Angular评估模板表达式。     
如果省略方括号，Angular会将该字符串视为常量并使用该字符串初始化目标属性。     