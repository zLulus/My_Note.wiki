x:Key用在xaml Resources，ResourceDictionary需要key来访问   
x:Name用在ResourceDictionary以外任何地方，可以使用x:Name在code-behind访问对象   

x：Key唯一地标识作为资源创建和引用且存在于 ResourceDictionary 中的元素。   
x:Name 唯一标识对象元素，以便于从代码隐藏或通用代码中访问实例化的元素。    

x:key和x:name的区别，前者是为xaml中定义的资源文件提供唯一的标识，后者是为xaml中定义的控件元素提供唯一标识。   