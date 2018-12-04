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

创建的MVVMViewModel协议中有一个协议方法

#### 2. 实现文件中引入ProtocolImplementation.h

```objective-c
@implementationProtocol(MVVMViewModel)

- (void)viewModelDidLoad {
    // Default implementation
}
```

使用```@implementationProtocol(MVVMViewModel)```代替```@implementation MVVMViewModel```。
实现协议中的方法，如果其他遵守MVVMViewModel协议的类为实现该协议方法，会默认执行此处的实现。

#### 3. 在遵守MVVMViewModel协议的实现文件中使用```__ImplementationProtocol__```，实现协议方法的默认实现。

```objective-c
@interface MDMVVMViewDemoModel : NSObject <MVVMViewModel>

@end

@implementation MDMVVMViewDemoModel

__ImplementationProtocol__

@end
```



