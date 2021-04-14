# Java并发基础

# 线程之间的协作方法join，wait() notify() notifyAll, sleep() ，await() signal() signalAll

##  (1)join()

在线程中调用另一个线程的 join() 方法，会将当前线程挂起，而不是忙等待， 直到目标线程结束。

## (2)wait() notify() notifyAll()

调用 wait() 使得线程等待某个条件满足，线程在等待时会被挂起，当其他线程的运行使得这 个条件满足时，其它线程会调用 notify() 或者 notifyAll() 来唤醒挂起的线程。它们都属 于 Object 的一部分，而不属于 Thread。只能用在同步方法或者同步控制块中使用，否则会 在运行时抛出 IllegalMonitorStateException。使用 wait() 挂起期间，线程会释放锁。这是因为， 如果没有释放锁，那么其它线程就无法进入对象的同步方法或者同步控制块中，那么就无法 执行 notify() 或者 notifyAll() 来唤醒挂起的线程，造成死锁。

### wait()和sleep()的区别

wait()是Object的方法，对象调用wait，需要通过notify、notifyAll唤醒。如果拥有对象锁，线程会释放掉它说持有的所有同步资源。在等待过程，有可能被其他对象调用interrupt()。会释放锁。

sleep()是Thread的静态方法;使线程进入睡眠状态。等待一段时间就进入可运行状态，不会释放所持有的对象锁，在 sleep 的过程中，有可能被其他对象调用它的 interrupt()， 产生 InterruptedException 异常，如果不捕获该异常，线程就会异常终止，进入 TERMINATED 状态，如果你的程序捕获了这个异常，那么程序就会继续执行 catch 语句 块(可能还有 finally 语句块)以及以后的代码。

## (3)await() signal() signalAll()

java.util.concurrent 类库中提供了 Condition 类来实现线程之间的协调，可以在 Condition 上调 用 await() 方法使线程等待，其它线程调用 signal() 或 signalAll() 方法唤醒等待的线程。 相比于 wait() 这种等待方式，await() 可以指定等待的条件，因此更加灵活。 10、Threadlocal 原理(解决多线程并发问题)

ThreadLocal 为解决多线程程序的并发问题提供了一种新的思路。使用这个工具类可以很简 洁地编写出优美的多线程程序。当使用 ThreadLocal 维护变量时，ThreadLocal 为每个使用 该 变量的线程提供独立的变量副本，所以每一个线程都可以独立地改变自己的副本，而不 会影 响其它线程所对应的副本。 每个线程中都保有一个 ThreadLocalMap 的成员变量， ThreadLocalMap 内部采 用 WeakReference 数组保存，数组的 key 即为 ThreadLocal 内部的 Hash 值。

#### (1)set 方法

首先获取当前线程，然后再获取当前线程对应的 ThreadLocalMap 类型的对象 map。如果 map 存在就直接设置值，key 是当前的 ThreadLocal 对象，value 是传入的参数。

如果 map 不存在就通过 createMap 方法为当前线程创建一个 ThreadLocalMap 对象再设置值。

#### (2)get 方法

首先获取当前线程，然后再获取当前线程对应的 ThreadLocalMap 类型的对象 map。如果 map 存在就以当前 ThreadLocal 对象作为 key 获取 Entry 类型的对象 e，如果 e 存在就 返回它的 value 属性。

如果 e 不存在或者 map 不存在，就调用 setInitialValue 方法先为当前线程创建一个 ThreadLocalMap 对象然后返回默认的初始值 null。

#### (3)remove 方法

首先通过当前线程获取其对应的 ThreadLocalMap 类型的对象 m，如果 m 不为空，就解除 ThreadLocal 这个 key 及其对应的 value 值的联系。

存在的问题

线程复用会产生脏数据，由于线程池会重用 Thread 对象，因此与 Thread 绑定的 ThreadLocal 也会被重用。如果没有调用 remove 清理与线程相关的 ThreadLocal 信息，那 么假如下一个线程没有调用 set 设置初始值就可能 get 到重用的线程信息。

ThreadLocal 还存在内存泄漏的问题，由于 ThreadLocal 是弱引用，但 Entry 的 value 是强 引用，因此当 ThreadLocal 被垃圾回收后，value 依旧不会被释放。因此需要及时调用 remove 方法进行清理操作。

# 创建线程有几种方式

#### runnable

```java
public class MyRunnable implements Runnable {
	@Override
	public void run() {
		System.out.println("执行子线程..."); 
    }
}
public class Test {
	public static void main(String[] args) {
	Runnable runnable = new MyRunnable(); 
    Thread thread = new Thread(runnable); 
    thread.start(); 		
    System.out.println("主线程运行结束!");
	} 
}
```

#### callable

```java
public class MyCallable implements Callable {
  int i = 0;
  @Override
    public Object call() throws Exception {
    System.out.println(Thread.currentThread().getName()+"
return i++; 
//call 方法可以有返回值 
	}
}
```

#### thread

```java
public class Test {
public static void main(String[] args) { 
  Callable callable = new MyCallable(); 
  for (int i = 0; i < 10; i++) {
    FutureTask task = new FutureTask(callable); 
    new Thread(task,"子线程"+ i).start();
    try {
      //获取子线程的返回值
      i 的值:"+ i);
      System.out.println("子线程返回值:"+task.get() + "\n"); 
    } catch (Exception e) {
    e.printStackTrace(); }
    } 
  }
}
```



#### 区别:

- 实现Runnable和Callable接口的类只能当做一个可以在线程中运行的任务，不是真正意义上的线程，因此最后还需要通过Thread 来调用。可以理解为任务是通过线程驱动从而执行的。
- java只能继承一个类，如果继承了thread类就不能继承其他类，并且继承整个thread类开销过大，如果类只需要可执行就行的话，用接口比较好。



# synchronized(JVM)和 lock(JDK)区别

synchronized 实现同步的基础:Java 中每个对象都可以作为锁。当线程试图访问同步代码时， 必须先获得对象锁，退出或抛出异常时必须释放锁。Synchronzied 实现同步的表现形式分为: 代码块同步和方法同步(隐式获取释放锁)。JDK 6 对 synchronized 做了很多优化，引入了 自适应自旋、锁消除、锁粗化、偏向锁和轻量级锁等提高锁的效率，锁一共有 4 个状态， 级别从低到高依次是:无锁、偏向锁、轻量级锁和重量级锁，状态会随竞争情况升级。锁可 以升级但不能降级，这种只能升级不能降级的锁策略是为了提高锁获得和释放的效率。

 ReentrantLock:一个可重入的互斥锁，它具有与使用 synchronized 方法和语句所访问的隐式 监视器锁相同的一些基本行为和语义，但功能更强大。

Lock:它提供了与 synchronized 关键字类似的同步功能，只是在使用时需要显式地获取和 释放锁，缺点就是缺少像 synchronized 那样隐式获取释放锁的便捷性，但是却拥有了锁获 取与释放的可操作性，可中断的获取锁以及超时获取锁等多种 synchronized 关键字所不具 备的同步特性

#### 区别:

ReentrantLock 加了一些高级功能，但是操作不当容易造成死锁。

1)Lock 是一个接口，而 synchronized 是 Java 中的关键字;

2)synchronized 在发生异常时，会自动释放线程占有的锁，因此不会导致死锁现象发生; 而 Lock 在发生异常时，如果没有主动通过 unLock()去释放锁，则很可能造成死锁现象，因 此使用 Lock 时需要在 finally 块中释放锁;

3)Lock 可以让等待锁的线程响应中断【lockInterruptibly()】，而 synchronized 却不行，使用 synchronized 时，等待的线程会一直等待下去，不能够响应中断;

4)通过 Lock 可以知道有没有成功获取锁，而 synchronized 却无法办到。

5)Lock 可以提高多个线程进行读操作的效率。

6)一个 ReentrantLock 对象可以同时绑定多个 Condition 对象，而在 synchronized 中，锁对 象的 wait()和 notify()或 notifyAll()方法可以实现一个隐含的条件，如果要和多余一个条件关 联的时候，就不得不额外地添加一个锁，而 ReentrantLock 则无须这么做，只需要多次调用 new Condition()方法即可。

7)在竞争资源非常激烈时候，使用 ReentrantLock 性能更好。但是 JDK1.6 以后，synchronized 加入了很多优化措施，比如自适应自旋、锁消除、锁粗化、轻量级锁和偏向锁，所以现在提 倡在 synchronized 能实现需求情况下，优先考虑使用 synchronized 来进行同步。

#### 自适应自旋、锁消除、锁粗化、偏向锁和轻量级锁

##### (1)自适应自旋

JDK6 对自旋锁进行了优化，自旋时间不再固定，而是由前一次的自旋时间及锁拥有者的状 态决定。 如果在同一个锁上，自旋刚刚成功获得过锁且持有锁的线程正在运行，虚拟机会认为这次自 旋也很可能成功，进而允许自旋持续更久。如果自旋很少成功，以后获取锁时将可能直接省 略掉自旋，避免浪费处理器资源。 有了自适应自旋，随着程序运行时间的增长，虚拟机对程序锁的状况预测就会越来越精准。 (2)锁消除

锁消除指即时编译器对检测到不可能存在共享数据竞争的锁进行消除。 主要判定依据来源于逃逸分析，如果判断一段代码中堆上的所有数据都只被一个线程访问， 就可以当作栈上的数据对待，认为它们是线程私有的而无须同步。

##### (3)锁粗化

原则需要将同步块的作用范围限制得尽量小，只在共享数据的实际作用域中进行同步，这是 为了使等待锁的线程尽快拿到锁。 但如果一系列的连续操作都对同一个对象反复加锁和解锁，甚至加锁操作是出现在循环体之 外的，即使没有线程竞争也会导致不必要的性能消耗。因此如果虚拟机探测到有一串零碎的 操作都对同一个对象加锁，将会把同步的范围扩展到整个操作序列的外部。

##### (4)偏向锁 

偏向锁是为了在没有竞争的情况下减少锁开销，锁会偏向于第一个获得它的线程，如果在执 行过程中锁一直没有被其他线程获取，则持有偏向锁的线程将不需要进行同步。 当锁对象第一次被线程获取时，虚拟机会将对象头中的偏向模式设为 1，同时使用 CAS 把 获取到锁的线程 ID 记录在对象的 Mark Word 中。如果 CAS 成功，持有偏向锁的线程以后 每次进入锁相关的同步块都不再进行任何同步操作。 一旦有其他线程尝试获取锁，偏向模式立即结束，根据锁对象是否处于锁定状态决定是否撤 销偏向，后续同步按照轻量级锁那样执行。

##### (5)轻量级锁 

轻量级锁是为了在没有竞争的前提下减少重量级锁使用操作系统互斥量产生的性能消耗。 在代码即将进入同步块时，如果同步对象没有被锁定，虚拟机将在当前线程的栈帧中建立一 个锁记录空间，存储锁对象目前 Mark Word 的拷贝。然后虚拟机使用 CAS 尝试把对象的 Mark Word 更新为指向锁记录的指针，如果更新成功即代表该线程拥有了锁，锁标志位将 转变为 00，表示处于轻量级锁定状态。 如果更新失败就意味着至少存在一条线程与当前线程竞争。虚拟机检查对象的 Mark Word 是否指向当前线程的栈帧，如果是则说明当前线程已经拥有了锁，直接进入同步块继续执行， 否则说明锁对象已经被其他线程抢占。如果出现两条以上线程争用同一个锁，轻量级锁就不 再有效，将膨胀为重量级锁，锁标志状态变为 10，此时 Mark Word 存储的就是指向重量级 锁的指针，后面等待锁的线程也必须阻塞。

解锁同样通过 CAS 进行，如果对象 Mark Word 仍然指向线程的锁记录，就用 CAS 把对象 当前的 Mark Word 和线程复制的 Mark Word 替换回来。假如替换成功同步过程就顺利完 成了，如果失败则说明有其他线程尝试过获取该锁，就要在释放锁的同时唤醒被挂起的线程。

