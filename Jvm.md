## Java虚拟机简介

“Java虚拟机”可能指如下三个不同的东西

- 抽象规范
- 一个具体的实现
- 一个运行中的虚拟机实例

每个Java程序都运行在某个具体的Java虚拟机实现的实例上。一个Java虚拟机的实例负责运行一个Java程序，当启动一个Java程序的时候，一个Java虚拟机实例就诞生了，当程序关闭退出都时候，虚拟机实例也就随之消亡。



### 1. 线程介绍

**在Java虚拟机内部有两种线程：** 

- 守护线程 ：通常是由虚拟机自己使用，比如GC线程。但是，Java程序也可以把它自己创建的任何线程标记为守护线程（ public final void setDaemon(boolean on) 来设置，但必须在 start() 方法之前调用）。 
- 非守护线程 ：main方法执行的线程，我们通常也称为用户线程。 

> 只要有任何的非守护线程在运行，Java程序也会继续运行。当该程序中所有的非守护线程都终止时，虚拟机实例将自动退出（守护线程随JVM一同结束工作）。 

守护线程中不适合进行**IO**、计算等操作，因为守护线程是在所有的非守护线程退出后结束， 这样并不能判断守护线程是否完成了相应的操作，如果非守护线程退出后，还有大量的数据没来得及读写，这将造成很严重的后果。 

> web服务器中的Servlet，容器启动时后台初始化一个服务线程，即调度线程，负责处理http请求，然后每个请求过来调度线程从线程池中取出一个工作者线程来处理该请求，从而实现并发控制的目的。 

### 2. Java 虚拟机体系结构

![截屏2021-03-24 下午9.25.23.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616592335788-31d1f556-85d6-4b2b-804b-2b454d8e7866.png)

每个Java虚拟机都有一个类装载器子系统，根据给定的全限定名来装载类型。同样，每个Java虚拟机都有一个执行引擎，它负责执行那些包含在被装载类的方法中的指令。当Java虚拟机运行一个程序时，它需要内存来储存很多东西，如：字节码，从装载的class文件中得到的其他信息，程序创建的对象，传递给方法的参数，返回值，局部变量，以及运算的中间结果等。

### 3. 数据类型

**数据类型分为两种：** 

- 基本类型：基本类型的变量持有原始值。
- 引用类型：引用类型的变量持有引用值，引用值是指对某个对象的引用，而不是该对象本身。

![截屏2021-03-24 下午9.40.44.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616593253454-ccd9649e-c733-4831-88da-2a6dc1a277d8.png)

#### （1）基本类型：

- Java语言中的所有基本类型都是Java虚拟机中的基本类型。但boolean很特别，虽然Java虚拟机也把boolean看作基本类型，但指令集对boolean只有很悠闲的支持。当编译器把Java源代码编译成字节码对时候，它会用int或者byte来表示boolean。在操作的时候会用int，另外boolean数组是当作byte数组来进行访问的，但是在“堆”区，它也可以被表示为位域。
- Java虚拟机的基本类型的值域在任何地方都是一致的，比如：不管底层主机平台是什么，一个long在任何虚拟机中总是一个64位二进制补码表示的又复活整数。
- Java虚拟机中有一个值在内部使用的基本类型returnAddress，Java程序员不能使用这个类型。这个基本类型是用来实现Java程序中的finally子句。



#### （2）引用类型：

Java虚拟机中有三种引用类型，它们的值都是堆动态创建对象的引用：

- 类类型：类实例（对象）的引用。
- 接口类型：是对实现了该接口的某个类实例的引用。
- 数组类型：数组对象的引用，在Java虚拟机中数组是个真正的对象。

> 还有一个特殊的引用值--NULL，它表示引用变量没有引用任何对象。



## JVM 运行时数据区域

Java虚拟机在执行Java程序的过程中会把它所管理的内存划分为若干个不同的数据区域。这些区域有着各自的用途，以及创建和销毁的时间，有的区域随着虚拟机进程的启动而存在，有些区域则依赖用户线程的启动和结束而简历和销毁。

![20190508133439664.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616094738455-52e1c250-1e98-44a4-bbcd-5416ddf88e1b.png)

### 1. 程序计数器（Program Counter Register）

是一块较小的内存空间，它可以看作是当前线程所执行的字节码的信号指示器。在虚拟机的概念模型里（仅是概念模型，各自虚拟机可能会通过一些更高效的方式去实现），字节码解释器工作时就是通过改变这个计数器的数值来选取下一条索要执行的字节码指令，分支、循环、跳转、异常处理、线程恢复等基础功能都需要依赖这个计数器来完成。

由于Java虚拟机的多线程是通过线程轮流切换并分配处理器执行时间的方式来实现的，在任何一个确定的时刻，一个处理器（对于多核处理器来说是一个内核）都只会执行一条线程中的指令。因此，为了线程切换后能恢复到正确的执行位置，每条线程都需要有一个独立的程序计数器，各条线程之间计数器互不影响，独立存储，我们称这类内存区域为“线程**私有**”的内存。

如果线程正在执行的是一个Java方法，这个计数器记录的是正在执行的虚拟机字节码指令的地址；如果正在执行的是Native方法，这个计数器值则为空（Undefined）。此内存区域是唯一一个在Java虚拟机规范中没有规定任何OutOfMemoryError情况的区域。



### 2. Java虚拟机栈（JVM Stacks）

与程序计数器一样，Java虚拟机栈（Java Virtual Machine Stacks）也是线程**私有**的，它的生命周期与线程相同。虚拟机栈描述的是Java方法执行的内存模型：每个方法在执行的同时都会创建一个栈帧（Stack Frame）用于存储局部变量表、操作数栈、动态链接、方法出口等信息。每一个方法从调用直至执行完成的过程，就对应着一个栈帧在虚拟机栈中入栈到出栈的过程。

经常有人把Java内存区分为堆内存（Heap）和栈内存（Stack），这种分法比较粗糙，Java内存区域的划分实际上远比这复杂。这种划分方式的流行只能说明大多数程序员最关注的、与对象内存分配关系最密切的内存区域是这两块。其中所指的“堆”笔者在后面会专门讲述，而所指的“栈”就是现在讲的虚拟机栈，或者说是虚拟机栈中局部变量表部分。

局部变量表存放了编译期可知的各种基本数据类型（boolean、byte、char、short、int、float、long、double）、对象引用（reference类型，它不等同于对象本身，可能是一个指向对象起始地址的引用指针，也可能是指向一个代表对象的句柄或其他与此对象相关的位置）和returnAddress类型（指向了一条字节码指令的地址）。

其中64位长度的long和double类型的数据会占用2个局部变量空间（Slot），其余的数据类型只占用1个。局部变量表所需的内存空间在编译期间完成分配，当进入一个方法时，这个方法需要在帧中分配多大的局部变量空间是完全确定的，在方法运行期间不会改变局部变量表的大小。

在Java虚拟机规范中，对这个区域规定了两种异常状况：如果线程请求的栈深度大于虚拟机所允许的深度，将抛出StackOverflowError异常；如果虚拟机栈可以动态扩展（当前大部分的Java虚拟机都可动态扩展，只不过Java虚拟机规范中也允许固定长度的虚拟机栈），如果扩展时无法申请到足够的内存，就会抛出OutOfMemoryError异常。



> 栈帧是方法运行时的基础数据结构

![截屏2021-03-24 下午9.34.39.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616592898276-72772d90-ca81-467e-93ed-1045bd144521.png)

> \1. 这些内存区域是私有的，任何线程都不能访问另外一个线程的PC寄存器或Java栈。 
>
> \2. 图中是一个虚拟机实例的快照，它有三个线程正在执行。线程1和线程2都正在执行Java方法，而线程3在执行Native方法。 



### 3. 本地方法栈（Native Method Stacks）

