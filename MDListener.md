MDListener是一个高扩展性的、易用的监听者模式的实现


## 使用方法示例 (全部代码参见Demo中的单元测试用例TMDListener)

### Demo代码中的角色

TMDListener: 测试用例（观察者）

TListenerNetworkingModule: 登录模块（被观察者）

### 步骤


#### 1. 登录模块定义消息协议：

```objective-c
@protocol TMDListenerLoginNotification <NSObject>

- (void)didLogin;

@end
```

登录模块定义协议，观察者遵守协议。这样登录模块就可以通过MDListener来触发观察者的协议方法了。


#### 2. 登录模块提供listeners属性

```objective-c
@property (nonatomic, strong) MDListener <id <TMDListenerLoginNotification>> *listeners;
```

其中，listeners的类型为一个泛型，它只接受其泛型类型的实例作为观察者。在Demo中，也就是实现了TMDListenerLoginNotification协议的实例对象。这在后续步骤中也会提及。


#### 3. 登录模块在适当的时机触发消息发送

在Demo中即为+ (void)login方法

```objective-c
+ (void)login {
    //do login
    [[self sharedInstance].listeners performAction:^(id<TMDListenerLoginNotification>  _Nonnull listener) {
        [listener didLogin];
    }];
}
```


#### 4. 监听者申明自己遵守TMDListenerLoginNotification协议
```objective-c
@interface TMDListener : XCTestCase <TMDListenerLoginNotification>
```


#### 5. 监听者在适当的时机，将自己加入到listeners中

```objective-c
- (void)setUp {
    [[TListenerNetworkingModule sharedInstance].listeners addListener:self];
    [super setUp];
}
```
这里注意，由于登录模块在声明listeners属性的时候，通过泛型定义了其只接受遵循TMDListenerLoginNotification协议的id类型，因此如果步骤4中没有声明自己实现该协议，这里的addListener方法会报warning


#### 6. 监听者实现协议接受消息

```objective-c
- (void)didLogin {
    NSLog(@"didLogin");
    self.hasLogin = YES;
}
```