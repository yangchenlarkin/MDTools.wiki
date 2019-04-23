### - (UIViewController *)generateRootViewController;

1.此方法用来生成模块的第一个界面。此方法一般来说，是需要每个业务模块自行实现的方法，如果不实现，将会生成一个空的UIViewController实例。

2.此方法会在首次调用ModuleManager.rootViewController时调用，只会调用一次该方法。

3.请重写此方法，而不是调用此方法。如果想得到第一个界面，可以调用ModuleManager.rootViewController

---
### - (void)didLoadNavigationController;

1.此方法在绑定navigationController后会立即被调用

2.在此方法中对NavigationController进行定制

3.注意，其他Module也可能会对Navigation进行定制，你需要处理好他们之间的关系

---
### @property (nonatomic, readonly) UINavigationController *navigationController;

此方法用来获取ModuleManager所依赖的NavigationController

**PS:**

1.如果已经设置过此属性，或者通过- (instancetype)initWithNavigationController:(UINavigationController *)navigationController
方法初始化ModuleManager，请勿再讲此属性设置为其他NavigationController。否则会报错。

2.如果重复设置该属性为同一个NavigationController实例，将不会报错，但是什么也不会发生，因此大部分情况您只需要设置一次就足够了

---
### - (instancetype)initWithNavigationController:(UINavigationController *)navigationController;
初始化方法，传入的navigationController将会绑定到该ModuleManager上，用此方法初始化ModuleManager后，请勿重复设置navigationController。

---
### @property (nonatomic, strong, readonly) UIViewController *rootViewController;
获取ModuleManager所管理的界面栈中的第一个ViewController。如果此时栈中没有界面，将会调用 **generateRootViewController** 方法，并将其加入到栈中。

---
### @property (nonatomic, strong, readonly) UIViewController *tailViewController;
获取ModuleManager所管理的界面栈中的最后一个ViewController。如果此时栈中没有界面，将会调用 **generateRootViewController** 方法，并将其加入到栈中。

---
### @property (nonatomic, strong, readonly) NSArray <UIViewController *> *viewControllers;
获取该ModuleManager所管理的界面栈，如果界面栈为空，此数组也为空。

---
### - (NSArray<UIViewController *> *)popAllViewControllersAnimated:(BOOL)animated;
pop掉当前ModuleManager所管理的界面栈中的所有界面，但是一下情况会有例外：

1.当NavigationController界面栈中的最后一个界面，不是ModuleManager.lastViewController时，此方法不会有任何执行。

2.如果没有设置NavigationController，此方法不会有任何执行。

此方法返回被Pop掉的界面数组

---
### - (void)pushViewController:(UIViewController *)viewController animated:(BOOL)animated;

推入一个界面，但是一下情况会有例外：

1.当NavigationController界面栈中的最后一个界面，不是ModuleManager.lastViewController时，此方法不会有任何执行。

2.如果没有设置NavigationController，此方法不会有任何执行。

---
### - (void)popViewControllerAnimated:(BOOL)animated;

pop掉最后一个界面，但是一下情况会有例外：

1.当NavigationController界面栈中的最后一个界面，不是ModuleManager.lastViewController时，此方法不会有任何执行。

2.如果没有设置NavigationController，此方法不会有任何执行。

3.当界面栈中仅有一个界面时，也就是lastViewController==rootViewController时，此方法不会有任何执行。

---
### - (NSArray<UIViewController *> *)popToViewController:(UIViewController *)viewController animated:(BOOL)animated;
pop到此界面（如同UINavigationController的同名方法），但是一下情况会有例外：

1.当NavigationController界面栈中的最后一个界面，不是ModuleManager.lastViewController时，此方法不会有任何执行。

2.如果没有设置NavigationController，此方法不会有任何执行。

3.当此界面不在此ModuleManager管理栈中时，此方法不会有任何执行。

此方法返回被Pop掉的界面数组

---
### - (NSArray<UIViewController *> *)popToRootViewControllerAnimated:(BOOL)animated;

即执行：

```objective-c
return [self popToViewController:self.rootViewController animated:animated];
```

此方法返回被Pop掉的界面数组

---
### - (BOOL)removeViewController:(UIViewController *)viewController;

移除某个viewController

1.这个viewController的ModuleManager不是当前ModuleManager，将会返回NO

2.如果这个viewController的ModuleManager是当前ModuleManager，但是由于一些原因，此viewController并不在当前NavigationController的界面栈中时，将会返回YES。

3.如果不是以上情况，将会查找当前ModuleManager的界面栈，如果有此ViewController，则移除之并返回YES，如果没有，返回NO

**PS:**
此方法最终会调用[UINavigationController setViewControllers:]方法来实现。

---
### - (void)removeViewControllers:(NSArray <UIViewController *> *)viewControllers;


此方法会移除所有viewControllers中的界面


**PS:**
此方法最终会调用[UINavigationController setViewControllers:]方法来实现。


---
### - (void)preprocessWithFinish:(void (NS_NOESCAPE ^)(id error))finish;

预处理方法。

在传统的MVC框架中，当我们从模块A的某个界面a1，跳转到模块B的时候，有时候需要根据业务B的数据情况，跳转不同的界面，作为模块B的初识界面。这时候不可避免的要在界面a1去获取这些业务B的数据。而ModuleManager解决了这个问题。步骤如下：

1.而ModuleManager提供了预处理方法如下，模块B重写此方法，获取数据，记录在模块B的属性中，最后回调finish()。


```objective-c
- (void)preprocessWithFinish:(void (NS_NOESCAPE ^)(id error))finish;
```


2.当a1在需要push模块B之前，首先调用此方法，在finish回调中，去push模块B。此时框架会自动调用模块B的 ***generateRootViewController*** 方法生成第一个界面。


3.在模块B重写 ***generateRootViewController*** 方法时，根据之前记录的数据，生成不同的界面。

---
### - (void)pushSubModuleManager:(id <MDModuleManager>)moduleManager animated:(BOOL)animated;

推入一个子模块。

**PS:**

1.当子模块push、pop界面时，其所有父模块，以及所有祖辈模块，都会在其自身的界面栈的最后，增加、减少此界面。因此，当此子模块可以popAll的时候，父模块一定可以popAll。

2.父模块popAll后，子模块也将不复存在

3.子模块popAll后，其所有父模块，以及所有祖辈模块，都会在其自身的界面栈的最后，减少被pop的界面。

---
### @property (nonatomic, strong) id <MDModuleManager> superModuleManager;

获取当前模块的父模块。请勿设置此属性。
