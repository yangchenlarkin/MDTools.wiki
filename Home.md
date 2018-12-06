MDTools是一个工具集合，目前开源了任务管理模块MDTask，一个轻量级的观察者模块MDListener，和一个可以实现“协议默认实现”的模块MDProtocolImplementation。

## MDTask

MDTask是一组工具，可以对任务进行并发、顺序执行，并且并发任务组、顺序任务组也可以作为一个任务，与其他任务（组）重新组成并发、顺序任务组。

[MDTask文档](https://github.com/yangchenlarkin/MDTools/wiki/MDTask)

## MDListener

MDListener是一个轻量级的观察者管理模块，MDListener在消息通知机制上采取的策略是，被观察者通过协议定义观察者接受消息的方法，观察者实现方法来接受消息。

[MDListener文档](https://github.com/yangchenlarkin/MDTools/wiki/MDListener)

## MDProtocolImplementation

MDProtocolImplementation能实现对协议的默认实现，遵循这类协议的类，可以不用实现这些协议的方法，而直接调用这些方法。如果这些类实现了协议中的某些方法，调用这些方法时将会执行类自己的实现，而非默认实现。

[MDProtocolImplementation文档](https://github.com/yangchenlarkin/MDTools/wiki/MDProtocolImplementation)


**项目作者：[xup48](https://github.com/xup48) 、 [剑川道长](https://github.com/yangchenlarkin)**