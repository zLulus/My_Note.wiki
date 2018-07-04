1.edit "start" of your package.json to look below
```
"start": "ng serve --proxy-config proxy.conf.json",
```
2.create a new file called proxy.conf.json in the root of the project and inside of that define your proxies like below
```
{
  "/api": {
    "target": "http://api.yourdomai.com",
    "secure": false
  }
}
```
3.Important thing is that you use npm start instead of ng serve

#### 参考资料
https://stackoverflow.com/questions/37172928/angular-cli-server-how-to-proxy-api-requests-to-another-server