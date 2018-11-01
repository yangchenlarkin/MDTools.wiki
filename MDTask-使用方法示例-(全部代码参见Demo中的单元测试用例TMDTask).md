MDTask 是一款任务管理工具。可以对任务进行并发、顺序执行。并且任意一个任务（组）也可以作为一个任务，与其他任务（组）重新组成并发、顺序任务组，从而达到分离代码的目的。

# 1 MDTask

## 1.1 API介绍
```objective-c
+ (MDTask *)task:(MDTaskBlock)taskBlock;
+ (MDTask *)task:(MDTaskBlock)taskBlock cancelBlock:(MDTaskCancelBlock)cancel;
+ (MDTask *)task:(MDTaskBlock)taskBlock cancelBlock:(MDTaskCancelBlock)cancel taskFailBlock:(MDTaskFailBlock)fail;
```

#### taskBlock：
```objective-c
/*
任务执行体，在这个block中写具体的任务代码，如网络接口调用、图像处理、播放背景音乐等任务。
在这个block中，需要在任务结束时手动调用finishBlock，并且传入task和结束原因（成功或者失败，为BOOL值）。
*/
typedef void (^MDTaskBlock)(MDTask *task, MDTaskFinish finish);
```
#### failBlock
```objective-c
/*
当任务执行体中，用户调用finish(task, NO)时，会导致当前任务失败，此时会回调failBlock；
此回调会传入当前task、已重试次数、和重试方法retry；
调用retry(YES)会重试此任务，调用retry(NO)终止任务，此时任务才会真正失败。
*/
typedef void (^MDTaskFailBlock)(MDTask *task, NSUInteger tryCount, void (^retry)(BOOL retry));
```
#### cancelBlock
```objective-c
/*
此任务并没有失败，但是被其他原因所取消时，会回调cancelBlock，在这个block中写终止任务的代码，如取消网络接口调用、终止图像处理、结束背景音乐播放等
*/
typedef void (^MDTaskCancelBlock)(MDTask *task);
```
#### finishBlock
```objective-c
/*
finish block 是任务结束时的回调方法，也是任务执行体中需要用户手动调用的方法。
task为当前任务，succeed为任务结束原因（成功或者失败）
*/
typedef void (^MDTaskFinish)(__kindof MDTask *task, BOOL succeed);
```


## 1.2 Demo相关
#### 创建任务
```objective-c
- (void)setUp {
    [super setUp];
    self.task1 = [MDTask task:^(MDTask *task, MDTaskFinish finish) {
        dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(1 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
            NSLog(@"t1 finish");
            finish(task, YES);
        });
    }];
//...
}
```
#### 执行任务
```objective-c
- (void)testTask {
    XCTestExpectation *expectation = [self expectationWithDescription:@""];
    
    [self.task1 runWithFinish:^(__kindof MDTask *task, BOOL succeed) {
        [expectation fulfill];
    }];
    
    [self waitForExpectationsWithTimeout:3 handler:nil];
}
```