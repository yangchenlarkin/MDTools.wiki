MDListener是一个高扩展性的、易用的监听者模式的实现

## 使用方法示例 (全部代码参见Demo中的单元测试用例TMDListener)

### Demo代码中的角色

TMDListener: 测试用例（监听者）

TListenerLoginModule: 登录模块（被监听者）

### 步骤


#### 1. 创建一个协议：

```objective-c
@protocol MVVMViewModel <NSObject>

- (void)viewModelDidLoad;

@end
```

#### 2. 实现文件中引入ProtocolImplementation.h

```objective-c
@implementationProtocol(MVVMViewModel)

- (void)viewModelDidLoad {

}
```

其中，listeners的类型为一个泛型，它只接受其指定类型的实例作为监听者。在Demo中，也就是实现了TMDListenerLoginNotification协议的实例对象。这在后续步骤中也会提及。


#### 3. 在遵守MVVMViewModel协议的实现文件中

```objective-c
@implementation MDMVVMViewDemoModel

__ImplementationProtocol__

@end
```
