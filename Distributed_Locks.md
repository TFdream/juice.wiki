## 什么是分布式锁？
分布式锁，是用来控制分布式系统中互斥访问共享资源的一种手段，从而避免并行导致的结果不可控。基本的实现原理和单进程锁是一致的，通过一个共享标识来确定唯一性，对共享标识进行修改时能够保证原子性和和对锁服务调用方的可见性。由于分布式环境需要考虑各种异常因素，为实现一个靠谱的分布式锁服务引入了一定的复杂度。

分布式锁服务一般需要能够保证：
* 同一时刻只能有一个线程持有锁；
* 锁能够可重入；
* 不会发生死锁；
* 具备阻塞锁特性，且能够及时从阻塞状态被唤醒（可选）；
* 锁服务保证高性能和高可用；

当前使用较多的分布式锁方案主要基于redis、zookeeper 提供的功能特性加以封装来实现的，至于这两种锁方案的优缺点这里不赘述了，可以参考InfoQ上这篇文章[如何实现靠谱的分布式锁？](https://www.infoq.cn/article/how-to-implement-distributed-lock)


## 相关资料
* [Distributed locks with Redis](https://redis.io/topics/distlock)
* [掘金 - 再有人问你分布式锁，这篇文章扔给他](https://juejin.cn/post/6844903688088059912)
* [知乎 - 分布式锁看这篇就够了](https://zhuanlan.zhihu.com/p/42056183)
* [小米信息部技术团队- 分布式锁的实现之 redis 篇](https://xiaomi-info.github.io/2019/12/17/redis-distributed-lock/)