#####  (6)偏向锁、轻量级锁和重量级锁的区别 

偏向锁的优点是加解锁不需要额外消耗，和执行非同步方法比仅存在纳秒级差距，缺点是如 果存在锁竞争会带来额外锁撤销的消耗，适用只有一个线程访问同步代码块的场景。 轻量级锁的优点是竞争线程不阻塞，程序响应速度快，缺点是如果线程始终得不到锁会自旋 消耗 CPU，适用追求响应时间、同步代码块执行快的场景。 重量级锁的优点是线程竞争不使用自旋不消耗 CPU，缺点是线程会阻塞，响应时间慢，适应 追求吞吐量、同步代码块执行慢的场景。

#### 乐观锁悲观锁

##### 悲观锁:

假定会发生并发冲突，屏蔽一切可能违反数据完整性的操作。加锁的时间可能会很长，也就是说悲观锁的并发访问性不好。由于在进程挂起和恢复执行过程中存在着很大的开销。当一个线程正在等待锁时，它不能做任何事，所以悲观锁有很大的缺点。 

##### 乐观锁:

假设不会发生并发冲突，只在提交操作时检查是否违反数据完整性。乐观锁不能解决脏读的问题，可以通过添加时间戳和版本来来解决。



#### CAS【Compare and Swap】

解决原子操作，但是存在 ABA 问题、循环时间长开销大和只能保证一个共享变量的原子操 作等三个问题。

1. ABA问题:

因为 CAS 需要在操作值的时候检查下值有没有发生变化，如果没有 发生变化则更新，但是 如果一个值原来是 A，变成了 B，又变成了 A，那么使用 CAS 进行检查时会发现它的值没有 发生变化，但是实际上却变化了。ABA 问题的解决思路就是使用版本号。在变量前面追加上 版本号，每次变量更新的时候 把版本号加一，那么 A-B-A 就会变成 1A-2B-3A。从 Java1.5 开始 JDK 的 atomic 包里提供了一个类 AtomicStampedReference 来解决 ABA 问题。这个类的 compareAndSet 方法作用是首先检查当前引用是否等于预期引用，并且当前 CAS 原子操作标 志是否等于预期标志，如果全部相等，则以原子方式将该引用和该标志的值 设置为给定的 更新值。

2. 循环时间长开销大。

自旋 CAS 如果长时间不成功，会给 CPU 带来非常大的执行开销。

3. 只能保证一个共享变量的原子操作

当对一个共享变量执行操作时，我们可以使用循环 CAS 的方式来保证原子操作，但是对多 个共享变量操作时，循环 CAS 就无法保证操作的原子性，这个时候就可以用锁，或者有一 个取巧的办法，就是把多个共享变量合并成一个共享变量来操作。比如有两个共享变量 i= 2,j=a，合并一下 ij=2a，然后用 CAS 来操作 ij。从 Java1.5 开始 JDK 提供了 AtomicReference 类来保证引用对象之间的原子性，你可以把多个变量放在一个对象里来进行 CAS 操作。 

#### 自旋锁:

**是指当一个线程在获取锁的时候，如果锁已经被其它线程获取，那么 该线程将循环等待，然后不断的判断锁是否能够被成功获取，直到获取到锁才会退出循环。** 获取锁的线程一直处于活跃状态，但是并没有执行任何有效的任务，使用这种锁会造成 busy-waiting。自旋锁等待期间，线程的状态不会改变，线程一直是用户态并且是活动的(active)。 **自旋锁如果持有锁的时间太长，则会导致其它等待获取锁的线程耗尽 CPU。** **自旋锁本身无法保证公平性，同时也无法保证可重入性。** 同步对性能最大的影响是阻塞，挂起和恢复线程的操作都需要转入内核态完成。许多应用上 共享数据的锁定只会持续很短的时间，为了这段时间去挂起和恢复线程并不值得。如果机器 有多个处理器核心，我们可以让后面请求锁的线程稍等一会，但不放弃处理器的执行时间， 看看持有锁的线程是否很快会释放锁。为了让线程等待只需让线程执行一个忙循环，这项技 术就是自旋锁。

##### 存在的问题

- 如果某个线程持有锁的时间过长，就会导致其它等待获取锁的线程进入循环等待，消耗CPU。使用不当会造成 CPU 使用率极高。
- 上面Java实现的自旋锁不是公平的，即无法满足等待时间最长的线程优先获取锁。不公平的锁就会存在“线程饥饿”问题。 自旋锁的优点
- 自旋锁不会使线程状态发生切换，一直处于用户态，即线程一直都是active的;不会使 线程进入阻塞状态，减少了不必要的上下文切换，执行速度快。
- 非自旋锁在获取不到锁的时候会进入阻塞状态，从而进入内核态，当获取到锁的时候需 要从内核态恢复，需要线程上下文切换。 (线程被阻塞后便进入内核(Linux)调度状 态，这个会导致系统在用户态与内核态之间来回切换，严重影响锁的性能)

# 线程池

### 线程池的优势![截屏2021-03-29 下午1.37.49](/Users/fuerkang/Library/Application Support/typora-user-images/截屏2021-03-29 下午1.37.49.png)

- 降低系统资源消耗，通过重用已存在的线程，降低线程创建和销毁造成的消耗; 
- 提高系统响应速度，当有任务到达时，无需等待新线程的创建便能立即执行; 
- 方便线程并发数的管控，线程若是无限制的创建，不仅会额外消耗大量系统资源，更是 占用过多资源而阻塞系统或内存不足等状况，从而降低系统的稳定性。线程池能有效管控线 程，统一分配、调优，提供资源使用率; 
- 更强大的功能，线程池提供了定时、定期以及可控线程数等功能的线程池，使用方便简单

corePoolSize、maxinumPoolSize、keepAliveTime、timeUnit、workQueue、threadFactory、rejectedExecutionHandler

### newCachedThreadPool

执行run方法的效率大于start，并发量过高会导致cpu跑满

### newFixedThreadPool

并发量过高导致无限队列OOM

### newScheduledThreadPool

### newSingleThreadExecutor



### BlockingQueue

BlockingQueue是双缓冲队列。BlockingQueue内部使用两条队列，允许两个线程同时向队列一个存储，一个取出操作。在保证并发安全的同时，提高了队列的存取效率。

- ArrayBlockingQueue（int i）:规定大小的BlockingQueue，其构造必须指定大小。其所含的对象是FIFO顺序排序的。
- LinkedBlockingQueue（）或者（int i）:大小不固定的BlockingQueue，若其构造时指定大小，生成的BlockingQueue有大小限制，不指定大小，其大小有Integer.MAX_VALUE来决定。其所含的对象是FIFO顺序排序的。
- PriorityBlockingQueue（）或者（int i）:类似于LinkedBlockingQueue，但是其所含对象的排序不是FIFO，而是依据对象的自然顺序或者构造函数的Comparator决定。
- SynchronizedQueue（）:特殊的BlockingQueue，对其的操作必须是放和取交替完成。

#### SynchronousQueue

SynchronousQueue没有容量，是无缓冲等待队列，是一个不存储元素的阻塞队列，会直接将任务交给消费者，必须等队列中的添加元素被消费后才能继续添加新的元素。

SynchronousQueue这种队列，这种队列的特点是不缓存数据，而是缓存线程，线程分为生产者线程和消费者线程，一个生产者线程和一个消费者线程是互补的，当一个生产者线程遇到一个消费者线程的时候就会直接进行数据交换，所以这种队列的技术点比较高，理解起来难度较大。一个线程只能缓存一个数据，当一个线程插入数据之后就会被阻塞，直到另外一个线程消费了其中的数据。

#### LinkedBlockingQueue

LinkedBlockingQueue是一个无界缓存等待队列。当前执行的线程数量达到corePoolSize的数量时，剩余的元素会在阻塞队列里等待。（所以在使用此阻塞队列时maximumPoolSizes就相当于无效了），每个线程完全独立于其他线程。生产者和消费者使用独立的锁来控制数据的同步，即在高并发的情况下可以并行操作队列中的数据。

#### ArrayBlockingQueue

ArrayBlockingQueue是一个有界缓存等待队列，可以指定缓存队列的大小，当正在执行的线程数等于corePoolSize时，多余的元素缓存在ArrayBlockingQueue队列中等待有空闲的线程时继续执行，当ArrayBlockingQueue已满时，加入ArrayBlockingQueue失败，会开启新的线程去执行，当线程数已经达到最大的maximumPoolSizes时，再有新的元素尝试加入ArrayBlockingQueue时会报错。



# synchronize

### 实现原理

> Synchronized可以保证一个在多线程运行中，同一时刻只有一个方法或者代码块被执行，它还可以保证共享变量的可见性和原子性。

在Java中每个对象都可以作为锁，这是Synchronized实现同步的基础。具体表现为以下三种情形：

1. 普通同步方法，锁是当前实例对象；
2. 静态同步方法，锁是当前类的Class对象；
3. 同步方法块，锁是Synchronized括号中配置的对象。

当一个线程试图访问同步代码块的时候，它必须先获取到锁，当同步代码块执行完毕或抛出异常时，必须释放锁。那么它是怎么实现这一机制的呢？

```java
public class SyncDemo {

    public synchronized void play() {}

    public void learn() {
        synchronized(this) {

        }
    }
}
```

利用javap工具查看生成的class文件信息分析Synchronized，下面是部分信息

```java
public com.zzw.juc.sync.SyncDemo();
    descriptor: ()V
    flags: ACC_PUBLIC
    Code:
      stack=1, locals=1, args_size=1
         0: aload_0
         1: invokespecial #1                  // Method java/lang/Object."<init>":()V
         4: return
      LineNumberTable:
        line 8: 0
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0       5     0  this   Lcom/zzw/juc/sync/SyncDemo;

  public synchronized void play();
    descriptor: ()V
    flags: ACC_PUBLIC, ACC_SYNCHRONIZED
    Code:
      stack=0, locals=1, args_size=1
         0: return
      LineNumberTable:
        line 10: 0
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0       1     0  this   Lcom/zzw/juc/sync/SyncDemo;

  public void learn();
    descriptor: ()V
    flags: ACC_PUBLIC
    Code:
      stack=2, locals=3, args_size=1
         0: aload_0
         1: dup
         2: astore_1
         3: monitorenter
         4: aload_1
         5: monitorexit
         6: goto          14
         9: astore_2
        10: aload_1
        11: monitorexit
        12: aload_2
        13: athrow
        14: return
      Exception table:
         from    to  target type
             4     6     9   any
             9    12     9   any
```

从上面利用javap工具生成的信息我们可以看到同步方法是利用ACC_SYNCHRONIZED这个修饰符来实现的，同步代码块是利用monitorenter和monitorexit这2个指令来实现的。

- 同步代码块：monitorenter指令插入到同步代码块的开始位置，monitorexit指令插入到同步代码块的结束位置，JVM需要保证每一个monitorenter都有一个monitorexit与之相对应。任何对象都有一个monitor与之相关联，当且一个monitor被持有之后，他将处于锁定状态。线程执行到monitorenter指令时，将会尝试获取对象所对应的monitor所有权，即尝试获取对象的锁；
- 同步方法：synchronized方法则会被翻译成普通的方法调用和返回指令如:invokevirtual、areturn指令，在JVM字节码层面并没有任何特别的指令来实现被synchronized修饰的方法，而是在Class文件的方法表中将该方法的access_flags字段中的synchronized标志位置1，表示该方法是同步方法并使用调用该方法的对象或该方法所属的Class在JVM的内部对象表示Klass做为锁对象

在继续分析Synchronized之前，我们需要理解2个非常重要的概念：Java对象头和Monitor

### Java对象头

Synchronized用的锁是存放在Java对象头里面的。那么什么是对象头呢？在Hotspot虚拟机中，对象头包含2个部分：标记字段（Mark Word)和类型指针（Kass point)。 其中Klass Point是是对象指向它的类元数据的指针，虚拟机通过这个指针来确定这个对象是哪个类的实例，Mark Word用于存储对象自身的运行时数据，它是实现轻量级锁和偏向锁的关键。这里我们将重点阐述Mark Word。

