```ts
{
	path: 'users',
	//权限，AppRouteGuard判定
	data:{permission:'Pages.Users.Query',title: '用户列表'},
	component: UsersComponent,
	canActivate: [AppRouteGuard],
},
```

```ts
import { Injectable } from '@angular/core';
import { PermissionCheckerService } from '@abp/auth/permission-checker.service';
import { AppSessionService } from '@shared/session/app-session.service';

import {
  CanActivate,
  Router,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  CanActivateChild,
} from '@angular/router';

@Injectable()
export class AppRouteGuard implements CanActivate, CanActivateChild {
  constructor(
    private _permissionChecker: PermissionCheckerService,
    private _router: Router,
    private _sessionService: AppSessionService,
  ) { }

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot,
  ): boolean {
    //未登录
    if (!this._sessionService.user) {
      this._router.navigate(['/account/login']);
      return false;
    }
    //不要求权限
    debugger
    if (!route.data || !route.data['permission']) {
      return true;
    }
    //判定权限
    if (this._permissionChecker.isGranted(route.data['permission'])) {
      return true;
    }
    let url=this.selectBestRoute();
    this._router.navigate([url]);
    return false;
  }

  canActivateChild(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot,
  ): boolean {
    return this.canActivate(route, state);
  }

  selectBestRoute(): string {
    if (!this._sessionService.user) {
      return '/account/login';
    }

    if (this._permissionChecker.isGranted('Pages.Users.Query')) {
      return '/app/admin/users';
    }

    return '/app/home';
  }
}

```