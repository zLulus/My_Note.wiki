#### 安装
```cmd
npm install echarts --save
npm install @types/echarts --save
```

#### 基本使用
定义一个dom
```html
<div id="chart" style="min-width: 1500px;min-height:800px;"></div>
```
定义对象
```ts
//数据
eChartDatas: any;
//图例
legends:any;

//echart
echarts: any;
myChart: any;
```
获得echarts对象
```ts
// 基于准备好的dom，初始化echarts实例
this.echarts = require('echarts');
//只能初始化一次:https://www.echartsjs.com/api.html#echarts.init
if (this.myChart == null || this.myChart == undefined) {
  this.myChart = this.echarts.init(document.getElementById('chart') as HTMLDivElement);
}
```

#### 多折线图生成
```ts

```

#### 示例代码
[示例代码]()

#### 参考资料
[Is it possible to use ECharts Baidu with Angular 2 and TypeScript](https://stackoverflow.com/questions/38158318/is-it-possible-to-use-echarts-baidu-with-angular-2-and-typescript)    
[Ionic2系列——在Ionic2中使用ECharts](http://www.cnblogs.com/yanxiaodi/p/6203168.html)    
[echarts demo](https://echarts.baidu.com/examples/)     
[echarts 多折线demo](https://echarts.baidu.com/examples/editor.html?c=dynamic-data2&qq-pf-to=pcqq.c2c)