### Mark Word

Mark Word用于存储对象自身的运行时数据，如哈希码（Hash Code）、GC分代年龄、锁状态标志、线程持有锁、偏向线程ID、偏向时间戳等，这部分数据在32位和64位虚拟机中分别为32bit和64bit。一个对象头一般用2个机器码存储（在32位虚拟机中，一个机器码为4个字节即32bit）,但如果对象是数组类型，则虚拟机用3个机器码来存储对象头，因为JVM虚拟机可以通过Java对象的元数据信息确定Java对象的大小，但是无法从数组的元数据来确认数组的大小，所以用一块来记录数组长度。 在32位虚拟机中，Java对象头的Makr Word的默认存储结构如下：

| 锁状态 | 25bit | 4bit | 1bit 是否是偏向锁 | 2bit锁标志位 | | -------- | -------------- | ------------ | ----------------- | :----------- | | 无锁状态 | 对象的HashCode | 对象分代年龄 | 0 | 01 |

在程序运行期间，对象头中锁表标志位会发生改变。Mark Word可能发生的变化如下：

![img](https://pic3.zhimg.com/80/v2-2ea47ddbfdb5e8296c6d903418485676_1440w.jpg)

在64位虚拟机中，Java对象头中Mark Work的长度是64位的,其结构如下：

![img](https://pic4.zhimg.com/80/v2-0a3fd80ad768c6c28366cf5feecb31c7_1440w.png)

介绍了Mark Word 下面我们来介绍下一个重要的概率Monitor。

### Monitor

Monitor是操作系统提出来的一种高级原语，但其具体的实现模式，不同的编程语言都有可能不一样。Monitor 有一个重要特点那就是，同一个时刻，只有一个线程能进入到Monitor定义的临界区中，这使得Monitor能够达到互斥的效果。但仅仅有互斥的作用是不够的，无法进入Monitor临界区的线程，它们应该被阻塞，并且在必要的时候会被唤醒。显然，monitor 作为一个同步工具，也应该提供这样的机制。Monitor的机制如下图所示：

![img](https://pic3.zhimg.com/80/v2-00c0b855983986a4a782677121fe9412_1440w.jpg)

从上图中，我们来分析下Monitor的机制： Mointor可以看做是一个特殊的房间（这个房间就是我们在Java线程中定义的临界区），Monitor在同一时间，保证只能有一个线程进入到这个房间，进入房间即表示持有Monitor，退出房间即表示释放Monitor。 当一个线程需要访问临界区中的数据（即需要获取到对象的Monitro）时，他首先会在entry-set入口队列中排队等待（这里并不是真正的按照排队顺序），如果没有线程持有对象的Monitor,那么entry-set队列中的线程会和waite-set队列中被唤醒的线程进行竞争，选出一个线程来持有对象Monitor，执行受保护的代码段，执行完毕后释放Monitor，如果已经有线程持有对象的Monitor，那么需要等待其释放Monitor后再进行竞争。当一个线程拥有对象的Monitor后，这个时候如果调用了Object的wait方法，线程就释放了Monitor，进入wait-set队列，当Object的notify方法被执行后，wait-set中的线程就会被唤醒，然后在wait-set队列中被唤醒的线程和entry-set队列中的线程一起通过CPU调度来竞争对象的Monitor，最终只有一个线程能获取对象的Monitor。

> 需要注意的是： 当一个线程在wait-set中被唤醒后，并不一定会立刻获取Monitor，它需要和其他线程去竞争 如果一个线程是从wait-set队列中唤醒后，获取到的Monitor，它会去读取它自己保存的PC计数器中的地址，从它调用wait方法的地方开始执行。

### 锁的优化和对比

在JavaSE6为了对锁进行优化，引入了偏向锁和轻量级锁。在JavaSE6中锁一共有4种状态，它们从低到高一次是无状态锁、偏向锁、轻量级锁和重量级锁。锁的这几种状态会随着竞争而依次升级，但是锁是不能降级的。

### 偏向锁

偏向锁顾名思义就是偏向于第一个访问锁的线程，在运行的过程中同步锁只有一个线程访问，不存在多线程竞争的情况，则线程不会触发同步，这种情况下会给线程加一个偏向锁。偏向锁的引入就是为了让线程获取锁的代价更低。

- 偏向锁的获取

（1）访问Mark Word中偏向锁的标识是否设置成1，锁标志位是否为01——确认为可偏向状态。　　 （2）如果为可偏向状态，则测试线程ID是否指向当前线程，如果是，进入步骤（5），否则进入步骤（3）。　　 （3）如果线程ID并未指向当前线程，则通过CAS操作竞争锁。如果竞争成功，则将Mark Word中线程ID设置为当前线程ID，然后执行（5）；如果竞争失败，执行（4）。　　 （4）如果CAS获取偏向锁失败，则表示有竞争。当到达全局安全点（safepoint）时获得偏向锁的线程被挂起，偏向锁升级为轻量级锁，然后被阻塞在安全点的线程继续往下执行同步代码。　　 （5）执行同步代码。

- 偏向锁的释放
  偏向锁的释放在上面偏向锁的获取中的第4步已经提到过。偏向锁只有在遇到其它线程竞争偏向锁时，持有偏向锁的线程才会释放。线程是不会主动的去释放偏向锁的。偏向锁的释放需要等到全局安全点（在这个时间点上没有正在执行的字节码），它会首先去暂停拥有偏向锁的线程，撤销偏向锁，设置对象头中的Mark Word为无锁状态或轻量级锁状态，再恢复暂停的线程。
- 偏向锁的关闭
  偏向锁在Java6和Java7中是默认开启的，但它是在应用程序启动几秒后才激活。如果想消除延时立即开启，可以调整JVM参数来关闭延迟：-XX: BiasedLockingStartupDelay=0。如果你确定应用程序中没有偏向锁的存在，你也可以通过JVM参数关闭偏向锁： -XX:UseBiasedLocking=false，使用改参数后，程序会默认进入到轻量级锁状态。
- 偏向锁的适用场景
  始终只有一个线程在执行同步块，在它没有执行完同步代码块释放锁之前，没有其它线程去执行同步块来竞争锁，在锁无竞争的情况下使用。一旦有了竞争就升级为轻量级锁，升级为轻量级锁的时候需要撤销偏向锁，撤销偏向锁需要在全局安全点上，这个时候会导致Stop The World，Stop The Wrold 会导致性能下降，因此在高并发的场景下应当禁用偏向锁。

### 轻量级锁

轻量级锁是有偏向锁竞争升级而来的。引入轻量级锁的目的是在没有多线程竞争的情况下，减少传统的重量级锁使用操作系统互斥量产生的性能消耗。

- 轻量级锁的获取
  （1）在代码进入同步代码块时，如果同步对象没有被锁定（锁标志位为“01”状态），虚拟机首先将在当前线程的栈帧中建了一个名为锁记录（Lock Record）的空间，用于存储对象目前的Mark Word的拷贝，官方称之为 Displaced Mark Word。 （2）虚拟机将使用CAS操作尝试将对象的Mark Word更新为指向Lock Record的指针，如果更新成功，则表示获取到了锁，并将锁标志位设置为“00”（表示对象处于轻量级锁状态）。如果失败则执行（3）操作。 （3）虚拟机检查当前对象的Mark Wrod 是否指向当前线程的栈帧，如果是这说明当前线程已经持有了这个对象的锁，直接进入同步块继续运行；否则说明这个锁对象已经被其它线程持有，这是轻量级锁就要膨胀为重量级锁，锁标志的状态值变更为“10”，后面等待锁的线程也要进入阻塞状态。
- 轻量级锁的释放
  （1）使用CAS操作把对象当前的Mark Word和线程中复制的Displaced Mark Word替换回来，如果成功，则同步过程完成。 （2）CAS替换失败，说明有其他线程尝试过获取该锁，那就要在释放锁的同时，唤醒被挂起的线程。

轻量级锁能提升同步性能的依据是“对于绝大部分的锁，在整个同步周期都是不存在竞争的”。若果没有竞争，轻量级锁使用CAS操作避免了使用互斥量的开销，但如果存在锁竞争，除了互斥量的开销外，还额外发成了CAS操作，因此存在竞争的情况下，轻量级锁比传统的重量级做会更慢。

### 重量级锁

重量级锁通过对象内部的监视器（monitor）实现，其中monitor的本质是依赖于底层操作系统的Mutex Lock实现，操作系统实现线程之间的切换需要从用户态到内核态的切换，切换成本非常高。

### 偏向锁、轻量级锁的状态转换

![img](https://pic2.zhimg.com/80/v2-b7d136142e195a3aa6799f4d0dec0969_1440w.jpg)



### 其它优化

- 自旋锁
  线程的挂起和恢复需要CPU从用户状态切换到核心状态，频繁的挂起和恢复会给系统的并发性能带来很大的压力。同时我们发现在许多的应用上，共享该数据的锁定只会持续很短的一段时间，为了这一段很短的时间，让线程频繁的挂起和恢复是很不值得的，因此引入了自旋锁。 自旋锁的原理非常的简单，若果那些持有锁的线程能够在很短的时间释放资源，那么那等待竞争锁的线程就不需要做用户状态和内核状态的切换进入阻塞挂起状态，它们只需要“稍等一下”，等待持有锁的线程释放资源后立即获取锁。这里需要注意的是，线程在自旋的过程中，是不会放弃CPU的执行时间的，因此如果锁被占用的时间很长，那么自旋的线程不做任何有用的工作从而浪费了CPU的资源。所有自旋等待时间必须有一个限制，如果自旋超过了限定的次数任然没有获取锁，则需要停止自旋进入阻塞状态。虚拟机设定的自旋次数默认是10次，可以通过 -XX：PreBlockSpin来更改。
- 自适自旋锁
  上面说到自旋锁的自旋次数是一个固定的值，但是这个自旋次数应该如何限定了，设置大了会让线程一直占用CPU时间浪费性能，设置低了会让线程频繁的进入挂起和恢复状态也会浪费性能。因此JDK在1.6中引入了自适应自旋锁，自适应说明自旋的时间不在是固定的了，而是由前一次在同一个锁上的自旋时间以及锁的拥有者的状态来决定的。 自适应自旋锁的原理也非常简单，当一个线程在一把锁上自旋成功，那么下一次在这个锁上自旋的时间将更长，因为虚拟机认为上次自旋成功了，那么这次自旋也有可能再次成功。反之，如果一个线程在一个锁上很少自旋成功，那么以后这个线程要获取这个锁时，自旋的此时将会减少甚至可能省略自旋的过程，直接进入阻塞状态以免浪费CPU的资源。
- 锁消除
  锁消除是指虚拟机即时编译器在运行时，对一些代码上要求同步，但是被检测到不可能存在共享数据竞争的锁进行消除。锁消除的主要判定依据是逃逸分析的数据支持。变量是否逃逸对于虚拟机来说需要使用数据流来分析，但是对于我们程序员应该是很清楚的，怎么会在知道不存在数据竞争的情况下使用同步呢？但是程序有时并不是我们想的那样，虽然我们没有显示的使用锁，但是在使用一些Java 的API时，会存在隐式加锁的情况。例如如下代码：

```java
public String concat(String s1, String s2){
        StringBuffer sb = new StringBuffer();
        sb.append(s1);
        sb.append(s2);
        return sb.toString();
    }
```

我们知道每个sb.append()方法中都有一个同步快，锁就是sb的对象。因此虚拟机在运行这段代码时，会监测到sb这个变量永远不会“逃逸”到concat()方法之外，因此虚拟机就会消除这段代码中的锁而直接执行了。

- 锁粗化
  我们知道在使用同步锁的时候，需要尽量将同步块的作用范围限制的尽量小一些----只在共享数据的实际作用域中才进行同步，这样做的目的是为了是同步的时间尽可能的缩短，如果存在锁的竞争，那么等待锁的线程也能尽快的获取到锁。 大多数情况下，上面的的原则都是正确的。但是如果一系列的连续操作都对同一个对象反复的加锁，甚至加锁出现在循环体中，那么即时没有竞争，频繁的进行互斥同步操作也会导致不必须的性能损耗。所以引入了锁粗化的概率。 那么什么是锁粗化呢？锁粗化就是将连接加锁、解锁的过程连接在一起，扩展（粗化）成为一个同步范围更大的锁。以上面代码为例，就是扩展到第一个append()操作之前，直至最后一个append()操作之后，这样只需要加锁一次就可以了。

### 总结

本文重点探究了Synchronized的实现原理，以及JDK引入偏向锁和轻量级锁对synchronized所做的优化处理，和一些其他的锁的优化处理。我们最后来总结一下Synchronized的执行过程： 1. 检测Mark Word里面是不是当前线程的ID，如果是，表示当前线程处于偏向锁 。 2. 如果不是，则使用CAS将当前线程的ID替换Mard Word，如果成功则表示当前线程获得偏向锁，置偏向标志位1 。 3. 如果失败，则说明发生竞争，撤销偏向锁，进而升级为轻量级锁。 4. 当前线程使用CAS将对象头的Mark Word替换为锁记录指针，如果成功，当前线程获得锁 。 5. 如果失败，表示其他线程竞争锁，当前线程便尝试使用自旋来获取锁。 6. 如果自旋成功则依然处于轻量级状态。 7. 如果自旋失败，则升级为重量级锁。



# volatile

在前面一文中我们深入的分享了synchronized的实现原理，也知道了synchronized是一把重量级的锁。在Java中还有一个关键词，那就是volatile。volatile是轻量级的synchronized，它在多线程中保证了变量的“可见性”。可见性的意思是当一个线程修改了一个变量的值后，另外的线程能够读取到这个变量修改后的值。volatile在Java语言规范中的定义如下：

> Java编程语言允许线程访问共享变量，为了确保共享变量能够被准确和一致性的更新，线程应该确保通过排他锁单独获取这个变量。

这句话可能说的比较绕，我们先来看一段代码：

```java
public class VolatileTest implements Runnable {
    private boolean flag = false;
    @Override
    public void run() {
        while (!flag){

        }
        System.out.println("线程结束运行...");
    }
    public void setFlag(boolean flag) {
        this.flag = flag;
    }
    public static void main(String[] args) throws InterruptedException {
        VolatileTest v = new VolatileTest();
        Thread t1 = new Thread(v);
        t1.start();
        Thread.sleep(2000);
        v.setFlag(true);
    }
}
```

这段代码的运行结果：



![img](https://pic4.zhimg.com/80/v2-b53b61f94b423c9c35cbfd76920b02b3_1440w.jpg)



可以看到尽管在代码中调用了v.setFlag(false)方法，线程也没有结束运行。这是因为在上面的代码中，实际上是有2个线程在运行，一个是main线程，一个是在main线程中创建的t1线程。因此我们可以看到在线程中的变量是互不可见的。 要理解线程中变量的可见性，我们需要先理解Java的内存模型。

### Java内存模型

在Java中，所有的实例域、静态变量和数组元素都存储在堆内存中，堆内存在线程之间是共享的。局部变量，方法定义参数和异常数量参数是存放在Java虚拟机栈上面的。Java虚拟机栈是线程私有的因此不会在线程之间共享，它们不存在内存可见性的问题，也不受内存模型的影响。

Java内存模型（Java Memory Model 简称 JMM），决定一个一个线程对共享变量的写入何时对其它线程可见。JMM定义了线程和主内存之间的抽象关系：

> 线程之间共享变量存储在主内存中，每个线程都有一个私有的本地内存，本地内存中存储了该线程共享变量的副本。本地内存是JMM的一个抽象概率，并不真实的存在。它涵盖了缓存，写缓存区，寄存器以及其他的硬件和编译优化。

Java内存模型的抽象概念图如下所示：



![img](https://pic3.zhimg.com/80/v2-59f4771a048d2940191101faef940876_1440w.jpg)



看完了Java内存模型的概念，我们再来看看内存模型中主内存是如何和线程本地内存之间交互的。

### 主内存和本地内存间的交互

主内存和本地内存的交互即一个变量是如何从主内存中拷贝到本地内存又是如何从本地内存中回写到主内存中的实现，Java内存模型提供了8中操作来完成主内存和本地内存之间的交互。它们分别如下：

- lock（锁定）：作用于主内存的变量，它把一个变量标识为一条线程独占的状态。
- unlock（解锁）：作用于主内存的变量，它把一个处于锁定状态的变量释放出来，释放后的变量才能被其它线程锁定。
- read（读取）：作用于主内存的变量，它把一个变量从主内存传输到线程的本地内存中，以便随后的load动作使用。
- load（载入）：作用于本地内存的变量，它把read操作从主内存中的到的变量值放入本地内存的变量副本中。
- use（使用）：作用于本地内存的变量，它把本地内存中一个变量的值传递给执行引擎，每当虚拟机遇到一个需要使用到变量值的字节码指令时将会执行这个操作。
- assign（赋值）：作用于本地内存的变量，它把一个从执行引擎接收到的变量赋予给本地内存的变量，每当虚拟机遇到一个给变量赋值的字节码指令时将会执行这个操作。
- store（存储）：作用于本地内存的变量，它把本地内存中的变量的值传递给主内存中，以便后面的write操作使用。
- write（写入）：作用于主内存的变量，它把store操作从本地内存中得到的变量的值放入主内存的变量中。

从上面8种操作中，我们可以看出，当一个变量从主内存复制到线程的本地内存中时，需要顺序的执行read和load操作，当一个变量从本地内存同步到主内存中时，需要顺序的执行store和write操作。Java内存模型只要求上述的2组操作是顺序的执行的，但并不要求连续执行。比如对主内存中的变量a 和 b 进行访问时，有可能出现的顺序是read a read b load b load a。除此之外，Java内存模型还规定了在执行上述8种基本操作时必须满足以下规则：

- 不允许read和load，store和write操作单独出现，这2组操作必须是成对的。
- 不允许一个线程丢弃它最近的assign操作。即变量在线程的本地内存中改变后必须同步到主内存中。
- 不允许一个线程无原因的把数据从线程的本地内存同步到主内存中。
- 不允许线程的本地内存中使用一个未被初始化的变量。
- 一个变量在同一时刻只允许一个线程对其进行lock操作，但是一个线程可以对一个变量进行多次的lock操作，当线程对同一变量进行了多次lock操作后需要进行同样次数的unlock操作才能将变量释放。
- 如果一个变量执行了lock操作，则会清空本地内存中变量的拷贝，当需要使用这个变量时需要重新执行read和load操作。
- 如果一个变量没有执行lock操作，那么就不能对这个变量执行unlock操作，同样也不允许unlock一个被其它线程执行了lock操作的变量。也就是说lock 和unlock操作是成对出现的并且是在同一个线程中。
- 对一个变量执行unlock操作之前，必须将这个变量的值同步到主内存中去。

### volatile 内存语义之可见性

大概了解了Java的内存模型后，我们再看上面的代码结果我们将很好理解为什么是这样子的了。首先主内存中flag的值是false，在t1线程执行时，依次执行的操作有read、load和use操作，这个时候t1线程的本地内存中flag的值也是false，线程会一直执行。当main线程调用v.setFlag(true)方法时，main线程中的falg被赋值成了true,因为使用了assign操作，因此main线程中本地内存的flag值将同步到主内存中去，这时主内存中的flag的值为true。但是t1线程没有再次执行read 和 load操作，因此t1线程中flag的值任然是false，所以t1线程不会终止运行。想要正确的停止t1线程，只需要在flag变量前加上volatile修饰符即可，因为volatile保证了变量的可见性。既然volatile在各个线程中是一致的，那么volatile是否能够保证在并发情况下的安全呢？答案是否定的，因为volatile不能保证变量的原子性。示例如下：

```java
public class VolatileTest2 implements Runnable {
    private volatile int i = 0;
    @Override
    public void run() {
        for (int j=0;j<1000;j++) {
            i++;
        }
    }
    public int getI() {
        return i;
    }

    public static void main(String[] args) throws InterruptedException {
        VolatileTest2 v2 = new VolatileTest2();
        for (int i=0;i<100;i++){
            new Thread(v2).start();
        }
        Thread.sleep(5000);
        System.out.println(v2.getI());
    }
}
```

这段代码启动了100线程，每个线程都对i变量进行1000次的自增操作，若果这段代码能够正确的运行，那么正确的结果应该是100000，但是实际并非如此，实际运行的结果是少于100000的，这是因为volatile不能保证i++这个操作的原子性。我们用javap反编译这段代码，截取run()方法的代码片段如下：

```java
public void run();
    descriptor: ()V
    flags: ACC_PUBLIC
    Code:
      stack=3, locals=2, args_size=1
         0: iconst_0
         1: istore_1
         2: iload_1
         3: sipush        1000
         6: if_icmpge     25
         9: aload_0
        10: dup
        11: getfield      #2                  // Field i:I
        14: iconst_1
        15: iadd
        16: putfield      #2                  // Field i:I
        19: iinc          1, 1
        22: goto          2
        25: return
```

我们发现i++虽然只有一行代码，但是在Class文件中却是由4条字节码指令组成的。从上面字节码片段，我们很容易分析出并发失败的原因：当getfield指令把变量i的值取到操作栈时，volatile关键字保证了i的值在此时的正确性，但是在执行iconst_1和iadd指令时，i的值可能已经被其它的线程改变，此时再执行putfield指令时，就会把一个过期的值回写到主内存中去了。由于volatile只保证了变量的可见性，在不符合以下规则的场景中，我们任然需要使用锁来保证并发的正确性。

- 运算结果结果并不依赖变量的当前值，或者能够确保只有单一的线程修改了变量的值
- 变量不需要与其他的状态变量共同参与不变约束

### volatile 内存语义之禁止重排序

在介绍volatile的禁止重排序之前，我们先来了解下什么是重排序。重排序是指编译器和处理器为了优化程序性能而对指令进行重新排序的一种手段。那么重排序有哪些规则呢？不可能任何代码都可以重排序，如果是这样的话，那么在单线程中，我们将不能得到明确的知道运行的结果。重排序规则如下：

- 具有数据依赖性操作不能重排序，数据依赖性是指两个操作访问同一个变量，如果一个操作是写操作，那么这两个操作就存在数据依赖性。
- as-if-serial语义，as-if-serial语义的意思是，不管怎么重排序，单线程的程序执行结果是不会改变的。

既然volatile禁止重排序，那是不是重排序对多线程有影响呢？我们先来看下面的代码示例

```java
public class VolatileTest3 {
    int a = 0;
    boolean flag = false;

    public void write(){
        a = 1;                 // 1
        flag = true;           // 2
    }

    public void read(){
        if(flag){               // 3
            int i = a*a;        // 4
            System.out.println("i的值为："+i);
        }

    }
}
```

此时有2个线程A和B，线程A先执行write()方法，虽有B执行read()方法，在B线程执行到第4步时，i的结果能正确得到吗？结论是 **不一定** ，因为步骤1和2没有数据依赖关系，因此编译器和处理器可能对这2个操作进行重排序。同样步骤3和4也没有数据依赖关系，编译器和处理器也可以对这个2个操作进行重排序，我们来看看这两中重排序带来的效果：



![img](https://pic1.zhimg.com/80/v2-8a22b31c5948eee2313ca41c4468b568_1440w.jpg)



重上面图片，这2组重排序都会破坏多线程的运行结果。了解了重排序的概率和知道了重排序对多线程的影响，我们知道了volatile为什么需要禁止重排序，那JMM到底是如何实现volatile禁止重排序的呢？下面我们就来探讨下JMM是如何实现volatile禁止重排序的。

前面提到过，重排序分为编译器重排序和处理器重排序，为了实现volatile内存语义，JMM分别对这两种重排序进行了现在。下图是JMM对编译器重排序指定的volatile规则：



![img](https://pic2.zhimg.com/80/v2-842438d88782f36fbf04ad1156da01e1_1440w.jpg)



从上面图中我们可以分析出：

- 当第一个操作为volatile读时，无能第二个操作是什么，都不允许重排序。这个规则确保了volatile读之后的操作不能重排序到volatile读之前。
- 当第二个操作为volatile写时，无论第一个操作是什么，都不允许重排序。这个规则确保了volatile写之前的操作不能重排序到volatile写之后。
- 当第一个操作是volatile写，第二个操作是volatile读时，不允许重排序。

为了实现volatile内存语义，编译器在生成字节码时，会在指令序列中插入内存屏障来禁止特定类型处理器的重排序，在JMM中，内存屏障的插入策略如下：

- 在每个volatile写操作之前插入一个StoreStore屏障
- 在每个volatile写操作之后插入一个StoreLoad屏障
- 在每个volatile读操作之后插入一个LoadLoad屏障
- 在每个volatile读操作之后插入一个LoadStore屏障

StoreStore屏障可以保证在volatile写之前，前面所有的普通读写操作同步到主内存中

StoreLoad屏障可以保证防止前面的volatile写和后面有可能出现的volatile度/写进行重排序

LoadLoad屏障可以保证防止下面的普通读操作和上面的volatile读进行重排序

LoadStore屏障可以保存防止下面的普通写操作和上面的volatile读进行重排序

上面的内存屏障策略可以保证任何程序都能得到正确的volatile内存语义。我们以下面代码来分析

```java
public class VolatileTest3 {
    int a = 0;
    volatile boolean flag = false;

    public void write(){
        a = 1;                 // 1
        flag = true;           // 2
    }

    public void read(){
        if(flag){               // 3
            int i = a*a;        // 4
        }
    }
}
```



![img](https://pic2.zhimg.com/80/v2-8a86a65349b1a6506a6d4353b863cded_1440w.jpg)



通过上面的示例我们分析了volatile指令的内存屏蔽策略，但是这种内存屏障的插入策略是非常保守的，在实际执行时，只要不改变volatile写/读的内存语义，编译器可以根据具体情况来省略不必要的屏障。如下示例：

```java
class VolatileBarrierExample {
    int a;
    volatile int v1 = 1;
    volatile int v2 = 2;
    void readAndWrite() {
        int i = v1; // 第一个volatile读
        int j = v2; // 第二个volatile读
        a = i + j; // 普通写
        v1 = i + 1; // 第一个volatile写
        v2 = j * 2; // 第二个 volatile写
    } 
}
```

上述代码，编译器在生成字节码时，可能做了如下优化



![img](https://pic4.zhimg.com/80/v2-9ddc9fe0795105de8d8b87786a3dc69b_1440w.jpg)





# Reentrantlock

### ReentrantLock简介

ReentrantLock可重入锁，它表示该锁能够支持一个线程对资源的重复加锁。除此之外还支持获取锁时的公平和非公平性的选择，也就是锁ReentrantLock可以构建成一个公平锁，也可以构建成一个非公平锁。在java中与ReentrantLock一样可重入的锁就是synchronized关键字，synchronized关键字的隐式支持重进入，比如在一个递归的方法前面使用synchronized修饰，在方法执行时，线程在获取到了锁后然后可以继续获取锁执行代码。ReentrantLock虽然不像synchronized关键字一样支持隐式的重进入，但是ReentrantLokc在调用lock()方法时，已经获取到锁的线程能够再次调用lock()方法获取锁而不被阻塞。 这里提到了一个获取锁的公平性问题，如果在绝对的时间上，先等待的线程一定会优先获取到锁，那么这锁就是公平的，反正就是非公平的。从这里我们可以看出，公平性的锁效率是没有非公平性锁高的，但是为什么会有公平性的锁呢？那是因为公平性的锁能够减少"饥饿"发生的概率，等待越久的请求越是能够得到优先的满足。



### ReentrantLock 结构

![img](https://pic4.zhimg.com/80/v2-587435f0b09593bb0184a7448a184ec7_1440w.jpg)



从上面的UML图中，我们可以看到ReentrantLock实现了Lock和Serializable接口，含有3个静态内部类，Sync、NonfairSync和FairSync。其中Sync是一个抽象内部类且继承了AbstractQueuedSynchronizer，NonfairSync（非公平锁）和FairSync（公平锁）都继承了Sync这个抽象类。



### ReentrantLock方法列表

- public ReentrantLock()：无参构造函数，创建一个非公平性的ReentrantLock实例
- public ReentrantLock(boolean fair)：创建一个ReentrantLock实例 fair参数如果为true,则ReentrantLock实例为公平锁，否则为非公平锁
- public void lock()：获取锁
- public void lockInterruptibly() throws InterruptedException：获取锁，对中断敏感
- public boolean tryLock()：尝试获取锁，获取成功返回true,反正返回false.
- public void unlock()：释放锁
- public Condition newCondition()：创建一个Condition实例。
- public int getHoldCount()：查询当前线程对该锁的持有数量。
- public boolean isHeldByCurrentThread()：查询此锁是否被当前线程持有
- public boolean isLocked()：查询此锁是否有线程持有
- public final boolean isFair()：查询此锁是否是公平锁，如果是公平锁则返回true,反正返回false.
- protected Thread getOwner()：获取当前持有该锁的线程，若果返回null,则表示该锁没有被任何线程持有
- public final boolean hasQueuedThreads()：查询是否有有线程在等待获取该锁
- public final boolean hasQueuedThread(Thread thread)：查询给定的线程是否在等待获取该锁
- public final int getQueueLength()：获取等待获取该锁的线程个数的预估值，该值时一个预估值，因为在遍历内部数据机构时，线程的数量可能动态的改变
- protected Collection getQueuedThreads()：获取等待获取该锁的线程集合
- public boolean hasWaiters(Condition condition) ：查询是否有线程正在等待在该锁给定改的等待条件下
- public int getWaitQueueLength(Condition condition)：获取等待在该线程给定的等待条件下的线程预估量
- protected Collection getWaitingThreads(Condition condition)：获取等待在该锁给定的等待条件下的线程集合



### ReentrantLock 锁的获取

一般我们在使用ReentrantLock获取锁的时候是这样实现的：

```java
// 非公平锁
ReentrantLock lock = new ReentrantLock();
lock.lock();
```

lock方法的定义：

```java
public void lock() {
    sync.lock();
}
```

上面lock方法的实现非常的简单，就是调用了sync的lock方法，而sync是ReentrantLock类中的一个属性，该属性的类型是Sync类，Sync类是ReentrantLock类的一个抽象内部类，它继承了AbstractQueuedSynchronizer（AQS）同步器从而获取了锁。我们在来看看sync这个属性是在什么时候赋值的。

```java
public ReentrantLock() {
    sync = new NonfairSync();
}
public ReentrantLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync();
}
```

从上面代码中我们可以看到，sync 属性是在ReentrantLock的构造方法中赋值的，并且赋值的类型是NonfairSync或者FairSync。我们在ReentrantLock的UML图中已经知道了NonfairSync和FairSync类都是Sync的子类，这里又应用了Java的多态技术，即父类的引用指向子类对象。既然利用的是多态，那么就是知道sync.lock()实际调用改的是NonfairSync类中的lock()方法或者FairSync类中的lock()方法。

#### 1.非公平锁的获取

非公平锁lock方法的定义：

```java
final void lock() {
    // 尝试获取锁
     if (compareAndSetState(0, 1))
         setExclusiveOwnerThread(Thread.currentThread());
     else
        // 获取锁失败，调用AQS中的acquire(int arg)方法
         acquire(1);
 }
```

首先或尝试获取锁，如果获取锁失败，则调用AQS中的acquire(int arg)方法，该方法定义如下：

```java
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();
}
```

这个方法首先调用tryAcquire(arg) 方法，而在前面的文章中LZ提到过tryAcquire(arg) 方法是需要同步器组件自己实现的方法，我们来看看这个方法在非公平锁中的定义：

```java
protected final boolean tryAcquire(int acquires) {
    return nonfairTryAcquire(acquires);
}

// Sync中默认实现非公平尝试获取锁的方法
final boolean nonfairTryAcquire(int acquires) {
    // 获取当前线程、
    final Thread current = Thread.currentThread();
    // 获取同步状态
    int c = getState();
    // 若果同步状态等于0 表示锁处于空闲状态 
    if (c == 0) {
        // 获取锁成功，设置为当前线程所有
        if (compareAndSetState(0, acquires)) {
            setExclusiveOwnerThread(current);
            return true;
        }
    } 
    // 锁重入
    // 判断持有锁的线程是否是当前线程
    else if (current == getExclusiveOwnerThread()) {
        // 计算获取锁的次数
        int nextc = c + acquires;
        if (nextc < 0) // overflow
            throw new Error("Maximum lock count exceeded");
        setState(nextc);
        return true;
    }
    return false;
}
```

这段代码主要实现的逻辑：首先判断同步状态state是否等于0，若果等于0表示该锁还未被任何线程锁持有，直接利用CAS获取同步状态，如果获取同步状态成功，则设置该锁为当前线程拥有并返回true。若果同步状态state不等于0，则判断持有该锁的线程是否为当前线程，如果是则获取锁，并计算该线程获取锁的次数，然后赋值给state。

#### 2. 公平锁的获取

公平锁lock方法的定义：

```java
final void lock() {
    // 调用AQS中的acquire(int arg)方法
    acquire(1);
}
```

我们可以看到公平锁做lock方法的实现是直接调用AQS中的acquire(int arg)方法。上面我们已经分析过acquire(int arg)方法中会调用tryAcquire(int arg)方法，而这个方法需要同步器自己实现，我们来看看公平锁中tryAcquire(int arg)方法的定义：

```java
protected final boolean tryAcquire(int acquires) {
    // 获取当前线程
    final Thread current = Thread.currentThread();
    // 获取同步状态
    int c = getState();
    // 若果同步状态等于0，表示该锁空闲
    if (c == 0) {
        // hasQueuedPredecessors() 查询是否有线程等待的时间比当前线程更长，如果有true,没有返回false
        if (!hasQueuedPredecessors() &&
            compareAndSetState(0, acquires)) {
            setExclusiveOwnerThread(current);
            return true;
        }
    } 
    // 重入 和非公平锁一样
    else if (current == getExclusiveOwnerThread()) {
        int nextc = c + acquires;
        if (nextc < 0)
            throw new Error("Maximum lock count exceeded");
        setState(nextc);
        return true;
    }
    return false;
}
```

上述方法中，唯一和非公平锁不一样的地方在于，当state == 0时，不是用CAS获取同步状态，而是先判断是否有比当前线程等待更长时间的线程，如果存在，则当前线程不获取锁。

### 锁的释放

锁的释放不存在公性和非公平性的问题，因此锁释放的定义如下：

```java
public void unlock() {
    sync.release(1);
}
// 同步器Sync实现的tryRelease(int arg)方法
protected final boolean tryRelease(int releases) {
    // 当前同步状态减去releases
    int c = getState() - releases;
    // 释放的释放时当前持有锁的线程，不是抛出异常
    if (Thread.currentThread() != getExclusiveOwnerThread())
        throw new IllegalMonitorStateException();
    boolean free = false;
    // 如果state == 0,表示已经释放完全，其它线程可以获取锁了
    if (c == 0) {
        free = true;
        setExclusiveOwnerThread(null);
    }
    setState(c);
    return free;
}
```

从上面的代码中我们可以看出，如果一个锁被释放了n次，那么前（n-1）次tryRelease(int releases) 方法必须返回false，而只有同步状态完全释放了，才返回true。可以看到，改方法将同步状态释放为0作为最终是否的条件，当同步状态为0时，设置。





# synchronized 关键字和 volatile 关键字的区别

- **volatile关键字**是线程同步的**轻量级实现**，所以**volatile性能肯定比synchronized关键字要好**。但是**volatile关键字只能用于变量而synchronized关键字可以修饰方法以及代码块**。synchronized关键字在JavaSE1.6之后进行了主要包括为了减少获得锁和释放锁带来的性能消耗而引入的偏向锁和轻量级锁以及其它各种优化之后执行效率有了显著提升，**实际开发中使用 synchronized 关键字的场景还是更多一些**。
- **多线程访问volatile关键字不会发生阻塞，而synchronized关键字可能会发生阻塞**
- **volatile关键字能保证数据的可见性，但不能保证数据的原子性。synchronized关键字两者都能保证。**
- **volatile关键字主要用于解决变量在多个线程之间的可见性，而 synchronized关键字解决的是多个线程之间访问资源的同步性。**





# Synchronize和ReentrantLock区别

## 相同点

- 协调多线程对共享对象、变量的访问
- 可重入，同一线程可以多次获得同一个锁
- 都保证了可见性和互斥性



## 不同点

|                 ReentrantLock                  |                      synchronized                      |
| :--------------------------------------------: | :----------------------------------------------------: |
|                显示获得、释放锁                |                    隐式获得、释放锁                    |
|               可响应中断、可轮回               | 不可以响应中断的，为处理锁的不可用性提供了更高的灵活性 |
|                 是`API`级别的                  |              `synchronized`是`JVM`级别的               |
|                 可以实现公平锁                 |                                                        |
|        通过`Condition`可以绑定多个条件         |                                                        |
| `synchronized`是同步阻塞，使用的是悲观并发策略 |        `lock`是同步非阻塞，采用的是乐观并发策略        |



#### API层面

- 这两种方式最大区别就是对于Synchronized来说，它是java语言的关键字，是原生语法层面的互斥，需要jvm实现。而ReentrantLock它是JDK 1.5之后提供的API层面的互斥锁，需要lock()和unlock()方法配合try/finally语句块来完成。

- synchronized既可以修饰方法，也可以修饰代码块。

  ```java
  //synchronized修饰一个方法时，这个方法叫同步方法。
  public synchronized void test() {
  //方法体``
  
  }
  
  synchronized（Object） {
  //括号中表示需要锁的对象.
  //线程执行的时候会对Object上锁
  }
  复制代码
  ```

- ReentrantLock使用

  ```java
  private ReentrantLock lock = new ReentrantLock();
  public void run() {
      lock.lock();
      try{
          for(int i=0;i<5;i++){
              System.out.println(Thread.currentThread().getName()+":"+i);
          }
      }finally{
          lock.unlock();
      }
  }
  ```



#### 等待可中断

- 等待可中断是指当持有锁的线程长期不释放锁的时候，正在等待的线程可以选择放弃等待，改为处理其他事情。可等待特性对处理执行时间非常长的同步快很有帮助。
- 具体来说，假如业务代码中有两个线程，Thread1 Thread2。假设 Thread1 获取了对象object的锁，Thread2将等待Thread1释放object的锁。
  - 使用synchronized。如果Thread1不释放，Thread2将一直等待，不能被中断。synchronized也可以说是Java提供的原子性内置锁机制。内部锁扮演了互斥锁（mutual exclusion lock ，mutex）的角色，一个线程引用锁的时候，别的线程阻塞等待。
  - 使用ReentrantLock。如果Thread1不释放，Thread2等待了很长时间以后，可以中断等待，转而去做别的事情。

##### 

#### 公平锁

- 公平锁是指多个线程在等待同一个锁时，必须按照申请的时间顺序来依次获得锁；而非公平锁则不能保证这一点。非公平锁在锁被释放时，任何一个等待锁的线程都有机会获得锁。
- synchronized的锁是非公平锁，ReentrantLock默认情况下也是非公平锁，但可以通过带布尔值的构造函数要求使用公平锁。
  - ReentrantLock 构造器的一个参数是boolean值，它允许您选择想要一个公平（fair）锁，还是一个不公平（unfair）锁。公平锁：使线程按照请求锁的顺序依次获得锁, 但是有成本;不公平锁：则允许讨价还价



#### 锁绑定多个条件

- ReentrantLock可以同时绑定多个Condition对象，只需多次调用newCondition方法即可。
- synchronized中，锁对象的wait()和notify()或notifyAll()方法可以实现一个隐含的条件。但如果要和多于一个的条件关联的时候，就不得不额外添加一个锁。



#### `ReentrantLock`可以提供比`synchronized`更高级的功能，但是仍不能替换`synchronized`为什么呢？

《java并发编程实战》上说是因为如果使用`reentrantlock`时，你没有释放锁，很难追踪到最初发生错误的位置，因为没有记录应该释放锁的位置和时间。网上找了一下，没有找到其他比较合理的答案，先暂且记住吧

几个方法：

- `boolean tryLock(long time, TimeUnit unit) throws InterruptedException;`
   `time`:等待锁定的最长时间
   `unit`: 时间单位
   这个方法起到了定时锁的作用，如果在指定时间内没有获取到锁，将会返回false
   应用：具有时间限制的操作时使用

- `boolean tryLock();`
   只有在获得锁的情况下才会返回`true`，可以通过使用这个方法先判断一下能否获得锁，避免长时间获不到锁的等待，以及死锁的产生。这个方法只有一次尝试获得锁的机会。

- `void lockInterruptibly() throws InterruptedException;`
   获得可中断锁。可中断锁可以响应中断，可以让它中断自己或者在别的线程中中断它，中断后可以放弃等待，去处理其他事，而不可中断锁不会响应中断，将一直等待，`synchronized`就是不可中断。

  

#### 什么时候选择使用`synchronized`，什么使用选择使用`ReentrantLock`

 仅当`synchronized`不能满足时才使用`ReentrantLock`，因为使用`ReentrantLock`要非常小心，不释放锁将影响其他需要该锁的代码块运行
 不能使用`synchronized`不满足的情形：

- 公平性
- 可中断
- 分块结构的加锁，比如`jdk1.7ConcurrentHashMap`的分段锁（目前还不是提别理解这个，先记住这个例子，后头补充）

`synchronized`和`ReentrantLock`两者之间性能的比较
 从`jdk1.5`以后，性能就差不多了，因为`jvm`对`synchronized`进行了很多优化





# CAS

## **概述**

CAS（Compare-and-Swap），即比较并替换，是一种实现并发算法时常用到的技术，Java并发包中的很多类都使用了CAS技术。CAS也是现在面试经常问的问题，本文将深入的介绍CAS的原理。



## **案例**

介绍CAS之前，我们先来看一个例子。

```java
/**
 * @author joonwhee
 * @date 2019/7/6
 */
public class VolatileTest {
    
    public static volatile int race = 0;
 
    private static final int THREADS_COUNT = 20;
    
    public static void increase() {
        race++;
    }
 
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[THREADS_COUNT];
        for (int i = 0; i < THREADS_COUNT; i++) {
            threads[i] = new Thread(new Runnable() {
                @Override
                public void run() {
                    for (int i = 0; i < 10000; i++) {
                        increase();
                    }
                }
            });
            threads[i].start();
        }
 
        while (Thread.activeCount() > 1) {
            Thread.yield();
        }
        System.out.println(race);
    }
}
```

这个例子有些网友反馈会进入死循环，我后面也发现了，在IDEA的RUN模式下确实会陷入死循环，通过 Thread.currentThread().getThreadGroup().list(); 代码可以打印出当前的线程情况如下：

```text
java.lang.ThreadGroup[name=main,maxpri=10]
    Thread[main,5,main]
    Thread[Monitor Ctrl-Break,5,main]
```

可以看到，除了Main方法线程后，还有一个Monitor Ctrl-Break线程，这个线程是IDEA用来监控Ctrl-Break中断信号的线程。

解决死循环的办法：如果是IDEA，可以使用DEBUG模式运行就可以，或者使用下面这段代码。

```java
import java.util.concurrent.CountDownLatch;
 
/**
 * @author joonwhee
 * @date 2019/7/6
 */
public class VolatileTest {
    
    public static volatile int race = 0;
 
    private static final int THREADS_COUNT = 20;
 
    private static CountDownLatch countDownLatch = new CountDownLatch(THREADS_COUNT);
 
    public static void increase() {
        race++;
    }
 
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[THREADS_COUNT];
        for (int i = 0; i < THREADS_COUNT; i++) {
            threads[i] = new Thread(new Runnable() {
                @Override
                public void run() {
                    for (int i = 0; i < 10000; i++) {
                        increase();
                    }
                    countDownLatch.countDown();
                }
            });
            threads[i].start();
        }
        countDownLatch.await();
        System.out.println(race);
    }
}
```



上面这个例子在[volatile关键字详解](https://zhuanlan.zhihu.com/p/34362413)文中用过，我们知道，运行完这段代码之后，并不会获得期望的结果，而且会发现每次运行程序，输出的结果都不一样，都是一个小于200000的数字。

通过分析字节码我们知道，这是因为volatile只能保证可见性，无法保证原子性，而自增操作并不是一个原子操作（如下图所示），在并发的情况下，putstatic指令可能把较小的race值同步回主内存之中，导致我们每次都无法获得想要的结果。那么，应该怎么解决这个问题了？

![img](https://pic3.zhimg.com/80/v2-9cf22e9c83ab7244258e21a0195da176_1440w.jpg)

**解决方法：**

首先我们想到的是用synchronized来修饰increase方法。

![img](https://pic2.zhimg.com/80/v2-95fb0dc1d4a444429ef97a6dad2823b1_1440w.jpg)

使用synchronized修饰后，increase方法变成了一个原子操作，因此是肯定能得到正确的结果。但是，我们知道，每次自增都进行加锁，性能可能会稍微差了点，有更好的方案吗？



答案当然是有的，这个时候我们可以使用Java并发包原子操作类（Atomic开头），例如以下代码。

![img](https://pic4.zhimg.com/80/v2-ce754b111d821ffe7a154ae95302221b_1440w.jpg)

我们将例子中的代码稍做修改：race改成使用AtomicInteger定义，“race++”改成使用“race.getAndIncrement()”，AtomicInteger.getAndIncrement()是原子操作，因此我们可以确保每次都可以获得正确的结果，并且在性能上有不错的提升（针对本例子，在JDK1.8.0_151下运行）。



通过方法调用，我们可以发现，getAndIncrement方法调用getAndAddInt方法，最后调用的是compareAndSwapInt方法，即本文的主角CAS，接下来我们开始介绍CAS。

![img](https://pic1.zhimg.com/80/v2-a6e1178914756f21d989052161396790_1440w.jpg)

![img](https://pic3.zhimg.com/80/v2-c413dff5c982daa7dc585f2659ae065a_1440w.jpg)

**getAndAddInt方法解析：**拿到内存位置的最新值v，使用CAS尝试修将内存位置的值修改为目标值v+delta，如果修改失败，则获取该内存位置的新值v，然后继续尝试，直至修改成功。



## **CAS是什么？**

CAS是英文单词**CompareAndSwap**的缩写，中文意思是：比较并替换。CAS需要有3个操作数：内存地址V，旧的预期值A，即将要更新的目标值B。

CAS指令执行时，当且仅当内存地址V的值与预期值A相等时，将内存地址V的值修改为B，否则就什么都不做。整个比较并替换的操作是一个原子操作。



**源码分析**

上面源码分析时，提到最后调用了compareAndSwapInt方法，接着继续深入探讨该方法，该方法在Unsafe中对应的源码如下。

![img](https://pic3.zhimg.com/80/v2-e6621ce9979a86463e3529c27def483a_1440w.jpg)

可以看到调用了“Atomic::cmpxchg”方法，“Atomic::cmpxchg”方法在linux_x86和windows_x86的实现如下。

**linux_x86的实现：**

![img](https://pic1.zhimg.com/80/v2-918101df747ba9d03815cefff3955d74_1440w.jpg)

**windows_x86的实现：**

![img](https://pic2.zhimg.com/80/v2-cd24129a2b8f106ec3179083d3e8cfd1_1440w.jpg)

**Atomic::cmpxchg方法解析**：

mp是“os::is_MP()”的返回结果，“os::is_MP()”是一个内联函数，用来判断当前系统是否为多处理器。

1. 如果当前系统是多处理器，该函数返回1。
2. 否则，返回0。

**LOCK_IF_MP(mp)**会根据mp的值来决定是否为cmpxchg指令添加lock前缀。

1. 如果通过mp判断当前系统是多处理器（即mp值为1），则为cmpxchg指令添加lock前缀。
2. 否则，不加lock前缀。

这是一种优化手段，认为单处理器的环境没有必要添加lock前缀，只有在多核情况下才会添加lock前缀，因为lock会导致性能下降。cmpxchg是汇编指令，作用是比较并交换操作数。



**intel手册对lock前缀的说明如下：**

1. 确保对内存的读-改-写操作原子执行。在Pentium及Pentium之前的处理器中，带有lock前缀的指令在执行期间会锁住总线，使得其他处理器暂时无法通过总线访问内存。很显然，这会带来昂贵的开销。从Pentium 4，Intel Xeon及P6处理器开始，intel在原有总线锁的基础上做了一个很有意义的优化：如果要访问的内存区域（area of memory）在lock前缀指令执行期间已经在处理器内部的缓存中被锁定（即包含该内存区域的缓存行当前处于独占或以修改状态），并且该内存区域被完全包含在单个缓存行（cache line）中，那么处理器将直接执行该指令。由于在指令执行期间该缓存行会一直被锁定，其它处理器无法读/写该指令要访问的内存区域，因此能保证指令执行的原子性。这个操作过程叫做缓存锁定（cache locking），缓存锁定将大大降低lock前缀指令的执行开销，但是当多处理器之间的竞争程度很高或者指令访问的内存地址未对齐时，仍然会锁住总线。
2. 禁止该指令与之前和之后的读和写指令重排序。
3. 把写缓冲区中的所有数据刷新到内存中。

上面的第1点保证了CAS操作是一个原子操作，第2点和第3点所具有的内存屏障效果，保证了CAS同时具有volatile读和volatile写的内存语义。



## **CAS的缺点：**

CAS虽然很高效的解决了原子操作问题，但是CAS仍然存在三大问题。

1. 循环时间长开销很大。
2. 只能保证一个共享变量的原子操作。
3. ABA问题。

**循环时间长开销很大：**我们可以看到getAndAddInt方法执行时，如果CAS失败，会一直进行尝试。如果CAS长时间一直不成功，可能会给CPU带来很大的开销。

**只能保证一个共享变量的原子操作：**当对一个共享变量执行操作时，我们可以使用循环CAS的方式来保证原子操作，但是对多个共享变量操作时，循环CAS就无法保证操作的原子性，这个时候就可以用锁来保证原子性。

**什么是ABA问题？ABA问题怎么解决？**

CAS 的使用流程通常如下：1）首先从地址 V 读取值 A；2）根据 A 计算目标值 B；3）通过 CAS 以原子的方式将地址 V 中的值从 A 修改为 B。

但是在第1步中读取的值是A，并且在第3步修改成功了，我们就能说它的值在第1步和第3步之间没有被其他线程改变过了吗？

如果在这段期间它的值曾经被改成了B，后来又被改回为A，那CAS操作就会误认为它从来没有被改变过。这个漏洞称为CAS操作的“ABA”问题。Java并发包为了解决这个问题，提供了一个带有标记的原子引用类“AtomicStampedReference”，它可以通过控制变量值的版本来保证CAS的正确性。因此，在使用CAS前要考虑清楚“ABA”问题是否会影响程序并发的正确性，如果需要解决ABA问题，改用传统的互斥同步可能会比原子类更高效。



# 线程同步

## 为什么要同步线程？

大家在使用线程的时候，有没有发现这样一个问题：如果涉及到多个线程对同一个变量进行操控，会时常抛出这样一个错误：`java.lang.NullPointException`（空指针异常）或者`java.lang.ArrayIndexOutOfBoundsException`（数组越界）。产生这个问题的原因是线程不同步引起的。Java允许多线程并发控制，当多个线程同时操作一个可共享的资源变量时，将会导致数据不准确，相互之间产生冲突，因此，实现线程同步以避免在该线程没有完成操作之前，被其他线程调用，从而保证了该变量的唯一性和准确性。



## 实现线程同步的方法

##### 一、synchronized关键字

1. Synchronized修饰整个方法

```java
例：
public synchronized void set(){}
```

注意：synchronized也可以修饰静态方法，如果此时调用这个方法，将会锁住整个类。

2. synchronized修饰具体的代码块

```java
public void save(){

synchronized (this){
  count += money
}
}
```

PS : 同步是一种高开销的操作，因此，应该尽量减少同步的内容。一般情况下不需要同步整个方法，只需同步对应的代码块即可。

##### 二、Lock

小编认为Lock与Synchronized比较起来，Lock的优点还是比较多的。

如果一个代码块被synchronized关键字修饰，当一个线程执行该代码块时，其他的线程便只能一直等待直到占有锁的线程释放锁。那么，什么情况下占有锁的线程会释放锁呢 ？

1. 占有锁的线程执行完了该代码块，然后释放。
2. 占有锁的线程执行发生了异常，此时JVM会让线程自动释放锁。
3. 占有锁的线程进入waiting状态从而释放锁，

既然synchronized如此方便，可以轻松实现对资源的同步互斥访问。那么，为什么还需要Lock呢 ？考虑以下3种情况：

###### Case 1 

在使用synchronized关键字时，假如占有锁的线程由于要等待IO或者其他原因（比如调用sleep（）方法）被阻塞了，但是又没有使释放锁，那么其他的线程就只能一直等待。

###### Case 2

多个线程读写文件时，读和写操作会发生冲突，写和写操作也会发生冲突，但是，读和读操作不会发生冲突。所以使用synchronized关键字就会导致一个问题：无法实现多个线程同步进行读操作。这就会极大的影响程序的执行效率。

###### Case 3

我们可以通过Lock得知线程有没有成功获取锁，但是synchronized无法做到。

以上三个Case中所描述的问题，Lock都可以解决，现在知道为什么会有Lock 这个东西了吧哈哈！

下面我们简单来说一下使用Lock实现线程同步的方法：

lock.lock() 加锁；lock.unlock() 释放锁。

```java
public class Count{
Lock lock = new ReentrantLock();
public void save(){
for(int i=0;i<10;i++)
{ count++;
System.out.println("count:"+count);
}
lock.unlock();
}
}
```

##### 三、volatile关键字

1. ###### volatile是变量修饰符，其修饰的变量具有可见性。

可见性就是说一旦某个线程修改了被volatile修饰的变量，它会保证修改的值会立即被更新到主存，当有其他线程需要读取的时候，可以立即获取修改之后的值。

在Java中为了加快程序的运行效率，对一些变量的操作通常是在该线程的寄存器或CPU缓存上进行的，之后才会同步到主存中，而加了volatile修饰符的变量则是直接读写主存。

2. ###### volatile可以禁止指令重排

指令重排是指编译器或者CPU为了提高程序的运行效率，可能会对输入的代码进行优化，它不保证各个语句的执行顺序同代码中的顺序一致，但是它会保证程序最终执行结果和代码中的执行结果是一致的，应用条件是单线程条件，对于并发多线程的场景下，指令重排会产生不确定的结果。

**总结：**以上就是关于线程同步的方法，本文简单的介绍了他们的各自的局限与优点，关于线程同步更详尽的内容，将放在以后的博客中。



# 让线程按顺序执行8种方法

## 前言

本文使用了8种方法实现在多线程中让线程按顺序运行的方法，涉及到多线程中许多常用的方法，不止为了知道如何让线程按顺序运行，更是让读者对多线程的使用有更深刻的了解。使用的方法如下:

> [1] 使用线程的join方法
> [2] 使用主线程的join方法
> [3] 使用线程的wait方法
> [4] 使用线程的线程池方法
> [5] 使用线程的Condition(条件变量)方法
> [6] 使用线程的CountDownLatch(倒计数)方法
> [7] 使用线程的CyclicBarrier(回环栅栏)方法
> [8] 使用线程的Semaphore(信号量)方法

## 实现

**我们下面需要完成这样一个应用场景：**

1.早上；2.测试人员、产品经理、开发人员陆续的来公司上班；3.产品经理规划新需求；4.开发人员开发新需求功能；5.测试人员测试新功能。

规划需求，开发需求新功能，测试新功能是一个有顺序的，我们把thread1看做产品经理，thread2看做开发人员，thread3看做测试人员。

### 1.使用线程的join方法

**join():**是Theard的方法，作用是调用线程需等待该join()线程执行完成后，才能继续用下运行。

**应用场景：**当一个线程必须等待另一个线程执行完毕才能执行时可以使用join方法。

```java
package com.wwj.javabase.thread.order;

/**
 * @author wwj
 * 通过子程序join使线程按顺序执行
 */
public class ThreadJoinDemo {

    public static void main(String[] args) {
        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("产品经理规划新需求");
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    thread1.join();
                    System.out.println("开发人员开发新需求功能");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    thread2.join();
                    System.out.println("测试人员测试新功能");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        System.out.println("早上：");
        System.out.println("测试人员来上班了...");
        thread3.start();
        System.out.println("产品经理来上班了...");
        thread1.start();
        System.out.println("开发人员来上班了...");
        thread2.start();
    }
}
```

运行结果

> 早上：
> 测试人员来上班了…
> 产品经理来上班了…
> 开发人员来上班了…
> 产品经理规划新需求
> 开发人员开发新需求功能
> 测试人员测试新功能

### 2.使用主线程的join方法

这里是在主线程中使用join()来实现对线程的阻塞。

```java
package com.wwj.javabase.thread.order;

/**
 * @author wwj
 * 通过主程序join使线程按顺序执行
 */
public class ThreadMainJoinDemo {

    public static void main(String[] args) throws Exception {

        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("产品经理正在规划新需求...");
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("开发人员开发新需求功能");
            }
        });

        final Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("测试人员测试新功能");
            }
        });

        System.out.println("早上:");
        System.out.println("产品经理来上班了");
        System.out.println("测试人员来上班了");
        System.out.println("开发人员来上班了");
        thread1.start();
        //在父进程调用子进程的join()方法后，父进程需要等待子进程运行完再继续运行。
        System.out.println("开发人员和测试人员休息会...");
        thread1.join();
        System.out.println("产品经理新需求规划完成!");
        thread2.start();
        System.out.println("测试人员休息会...");
        thread2.join();
        thread3.start();
    }
}
```

运行结果

> 产品经理来上班了
> 测试人员来上班了
> 开发人员来上班了
> 开发人员和测试人员休息会…
> 产品经理正在规划新需求…
> 产品经理新需求规划完成!
> 测试人员休息会…
> 开发人员开发新需求功能
> 测试人员测试新功能

### 3.使用线程的wait方法

**wait():**是Object的方法，作用是让当前线程进入等待状态，同时，wait()也会让当前线程释放它所持有的锁。“直到其他线程调用此对象的 notify() 方法或 notifyAll() 方法”，当前线程被唤醒(进入“就绪状态”)

**notify()和notifyAll():**是Object的方法，作用则是唤醒当前对象上的等待线程；notify()是唤醒单个线程，而notifyAll()是唤醒所有的线程。

**wait(long timeout):**让当前线程处于“等待(阻塞)状态”，“直到其他线程调用此对象的notify()方法或 notifyAll() 方法，或者超过指定的时间量”，当前线程被唤醒(进入“就绪状态”)。

**应用场景：**Java实现生产者消费者的方式。

```java
package com.wwj.javabase.thread.order;

/**
 * @author wwj
 */
public class ThreadWaitDemo {

    private static Object myLock1 = new Object();
    private static Object myLock2 = new Object();

    /**
     * 为什么要加这两个标识状态?
     * 如果没有状态标识，当t1已经运行完了t2才运行，t2在等待t1唤醒导致t2永远处于等待状态
     */
    private static Boolean t1Run = false;
    private static Boolean t2Run = false;
    public static void main(String[] args) {

        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                synchronized (myLock1){
                    System.out.println("产品经理规划新需求...");
                    t1Run = true;
                    myLock1.notify();
                }
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                synchronized (myLock1){
                    try {
                        if(!t1Run){
                            System.out.println("开发人员先休息会...");
                            myLock1.wait();
                        }
                        synchronized (myLock2){
                            System.out.println("开发人员开发新需求功能");
                            myLock2.notify();
                        }
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        });

        Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                synchronized (myLock2){
                    try {
                        if(!t2Run){
                            System.out.println("测试人员先休息会...");
                            myLock2.wait();
                        }
                        System.out.println("测试人员测试新功能");
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        });

        System.out.println("早上：");
        System.out.println("测试人员来上班了...");
        thread3.start();
        System.out.println("产品经理来上班了...");
        thread1.start();
        System.out.println("开发人员来上班了...");
        thread2.start();
    }
}
```

运行结果:这里输出会有很多种顺序，主要是因为线程进入的顺序，造成锁住线程的顺序不一致。

> 早上：
> 测试人员来上班了…
> 产品经理来上班了…
> 开发人员来上班了…
> 测试人员先休息会…
> 产品经理规划新需求…
> 开发人员开发新需求功能
> 测试人员测试新功能

### 4.使用线程的线程池方法

JAVA通过Executors提供了四种线程池

- 单线程化线程池(newSingleThreadExecutor);
- 可控最大并发数线程池(newFixedThreadPool);
- 可回收缓存线程池(newCachedThreadPool);
- 支持定时与周期性任务的线程池(newScheduledThreadPool)。

**单线程化线程池(newSingleThreadExecutor):**优点，串行执行所有任务。

**submit()：**提交任务。

**shutdown()：**方法用来关闭线程池，拒绝新任务。

**应用场景:**串行执行所有任务。如果这个唯一的线程因为异常结束，那么会有一个新的线程来替代它。此线程池保证所有任务的执行顺序按照任务的提交顺序执行。

```java
package com.wwj.javabase.thread.order;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * @author wwj
 * 通过SingleThreadExecutor让线程按顺序执行
 */
public class ThreadPoolDemo {

    static ExecutorService executorService = Executors.newSingleThreadExecutor();

    public static void main(String[] args) throws Exception {

        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("产品经理规划新需求");
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("开发人员开发新需求功能");
            }
        });

        Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("测试人员测试新功能");
            }
        });

        System.out.println("早上：");
        System.out.println("产品经理来上班了");
        System.out.println("测试人员来上班了");
        System.out.println("开发人员来上班了");
        System.out.println("领导吩咐:");
        System.out.println("首先，产品经理规划新需求...");
        executorService.submit(thread1);
        System.out.println("然后，开发人员开发新需求功能...");
        executorService.submit(thread2);
        System.out.println("最后，测试人员测试新功能...");
        executorService.submit(thread3);
        executorService.shutdown();
    }
}
```

运行结果

> 早上：
> 产品经理来上班了
> 测试人员来上班了
> 开发人员来上班了
> 领导吩咐:
> 首先，产品经理规划新需求…
> 然后，开发人员开发新需求功能…
> 最后，测试人员测试新功能…
> 产品经理规划新需求
> 开发人员开发新需求功能
> 测试人员测试新功能

### 5.使用线程的Condition(条件变量)方法

**Condition（条件变量）:**通常与一个锁关联。需要在多个Contidion中共享一个锁时，可以传递一个Lock/RLock实例给构造方法，否则它将自己生成一个RLock实例。

- Condition中await()方法类似于Object类中的wait()方法。
- Condition中await(long time,TimeUnit unit)方法类似于Object类中的wait(long time)方法。
- Condition中signal()方法类似于Object类中的notify()方法。
- Condition中signalAll()方法类似于Object类中的notifyAll()方法。

**应用场景：**Condition是一个多线程间协调通信的工具类，使得某个，或者某些线程一起等待某个条件（Condition）,只有当该条件具备( signal 或者 signalAll方法被调用)时 ，这些等待线程才会被唤醒，从而重新争夺锁。

```java
package com.wwj.javabase.thread.order;

import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

/**
 * @author wwj
 * 使用Condition(条件变量)实现线程按顺序运行
 */
public class ThreadConditionDemo {

    private static Lock lock = new ReentrantLock();
    private static Condition condition1 = lock.newCondition();
    private static Condition condition2 = lock.newCondition();

    /**
     * 为什么要加这两个标识状态?
     * 如果没有状态标识，当t1已经运行完了t2才运行，t2在等待t1唤醒导致t2永远处于等待状态
     */
    private static Boolean t1Run = false;
    private static Boolean t2Run = false;

    public static void main(String[] args) {

        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                lock.lock();
                System.out.println("产品经理规划新需求");
                t1Run = true;
                condition1.signal();
                lock.unlock();
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                lock.lock();
                try {
                    if(!t1Run){
                        System.out.println("开发人员先休息会...");
                        condition1.await();
                    }
                    System.out.println("开发人员开发新需求功能");
                    t2Run = true;
                    condition2.signal();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                lock.unlock();
            }
        });

        Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                lock.lock();
                try {
                    if(!t2Run){
                        System.out.println("测试人员先休息会...");
                        condition2.await();
                    }
                    System.out.println("测试人员测试新功能");
                    lock.unlock();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        System.out.println("早上：");
        System.out.println("测试人员来上班了...");
        thread3.start();
        System.out.println("产品经理来上班了...");
        thread1.start();
        System.out.println("开发人员来上班了...");
        thread2.start();
    }
}
```

运行结果:这里输出会有很多种顺序，主要是因为线程进入的顺序，造成锁住线程的顺序不一致

> 早上：
> 测试人员来上班了…
> 产品经理来上班了…
> 开发人员来上班了…
> 测试人员先休息会…
> 产品经理规划新需求
> 开发人员开发新需求功能
> 测试人员测试新功能

### 6.使用线程的CountDownLatch（倒计数）方法

**CountDownLatch:**位于java.util.concurrent包下，利用它可以实现类似计数器的功能。

**应用场景:**比如有一个任务C，它要等待其他任务A,B执行完毕之后才能执行，此时就可以利用CountDownLatch来实现这种功能了。

```java
package com.wwj.javabase.thread.order;

import java.util.concurrent.CountDownLatch;

/**
 * @author wwj
 * 通过CountDownLatch（倒计数）使线程按顺序执行
 */
public class ThreadCountDownLatchDemo {

    /**
     * 用于判断线程一是否执行，倒计时设置为1，执行后减1
     */
    private static CountDownLatch c1 = new CountDownLatch(1);

    /**
     * 用于判断线程二是否执行，倒计时设置为1，执行后减1
     */
    private static CountDownLatch c2 = new CountDownLatch(1);

    public static void main(String[] args) {
        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("产品经理规划新需求");
                //对c1倒计时-1
                c1.countDown();
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    //等待c1倒计时，计时为0则往下运行
                    c1.await();
                    System.out.println("开发人员开发新需求功能");
                    //对c2倒计时-1
                    c2.countDown();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    //等待c2倒计时，计时为0则往下运行
                    c2.await();
                    System.out.println("测试人员测试新功能");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        System.out.println("早上：");
        System.out.println("测试人员来上班了...");
        thread3.start();
        System.out.println("产品经理来上班了...");
        thread1.start();
        System.out.println("开发人员来上班了...");
        thread2.start();
    }
}
```

运行结果

> 早上：
> 测试人员来上班了…
> 产品经理来上班了…
> 开发人员来上班了…
> 产品经理规划新需求
> 开发人员开发新需求功能
> 测试人员测试新功能

### 7.使用CyclicBarrier(回环栅栏)实现线程按顺序运行

**CyclicBarrier(回环栅栏):**通过它可以实现让一组线程等待至某个状态之后再全部同时执行。叫做回环是因为当所有等待线程都被释放以后，CyclicBarrier可以被重用。我们暂且把这个状态就叫做barrier，当调用await()方法之后，线程就处于barrier了。

**应用场景:**公司组织春游,等待所有的员工到达集合地点才能出发，每个人到达后进入barrier状态。都到达后，唤起大家一起出发去旅行。

```java
package com.wwj.javabase.thread.order;

import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;

/**
 * @author wwj
 * 使用CyclicBarrier(回环栅栏)实现线程按顺序运行
 */
public class CyclicBarrierDemo {

    static CyclicBarrier barrier1 = new CyclicBarrier(2);
    static CyclicBarrier barrier2 = new CyclicBarrier(2);

    public static void main(String[] args) {

        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    System.out.println("产品经理规划新需求");
                    //放开栅栏1
                    barrier1.await();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } catch (BrokenBarrierException e) {
                    e.printStackTrace();
                }
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    //放开栅栏1
                    barrier1.await();
                    System.out.println("开发人员开发新需求功能");
                    //放开栅栏2
                    barrier2.await();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } catch (BrokenBarrierException e) {
                    e.printStackTrace();
                }
            }
        });

        final Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    //放开栅栏2
                    barrier2.await();
                    System.out.println("测试人员测试新功能");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } catch (BrokenBarrierException e) {
                    e.printStackTrace();
                }
            }
        });

        System.out.println("早上：");
        System.out.println("测试人员来上班了...");
        thread3.start();
        System.out.println("产品经理来上班了...");
        thread1.start();
        System.out.println("开发人员来上班了...");
        thread2.start();
    }
}
```

运行结果

> 早上：
> 测试人员来上班了…
> 产品经理来上班了…
> 开发人员来上班了…
> 产品经理规划新需求
> 开发人员开发新需求功能
> 测试人员测试新功能

### 8.使用Sephmore(信号量)实现线程按顺序运行

**Sephmore(信号量):**Semaphore是一个计数信号量,从概念上将，Semaphore包含一组许可证,如果有需要的话，每个acquire()方法都会阻塞，直到获取一个可用的许可证,每个release()方法都会释放持有许可证的线程，并且归还Semaphore一个可用的许可证。然而，实际上并没有真实的许可证对象供线程使用，Semaphore只是对可用的数量进行管理维护。

**acquire():**当前线程尝试去阻塞的获取1个许可证,此过程是阻塞的,当前线程获取了1个可用的许可证，则会停止等待，继续执行。

**release():**当前线程释放1个可用的许可证。

**应用场景:**Semaphore可以用来做流量分流，特别是对公共资源有限的场景，比如数据库连接。假设有这个的需求，读取几万个文件的数据到数据库中，由于文件读取是IO密集型任务，可以启动几十个线程并发读取，但是数据库连接数只有10个，这时就必须控制最多只有10个线程能够拿到数据库连接进行操作。这个时候，就可以使用Semaphore做流量控制。

```java
package com.wwj.javabase.thread.order;

import java.util.concurrent.Semaphore;
/**
 * @author wwj
 * 使用Sephmore(信号量)实现线程按顺序运行
 */
public class SemaphoreDemo {
    private static Semaphore semaphore1 = new Semaphore(1);
    private static Semaphore semaphore2 = new Semaphore(1);
    public static void main(String[] args) {
        final Thread thread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("产品经理规划新需求");
                semaphore1.release();
            }
        });

        final Thread thread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    semaphore1.acquire();
                    System.out.println("开发人员开发新需求功能");
                    semaphore2.release();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        Thread thread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    semaphore2.acquire();
                    thread2.join();
                    semaphore2.release();
                    System.out.println("测试人员测试新功能");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        System.out.println("早上：");
        System.out.println("测试人员来上班了...");
        thread3.start();
        System.out.println("产品经理来上班了...");
        thread1.start();
        System.out.println("开发人员来上班了...");
        thread2.start();
    }
}
```

运行结果

> 早上：
> 测试人员来上班了…
> 产品经理来上班了…
> 开发人员来上班了…
> 产品经理规划新需求
> 开发人员开发新需求功能
> 测试人员测试新功能