<br>
>个人博客原文：http://zyden.vicp.cc/swift-mutating/  
转载请注明出处，谢谢  

<br>
**mutating** 可变化，可改变

mutating可使用到的地方:
**1.**结构体，枚举类型中的方法声明为mutating  
**2.**extension中的方法声明为mutating  
**3.**protocol方法声明为mutating


**1.**修改struct，enum的属性变量：周知swift中结构体(structure)和枚举(enumeration)中是可以包含类方法和实例方法，可是官方不建议在实例方法中修改其属性变量(immutable)，在func前加入mutating关键字后，使其属性变量可修改(mutable)  
**2.**在extension中同理  
**3.**可能会被struct或enum实现的protocol方法，需要声明为mutating使实现时可修改其自己的属性变量，同时因为mutating对于class来说是完全透明的，不必担心使用class实现该protocol方法会带来影响



==例子：==为String添加一个extention  实现appendString(string: String)
```
import UIKit

extension String {

    mutating func appendString(string: String) {
        self = self.stringByAppendingString(string)
    }
}
```
==例子：==为Array添加一个extention  实现removeObject(object :Generator.Element)
```
import Foundation

extension Array where Element : Equatable {
    // Remove first collection element that is equal to the given `object`:
    mutating func removeObject(object : Generator.Element) {
        if let index = self.indexOf(object) {
            self.removeAtIndex(index)
        }
    }
}
```

==例子：==struct实现protocol方法
```
protocol MyProtocol
{
    mutating func MyProtocolDidChange(index: Int)
}

struct MyStruct: MyProtocol {
    let index = 4
    mutating func MyProtocolDidChange(index: Int) {
        index = index
    }
}
```
