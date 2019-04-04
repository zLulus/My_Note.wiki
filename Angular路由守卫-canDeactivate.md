#### 目的
离开页面时，做出逻辑判断   
以ng-alain的项目为基础做演示       
效果如图：    
![test3](https://user-images.githubusercontent.com/19277908/44137982-f62ef5c4-a0a4-11e8-95b8-4c148c04eb97.gif)    
而canDeactivate就是控制是否允许离开路由的      

#### 关键代码
定义一个CanDeactivateGuardService   
```typescript
export class CanDeactivateGuardService implements CanDeactivate<CanDeactivateComponent> {

    canDeactivate(component: CanDeactivateComponent,
                  route: ActivatedRouteSnapshot,
                  state: RouterStateSnapshot): Observable<boolean> | boolean {
        return component.leaveTip();
    }
}
```
在component中完成leaveTip方法    
```typescript
leaveTip() {
  return Observable.create((observer) => {
    if(!this.isSave){
      this.modalService.confirm({
        nzTitle: '页面离开提示',
        nzContent: '数据尚未保存，是否离开该页面？',
        nzOnOk: async () => {
            observer.next(true);
        },
        nzOnCancel: () => {
            observer.next(false);
        }
      });
    }
    else{
      observer.next(true);
    }
  });
}
```
设置ng-alain的ReuseTabMatchMode，排除can-deactivate这个目标路由    
```typescript
this.reuseTabService.mode = ReuseTabMatchMode.URL;
const excludes = new Array<RegExp>();
excludes.push(new RegExp('/can-deactivate'));
this.reuseTabService.excludes = excludes;
```

#### 示例代码
[示例代码](https://github.com/zLulus/NotePractice/tree/dev3/Website/DotNetCore/CoreNgAlain/src/app/routes/can-deactivate)

#### 参考资料
[feat(abc: reuse-tab): new reuse-tab component plans!](https://github.com/cipchk/ng-alain/issues/101)     
[Angular路由守卫](https://www.jianshu.com/p/8d468bafa2f4)    
[CanDeactivate](https://www.angular.cn/api/router/CanDeactivate)     