本地方法栈***（Native Method Stack）***与虚拟机栈所发挥的作用是非常相似的，它们之间的区别不过是虚拟机栈为虚拟机执行Java方法***（也就是字节码）***服务，而本地方法栈则为虚拟机使用到的Native方法服务。在虚拟机规范中对本地方法栈中方法使用的语言、使用方式与数据结构并没有强制规定，因此具体的虚拟机可以自由实现它。甚至有的虚拟机***（譬如Sun HotSpot虚拟机）***直接就把本地方法栈和虚拟机栈合二为一。与虚拟机栈一样，本地方法栈区域也会抛出***StackOverflowError***和***OutOfMemoryError***异常。



### 4. Java堆

对于大多数应用来说，Java堆（Java Heap）是Java虚拟机所管理的内存中最大的一块。Java堆是被所有线程共享的一块内存区域，在虚拟机启动时创建。此内存区域的唯一目的就是存放对象实例，几乎所有的对象实例都在这里分配内存。这一点在Java虚拟机规范中的描述是：所有的对象实例以及数组都要在堆上分配[1]，但是随着JIT编译器的发展与逃逸分析技术逐渐成熟，栈上分配、标量替换[2]优化技术将会导致一些微妙的变化发生，所有的对象都分配在堆上也渐渐变得不是那么“绝对”了。

Java堆是垃圾收集器管理的主要区域，因此很多时候也被称做“GC堆”（Garbage Collected Heap，幸好国内没翻译成“垃圾堆”）。从内存回收的角度来看，由于现在收集器基本都采用分代收集算法，所以Java堆中还可以细分为：新生代和老年代；再细致一点的有Eden空间、From Survivor空间、To Survivor空间等。从内存分配的角度来看，线程共享的Java堆中可能划分出多个线程私有的分配缓冲区（Thread Local Allocation Buffer,TLAB）。不过无论如何划分，都与存放内容无关，无论哪个区域，存储的都仍然是对象实例，进一步划分的目的是对象实例，进一步划分的目的是为了更好地回收内存，或者更快地分配内存。在本章中，我们仅仅针对内存区域的作用进行讨论，Java堆中的上述各个区域的分配、回收等细节将是第3章的主题。

根据Java虚拟机规范的规定，Java堆可以处于物理上不连续的内存空间中，只要逻辑上是连续的即可，就像我们的磁盘空间一样。在实现时，既可以实现成固定大小的，也可以是可扩展的，不过当前主流的虚拟机都是按照可扩展来实现的（通过-Xmx和-Xms控制）。如果在堆中没有内存完成实例分配，并且堆也无法再扩展时，将会抛出OutOfMemoryError异常。



### 5. 方法区

方法区（Method Area）与Java堆一样，是各个线程共享的内存区域，它用于存储已被虚拟机加载的类信息、常量、静态变量、即时编译器编译后的代码等数据。虽然Java虚拟机规范把方法区描述为堆的一个逻辑部分，但是它却有一个别名叫做Non-Heap（非堆），目的应该是与Java堆区分开来。

对于习惯在HotSpot虚拟机上开发、部署程序的开发者来说，很多人都更愿意把方法区称为“永久代”（Permanent Generation），本质上两者并不等价，仅仅是因为HotSpot虚拟机的设计团队选择把GC分代收集扩展至方法区，或者说使用永久代来实现方法区而已，这样HotSpot的垃圾收集器可以像管理Java堆一样管理这部分内存，能够省去专门为方法区编写内存管理代码的工作。对于其他虚拟机（如BEA JRockit、IBM J9等）来说是不存在永久代的概念的。原则上，如何实现方法区属于虚拟机实现细节，不受虚拟机规范约束，但使用永久代来实现方法区，现在看来并不是一个好主意，因为这样更容易遇到内存溢出问题（永久代有-XX:MaxPermSize的上限，J9和JRockit只要没有触碰到进程可用内存的上限，例如32位系统中的4GB，就不会出现问题），而且有极少数方法（例如String.intern()）会因这个原因导致不同虚拟机下有不同的表现。因此，对于HotSpot虚拟机，根据官方发布的路线图信息，现在也有放弃永久代并逐步改为采用Native Memory来实现方法区的规划了[1]，在目前已经发布的JDK 1.7的HotSpot中，已经把原本放在永久代的字符串常量池移出。

Java虚拟机规范对方法区的限制非常宽松，除了和Java堆一样不需要连续的内存和可以选择固定大小或者可扩展外，还可以选择不实现垃圾收集。相对而言，垃圾收集行为在这个区域是比较少出现的，但并非数据进入了方法区就如永久代的名字一样“永久”存在了。这区域的内存回收目标主要是针对常量池的回收和对类型的卸载，一般来说，这个区域的回收“成绩”比较难以令人满意，尤其是类型的卸载，条件相当苛刻，但是这部分区域的回收确实是必要的。在Sun公司的BUG列表中，曾出现过的若干个严重的BUG就是由于低版本的HotSpot虚拟机对此区域未完全回收而导致内存泄漏。

根据Java虚拟机规范的规定，当方法区无法满足内存分配需求时，将抛出OutOfMemoryError异常。



### 6. 运行时常量池

运行时常量池（Runtime Constant Pool）是方法区的一部分。Class文件中除了有类的版本、字段、方法、接口等描述信息外，还有一项信息是常量池（Constant Pool Table），用于存放编译期生成的各种字面量和符号引用，这部分内容将在类加载后进入方法区的运行时常量池中存放。

Java虚拟机对Class文件每一部分（自然也包括常量池）的格式都有严格规定，每一个字节用于存储哪种数据都必须符合规范上的要求才会被虚拟机认可、装载和执行，但对于运行时常量池，Java虚拟机规范没有做任何细节的要求，不同的提供商实现的虚拟机可以按照自己的需要来实现这个内存区域。不过，一般来说，除了保存Class文件中描述的符号引用外，还会把翻译出来的直接引用也存储在运行时常量池中[1]。

运行时常量池相对于Class文件常量池的另外一个重要特征是具备动态性，Java语言并不要求常量一定只有编译期才能产生，也就是并非预置入Class文件中常量池的内容才能进入方法区运行时常量池，运行期间也可能将新的常量放入池中，这种特性被开发人员利用得比较多的便是String类的intern()方法。

既然运行时常量池是方法区的一部分，自然受到方法区内存的限制，当常量池无法再申请到内存时会抛出OutOfMemoryError异常。



### 7. 直接内存

直接内存（Direct Memory）并不是虚拟机运行时数据区的一部分，也不是Java虚拟机规范中定义的内存区域。但是这部分内存也被频繁地使用，而且也可能导致OutOfMemoryError异常出现，所以我们放到这里一起讲解。

在JDK 1.4中新加入了***NIO（New Input/Output）***类，引入了一种基于通道（Channel）与缓冲区（Buffer）的I/O方式，它可以使用Native函数库直接分配堆外内存，然后通过一个存储在Java堆中的***DirectByteBuffer***对象作为这块内存的引用进行操作。这样能在一些场景中显著提高性能，因为避免了在Java堆和Native堆中来回复制数据。

显然，本机直接内存的分配不会受到Java堆大小的限制，但是，既然是内存，肯定还是会受到本机总内存（包括RAM以及SWAP区或者分页文件）大小以及处理器寻址空间的限制。服务器管理员在配置虚拟机参数时，会根据实际内存设置-Xmx等参数信息，但经常忽略直接内存，使得各个内存区域总和大于物理内存限制（包括物理的和操作系统级的限制），从而导致动态扩展时出现***OutOfMemoryError***异常。





## 垃圾收集器于内存分配策略

### 1. 简述

垃圾收集（Garbage Collection，GC），大部分人把这项技术当作Java语言伴生产物。事实上，GC的历史比Java更久远，早在1960年人们就思考GC需要完成的三件事情：

- 哪些内存需要回收？
- 什么时候回收？
- 如何回收？

### 2. 怎么判断对象“死去”

在堆中存放着Java世界中几乎所有的对象实例，垃圾收集器在堆堆进行回收钱，第一件事就是判断哪些对象还“存活”，哪些已经“死去”。

#### (1) 引用计数法

很多教科书判断对象是否存活的方法如下：给对象中添加一个引用计数器，每当有一个地方引用它，计数器的数值就会增加1；当引用失效时，计数器的数值就会减1；任何时刻计数器为0时的对象就是不可能再被使用的。

