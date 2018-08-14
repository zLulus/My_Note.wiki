[(ngModel)] + Output  和  Form是两套内容
        <app-upload-sort [(fileBindList)]="this.dataObj[property.nameChain]" #uploadSort></app-upload-sort>
    // 图片输出
    @Output()
    fileBindListChange = new EventEmitter();
    // 初始化图片
    @Input()
    public set fileBindList(v: []) {
        if (v) {
            this.fileList = v;
            this.fileBindListChange.emit(v);
        }
    }
Form的动态初始化
    参考资料：https://stackoverflow.com/questions/36627573/angular2-form-controlgroup-who-hold-an-undefined-number-of-control/36641967#36641967
build压缩
    ng build --prod
前端存储
    localstorage
    indexdb
    sessionstorage
#nzTable   模块变量
[]   输入（绑定值）
()   输出（绑定事件）
    补充说明：
        []是控件监控外部变化
        ()是监听事件,交给外部变化内部值的权利
        二者都是“监听”，非一次性
        [name]="a"，a发送变化,name一直跟着改变，但是name发生变化，a不改变
            总之[]写在哪个组件,哪个组件就被动接受值;()写在哪个组件,就是监听哪个组件的值变化
[()]  输入输出
nzShowExpand  指令属于ng  ng-zorro：指令
    正常来说也是需要加中括号的，不加中括号是没有绑定值的省略写法
{{用于需要代码的地方}}   
    name="{{property.nameChain}}"   html
    [(nzFileList)]="this.dataObj[property.nameChain]"  这里本身接收代码
    [(nzFileList)]="'单引号输入字符串'"
*ngFor =ngFor  两种写法  