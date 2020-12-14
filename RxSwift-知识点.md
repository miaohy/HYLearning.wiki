1、associatedtype
  关联类型为协议中的某个类型提供了一个占位名（或者说别名），其代表的实际类型在协议被采纳时才会被指定    
```
//模型  
struct Model {  
    let age: Int  
}  
  
//协议，使用关联类型  
protocol TableViewCell {  
    associatedtype T  
    func updateCell(_ data: T)  
}  
  
//遵守TableViewCell  
class MyTableViewCell: UITableViewCell, TableViewCell {  
    typealias T = Model  
    func updateCell(_ data: Model) {  
        // do something ...  
    }  
}  
```

2、objc dynamic 赋予runtime运行时机制
```
 @objc dynamic var name:String = "hy"
```
3、static var 在第一次访问的时候懒加载的，不需要写 lazy 关键字也能保证是懒加载。而且能保证即使是多线程访问，都会只初始化一次（所以可以用来做单例），非 static 的 lazy var 是不能保证多线程访问下只初始化一次的   
4、final 不允许类及方法再被重载。     
5、@escaping 逃逸闭包？尾随闭包.  
7、unowned weak.  
8、private 类中能访问 fileprivate 文件内可以访问.   
9、defer return返回前执行.  
10、discardableResult 忽视结果.  
11、inline(__always) 内联函数.  
12、mutating 可以修改结构体成员值.  
13、combine 啥意思.  
14、internal 在模块内可以访问.  


