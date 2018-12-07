# 简介

MDAspects是一系列面向切面的方法。他是NSObject的分类。可以在类实例方法的执行前、执行后添加一些逻辑。只需要引用头文件NSObject+Aspects.h即可。

MDAspects基于Aspects:

https://github.com/steipete/Aspects

***PS: dealloc方法只能在其执行前添加逻辑***

# api介绍

### 插入前置逻辑

该方法会返回此逻辑的id，删除该逻辑时会用到

```objective-c
- (NSString *)aspect_insertBeforeSelector:(SEL)sel block:(void (^)(id<NSObjectAspectInfo> info))block;
```
### 插入后置逻辑

该方法会返回此逻辑的id，删除该逻辑时会用到

```objective-c
- (NSString *)aspect_insertAfterSelector:(SEL)sel block:(void (^)(id<NSObjectAspectInfo> info))block;
```

### 删除逻辑

blockId为上述两个方法返回的Id

```objective-c
- (void)aspect_removeBlock:(NSString *)blockId;
```

### 关于NSObjectAspectInfo

该协议有两个方法：

```objective-c
- (id)instance;
- (NSArray *)arguments;
```

分别可以获得此方法的instance和参数列表。