MDProtocolImplementation是通过runtime实现对协议方法的默认实现

代码示例请参考Demo中测试用例：
```
MDToolsDemoTests/MDProtocolImplementation/TMDProtocolImplementation.m
MDToolsDemoTests/MDProtocolImplementation/TMDProtocolImplementation_protocol.h
MDToolsDemoTests/MDProtocolImplementation/TMDProtocolImplementation_protocol.m
```

### 使用说明

#### 1. 创建一个协议：

```objective-c
//  TMDProtocolImplementation_protocol.h
@protocol TMDProtocolImplementation_protocol <NSObject>
 @optional
- (NSString *)testMethod;

@end

```



#### 2. 实现文件中引入ProtocolImplementation.h

```objective-c
//  TMDProtocolImplementation_protocol.m
@implementationProtocol(TMDProtocolImplementation_protocol)

- (NSString *)testMethod {
    return [self.class description];
}

@end

```

使用```@implementationProtocol(TMDProtocolImplementation_protocol)```代替```@implementation TMDProtocolImplementation_protocol```。
实现协议中的方法，如果其他遵守TMDProtocolImplementation_protocol协议的类为实现该协议方法，会默认执行此处的实现。

#### 3. 在遵守TMDProtocolImplementation_protocol协议的实现文件中使用```__ImplementationProtocol__```，实现协议方法的默认实现。

```objective-c
//  TMDProtocolImplementation.m

@implementation TMDProtocolImplementation
__ImplementationProtocol__

//...
- (void)testProtocolImplementation {
    NSLog(@"%@", [self testMethod]);
}
//...

```