引用计数法实现简单，判定效率也很高，在大部分条件下都是不错的算法，但是很少会有主流的Java虚拟机使用它来管理内存，**原因是它很难解决对象之间相互循环引用的问题****。**

#### (2) 可达性分析法

这个算法的基本思路就是通过一系列的称为“GC Roots”的对象作为起始点，从这些节点开始向下搜索，搜索所走过的路径称为引用链（Reference Chain），**当一个对象到GC Roots没有任何引用链项链时（即改对象不可达时），则证明改对象时不可用的**。![src=http___p3-juejin.byteimg.com_tos-cn-i-k3u1fbpfcp_4e4aa547947846f19524318afe258745_tplv-k3u1fbpfcp-zoom-1.image&refer=http___p3-juejin.byteimg.jpeg](https://cdn.nlark.com/yuque/0/2021/jpeg/12840058/1616099967368-a9fc949d-12a0-42dd-a2f2-97bd2627e6b7.jpeg)

**在Java中，可作为GC Roots的对象包含：**

- - - 虚拟机栈中引用的对象
    - 方法区中类静态属性引用对象
    - 方法区中常量引用对象
    - 本地方法栈中JNI（Native方法）引用对象



### 3. 回收方法区

   永久代的垃圾收集主要回收两部分内容：废弃常量和无用的类。回收废弃常量与回收Java堆中的对象非常类似。以常量池中字面量的回收为例，假如一个字符串"abc"已经进入了常量池中，但是当前系统没有任何一个String对象是叫做"abc"的，换句话说，就是没有任何String对象引用常量池中的"abc"常量，也没有其他地方引用了这个字面量，如果这时发生内存回收，而且必要的话，这个"abc"常量就会被系统清理出常量池。常量池中的其他类（接口）、方法、字段的符号引用也与此类似。



### 4. 垃圾收集算法

#### (1) 标记-清除算法

![截屏2021-03-19 下午3.18.01.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616138367387-21baff2b-68e7-4583-9bdf-56b828c06e2b.png?x-oss-process=image%2Fresize%2Cw_1500)

最基础的收集算法是“标记-清除”（Mark-Sweep）算法，如同它的名字一样，算法分为“标记”和“清除”两个阶段：首先标记出所有需要回收的对象，在标记完成后统一回收所有被标记的对象，它的标记过程其实在前一节讲述对象标记判定时已经介绍过了。之所以说它是最基础的收集算法，是因为后续的收集算法都是基于这种思路并对其不足进行改进而得到的。它的主要不足有两个：一个是效率问题，标记和清除两个过程的效率都不高；另一个是空间问题，标记清除之后会产生大量不连续的内存碎片，空间碎片太多可能会导致以后在程序运行过程中需要分配较大对象时，无法找到足够的连续内存而不得不提前触发另一次垃圾收集动作。



#### (2) 复制算法

![截屏2021-03-19 下午3.18.17.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616138429675-20836c41-ec5e-47b9-bf2d-f47585cacd0b.png?x-oss-process=image%2Fresize%2Cw_1500)

为了解决效率问题，一种称为“复制”（Copying）的收集算法出现了，它将可用内存按容量划分为大小相等的两块，每次只使用其中的一块。当这一块的内存用完了，就将还存活着的对象复制到另外一块上面，然后再把已使用过的内存空间一次清理掉。这样使得每次都是对整个半区进行内存回收，内存分配时也就不用考虑内存碎片等复杂情况，只要移动堆顶指针，按顺序分配内存即可，实现简单，运行高效。只是这种算法的代价是将内存缩小为了原来的一半，未免太高了一点。

\##现在的商业虚拟机都采用这种收集算法来回收新生代，新生代中的对象98%是“朝生夕死”的，所以并不需要按照1:1的比例来划分内存空间，而是将内存分为一块较大的Eden空间和两块较小的Survivor空间，每次使用Eden和其中一块Survivor。当回收时，将Eden和Survivor中还存活着的对象一次性地复制到另外一块Survivor空间上，最后清理掉Eden和刚才用过的Survivor空间。HotSpot虚拟机默认Eden和Survivor的大小比例是8:1，也就是每次新生代中可用内存空间为整个新生代容量的90%（80%+10%），只有10%的内存会被“浪费”。当然，98%的对象可回收只是一般场景下的数据，我们没有办法保证每次回收都只有不多于10%的对象存活，当Survivor空间不够用时，需要依赖其他内存（这里指老年代）进行分配担保（Handle Promotion）。



#### (3) 标记-整理算法

![截屏2021-03-19 下午3.57.11.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616140641127-061594e1-754a-494d-8722-86c2ccdaf357.png?x-oss-process=image%2Fresize%2Cw_1500)

复制收集算法在对象存活率较高时就要进行较多的复制操作，效率将会变低。更关键的是，如果不想浪费50%的空间，就需要有额外的空间进行分配担保，以应对被使用的内存中所有对象都100%存活的极端情况，所以在老年代一般不能直接选用这种算法。

根据老年代的特点，有人提出了另外一种“标记-整理”（Mark-Compact）算法，标记过程仍然与“标记-清除”算法一样，但后续步骤不是直接对可回收对象进行清理，而是让所有存活的对象都向一端移动，然后直接清理掉端边界以外的内存。



#### (4) 分代收集算法

当前商业虚拟机的垃圾收集都采用“分代收集”（Generational Collection）算法，这种算法并没有什么新的思想，只是根据对象存活周期的不同将内存划分为几块。一般是把Java堆分为新生代和老年代，这样就可以根据各个年代的特点采用最适当的收集算法。在新生代中，每次垃圾收集时都发现有大批对象死去，只有少量存活，那就选用复制算法，只需要付出少量存活对象的复制成本就可以完成收集。而老年代中因为对象存活率高、没有额外空间对它进行分配担保，就必须使用“标记—清理”或者“标记—整理”算法来进行回收。



### 5. HotSpot的算法实现

#### (1) 枚举根节点

从可达性分析中从GC Roots节点找引用链这个操作为例，可作为GC Roots的节点主要在全局性的引用与执行上下文中，现在很多应用仅仅方法区就有数百兆，如果要逐个检查这里面的引用，那么必然会消耗很多时间。

可达性分析对执行时间的敏感还体现在GC停顿上，因为这项分析工作必须在一个能确保一致性的快照中进行——这里“一致性”的意思是指在整个分析期间整个执行系统看起来就像被冻结在某个时间点上，不可以出现分析过程中对象引用关系还在不断变化的情况，该点不满足的话分析结果准确性就无法得到保证。这点是导致GC进行时必须停顿所有Java执行线程（Sun将这件事情称为"Stop The World"）的其中一个重要原因，即使是在号称（几乎）不会发生停顿的CMS收集器中，枚举根节点时也是必须要停顿的。

由于目前的主流Java虚拟机使用的都是准确式GC（这个概念在第1章介绍Exact VM对Classic VM的改进时讲过），所以当执行系统停顿下来后，并不需要一个不漏地检查完所有执行上下文和全局的引用位置，虚拟机应当是有办法直接得知哪些地方存放着对象引用。在HotSpot的实现中，是使用一组称为OopMap的数据结构来达到这个目的的，在类加载完成的时候，HotSpot就把对象内什么偏移量上是什么类型的数据计算出来，在JIT编译过程中，也会在特定的位置记录下栈和寄存器中哪些位置是引用。这样，GC在扫描时就可以直接得知这些信息了。下面的代码清单3-3是HotSpot Client VM生成的一段String.hashCode()方法的本地代码，可以看到在0x026eb7a9处的call指令有OopMap记录，它指明了EBX寄存器和栈中偏移量为16的内存区域中各有一个普通对象指针（Ordinary Object Pointer）的引用，有效范围为从call指令开始直到0x026eb730（指令流的起始位置）+142（OopMap记录的偏移量）=0x026eb7be，即hlt指令为止。



#### (2) 安全点

在OopMap的协助下，HotSpot可以快速且准确地完成GC Roots枚举，但一个很现实的问题随之而来：可能导致引用关系变化，或者说OopMap内容变化的指令非常多，如果为每一条指令都生成对应的OopMap，那将会需要大量的额外空间，这样GC的空间成本将会变得很高。

实际上，HotSpot也的确没有为每条指令都生成OopMap，前面已经提到，只是在“特定的位置”记录了这些信息，这些位置称为安全点（Safepoint），即程序执行时并非在所有地方都能停顿下来开始GC，只有在到达安全点时才能暂停。Safepoint的选定既不能太少以致于让GC等待时间太长，也不能过于频繁以致于过分增大运行时的负荷。所以，安全点的选定基本上是以程序“是否具有让程序长时间执行的特征”为标准进行选定的——因为每条指令执行的时间都非常短暂，程序不太可能因为指令流长度太长这个原因而过长时间运行，“长时间执行”的最明显特征就是指令序列复用，例如方法调用、循环跳转、异常跳转等，所以具有这些功能的指令才会产生Safepoint。

对于Safepoint，另一个需要考虑的问题是如何在GC发生时让所有线程（这里不包括执行JNI调用的线程）都“跑”到最近的安全点上再停顿下来。这里有两种方案可供选择：抢先式中断（Preemptive Suspension）和主动式中断（Voluntary Suspension），其中抢先式中断不需要线程的执行代码主动去配合，在GC发生时，首先把所有线程全部中断，如果发现有线程中断的地方不在安全点上，就恢复线程，让它“跑”到安全点上。现在几乎没有虚拟机实现采用抢先式中断来暂停线程从而响应GC事件。

而主动式中断的思想是当GC需要中断线程的时候，不直接对线程操作，仅仅简单地设置一个标志，各个线程执行时主动去轮询这个标志，发现中断标志为真时就自己中断挂起。轮询标志的地方和安全点是重合的，另外再加上创建对象需要分配内存的地方。下面代码清单3-4中的test指令是HotSpot生成的轮询指令，当需要暂停线程时，虚拟机把0x160100的内存页设置为不可读，线程执行到test指令时就会产生一个自陷异常信号，在预先注册的异常处理器中暂停线程实现等待，这样一条汇编指令便完成安全点轮询和触发线程中断。



#### (3) 安全区域

使用Safepoint似乎已经完美地解决了如何进入GC的问题，但实际情况却并不一定。Safepoint机制保证了程序执行时，在不太长的时间内就会遇到可进入GC的Safepoint。但是，程序“不执行”的时候呢？所谓的程序不执行就是没有分配CPU时间，典型的例子就是线程处于Sleep状态或者Blocked状态，这时候线程无法响应JVM的中断请求，“走”到安全的地方去中断挂起，JVM也显然不太可能等待线程重新被分配CPU时间。对于这种情况，就需要安全区域（Safe Region）来解决。

安全区域是指在一段代码片段之中，引用关系不会发生变化。在这个区域中的任意地方开始GC都是安全的。我们也可以把Safe Region看做是被扩展了的Safepoint。

在线程执行到Safe Region中的代码时，首先标识自己已经进入了Safe Region，那样，当在这段时间里JVM要发起GC时，就不用管标识自己为Safe Region状态的线程了。在线程要离开Safe Region时，它要检查系统是否已经完成了根节点枚举（或者是整个GC过程），如果完成了，那线程就继续执行，否则它就必须等待直到收到可以安全离开Safe Region的信号为止。



### 6. 垃圾收集器

垃圾收集器就是内存回收的具体实现，Java虚拟机规范中对垃圾收集器应该如何实现并没有任何规定，在此只讨论上用的G1收集器。

![截屏2021-03-19 下午4.48.15.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616143712225-f70c5ae3-8282-48cf-b288-97634bd7d327.png?x-oss-process=image%2Fresize%2Cw_1500)

上图展示了7种作用于不同分代的收集器，如果两个收集器之间存在连线，就说明它们可以搭配使用。虚拟机所处的区域，则表示它是属于新生代收集器还是老年代收集器。



#### (1) Serial收集器

最基本的、发展历史最悠久的收集器，是一个单线程收集器，但它的“单线程”的意义并不仅仅说明它只会用一个CPU活着一条收集线程去完成垃圾收集工作，更重要的是它在进行垃圾收集时。必须暂停其他所有工作的工作线程，直到它收集结束。![截屏2021-03-19 下午5.31.39.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616146311010-c1348390-a7f1-485d-bff8-da97bc6cf97d.png?x-oss-process=image%2Fresize%2Cw_1500)  

到目前为止，**Serial收集器仍然是虚拟机运行在Client模式下的默认新生代收集器**，有着优于其他收集器的地方：简单而高效。



#### (2) ParNew收集器

ParNew收集器其实就是Serial收集器的多线程版本，除了使用多条线线程进行垃圾收集之外，其余行为包括Serial收集器可用的所有控制参数***(例如：-XX:SurvivorRatio、-XX:PretenureSizeThreshold、-XX:HandlePromotonFailure等)****、收集算法、Stop The World、对象分配规则、回收策略等与Serial完全一致，实现上也共用了相当多的代码。*

*![截屏2021-03-19 下午5.41.41.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616146937739-3ddfc314-b572-40b7-86a3-d5fc4826daf8.png?x-oss-process=image%2Fresize%2Cw_1500)*  

*ParNew收集器除了多线程收集外，其他没有太多的创新之处。*

*
*

#### (3) Parallel Scavenge收集器

Parallel Scavenge收集器是一个新生代收集器，是用复制算法的收集器，又是并行的多线程收集器。Parallel Scavenge收集器的目标是达到一个可控制的吞吐量(**运行用户代码时间/(运行用户代码时间+垃圾收集时间)**)。

Parallel Scavenge收集器提供了两个参数用于精确控制吞吐量，分别是控制最大垃圾收集停顿时间的*XX:MaxGCPauseMillis*参数以及直接设置吞吐量大小的*-XX:GCTimeRatio*。



#### (4) Serial Old收集器

Serial Old是Serial收集器的老年代版本，依旧是一个单线程收集器，使用“标记-整理”算法。这个收集器的主要意义是给Client模式下的虚拟机使用。

**如果在Server模式下，还有了两个大用途：**

- - 在JDK 1.5前版本中与Parallel Scavenge收集器搭配使用
  - 作为CMS收集器的后备预案，在并发收集发生*Concurrent Mode Failure*时使用



#### (5) Parallel Old收集器

Parallel Old是Parallel Scavenge收集器的老年代版本，使用多线程和“标记-整理”算法。

![截屏2021-03-19 下午6.09.52.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616148605319-4bfc0788-e065-4052-b9fb-4990b8f3af52.png?x-oss-process=image%2Fresize%2Cw_1500)

#### (6) CMS收集器

CMS（*Concurrent Mark Sweep*）一种以获取最短回收停顿时间为目标的收集器。

一共包括了四个步骤：

- - - 初始标记（CMS initial mark）
    - 并发标记（CMS concurrent mark）
    - 重新标记（CMS remark）
    - 并发清除（CMS concurrent sweep）

![截屏2021-03-19 下午6.15.17.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616148942272-5d57e324-48f3-4686-8649-420c97d85581.png?x-oss-process=image%2Fresize%2Cw_1500)

#### (7) G1收集器

是一款面向服务端应用的垃圾收集器，它被赋予未来可以替换掉CMS收集器。

与GC收集器相比，具备了以下特点：

- - - 并行与并发
    - 分代收集
    - 空间整合
    - 可预测的停顿

收集流程可分为以下几个步骤：

- - - 初始标记（Initial Marking）
    - 并发标记（Concurrent Marking）
    - 最终标记（Final Marking）
    - 筛选回收（Live Data Counting and Evacuation![截屏2021-03-19 下午6.29.19.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616149768889-3958d240-8ae8-4966-9173-ef29c1aa4d40.png?x-oss-process=image%2Fresize%2Cw_1500)



### 7. 分配与回收策略

#### (1) 对象优先在Eden分配

对象在新生代Eden区中分配，当Eden区没有足够空间进行分配时，虚拟机将发起一次Minor GC。

#### (2) 大对象直接进入老年代

需要大量连续内存空间的对象(例如byte[]数组)，经常出现大对象容易导致内存还有不少空间时就提前触发垃圾收集以获取足够的连续空间来“安置”它们。

#### (3) 长期存活的对象将进入老年代

虚拟机采用了分代收集的思想管理内存，那么内存回收的时候就必须能识别哪些对象应该放在新生代，哪些对象应该放在老年代中，为了做到这一点，虚拟机给每个对象制定了一个年龄计数器。如果对象在Eden出生并经过第一次Minor GC后容然存活，并且能被Survivor容纳，将被移动到Survivor空间中，并且设置对象年龄为1。对象在Survivor区中每熬过一次Minor GC，年龄加1，当年龄增加到一定程度时(默认为15)，就会被晋升到老年代中。

#### (4) 动态对象年龄判定

为了更好地适应不同程序的内存情况，虚拟机并不是永远地要求对象必须达到MaxTenuringThreshold才能晋升到老年代，如果在Survivor空间中相同年龄所有对象大小的综合大于Survivor空间的一半，年龄大于或等于该年龄的对象就可以直接进入老年代。

#### (5) 空间分配担保

在发生Minor GC之前，虚拟机会先检查老年代最大可用的连续空间是否大于新生代所有对象的总空间，如果条件成立，那么Minor GC可以确保时安全的，如果不成立，虚拟机会查看HandlePromotionFailure设置的值是否允许担保失败，如果允许，那么会继续检查老年代最大可用的连续空间是否大雨历次晋升到老年代对象的平均大小，如果大于，将尝试进行一次Minor GC；如果小于或者不允许冒险，那么要进行一次Full GC。



## Java内存模型和线程

由于计算机的存储设备和处理器的运算速度有几个数量级的差距，所以现代计算机系统不得不加入一层读写速度尽可能接近处理器处理速度的高速缓存(Cache)来作为内存和处理器之间的缓冲：将运算需要用到的数据复制到缓存中，让运算尽可能快，当运算结束后再从缓存同步到内存中，这样处理器就不需要等待内存缓慢读写了。

和高速缓存的交互很好地解决了处理器与内存的速度矛盾，同时也引入了缓存一致性的问题。在多处理器系统中，每个处理器都有自己的高速缓存，它们又共享同一个主内存。当多个处理器的运算任务都设计同一块主内存区域时，姜昆导致各自的缓存数据不一致，如果真的发生了才情况，那同步回到主内存时以谁为准。为了解决这个问题需要处理器在访问缓存的时候遵循一些协议，这类协议有：MSI、MESI、MOSI、Synapse、Firefly和Dragon Protocol。

内存模型可以理解为在以上的操作写一下，对特定的内存或高速缓存进行读写访问的过程抽象。不同架构的物理机器可以拥有不一样的内存模型，Java也有着自己的内存模型。

![截屏2021-03-19 下午6.57.14.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616151443516-02d2584e-85ba-4004-ae87-e4d0699dfaa3.png?x-oss-process=image%2Fresize%2Cw_1500)

**处理器、高速缓存、主存之间的交互关系**

**
**

### 1. Java内存模型

#### (1) 主内存与工作内存

Java内存模型的主要目标是定义程序中各个变量的访问规则，就是在虚拟机中将变量存储到内存和从内存中取出变量这样的底层细节。此处的变量包括了实例字段、静态字段和构成数组对象的元素，但不包括局部变量与方法参数，后者是线程私有的。Java内存模型没有限制执行引擎用处理器的特定寄存器或高速缓存和主存进行交互，也没有限制编译器进行调整代码执行顺序这类优化措施。

规定了所有的变量都存储在主存中，每条线程还有自己的工作内存，线程的工作内存中保存了被该线程使用到的变量的主存副本拷贝，线程对变量的所有操作都必须在工作内存中进行，而不能直接读写主存中的变量。不同的线程之间无法直接访问对方工作内存中的变量，线程间变量值的传递需要通过主存完成，线程、主存、工作内存三者交互关系如下图。

![截屏2021-03-19 下午7.07.51.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616152084874-bbbca5ab-d2e5-4a68-a2af-f05c8c4b0efa.png?x-oss-process=image%2Fresize%2Cw_1500)

#### (2) 内存之间的交互操作

Java内存模型定义了8种交互操作来完成变量从主存拷贝到工作内存，从工作内存同步回主存的实现细节。

- - lock（锁定）：作用于主存，它把一个变量标识为一条线程独占的状态。
  - unlock（解锁）：作用于主存，它把一个处于锁定状态的变量释放出来，释放后的变量才可以被其他线程锁定。
  - read（读取）：作用于主存，它把一个变量的值从主内存传输到线程的工作内存中，以便随后的load动作使用。
  - load（载入）：作用于工作内存，它把read操作从主内存中得到的变量值放入工作内存的变量副本中。
  - use（使用）：作用于工作内存，它把工作内存中一个变量的值传递给执行引擎，每当虚拟机遇到一个需要使用到变量的值的字节码指令时将会执行这个操作。
  - assign（赋值）：作用于工作内存，它把一个从执行引擎接收到的值赋给工作内存的变量，每当虚拟机遇到一个给变量赋值的字节码指令时执行这个操作。
  - store（存储）：作用于工作内存，它把工作内存中一个变量的值传送到主内存中，以便随后的write操作使用。
  - write（写入）：作用于主内存，它把store操作从工作内存中得到的变量的值放入主内存的变量中。



**另外：**

- - **不允许read和load、store和write操作，即不允许一个变量从主存读取但工作内存不接受，或者从工作内存发起回写但主存不接受。**
  - **不允许一个线程丢弃它最近的assign操作，即变量在工作内存改变了后必须同步回主存。**
  - 不允许一个线程无原因地把数据从线程的工作内存同步回主存。
  - **一个新的变量职能在主存中“诞生”，不允许在工作内存中直接使用(load、assign)一个没有被初始化的变量。**
  - **一个变量在同一个时刻只允许一条线程对其进行lock操作，但lock操作可以被同一条线程重复执行多次，多次执行lock后，只有执行相同次数的unlock才可以被解锁。**
  - **对一个变量执行lock操作，会清空工作内存中此变量的值，在执行引擎使用这个变量前，需要重新执行load或者assign操作初始化。**
  - **如果变量事先没有被lock操作锁定，那就不允许对它执行unlock操作，也不允许区unlock一个呗其他线程所定的变量。**
  - **对一个变量执行unlock操作前，必须同步回主内存中(store、write)**

**
**

### 2. 多线程

#### (1) volatile关键字

volatile关键字可以说是Java虚拟机提供的最轻量级的同步机制，但是它并不容易去理解，甚至于很多开发者都不回去用它，遇到需要多线程数据竞争问题的时候一律使用synchronized来进行同步访问。

当一个变量被定义为volatile后，它将具有两种特性，第一是保证此变量对所有线程的可见性，第二是非原子性。



### 3. 原子性、可见性与有序性

#### (1) 原子性(Atomicity): 

**原子性是指****一个操作是不可中断的，要么全部执行成功要么全部执行失败，有着“同生共死”的感觉****。**

#### (2) 可见性

**可见性是指当一个线程修改了共享变量后，其他线程能够立即得知这个修改。**

通过之前对synchronzed内存语义进行了分析，当线程获取锁时会从主内存中获取共享变量的最新值，释放锁的时候会将共享变量同步到主内存中。从而，synchronized具有可见性。

同样的在volatile分析中，会通过在指令中添加lock指令，以实现内存可见性。因此, volatile具有可见性。

#### (3) 有序性

synchronized语义表示锁在同一时刻只能由一个线程进行获取，当锁被占用后，其他线程只能等待。因此，synchronized语义就要求线程在访问读写共享变量时只能“串行”执行，因此**synchronized具有有序性**。

**如果在本线程内观察，所有的操作都是有序的；如果在一个线程观察另一个线程，所有的操作都是无序的**。



## 类加载机制

### 1. 类加载过程

**分为五个过程：**

- 加载

- - 将外部的class文件加载到Java虚拟机中

- 验证

- - 确保加载尽量的class文件包含信息符合Java虚拟机的要求

- 准备

- - 为类变量分配内存

- 解析

- - 将常量池的符号引用，转换为直接引用

- 初始化

- - 初始化类变量和静态语句块

上述加载、验证、准备、初始化都是按照顺序进行的，但解析不一定，有些情况是在初始化之后再开始的。



### 2. 初始化但时机

Java虚拟机规定了下面物种情况下必须进行初始化

- 遇到new、getStatic、putStatic、invokeStatic，即new关键字实例化对象，读取或设置一个类的静态字段，调用一个类的静态方法。
- 使用reflect包的方法对垒进行反射调用
- 初始化一个类的时候，如果其父类还未初始化时，先触发其父类的初始化

- 虚拟机启动时，用户指定的主类，虚拟机会先初始化这个类
- 当使用jdk1.7动态语言支持，当methodHandler实例最后的解析结果：REF_getStatic,REF_putStatic,REF_invokestatic的方法句柄时，如果对应的类没有被加载过。则进行加载。



上面五类成为对类的主动引用，其他的都称为的类的被动引用，不会触发初始化。



被动初始化

- 通过子类调用父类的静态字段，子类不初始化
- 接口初始化是，并不要求其父类必须全部初始化，除非用到父类的静态字段



### 3. 加载过程

在加载过程中，主要负责下面三件事

- 通过一个类的全限定的类名来获得此类的二进制字节流(未指明怎么获取，从哪里获取)
- 将这个字节流所代表的静态存储结构转化为方法区运行时结构数据
- 在内存中生成代表该类的class文件。

对于数组类而言，它是直接由java虚拟机直接创建。一个数组创建遵循以下规则

- 如果数组的组件类型是引用类型，那就递归加载这个组件类型。
- 如果数组的组件类型不是引用类型，java虚拟机将数组标记为引导类加载器相关
- 数组可见性与它的组件类型一致



过程：

1. 加载：查找并加载二进制数据（Class文件）

1. 1. |_方法区：类的信息
   2. |_堆：Class文件对应的实例

1. 验证：确保加载的类信息是正确的
2. 准备：为类的静态变量进行初始化，分配空间并赋初值
3. 解析：是将符号应用转换为直接引用，例如a="10"这样的变量转化为内存地址
4. 初始化：JVM对类进行初始化，对静态变量赋正确值

1. 1. |_静态代码块



类加载器：

BootStrapClassLoader(C语言写的)

|_(JDK/JRE/LIB java.)

ExtClassLoader

|_(JDK/JRE/LIB java.)

AppClassLoader

|_自己定义的类，类路径下面

用户自定义类加载起

|_流、网络、数据库



### 4. 验证

验证阶段大致分为四个阶段的检验动作：文件格式验证，元数据验证，字节码验证，符号引用验证。

文件格式验证，检查class文件的规范

- 是否以魔数
- 版本号
- 常量池的的类型是否正确
- 指向常量的各种索引值是否合适
- class文件是否有被删除或者附件的信息
- utf8常量是否不符合utf8编

元数据验证，主要负责字节码的描述的信息进行语义分析。

- 这个类是否有父类
- 这个类是否继承了不被允许的继承的类
- 如果这个类不是抽象类，是否实现了其父类或接口之中要求实现的所有方法。
- 类中的字段，方法是否与父类产生矛盾。

字节码验证，主要通过数据流和控制流分析



### 5. 双亲委派模型：

![截屏2021-03-23 下午5.45.50.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1616492758729-25d95266-cf97-40f3-a10a-d70d1b720475.png)

双亲委派的意思是如果一个类加载器需要加载类，那么首先它会把这个类请求委派给父类加载器去完成，每一层都是如此。一直递归到顶层，当父加载器无法完成这个请求时，子类才会尝试去加载。这里的双亲其实就指的是父类，没有mother。父类也不是我们平日所说的那种继承关系，只是调用逻辑是这样。

**双亲委派模型不是一种强制性约束，也就是你不这么做也不会报错怎样的，它是一种JAVA设计者推荐使用类加载器的方式。**



双亲委派有啥好处呢？它使得类有了层次的划分。就拿`java.lang.Object`来说，你加载它经过一层层委托最终是由`Bootstrap ClassLoader`来加载的，也就是最终都是由`Bootstrap ClassLoader`去找`<JAVA_HOME>\lib`中rt.jar里面的`java.lang.Object`加载到JVM中。

这样如果有不法分子自己造了个`java.lang.Object`,里面嵌了不好的代码，如果我们是按照双亲委派模型来实现的话，最终加载到JVM中的只会是我们rt.jar里面的东西，也就是这些核心的基础类代码得到了保护。因为这个机制使得系统中只会出现一个`java.lang.Object`。不会乱套了。你想想如果我们JVM里面有两个Object,那岂不是天下大乱了。



### 6. 双亲委派模型的系统实现

在java.lang.ClassLoader的loadClass()方法中，先检查是否已经被加载过，若没有加载则调用父类加载器的loadClass()方法，若父加载器为空则默认使用启动类加载器作为父加载器。如果父加载失败，则抛出ClassNotFoundException异常后，再调用自己的findClass()方法进行加载。

```
protected synchronized Class<?> loadClass(String name,boolean resolve)throws ClassNotFoundException{
    //check the class has been loaded or not
    Class c = findLoadedClass(name);
    if(c == null){
        try{
            if(parent != null){
                c = parent.loadClass(name,false);
            }else{
                c = findBootstrapClassOrNull(name);
            }
        }catch(ClassNotFoundException e){
            //if throws the exception ,the father can not complete the load
        }
        if(c == null){
            c = findClass(name);
        }
    }
    if(resolve){
        resolveClass(c);
    }
    return c;
}
```





## JDK动态代理

### 动态代理

代理模式是设计模式中非常重要的一种类型，而设计模式又是编程中非常重要的知识点，特别是在业务系统的重构中，更是有举足轻重的地位。代理模式从类型上来说，可以分为静态代理和动态代理两种类型。

在解释动态代理之前我们先理解一下静态代理：

### 静态代理的作用

我们有一个字体提供类，有多种实现（从磁盘，从网络，从系统）

```
public interface FontProvider {
    Font getFont(String name);
}

public abstract class ProviderFactory {
    public static FontProvider getFontProvider() {
        return new FontProviderFromDisk();
    }
}

public class Main() {
    public static void main(String[] args) {
        FontProvider fontProvider = ProviderFactory.getFontProvider();
        Font font = fontProvider.getFont("微软雅黑");
        ......
    }
}
```

现在我们希望给他加上一个缓存功能，我们可以用静态代理来完成

```
public class CachedFontProvider implements FontProvider {
    private FontProvider fontProvider;
    private Map<String, Font> cached;

    public CachedFontProvider(FontProvider fontProvider) {
        this.fontProvider = fontProvider;
    }

    public Font getFont(String name) {
        Font font = cached.get(name);
        if (font == null) {
            font = fontProvider.getFont(name);
            cached.put(name, font);
        }
        return font;
    }
}


/* 对工厂类进行相应修改，代码使用处不必进行任何修改。
   这也是面向接口编程以及工厂模式的一个好处 */
public abstract class ProviderFactory {
    public static FontProvider getFontProvider() {
        return new CachedFontProvider(new FontProviderFromDisk());
    }
}
```

当然，我们直接修改FontProviderFromDisk类也可以实现目的，但是我们还有FontProviderFromNet, FontProviderFromSystem等多种实现类，一一修改太过繁琐且易出错。况且将来还可能添加日志，权限检查，异常处理等功能显然用代理类更好一点。

然而今天的重点是：我们都知道牛逼轰轰的Spring AOP的实现的一种方式是使用JDK的动态代理（另一种是cglib），大部分人也会用jdk的动态代理，不过没有研究过jdk的动态代理到底是怎么实现的。今天就来揭开他的神秘面纱；

#### 1. 原理源码剖析

##### 首先我们先来讲一下JDK动态代理的实现原理

1.拿到被代理对象的引用，然后获取他的接口
2.JDK代理重新生成一个类，同时实现我们给的代理对象所实现的接口
3.把被代理对象的引用拿到了
4.重新动态生成一个class字节码
5.然后编译

##### 然后先实现一个动态代理

代码很简单了，就是实现
`java.lang.reflect.InvocationHandler`接口，并使用
`java.lang.reflect.Proxy.newProxyInstance()`方法生成代理对象

```
/**
 * @author mark
 * @date 2018/3/30
 */
public class JdkInvocationHandler implements InvocationHandler {

    private ProductService target;

    public Object getInstance(ProductService target){
        this.target = target;
        Class clazz = this.target.getClass();
        // 参数1：被代理类的类加载器 参数2:被代理类的接口 参数3
        return Proxy.newProxyInstance(clazz.getClassLoader(),
                clazz.getInterfaces(),
                this);
    }

    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd");
        String currentDate  = simpleDateFormat.format(new Date());
        System.out.println("日期【"+currentDate + "】添加了一款产品");

        return method.invoke(this.target,args);
    }
}
```

被代理接口和实现

```
/**
 * 模仿产品Service
 * @author mark
 * @date 2018-03-30
 */
public interface ProductService {
    /**
     * 添加产品
     * @param productName
     */
    void addProduct(String productName);
}

/**
 * @author mark
 * @date 2018/3/30
 */
public class ProductServiceImpl implements ProductService{
    public void addProduct(String productName) {
        System.out.println("正在添加"+productName);
    }
}
```

测试类

```
public class Test {
    public static void main(String[] args) throws Exception {
        ProductService productService = new ProductServiceImpl();
        ProductService proxy = (ProductService) new JdkInvocationHandler().getInstance(productService);
        proxy.addProduct("iphone");

        // 这里我们将jdk生成的代理类输出了出来，方便后面分析使用
        byte[] bytes = ProxyGenerator.generateProxyClass("$Proxy0",new Class[]{productService.getClass()});

        FileOutputStream os = new FileOutputStream("Proxy0.class");
        os.write(bytes);
        os.close();
    }
}
```

结果输出

```
日期【2018-03-30】添加了一款产品
正在添加iphone

Process finished with exit code 0
```

上面我们实现动态动态代理的时候输出了代理类的字节码文件，现在来看一下字节码文件反编译过后的内容

```
import com.gwf.jdkproxy.ProductServiceImpl;
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;
import java.lang.reflect.Proxy;
import java.lang.reflect.UndeclaredThrowableException;

// 继承了Proxy类
public final class $Proxy0 extends Proxy implements ProductServiceImpl {
    private static Method m1;
    private static Method m8;
    private static Method m2;
    private static Method m3;
    private static Method m5;
    private static Method m4;
    private static Method m7;
    private static Method m9;
    private static Method m0;
    private static Method m6;

    public $Proxy0(InvocationHandler var1) throws  {
        super(var1);
    }

....
....

/**
* 这里是代理类实现的被代理对象的接口的相同方法
*/
    public final void addProduct(String var1) throws  {
        try {
            // super.h 对应的是父类的h变量，他就是Proxy.nexInstance方法中的InvocationHandler参数
           // 所以这里实际上就是使用了我们自己写的InvocationHandler实现类的invoke方法
            super.h.invoke(this, m3, new Object[]{var1});
        } catch (RuntimeException | Error var3) {
            throw var3;
        } catch (Throwable var4) {
            throw new UndeclaredThrowableException(var4);
        }
    }

   

    public final Class getClass() throws  {
        try {
            return (Class)super.h.invoke(this, m7, (Object[])null);
        } catch (RuntimeException | Error var2) {
            throw var2;
        } catch (Throwable var3) {
            throw new UndeclaredThrowableException(var3);
        }
    }

....
....
// 在静态构造块中，代理类通过反射获取了被代理类的详细信息，比如各种方法
    static {
        try {
            m1 = Class.forName("java.lang.Object").getMethod("equals", Class.forName("java.lang.Object"));
            m8 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("notify");
            m2 = Class.forName("java.lang.Object").getMethod("toString");
            m3 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("addProduct", Class.forName("java.lang.String"));
            m5 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("wait", Long.TYPE);
            m4 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("wait", Long.TYPE, Integer.TYPE);
            m7 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("getClass");
            m9 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("notifyAll");
            m0 = Class.forName("java.lang.Object").getMethod("hashCode");
            m6 = Class.forName("com.gwf.jdkproxy.ProductServiceImpl").getMethod("wait");
        } catch (NoSuchMethodException var2) {
            throw new NoSuchMethodError(var2.getMessage());
        } catch (ClassNotFoundException var3) {
            throw new NoClassDefFoundError(var3.getMessage());
        }
    }
}
```

补充一下上面代母注释中的`super.h`

```
protected InvocationHandler h;

protected Proxy(InvocationHandler h) {
        Objects.requireNonNull(h);
        this.h = h;
    }

// 这个方法是Proxy的newProxyInstance方法，主要就是生成了上面的动态字节码文件
public static Object newProxyInstance(ClassLoader loader,
                                          Class<?>[] interfaces,
                                          InvocationHandler h)
        throws IllegalArgumentException
    {
        Objects.requireNonNull(h);

        final Class<?>[] intfs = interfaces.clone();
        final SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            checkProxyAccess(Reflection.getCallerClass(), loader, intfs);
        }

        /*
         * Look up or generate the designated proxy class.
         */
        Class<?> cl = getProxyClass0(loader, intfs);

        /*
         * Invoke its constructor with the designated invocation handler.
         */
        try {
            if (sm != null) {
                checkNewProxyPermission(Reflection.getCallerClass(), cl);
            }

            final Constructor<?> cons = cl.getConstructor(constructorParams);
       
            final InvocationHandler ih = h;
            if (!Modifier.isPublic(cl.getModifiers())) {
                AccessController.doPrivileged(new PrivilegedAction<Void>() {
                    public Void run() {
                        cons.setAccessible(true);
                        return null;
                    }
                });
            }
// 重点看这里，将我们传来的InvocationHandler参数穿给了构造函数
            return cons.newInstance(new Object[]{h});
        } catch (IllegalAccessException|InstantiationException e) {
            throw new InternalError(e.toString(), e);
        } catch (InvocationTargetException e) {
            Throwable t = e.getCause();
            if (t instanceof RuntimeException) {
                throw (RuntimeException) t;
            } else {
                throw new InternalError(t.toString(), t);
            }
        } catch (NoSuchMethodException e) {
            throw new InternalError(e.toString(), e);
        }
    }
以上就是jdk动态代理的内部实现过程，最后再次将上面的原理声明一遍，强化记忆
```

1.拿到被代理对象的引用，然后获取他的接口 (Proxy.getInstance方法)
2.JDK代理重新生成一个类，同时实现我们给的代理对象所实现的接口 （上面的反编译文件中实现了同样的接口）
3.把被代理对象的引用拿到了（上面被代理对象中在静态代码块中通过反射获取到的信息，以及我们实现的JdkInvocationHandler中的target）
4.重新动态生成一个class字节码
5.然后编译

#### 2.自己手写一个动态代理

（声明：本代码只用作实例，很多细节没有考虑进去，比如，多接口的代理类，Object类的其他默认方法的代理，为确保原汁原味，一些模板引擎和commons工具类也没有使用；觉得不足的老铁们可以随意完善，记得评论区留言完善方法哦）

我们使用jdk代理的类名和方法名定义，已经执行思路，但是所有的实现都自己来写；

首先先定义出类结构

```java
/**
 * 自定义类加载器
 * @author gaowenfeng
 * @date 2018/3/30
 */
public class MyClassLoader extends ClassLoader {

    /**
     * 通过类名称加载类字节码文件到JVM中
     * @param name 类名
     * @return 类的Class独享
     * @throws ClassNotFoundException
     */
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        return super.findClass(name);
    }
}
/**
 * @desc 自己实现的代理类，用来生成字节码文件，并动态加载到JVM中
 * @author gaowenfeng
 * @date 2018/3/30
 */
public class MyProxy {
    /**
     * 生成代理对象
     * @param loader 类加载器，用于加载被代理类的类文件
     * @param interfaces 被代理类的接口
     * @param h 自定义的InvocationHandler接口,用于具体代理方法的执行
     * @return 返回被代理后的代理对象
     * @throws IllegalArgumentException
     */
    public static Object newProxyInstance(MyClassLoader loader,
                                          Class<?>[] interfaces,
                                          MyInvocationHandler h)
            throws IllegalArgumentException{
        /**
         * 1.生成代理类的源代码
         * 2.将生成的源代码输出到磁盘，保存为.java文件
         * 3.编译源代码，并生成.java文件
         * 4.将class文件中的内容，动态加载到JVM中
         * 5.返回被代理后的代理对象
         */

        return null;

    }
}
/**
 * 自定义类加载器
 * @author gaowenfeng
 * @date 2018/3/30
 */
public class MyClassLoader extends ClassLoader {

    /**
     * 通过类名称加载类字节码文件到JVM中
     * @param name 类名
     * @return 类的Class独享
     * @throws ClassNotFoundException
     */
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        return super.findClass(name);
    }
}
/**
 * @author gaowenfeng
 * @date 2018/3/30
 */
public class CustomInvocationHandler implements MyInvocationHandler {
    private ProductService target;

    public Object getInstance(ProductService target){
        this.target = target;
        Class clazz = this.target.getClass();
        // 参数1：被代理类的类加载器 参数2:被代理类的接口 参数3
        // 这里的MyClassLoader先用new的方式保证编译不报错，后面会修改
        return MyProxy.newProxyInstance(new MyClassLoader(),
                clazz.getInterfaces(),
                this);
    }
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd");
        String currentDate  = simpleDateFormat.format(new Date());
        System.out.println("日期【"+currentDate + "】添加了一款产品");

        return method.invoke(this.target,args);
    }
}
```

### 接下来我们来按照步骤一步一步的完善我们的类

生成代理类的源文件

```java
     * 生成代理类的源代码
     * @return
     */
    private static String genSesource(Class<?> interfaces){
        StringBuilder src = new StringBuilder();
        src.append("package com.gwf.custom;").append(ln)
                .append("import java.lang.reflect.Method;").append(ln)
                .append("public class $Proxy0 implements ").append(interfaces.getName()).append("{").append(ln)
                .append("private MyInvocationHandler h;").append(ln)
                .append("public $Proxy0(MyInvocationHandler h){").append(ln)
                .append("this.h=h;").append(ln)
                .append("}").append(ln);

        for(Method method:interfaces.getMethods()){
            src.append("public ").append(method.getReturnType()).append(" ").append(method.getName()).append("() {").append(ln)
                    .append("try {").append(ln)
                    .append("Method m = ").append(interfaces.getName()).append(".class.getMethod(\"").append(method.getName()).append("\");").append(ln)
                    .append("this.h.invoke(this, m, new Object[]{});").append(ln)
                    .append("}catch (Throwable e){").append(ln)
                    .append("e.printStackTrace();").append(ln)
                    .append("}").append(ln)
                    .append("}").append(ln);
        }
        src.append("}");

        return src.toString();

    }
```

2.将源文件保存到本地

```java
// 1.生成代理类的源代码
            String src = genSesource(interfaces);
            // 2.将生成的源代码输出到磁盘，保存为.java文件
            String path = MyProxy.class.getResource("").getPath();
            File file = new File(path+"$Proxy0.java");

            FileWriter fw = new FileWriter(file);
            fw.write(src);
            fw.close();
```

3.编译源代码，并生成.java文件

```java
// 3.编译源代码，并生成.java文件
            // 获取java编译器
            JavaCompiler javaCompiler = ToolProvider.getSystemJavaCompiler();
            // 标注java文件管理器，用来获取java字节码文件
            StandardJavaFileManager manager = javaCompiler.getStandardFileManager(null,null,null);
            Iterable iterable = manager.getJavaFileObjects(file);

            // 创建task，通过java字节码文件将类信息加载到JVM中
            JavaCompiler.CompilationTask task = javaCompiler.getTask(null,manager,null,null,null,iterable);
            // 开始执行task
            task.call();
            // 关闭管理器
            manager.close();
```

4.将class文件中的内容，动态加载到JVM中

```java
public class MyClassLoader extends ClassLoader {

    private String baseDir;

    public MyClassLoader(){
        this.baseDir = MyClassLoader.class.getResource("").getPath();
    }

    /**
     * 通过类名称加载类字节码文件到JVM中
     * @param name 类名
     * @return 类的Class独享
     * @throws ClassNotFoundException
     */
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        // 获取类名
        String className = MyClassLoader.class.getPackage().getName()+"."+name;
        if(null == baseDir) {
            throw new ClassNotFoundException();
        }

        // 获取类文件
        File file = new File(baseDir,name+".class");
        if(!file.exists()){
            throw new ClassNotFoundException();
        }

        // 将类文件转换为字节数组
        try(
        FileInputStream in = new FileInputStream(file);
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        ){
            byte[] buffer = new byte[1024];
            int len;
            while ((len = in.read(buffer))!=-1){
                out.write(buffer,0,len);
            }

            // 调用父类方法生成class实例
            return defineClass(className,out.toByteArray(),0,out.size());
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return null;
    }
```

5.返回被代理后的代理对象

```java
Constructor c = proxyClass.getConstructor(MyInvocationHandler.class);
            return c.newInstance(h);
```

最后看一下总体的MyProxy类 的 newProxyInstance方法

```java
public static Object newProxyInstance(MyClassLoader loader,
                                          Class<?> interfaces,
                                          MyInvocationHandler h)
            throws IllegalArgumentException{
        /**
         * 1.生成代理类的源代码
         * 2.将生成的源代码输出到磁盘，保存为.java文件
         * 3.编译源代码，并生成.java文件
         * 4.将class文件中的内容，动态加载到JVM中
         * 5.返回被代理后的代理对象
         */
        try {
            // 1.生成代理类的源代码
            String src = genSesource(interfaces);
            // 2.将生成的源代码输出到磁盘，保存为.java文件
            String path = MyProxy.class.getResource("").getPath();
            File file = new File(path+"$Proxy0.java");

            FileWriter fw = new FileWriter(file);
            fw.write(src);
            fw.close();

            // 3.编译源代码，并生成.java文件
            JavaCompiler javaCompiler = ToolProvider.getSystemJavaCompiler();
            StandardJavaFileManager manager = javaCompiler.getStandardFileManager(null,null,null);
            Iterable iterable = manager.getJavaFileObjects(file);

            JavaCompiler.CompilationTask task = javaCompiler.getTask(null,manager,null,null,null,iterable);
            task.call();
            manager.close();

            // 4.将class文件中的内容，动态加载到JVM中
            Class proxyClass = loader.findClass("$Proxy0");

            // 5.返回被代理后的代理对象
            Constructor c = proxyClass.getConstructor(MyInvocationHandler.class);
            return c.newInstance(h);
        } catch (Exception e) {
            e.printStackTrace();
        }

        return null;

    }
```

### 激动人心的时刻：测试运行

```java
public class CustomClient {
    public static void main(String[] args){
        ProductService productService = new ProductServiceImpl();
        ProductService proxy = (ProductService) new CustomInvocationHandler().getInstance(productService);
        proxy.addProduct();
    }
}
```

运行结果

```
日期【2018-03-30】添加了一款产品
正在添加iphone

Process finished with exit code 0
```

**总结：**以上通过理解jdk动态代理的原理，自己手写了一个动态代理，里面涉及到的重点主要是代理类字节码的生成（这里采用通过反射强行生成源文件并编译的方法，其实应该可以直接生成字节码文件的，有兴趣的同学可以尝试）和将生成的类动态加载到JVM中（本次试验由于测试，比较简单，直接将类名硬编码到了系统里，正常应该是自动加载），虽然还不完善，但是对于理解原理应该是有很多帮助了，欢迎同学们评论区留言评论给出更好的建议