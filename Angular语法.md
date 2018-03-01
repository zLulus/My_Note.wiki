## 双花括号{{}}
展示数据
```ts
title = 'Tour of Heroes';
myHero = 'Windstorm';
```
```html
<h1>{{title}}</h1>
<h2>My favorite hero is: {{myHero}}</h2>
```

## *ngFor
展示列表
```ts
heroes = ['Windstorm', 'Bombasto', 'Magneta', 'Tornado'];
```
```html
<ul>
    <li *ngFor="let hero of heroes">
        {{ hero }}
    </li>
</ul>
```

## *ngIf
基于真/假条件插入或移除元素    
```html
<p *ngIf="heroes.length > 3">There are many heroes!</p>
```
Angular没有显示和隐藏信息。 它是从DOM中添加和删除段落元素。 这可以提高性能，特别是在大型项目中，当有条件地包含或排除大量的HTML与许多数据绑定时。    
