<br>
>个人博客原文地址:http://zyden.vicp.cc/swift-doublequestionmark/  
转载请注明出处，谢谢  

<br>
对于Swift项目中对Optional Value的安全有效处理在我的上一篇文章中已经详细谈论：地址 http://zyden.vicp.cc/swift-optional-value/    

Swift中有个双问号操作符(??)，可以用来快速对nil进行条件判断，今天来补充下双问号的用法，对于不期望某个optional值为nil时func返回nil 或者 因为其值为nil而停止了后续业务的情况下，我们可以用"??"在optionalValue为nil时做赋值保险操作（“??”操作后返回值为非optional）  

==用法：==
`newValue = optionalValue ?? value`  
若optionalValue非nil时，newValue的值为optionalValue的值，若optionalValue为nil时，newValue的值为value的值

==例子：==self.objectForKey(key)为nil时，object的值为0
```
func validIntValueForKey(key: String) -> Int {
      let object = self.objectForKey(key) ?? Int(0)
      //do something
}
```
==例子：==赋default值
```
versionNameLabel.text = NSBundle.mainBundle().objectForInfoDictionaryKey(kCFBundleVersionKey as String) as? String ?? "版本号读取失败"
```

==例子：==若为nil 赋值为String数组
```
let businessNameList = user.businessList?.flatMap{ $0.businessName } ?? ["无场馆"]
```
<br>
------如果我们按着command键进入双问号的定义会看见什么:
```
@warn_unused_result
public func ??<T>(optional: T?, @autoclosure defaultValue: () throws -> T?) rethrows -> T?

@warn_unused_result
public func ??<T>(optional: T?, @autoclosure defaultValue: () throws -> T) rethrows -> T
```
可以看出我们在??后面输入的值都会被自动封装成一个闭包"() -> T?"，当然，我们也可以传入一个闭包作为参数

