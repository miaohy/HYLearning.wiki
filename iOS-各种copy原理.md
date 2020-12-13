1、属性中的copy （属性中执行copy后可以防止外面可变类型变量变化对内部属性的改动）   
```
@interface Man :NSObject{
   @public NSString *provar;
}
@property (nonatomic, copy) NSString *name;
@property (nonatomic, copy) NSMutableString *hobby; //会对原对象执行copy操作，并且hobby不能再改变
@end

@interface Person :NSObject
@property (nonatomic, strong) NSString *name;
@end

//创建可变类型的字符串
NSMutableString *str = [NSMutableString stringWithString:@"sdss"];
Person *pp = [[Person alloc] init];
[pp testcount];
pp.name = str;
    
Man *bb = [[Man alloc] init];
bb->provar = str; // 不会生成setter方法，所以只是单纯的赋值，不操作引用计数，只是将指针指向了原来的内存
bb.name = str; //将可变类型字符串赋值给bb的name，这时候会执行属性setter方法时会执行copy
bb.hobby = str;
[bb.hobby appendString:@"g"]; //会报Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: 'Attempt to mutate immutable object with appendString:
[str appendString:@"dsddf"];
```
运行后bb.name 输出sdss，而pp.name输出为sdssdsddf

终端执行  clang -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator14.2.sdk -Os -S -fobjc-arc -emit-llvm main.m -o main.ll 
查看main.ll 文件
```
//Person的setter方法执行str的是retain，将name的指针指向了str指向的内存
define internal void @"\01-[Person setName:]"(%0* nocapture %0, i8* nocapture readnone %1, %1* %2) #4 {
  %4 = bitcast %0* %0 to i8*
  %5 = getelementptr inbounds i8, i8* %4, i64 8
  %6 = bitcast i8* %5 to %1**
  %7 = bitcast %1* %2 to i8*
  %8 = tail call i8* @llvm.objc.retain(i8* %7) #5
  %9 = bitcast i8* %5 to i8**
  %10 = load i8*, i8** %9, align 8, !tbaa !11
  store %1* %2, %1** %6, align 8, !tbaa !11
  tail call void @llvm.objc.release(i8* %10) #5
  ret void
}

//Man的setter方法执行的是str的copy操作，将str中内容重新拷贝了一份，并将name指针指向了新生成的内存
define internal void @"\01-[Man setName:]"(%2* %0, i8* %1, %1* %2) #1 {
  %4 = bitcast %2* %0 to i8*
  %5 = bitcast %1* %2 to i8*
  tail call void @objc_setProperty_nonatomic_copy(i8* %4, i8* %1, i8* %5, i64 8) #7, !clang.arc.no_objc_arc_exceptions !10
  ret void
}
```
