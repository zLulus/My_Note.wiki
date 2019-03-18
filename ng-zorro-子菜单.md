#### 效果   
![1](https://user-images.githubusercontent.com/19277908/54539161-98f92200-49d0-11e9-8702-69a6b8412668.png)   

#### 代码
```ts
// 初始化菜单
// res.menu是一个Menu数组
// 在后端创建子菜单
res.menu.push({
  text: "",
  i18n: "子菜单",
  acl: "",
});
let index=res.menu.length-1;
res.menu[index].children=[];
res.menu[index].children.push({
  text: "导航1",
  i18n: "menu1",
  acl: "",
  link: "/menu1",
});
res.menu[index].children.push({
  text: "导航2",
  i18n: "menu2",
  acl: "",
  link: "/menu2",
});
this.menuService.add(res.menu);
```

[示例代码](https://github.com/zLulus/NotePractice/blob/dev3/Website/DotNetCore/CoreNgAlain/src/app/core/startup/startup.service.ts)   
[参考资料](https://github.com/NG-ZORRO/ng-zorro-antd/issues/364)   