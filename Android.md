# Android系统架构

![WeChat0e11e51681afae0a371c3419c3ae93ad.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1615911115857-cfd3c457-f461-45c7-aa67-10da17a4cb19.png)

### 一、应用程序(Applications)

Android会和一系列的核心应用一起发布，该应用程序包包括email客户端、SMS程序、日历、地图、浏览器、联系人等程序。所有的应用程序都是由Java编写，通常开发人员就在这一层。



### 二、应用程序框架(Application Framworks)

提供应用程序开发的各种API进行快速开发，是隐藏在应用背后的一系列服务和系统，大部分使用了Java去开发，所谓的官方源代码很多就是看这里，这其中包括了：

- **丰富可拓展等视图（Views）**：**可以用来构建应用程序，它包括列表（**lists**），网格（**grids**），文本框（**text** **boxes**），按钮（**buttons**），甚至可嵌入的web浏览器（**web** **views**）。
- **内容提供者（ContentProviders）：**使得应用程序可以访问另一个应用程序等数据（如联系人数据库），活着共享它们自己的数据。
- **资源管理器（Resource Manager）：**提供非代码资源的访问，如本地字符串、图像和布局文件（**layout** **files**）。
- **通知管理器（Notification Manager）：**使得应用程序可以在状态栏中显示自定义的提示信息。
- **活动管理器（Activity Manager）：**用来管理应用程序生命周期并提供常用的导航回退功能。





### 三、系统运行库与Android运行环境(Libraries & Android Runtime)

#### 系统运行库

Android包含一些C/C++库，这些库能被Android系统红不同的组件使用。它们通过Android应用程序框架为开发者提供服务，以下是一些核心库：

- **Bionic系统C库 -** 一个从***BSD***继承来的标准C系统函数库（**libc**），它是专门为基于***embedded linux***设备定制的。
- **媒体库 -** 基于***PacketView OpenCore***；该库支持多种常用的音视频格式回放和录制，同时支持静态图像文件。编码格式包括***MPEG4***、***H.264***、***MP3***、***AAC***、***AMR***、***J******PG***、***PNG***。
- ***Surface Manager -*** 这部分代码对显示子系统的管理，并且为多个应用程序提供了2D和3D涂层的无缝融合。
- ***Webkit,LibWebCore -*** 一个最新的web浏览器引擎，支持Android浏览器和一个可嵌入的***web view。***
- ***SGL -*** 底层的2D图形引擎。
- ***3D libraries -*** 基于OpenGL ES 1.0 APIs实现；可以使用硬件3D加速（如果可用）或者使用高度优化的3D软加速。
- ***FreeType -*** 位图（bitmap）和矢量图（vector）字体显示。
- ***SQLite -*** 一个对于所有应用程序可用，功能强劲的轻型关系型数据库引擎。



#### Android运行环境

*该核心库提供了Java变成序言核心库的大部分功能。*

每一个Android应用程序都在它自己的进程中运行，都拥有一个独立的***Dalvik***虚拟机实例。***Dalvik***被设计成一个设备可用同时高效地运行多个虚拟系统。***Dalvik***虚拟机执行（***.******dex***）的***Dalvik***可执行文件，该格式文件针对小内存使用做了优化。同时虚拟机是基于寄存器的，所有的类都经由Java编译器编译，然后通过SDK中的“***dx***”工具转化成***.dex***格式由虚拟机执行。



#### HAL硬件抽象层

其实Android并非将所有的设备驱动都放在了Linux内核中，而是实现在userspace空间，这么做的主要原因是GPL协议，Linux是遵循该协议来发布的，也就是意味着对Linux内核的任何修改，都必须开源，而现在这么做就不用开源。在Linux内核中为这些userspace驱动代码开一个后门，就可以让本来userspace驱动不可以直接控制的硬件可以被访问。而只需要公布这个后门代码即可。一般情况下如果需要将Android一直到其他硬件去运行，只需要实现这部分代码即可。包括：显示器驱动、声音、相机、GPS、GSM等



#### Linux内核（**Linux Kernal**）

Android的核心系统服务依赖于Linux2.6内核，如安全性、内存管理、进程管理、网络协议栈和驱动模型。Linux内核也同时作为硬件和软件栈之间的抽象层。其外还对其做了部分修改，主要设计两部分修改：

1. **Binder(IPC)：**提供有效的进程间通信，虽然Linux内核本身已经提供了这些功能，单Android系统很多服务需要用到该功能，为了某种原因实现了自己的一套。
2. **电源管理：**主要是为了省电，移动设备追求低功耗。



# Android四大组件

## Activity

本节内容将生命周期的情况分为两部分介绍，第一部分先了解典型的生命周期的7 个部分及Activity的状态。第二部分会介绍Activity在一些特殊情况下的生命周期的经历过程。

### 一、Activity生命周期

![图片来自 android_interview_guide，第 378 页.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1615918632690-3be7b723-c7d7-4c0f-9ced-876c3b435475.png)



1. ***onCreate()：***当 ***Activity*** 第一次创建时会被调用。这是生命周期的第一个方法。在这个方法中，可以做一些初始化工作，比如调用***setContentView***去加载界面布局 资源，初始化Activity所需的数据。当然也可借助***onCreate()***方法中的***Bundle***对象来回复异常情况下***Activity***结束时的状态（后面会介绍）。
2. ***onRestart()：***表示***Activity***正在重新启动。一般情况下，当当前***Activity***从不可见 重新变为可见状态时，***onRestart***就会被调用。这种情形一般是用户行为导致的，比 如用户按Home键切换到桌面或打开了另一个新的***Activity***，接着用户又回到了这个 ***Actvity***。（关于这部分生命周期的历经过程，后面会介绍。）
3. ***onStart(): 表***示***Activity***正在被启动，即将开始，这时***Activity***已经出现了，但是还 没有出现在前台，无法与用户交互。这个时候可以理解为***Activity***已经显示出来， 但是我们还看不到。
4. ***onResume()：***表示***Activity***已经可见了，并且出现在前台并开始活动。需要和 ***onStart()***对比，***onStart***的时候***Activity***还在后台，***onResume***的时候Activity才显示到 前台。
5. ***onPause()：***表示 ***Activity***正在停止，仍可见，正常情况下，紧接着***onStop***就会被 调用。在特殊情况下，如果这个时候快速地回到当前***Activity***，那么***onResume***就会 被调用（极端情况）。***onPause***中不能进行耗时操作，会影响到新***Activity***的显 示。因为***onPause***必须执行完，新的***Activity***的***onResume***才会执行。
6. ***onStop()：***表示***Activity***即将停止，不可见，位于后台。可以做稍微重量级的回收 工作，同样不能太耗时。
7. ***onDestory()：***表示***Activity***即将销毁，这是Activity生命周期的最后一个回调，可以做一些回收工作和最终的资源回收。



### 二、普通生命周期的几种情况

1. 针对一个特定的Activity，第一次启动，回调如下：***onCreate() -> onStart() -> onResume()***
2. 用户打开新的Activiy的时候，上述Activity的回调如下：***onPause() -> onStop()***
3. 再次回到原Activity时，回调如下：***onRestart() -> onStart() -> onResume()***
4. 按back键回退时，回调如下：***onPause() -> onStop() -> onDestory()***
5. 按Home键切换到桌面后又回到该Actitivy，回调如下：***onPause() -> onStop() -> onRestart()             -> onStart() -> onResume()***
6. 调用finish()方法后，回调如下：***onDestory()*** (以在onCreate()方法中调用为例， 不同方法中回调不同，通常都是在onCreate()方法中调用)



### 三、特殊情况下的生命周期

1. 横竖屏切换

在横竖屏切换的过程中，会发生Activity被销毁并重建的过程。在了解这种情况下的生命周期时，首先应该了解这两个回调：***onSaveInstanceState***和***onRestoreInstanceState***。在Activity由于异常情况下终止时，系统会调用***onSaveInstanceState***来保存当Activity的状态。这个方法的调用是在onStop之前，它和onPause没有既定的时序关 系，该方法只在Activity被异常终止的情况下调用。当异常终止的Activity被重建以 后，系统会调用***onRestoreInstanceState***，并且把Activity销毁时 ***onSaveInstanceState***方法所保存的***Bundle***对象参数同时传递给 ***onRestoreInstanceState***和***onCreate***方法。因此，可以通过 ***onRestoreInstanceState***方法来恢复Activity的状态，该方法的调用时机是在***onStart*** 之后。其中***onCreate***和***onRestoreInstanceState***方法来恢复Activity的状态的区 别： ***onRestoreInstanceState***回调则表明其中***Bundle***对象非空，不用加非空判断。 ***onCreate***需要非空判断。建议使用***onRestoreInstanceState***。



**横竖屏切换的生命周期：*****onPause() -> onSaveInstanceState() -> onStop() -> onDestroy()***            ***-> onCreate() -> onStart() -> onRestoreInstanceState -> onResume()***

***


**可以通过在AndroidManifest文件的Activity中指定如下属性：**

```
android:configChanges = "orientation| screenSize"
```



**来避免横竖屏切换时，Activity的销毁和重建，而是回调了下面的方法：**

```
@Override 
public void onConfigurationChanged(Configuration newConfig) { 
    super.onConfigurationChanged(newConfig); 
}
```

1. 资源内存不足导致优先级低的Activity被杀死

Activity优先级的划分和下面的Activity的三种运行状态是对应的。

(1) 前台Activity——正在和用户交互的Activity，优先级最高。

(2) 可见但非前台Activity——比如Activity中弹出了一个对话框，导致Activity可见但 是位于后台无法和用户交互。

(3) 后台Activity——已经被暂停的Activity，比如执行了onStop，优先级最低。



当系统内存不足时，会按照上述优先级从低到高去杀死目标Activity所在的进程。我 们在平常使用手机时，能经常感受到这一现象。这种情况下数组存储和恢复过程和 上述情况一致，生命周期情况也一样。



### 四、Activity的三种运行状态

#### 1. Resumed(活动状态)

又叫Running状态，这个Activity正在屏幕上显示，并且有用户焦点。这个很好理 解，就是用户正在操作的那个界面。

#### 2. Paused(暂停状态)

这是一个比较不常见的状态。这个Activity在屏幕上是可见的，但是并不是在屏幕最 前端的那个Activity。比如有另一个非全屏或者透明的Activity是Resumed状态，没 有完全遮盖这个Activity。

#### 3. Stopped(停止状态)

当Activity完全不可见时，此时Activity还在后台运行，仍然在内存中保留Activity的 状态，并不是完全销毁。这个也很好理解，当跳转的另外一个界面，之前的界面还 在后台，按回退按钮还会恢复原来的状态，大部分软件在打开的时候，直接按 Home键，并不会关闭它，此时的Activity就是Stopped状态。



### 五、Activity的启动模式

#### Standard（标准模式）

每次启动Activity都会创建新的实例，谁启动了这个Activity，那么这个Activity就 运行在谁的Task中。不能使用非Activity类型的 context 启动这种模式的Activity，因为这种 context 并没有Task，这个时候就可以加一个 FLAG_ACTIVITY_NEW_TASK 标记位，这个时候启 动Activity实际上是以singleTask模式启动。



![图片来自 Java、Android笔试面试知识整理，第 199 页.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1615922168961-d3170bfa-cc3e-4e05-ac62-28ecfd7e7cfb.png)

#### SingleTop（栈顶模式）

栈顶复用模式。如果当前栈顶是要启动的Activity，那么直接引用，如果不是，则新建。在直 接引用的时候会调用 onNewIntent() 方法。

![图片来自 Java、Android笔试面试知识整理，第 200 页.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1615922245763-8af2c9b0-b05e-41a9-aaef-363de5cd7a94.png)

适合接收通知启动的内容显示页面，或者从外界可能多次跳转到一个界面。



#### SingleTask（站内复用模式）

栈内复用模式。这种模式下，只要Activity只要在一个栈内存在，那么就不会创建新的实例， 会调用 onNewIntent() 方法。

- 如果要调用的Activity在同一应用中：调用singleTask模式的Activity会清空在它之上的所 有Activity。
- 若其他应用启动该Activity：如果不存在，则建立新的Task。如果已经存在后台，那么启 动后，后台的Task会一起被切换到前台。

![图片来自 Java、Android笔试面试知识整理，第 201 页.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1615922409554-269f5c16-3077-45d4-8d6a-142316b1c6d6.png)

适合作为程序入口点，例如浏览器的主界面。不管从多少个应用启动浏览器，只会启动主界 面一次，其余情况都会走onNewIntent，并且会清空主界面上面的其他页面。



#### SingleInstance（单实例模式）

单实例模式。这时一种加强的singleTask，它除了具有singleTask的所有特性外，还加强了一 点--该模式的Activity只能单独的位于一个Task中。

> 不同Task之间，默认不能传递数据( startActivityForResult() )，如果一定要传递，只能 使用Intent绑定。

![图片来自 Java、Android笔试面试知识整理，第 202 页.png](https://cdn.nlark.com/yuque/0/2021/png/12840058/1615922591795-9c6ca542-e554-4635-9b51-087a0ca63f81.png)

适合需要与程序分离开的页面。例如闹铃提醒，将闹铃提醒与闹铃设置分离。



### 六、Activity之间传递消息的六种方式

#### 1. 使用Intent的putExtra传递

```java
//OneActivity
Intent intent = new Intent(this, TwoActivity.class);
intent.putExtra("data", str);
startActivity(intent);

//TwoActivity
Intent intent = getIntent();
String str = intent.getStringExtra("data");
```



#### 2. 使用Intention的Bundle传递

```java
//OneActivity
Intent intent = new Intent(OneActivity.this, TwoActivity.class);
Bundle bundle = new Bundle();
bundle.putString("data", str);
intent.putExtra("bundle", bundle);
startActivity(intent);

//TwoActivity
Intent intent = getIntent();
Bundle bundle = intent.getBundleExtra("bundle");
String str = bundle.getString("data");
```



#### 3. 使用 Activity 销毁时传递数据

```java
//OneActivity
Intent intent = new Intent(OneActivity.this, TwoActivity.class);
startActivityForResult(intent, 11);
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityForResult(requestCode, resultCode, data);
    String str = data.getStringExtra("data");
}

//TwoActivity
Intent intent = new Intent();
intent.putExtra("data", "一些数据");
setResult(3, intent);
finish();
```



#### 4. SharedPreference传递数据

```java
//OneActivity
SharedPreferences sp = this.getSharedPreferences("info",1);
Editor edit = sp.edit();
edit.putString("data", str);
edit.commit();
Intent intent = new Intent(OneActivity.this, TwoActivity.class);
startActivity(intent);

//TwoActivity
SharedPreferences sp = this.getSharedPreferences("info",1);
String str = sp.getString("data", " ");
```



#### 5. 使用序列化对象 Seriazable

```java
import java.io.Seriazable;
class DataBean implements Seriazable {
    private String name;
    public String getName() {
        return name;   
    }
    public void setName(String name) {
        this.name = name;   
    }
}
//OneActivity
Intent intent = new Intent(OneActivity.this, TwoActivity.class);
DataBean data = new DataBean();
bean.setName("Jack");
intent.putExtra("key", bean);
startActivity(intent);

//TwoActivity
Intent intent = getIntent();
Seriazable se = intent.getSeriazableExtra("key");
if (se instanceof DataBean) {
    DataBean data = (DataBean)se;
    String str = data.getName();
}
```

#### 6. 使用静态变量传递数据

```java
//OneActivity
Intent intent = new Intent(OneActivity.this, TwoActivity.class);
TwoActivity.name = "Jack";

//TwoActivity
protected static String name;
```



### 七、Activity的Flags

**Activity的Flags很多，这里介绍集中常用的，用于设定Activity的启动模式。可以在启动Activity时，通过Intent的addFlags()方法设置。**

1. ***FLAG_ACTIVITY_NEW_TASK*** 其效果与指定***Activity***为***singleTask***模式一致。 
2. ***FLAG_ACTIVITY_SINGLE_TOP*** 其效果与指定***Activity***为***singleTop***模式一致。
3. ***FLAG_ACTIVITY_CLEAR_TOP*** 具有此标记位的***Activity***，当它启动时，在同一个任务栈中所有位于它上面的***Activity***都要出栈。如果和***singleTask***模式一起出现， 若被启动的***Activity***已经存在栈中，则清除其之上的***Activity***，并调用该***Activity***的 ***onNewIntent***方法。如果被启动的***Activity***采用***standard***模式，那么该***Activity***连同之上的所有***Activity***出栈，然后创建新的***Activity***实例并压入栈中。



### 面试题：

#### Q1: Activity 和应用进程的关系(当系统内存不足时，会存在单个 Activity 直接被系统 回收的情况吗?)

**A1:** 答案是否定的，首先应用进程的生存时间并不是由自己直接控制的，俄式由系统决定的。每一个App至少都对应着一个Linux进程。当系统内存不足无法满足正在与用户交互的进程的需求时，可能会回收一些资源。**这些资源是一个一个进程，而不是进程里的一个一个组件，不会存在单个Activity被回收的情况。**那么，既然要回收进程，那么肯定会给进程分成三六五等，按照官方文档的描述，大致有这么几类，重要性依次降低。



***Forground*** ***Process******:***

- 有Activity处于前台，正在和用户进行交互
- *BroadcastReceiver*的*onReceive*方法正在执行
- *Service*正在运行代码，包括*onCreate*，*onStart*，*onDestroy*



***Visible*** ***Process******:***

- 有*Activity*可见，单不在前台
- *Service*正在运行前台服务
- 吃有一些用户可用感知的定位服务，如动态壁纸，输入法服务



***Service*** ***Process******:***

- 有正在运行的*Service*，对用户不可见，但正在运行一些用户关心的工作，例如后台下载等，当系统内存不足时，可能会被干掉。
- 官方文档说运行超过30min可能会被降级，但这个在不同的国产深度定制系统肯定不同。



***Cached Process:***

- 当系统内存不足时可用随时自由终止对无用线程，但为了系统更高效地切换应用，不会把它们完全kill掉。



#### Q2:Activity A 和 Activity B

##### 1.启动Activity A

***onCreate -> onStart -> onResume***

##### 2.Activity A跳转到Activity B

***(A)onPause -> (B)onCreate -> (B)onStart -> (B)onResume -> (A)onStop***

##### 3.Activity B按返回

***(B)onPause -> (A)onRestart -> (A)onStart -> (A)onResume -> (B)onStop -> (B)onDestory***

##### 5.Activity A按返回

***(A)onPause -> (A)onStop -> (A)onDestory***



#### Q3:启动模式

Android采用Task来管理多个Activity，当启动一个APP时,Android就会为之创建一个Task，然后每启动一个activity，则把当前的activity压到栈顶。比如以此启动页面A->B->C，栈里面的结构如下所示：

```
C--栈顶
B
A--栈底
```

##### 1.standard

```
C--栈顶
B
A--栈底
```

##### 2.singleTop

1. 比如Activity B启动模式为singleTop，Activity A为standard，此时从A页面跳转B页面，A->B时，会先在栈中查看栈顶是否存在B，存在的话，则复用栈顶B，调用onNewIntent方法，而不是重新new一个新的B。如果栈中不存在B，则会创建B。
2. 再继续从B页面跳转B页面的时候，及A->B->B时，因为栈顶已经存在B了，则直接复用栈顶的B，调用onNewIntent方法，此时栈如下所示：

```
B--栈顶

A--栈底
```

##### 3.singleTask

当启动activity启动模式为android:launchMode="singleTask"时，每次启动该活动时系统首先会在返回栈中检查是否存在该活动的实例，如果发现已经存在则直接使用该实例，并把在这个活动之上的所有活动统统出栈，如果没有发现就会创建一个新的活动实例。
比如Activity A启动模式为singleTask，Activity B为standard，Activity C为standard,此时A->B->C,则栈为

```
C------栈顶
B
A------栈底
```

接下来，继续跳转A，则A->B->C->A,因为此时A的启动模式为singleTask，发现栈中已经存在A，则会先把C,B出栈，然后再复用A，调用A的onNewIntent方法，此时，栈中只剩下A。

```
A
```



##### 4.singleInstance

这种启动模式比较特殊，因为它会启用一个新的栈结构，将使用singleInstance的Acitvity放置于这个新的栈结构中，并保证不再有其他Activity实例进入。
比如Activity A启动模式为standard，Activity B为singleInstance,从页面A，跳到页面B，A->B,则会出现两个栈，如下：

```
 A             |          B
(栈1)          ｜         (栈2)
```



此时按返回键，则，退出顺序为：B->A
比如Activity A启动模式为standard，Activity B为singleInstance,Activity C启动模式为standard,页面跳转为A->B->C，则会出现两个栈，如下：

```
 C
 A             |          B
(栈1)          ｜         (栈2)
```


此时按返回键，则，退出顺序为：C->A->B，为什么先是A，再是B呢？因为C点击返回的时候，看到当前栈中还有实例A，则继续退出A，当当前堆栈中无实例后，才会去栈2中退出实例。

## Service

Service是Android程序中四大基础组件之一，它和Activity一样都是Context的子类，只不过它没有UI界面，是在后台运行的组件。Service是Android中实现程序后台运行的解决方案，它非常适用于去执行那些不需要和用户交互而且还要求长期运行的任务。***Service默认并不会运行在子线程中******，它也不运行在一个独立的进程中，它同样执行在UI线程中***，因此，不要在Service中执行耗时的操作，除非你在Service中创建了子线程来完成耗时操作。

### 一、Service种类

**按照运行地点分类：**

| **类别**                 | **区别**             | **优点**                                                     | **缺点**                                                     | **应用**                              |
| ------------------------ | -------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------- |
| 本地服务(Local Service)  | 该服务衣服在主进程上 | 服务衣服在主进程上而不是独立的进程，这样在一定程度上节约了资源，另外Local服务因为是在统一进程因此不需要IPC，也不需要AIDL。相应bindService会方便很多。 | 主进程被Kill后，服务便会终止。                               | 如：音乐播放器等不需要常驻的服务。    |
| 远程服务(Remote Service) | 该服务是独立的进程   | 服务为独立的进程，对应进程名为所在包名加上你指定的android:process字符串。由于是独立的进程，因此在Activity所在进程被kill后，该服务依然在运行，不受其他进程影响，有利于为多个进程提供服务具有较高灵活性。 | 该服务是独立的进程，会占用一定资源，并且使用AIDL进行IPC，较为麻烦。 | 一些提供系统服务的Service，常驻进程。 |

**按照使用方式分类：**

| **类别** | **区别**                                                     | **应用**                                                     |
| -------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 前台服务 | 会在通知栏显示onGoing的Notification                          | 当服务被终止的时候，通知栏的Notification也会消失，这样对于用户有一定的通知作用。常见的如音乐播放服务。 |
| 后台服务 | 默认的服务即为后台服务，即不会在通知栏显示onGoing的Notification | 当服务被终止，用户是看不到效果的。某些不需要运行或者终止提示的服务，如天气更新，日期同步，邮件同步。 |

**按照使用方式分类：**

| **类别**                                    | **区别**                                                     |
| ------------------------------------------- | ------------------------------------------------------------ |
| startService启动的服务                      | 主要用于启动一个服务执行后台任务，不进行通信，停止服务用stopService。 |
| bindService启动的服务                       | 方法启动的服务要进行通信。停止服务使用unbindService。        |
| 同时使用startService和bindService启动的服务 | 停止服务应使用stopService与unbindService                     |

### 二、Service生命周期

![944365-cf5c1a9d2dddaaca.webp](https://cdn.nlark.com/yuque/0/2021/webp/12840058/1615976378638-7c947c55-f07b-4b42-9365-d58d96474e22.webp)

1. ***onCreate()：***系统在service第一次创建时执行该方法，来执行只运行一次的初始化工作。如果已经运行，这个方法不会被调用。
2. ***onStartCommand()：***每次客户端调用startService()方法启动该Service都会回调该方法(多次调用)。一 旦这个方法执行，service就启动并且在后台长期运行。通过调用stopSelf()或 stopService()来停止服务。
3. ***o******nBind()：***当组件调用bindService()想要绑定到service时(比如想要执行进程间通讯)系统调用 此方法(一次调用，一旦绑定后，下次再调用bindService()不会回调该方法)。在 你的实现中，你必须提供一个返回一个IBinder来以使客户端能够使用它与service通 讯，你必须总是实现这个方法，但是如果你不允许绑定，那么你应返回null。
4. ***o******nUnbind()：***当前组件调用unbindService()，想要解除与service的绑定时系统调用此方法(一次 调用，一旦解除绑定后，下次再调用unbindService()会抛出异常)。
5. ***o******nDestory()：***系统在service不再被使用并要销毁时调用此方法(一次调用)。service应在此方法 中释放资源，比如线程，已注册的侦听器，接收器等等.这是service收到的最后一 个调用。



#### 三种Service生命周期情况



1. ***startService / stopService***

*生命周期顺序:* ***onCreate -> onStartCommand -> onDestroy***

如果一个Service被某个Activity 调用 Context.startService方法启动，那么不管是否 有Activity使用bindService绑定或unbindService解除绑定到该Service，该Service都 在后台运行，直到被调用stopService，或自身的stopSelf方法。当然如果系统资源 不足，android系统也可能结束服务，还有一种方法可以关闭服务，在设置中，通过 应用->找到自己应用->停止。

注意点: 

1. 1. 第一次 startService 会触发 onCreate 和 onStartCommand，以后在服务运行过程中，每次 startService 都只会触发 onStartCommand 
   2. 不论 startService 多少次，stopService 一次就会停止服务

1. ***bindService / unbindService***

*生命周期顺序:* ***onCreate -> onBind -> onUnBind -> onDestroy***

如果一个Service在某个Activity中被调用bindService方法启动，不论bindService被 调用几次，Service的onCreate方法只会执行一次，同时onStartCommand方法始终 不会调用。

当建立连接后，Service会一直运行，除非调用unbindService来接触绑定、断开连 接或调用该Service的Context不存在了(如Activity被Finish——即通过bindService 启动的Service的生命周期依附于启动它的Context)，系统在这时会自动停止该 Service。

注意点:

1. 1. 第一次 bindService 会触发 onCreate 和 onBind，以后在服务运行过程中，每次 bindService 都不会触发任何回调

1. ***混合型(上面两种方式的交互)***

当一个Service在被启动(startService)的同时又被绑定(bindService)，该Service将 会一直在后台运行，并且不管调用几次，onCreate方法始终只会调用一次， onStartCommand的调用次数与startService调用的次数一致(使用bindService方法 不会调用onStartCommand)。同时，调用unBindService将不会停止Service，必 须调用stopService或Service自身的stopSelf来停止服务。

***在什么情况下使用 startService 或 bindService 或 同时使用 startService 和 bindService?***

1. 1. 如果你只是想要启动一个后台服务长期进行某项任务那么使用 startService 便可 以了。
   2. 如果你想要与正在运行的 Service 取得联系，那么有两种方法，一种是使用 broadcast ，另外是使用 bindService ，前者的缺点是如果交流较为频繁，容易造 成性能上的问题，并且 BroadcastReceiver 本身执行代码的时间是很短的(也许执 行到一半，后面的代码便不会执行)，而后者则没有这些问题，因此我们肯定选择 使用 bindService(这个时候你便同时在使用 startService 和 bindService 了，这在 Activity 中更新 Service 的某些运行状态是相当有用的)。
   3. 如果你的服务只是公开一个远程接口，供连接上的客服端(android 的 Service 是C/S架构)远程调用执行方法。这个时候你可以不让服务一开始就运行，而只用 bindService ，这样在第一次 bindService 的时候才会创建服务的实例运行它，这会 节约很多系统资源，特别是如果你的服务是Remote Service，那么该效果会越明显 (当然在 Service 创建的时候会花去一定时间，你应当注意到这点)。





## 三、BroadcastReceiver

```mermaid
graph LR
A[BroadcastReceiver]-->B[定义]
A-->C[作用]
A-->D[应用场景]
A-->E[实现原理]
A-->F[使用流程]
A-->G[特别注意]
A-->H[总结]
F-->I[自定义BroadcastReceiver子类]
F-->J[注册广播]
F-->K[发送广播 & 广播类型]
F-->L[回调BroadcastReceiver中的onReceive方法]

```

### 1. 定义

是一个全局的监听器，属于`Android`四大组件之一。

> `Android` 广播分为两个角色：广播发送者、广播接收者

我们知道Android的底层使用了Linux内核，Linux下面提供了很多的IPC通信方式，比如消息，管道，共享内存，信号量，Socket等等。但是Android并没有采用Linux的几种IPC方案，而是使用了binder来完成进程之间的IPC。这主要是基于以下两点考虑：

- 效率，其底层使用了共享内存机制，提高了数据读写的效率
- 安全，从底层着手控制每个进程之间的访问权限，相比Linux在上层来控制访问权限要更加安全

###### 那么binder又是如何在Android中使用的呢？主要有两种方式：

- 采用代理模式，每个Client在访问Service之前都会获取一个Service的代理，然后通过这个代理来调用Service端提供的功能。比方说我们在Activity或者Service中通过getSystemService()获取到的XXXManager接口就属于这种。
- 采用广播发送/接收的形式，也就是我们今天要讲的Broadcast和BroadcastReceiver，这种方式本质上属于消息订阅/发布的事件驱动流形式。

###### 那么这两种形式有什么区别呢？

- 代理模式一般用于点对点通信，也就是网络通信中的单播模式，优点是效率高，缺点是通信是即时发起的，同步调用。
- 广播方式的话，效率相对低一些，但是通信是随时发起，异步调用。

### 2. 作用

监听 / 接收 应用 `App` 发出的广播消息，并做出响应

### 3. 应用场景

- `Android`不同组件间的通信（含 ：应用内 / 不同应用之间）
- 多线程通信
- 与 `Android` 系统在特定情况下的通信

> 如：电话呼入时、网络可用时

- App全局监听，这种主要用于在AndroidManifest中静态注册的广播接收器，一般我们在收到该消息后，需要做一些相应的动作，而这些动作与当前App的组件，比如Activity或者Service的是否运行无关，比如我们在集成第三方Push SDK时，一般都会添加一个静态注册的BroadcastReceiver来监听Push消息，当有Push消息过来时，会在后台做一些网络请求或者发送通知等等。
- 组件局部监听，这种主要是在Activity或者Service中使用registerReceiver()动态注册的广播接收器，因为当我们收到一些特定的消息，比如网络连接发生变化时，我们可能需要在当前Activity页面给用户一些UI上的提示，或者将Service中的网络请求任务暂停。所以这种动态注册的广播接收器适合特定组件的特定消息处理。

### 4. 实现原理

#### 4.1 采用的模型

Android中的广播使用了设计模式中的观察者模式：基于消息的发布 / 订阅事件模型
因此，Android将广播的发送者 和 接收者 解耦，使得系统方便集成，更易扩展

#### 4.2 模型讲解

模型中有3个角色：

- 消息订阅者（广播接收者）
- 消息发布者（广播发布者）
- 消息中心（AMS，即Activity Manager Service）

![braodcast](https://imgconvert.csdnimg.cn/aHR0cDovL3VwbG9hZC1pbWFnZXMuamlhbnNodS5pby91cGxvYWRfaW1hZ2VzLzk0NDM2NS05ZmNhOWZkMzk3OGNlZjEwLnBuZz9pbWFnZU1vZ3IyL2F1dG8tb3JpZW50L3N0cmlwJTdDaW1hZ2VWaWV3Mi8yL3cvMTI0MA)

### 5. 使用流程

![broadcast2](https://imgconvert.csdnimg.cn/aHR0cDovL3VwbG9hZC1pbWFnZXMuamlhbnNodS5pby91cGxvYWRfaW1hZ2VzLzk0NDM2NS03YzlmZjY1NmViZDFiOTgxLnBuZz9pbWFnZU1vZ3IyL2F1dG8tb3JpZW50L3N0cmlwJTdDaW1hZ2VWaWV3Mi8yL3cvMTI0MA)

- 下面，我将一步步介绍如何使用`BroadcastReceiver`

> 即上图中的 **开发者手动完成部分**

### 

### 6. 注意事项

- onReceive中不能执行耗时操作，如果耗时超过10s会弹出ANR。
- onReceive中context参数，如果是静态注册的广播，context为ReceiverRestrictedContext，所在如果在这里要启动一个Activity的话（调用startActivity），需要在intent中添加Intent.FLAG_ACTIVITY_NEW_TASK；如果是动态注册的广播，context为当前注册时所在的组件，比如Activity或者Service。
- 监听系统广播，需要在AndroidManifest中申请权限，此外，Android高版本系统对于一些重要的系统广播，比如开机启动，网络连接，电量变化，锁屏等做了限制，如果需要监听这些广播，需要做系统兼容性处理。
- 普通广播的广播接收器是并行无序执行的，有序广播的广播接收器按照广播优先级串行执行



## 四、ContentProvider

![contentprovider](/Users/fuerkang/Android Guide/docs/Android/Android.assets/webp)

ContentProvider作为四大组件之一，其主要负责存储和共享数据。与文件存储、SharedPreferences存储、SQLite数据库存储这几种数据存储方法不同的是，后者保存下的数据只能被该应用程序使用，而前者可以让不同应用程序之间进行数据共享，它还可以选择只对哪一部分数据进行共享，从而保证程序中的隐私数据不会有泄漏风险。

它提供了一套通用的数据访问接口，🌰如下：

```java
public class MyContentProvider extends ContentProvider {
    public MyContentProvider() {
    
    }
  
    @Override
    public boolean onCreate() {
        // TODO: Implement this to initialize your content provider on startup.
        return false;
    }

    @Override
    public Cursor query(Uri uri, String[] projection, String selection,
                        String[] selectionArgs, String sortOrder) {
        // TODO: Implement this to handle query requests from clients.
        throw new UnsupportedOperationException("Not yet implemented");
    }

    @Override
    public String getType(Uri uri) {
        // TODO: Implement this to handle requests for the MIME type of the data
        // at the given URI.
        throw new UnsupportedOperationException("Not yet implemented");
    }

    @Override
    public Uri insert(Uri uri, ContentValues values) {
        // TODO: Implement this to handle requests to insert a new row.
        throw new UnsupportedOperationException("Not yet implemented");
    }

    @Override
    public int delete(Uri uri, String selection, String[] selectionArgs) {
        // Implement this to handle requests to delete one or more rows.
        throw new UnsupportedOperationException("Not yet implemented");
    }

    @Override
    public int update(Uri uri, ContentValues values, String selection,
                      String[] selectionArgs) {
        // TODO: Implement this to handle requests to update one or more rows.
        throw new UnsupportedOperationException("Not yet implemented");
    }
}
```

### 1. ContentProvider权限管理

- 读写分离
- 权限控制-精确到表级
- URL控制

### 2. 说说ContentProvider、ContentResolver、ContentObserver 之间的关系

- ContentProvider：管理数据，提供数据的增删改查操作，数据源可以是数据库、文件、XML、网络等，ContentProvider为这些数据的访问提供了统一的接口，可以用来做进程间数据共享。
- ContentResolver：ContentResolver可以为不同URI操作不同的ContentProvider中的数据，外部进程可以通过ContentResolver与ContentProvider进行交互。ContentProvider作为一个数据源处理中心，不止给App内部使用，还会被其他App访问。
- ContentObserver：观察ContentProvider中的数据变化，并将变化通知给外界。

### 3. ContentProvider 是如何实现数据共享的

ContentProvider 是应用程序之间共享数据的接口。 使用的时候首先自定义一个类继承 ContentProvider， 然后覆写 query、insert、update、delete 等方法.。因为其是四大组件之一因此必须在 AndroidManifest 文件中进行注，把自己的数据通过 uri 的形式共享出去。

第三方可以通过 ContentResolver 来访问该 Provider。

### 4. ContentProvider的权限管理(读写分离，权限控制-精确到表级，URL控制)。

- Provider可以提供读权限android:readPermission，写权限android:writePermission，或者权限android:permission（读写都设置）

  我们可以针对其中某个或某部分URI，单独进行权限设置。除了android:pathPrefix，还可以有android:path和android:pathPatten，例如 android:pathPattern=”/hello/.“（注意，通配符之前有个‘.’）
  
  我们在创建一个ContentProvider组件的时候，必须要声明一个authorities，并且必须保证系统内该字段不重名，它就好比URL中的主机地址。例如，我们可以只开发 content://com.robert.propermission.PrivProvider/hello路径下权限，不允许 访问其他路径，如下声明：

```html
<provider android:name=".PrivProvider"
    android:authorities="com.robert.propermission.PrivProvider"
    android:readPermission="com.robert.READ_CONTENTPROVIDER"
    android:exported="true" >
    <path-permission android:pathPrefix="/hello" android:readPermission="READ_HELLO_CONTENTPROVIDER" />
</provider>
```

- Provider的granting
  全局granting
  ProPermissionClient具有读取 content provider的权限，它去调用另一个应用C的activity，例子中这个另一个应用C为ProPermissionGrant，但是这个例子没有读 取content provider的权限，ProPermissionClient可以将自己的权限通过intent传递给应用C，让其也具有访问content provider的权限。
  对于应用A，相关的content provider为：

  ```html
  <provider android:name=".PrivProvider"
      android:authorities="com.robert.propermission.PrivProvider"
      android:readPermission="com.robert.READ_CONTENTPROVIDER"
      android:grantUriPermissions="true"
      android:exported="true" />
  ```

  对于应用B，其具有com.robert.permission.READ_CONTENTPROVIDER的权限，而应用C不具备，应用B通过intent调用应用C的代码如下：

  ```java
  Intent intent = new Intent(this,ReadProvider.class);
  intent.setClassName("com.robert.example.propermissiongrant", "com.robert.example.propermissiongrant.MainActivity");
  intent.setData(Uri.parse("content://com.robert.propermission.PrivProvider/world/1"));
  intent.setFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);  //传递权限
  startActivity(intent);
  ```

  所调用的C的activity具备访问content provider的权限。
  如果我们将provider的属性android:grantUriPermissions设置为false，则不允许通过接受传递的权限方式进行访问，即B所调用的C的activity不能读content provider，就会报错
  部分URI的granting

  我们只希望部分的URI允许grant权限访问，而不是开放整个provider，如下：

  ```html
  <provider android:name=".PrivProvider"
      android:authorities="com.robert.propermission.PrivProvider"
      android:readPermission="com.robert.permission.READ_CONTENTPROVIDER"
      android:exported="true" >
      <grant-uri-permission android:pathPrefix="/hello" />
  </provider>
  ```

  我们将之允许前缀为hello的部分URI访问。一旦 我们设置了grant-uri-permission，则全局的android:grantUriPermissions属性将无效，无论设置true还 是flase，也都是只允许grant-uri-permission是声明的部分uri可以被grant权限访问。

  > android:grantUriPermssions:临时许可标志。
  > android:permission:Provider读写权限。
  > android:readPermission:Provider的读权限。
  > android:writePermission:Provider的写权限。
  > android:enabled:标记允许系统启动Provider。
  > android:exported:标记允许其他应用程序使用这个Provider。
  > android:multiProcess:标记允许系统启动Provider相同的进程中调用客户端。
  >
  > <path-permission>：只针对某一个路径开通权限，不允许访问其他路径
  > android:pathPattern：具体的路径

  

# Handler机制

## 一、Handler三连

### 1.Handler是什么

Android自定义的一套自线程与主线程通讯的消息传递机制

### 2.有什么用

把子线程中的UI更新信息，传递给主线程，以此完成UI更新操作

### 3.为什么要用Handler，不用可以吗？

不行，Handler是Android在设计之初就封装了一套消息创建、传递、处理的机制

Android要求在主线程更新UI，但是你想在子线程更新UI也不是不行。



## 二、Handler设计

### 1.概念设计

![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6dwibpE3teyUs9PFGVEnsRIRQ8hqNsF3O7N4Cp3fduCGuRTbiauJKS4LVBWhMM7phQ4UKAgWRqibqzg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

​		这就是整个Handler在Java层的流程示意图。可以看到，在Handler调用sendMessage方法以后，Message对象会被添加到MessageQueue中去。而这个MessageQueue就是被包裹在了Looper中。那么Looper对象是干什么的呢？它和Handler是什么关系呢？我们来看一下他们具体的职责把~

- Handle 消息机制中作为一个对外暴露的工具，其内部包含了一个 Looper 。负责Message的发送及处理。Handler.sendMessage() ：向消息队列发送各种消息事件；Handler.handleMessage()：处理相应的消息事件
- Looper 作为消息循环的核心，其内部包含了一个消息队列 MessageQueue ，用于记录所有待处理的消息；通过Looper.loop()不断地从MessageQueue中抽取Message，按分发机制将消息分发给目标处理者，可以看成是消息泵。注意，线程切换就是在这一步完成的。
- MessageQueue 则作为一个消息队列，则包含了一系列链接在一起的 Message ；不要被这个Queue的名字给迷惑了，就以为它是一个队列，**但其实内部通过单链表的数据结构来维护消息列表，等待Looper的抽取**。
- **Message 则是消息体，内部又包含了一个目标处理器 target ，这个 target 正是最终处理它的 Handler**

### 2.Handler

从我们大家最熟悉的sendMessage方法说起。sendMessage方法见名思意，就是发送一个信息，可是要发送到哪里去呢，这是代码：

```java
public final boolean sendMessage(@NonNull Message msg) {
        return sendMessageDelayed(msg, 0);
}
```

调用了sendMessageDelayed方法：

```java
public final boolean sendMessageDelayed(@NonNull Message msg, long delayMillis) {
        if (delayMillis < 0) {
            delayMillis = 0;
        }
        return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
}
```

继而调用sendMessagAtTime方法：

```java
public boolean sendMessageAtTime(@NonNull Message msg, long uptimeMillis) {
        MessageQueue queue = mQueue;
        if (queue == null) {
            RuntimeException e = new RuntimeException(
                    this + " sendMessageAtTime() called with no mQueue");
            Log.w("Looper", e.getMessage(), e);
            return false;
        }
        return enqueueMessage(queue, msg, uptimeMillis);
}
```

**其实无论你是如何使用Handler发送消息，结果都会走到enqueueMessage方法中。**

这是方法的调用链：

![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6dwibpE3teyUs9PFGVEnsRIGfSkW1DQbHyjKGop3z9W2b5I1nbwrDuzPjVJ1PVajG27ax1HETk1wg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

可以看到无论如何，最后都会走到enqueueMessage方法中。这个enqueueMessage方法具体做了什么事呢：

```java
private boolean enqueueMessage(@NonNull MessageQueue queue, @NonNull Message msg,
            long uptimeMillis) {
        msg.target = this;
        msg.workSourceUid = ThreadLocalWorkSource.getUid();

        if (mAsynchronous) {
            msg.setAsynchronous(true);
        }
        return queue.enqueueMessage(msg, uptimeMillis);
}
```

enqueueMessage一共做了两件事情，一个是给Message赋值，一个是调用传进来的这个MessageQueue的enqueueMessage方法。注意啊，最后这个enqueueMessage方法是在MessageQueue中的，已经不再是Handler的方法了，也就是说，调用走到了这里。事件的流向已经不归Handler管了。

Handler::enqueueMessage方法中第一行msg.target = this;，这个this是什么呢？这个this在handler方法中自然是handler本身了，也就是说这一行代码将handler自身赋值给了Message对象的target字段。我们可以看以下这个target字段的定义：

```java
//简化后的代码
public final class Message implements Parcelable{
    @UnsupportedAppUsage
    /*package*/ Handler target;
}                                                           
```

也就是说每个发出去的Message都持有把它发出去的Handler的引用，每个发出去的Message对象内部都会有个把它发出去的Handler对象的引用，也可以理解Message这么做的目的，毕竟Handler把它发射出去了，它不得知道是谁干的，好随后找它报仇么。那么我们继续下一步，msg.setAsynchronous(true)这一行代码是设置异步消息的，这里暂时先不管它。我们先看queue.enqueueMessage(msg, uptimeMillis)这行代码。也就是从这行代码，Message就可以和Handler说拜拜了您讷。

### 3.MessageQueue

Handler这个mQueue就是上文我们提到过的MessageQueue对象，在上面的介绍说也说了，这货就是个骗子，明明起名是Queue，却是单链表。你可能误会Google工程师了，名字也确实没什么错了，从机制上看确实很像队列。队列是什么特性啊，先进先出对吧。这个先后就是按时间来划分的，时间靠前的就在前面时间靠后的就在后面。而在这个单链表中也确实是这样实现的，按照时间的先后排序。这个就先不多讲了，一会讲如何实现的消息延时发送的时候会讲到这个。

到这里你可能有疑惑了，这个MessageQueue是什么鬼，从哪里冒出来的。你可能还记得，在上面的sendMessageAtTime方法中有这么一行：

```java
MessageQueue queue = mQueue;          
```

那么这个mQueue是在哪里被赋值的呢？当然是在构造方法中啦~

```java
public Handler(@Nullable Callback callback, boolean async) {
    if (FIND_POTENTIAL_LEAKS) {
        final Class<? extends Handler> klass = getClass();
        if ((klass.isAnonymousClass() || klass.isMemberClass() || klass.isLocalClass()) &&
                (klass.getModifiers() & Modifier.STATIC) == 0) {
            Log.w(TAG, "The following Handler class should be static or leaks might occur: " +
                klass.getCanonicalName());
        }
    }

    mLooper = Looper.myLooper();
    if (mLooper == null) {
        throw new RuntimeException(
            "Can't create handler inside thread " + Thread.currentThread()
                    + " that has not called Looper.prepare()");
    }
    mQueue = mLooper.mQueue;
    mCallback = callback;
    mAsynchronous = async;
}                                                     
```

不对啊， 你TM骗我，在最开始你继承的Handler可没有这几个参数。哎呀，小伙子别心急，你看这个无参构造方法不也调用的这个方法么。

```java
public Handler() {
        this(null, false);
}
```

在这个有参数的构造方法中呢，可以看到有这么两行：

```java
mLooper = Looper.myLooper();
if (mLooper == null) {
    throw new RuntimeException(
       "Can't create handler inside thread " + Thread.currentThread()
         + " that has not called Looper.prepare()");
}
mQueue = mLooper.mQueue;
```

我们在Handler中使用的mQueue就是在这里赋值的。这里的赋值可不简单，它拿的是人家Looper的MessageQueue作为自己的MessageQueue，而且在上面的代码中有一个很关键的点，就是调用Looper.myLooper()方法中获取这个Looper对象，如果是空的话就要抛出异常。这一点非常关键，我们先做个记号，一会回过头来会看这一行代码。你就会明白它的作用了。

继续看我们的MessageQueue。上面说到，最后发送消息都调用的是MessageQueue的queue.enqueueMessage(msg, uptimeMillis)方法。现在我们已经拿到了queue，进去看看这个方法它做了什么。

```java
// MessageQueue.java
//省略部分代码
boolean enqueueMessage(Message msg, long when) {

    synchronized (this) {
        if (mQuitting) {
            IllegalStateException e = new IllegalStateException(
                    msg.target + " sending message to a Handler on a dead thread");
            msg.recycle();
            return false;
        }

        msg.markInUse();
        msg.when = when;

        //【1】拿到队列头部
        Message p = mMessages;
        boolean needWake;

        //【2】如果消息不需要延时，或者消息的执行时间比头部消息早，插到队列头部
        if (p == null || when == 0 || when < p.when) {
            // New head, wake up the event queue if blocked.
            msg.next = p;
            mMessages = msg;
            needWake = mBlocked;
        } else {
            //【3】消息插到队列中间
            needWake = mBlocked && p.target == null && msg.isAsynchronous();
            Message prev;
            for (;;) {
                prev = p;
                p = p.next;
                if (p == null || when < p.when) {
                    break;
                }
                if (needWake && p.isAsynchronous()) {
                    needWake = false;
                }
            }
            msg.next = p; // invariant: p == prev.next
            prev.next = msg;
        }

        if (needWake) {
            nativeWake(mPtr);
        }
    }
    return true;
}
```

主要分为3个步骤（见以上代码标注）。

1. mMessages 是队列的第一消息，获取到它判断消息队列是不是空的，是则将当前的消息放到队列头部；
2. 如果当前消息不需要延时，或当前消息的执行时间比头部消息早，也是放到队列头部。
3. 如果不是以上情况，说明当前队列不为空，并且队列的头部消息执行时间比当前消息早，需要将它插入到队列的中间位置。


如何判断这个位置呢？依然是通过消息被执行的时间。

通过遍历整个队列，当队列中的某个消息的执行时间比当前消息晚时，将消息插到这个消息的前面。

可以看到，消息队列是一个根据消息【执行时间先后】连接起来的单向链表。想要获取可执行的消息，只需要遍历这个列表，对比当前时间与消息的执行时间，就知道消息是否需要执行了。好了，MessageQueue在Java层的分析到这里就结束了。

到这一步，消息已经添加到了这个名为队列实为单链表的队列中。

不对啊，我handleMessage方法如何被调用呢？消息添加进去就完了？说好的线程切换呢？

其实到这一步真的就结束了，最起码在Java层是结束了。消息到这一步被添加到了队列中，Handler和MessageQueue在发送的过程中做的工作已经做完了。但是既然有队列，那么不可能说光添加不读取把。不然我添加了有什么用？

是的，接下来就是Looper大展神威的时候到了。

### 4.Looper

Handler中的MessageQueue对象其实就是Handler中的Looper它的MessageQueue，Handler往MessageQueue中添加消息，其实就是往Handler的Looper所持有的MessageQueue中添加对象。可能有点绕，但是需要明白的是这个MessageQueue是Looper的，不是Handler的。明白了这一点，你就能很好的理解后面发生的事情。

可能有的小伙伴会说了，这个Looper哪来的，我创建Handler的时候从没看见过它出现啊。没错，在使用Handler的时候它确实没出现过，但是大家还记得Handler中两个参数的那个构造方法嘛？就是下面这个：

```java
//Handler.java
//省略部分代码
public Handler(@Nullable Callback callback, boolean async) {
    //敲黑板，划重点就是这一句！！！！
    mLooper = Looper.myLooper();
    if (mLooper == null) {
        throw new RuntimeException(
            "Can't create handler inside thread " + Thread.currentThread()
                    + " that has not called Looper.prepare()");
    }
    mQueue = mLooper.mQueue;
    mCallback = callback;
    mAsynchronous = async;
}
```

在这一句中Handler通过Looper.myLooper方法获取到了Looper对象，当然，也有可能没获取到。不过，你如果没获取到就惨了，就要抛异常了。

 这个Looper对象作为消息循环的核心，不断从它的MessageQueue中取出消息然后进行分发。

那我们看看这个Looper.myLooper()方法做了什么事情呢。它是如何返回一个Looper对象的呢？

```java
public static @Nullable Looper myLooper() {
        return sThreadLocal.get();
}
```

sThreadLocal又是什么鬼？咱们看一下它的定义。

```java
//sThreadLocal.get() will return null unless you've called prepare().
@UnsupportedAppUsage
static final ThreadLocal<Looper> sThreadLocal = new ThreadLocal<Looper>();
```

可以看到这个sThreadLocal是一个ThreadLocal类，并且它的泛型是Looper对象。ThreadLocal提供了线程的局部变量，每个线程都可以通过set()和get()来对这个局部变量进行操作，但不会和其他线程的局部变量进行冲突，实现了线程的数据隔离。简要言之：往ThreadLocal中填充的变量属于当前线程，该变量对其他线程而言是隔离的。

源代码中还有行注释，这行注释的意思是除非您已调用prepare()，否则sThreadLocal.get()将返回null。这行注释就有趣了，刚才我还寻思这个ThreadLocal的get方法得有数据才能返回，可这个数据是啥时候塞进去的呢？你这注释就告诉我了，只有我调用了prepare()方法，才有值啊。那我们就去看看这个方法做了些什么。

```java
public static void prepare() {
        prepare(true);
}

private static void prepare(boolean quitAllowed) {
        if (sThreadLocal.get() != null) {
            throw new RuntimeException("Only one Looper may be created per thread");
        }
        sThreadLocal.set(new Looper(quitAllowed));
}
```

看得出，最后调用了是prepare(boolean quitAllowed)方法，而这个方法首先判断，如果sThreadLocal有值，就抛异常，没有值才会塞进去一个值。其实很好理解，就是说prepare方法必须调用但也只能调用一次，不调用没有值，抛异常，调用多次也还抛异常。我好难哦~不过大家还记得上面我们重点关注的一个内容吗，在Handler中的有参构造函数中有这么一行代码会报异常：

```java
public static void prepare() {
        prepare(true);
}

private static void prepare(boolean quitAllowed) {
        if (sThreadLocal.get() != null) {
            throw new RuntimeException("Only one Looper may be created per thread");
        }
        sThreadLocal.set(new Looper(quitAllowed));
}
```

如果Looper为空就抛异常，现在我们知道了，什么时候Looper为空呢？没有调用prepare方法的时候会为null，也就是说在构造Handler之前，必须得有Looper对象，换言之，**在构造Handler之前，必须调用`Looper`的`prepare`方法创建`Looper`。**这句话非常重要，所以我又是下划线又是加粗的，一定要记住这句话。在后面自定义一个Looper的时候会用到。

接下来再看看这行sThreadLocal.set(new Looper(quitAllowed));做了什么吧，它是如何塞进去的呢？

```java
public void set(T value) {
        Thread t = Thread.currentThread();
        ThreadLocalMap map = getMap(t);
        if (map != null)
            map.set(this, value);
        else
            createMap(t, value);
}
```

set方法首先获取到了当前的线程，然后获取一个map。这个map是以键值对形式存储内容的。如果获取的map为空，就创建一个map。如果不为空就塞进去值。要注意的是，这里面的key是当前的线程，这里面的value就是Looper。也就是说，线程和Looper是一一对应的。也就是很多人说的Looper和线程绑定了，其实就是以键值对形式存进了一个map中。没什么高大上的。你来你也行。

而这个Looper的构造方法我们也得去看一下：

```java
private Looper(boolean quitAllowed) {
        mQueue = new MessageQueue(quitAllowed);
        mThread = Thread.currentThread();
}
```

在Looper的构造方法中，可以看到它创建了一个MessageQueue，没错就是那个被Handler无耻使用的MessageQueue。需要注意的一点，上面的分析中提到了prepare方法必须调用但也只能调用一次，调用以后就会创建Looper对象，也就是说一个线程中只会创建一个Looper对象，而一个Looper对象也只会创建一个MessageQueue对象。

梳理一下这个流程哈~

首先创建一个无参数的Handler，在这个Handler的构造方法中又去获取Looper对象，当然获取Looper对象其实是为了它的MessageQueue，Handler巴结上了人家Looper对象的MessageQueue以后，发送消息的时候，把要发送的消息给了MessageQueue，添加到了队列中。是不是感觉缺少了什么？没错，好像在这个里面Looper的作用没体现出来，说好的分发消息呢？而且你刚刚说了得调用prepare()方法才会创建Looper，可我没调用过这个方法啊。**那这个Looper谁创建的？**

Looper在创建的时候会被当成value塞入到一个map中去，这个map是ThreadLocal。而key就是创建Looper时所在的线程。也就是所谓的Looper和线程绑定。我们一般在用的时候从没创建过Looper，但是我们知道handle中的回调handleMessage方法是运行在主线程中的。Looper的职责不就是分发消息么，也就是说Looper对象在主线程中把消息分发给了Handler。那么这下就明白了，在我们没创建Looper的时候，Looper所在的线程是主线程，换言之，与这个Looper绑定的线程就是主线程。

明白了，我这就去和面试官对线。

既然是主线程，那么大家应该知道，主线程是谁创建的？ActivityThread类。ActivityThread类也正是整个app的入口。以前我也很好奇，既然Android是用Java写的，按理说Java不应该是有个什么main方法么？怎么我写Android没用过这个main方法呢？其实呢，在ActivityThread中就有这个main方法，它是程序的入口，也就说当你点开app以后，首先会进入到这个main方法中，然后做了一大堆事情，这里就不分析了。你只需要知道，这个main方法才是真正的入口。

那我们来看看这个main方法到底干了什么事情：

```java
//ActivityThread.java
//省略部分代码
public static void main(String[] args) {
        Trace.traceBegin(Trace.TRACE_TAG_ACTIVITY_MANAGER, "ActivityThreadMain");
        Process.setArgV0("<pre-initialized>");
        //1 敲黑板，划重点，就是这一句！
        Looper.prepareMainLooper();
        ActivityThread thread = new ActivityThread();
        thread.attach(false, startSeq);

        if (sMainThreadHandler == null) {
            sMainThreadHandler = thread.getHandler();
        }

        if (false) {
            Looper.myLooper().setMessageLogging(new
                    LogPrinter(Log.DEBUG, "ActivityThread"));
        }

        // End of event ActivityThreadMain.
        Trace.traceEnd(Trace.TRACE_TAG_ACTIVITY_MANAGER);
        //2 敲黑板，划重点，这一句！
        Looper.loop();

        throw new RuntimeException("Main thread loop unexpectedly exited");
    }
```

这段代码是不是很符合我们平常写的java程序呢？熟悉的main方法又回来了。main方法中可以看到，它调用了Looper的prepareMainLooper方法：

```java
public static void prepareMainLooper() {
        //设置不允许退出的Looper
        prepare(false);
        synchronized (Looper.class) {
            if (sMainLooper != null) {
                throw new IllegalStateException("The main Looper has already been prepared.");
            }
            sMainLooper = myLooper();
        }
}
```

可以看到注释1，这个方法最终还是调用了Looper的prepare方法，这个方法干嘛的？创建Looper并且把它和当前线程一起塞进map中的啊。当前线程是哪个线程？主线程啊！

一切到这里就真相大白了，在APP启动的时候，入口方法中已经自动帮我们创建好了Looper，并且也自动的帮我们和主线程绑定了。也就是说我们平常用的Handler中的Looper就是主线程中创建的这个Looper。细心的小伙伴应该会发现，这个prepareMainLooper方法你是不能调用的。为啥？因为这个方法在入口的时候执行了一次，所以里面的sMainLooper不为Null了，如果你在调用一次，不就要抛异常了么~


现在Looper也有了，Looper的MessageQueue也有了。接下来该分发消息了吧？我Handler发送消息可是已经很久过去了，你这里分析一大通，我还干不干活了？好，我们现在先假设一个场景。

你买了一个快递，你知道迟早会给你送到，但是不确定到底什么时候才会送到。你想早点拿到快递应该怎么做？

你会不停的问快递公司，我的快递到哪了，到哪了。当然，现实中一般都是等快递员打电话才去拿快递~问题在于，这是程序。

Looper虽说要分发消息，但是它又不知道你什么时候会发送消息，只能开启一个死循环，不断的尝试从队列中拿数据。这个死循环在哪里开始的？没错就是注释2处，Looper.loop()开启了一个死循环，然后不断的尝试去队列中拿消息。

```java
// Looper.java
public static void loop() {

    //拿到当前线程的Looper
    final Looper me = myLooper();

    if (me == null) {
        throw new RuntimeException("No Looper; Looper.prepare() wasn't called on this thread.");
    }

    //拿到Looper的消息队列
    final MessageQueue queue = me.mQueue;

    // 省略一些代码...
    //1 这里开启了死循环
    for (;;) {
        Message msg = queue.next(); // might block
        if (msg == null) {
            // No message indicates that the message queue is quitting.
            return;
        }

        try {
            msg.target.dispatchMessage(msg);
            //省略一些代码...
        } catch (Exception exception) {
            //省略一些代码...
            throw exception;
        } finally {
            //省略一些代码...
        }
        //省略一些代码...
        msg.recycleUnchecked();
    }
}
```

在循环中Looper不停的取出消息，拿到Message对象以后，会去调用Message的target字段的dispatchMessage方法，这个target字段还有印象吗？没错，就是发送它的Handler，message在被发送出去的时候就已经暗暗记下了是谁发送出去的。现在轮到它报仇了~

我们可以跟进看一下这个dispatchMessage方法：

```java
//Handler.java
public void dispatchMessage(@NonNull Message msg) {
        if (msg.callback != null) {
            handleCallback(msg);
        } else {
            if (mCallback != null) {
                if (mCallback.handleMessage(msg)) {
                    return;
                }
            }
            handleMessage(msg);
        }
}
```

可以看到，消息会先分发给Meesgae的callback，我们没有定义这个callback，那我们接下来看，还有一个mCallback。这个mCallback是创建Handler的时候可以选择传一个CallBack回调，里面依然是handleMessage方法。也就是说你可以自定义一个类继承Handler，重写handleMessage方法，也可以直接new一个Handler传一个回调。当然，这个都很简单，我就不再赘述了，大家可以自行尝试体验。

我们关注重点，当Looper拿到Message以后，并且根据Message的target字段找到了发送消息的Handler，紧接着调用了Handler的handleMessage方法。重点来了，这个Looper是在哪个线程运行的？主线程，它调用方法是在哪个线程运行的？依然是主线程！handleMessage方法此时在哪个线程运行的？依然是主线程！不知不觉中，线程已经切换过来了，神奇不？其实并不神奇，其实就是主线程中的Looper不断的尝试调用handleMessage方法，如果有消息就调用成功了，此时handleMessage方法就是在主线程中调用的。而handler在哪个线程，Looper并不关心，我反正只在主线程调用你的handleMessage方法。这就是线程切换的本质。就是没有线程切换，主线程的Looper不断的尝试调用而已。

可能有的小伙伴已经懵逼了，我们再次从头到尾梳理一下哈~

1. **mainThread中ActivityThread首先创建了一个运行在主线程的Looper，并且把它和主线程进行了绑定。**
2. **Looper又创建了一个MessageQueue，然后调用Looper.loop方法不断地在主线程中尝试取出Message**
3. **Looper如果取到了Message，那么就在主线程中调用发送这个Message的Handler的handleMessage方法。**
4. **我们在主线程或者子线程中通过Looper.getMainLooper为参数创建了一个Handler。**
5. **在子线程中发送了Message，主线程中的Looper不断循环，终于收到了Message，在主线程中调用了这个Handler的handleMessage方法。**

### 5. Looper和ANR

很多面试官喜欢问，Looper的loop方法是个死循环，而loop方法又是运行在主线程的，主线程上有死循环为什么不会导致ANR存在呢？

其实这里面很有趣的一个点就是，很多小伙伴把Looper的loop方法当做一个普通方法来看待，所以才会有这样的疑问。但是这个loop方法并不是一个普普通通的方法。

**Android应用程序的主线程在进入消息循环过程前，会在内部创建一个Linux管道（Pipe），这个管道的作用是使得Android应用程序主线程在消息队列为空时可以进入空闲等待状态，并且使得当应用程序的消息队列有消息需要处理时唤醒应用程序的主线程。**

我们先思考一点，如果我们写一个app，里面一行代码也不写的话，app会不会崩溃？

答案显而易见，是不会的。

可是在上面提到了，本质上App就是一个Java程序，Java程序就有main方法，在ActivityThread类中也确实有这个main方法。我们一般写java程序的时候，是不是main方法中的代码执行完，程序也就结束了。但是app并没有，只要你不退出，它一直运行。那这是为什么呢？

没错，让程序不退出的话，写一个死循环，那么main方法中的代码永远不会执行完，这样程序就不会自己退出了。Android当然也是这么干的，而且不止Android，基本上所有的GUI程序都是这么干的。正是因为Looper.loop方法这个死循环，它阻塞了主线程，所以我们的app才不会退出。那你可能有疑问了，**那既然这里有死循环了，那我其他的代码怎么运行？界面交互怎么办？你问到点子上了。**

本质上Android就是事件驱动的程序，界面刷新也好，交互也好，本质上都是事件，这些事件最后通通被作为了Message发送到了MessageQueue中。由Looper来进行分发，然后在进行处理。**用人话来说就是，我们的Android程序就是运行在这个死循环中的。一旦这个死循环结束，app也就结束了。**

那么ANR是什么呢？ANR是Application Not Responding也就是Android程序无响应。为什么没响应呢？因为主线程做了耗时操作啊。可我还是不明白，**明明Looper的loop方法就是阻塞了主线程，为什么不ANR呢。**那我们就来说道说道，**什么是响应？响应就是界面的刷新，交互的处理等等对吧。那么这个响应是谁来响应的？没错，就是loop方法中进行响应的。没响应什么意思？就是loop方法中被阻塞了，导致无法处理其他的Message了。**

结论来了，主线程做耗时操作本质上不是阻塞了主线程，而是阻塞了Looper的loop方法。导致loop方法无法处理其他事件，导致出现了ANR事件。

### 6.Handler在Java层要注意的点

##### 子线程Looper

如果要创建Handler，必须通过Looper.prepare()方法创建Looper，在主线程中ActivityThread已经帮我们创建好了，我们不需要自己去创建，但如果在子线程中创建Handler，要么使用Looper的mainLooper，要么自己调用Looper.prepare()方法创建属于这个线程的looper对象。如下是创建了一个子线程的Looper对象：

```java
class LooperThread extends Thread {
    public Handler mHandler;
    public void run() {
        Looper.prepare();  
        mHandler = new Handler() {  
            public void handleMessage(Message msg) {
                //TODO 定义消息处理逻辑. 
            }
        };
        Looper.loop(); 
    }
}
```

##### 消息池

在生成消息的时候，最好是用 Message.obtain() 来获取一个消息，这是为什么呢？

```java
// Message.java

public static Message obtain() {
    synchronized (sPoolSync) {
        if (sPool != null) {
            Message m = sPool;
            sPool = m.next;
            m.next = null;
            m.flags = 0; // clear in-use flag
            sPoolSize--;
            return m;
        }
    }
    return new Message();
}
```

可以看到，obtain方法是将一个Message对象的所有数据清空，然后添加到链表头中。sPool就是个消息池，默认的缓存是50个。而且在Looper的loop方法中最后一行是这样的：

```java
msg.recycleUnchecked();
```

Looper在分发结束以后，会将用完的消息回收掉，并添加到回收池里。

### 7.Handler导致的内存泄露问题

什么是内存泄露？简而言之就是该回收的东西没有回收。在Handler中一般是这样使用：

```java
class HandlerActivity: AppCompatActivity() {

    private val mHandler = MyHandler()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 在子线程中通过自定义的 Handler 发消息
        thread {
             mHandler.sendEmptyMessageDelayed(1, 1000)
        }
    }

    // 自定义一个 Handler
    class MyHandler: Handler() {
        override fun handleMessage(msg: Message) {
            Log.i("HandlerActivity", "主线程：handleMessage: ${msg.what}")
        }
    }
}
```

乍一看没有问题，但是有没有想过一个问题，就是说再发送延时消息之前，app推出了，那么handleMessage方法还会执行吗？答案是会的。为什么？我明明退出了，为什么还会执行呢？其实这和java有关系。

MyHandler 是 HandlerActivity 的内部类，会持有 HandlerActivity 的引用。在进入页面以后，发送了一个延时 1s 的消息，如果 HandlerActivity 在 1s 内退出了，由于 Handler 会被 Message 持有，保存在其 target 变量中，而 Message 又会被保存在消息队列中，这一系列关联，导致 HandlerActivity 在退出的时候，依然会被持有，因此不能被 GC 回收，这就是内存泄漏！当这个 1s 延时的消息被执行完以后，HandlerActivity 会被回收。

虽然最终结果还是会被回收，但是内存泄露问题我们也必须去解决，如何解决？

1. 将MyHandler改为静态类，这样它将不再持有外部类的引用。可以将HandlerActivity作为弱引用放到MyHandler中使用，页面退出的时候可以被及时回收。
2. 页面退出的时候，在onDestroy中，调用Handler的removeMessages方法，将所有的消息remove掉，这样也能消除持有链。

##### 同步消息屏障

什么是同步消息屏障？

在Looper的loop方法中通过Message msg = queue.next();这么一行代码拿到Message进行分发，这个MessageQueue的next方法中有这么一行：

```java
//MessageQueue.java
//省略部分代码
Message next() {

        for (;;) {
            if (nextPollTimeoutMillis != 0) {
                Binder.flushPendingCommands();
            }
            nativePollOnce(ptr, nextPollTimeoutMillis);
            synchronized (this) {
                // Try to retrieve the next message.  Return if found.
                final long now = SystemClock.uptimeMillis();
                Message prevMsg = null;
                Message msg = mMessages;
                //1 这一行很关键，同步消息屏障的关键点所在
                if (msg != null && msg.target == null) {
                    do {
                        prevMsg = msg;
                        msg = msg.next;
                    } while (msg != null && !msg.isAsynchronous());
                }

            }

        }
    }
```

注释1下面的这一行代码，首先会判断msg不为null，然后紧接着判断msg的target为null。我们知道message的target就是发送它的handler，所有的message都有一个handler，这里怎么可能没有handller呢？针对同步消息还真的是所有的message都有handler，而这里是异步消息。满足target == null的消息就是异步消息。同步屏障是用来阻挡同步消息执行的。说得好，那么同步屏障有什么用呢？

似乎在日常的应用开发中，很少会用到同步屏障。那么，同步屏障在系统源码中有哪些使用场景呢？Android 系统中的 UI 更新相关的消息即为异步消息，需要优先处理。简而言之，如果在启动绘制之前，用户（开发者）插入了一个非常耗时的消息到队列中，那就会导致 UI 不能按时绘制，导致卡顿掉帧。，同步消息屏障就可以用来保证 UI 绘制的优先性。

### 8. Handler在C++层

下面主要讲解Handler在C++层是如何工作并实现的。

首先，细心的小伙伴们可能会有疑问。Looper一直处于死循环中，就像老师一直不断的问学习委员要作业批改，老师也是人，不会累么？你问对了，老师当然不会一直不断的问学习委员要作业，正常情况下，是有人交了作业以后，学习委员送过来，老师才会去批改。没有作业的时候，老师可能在休息，可能在玩游戏。Looper也是一样，在消息队列为空的时候，Looper实际上处于休眠状态，只要当有Handler发送消息的时候，Looper才会被唤醒，去进行分发消息。那么是怎么实现的呢？

在整个消息机制中，MessageQueue是连接Java层和Native层的纽带，换言之，Java层可以向MessageQueue消息队列中添加消息，Native层也可以向MessageQueue消息队列中添加消息。

这是MessageQueue中的Native方法：

```java
// MessageQueue.java

private native static long nativeInit();
private native static void nativeDestroy(long ptr);
private native void nativePollOnce(long ptr, int timeoutMillis); 
private native static void nativeWake(long ptr);
private native static boolean nativeIsPolling(long ptr);
private native static void nativeSetFileDescriptorEvents(long ptr, int fd, int events);
```

在MessageQueue的构造方法中是这样的：

```java
//MessageQueue.java
MessageQueue(boolean quitAllowed) {
        mQuitAllowed = quitAllowed;
        mPtr = nativeInit();
}
```

调用了nativeInit方法，在native层创建了native层的MessageQueue,mPtr是保存了NativeMessageQueue的指针，后续的线程挂起和线程的唤醒都要通过这个指针来完成，其实就是通过Native层的MessageQueue来完成。

```c++
//android_os_MessageQueue.cpp
static jlong android_os_MessageQueue_nativeInit(JNIEnv* env, jclass clazz) {
    //初始化native消息队列
    NativeMessageQueue* nativeMessageQueue = new NativeMessageQueue();
    nativeMessageQueue->incStrong(env); //增加引用计数
    return reinterpret_cast<jlong>(nativeMessageQueue);
}
```

这个是NativeMessageQueue的构造方法：

```c++
//android_os_MessageQueue.cpp
NativeMessageQueue::NativeMessageQueue()
            : mPollEnv(NULL), mPollObj(NULL), mExceptionObj(NULL) {

    mLooper = Looper::getForThread(); //功能类比于Java层的Looper.myLooper();
    if (mLooper == NULL) {
        mLooper = new Looper(false); //创建native层的Looper
        Looper::setForThread(mLooper); //保存native层的Looper到TLS,功能类比于Java层的ThreadLocal.set();
    }
}
```

Looper的构造方法是这样的：

```c++
//Looper.cpp
Looper::Looper(bool allowNonCallbacks) :
        mAllowNonCallbacks(allowNonCallbacks), mSendingMessage(false),
        mPolling(false), mEpollFd(-1), mEpollRebuildRequired(false),
        mNextRequestSeq(0), mResponseIndex(0), mNextMessageUptime(LLONG_MAX) {
    mWakeEventFd = eventfd(0, EFD_NONBLOCK); //构造唤醒事件的fd
    AutoMutex _l(mLock);
    rebuildEpollLocked();  //重建Epoll事件
}

void Looper::rebuildEpollLocked() {
    if (mEpollFd >= 0) {
        close(mEpollFd); //关闭旧的epoll实例
    }
    mEpollFd = epoll_create(EPOLL_SIZE_HINT); //创建新的epoll实例，并注册wake管道
    struct epoll_event eventItem;//新建唤醒监听事件
    memset(& eventItem, 0, sizeof(epoll_event)); //把未使用的数据区域进行置0操作
    eventItem.events = EPOLLIN; // 设置监听内容可读事件
    eventItem.data.fd = mWakeEventFd;
    //将唤醒事件(mWakeEventFd)添加到epoll实例(mEpollFd)
    int result = epoll_ctl(mEpollFd, EPOLL_CTL_ADD, mWakeEventFd, & eventItem);

    for (size_t i = 0; i < mRequests.size(); i++) {
        const Request& request = mRequests.valueAt(i);
        struct epoll_event eventItem;
        request.initEventItem(&eventItem);
        //将request队列的事件，分别添加到epoll实例
        int epollResult = epoll_ctl(mEpollFd, EPOLL_CTL_ADD, request.fd, & eventItem);
    }
}
```

等等，你上来给我这一大段C++代码，我怎么可能看得懂。还有这个epoll是什么？不是讲如何Looper怎么休眠和唤醒的么？

没错，就是讲的Looper怎么休眠和唤醒的。Looper的休眠和唤醒都是在Native层实现的，**实现的原理是Linux上的epoll机制。**

##### 什么是epoll机制呢？

epoll你可以简单的理解为一个监听事件，在Linux上通过epoll机制监听一个事件，没什么事的时候我就让出CPU，进行休眠，当这个事件触发的时候我就从沉睡中唤醒开始处理。就像按钮的点击事件一样，点击了，监听到这个点击事件就会触发按钮的onClick方法。不过在LInxu上是通过文件的读写来完成的。类比于

```c++
include <sys/epoll.h>

// 创建句柄 相当于初始化onClickListener
int epoll_create(int size);
// 添加/删除/修改 监听事件  相当于addOnClicklistener
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
// 进入等待  这就相当于onCLick方法了
int epoll_wait(int epfd, struct epoll_event * events, int maxevents, int timeout);
```

epoll_wait就类似于Java中的onCLick方法，当监听的文件有变化的时候，它就会收到结果。其实更像是Kotlin协程中的suspend方法，就一直在等着，阻塞着，有结果才会进行下一步。onClick方法是使用接口回调的形式来实现的，是非阻塞的。而epoll_wait方法是阻塞的。

在上面的Looper构造方法中，调用了rebuildEpollLocked方法，这个方法就是设置监听器的，可以理解为setOnClickListener，不过它监听的是文件的可读事件。即eventItem.events = EPOLLIN;这行代码。什么是可读事件？就是说，文件里面有内容了是不是就可以读了，没错就是这样喵~

好了，事件也已经监听了，那么Looper是在哪沉睡的呢？

是在MessageQueue中的这行代码：

```java
//MessageQueue.java
Message next() {
    final long ptr = mPtr;
    if (ptr == 0) {
        return null;
    }

    for (;;) {
        ...
        nativePollOnce(ptr, nextPollTimeoutMillis); //阻塞操作
        ...
}
```

就是通过这行代码进行阻塞操作。调用关系是这样的：

MessageQueue::nativePollOnce->NativeMessageQueue::pollOnce()->Looper::pollOnce()->Looper::pollInner

```c++
int Looper::pollInner(int timeoutMillis) {
    struct epoll_event eventItems[EPOLL_MAX_EVENTS];
    //1. 等待事件发生或者超时，如果nativeWake()方法中向管道写端写入字符，则该方法会返回； 
    int eventCount = epoll_wait(mEpollFd.get(), eventItems, EPOLL_MAX_EVENTS, timeoutMillis);

    mPolling = false;

    mLock.lock();

    if (mEpollRebuildRequired) {
        mEpollRebuildRequired = false;
        rebuildEpollLocked();
        goto Done;
    }

    if (eventCount < 0) {
        if (errno == EINTR) {
            goto Done;
        }
        result = POLL_ERROR;
        goto Done;
    }

    if (eventCount == 0) {
        result = POLL_TIMEOUT;
        goto Done;
    }

    //循环遍历，处理所有的事件
    for (int i = 0; i < eventCount; i++) {
        int fd = eventItems[i].data.fd;
        uint32_t epollEvents = eventItems[i].events;
        //唤醒事件
        if (fd == mWakeEventFd.get()) {
            if (epollEvents & EPOLLIN) {
                ////已经唤醒了，则读取并清空管道数据【7】
                awoken();
            } else {
                ALOGW("Ignoring unexpected epoll events 0x%x on wake event fd.", epollEvents);
            }
        } else {
            // 处理其他事件，Handler没有
            // 省略一些代码...
        }
    }
Done: ;

    //省略一些代码...

    // Release lock.
    mLock.unlock();
    //省略一些代码...  
    return result;
}
```



代码到了注释1处就开始了阻塞，也就是所谓的休眠。那么什么时候才能唤醒它呢？超时了，或者文件发生了变化，可以读了就可以唤醒了。注意，这个超时就是在Java层设置的延时发送，也就是说Java的sendMessageDelayed方法最后是通过epoll设置超时的机制实现延迟发送的。

不知道大家注意到没有，在我们发送Message的时候有这么一行代码：

```java
// MessageQueue.java

boolean enqueueMessage(Message msg, long when) {

    // 省略一些代码...

    synchronized (this) {

        msg.markInUse();
        msg.when = when;

        //拿到队列头部
        Message p = mMessages;
        boolean needWake;

        //如果消息不需要延时，或者消息的执行时间比头部消息早，插到队列头部
        if (p == null || when == 0 || when < p.when) {
            // New head, wake up the event queue if blocked.
            msg.next = p;
            mMessages = msg;
            needWake = mBlocked;
        } else {
            //消息插到队列中间
            needWake = mBlocked && p.target == null && msg.isAsynchronous();
            Message prev;
            for (;;) {
                prev = p;
                p = p.next;
                if (p == null || when < p.when) {
                    break;
                }
                if (needWake && p.isAsynchronous()) {
                    needWake = false;
                }
            }
            msg.next = p; // invariant: p == prev.next
            prev.next = msg;
        }

        if (needWake) {
            // 敲黑板划重点：唤醒
            nativeWake(mPtr);
        }
    }
    return true;
}
```



在最后nativeWake(mPtr);这行代码进行了唤醒。不过必须neekWake为true的时候才会唤醒，那么neekWake什么时候才是True呢？

两种情况会唤醒线程：

1. （队列为空，消息无需延时或消息执行时间比队列头部消息早) && (线程处于挂起状态时（mBlocked = true）)
2. 【线程挂起（mBlocked = true）&& 消息循环处于同步屏障状态】，这时如果插入的是一个异步消息，则需要唤醒。



唤醒操作具体是如何去做的？

调用链是这样的：

MessageQueue::nativeWake—>android_os_MessageQueue_nativeWake()—>NativeMessageQueue::wake()—>Looper::wake()

```c++
//Looper.cpp
void Looper::wake() {
    uint64_t inc = 1;
    // 向管道mWakeEventFd写入字符1
    ssize_t nWrite = TEMP_FAILURE_RETRY(write(mWakeEventFd, &inc, sizeof(uint64_t)));
    if (nWrite != sizeof(uint64_t)) {
        if (errno != EAGAIN) {
            ALOGW("Could not write wake signal, errno=%d", errno);
        }
    }
}
```

前面说了，epoll_wait在监听文件的可读事件，那么现在有消息来了，我要触发这个事件只需要往文件里随便写点什么就可以，Looper里面只是写了一个字符1。成功的唤醒了线程。然后开始轮询取出消息分发。



### 9.总结

Handler在C++层也有自己的一套消息轮询机制，和Java的基本一样，这里就不做分析了。

Handler是构成整个Android系统的基础，正是Looper的死循环才让Android程序能够不退出。所有的类似于屏幕刷新，UI互动都是一种事件，通过Handler发送给了Looper来进行分发。整个Android程序可以说就是运行在这个死循环中。

Looper就是不断批改作业的老师，MessageQueue就是催你交作业的学习委员，Message就是作业，上面写了写作业人的名字，Handler就是写作业的小明。

在一个线程中只能有一个Looper，也只能有一个MessageQueue，但是可以有多个Handler，MessageQueue也可以处理多个Handler发来的消息。

Looper的唤醒与挂起是靠Linux中的epoll机制来实现的，通过对文件的可读事件的监听来实现唤醒。

整个过程中，MessageQueue是实现Java层与C++层的互动的纽带，Native方法基本都是靠MessageQueue来实现的。

Handler与线程的绑定是依靠ThreadLocal中的map来实现的。另外，消息处理流程是先处理Native Message，再处理Native Request，最后处理Java Message。理解了该流程，也就明白有时上层消息很少，但响应时间却较长的真正原因。

# Context

文章开头，先来看一段代码：

```java
public class ContextActivity extends AppCompatActivity {
	@Override    
  protected void onCreate(@Nullable Bundle savedInstanceState) {        	
    super.onCreate(savedInstanceState); 
    setContentView(R.layout.activity_context);
    Log.e("context", "getApplication in Activity: " + getApplication().getClass().getName());
    Log.e("context", "getApplicationContext in Activity: " + getApplicationContext().getClass().getName());
    Log.e("context", "getBaseContext in Activity: " + getBaseContext().getClass().getName());
    startService(new Intent(this,ContextService.class));
  }
}
```

你能准确的说出这三行打印语句的执行结果吗？如果不能，你需要认真阅读这篇文章。

## 一、什么是Context

`Context` 是一个抽象类。既然是抽象类，那么它就代表了一类具体对象的通用特征。

先来看一下 Context 的类图：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ibqxgLOJeicHRlyhMyt8ASjP8QxO5bxvIafEicbumXNEmkB9b7JsVEKqoMKWODrvfz91mHEm91XZEGLvNzKibZ4tHg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

其中看到了我们很熟悉的 **Activity**、**Service**、**Application**，这些都是 `Context` 的具体实现类，也就是说 Context 抽象了这些类的通用特征和功能：

- 获取系统资源，`getResources()`，`getAssets()` 等
- 启动各种系统组件
- 获取系统服务
- ......

这些与系统环境息息相关的功能都是由 Context 提供的，所以一般将其称为 **上下文**，它其实就是对当前运行环境的具体描述，为系统组件的正常运行提供必要的环境和资源。

在上面的类图中，可能有两个读者比较陌生的类，**ContextWraaper** 和 **ContextImpl**。

`ContextImpl` 很好理解，它就是 Context 的具体实现类。Context 类中的所有抽象方法都是在 ContextImpl 中实现的。

```java
class ContextImpl extends Context { 
  //......
  @Override    
  public AssetManager getAssets() {        
    return getResources().getAssets();    
  }
  @Override    
  public Resources getResources() {        
    return mResources;   
  }
  @Override    
  public PackageManager getPackageManager() {        
    if (mPackageManager != null) {            
      return mPackageManager;       
    }
    IPackageManager pm = ActivityThread.getPackageManager();        
    if (pm != null) {           
      // Doesn't matter if we make more than one instance.            
      return (mPackageManager = new ApplicationPackageManager(this, pm));        }
      return null;    
  }
  @Override    
  public ContentResolver getContentResolver() {        
    return mContentResolver;    
  }
  @Override    
  public Looper getMainLooper() {
    return mMainThread.getLooper();   
  }
  //......
}
```

ContextWraaper 其实也很简单，直接看它的实现代码：

```java
public class ContextWrapper extends Context {    
  @UnsupportedAppUsage    
  Context mBase;
  public ContextWrapper(Context base) {        
    mBase = base;   
  }       
  /**     * 在这个方法中给 mBase 赋值     */    
  protected void attachBaseContext(Context base) { 
    if (mBase != null) {         
      throw new IllegalStateException("Base context already set");    
    }      
    mBase = base;  
  }
  public Context getBaseContext() {     
    return mBase;   
  }
  @Override   
  public AssetManager getAssets() {        
    return mBase.getAssets(); 
  }
  @Override  
  public Resources getResources() {     
    return mBase.getResources();   
  }
  //......
}
```

Context 是基本的抽象类，无论是实现类，还是装饰类，都直接或间接的实现它。ContextImpl 是 Context 的直接实现类，但各个组件并不是直接继承 ContextImpl，而是通过装饰类 ContextWrapper 来持有 ContextImpl。这是为什么呢？对于 Activity 和 Service 来说，它们都需要系统上下文运行环境，但它们又是不同的。Activity 需要显示到前台，它有页面，它需要主题，于是有了继承自 ContextWrapper 的 `ContextThemeWrapper`，扩展了功能，给 Activity 提供了主题。同时，Activity、Service、Application 这些具体组件本身又扩展出了不同的生命周期功能。

**所以，装饰器模式通过组合和扩展装饰类，来给不同的具体对象提供了不同的功能扩展。**

`Activity`、`Service`、`Application` 最终都是继承自装饰类 `ContextWrapper` ，`ContextWrapper` 通过 `attachBaseContext()` 方法来获取实际做事的 `ContextImpl` 对象。所以这些组件的创建过程中，一定会在某一时机调用 `attachBaseContext()` 方法对 `mBase` 对象进行赋值，让我们从源码里面找找答案。

## 二、四大组件和 Context

### 1.Activity 和 Context

先说 `Activity`，Activity 的启动过程极其复杂，我们就直接从 `ActivityThread` 的 `performLaunchActivity()` 方法看起。

```java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {        
  ActivityInfo aInfo = r.activityInfo;        
  if (r.packageInfo == null) {            
    // 1. 获取 LoadedApk 对象            
    r.packageInfo = getPackageInfo(aInfo.applicationInfo, r.compatInfo,Context.CONTEXT_INCLUDE_CODE);        
  }
  //......
  // 2. 创建 ContextImpl 对象       
  ContextImpl appContext = createBaseContextForActivity(r);     
  Activity activity = null;        
  try {            
    java.lang.ClassLoader cl = appContext.getClassLoader();          
    // 3. 反射创建 Activity 对象           
    activity = mInstrumentation.newActivity(                  
      cl, component.getClassName(), r.intent);       
    //......    
  } catch (Exception e) {   
    //......       
  }
  try {           
    // 4. 创建 Application 对象         
    Application app = r.packageInfo.makeApplication(false, mInstrumentation);
    if (activity != null) {              
      //......                
      appContext.setOuterContext(activity);		
      // 5. 绑定 activity                
      activity.attach(appContext, this, getInstrumentation(), 
                      r.token,r.ident, app, r.intent, r.activityInfo, title, r.parent,r.embeddedID, 
                      r.lastNonConfigurationInstances, config,r.referrer, r.voiceInteractor, window, 
                      r.configCallback);
      //......               
      int theme = r.activityInfo.getThemeResource();            
      if (theme != 0) {              
        // 设置主题                   
        activity.setTheme(theme);      
      }
      // 6. 回调 onCreate()               
      if (r.isPersistable()) {              
        mInstrumentation.callActivityOnCreate(activity, r.state, r.persistentState);          
      } else {        
        mInstrumentation.callActivityOnCreate(activity, r.state);   
      }        
      //......        
      r.activity = activity;      
    }
    r.setState(ON_CREATE);
    mActivities.put(r.token, r);
  } catch (SuperNotCalledException e) {         
    throw e;    
  } catch (Exception e) {     
    //......    
  }        
  return activity;   
}
```

整理一下大致的执行流程：

1. 获取 LoadedApk 对象，表示加载过的 Apk ，通常一个 App 对应着一个 LoadedApk
2. 通过 `createBaseContextForActivity()` 方法创建 ContextImpl 对象
3. 反射创建 Activity 对象
4. 创建 Application 对象，这里也是用的反射。如果开发者没有声明自己的 Application 的话，就是默认的 `androoid.app.Application`
5. 调用 `activity.attach()` ，这个方法很重要，后面详细说
6. 回调 `onCreate()`

接着就是 Activity 正常的生命周期流程了。

重点看一下 `createBaseContextForActivity()` 方法和 `attach()` 方法。

```java
private ContextImpl createBaseContextForActivity(ActivityClientRecord r) {          
  ContextImpl appContext = ContextImpl.createActivityContext(    
    this, r.packageInfo, r.activityInfo, r.token, displayId, r.overrideConfig);   
  //......       
  return appContext;    
}
```

调用了 `ContextImpl.createActivityContext()` 方法。

```java
static ContextImpl createActivityContext(ActivityThread mainThread, 
                                         LoadedApk packageInfo, ActivityInfo activityInfo, 
                                         IBinder activityToken, int displayId, 
                                         Configuration overrideConfiguration) {    
  //......       
  // 创建 ContextImpl 对象    
  ContextImpl context = new ContextImpl(null, mainThread, packageInfo, 
                                        activityInfo.splitName, activityToken, 
                                        null, 0, classLoader);
  //......
  final ResourcesManager resourcesManager = ResourcesManager.getInstance(); 
  context.setResources(
    resourcesManager.createBaseActivityResources(activityToken,packageInfo.getResDir(),
                                                 splitDirs,packageInfo.getOverlayDirs(), 
                                                 packageInfo.getApplicationInfo().sharedLibraryFiles,    
                                                 displayId,overrideConfiguration,compatInfo,classLoader));
  context.mDisplay = resourcesManager.getAdjustedDisplay(displayId,context.getResources());       
  return context;   
}
```

装饰类 ContextWrapper 真正需要的 ContextImpl 对象现在已经创建出来了，但是还没有绑定到 Activity 。继续看 `Activity.attach()` 方法，注意 `attach()` 方法的第一个参数就是刚刚创建出来的 ContextImpl 对象。

```java
final void attach(Context context, ActivityThread aThread,          
                  Instrumentation instr, IBinder token, int ident,    
                  Application application, Intent intent, ActivityInfo info,          
                  CharSequence title, Activity parent, String id,           
                  NonConfigurationInstances lastNonConfigurationInstances,         
                  Configuration config, String referrer, IVoiceInteractor voiceInteractor,     
                  Window window, ActivityConfigCallback activityConfigCallback) {   
  // 回调 attachBaseContext()       
  attachBaseContext(context);
  //......
  // 创建 PhoneWindow    
  mWindow = new PhoneWindow(this, window, activityConfigCallback);
  //......   
  mWindow.setWindowManager(    
    (WindowManager)context.getSystemService(Context.WINDOW_SERVICE),            
    mToken, mComponent.flattenToString(),               
    (info.flags & ActivityInfo.FLAG_HARDWARE_ACCELERATED) != 0);
  //......    
}
```

你对 `attachBaseContext()` 方法应该还有印象。ContextWrapper 正是通过这个方法给 `mBase` 对象赋值，拿到真正的 ContextImpl 对象。到这里，整个逻辑就通顺了。

> 注意 `attach()` 方法中的 `setWindowManager()` 方法中的 **mToken** 参数，这决定了 Application Context 无法创建和显示 Dialog 。后续会进行详细分析。

再回头看看文章开头的问题。

```java
Log.e("context", "getApplication in Activity: " + getApplication().getClass().getName());
Log.e("context", "getApplicationContext in Activity: " + getApplicationContext().getClass().getName());
Log.e("context", "getBaseContext in Activity: " + getBaseContext().getClass().getName());
```

第一个 `getApplication()` ，看下源码就知道了：

```java
public final Application getApplication() {   
  return mApplication;
}
```

`getApplication()` 返回的是当前的 Application 对象。开发者没有声明自己实现的 Application 的话，就是系统默认的 `android.app.Application`。

第二个 `getApplicationContext()`，它并不是 Activity 中的方法，而是 ContextWrapper 的。直接看源码：

```java
@Override
public Context getApplicationContext() {  
  return mBase.getApplicationContext();
}
```

调用的是 `ContextImpl.getApplicationContext()` 。

```java
@Override
public Context getApplicationContext() { 
  return (mPackageInfo != null) ?        
    mPackageInfo.getApplication() : mMainThread.getApplication();
}
```

所以返回的同样是 Application 对象。

第三个，`getBaseContext()` ，同样是 ContextWrapper 中的方法：

```java
public Context getBaseContext() {  
  return mBase;
}
```

所以这里返回的是 ContextImpl 对象。

最后的打印语句是：

```java
E/context: getApplication in Activity: luyao.android.App
E/context: getApplicationContext in Activity: luyao.android.App
E/context: getBaseContext in Activity: android.app.ContextImpl
```

### 2.Service 与 Context

Service 其实和 Activity 的整体流程基本一致，创建服务的主要逻辑在 `ActivityThread.handleCreateService()` 方法中。这里就不贴源码了，简单叙述一下：

1. 创建 LoadedApk 对象
2. 反射创建 Service 对象
3. 调用 ContextImpl.createAppCntext() 创建 ContextImpl 对象
4. 创建 Application 对象
5. 调用 service.attach() 进行绑定
6. 回调 service 的 onCreate() 方法

直接看一下 `Service.attach()` 方法：

```java
public final void attach(Context context, ActivityThread thread, 
                         String className, IBinder token,
                         Application application, Object activityManager) {   
  attachBaseContext(context);       
  //......   
}
```

又看到了熟悉的 `attachBaseContext()` 方法。

`Activity` 和 `Service` 都是继承自 `ContextWrapper` 的，最后都是通过 `attachBaseContext()` 对 ContextImpl 类型的 `mBase` 赋值。而 `ContentProvider` 和 `BroadcastReceiver` 都没有继承 Context，所以它们获取 Context 的方式会有一点不一样。

### 3.ContentProvider 和 Context

先来看 `ContentProvider`，创建 Provider 的逻辑在 `Activity.installProvider()` 方法中：

```java
private ContentProviderHolder installProvider(Context context, ContentProviderHolder holder, 
                                              ProviderInfo info, boolean noisy, 
                                              boolean noReleaseNeeded, boolean stable) {  
  ContentProvider localProvider = null;      
  IContentProvider provider;     	    
  // 创建 LoadedApk 和 ContextImpl       
  c = context.createPackageContext(ai.packageName,Context.CONTEXT_INCLUDE_CODE);         
  try {            
    //......		
    // 创建 ContentProvider     
    localProvider = packageInfo.getAppFactory().instantiateProvider(cl, info.name);         
    provider = localProvider.getIContentProvider();      
    //......           
    // 绑定 Context          
    localProvider.attachInfo(c, info); 
  } catch (java.lang.Exception e) {     
    //......       
  }              
  //......        
  return retHolder;
}
```

最后在 `ContentProvider.attachInfo()` 方法中进行了 ContextImpl 的赋值操作。

```java
private void attachInfo(Context context, ProviderInfo info, boolean testing) {  
  if (mContext == null) {          
    // 给 mContext 赋值           
    mContext = context;           
    //......          
    // 回调 onCreate()       
    ContentProvider.this.onCreate();  
  }  
}
```

这样 ContentProvider 也能拿到 Context 对象了。

### 4.BroadcastReceiver 和 Context

最后就是 BroadcastReceiver 了，对应 `ActivityThread.handleReceiver()` 方法：

```java
private void handleReceiver(ReceiverData data) { 
  //......
  // 创建 LoadedApk 对象    
  LoadedApk packageInfo = getPackageInfoNoCheck(data.info.applicationInfo, data.compatInfo);
  Application app;     
  BroadcastReceiver receiver;      
  ContextImpl context;       
  try {			
    // 创建 Application 对象    
    app = packageInfo.makeApplication(false, mInstrumentation);		
    // 创建 ContextImpl 对象          
    context = (ContextImpl) app.getBaseContext();    
    //......
    // 创建 BroadcastReceiver 对象    
    receiver = packageInfo.getAppFactory()      
      .instantiateReceiver(cl, data.info.name, data.intent);     
  } catch (Exception e) {      
    //......  
  }
       
  try {    
    //......    
    // 回调 onReceive()      
    receiver.onReceive(context.getReceiverRestrictedContext(), data.intent);     
  } catch (Exception e) {      
    //......     
  } finally {        
    sCurrentBroadcastIntent.set(null);   
  }
  //......
}
```

大多数步骤和 Activity 还是类似的，只是到最后回调 `onReceive()` 方法的时候，才会把 ContextImpl 对象传过去。注意，这里并不是直接返回原生的 ContextImpl 对象，而是调用 `context.getReceiverRestrictedContext()` 返回一个 **受限制** 的 `ReceiverRestrictedContext`，你无法使用这个 Context 对象启动 Service 。

这不正是 **装饰者模式** 的体现？想给广播的 Context 对象加点限制，那就再来一个装饰类 `ReceiverRestrictedContext` ，它继承了 `ContextWrapper` , 重写部分方法以限制应用场景。**通过增加和组合装饰类，而不是增加子类，来实现功能扩展。**

## 三、Application 和 Context

Application 的创建时机得从应用进程的创建开始说起。Zygote 进程在接收到客户端请求创建应用进程的 socket 请求之后，会 fork 出子进程，并反射调用 ActivityThread 的静态 main() 方法。接着是 AMS 和客户端的一系列 Binder 调用以及 Handler 通信，最终主线程在收到 `BIND_APPLICATION` 消息之后回调 `handleBindApplication()` 方法，到这里就是我们需要的逻辑了：

```java
private void handleBindApplication(AppBindData data){  
  //......
  // 获取 ContextImpl  
  final ContextImpl appContext = ContextImpl.createAppContext(this, data.info);
  //......
  // 创建 Application 对象  
  app = data.info.makeApplication(data.restrictedBackupMode, null);
  //......
  // 调用 Application 的 onCreate() 方法  
  mInstrumentation.callApplicationOnCreate(app);
}
```

你可能会疑惑怎么没有回调 `attBaseContext()` 方法，别急，看看 `LoadedApk.makeApplication()` 方法是如何创建 Application 的。

```java
public Application makeApplication(boolean forceDefaultAppClass, Instrumentation instrumentation) { 
  //......
  // 创建 ContextImpl  
  ContextImpl appContext = ContextImpl.createAppContext(mActivityThread, this);	
  // 反射创建 Application    
  app = mActivityThread.mInstrumentation.newApplication(cl, appClass, appContext);    
  appContext.setOuterContext(app);
}
```

通过 `Instrumentation.newApplication()` 方法创建 Application 。

```java
public Application newApplication(ClassLoader cl, String className, Context context)         
  throws InstantiationException, IllegalAccessException, ClassNotFoundException {     
  // 反射创建      
  Application app = getFactory(context.getPackageName()).instantiateApplication(cl, className);    
  // 重点     
  app.attach(context);  
  return app;  
}
```

重点就在 `Application.attach()` 方法。

```java
final void attach(Context context) {    
  attachBaseContext(context);    
  mLoadedApk = ContextImpl.getImpl(context).mPackageInfo;
}
```

在这里调用了 `attachBaseContext()` 方法进行赋值，也验证了 `attachBaseContext()` 的确比 `onCreate()` 先调用。

### 为什么 Application 的 Context 不可以创建 Dialog ？

使用 Application 的 Context 创建 Dialog 并显示，会报如下错误：

```java
Caused by: android.view.WindowManager$BadTokenException: Unable to add window -- token null is not valid; 
is your activity running?   
at android.view.ViewRootImpl.setView(ViewRootImpl.java:951)    
at android.view.WindowManagerGlobal.addView(WindowManagerGlobal.java:387)    
at android.view.WindowManagerImpl.addView(WindowManagerImpl.java:96)    
at android.app.Dialog.show(Dialog.java:344)
```

注意错误信息 **token null is not valid** ，还记得文章前面说到 Activity 和 Context 的时候，有这么一段代码：

```java
mWindow.setWindowManager(               
  (WindowManager)context.getSystemService(Context.WINDOW_SERVICE),      
  mToken, mComponent.flattenToString(),              
  (info.flags & ActivityInfo.FLAG_HARDWARE_ACCELERATED) != 0
);
```

注意其中的 **mToken** 参数不为 null ，是不是就说明了 Application 的 token 参数为空呢？

写个简单的测试代码，如下：

```
Dialog dialog = new Dialog(getApplicationContext());
dialog.show();
```

运行时会得到这样一个错误：

```java
Caused by: android.view.WindowManager$BadTokenException: Unable to add window -- token null is not valid; is your activity running?
        at android.view.ViewRootImpl.setView(ViewRootImpl.java:951)
        at android.view.WindowManagerGlobal.addView(WindowManagerGlobal.java:387)
        at android.view.WindowManagerImpl.addView(WindowManagerImpl.java:96)
        at android.app.Dialog.show(Dialog.java:344)
        at luyao.android.context.ContextActivity.showDialog(ContextActivity.java:31)
```

看到报错信息中的 **token** ，不知道你还记不记得上篇文章中介绍过的 `Activity.attach()`方法：

```java
final void attach(Context context, ActivityThread aThread,
            Instrumentation instr, IBinder token, int ident,
            Application application, Intent intent, ActivityInfo info,
            CharSequence title, Activity parent, String id,
            NonConfigurationInstances lastNonConfigurationInstances,
            Configuration config, String referrer, IVoiceInteractor voiceInteractor,
            Window window, ActivityConfigCallback activityConfigCallback) {
    // 回调 attachBaseContext()
    attachBaseContext(context);

    ......

    // 创建 PhoneWindow
    mWindow = new PhoneWindow(this, window, activityConfigCallback);

    ......    

    // 第二个参数是 mToken
    mWindow.setWindowManager(
            (WindowManager)context.getSystemService(Context.WINDOW_SERVICE),
            mToken, mComponent.flattenToString(),
            (info.flags & ActivityInfo.FLAG_HARDWARE_ACCELERATED) != 0);
    ......
}
```

Activity 被创建之后会调用 attach() 方法，做了这么几件事：

- 创建了 PhoneWindow 对象 `mWondow`
- 给当前 window 绑定 `mToken`
- ......

这里的 IBinder 对象 **mToken** 很重要。它是一个 Binder 对象，可以在 app 进程，system_server 进程之间进行传递。和我们通常所说的 Token 一样，这里也可以把它看做是一种特殊的令牌，用来标识 Window ，在对 Window 进行视图操作的时候就可以做一些校验工作。

所以，Activity 对应的 Window/WMS 都是持有这个 mToken 的。结合之前 Application 创建 Dialog 的报错信息，我们可以大胆猜测 **Application Context 创建 Dialog 的过程中，并没有实例化类似的 token。**

回到 Dialog 的构造函数中，

```java
Dialog(@NonNull Context context, @StyleRes int themeResId, boolean createContextThemeWrapper) {
    ......

    // 获取 WindowManager
    mWindowManager = (WindowManager) context.getSystemService(Context.WINDOW_SERVICE);

    final Window w = new PhoneWindow(mContext);
    mWindow = w;
    ......
}
```

根据传入的 Context 调用 `getSystemService(Context.WINDOW_SERVICE)` 方法来得到 WindowManager 对象 `mWindowManager` ，最终会通过 `mWindowManager.addWindow()` 来显示 dialog 。

如果传入的 Context 是 Activity，返回的是在 `Activity.attach()` 方法中创建的 `mWindowManager` 对象，这个时候 `mToken` 也已经绑定。

```java
> Activity.java

@Override
public Object getSystemService(@ServiceName @NonNull String name) {
    ......

    if (WINDOW_SERVICE.equals(name)) {
        return mWindowManager; // 在 attach() 方法中已经实例化
    } else if (SEARCH_SERVICE.equals(name)) {
        ensureSearchManager();
        return mSearchManager;
    }
    return super.getSystemService(name);
}
```

如果传入的 Context 是 Application，最终调用的是父类 `ContextImpl` 的方法。java

```java
@Override
public Object getSystemService(String name) {
    return SystemServiceRegistry.getSystemService(this, name);
}
```

`SystemServiceRegistry.getSystemService(this, name)` 拿到的是已经提前初始化完成并缓存下来的系统服务，并没有携带任何的 Token。

```java
registerService(Context.WINDOW_SERVICE, WindowManager.class,
                new CachedServiceFetcher<WindowManager>() {
            @Override
            public WindowManager createService(ContextImpl ctx) {
                return new WindowManagerImpl(ctx);
            }});
```

所以，**Android 不允许 Activity 以外的 Context 来创建和显示普通的 Dialog 。** 这里的 **普通** 指的是文章开头示例代码中的普通 Dialog，并非 Toast，System Dialog 等等。Android 系统为了安全考虑，不想在 App 进入后台之后仍然可以弹出 Dialog，这样就会产生可以在其他 App 中弹窗的场景，造成一定的安全隐患。虽然通过 Dialog Theme 的 Activity 仍然可以实现这一需求，但是 Google 也在加强 对后台启动 Activity 的限制。

写到这里，问题似乎已经得到了解答。但是其实我们对于整个 Token 流程还是一片雾水的。试着想一下下面几个问题。

- mToken 是在什么时机，什么地方创建的？
- WMS 是如何拿到 mToken 的？
- WMS 是如何校验 token 的？
- ......

真正掌握了这些问题之后，才能形成一个完整的知识闭环，但伴随而来的，是逃避不了的，枯燥乏味的 **Read the fucking AOSP 。**

### 谁创建了 Token？

先来看看 Token 到底是个什么样的类。

```java
> ActivityRecord.java

static class Token extends IApplicationToken.Stub {
    private final WeakReference<ActivityRecord> weakActivity;
    private final String name;

    Token(ActivityRecord activity, Intent intent) {
        weakActivity = new WeakReference<>(activity);
        name = intent.getComponent().flattenToShortString();
    }

    ......
}
```

`Token` 是 `ActivityRecord` 的静态内部类，它持有外部 ActivityRecord 的弱引用。继承自 `IApplicationToken.Stub` ，是一个 Binder 对象。它在 ActivityRecord 的构造函数中初始化。

```java
> ActivityRecord.java

ActivityRecord(ActivityManagerService _service, ProcessRecord _caller, int _launchedFromPid,
            int _launchedFromUid, String _launchedFromPackage, Intent _intent, String _resolvedType,
            ActivityInfo aInfo, Configuration _configuration,
            ActivityRecord _resultTo, String _resultWho, int _reqCode,
            boolean _componentSpecified, boolean _rootVoiceInteraction,
            ActivityStackSupervisor supervisor, ActivityOptions options,
            ActivityRecord sourceRecord) {
    service = _service;
 // 初始化 appToken
    appToken = new Token(this, _intent);
    ......
}
```

一个 `ActivtyRecord` 代表一个 Activity 实例， 它包含了 Activity 的所有信息。在 Activity 的启动过程中，当执行到 `ActivityStarter.startActivity()` 时，会创建待启动的 ActivityRecord 对象，也间接创建了 Token 对象。

```java
> ActivityStarter.java

private int startActivity(IApplicationThread caller, Intent intent, Intent ephemeralIntent,
            String resolvedType, ActivityInfo aInfo, ResolveInfo rInfo,
            IVoiceInteractionSession voiceSession, IVoiceInteractor voiceInteractor,
            IBinder resultTo, String resultWho, int requestCode, int callingPid, int callingUid,
            String callingPackage, int realCallingPid, int realCallingUid, int startFlags,
            SafeActivityOptions options,
            boolean ignoreTargetSecurity, boolean componentSpecified, ActivityRecord[] outActivity,
            TaskRecord inTask, boolean allowPendingRemoteAnimationRegistryLookup,
            PendingIntentRecord originatingPendingIntent) {

            ......

            // 构建 ActivityRecord，其中会初始化 token
            ActivityRecord r = new ActivityRecord(mService, callerApp, callingPid, callingUid,
                callingPackage, intent, resolvedType, aInfo, mService.getGlobalConfiguration(),
                resultRecord, resultWho, requestCode, componentSpecified, voiceSession != null,
                mSupervisor, checkedOptions, sourceRecord);

            ......
            return startActivity(r, sourceRecord, voiceSession, voiceInteractor, startFlags,
                true /* doResume */, checkedOptions, inTask, outActivity);
}
```

到这里， `ActivityRecord.appToken` 已经被赋值。所以 Token 是在 AMS 的 startActivity 流程中创建的。但是 Token 的校验显然是发生在 WMS 中的，所以 AMS 还得把 Token 交到 WMS 。

### WMS 是如何拿到 Token 的？

继续跟下去，`startActivity()` 最后会调用到 `ActivityStack.startActivityLocked()`，这个方法就是把 Token 给到 WMS 的关键。

```java
> ActivityStack.java

void startActivityLocked(ActivityRecord r, ActivityRecord focusedTopActivity,
            boolean newTask, boolean keepCurTransition, ActivityOptions options) {

            ......

            if (r.getWindowContainerController() == null) {
   // 创建 AppWindowContainerController 对象，其中包含 token 对象
            r.createWindowContainer();

            ......
        
}
```

其他代码都省略了，重点关注 `r.createWindowContainer()`，这里的 r 就是一开始创建的 ActivityRecord 对象。

```java
> ActivityRecord.java

void createWindowContainer() {
    if (mWindowContainerController != null) {
        throw new IllegalArgumentException("Window container=" + mWindowContainerController
                + " already created for r=" + this);
    }

    inHistory = true;

    final TaskWindowContainerController taskController = task.getWindowContainerController();

    ......

 // 构造函数中会调用 createAppWindow() 创建 AppWindowToken 对象
    mWindowContainerController = new AppWindowContainerController(taskController, appToken,
            this, Integer.MAX_VALUE /* add on top */, info.screenOrientation, fullscreen,
            (info.flags & FLAG_SHOW_FOR_ALL_USERS) != 0, info.configChanges,
            task.voiceSession != null, mLaunchTaskBehind, isAlwaysFocusable(),
            appInfo.targetSdkVersion, mRotationAnimationHint,
            ActivityManagerService.getInputDispatchingTimeoutLocked(this) * 1000000L);

    task.addActivityToTop(this);

    ......
}
```

在 `AppWindowContainerController` 的构造函数中传入了之前已经初始化过的 `appToken`。

```java
> AppWindowContainerController.java

public AppWindowContainerController(TaskWindowContainerController taskController,
        IApplicationToken token, AppWindowContainerListener listener, int index,
        int requestedOrientation, boolean fullscreen, boolean showForAllUsers, int configChanges,
        boolean voiceInteraction, boolean launchTaskBehind, boolean alwaysFocusable,
        int targetSdkVersion, int rotationAnimationHint, long inputDispatchingTimeoutNanos,
        WindowManagerService service) {
    super(listener, service);
    mHandler = new H(service.mH.getLooper());
    mToken = token;
    synchronized(mWindowMap) {
           ......

        atoken = createAppWindow(mService, token, voiceInteraction, task.getDisplayContent(),
                inputDispatchingTimeoutNanos, fullscreen, showForAllUsers, targetSdkVersion,
                requestedOrientation, rotationAnimationHint, configChanges, launchTaskBehind,
                alwaysFocusable, this);
        ......
    }
}
```

`createAppWindow()` 方法中会创建 `AppWindowToken` 对象，注意传入的 token 参数。

```java
> AppWindowContainerController.java

AppWindowToken createAppWindow(WindowManagerService service, IApplicationToken token,
        boolean voiceInteraction, DisplayContent dc, long inputDispatchingTimeoutNanos,
        boolean fullscreen, boolean showForAllUsers, int targetSdk, int orientation,
        int rotationAnimationHint, int configChanges, boolean launchTaskBehind,
        boolean alwaysFocusable, AppWindowContainerController controller) {
    return new AppWindowToken(service, token, voiceInteraction, dc,
            inputDispatchingTimeoutNanos, fullscreen, showForAllUsers, targetSdk, orientation,
            rotationAnimationHint, configChanges, launchTaskBehind, alwaysFocusable,
            controller);
}
> AppWindowToken.java

AppWindowToken(WindowManagerService service, IApplicationToken token, boolean voiceInteraction,
            DisplayContent dc, boolean fillsParent) {
        // 父类是 WindowToken
        super(service, token != null ? token.asBinder() : null, TYPE_APPLICATION, true, dc,
                false /* ownerCanManageAppTokens */);
        appToken = token;
        mVoiceInteraction = voiceInteraction;
        mFillsParent = fillsParent;
        mInputApplicationHandle = new InputApplicationHandle(this);
}
```

这里调用了父类的构造函数，`AppWindowToken` 的父类是 `WindowToken` 。

```java
> WindowToken.java

WindowToken(WindowManagerService service, IBinder _token, int type, boolean persistOnEmpty,
            DisplayContent dc, boolean ownerCanManageAppTokens, boolean roundedCornerOverlay) {
        super(service);
        token = _token;
        windowType = type;
        mPersistOnEmpty = persistOnEmpty;
        mOwnerCanManageAppTokens = ownerCanManageAppTokens;
        mRoundedCornerOverlay = roundedCornerOverlay;
        // 接着跟进去
        onDisplayChanged(dc);
    }
> WindowToken.java

void onDisplayChanged(DisplayContent dc) {
        // 调用 DisplayContent.reParentWindowToken()
        dc.reParentWindowToken(this);
        mDisplayContent = dc;
        ......
}
> DisplayContent.java
    
void reParentWindowToken(WindowToken token) {
    ......
    addWindowToken(token.token, token);
}

private void addWindowToken(IBinder binder, WindowToken token) {
    ......
 // mTokenMap 是一个 HashMap<IBinder, WindowToken>，
    mTokenMap.put(binder, token);
    ......
}
```

`mTokenMap` 是一个 `HashMap<IBinder, WindowToken>` 对象，保存了 WindowToken 以及其 Token 信息。我们从 AMS 启动 Activity 一路追到这里，其实已经走到了 WMS 的逻辑。AMS 和 WMS 都是运行在 system_server 进程的，并不存在 binder 调用。AMS 就是按照上面的调用链把 Token 传递给了 WMS 。

再来一张清晰的流程图总结一下 Token 从 AMS 传递到 WMS 的整个流程：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ibqxgLOJeicHTab1k8gSMV4HIfHlNXwvIfwka8ZjXHAnLKpkTZzegf8IwOQmg5VLvWlctY9SXBGYfaePpfGia7jLg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

### WMS 是如何校验 Token 的？

其实一直很纠结源码解析类的文章应该怎么写。单纯说思想，但对很多人来说并不够；源码说多了，文章又显得枯燥乏味。大家有好的建议可以在评论区聊一聊。

这一块的源码我就不在文章里一点一点追了。大家可以对着下面的流程图自己啃一下源码。从 `Dialog.show()` 开始，最后走到 `WindowManagerService.addwWindow()` 。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ibqxgLOJeicHTab1k8gSMV4HIfHlNXwvIfjCgFSeuaFVP8leDmfYwUm3MfLBs9CN3p0INJxGQdwia4y3fe5VFic6DQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

在 `WMS.addWindow()` 方法中就会对 Token 进行校验，这一块来看一下源码。

```java
 public int addWindow(Session session, IWindow client, int seq,
            LayoutParams attrs, int viewVisibility, int displayId, Rect outFrame,
            Rect outContentInsets, Rect outStableInsets, Rect outOutsets,
            DisplayCutout.ParcelableWrapper outDisplayCutout, InputChannel outInputChannel) {
    ......

    AppWindowToken atoken = null;
    final boolean hasParent = parentWindow != null;
    // 获取 WindowToken
    WindowToken token = displayContent.getWindowToken(
                hasParent ? parentWindow.mAttrs.token : attrs.token);

    if (token == null) {
        if (rootType >= FIRST_APPLICATION_WINDOW && rootType <= LAST_APPLICATION_WINDOW) {
                    Slog.w(TAG_WM, "Attempted to add application window with unknown token "
                          + attrs.token + ".  Aborting.");
                    return WindowManagerGlobal.ADD_BAD_APP_TOKEN;
        }
        ......
    } else {
        ......
    }
    ......
}
```

通过 `DisplayContent.getWindowToken()` 方法获取 WindowToken 对象之后，会对其进行一系列校验工作。看到 `DisplayContent` ，你应该能想到就是从上面提到过的 `mTokenMap`集合中取值了。我们来看一看源码实现。

```java
> DisplayContent.java

WindowToken getWindowToken(IBinder binder) {
    return mTokenMap.get(binder);
}
```

没错，的确是从哈希表 `mTokenMap` 中直接获取。写到这里，整个流程已经走通了。

- AMS 在启动 Activity 的时候，会构建表示 Activity 信息的 ActivityRecord 对象，其构造函数中会实例化 Token 对象
- AMS 在接着上一步之后，会利用创建的 Token 构建 AppWindowContainerController 对象，最终将 Token 存储到 WMS 中的 mTokenMap 中
- WMS 在 addWindow 时，会根据当前 Window 对象的 Token 进行校验



# 自定义View

![view1](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3Lc9BCUdA5QiaEoV1YQafNTg9HNBOoqw6eRIeia9JBVpD2grZibzOv6yyg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

###  一、View中关于四个构造函数参数

自定义View中View的构造函数有四个

```java
//  主要是在java代码中生命一个View时所调用，没有任何参数，一个空的View对象
public ChildrenView(Context context) {
    super(context);
}
// 在布局文件中使用该自定义view的时候会调用到，一般会调用到该方法
public ChildrenView(Context context, AttributeSet attrs) {
    this(context, attrs，0);
}
//如果你不需要View随着主题变化而变化，则上面两个构造函数就可以了
//下面两个是与主题相关的构造函数public ChildrenView(Context context, AttributeSet attrs, int defStyleAttr) {
    this(context, attrs, defStyleAttr, 0);
}
//
public ChildrenView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
    super(context, attrs, defStyleAttr, defStyleRes);
}
```

四个参数解释：

- context:上下文
- AttributeSet attrs：从xml中定义的参数
- intdefStyleAttr：主题中优先级最高的属性
- intdefStyleRes：优先级次之的内置于View的style(这里就是自定义View设置样式的地方)

多个地方定义属性，优先级排序 Xml直接定义 > xml中style引用 > defStyleAttr>defStyleRes > theme直接定义。

### 二、自定义属性说明 

![view2](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3oQxSNDevcnxNbuB6ictqnbfOcS1t6w2iaKsV3X6koD9T09fs8VASFfNA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

除了基本类型的不说 讲一下其它几个吧：

- color：引用颜色
- dimension：引用字体大小

```html
//定义
<attr name = "text_size" format = "dimension" />
//使用：
    app:text_size = "28sp" 
或者 
    app:text_size = "@android:dimen/app_icon_size"
```

- enum：枚举值

```html
//定义
    <attr name="orientation">
        <enum name="horizontal" value="0" />
        <enum name="vertical" value="1" />
    </attr>
//使用：
    app:orientation = "vertical"
```

- flags：标志 （位或运行） 主要作用=可以多个值

```java
//定义
  <attr name="gravity">
            <flag name="top" value="0x01" />
            <flag name="bottom" value="0x02" />
            <flag name="left" value="0x04" />
            <flag name="right" value="0x08" />
            <flag name="center_vertical" value="0x16" />
    </attr>
// 使用
app:gravity = Top|lef
```

- fraction：百分数

```java
//定义：
<attr name = "transparency" format = "fraction" />
//使用：
  app:transparency = "80%" 
```

- reference：参考/引用某一资源ID

```java
//定义：
 <attr name="leftIcon" format="reference" />
//使用：
app:leftIcon = "@drawable/图片ID"
```

- 混合类型：属性定义时指定多种类型值

```java
//属性定义
 <attr name = "background" format = "reference|color" />
//使用
android:background = "@drawable/图片ID" 
//或者
android:background = "#FFFFFF" 
```

### 三、四种自定义控件类型

![view3](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3CL3YWcxgxaEsO91gX8UkLPAGCoicR6nHCCfKbdmd0OBm8xSY6FVhbzg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

#### 1.自定义组合控件步骤

#####  **自定义属性**

在res/values目录下的attrs.xml文件中。

```html
<resources>
<declare-styleable name="CustomView">
        <attr name="leftIcon" format="reference" />
        <attr name="state" format="boolean"/>
        <attr name="name" format="string"/>
    </declare-styleable>
</resources>
```

##### **布局中使用自定义属性**

在布局中使用。

```html
<com.myapplication.view.CustomView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                app:leftIcon="@mipmap/ic_temp"
                app:name="温度"
                app:state="false" />
```

##### **view的构造函数获取自定义属性**

```kotlin
class DigitalCustomView : LinearLayout {
    constructor(context: Context) : super(context)
    constructor(context: Context, attrs: AttributeSet?) : super(context, attrs) {
        LayoutInflater.from(context).inflate(R.layout.view_custom, this)
        var ta = context.obtainStyledAttributes(attrs, R.styleable.CustomView)
        mIcon = ta.getResourceId(R.styleable.CustomView_leftIcon, -1) //左图像
        mState = ta.getBoolean(R.styleable.DigitalCustomView_state, false)
        mName = ta.getString(R.styleable.CustomView_name)
        ta.recycle()
        initView()
    }

}
```

上面给出大致的代码，记得获取context.obtainStyledAttributes(attrs, R.styleable.CustomView)，最后要释放掉ta.recycle()。

#### 2.继承系统控件

就是继承系统已经提供好给我们的控件例如TextView、LinearLayout等,分为View类型或者ViewGroup类型的两种。主要根据业务需求进行实现，实现重写的空间也很大，主要看需求。比如需求 ：在文字后面加个颜色背景。

根据需要一般这种情况下我们是希望可以复用系统的onMeaseur和onLayout流程.直接复写onDraw方法。

```kotlin
class Practice02BeforeOnDrawView : AppCompatTextView {
    internal var paint = Paint(Paint.ANTI_ALIAS_FLAG)
    internal var bounds = RectF()

    constructor(context: Context) : super(context) {}

    constructor(context: Context, attrs: AttributeSet?) : super(context, attrs) {}

    constructor(context: Context, attrs: AttributeSet?, defStyleAttr: Int) : super(context, attrs, defStyleAttr) {}

    init {
        paint.color = Color.parseColor("#FFC107")
    }

    override fun onDraw(canvas: Canvas) {
        // 把下面的绘制代码移到 super.onDraw() 的上面，就可以让原主体内容盖住你的绘制代码了
        // （或者你也可以把 super.onDraw() 移到这段代码的下面）
        val layout = layout
        bounds.left = layout.getLineLeft(1)
        bounds.right = layout.getLineRight(1)
        bounds.top = layout.getLineTop(1).toFloat()
        bounds.bottom = layout.getLineBottom(1).toFloat()
       //绘制方形背景
        canvas.drawRect(bounds, paint)
        super.onDraw(canvas)
    }
}
```

这里会涉及到画笔Paint()、画布canvas、路径Path、绘画顺序等的一些知识点，后面再详细说明。

#### 3.直接继承View

这种就是类似TextView等，不需要去轮训子View只需要根据自己的需求重写onMeasure()、onLayout()、onDraw()等方法便可以，要注意点就是记得Padding等值要记得加入运算。

```java
 private int getCalculateSize(int defaultSize, int measureSpec) {
        int finallSize = defaultSize;
        int mode = MeasureSpec.getMode(measureSpec);
        int size = MeasureSpec.getSize(measureSpec);
     //  根据模式对
        switch (mode) {
            case MeasureSpec.EXACTLY: {
              ...
                break;
            }
            case MeasureSpec.AT_MOST: {
                ...
                break;
            }
            case MeasureSpec.UNSPECIFIED: {
               ...
                break;
            }
        }
        return finallSize;
}

@Override
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        super.onMeasure(widthMeasureSpec, heightMeasureSpec);
        int width = getCalculateSize(120, widthMeasureSpec);
        int height = getCalculateSize(120, heightMeasureSpec);
        setMeasuredDimension(width, height);
}

  //画一个圆
    @Override
    protected void onDraw(Canvas canvas) {
        //调用父View的onDraw函数，因为View这个类帮我们实现了一些基本的而绘制功能，比如绘制背景颜色、背景图片等
        super.onDraw(canvas);
        int r = getMeasuredWidth() / 2;
        //圆心的横坐标为当前的View的左边起始位置+半径
        int centerX = getLeft() + r;
        //圆心的纵坐标为当前的View的顶部起始位置+半径
        int centerY = getTop() + r;

        Paint paint = new Paint();
        paint.setColor(Color.RED);
        canvas.drawCircle(centerX, centerY, r, paint);
    }
```



#### 4.直接继承ViewGroup

类似实现LinearLayout等，可以去看那一下LinearLayout的实现 基本的你可能要重写onMeasure()、onLayout()、onDraw()方法,这块很多问题要处理，包括轮训childView的测量值以及模式进行大小逻辑计算等，这个篇幅过大后期加多个文章写详细的。这里写个简单的需求，模仿LinearLayout的垂直布局。

```kotlin
 class CustomViewGroup :ViewGroup{

    constructor(context:Context):super(context)
    constructor(context: Context,attrs:AttributeSet):super(context,attrs){
            //可获取自定义的属性等
    }
    override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
        super.onMeasure(widthMeasureSpec, heightMeasureSpec)
        //将所有的子View进行测量，这会触发每个子View的onMeasure函数
        measureChildren(widthMeasureSpec, heightMeasureSpec)
        val widthMode = MeasureSpec.getMode(widthMeasureSpec)
        val widthSize = MeasureSpec.getSize(widthMeasureSpec)
        val heightMode = MeasureSpec.getMode(heightMeasureSpec)
        val heightSize = MeasureSpec.getSize(heightMeasureSpec)
        val childCount = childCount
        if (childCount == 0) {
            //没有子View的情况
            setMeasuredDimension(0, 0)
        } else {
            //如果宽高都是包裹内容
            if (widthMode == MeasureSpec.AT_MOST && heightMode == MeasureSpec.AT_MOST) {
                //我们将高度设置为所有子View的高度相加，宽度设为子View中最大的宽度
                val height = getTotalHeight()
                val width = getMaxChildWidth()
                setMeasuredDimension(width, height)
            } else if (heightMode == MeasureSpec.AT_MOST) {
                //如果只有高度是包裹内容
                //宽度设置为ViewGroup自己的测量宽度，高度设置为所有子View的高度总和
                setMeasuredDimension(widthSize, getTotalHeight())
            } else if (widthMode == MeasureSpec.AT_MOST) {//如果只有宽度是包裹内容
                //宽度设置为子View中宽度最大的值，高度设置为ViewGroup自己的测量值
                setMeasuredDimension(getMaxChildWidth(), heightSize)

            }
        }
    /***
     * 获取子View中宽度最大的值
     */
    private fun getMaxChildWidth(): Int {
        val childCount = childCount
        var maxWidth = 0
        for (i in 0 until childCount) {
            val childView = getChildAt(i)
            if (childView.measuredWidth > maxWidth)
                maxWidth = childView.measuredWidth

        }
        return maxWidth
    }

    /***
     * 将所有子View的高度相加
     */
    private fun getTotalHeight(): Int {
        val childCount = childCount
        var height = 0
        for (i in 0 until childCount) {
            val childView = getChildAt(i)
            height += childView.measuredHeight

        }

        return height
    }

    }


    override fun onLayout(changed: Boolean, l: Int, t: Int, r: Int, b: Int) {
        val count = childCount
        var currentHeight = t
        for (i in 0 until count) {
            val child = getChildAt(i)
            val h = child.measuredHeight
            val w = child.measuredWidth
            //摆放子view
            child.layout(l, currentHeight, l + w, currentHeight + h)
            currentHeight += h
        }
    }
}
```



![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3YSWRgV9d5Zw6CDdesxfG0sK3DmdpQ6aH0jdbJX2rdeUlClusY63AYA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)



主要两点 先 measureChildren()轮训遍历子View获取宽高,并根据测量模式逻辑计算最后所有的控件的所需宽高，最后setMeasuredDimension()保存一下。



### 四、绘制流程相关知识点 

View的绘制流程相关 最基本的三个相关函数 measure() ->layout()->draw()。

![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3lGyTxvEvHT6tLC3mpokv02REuibjN2Tv3ZBibev340HvZDAAGjqq1VZw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)



### 五、onMeasure()相关知识点

#### MeasureSpec

MeasureSpec是View的内部类，它封装了一个View的尺寸，在onMeasure()当中会根据这个MeasureSpec的值来确定View的宽高。MeasureSpec 的数据是int类型，有32位。高两位表示模式，后面30位表示大小size。则MeasureSpec = mode+size三种模式分别为：EXACTLY,AT_MOST,UNSPECIFIED

- EXACTLY: （match_parent或者 精确数据值）精确模式，对应的数值就是MeasureSpec当中的size。
- AT_MOST:(wrap_content)最大值模式，View的尺寸有一个最大值，View不超过MeasureSpec当中的Size值。
- UNSPECIFIED：（一般系统使用）无限制模式，View设置多大就给他多大。

```java
//获取测量模式
 val widthMode = MeasureSpec.getMode(widthMeasureSpec)
//获取测量大小 
val widthSize = MeasureSpec.getSize(widthMeasureSpec)
//通过Mode和Size构造MeasureSpec
val measureSpec = MeasureSpec.makeMeasureSpec(size, mode);
```

View #onMeasure()源码

```java
     protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        setMeasuredDimension(getDefaultSize(getSuggestedMinimumWidth(), widthMeasureSpec),
                getDefaultSize(getSuggestedMinimumHeight(), heightMeasureSpec));
    }
    protected int getSuggestedMinimumWidth() {
        return (mBackground == null) ? mMinWidth : max(mMinWidth, mBackground.getMinimumWidth());
    }
    protected final void setMeasuredDimension(int measuredWidth, int measuredHeight) {
        boolean optical = isLayoutModeOptical(this);
        if (optical != isLayoutModeOptical(mParent)) {
            Insets insets = getOpticalInsets();
            int opticalWidth  = insets.left + insets.right;
            int opticalHeight = insets.top  + insets.bottom;

            measuredWidth  += optical ? opticalWidth  : -opticalWidth;
            measuredHeight += optical ? opticalHeight : -opticalHeight;
        }
        setMeasuredDimensionRaw(measuredWidth, measuredHeight);
    }
    public static int getDefaultSize(int size, int measureSpec) {
        int result = size;
        int specMode = MeasureSpec.getMode(measureSpec);
        int specSize = MeasureSpec.getSize(measureSpec);

        switch (specMode) {
        case MeasureSpec.UNSPECIFIED:
            result = size;
            break;
        case MeasureSpec.AT_MOST:
        case MeasureSpec.EXACTLY:
            result = specSize;
            break;
        }
        return result;
    }
    private void setMeasuredDimensionRaw(int measuredWidth, int measuredHeight) {
        mMeasuredWidth = measuredWidth;
        mMeasuredHeight = measuredHeight;

        mPrivateFlags |= PFLAG_MEASURED_DIMENSION_SET;
    }
```

setMeasuredDimension(int measuredWidth, int measuredHeight) ：用来设置View的宽高，在我们自定义View保存宽高也会要用到。

getSuggestedMinimumWidth()：当View没有设置背景时，默认大小就是mMinWidth，这个值对应Android:minWidth属性，如果没有设置时默认为0. 如果有设置背景，则默认大小为mMinWidth和mBackground.getMinimumWidth()当中的较大值。

getDefaultSize(int size, int measureSpec)：用来获取View默认的宽高，在**getDefaultSize()**中对MeasureSpec.AT_MOST,MeasureSpec.EXACTLY两个的处理是一样的，我们自定义View的时候 要对两种模式进行处理。

#### ViewGroup中并没有measure()也没有onMeasure()

因为ViewGroup除了测量自身的宽高，还需要测量各个子View的宽高，不同的布局测量方式不同 (例如 LinearLayout跟RelativeLayout等布局）,所以直接交由继承者根据自己的需要去复写。但是里面因为子View的测量是相对固定的，所以里面已经提供了基本的measureChildren()以及measureChild()来帮助我们对子View进行测量。

### 六、onLayout相关

View.java的onLayout方法是空实现:因为子View的位置，是由其父控件的onLayout方法来确定的。onLayout(int l, int t, int r, int b)中的参数l、t、r、b都是相对于其父 控件的位置。自身的mLeft, mTop, mRight, mBottom都是相对于父控件的位置。

Android坐标系

![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3MbnPDAV5jq4uV1T9xP1W5SJqfZYJqOzkxu1UZkCwchcibGJMIRUXOPw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

内部View坐标系跟点击坐标

![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI3b7ZOmU1qF4svCoRicLbmpNamZEaK1ZyYuACciaxlgrYX71UN6C3ibc0Wg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

看一下View#layout(int l, int t, int r, int b)源码

```java
public void layout(int l, int t, int r, int b) {
        if ((mPrivateFlags3 & PFLAG3_MEASURE_NEEDED_BEFORE_LAYOUT) != 0) {
            onMeasure(mOldWidthMeasureSpec, mOldHeightMeasureSpec);
            mPrivateFlags3 &= ~PFLAG3_MEASURE_NEEDED_BEFORE_LAYOUT;
        }

        int oldL = mLeft;
        int oldT = mTop;
        int oldB = mBottom;
        int oldR = mRight;

        boolean changed = isLayoutModeOptical(mParent) ?
                setOpticalFrame(l, t, r, b) : setFrame(l, t, r, b);

        if (changed || (mPrivateFlags & PFLAG_LAYOUT_REQUIRED) == PFLAG_LAYOUT_REQUIRED) {
            onLayout(changed, l, t, r, b);
   //   ....省略其它部分
    }
  private boolean setOpticalFrame(int left, int top, int right, int bottom) {
        Insets parentInsets = mParent instanceof View ?
                ((View) mParent).getOpticalInsets() : Insets.NONE;
        Insets childInsets = getOpticalInsets();
        return setFrame(
                left   + parentInsets.left - childInsets.left,
                top    + parentInsets.top  - childInsets.top,
                right  + parentInsets.left + childInsets.right,
                bottom + parentInsets.top  + childInsets.bottom);
    }
  protected boolean setFrame(int left, int top, int right, int bottom) {
        boolean changed = false;
    // ....省略其它部分
        if (mLeft != left || mRight != right || mTop != top || mBottom != bottom) {
            changed = true;
            int drawn = mPrivateFlags & PFLAG_DRAWN;
            int oldWidth = mRight - mLeft;
            int oldHeight = mBottom - mTop;
            int newWidth = right - left;
            int newHeight = bottom - top;
            boolean sizeChanged = (newWidth != oldWidth) || (newHeight != oldHeight);
            invalidate(sizeChanged);
            mLeft = left;
            mTop = top;
            mRight = right;
            mBottom = bottom;
            mRenderNode.setLeftTopRightBottom(mLeft, mTop, mRight, mBottom);
            mPrivateFlags |= PFLAG_HAS_BOUNDS;
            if (sizeChanged) {
                sizeChange(newWidth, newHeight, oldWidth, oldHeight);
            }
            if ((mViewFlags & VISIBILITY_MASK) == VISIBLE || mGhostView != null) {
                mPrivateFlags |= PFLAG_DRAWN;
                invalidate(sizeChanged);
                invalidateParentCaches();
            }
            mPrivateFlags |= drawn;
            mBackgroundSizeChanged = true;
            mDefaultFocusHighlightSizeChanged = true;
            if (mForegroundInfo != null) {
                mForegroundInfo.mBoundsChanged = true;
            }
            notifySubtreeAccessibilityStateChangedIfNeeded();
        }
        return changed;
    }
```

四个参数l、t、r、b分别代表View的左、上、右、下四个边界相对于其父View的距离。在调用onLayout(changed, l, t, r, b);之前都会调用到setFrame()确定View在父容器当中的位置，赋值给mLeft,mTop,mRight,mBottom。在ViewGroup#onLayout()跟View#onLayout()都是空实现，交给继承者根据自身需求去定位。

部分零散知识点：

getMeasureWidth()与getWidth()getMeasureWidth()返回的是mMeasuredWidth，而该值是在setMeasureDimension()中的setMeasureDimensionRaw()中设置的。因此onMeasure()后的所有方法都能获取到这个值。getWidth返回的是mRight-mLeft，这两个值，是在layout()中的setFrame()中设置的.getMeasureWidthAndState中有一句：This should be used during measurement and layout calculations only. Use {@link #getWidth()} to see how wide a view is after layout.

总结：只有在测量过程中和布局计算时，才用getMeasuredWidth()。在layout之后，用getWidth()来获取宽度。

### 七、draw()绘画过程

```java
 /*
         * Draw traversal performs several drawing steps which must be executed
         * in the appropriate order:
         *
         *      1. Draw the background
         *      2. If necessary, save the canvas' layers to prepare for fading
         *      3. Draw view's content
         *      4. Draw children
         *      5. If necessary, draw the fading edges and restore layers
         *      6. Draw decorations (scrollbars for instance)
         */
```

上面是draw()里面写的绘画顺序。

1. 绘制背景。
2. 如果必要的话,保存当前canvas
3. 绘制View的内容
4. 绘制子View
5. 如果必要的话,绘画边缘重新保存图层
6. 画装饰(例如滚动条)

#### 看一下View#draw()源码的实现

```java
public void draw(Canvas canvas) {
  // Step 1, draw the background, if needed
        int saveCount;

        if (!dirtyOpaque) {
            drawBackground(canvas);
        }

        // skip step 2 & 5 if possible (common case)
        final int viewFlags = mViewFlags;
        boolean horizontalEdges = (viewFlags & FADING_EDGE_HORIZONTAL) != 0;
        boolean verticalEdges = (viewFlags & FADING_EDGE_VERTICAL) != 0;
        if (!verticalEdges && !horizontalEdges) {
            // Step 3, draw the content
            if (!dirtyOpaque) onDraw(canvas);

            // Step 4, draw the children
            dispatchDraw(canvas);

            drawAutofilledHighlight(canvas);

            // Overlay is part of the content and draws beneath Foreground
            if (mOverlay != null && !mOverlay.isEmpty()) {
                mOverlay.getOverlayView().dispatchDraw(canvas);
            }

            // Step 6, draw decorations (foreground, scrollbars)
            onDrawForeground(canvas);

            // Step 7, draw the default focus highlight
            drawDefaultFocusHighlight(canvas);

            if (debugDraw()) {
                debugDrawFocus(canvas);
            }

            // we're done...
            return;
        }
}
```

由上面可以看到 先调用drawBackground(canvas) ->onDraw(canvas)->dispatchDraw(canvas)->onDrawForeground(canvas)越是后面绘画的越是覆盖在最上层。

drawBackground(canvas):画背景，不可重写

onDraw(canvas)：画主体

- 代码写在super.onDraw()前：会被父类的onDraw覆盖
- 代码写在super.onDraw()后：不会被父类的onDraw覆盖

dispatchDraw() ：绘制子 View 的方法

- 代码写在super.dispatchDraw(canvas)前：把绘制代码写在 super.dispatchDraw() 的上面，这段绘制就会在 onDraw() 之后、 super.dispatchDraw() 之前发生，也就是绘制内容会出现在主体内容和子 View 之间。而这个…… 其实和重写 onDraw() 并把绘制代码写在 super.onDraw() 之后的做法，效果是一样的。
- 代码写在super.dispatchDraw(canvas)后：只要重写 dispatchDraw()，并在 super.dispatchDraw() 的下面写上你的绘制代码，这段绘制代码就会发生在子 View 的绘制之后，从而让绘制内容盖住子 View 了。

onDrawForeground(canvas)：包含了滑动边缘渐变和滑动条跟前景。

一般来说，一个 View（或 ViewGroup）的绘制不会这几项全都包含，但必然逃不出这几项，并且一定会严格遵守这个顺序。例如通常一个 LinearLayout 只有背景和子 View，那么它会先绘制背景再绘制子 View；一个 ImageView 有主体，有可能会再加上一层半透明的前景作为遮罩，那么它的前景也会在主体之后进行绘制。需要注意，前景的支持是在 Android 6.0（也就是 API 23）才加入的；之前其实也有，不过只支持 FrameLayout，而直到 6.0 才把这个支持放进了 View 类里。

![图片](https://mmbiz.qpic.cn/mmbiz_png/v1LbPPWiaSt6UljO3pCcfSLcZnSWPTGI30Ox8sQkIBgktqs42SDHFfxHicCLIBVgxt7V9SPw9UYSg63gZaibXib2bQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

#### 注意事项

在 ViewGroup 的子类中重写除 dispatchDraw() 以外的绘制方法时，可能需要调用 setWillNotDraw(false)；

出于效率的考虑，ViewGroup 默认会绕过 draw() 方法，换而直接执行 dispatchDraw()，以此来简化绘制流程。所以如果你自定义了某个 ViewGroup 的子类（比如 LinearLayout）并且需要在它的除 dispatchDraw() 以外的任何一个绘制方法内绘制内容，你可能会需要调用 View.setWillNotDraw(false) 这行代码来切换到完整的绘制流程（是「可能」而不是「必须」的原因是，有些 ViewGroup 是已经调用过 setWillNotDraw(false) 了的，例如 ScrollView）。

在重写的方法有多个选择时，优先选择 onDraw()

一段绘制代码写在不同的绘制方法中效果是一样的，这时你可以选一个自己喜欢或者习惯的绘制方法来重写。但有一个例外：如果绘制代码既可以写在 onDraw() 里，也可以写在其他绘制方法里，那么优先写在 onDraw() ，因为 Android 有相关的优化，可以在不需要重绘的时候自动跳过 onDraw() 的重复执行，以提升开发效率。享受这种优化的只有 onDraw() 一个方法。

### 八、在Activity中获取宽高

Activity获取view的宽高， 在onCreate , onResume等方法中获取到的都是0， 因为View的测量过程并不是和Activity的声明周期同步执行的。

view.postpost可以将一个runnable投递到消息队列的尾部，然后等待Looper调用此runnable的时候， View也已经初始化好了。

```java
       view.post(new Runnable() {
            @Override
            public void run() {
                int width = view.getMeasuredWidth();
                int height = view.getMeasuredHeight(); 
            }
        });
```

ViewTreeObserver使用addOnGlobalLayoutListener接口， 当view树的状态发生改变或者View树内部的view的可见性发生改变时，onGlobalLayout都会被调用， 需要注意的是，onGlobalLayout方法可能被调用多次， 代码如下：

```java
 view.getViewTreeObserver().addOnGlobalLayoutListener(new ViewTreeObserver.OnGlobalLayoutListener() {
            @Override
            public void onGlobalLayout() {
                view.getViewTreeObserver().removeOnGlobalLayoutListener(this);
                int width = view.getMeasuredWidth();
                int height = view.getMeasuredHeight();
            }
        });
```

onWindowFocusChanged这个方法的含义是View已经初始化完毕了， 宽高已经准备好了， 需要注意的就是这个方法可能会调用多次， 在Activity onResume和onPause的时候都会调用， 也会有多次调用的情况。

```java
     @Override
    public void onWindowFocusChanged(boolean hasWindowFocus) {
        super.onWindowFocusChanged(hasWindowFocus);
        if(hasWindowFocus){
            int width = view.getMeasuredWidth();
            int height = view.getMeasuredHeight();
        }
    }
```



# 事件分发

## 1. 什么是事件

要了解事件分发，那我们先说说什么是事件，其实这里的事件指的就是点击事件，当用户触摸屏幕的时候，将会产生点击事件（`Touch`事件）

`Touch`事件的相关细节（发生触摸的位置、时间等）被封装成`MotionEvent`对象

**MotionEvent事件类型**

| 事件类型                  | 具体动作                   |
| ------------------------- | -------------------------- |
| MotionEvent.ACTION_DOWN   | 按下View（所有事件的开始） |
| MotionEvent.ACTION_UP     | 抬起View（与DOWN对应）     |
| MotionEvent.ACTION_MOVE   | 滑动View                   |
| MotionEvent.ACTION_CANCEL | 结束事件（非人为原因）     |

**事件序列**：其实就是从手指触摸屏幕到离开屏幕所发生的一系列事件

## 2. 什么是事件分发

我们要讲的事件分发其实就是将点击事件传递到某个具体的`View`，这个传递的过程就叫做事件分发

## 3. 事件在哪些对象间进行传递、顺序是什么

`Activity`的`UI`界面由`Activity`、`ViewGroup`、`View`及其派生类组成

![img](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/dea72ed1763348198755625e2d6caa12~tplv-k3u1fbpfcp-zoom-1.image)

事件分发在这三个对象之间进行传递。

当点击事件发生后，事件先传到`Activity`，再传到`ViewGroup`，最终传到`View`

## 4. 事件分发有啥用？

默认情况下事件分发会按照由`Activity`到`ViewGroup`再到`View`的顺序进行分发，当我们不想`View`进行处理，让`ViewGroup`处理，那就可以进行拦截，这些知识可以用于解决滑动冲突。

例如：外部滑动和内部滑动方向不一致，当`ScrollView`嵌套`Fragment`，且`Fragemnt`内部有个竖向的`ListView`，当用户左右滑动时，要让外部的`View`拦截单击事件，当用户上下滑动时，要让内部的`View`拦截点击事件。怎么拦截，在哪里拦截，就用到了我们这篇文章所讲的内容了。

![img](https://pic1.zhimg.com/80/v2-265a7098554bb61d78047b51a964f900_1440w.jpg)

## 5. 事件分发涉及到的函数及相应的作用

| 方法                  | 作用                             |
| --------------------- | -------------------------------- |
| dispatchTouchEvent    | 进行事件分发                     |
| onInterceptTouchEvent | 事件拦截                         |
| onTouchEvent          | 事件消耗（就是交给当前View处理） |

- **dispatchTouchEvent：** 用来进行事件分发，若事件能够传递到当前`View`，则此方法一定会被调用。
- **onInterceptTouchEvent：** 在`dispatchTouchEvent`方法内被调用，用来判断是否拦截某个事件。若当前`View`拦截了某个事件，则该方法不会再被调用，**返回结果表示是否拦截当前事件**，该方法只在`ViewGroup`中存在。
- **onTouchEvent：** 用来处理点击事件，返回结果表示是否消耗当前事件，若不消耗，则在同一事件序列中，当前`View`无法再次接收到事件。

这三个方法可用以下伪代码表示

```java
public boolean dispatchTouchEvent(MotionEvent ev){
    boolean consume = false;
    if(onInterceptTouchEvent(ev)){
        consume = onTouchEvent(ev);
    }else{
        consume = child.dispatchTouchEvent(ev);
    }
    return consume;
}
复制代码
```

对应的根`ViewGroup`，当一个点击事件产生时，`Activity`会传递给它，这时它的`dispatchTouchEvent`就会被调用，若该`ViewGroup`的`onInterceptTouchEvent`返回`true`，代表拦截该事件，但是否消耗该事件，还要看它的`onTouchEvent`的返回值，如果不拦截，则代表将事件分发下去给子`View`，接着子`View`的`dispatchTouchEvent`方法会被调用，如此反复直到事件被最终处理。

## 6. Activity的事件分发

当一个点击事件发生时，事件最先传到`Activity`的`dispatchTouchEvent()`进行事件分发。这里主要要弄明白`Activity`是怎么将事件分发到`ViewGroup`中的

### 6.1 Demo演示

我们先看一个案例

**（1）** 自定义一个`MyViewGroup`，继承自`ViewGroup`，重写`dispatchTouchEvent()`方法

```java
public class MyViewGroup extends ViewGroup{
    
    public boolean dispatchTouchEvent(MotionEvent ev) {
		Log.i(TAG, "dispatchTouchEvent: ");        
		//这里我们暂时先返回false		
		return false;
    }
}
复制代码
```

**（2）** 在`Activity`的布局中，使用该布局作为最外层布局

```java
<com.ld.eventdispatchdemo.activitydispatch.MyViewGroup xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:id="@+id/myViewGroup"
    android:orientation="vertical"
    tools:context=".activitydispatch.ActivityDispatchActivity">

</com.ld.eventdispatchdemo.activitydispatch.MyViewGroup>
复制代码
```

**（3）** 重写该`Activity`的`dispatchTouchEvent()`和`onTouchEvent()`方法，打印log日志

```java
public class Activity extends AppCompatActivity{
    ...
	private static final String TAG = "Activit_activitydispatch";
    
    @Override
    public boolean dispatchTouchEvent(MotionEvent ev) {

        if(ev.getAction()==MotionEvent.ACTION_DOWN){
            Log.i(TAG, "dispatchTouchEvent: ");
        }
     	//这里是仿照源码的格式写的
        if(getWindow().superDispatchTouchEvent(ev)){
            Log.i(TAG, "dispatchTouchEvent: 这里被调用");
            return true;
        }        
        return onTouchEvent(ev);
    }       
    
    @Override
    public boolean onTouchEvent(MotionEvent event) {
        Log.i(TAG, "onTouchEvent: ");
        return super.onTouchEvent(event);
    }
}
复制代码
```

当`MyViewGroup`的`dispatchTouchEvent`返回`false`时，打印的log日志为：

```java
Activit_activitydispatch: dispatchTouchEvent: 
MyViewGroup_activitydispatch: dispatchTouchEvent: 
Activit_activitydispatch: onTouchEvent: 
Activit_activitydispatch: onTouchEvent: 
Activit_activitydispatch: onTouchEvent: 
Activit_activitydispatch: onTouchEvent: 
Activit_activitydispatch: onTouchEvent: 
复制代码
```

当`MyViewGroup`的`dispatchTouchEvent`返回`true`时，打印的log日志为：

```
Activit_activitydispatch: dispatchTouchEvent: 
MyViewGroup_activitydispatch: dispatchTouchEvent: 
Activit_activitydispatch: dispatchTouchEvent: 这里被调用
MyViewGroup_activitydispatch: dispatchTouchEvent: 
Activit_activitydispatch: dispatchTouchEvent: 这里被调用
MyViewGroup_activitydispatch: dispatchTouchEvent: 
Activit_activitydispatch: dispatchTouchEvent: 这里被调用
MyViewGroup_activitydispatch: dispatchTouchEvent: 
Activit_activitydispatch: dispatchTouchEvent: 这里被调用
复制代码
```

仔细观察可以看到，**当MyViewGroup的dispatchTouchEvent返回false时，Activity的onTouchEvent会被调用，返回true时，不会被调用，这是什么原因呢？**

你可能会有疑问，我的`Activity`的`dispatchTouchEvent()`方法内为何要这样写呢？别急，看完下面的源码你就知道了。

### 6.2 源码解析

**目的：**

1、研究`MyViewGroup`的`dispatchTouchEvent`返回`false`时，`Activity`的`onTouchEvent`会被调用，返回`true`时，不会被调用的原因

`Activity`中的`dispatchTouchEvent()`源码如下：

```java
public boolean dispatchTouchEvent(MotionEvent ev) {
    if (ev.getAction() == MotionEvent.ACTION_DOWN) {
        //该方法为空方法，不用管它
        onUserInteraction();
    }
    if (getWindow().superDispatchTouchEvent(ev)) {
        return true;
    }
    return onTouchEvent(ev);
}
复制代码
```

有没有很熟悉，为了方便观察打日志所以上面我们重写了`Activity`的`dispatchTouchEvent`方法，但内容和源码基本一致。

可以从源码看到，当`getWindow().superDispatchTouchEvent(ev)==true`时，那么此时`return ture`，自然就不会调用底下的`onTouchEvent()`方法，即`Activity`的`onTouchEvent()`。

`getWindow()`返回`Window`对象，`Window`是抽象类，而`PhoneWindow`是`Window`的唯一实现类，所以`getWindow().superDispatchTouchEvent(ev)`其实就是调用的`PhoneWindow`内的`superDispatchTouchEvent(ev)`方法。

看看`PhoneWindow`类源码：

```java
@Override
public boolean superDispatchTouchEvent(MotionEvent event) {
    return mDecor.superDispatchTouchEvent(event);
}
复制代码
```

`PhoneWindow`将事件直接传递给了`DecorView`，接下来看看`DecorView`是什么

```java
public class DecorView extends FrameLayout implements RootViewSurfaceTaker, WindowCallbacks {
                     
}
复制代码
```

`mDecor`是`getWindow().getDecorView()`返回的`View`，通过`setContentView`设置的`View`是该`View`的子`View`。

`DecorView`继承自`FrameLayout(ViewGroup)`，所以`mDecor.superDispatchTouchEvent(event)`其实调用的就是`ViewGroup`的`dispatchTouchEvent()`方法，所以到这里你就懂了吧，

```java
if (getWindow().superDispatchTouchEvent(ev)) {
    return true;
}
复制代码
```

其实就相当于下面这个

```java
if(viewgroup.DispatchTouchEvent(ev)){
    return true;
}
复制代码
```

所以说当我们的`MyLayout`的`DispatchTouchEvent()`返回`true`时，`Activity`的`onTouchEvent`就不会被调用。

### 6.3 事件时怎么从Activity分发到ViewGroup中的

从上面`Activity`的`dispatchTouchEvent`源码可知道，默认状态下，它内部一定会调用该方法，而`if()`条件中的内容其实就是调用`ViewGroup`的`dispatchTouchEvent()`方法，也就是在这里完成了`Activity`到`ViewGroup`的事件分发。

```java
if (getWindow().superDispatchTouchEvent(ev)) {
    return true;
}
复制代码
```

### 6.4 小结：Activity分发的流程图

![img](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/cbc1a84caed84667a88e51250b0eee14~tplv-k3u1fbpfcp-zoom-1.image)

## 7. ViewGroup的事件分发

上面讲了`Activity`在`dispatchTouchEvent`内将事件传递到了`ViewGroup`的`dispatchTouchEvent()`方法中，那么`ViewGroup`又是如何将事件进一步向下分发的呢？

### 7.1 Demo演示

**（1）** 自定义`MyLayout`，继承自`LinearLayout`，重写`onInterceptTouchEvent()`方法，并返回`true`，重写`dispatchTouchEvent()`、`onTouchEvent()`方法，打印log日志

```java
public class MyLayout extends LinearLayout {
    
    private static final String TAG = "MyLayout_ViewGroupDispatch";
    
    @Override
    public boolean dispatchTouchEvent(MotionEvent ev) {
        Log.i(TAG, "dispatchTouchEvent: ");
        return super.dispatchTouchEvent(ev);
    }
    
    @Override
    public boolean onInterceptTouchEvent(MotionEvent ev) {
        Log.i(TAG, "onInterceptTouchEvent: ");
        //此处暂时返回true观察现象
        return true;
    }
    
    @Override
    public boolean onTouchEvent(MotionEvent event) {
        Log.i(TAG, "onTouchEvent: ");
        return super.onTouchEvent(event);
    }   
}
复制代码
```

**（2）** 在`Activity`的布局中，使用该布局作为最外层布局，并在该布局内添加一个按钮

```java
<com.ld.eventdispatchdemo.viewgroupdispatch.MyLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:id="@+id/myLayout"
    tools:context=".viewgroupdispatch.ViewGroupActivity">
    <Button
        android:id="@+id/btn1"
        android:text="Button1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />  
</com.ld.eventdispatchdemo.viewgroupdispatch.MyLayout>
复制代码
```

**（3）** 在`Activity`内为按钮添加点击事件

```java
public class ViewGroupActivity extends AppCompatActivity {
    
    private Button btn1;
    private static final String TAG = "Activity_ViewGroupDispatch";
	@Override
    protected void onCreate(Bundle savedInstanceState) {
        
        btn1 = findViewById(R.id.btn1);
        btn1.setOnClickListener(new View.OnClickListener() {
            @SuppressLint("LongLogTag")
            @Override
            public void onClick(View v) {
                Log.i(TAG, "onClick: 点击了按钮1");
            }
        });
    }           
}
复制代码
```

当`MyLayout`的`onInterceptTouchEvent()`返回`true`时，分别点击空白处、点击按钮，log日志如下：

```
//点击空白处
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: onTouchEvent: 
//点击按钮
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: onTouchEvent: 
复制代码
```

当`MyLayout`的`onInterceptTouchEvent()`返回`false`时，分别点击空白处、点击按钮，log日志如下：

```
//点击空白处
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: onTouchEvent: 
//点击按钮
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
MyLayout_ViewGroupDispatch: dispatchTouchEvent: 
MyLayout_ViewGroupDispatch: onInterceptTouchEvent: 
Activity_ViewGroupDispatch: onClick: 点击了按钮1
复制代码
```

可以看到当`ViewGroup(MyLayout)`的`onInterceptTouchEvent()`返回`true`时，并没有触发按钮的点击事件，并且自身的`onTouchEvent()`方法被调用，当返回`false`时，按钮的点击事件触发，但自身的`onTouchEvent()`方法未被调用。

而且在默认状态下，`onInterceptTouchEvent()`一定会被调用。

以上现象是什么原因呢？接下来我们看看`ViewGroup的dispatchTouchEvent()`方法的源码

### 7.2 源码解析

**目的：**

1、研究当`ViewGroup(MyLayout)`的`onInterceptTouchEvent()`返回`true`时，并没有触发按钮的点击事件，并且自身的`onTouchEvent()`方法被调用，当返回`false`时，按钮的点击事件触发，但自身的`onTouchEvent()`方法未被调用的原因

2、分发事件是怎么从`ViewGroup`分发到`View`中的

`ViewGroup`的`dispatchTouchEvent()`源码：

```java
@Override
public boolean dispatchTouchEvent(MotionEvent ev) {
	...
        
    boolean handled = false;
    if (onFilterTouchEventForSecurity(ev)) {
  		......
         //一大堆代码   
    }
    
    if (!handled && mInputEventConsistencyVerifier != null) {
        mInputEventConsistencyVerifier.onUnhandledEvent(ev, 1);
    }
    return handled;
}
复制代码
```

我们想要了解事件是如何分发，其实是主要看`ViewGroup`的`dispatchTouchEvent()`方法什么时候返回`true`，什么时候返回`false`。看源码可以知道，`ViewGroup`的`dispatchTouchEvent()`方法返回的是`handle`的值，所以我们只需要观察该方法内改变`handle`值的语句。

首先初始化了`handle`的值，默认为`false`

然后你可以看到`dispatchTouchEvent()`的大部分内容都在`if (onFilterTouchEventForSecurity(ev)) {}`这个条件判断内，也就是说如果`onFilterTouchEventForSecurity(ev)`方法返回`true`的话，那么就进入该`if`判断内。若返回`false`，则`dispatchTouchEvent()`返回初始值为`false`的`handled`，表示不分发事件。

查看下`onFilterTouchEventForSecurity(ev)`方法

```java
public boolean onFilterTouchEventForSecurity(MotionEvent event) {
    //noinspection RedundantIfStatement
    if ((mViewFlags & FILTER_TOUCHES_WHEN_OBSCURED) != 0
        && (event.getFlags() & MotionEvent.FLAG_WINDOW_IS_OBSCURED) != 0) {
        // Window is obscured, drop this touch.
        return false;
    }
    return true;
}
复制代码
```

- `FILTER_TOUCHES_WHEN_OBSCURED `是`android:filterTouchesWhenObscured`属性所对应的。`android:filterTouchesWhenObscured`是`true`的话，则表示其他视图在该视图之上，导致该视图被隐藏时，该视图就不再响应触摸事件。
- `MotionEvent.FLAG_WINDOW_IS_OBSCURED`为`true`的话，则表示该视图的窗口是被隐藏的

而我们并没有在`XML`中为控件设置`android:filterTouchesWhenObscured`属性，所以它==0，没有进入`if()`方法，所以`onFilterTouchEventForSecurity()`方法返回`true`，那么` if (onFilterTouchEventForSecurity(ev))`判断必定会进入如下的判断中。

接下来我们看看`if(onFilterTouchEventForSecurity(ev))`判断下的内容

```java
if (onFilterTouchEventForSecurity(ev)) {
    final int action = ev.getAction();
    final int actionMasked = action & MotionEvent.ACTION_MASK;
    
    if (actionMasked == MotionEvent.ACTION_DOWN) {        
        cancelAndClearTouchTargets(ev);
        
        resetTouchState();       
    }   
    
 	......   
}
复制代码
private void resetTouchState() {
    
    clearTouchTargets();
    
    resetCancelNextUpFlag(this);
    mGroupFlags &= ~FLAG_DISALLOW_INTERCEPT;
    mNestedScrollAxes = SCROLL_AXIS_NONE;
}
复制代码
private void clearTouchTargets() {
    TouchTarget target = mFirstTouchTarget;
    if (target != null) {
        do {
            TouchTarget next = target.next;
            target.recycle();
            target = next;
        } while (target != null);
        mFirstTouchTarget = null;
    }
}
复制代码
```

可以看到，若为`ACTION_DOWN`事件，就会触发 `cancelAndClearTouchTargets(ev)`和`resetTouchState()`方法，在`resetTouchState()`方法中，有一个` clearTouchTargets()`方法，而在 `clearTouchTargets()`方法内会将`mFirstTouchTarget`设置为`null`。我们暂时先记住这个`mFristTouchTarget`已经置为`null`了。

我们再看`if (onFilterTouchEventForSecurity(ev)){}`该判断内的其他代码

```java
if (onFilterTouchEventForSecurity(ev)) {
    ......
    //记录是否拦截    
    final boolean intercepted;
    
    if (actionMasked == MotionEvent.ACTION_DOWN
        || mFirstTouchTarget != null) {
        
        //判断是否设置了FLAG_DISALLOW_INTERCEPT这个标记位,默认为false
        //disallowIntercept代表禁止拦截判断
        final boolean disallowIntercept = (mGroupFlags & FLAG_DISALLOW_INTERCEPT) != 0;
        
        if (!disallowIntercept) {
            //关键看这里
            intercepted = onInterceptTouchEvent(ev);
            
            ev.setAction(action); // restore action in case it was changed
        } else {
            intercepted = false;
        }
    } else {
        // There are no touch targets and this action is not an initial down
        // so this view group continues to intercept touches.
        intercepted = true;
    }     
    ......
}
复制代码
```

前面我们知道了`mFirstTouchTarget`为`null`，所以说只要是`ACTION_DOWN`事件，就会进入到` if (actionMasked == MotionEvent.ACTION_DOWN|| mFirstTouchTarget != null) {}`该方法块内，因为我们没有设置`FLAG_DISALLOW_INTERCEPT`属性，所以它为默认为`false`，所以进入到了` if (!disallowIntercept) {}`方法块内，调用了`onInterceptTouchEvent()`方法。这里就解释了为何默认情况下`dispatchTouchEvent()`后会调用`onInterceptTouchEvent()`方法。

接下来我们看下`if (onFilterTouchEventForSecurity(ev)) {}`方法块其余部分源码

```java
if (onFilterTouchEventForSecurity(ev)) {
    ......
        if (!canceled && !intercepted) {
        final View[] children = mChildren;
            
        for (int i = childrenCount - 1; i >= 0; i--) {
            final int childIndex = getAndVerifyPreorderedIndex(
                childrenCount, i, customOrder);
            final View child = getAndVerifyPreorderedView(
                preorderedList, children, childIndex);
            
       		//判断子元素是否能够接受点击事件
            if (!canViewReceivePointerEvents(child)
                || !isTransformedTouchPointInView(x, y, child, null)) {
                ev.setTargetAccessibilityFocus(false);
                continue;
            }
            
            newTouchTarget = getTouchTarget(child);
            if (newTouchTarget != null) {                      
                newTouchTarget.pointerIdBits |= idBitsToAssign;
                break;
            }
            
            resetCancelNextUpFlag(child);
            //调用子元素的dispatchTouchEvent方法
            if (dispatchTransformedTouchEvent(ev, false, child, idBitsToAssign)) {
                // Child wants to receive touch within its bounds.
                mLastTouchDownTime = ev.getDownTime();
                if (preorderedList != null) {
                // childIndex points into presorted list, find original index
                    for (int j = 0; j < childrenCount; j++) {
                        if (children[childIndex] == mChildren[j]) {
                            mLastTouchDownIndex = j;
                            break;
                        }
                    }
                } else {
                    mLastTouchDownIndex = childIndex;
                }
                mLastTouchDownX = ev.getX();
                mLastTouchDownY = ev.getY();
                newTouchTarget = addTouchTarget(child, idBitsToAssign);
                alreadyDispatchedToNewTouchTarget = true;
                break;
            }                           
    }            
}
复制代码
```

在上一个方法块中，`intercepted=onInterceptTouchEvent()`的返回值，当不拦截的时候，`intercepted==false`，进入到`if (!canceled && !intercepted) {}`方法块内。可以看到我们通过`for`循环遍历了所有的子元素，然后判断子元素是否能够接收到点击事件。判断子元素是否能够接收点击事件由两点决定：1、`canViewReceivePointerEvents(child)`判断点击事件坐标是否落在子元素的区域内，2、`isTransformedTouchPointInView(x, y, child, null)`判断子元素是否在播放动画。

所以说当`onInterceptTouchEvent()`返回`false`时，触发了点击事件，返回`true`时没有触发。

若满足这两个条件，则事件传递给它处理。有一个为`ture`则不会进入到该`if (!canceled && !intercepted) {}`方法块内，而是执行下面的代码。

`if (dispatchTransformedTouchEvent(ev, false, child, idBitsToAssign)) {}`这个方法块，`dispatchTransformedTouchEvent()`其实是调用子元素的`dispatchTouchEvent()`方法，`dispatchTransformedTouchEvent()`源码如下：

```java
private boolean dispatchTransformedTouchEvent(MotionEvent event, boolean cancel,View child, int desiredPointerIdBits) {
    
    ......
    if (child == null) {
        //child为null,调用父类的dispatchTouchEvent方法，ViewGroup父类为View，所以是调用View的dispatchTouchEvent方法。
        handled = super.dispatchTouchEvent(transformedEvent);
    } else {
        final float offsetX = mScrollX - child.mLeft;
        final float offsetY = mScrollY - child.mTop;
        transformedEvent.offsetLocation(offsetX, offsetY);
        if (! child.hasIdentityMatrix()) {
            transformedEvent.transform(child.getInverseMatrix());
        }
        
       	//child不为null      
        handled = child.dispatchTouchEvent(transformedEvent);
    }
    ......

}
复制代码
```

可以看到当`child`不为`null`时，调用`child.dispatchTouchEvent(transformedEvent)`，完成了从`ViewGroup`到`View`的事件分发。

### 7.3 事件怎么从ViewGroup分发到View中的

在上面的源码中，`ViewGroup`的`dispatchTouchEvent`方法内，当`onInterceptTouchEvent`返回`false`时，会调用`dispatchTransformedTouchEvent()`方法，而该方法内会调用`View`的`dispatchTouchEvent`，在这里实现了事件从`ViewGroup`到`View`的事件分发。

### 7.4 小结：ViewGroup分发的流程图

![img](data:image/svg+xml;utf8,<?xml version="1.0"?><svg xmlns="http://www.w3.org/2000/svg" version="1.1" width="800" height="600"></svg>)

## 8. View的事件分发

### 8.1 Demo演示

**（1）** 自定义一个`MyButton`，继承自`Button`，重写`dispatchTouchEvent()`和`onTouchEvent()`方法并打印日志

```java
public class MyButton extends AppCompatButton {
    
    @Override
    public boolean dispatchTouchEvent(MotionEvent event) {        
        Log.i(TAG, "dispatchTouchEvent: ");        
        return super.dispatchTouchEvent(event);
    }

    @Override
    public boolean onTouchEvent(MotionEvent event) {

        switch (event.getAction()) {
            case MotionEvent.ACTION_DOWN:
                Log.i(TAG, "onTouchEvent: ACTION_DOWN");
                break;
            default:
                break;
        }
        return super.onTouchEvent(event);
    }       
}
复制代码
```

**（2）** 在`Activity`布局中，放入该控件

```java
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".viewdiapatch.ViewDispatchActivity">

    <com.ld.eventdispatchdemo.viewdiapatch.MyButton   
        android:id="@+id/btn_click"
        android:text="view的点击事件分发"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:clickable="true"/>
</LinearLayout>
复制代码
```

**（3）** 在`Activity`内为按钮添加点击事件和`touch`事件

```java
public class ViewDispatchActivity extends AppCompatActivity {
    
    private static final String TAG = "Activity_viewDispatch";
    private Button btnClick;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        btnClick = findViewById(R.id.btn_click);
        btnClick.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.i(TAG, "onClick: ");                
            }
        });
        
        btnClick.setOnTouchListener(new View.OnTouchListener() {
            @Override
            public boolean onTouch(View v, MotionEvent event) {
                switch (event.getAction()) {
                    case MotionEvent.ACTION_DOWN:
                        Log.i(TAG, "onTouch: ");
                        break;
                }
                //这里暂时先返回false查看日志
                return false; // 返回false，onTouchEvent会被调用
            }
        });
    }    
}
复制代码
```

当按钮的`onTouch()`方法的返回值为`false`时，打印的log日志为：

```java
MyButton_viewDispatch: dispatchTouchEvent: 
Activity_viewDispatch: onTouch: 
MyButton_viewDispatch: onTouchEvent: ACTION_DOWN
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
Activity_viewDispatch: onClick: 
复制代码
```

当按钮的`onTouch()`方法的返回值为`true`时，打印的log日志为：

```java
MyButton_viewDispatch: dispatchTouchEvent: 
Activity_viewDispatch: onTouch: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
MyButton_viewDispatch: dispatchTouchEvent: 
复制代码
```

可以看到当`View`的`onTouch()`方法返回`false`时，`View`的`onTouchEvent()`方法和`onClick()`方法会被调用，当返回`true`时，这两个方法都不会被调用。这是什么原因呢？

### 8.2 源码解析

**目的：**

1、想得知为何`View`的`onTouch()`返回`false`时，它的`onTouchEvent()`和`onClick()`方法会被调用，而返回`false`时都不会被调用。

我们看`View`的`dispatchTouchEvent()`方法源码

```java
public boolean dispatchTouchEvent(MotionEvent event) {
	......
    if (onFilterTouchEventForSecurity(event)) {
        if ((mViewFlags & ENABLED_MASK) == ENABLED && handleScrollBarDragging(event)) {
            result = true;
        }
        //noinspection SimplifiableIfStatement
        ListenerInfo li = mListenerInfo;
        if (li != null && li.mOnTouchListener != null
            && (mViewFlags & ENABLED_MASK) == ENABLED
            && li.mOnTouchListener.onTouch(this, event)) {
            result = true;
        }
        
        if (!result && onTouchEvent(event)) {
            result = true;
        }
    }
    ......
}
复制代码
```

`(mViewFlags & ENABLED_MASK) == ENABLED`代表控件`enable`，`li.mOnTouchListener`代表其设置的`OnTouchListener`，当我们为`View`通过`setOnTouchListener()`方法设置`touch`监听事件时，`li.mOnTouchListener`就不为空。`li.mOnTouchListener.onTouch(this, event)`代表`onTouch()`方法的返回值。

所以说当我们设置了`onTouch`监听事件并返回`false`时，源码这里的`result=false`，所以`if(!result&&onTouchEvent(event))`内的`onTouchEvent`方法会被调用。

当`onTouch()`返回`true`时，`if(!result&&onTouchEvent(event))内!result==false`，所以后面的`onTouchEvent()`方法不会被调用。

`onTouchEvent()`不被调用的时候，`onClick()`也不会被调用，他俩可能有关系，我们看下`onTouchEvent()`的源码

```java
public boolean onTouchEvent(MotionEvent event) {
    
    final boolean clickable = ((viewFlags & CLICKABLE) == CLICKABLE
		|| (viewFlags & LONG_CLICKABLE) == LONG_CLICKABLE)
		|| (viewFlags & CONTEXT_CLICKABLE) == CONTEXT_CLICKABLE;
    
    if ((viewFlags & ENABLED_MASK) == DISABLED) {
        if (action == MotionEvent.ACTION_UP && (mPrivateFlags & PFLAG_PRESSED) != 0) {
            setPressed(false);
        }
        mPrivateFlags3 &= ~PFLAG3_FINGER_DOWN;
        // A disabled view that is clickable still consumes the touch
        // events, it just doesn't respond to them.
        return clickable;
    }
    
    if (clickable || (viewFlags & TOOLTIP) == TOOLTIP) {
        switch (action) {
            case MotionEvent.ACTION_UP:
                ......
                if ((mPrivateFlags & PFLAG_PRESSED) != 0 || prepressed) {  
                    ......
                    if (!mHasPerformedLongPress && !mIgnoreNextUpEvent) {
                        removeLongPressCallback();
                        if (!focusTaken) {
                            if (mPerformClick == null) {
                                mPerformClick = new PerformClick();
                            }
                            if (!post(mPerformClick)) {
                                performClickInternal();
                            }
                        }                    
                    }                               
			break;        
		return true;
	}        
    return false;            
}
复制代码
```

由其中的

```java
final boolean clickable = ((viewFlags & CLICKABLE) == CLICKABLE
	|| (viewFlags & LONG_CLICKABLE) == LONG_CLICKABLE)
	|| (viewFlags & CONTEXT_CLICKABLE) == CONTEXT_CLICKABLE;
复制代码
```

可以看到，只要`View`的`clickable`和`longclickable`有一个为`true`，那么`clickable`就会为`true`。然后会进入到`switch`语句中，在经过各种判断后会执行到`performClickInternal()`方法，而该方法源码为以下内容

```java
private boolean performClickInternal() {    
    notifyAutofillManagerOnClick();
    return performClick();
}
复制代码
```

可以看到调用了`performClick()`方法，接下来看它的源码

```java
public boolean performClick() {
       
    notifyAutofillManagerOnClick();    
    final boolean result;
    final ListenerInfo li = mListenerInfo;
    if (li != null && li.mOnClickListener != null) {
        playSoundEffect(SoundEffectConstants.CLICK);
        li.mOnClickListener.onClick(this);
        result = true;
    } else {
        result = false;
    }
    sendAccessibilityEvent(AccessibilityEvent.TYPE_VIEW_CLICKED);   
    notifyEnterOrExitForAutoFillIfNeeded(true);    
    return result;
}
复制代码
```

可以看到`li.mOnClickListener.onClick(this);`，调用了`click`方法，所以说`onCLick()`方法在`onTouchEvent()`方法内被调用，`onTouchEvent`不被执行，那么`onCLick`一定不会执行。

### 8.3 小结：View分发的流程图

![img](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/a024b209f19045c184908ff82058f17d~tplv-k3u1fbpfcp-zoom-1.image)

## 9. 一个U形图解释

![img](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f6b57f326f1047879e269eefac1d2ad3~tplv-k3u1fbpfcp-zoom-1.image)

# Binder

# 架构分析

MVC、MVP和MVVM是常见的三种架构设计模式，当前MVP和MVVM的使用相对比较广泛，当然MVC也并没有过时之说。而所谓的组件化就是指将应用根据业务需求划分成各个模块来进行开发，每个模块又可以编译成独立的APP进行开发。理论上讲，组件化和前面三种架构设计不是一个层次的。它们之间的关系是，组件化的各个组件可以使用前面三种架构设计。我们只有了解了这些架构设计的特点之后，才能在进行开发的时候选择适合自己项目的架构模式，这也是本文的目的。

## 一、MVC

MVC (Model-View-Controller, 模型-视图-控制器)，标准的MVC是这个样子的：

- 模型层 (Model)：业务逻辑对应的数据模型，无View无关，而与业务相关；
- 视图层 (View)：一般使用XML或者Java对界面进行描述；
- 控制层 (Controllor)：在Android中通常指Activity和Fragment，或者由其控制的业务类。

Activity并非标准的Controller，它一方面用来控制了布局，另一方面还要在Activity中写业务代码，造成了Activity既像View又像Controller。

在Android开发中，就是指直接使用Activity并在其中写业务逻辑的开发方式。显然，一方面Activity本身就是一个视图，另一方面又要负责处理业务逻辑，因此逻辑会比较混乱。

这种开发方式不太适合Android开发。

## 二、MVP

### 1. 概念梳理

MVP (Model-View-Presenter) 是MVC的演化版本，几个主要部分如下：

- 模型层 (Model)：主要提供数据存取功能。
- 视图层 (View)：处理用户事件和视图。在Android中，可能是指Activity、Fragment或者View。
- 展示层 (Presenter)：负责通过Model存取书数据，连接View和Model，从Model中取出数据交给View。

所以，对于MVP的架构设计，我们有以下几点需要说明：

1. 这里的Model是用来存取数据的，也就是用来从指定的数据源中获取数据，不要将其理解成MVC中的Model。在MVC中Model是数据模型，在MVP中，我们用Bean来表示数据模型。
2. Model和View不会直接发生关系，它们需要通过Presenter来进行交互。在实际的开发中，我们可以用接口来定义一些规范，然后让我们的View和Model实现它们，并借助Presenter进行交互即可。

为了说明MVP设计模式，我们给出一个示例程序。你可以在[Github](https://github.com/Shouheng88/Android-references)中获取到它的源代码。

### 2. 示例程序

在该示例中，我们使用了：

1. 开眼视频的API作为数据源；
2. Retrofit进行数据访问；
3. 使用ARouter进行路由；
4. 使用MVP设计模式作为程序架构。

下面是该模块的基本的包结构：

![包结构](https://user-gold-cdn.xitu.io/2018/8/21/1655cbaa31235016?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

这里核心的代码是MVP部分。

这里我们首先定义了MVP模式中的最顶层的View和Presenter，在这里分别是`BaseView`和`BasePresenter`，它们在该项目中是两个空的接口，在一些项目中，我们可以根据自己的需求在这两个接口中添加自己需要的方法。

然后，我们定义了`HomeContract`。它是一个抽象的接口，相当于一层协议，用来规定指定的功能的View和Presenter分别应该具有哪些方法。通常，对于不同的功能，我们需要分别实现一个MVP，每个MVP都会又一个对应的Contract。笔者认为它的好处在于，将指定的View和Presenter的接口定义在一个接口中，更加集中。它们各自需要实现的方法也一目了然地展现在了我们面前。

这里根据我们的业务场景，该接口的定义如下：

```java
    public interface HomeContract {

        interface IView extends BaseView {
            void setFirstPage(List<HomeBean.IssueList.ItemList> itemLists);
            void setNextPage(List<HomeBean.IssueList.ItemList> itemLists);
            void onError(String msg);
        }

        interface IPresenter extends BasePresenter {
            void requestFirstPage();
            void requestNextPage();
        }
    }
复制代码
```

`HomeContract`用来规定View和Presenter应该具有的操作，在这里它用来指定主页的View和Presenter的方法。从上面我们也可以看出，这里的`IView`和`IPresenter`分别实现了`BaseView`和`BasePresenter`。

上面，我们定义了V和P的规范，MVP中还有一项Model，它用来从网络中获取数据。这里我们省去网络相关的具体的代码，你只需要知道`APIRetrofit.getEyepetizerService()`是用来获取Retrofit对应的Service，而`getMoreHomeData()`和`getFirstHomeData()`是用来从指定的接口中获取数据就行。下面是`HomeModel`的定义：

```
public class HomeModel {

    public Observable<HomeBean> getFirstHomeData() {
        return APIRetrofit.getEyepetizerService().getFirstHomeData(System.currentTimeMillis());
    }

    public Observable<HomeBean> getMoreHomeData(String url) {
        return APIRetrofit.getEyepetizerService().getMoreHomeData(url);
    }
}

复制代码
```

OK，上面我们已经完成了Model的定义和View及Presenter的规范的定义。下面，我们就需要具体去实现View和Presenter。

首先是Presenter，下面是我们的`HomePresenter`的定义。在下面的代码中，为了更加清晰地展示其中的逻辑，我删减了一部分无关代码：

```java
public class HomePresenter implements HomeContract.IPresenter {

    private HomeContract.IView view;

    private HomeModel homeModel;

    private String nextPageUrl;

    // 传入View并实例化Model
    public HomePresenter(HomeContract.IView view) {
        this.view = view;
        homeModel = new HomeModel();
    }

    // 使用Model请求数据，并在得到请求结果的时候调用View的方法进行回调
    @Override
    public void requestFirstPage() {
        Disposable disposable = homeModel.getFirstHomeData()
                // ....
                .subscribe(itemLists -> { view.setFirstPage(itemLists); },
                        throwable -> { view.onError(throwable.toString()); });
    }

    // 使用Model请求数据，并在得到请求结果的时候调用View的方法进行回调
    @Override
    public void requestNextPage() {
        Disposable disposable = homeModel.getMoreHomeData(nextPageUrl)
                // ....
                .subscribe(itemLists -> { view.setFirstPage(itemLists); },
                        throwable -> { view.onError(throwable.toString()); });
    }
}
复制代码
```

从上面我们可以看出，在Presenter需要将View和Model建立联系。我们需要在初始化的时候传入View，并实例化一个Model。Presenter通过Model获取数据，并在拿到数据的时候，通过View的方法通知给View层。

然后，就是我们的View层的代码，同样，我对代码做了删减：

```java
@Route(path = BaseConstants.EYEPETIZER_MENU)
public class HomeActivity extends CommonActivity<ActivityEyepetizerMenuBinding> implements HomeContract.IView {

    // 实例化Presenter
    private HomeContract.IPresenter presenter;
    {
        presenter = new HomePresenter(this);
    }

    @Override
    protected int getLayoutResId() {
        return R.layout.activity_eyepetizer_menu;
    }

    @Override
    protected void doCreateView(Bundle savedInstanceState) {
        // ...
        // 使用Presenter请求数据
        presenter.requestFirstPage();
        loading = true;
    }

    private void configList() {
        // ...
        getBinding().rv.addOnScrollListener(new RecyclerView.OnScrollListener() {
            @Override
            public void onScrolled(RecyclerView recyclerView, int dx, int dy) {
                    // 请求下一页的数据
                    presenter.requestNextPage();
                }
            }
        });
    }

    // 当请求到结果的时候在页面上做处理，展示到页面上
    @Override
    public void setFirstPage(List<HomeBean.IssueList.ItemList> itemLists) {
        loading = false;
        homeAdapter.addData(itemLists);
    }

    // 当请求到结果的时候在页面上做处理，展示到页面上
    @Override
    public void setNextPage(List<HomeBean.IssueList.ItemList> itemLists) {
        loading = false;
        homeAdapter.addData(itemLists);
    }

    @Override
    public void onError(String msg) {
        ToastUtils.makeToast(msg);
    }

    // ...
}
复制代码
```

从上面的代码中我们可以看出实际在View中也要维护一个Presenter的实例。 当需要请求数据的时候会使用该实例的方法来请求数据，所以，在开发的时候，我们需要根据请求数据的情况，在Presenter中定义接口方法。

实际上，MVP的原理就是View通过Presenter获取数据，获取到数据之后再回调View的方法来展示数据。

### 3. MVC 和 MVP 的区别

1. MVC 中是允许 Model 和 View 进行交互的，而MVP中，Model 与 View 之间的交互由Presenter完成；
2. MVP 模式就是将 P 定义成一个接口，然后在每个触发的事件中调用接口的方法来处理，也就是将逻辑放进了 P 中，需要执行某些操作的时候调用 P 的方法就行了。

### 4. MVP的优缺点

优点：

1. 降低耦合度，实现了 Model 和 View 真正的完全分离，可以修改 View 而不影响 Modle；
2. 模块职责划分明显，层次清晰；
3. 隐藏数据；
4. Presenter 可以复用，一个 Presenter 可以用于多个 View，而不需要更改 Presenter 的逻辑；
5. 利于测试驱动开发，以前的Android开发是难以进行单元测试的；
6. View 可以进行组件化，在MVP当中，View 不依赖 Model。

缺点：

1. Presenter 中除了应用逻辑以外，还有大量的 View->Model，Model->View 的手动同步逻辑，造成 Presenter 比较笨重，维护起来会比较困难；
2. 由于对视图的渲染放在了 Presenter 中，所以视图和 Presenter 的交互会过于频繁；
3. 如果 Presenter 过多地渲染了视图，往往会使得它与特定的视图的联系过于紧密，一旦视图需要变更，那么Presenter也需要变更了。

## 三、MVVM (分手大师)

### 1. 基础概念

MVVM 是 Model-View-ViewModel 的简写。它本质上就是 MVC 的改进版。MVVM 就是将其中的 View 的状态和行为抽象化，让我们将视图 UI 和业务逻辑分开。

- 模型层 (Model)：负责从各种数据源中获取数据；
- 视图层 (View)：在 Android 中对应于 Activity 和 Fragment，用于展示给用户和处理用户交互，会驱动 ViewModel 从 Model 中获取数据；
- ViewModel 层：用于将 Model 和 View 进行关联，我们可以在 View 中通过 ViewModel 从 Model 中获取数据；当获取到了数据之后，会通过自动绑定，比如 DataBinding，来将结果自动刷新到界面上。

使用 Google 官方的 Android Architecture Components ，我们可以很容易地将 MVVM 应用到我们的应用中。下面，我们就使用它来展示一下 MVVM 的实际的应用。你可以在[Github](https://github.com/Shouheng88/Android-references)中获取到它的源代码。

### 2. 示例程序

在该项目中，我们使用了：

1. 果壳网的 API 作为数据源；
2. 使用 Retrofit 进行网络数据访问；
3. 使用 ViewMdeol 作为整体的架构设计。

该项目的包结构如下图所示：

![mvvm](https://user-gold-cdn.xitu.io/2018/8/21/1655cbafa7524eff?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

这里的`model.data`下面的类是对应于网络的数据实体的，由JSON自动生成，这里我们不进行详细描述。这里的`model.repository`下面的两个类是用来从网络中获取数据信息的，我们也忽略它的定义。

上面就是我们的 Model 的定义，并没有太多的内容，基本与 MVP 一致。

下面的是 ViewModel 的代码，我们选择了其中的一个方法来进行说明。当我们定义 ViewModel 的时候，需要继承 ViewModel 类。

```java
public class GuokrViewModel extends ViewModel {

    public LiveData<Resource<GuokrNews>> getGuokrNews(int offset, int limit) {
        MutableLiveData<Resource<GuokrNews>> result = new MutableLiveData<>();
        GuokrRetrofit.getGuokrService().getNews(offset, limit)
                .subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread())
                .subscribe(new Observer<GuokrNews>() {
                    @Override
                    public void onError(Throwable e) {
                        result.setValue(Resource.error(e.getMessage(), null));
                    }

                    @Override
                    public void onComplete() { }

                    @Override
                    public void onSubscribe(Disposable d) { }

                    @Override
                    public void onNext(GuokrNews guokrNews) {
                        result.setValue(Resource.success(guokrNews));
                    }
                });
        return result;
    }
}
复制代码
```

这里的 ViewModel 来自 `android.arch.lifecycle.ViewModel`，所以，为了使用它，我们还需要加入下面的依赖：

```
api "android.arch.lifecycle:runtime:$archVersion"
api "android.arch.lifecycle:extensions:$archVersion"
annotationProcessor "android.arch.lifecycle:compiler:$archVersion"
复制代码
```

在 ViewModel 的定义中，我们直接使用 Retrofit 来从网络中获取数据。然后当获取到数据的时候，我们使用 LiveData 的方法把数据封装成一个对象返回给 View 层。在 View 层，我们只需要调用该方法，并对返回的 LiveData 进行"监听"即可。这里，我们将错误信息和返回的数据信息进行了封装，并且封装了一个代表当前状态的枚举信息，你可以参考源代码来详细了解下这些内容。

上面我们定义完了 Model 和 ViewModel，下面我们看下 View 层的定义，以及在 View 层中该如何使用 ViewModel。

```java
@Route(path = BaseConstants.GUOKR_NEWS_LIST)
public class NewsListFragment extends CommonFragment<FragmentNewsListBinding> {

    private GuokrViewModel guokrViewModel;

    private int offset = 0;

    private final int limit = 20;

    private GuokrNewsAdapter adapter;

    @Override
    protected int getLayoutResId() {
        return R.layout.fragment_news_list;
    }

    @Override
    protected void doCreateView(Bundle savedInstanceState) {
        // ...

        guokrViewModel = ViewModelProviders.of(this).get(GuokrViewModel.class);

        fetchNews();
    }

    private void fetchNews() {
        guokrViewModel.getGuokrNews(offset, limit).observe(this, guokrNewsResource -> {
            if (guokrNewsResource == null) {
                return;
            }
            switch (guokrNewsResource.status) {
                case FAILED:
                    ToastUtils.makeToast(guokrNewsResource.message);
                    break;
                case SUCCESS:
                    adapter.addData(guokrNewsResource.data.getResult());
                    adapter.notifyDataSetChanged();
                    break;
            }
        });
    }
}
复制代码
```

以上就是我们的 View 层的定义，这里我们先使用了

这里的`view.fragment`包下面的类对应于实际的页面，这里我们 `ViewModelProviders` 的方法来获取我们需要使用的 ViewModel，然后，我们直接使用该 ViewModel 的方法获取数据，并对返回的结果进行“监听”即可。

以上就是 MVVM 的基本使用，当然，这里我们并没有使用 DataBinding 直接与返回的列表信息进行绑定，它被更多的用在了整个 Fragment 的布局中。

### 3. MVVM 的优点和缺点

MVVM模式和MVC模式一样，主要目的是分离视图（View）和模型（Model），有几大优点：

1. **低耦合**：视图（View）可以独立于Model变化和修改，一个 ViewModel 可以绑定到不同的 View 上，当 View 变化的时候 Model 可以不变，当 Model 变化的时候 View 也可以不变。
2. **可重用性**：你可以把一些视图逻辑放在一个 ViewModel 里面，让很多 view 重用这段视图逻辑。
3. **独立开发**：开发人员可以专注于业务逻辑和数据的开发（ViewModel），设计人员可以专注于页面设计。
4. **可测试**：界面素来是比较难于测试的，而现在测试可以针对 ViewModel 来写。

## 四、组件化

### 1. 基础概念

所谓的**组件化**，通俗理解就是将一个工程分成各个模块，各个模块之间相互解耦，可以独立开发并编译成一个独立的 APP 进行调试，然后又可以将各个模块组合起来整体构成一个完整的 APP。它的好处是当工程比较大的时候，便于各个开发者之间分工协作、同步开发；被分割出来的模块又可以在项目之间共享，从而达到复用的目的。组件化有诸多好处，尤其适用于比较大型的项目。

简单了解了组件化之后，让我们来看一下如何实现组件化开发。你可能之前听说过组件化开发，或者被其高大上的称谓吓到了，但它实际应用起来并不复杂，至少借助了现成的框架之后并不复杂。这里我们先梳理一下，在应用组件化的时候需要解决哪些问题：

1. **如何分成各个模块？** 我们可以根据业务来进行拆分，对于比较大的功能模块可以作为应用的一个模块来使用，但是也应该注意，划分出来的模块不要过多，否则可能会降低编译的速度并且增加维护的难度。
2. **各个模块之间如何进行数据共享和数据通信？** 我们可以把需要共享的数据划分成一个单独的模块来放置公共数据。各个模块之间的数据通信，我们可以使用阿里的 ARouter 进行页面的跳转，使用封装之后的 RxJava 作为 EventBus 进行全局的数据通信。
3. **如何将各个模块打包成一个独立的 APP 进行调试？** 首先这个要建立在2的基础上，然后，我们可以在各个模块的 gradle 文件里面配置需要加载的 AndroidManifest.xml 文件，并可以为每个应用配置一个独立的 Application 和启动类。
4. **如何防止资源名冲突问题？** 遵守命名规约就能规避资源名冲突问题。
5. **如何解决 library 重复依赖以及 sdk 和依赖的第三方版本号控制问题？** 可以将各个模块公用的依赖的版本配置到 settings.gradle 里面，并且可以建立一个公共的模块来配置所需要的各种依赖。

Talk is cheap，下面让我们动手实践来应用组件化进行开发。你可以在[Github](https://github.com/Shouheng88/Android-references)中获取到它的源代码。

### 2. 组件化实践

#### 包结构

首先，我们先来看整个应用的包的结构。如下图所示，该模块的划分是根据各个模块的功能来决定的。图的右侧白色的部分是各个模块的文件路径，我推荐使用这种方式，而不是将各个模块放置在 app 下面，因为这样看起来更加的清晰。为了达到这个目的，你只需要按照下面的方式在 settings.gralde 里面配置一下各个模块的路径即可。注意在实际应用的时候模块的路径的关系，不要搞错了。

然后，我们介绍一下这里的 commons 模块。它用来存放公共的资源和一些依赖，这里我们将两者放在了一个模块中以减少模块的数量。下面是它的 gradle 的部分配置。这里我们使用了 api 来引入各个依赖，以便在其他的模块中也能使用这些依赖。

```groovy
dependencies {
    api fileTree(include: ['*.jar'], dir: 'libs')
    // ...
    // router
    api 'com.alibaba:arouter-api:1.3.1'
    annotationProcessor 'com.alibaba:arouter-compiler:1.1.4'
    // walle
    api 'com.meituan.android.walle:library:1.1.6'
    // umeng
    api 'com.umeng.sdk:common:1.5.3'
    api 'com.umeng.sdk:analytics:7.5.3'
    api files('libs/pldroid-player-1.5.0.jar')
}
复制代码
```

#### 路由

接着，我们来看一下路由框架的配置。这里，我们使用阿里的 ARouter 来进行页面之间的跳转，你可以在[Github](https://github.com/alibaba/ARouter)上面了解该框架的配置和使用方式。这里我们只讲解一下在组件化开发的时候需要注意的地方。注意到 ARouter 是通过注解来进行页面配置的，并且它的注解是在编译的时候进行处理的。所以，我们需要引入`arouter-compiler`来使用它的编译时处理功能。需要注意的地方是，我们只要在公共的模块中加入`arouter-api`就可以使用ARouter的API了，但是需要在每个模块中引入`arouter-compiler`才能使用编译时注解。也就是说，我们需要在每个模块中都加入`arouter-compiler`依赖。

#### 模块独立

为了能够将各个模块编译成一个独立的 APP，我们需要在 Gradle 里面做一些配置。

首先，我们需要在`gradle.properties`定义一些布尔类型的变量用来判断各个模块是作为一个 library 还是 application 进行编译。这里我的配置如下面的代码所示。也就是，我为每个模块都定义了这么一个布尔类型的变量，当然，你也可以只定义一个变量，然后在各个模块中使用同一个变量来进行判断。

```groovy
isGuokrModuleApp=false
isLiveModuleApp=false
isLayoutModuleApp=false
isLibraryModuleApp=false
isEyepetizerModuleApp=false
复制代码
```

然后，我们来看一下各个模块中的 gradle 该如何配置，这里我们以开眼视频的功能模块作为例子来进行讲解。首先，一个模块作为 library 还是 application 是根据引用的 plugin 来决定的，所以，我们要根据之前定义的布尔变量来决定使用的 plugin：

```groovy
if (isEyepetizerModuleApp.toBoolean()) {
    apply plugin: 'com.android.application'
} else {
    apply plugin: 'com.android.library'
}
复制代码
```

假如我们要将某个模块作为一个独立的 APP，那么启动类你肯定需要配置。这就意味着你需要两个 AndroidManifest.xml 文件，一个用于 library 状态，一个用于 application 状态。所以，我们可以在 main 目录下面再定义一个 AndroidManifest.xml，然后，我们在该配置文件中不只指定启动类，还使用我们定义的 Application。指定 Application 有时候是必须的，比如你需要在各个模块里面初始化 ARouter 等等。这部分代码就不给出了，可以参考源码，这里我们给出一下在 Gradle 里面指定 AndroidManifest.xml 的方式。

如下所示，我们可以根据之前定义的布尔值来决定使用哪一个配置文件：

```groovy
    sourceSets {
        main {
            jniLibs.srcDirs = ['libs']
            if (isEyepetizerModuleApp.toBoolean()) {
                manifest.srcFile "src/main/debug/AndroidManifest.xml"
            } else {
                manifest.srcFile "src/main/AndroidManifest.xml"
            }
        }
    }
复制代码
```

此外，还需要注意的是，如果我们希望在每个模块中都能应用 DataBinding 和 Java 8 的一些特性，那么你需要在每个模块里面都加入下面的配置：

```groovy
    // use data binding
    dataBinding {
        enabled = true
    }
    // use java 8 language
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
复制代码
```

对于编译时注解之类的配置，我们也需要在每个模块里面都进行声明。

完成了以上的配置，我们只要根据需要编译的类型，修改之前定义的布尔值，来决定是将该模块编译成 APP 还是作为类库来使用即可。

以上就是组件化在 Android 开发当中的应用。

## 总结

MVC、MVP和MVVM各有各自的特点，可以根据应用开发	的需要选择适合自己的架构模式。组件化的目的就在于保持各个模块之间的独立从而便于分工协作。它们之间的关系就是，你可以在组件化的各个模块中应用前面三种架构模式的一种或者几种。



# ANR怎么产生?怎么捕捉？

## ANR是什么？

***Application Not Responding***的缩写，即应用程序无响应。简单来说，就是应用跑着跑着，突然duang~，界面卡住了，无法响应用户的操作如触摸事件等。

## 触发ANR的原因

- 应用进程自身引起

> 例如：
>
> 1. 主线程阻塞、挂起、死循环。
> 2. 应用进程的其他线程的CPU占用率高，使得主线程无法抢占到CPU时间片。

- 其他进程间接引起**（误伤）**

> 例如：
>
> 1. 当前应用进程进行进程间通信请求其他进程，其他进程的操作长时间没有反馈
> 2. 其他进程的CPU占用率极高，使得当前应用进程无法抢占到CPU时间片

## ANR的分类

1. 应用在5秒内未响应用户的输入事件
2. BroadcastReceiver未在10秒内完成相关的处理
3. Service的各个生命走起函数时20秒内没有执行完毕

主要还是以上三种情况，其根本原因都是主线程被阻塞导致的。

> **Tips:**
> 其中2,3属于Background ANR，实际上已经发生了ANR，但不会进行对话框弹出。可以在Android开发者选项—>高级—>显示所有”应用程序无响应“，勾选后即可对后台ANR也进行弹框显示。

## 问题分解

要实现捕获ANR功能，简单来说，需要解决以下问题：

### 获取什么信息？

#### 1. Cause reason

当ANR产生的时候，logcat会打印出一段log，会输出类似下面的信息。

- 首先可以得到ANR所在进程的进程名、进程号、及出错的组件；
- 其中`Reason`主要描述了ANR产生的具体原因/分类；
- `CPU usage...ago`则主要记录了ANR发生前CPU的使用状况；
- `CPU usage...later`则记录了ANR发生之后CPU的使用状况。

> E/ActivityManager: ANR in com.example.testapp (com.example.testapp/.CrashTestActivity)
>      PID: 2480
>      Reason: Input dispatching timed out (Waiting because the touched window has not finished processing the input events that were previously delivered to it.)
>      Load: 0.06 / 0.08 / 0.05
>      CPU usage from 9865ms to 0ms ago:
>        0.7% 1558/system_server: 0% user + 0.7% kernel / faults: 39 minor
>        0.4% 1143/adbd: 0% user + 0.4% kernel / faults: 117 minor
>        0.4% 1796/com.estrongs.android.pop: 0.2% user + 0.2% kernel / faults: 95 minor
>        0.2% 1132/surfaceflinger: 0% user + 0.2% kernel
>        0.1% 1114/kworker/0:1H: 0% user + 0.1% kernel
>        0.1% 1131/rild: 0% user + 0.1% kernel
>        0.1% 1682/com.android.phone: 0% user + 0.1% kernel
>       +0% 2510/logcat: 0% user + 0% kernel
>      0.8% TOTAL: 0.1% user + 0.7% kernel + 0% iowait
>      CPU usage from 1098ms to 1603ms later:
>        2% 1558/system_server: 2% user + 0% kernel
>          2% 1573/ActivityManager: 2% user + 0% kernel
>      0% TOTAL: 0% user + 0% kernel

结合此部分信息进行分析可以初步得出产生ANR的基本原因，以及排除是否属于误伤。什么意思呢？也就是说如果发现ANR前后有某个进程在占用大量CPU，那么ANR的产生很可能是误伤，具体可以回看上面关于ANR触发原因一节。



#### 2. ANR traces

在知道了Cause reason之后，需要进一步的信息来确定ANR在代码中的位置，这个时候就要去查看traces文件了。每次产生ANR之后，系统都会向`/data/anr/traces.txt`中写入新的数据。内容大概如下：

1）介于 `----- pid 0000 xxx -----` 与` ----- end 0000 ----- `之间的为进程0000的所有线程堆栈信息。一般来说，发生ANR的进程信息会在文件头部，下面AMS源码分析的时候会说明为什么。
2) ` "main" prio=5 tid=1 TIMED_WAIT`分为为线程名、线程优先级（默认值5）、线程ID、线程状态；主线程之后会接着打印进程中其他线程的信息，此处不再贴出。

> ----- pid 2480 at 2017-04-06 08:48:58 -----
> Cmd line: com.example.testapp
>
> JNI: CheckJNI is on; workarounds are off; pins=0; globals=263
>
> DALVIK THREADS:
> (mutexes: tll=0 tsl=0 tscl=0 ghl=0)
>
> "main" prio=5 tid=1 TIMED_WAIT
>   | group="main" sCount=1 dsCount=0 obj=0xaccdcbd8 self=0xb80204a0
>   | sysTid=2480 nice=0 sched=0/0 cgrp=[fopen-error:2] handle=-1217093536
>   | state=S schedstat=( 0 0 0 ) utm=2 stm=1 core=1
>   at java.lang.VMThread.sleep(Native Method)
>   at java.lang.Thread.sleep(Thread.java:1013)
>   at java.lang.Thread.sleep(Thread.java:995)
>   at com.tencent.bugly.proguard.ag.a(BUGLY:897)
>   at com.tencent.bugly.crashreport.crash.anr.BuglyTestANR_Reciver.onReceive(BUGLY:30)
>   at android.app.LoadedApk$ReceiverDispatcher$Args.run(LoadedApk.java:768)
>   at android.os.Handler.handleCallback(Handler.java:733)
>   at android.os.Handler.dispatchMessage(Handler.java:95)
>   at android.os.Looper.loop(Looper.java:136)
>   at android.app.ActivityThread.main(ActivityThread.java:5017)
>   at java.lang.reflect.Method.invokeNative(Native Method)
>   at java.lang.reflect.Method.invoke(Method.java:515)
>   at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:779)
>   at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:595)
>   at dalvik.system.NativeStart.main(Native Method)
>
> "AnotherThread1" xxx
>
> "AnotherThread2" xxx
>
> ----- end 2480 -----
>
> ----- pid 1558 at 2017-04-06 08:48:58 -----
> Cmd line: another_process_name
> ----- end 2480 -----

> Tips:
> 关于ANR traces的保存时长：
> traces.txt：只保留最近一次发生ANR时的信息，位置：/data/anr/traces.txt
> DropBox： Android 2.2 开始增加, 会保留历史上发生的所有ANR的logs，位置：/data/system/dropbox，保存时长3天。详见：ActivityManagerService.addErrorToDropBox()
>
> 相关源码：
> ActivityManagerService.java
> DropBoxManagerService.java
> SystemServer.java

#### 3. 关于线程状态

了解线程的状态对分析traces文件至关重要，下表列出了各线程的状态及含义：

![thread](https://img-blog.csdn.net/20171127194231339?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvY29kZXpqeA==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

### Read The Fucking Source Code

在解释后面的两个问题：2.去哪里获取？3.什么时候去获取？之前，我们需要简单的阅读下`ActivityManagerService`的源码了。

1) 在产生ANR的时候，会回调到AMS的`appNotResponding()`方法，以下为关键代码，中文注释为相关代码的解读：

```java
final void appNotResponding(ProcessRecord app, ActivityRecord activity,
        ActivityRecord parent, boolean aboveSystem, final String annotation) {
    // firstPids与lastPids将记录将要dump线程堆栈信息的进程号，其中firstPids会优先输出，详见后面的dumpStackTraces()方法
    ArrayList<Integer> firstPids = new ArrayList<Integer>(5);
    SparseArray<Boolean> lastPids = new SparseArray<Boolean>(20);

    ...

    synchronized (this) {
        // 判断重启、已处于ANR或Crash状态直接返回不处理
        // PowerManager.reboot() can block for a long time, so ignore ANRs while shutting down.
        if (mShuttingDown) {
            Slog.i(TAG, "During shutdown skipping ANR: " + app + " " + annotation);
            return;
        } else if (app.notResponding) {
            Slog.i(TAG, "Skipping duplicate ANR: " + app + " " + annotation);
            return;
        } else if (app.crashing) {
            Slog.i(TAG, "Crashing app skipping ANR: " + app + " " + annotation);
            return;
        }

        // 设置notResponding标志位
        // In case we come through here for the same app before completing
        // this one, mark as anring now so we will bail out.
        app.notResponding = true;

        ...

        // 这里将把当前进程的id最先加到列表中，因此能保证产生ANR的进程能在traces.txt的头部。
        // Dump thread traces as quickly as we can, starting with "interesting" processes.
        firstPids.add(app.pid);

        int parentPid = app.pid;
        if (parent != null && parent.app != null && parent.app.pid > 0) parentPid = parent.app.pid;
        if (parentPid != app.pid) firstPids.add(parentPid);

        if (MY_PID != app.pid && MY_PID != parentPid) firstPids.add(MY_PID);

        // 将设有persistent属性的进程加入firstPids队列，其他则加入lastPids队列
        // 其中mLruProcesses根据LRU算法存储了最近使用的进程信息
        for (int i = mLruProcesses.size() - 1; i >= 0; i--) {
            ProcessRecord r = mLruProcesses.get(i);
            if (r != null && r.thread != null) {
                int pid = r.pid;
                if (pid > 0 && pid != app.pid && pid != parentPid && pid != MY_PID) {
                    if (r.persistent) {
                        firstPids.add(pid);
                    } else {
                        lastPids.put(pid, Boolean.TRUE);
                    }
                }
            }
        }
    }

    // 准备在logcat中打印出Cause Reason信息
    // Log the ANR to the main log.
    StringBuilder info = new StringBuilder();
    info.setLength(0);
    info.append("ANR in ").append(app.processName);
    if (activity != null && activity.shortComponentName != null) {
        info.append(" (").append(activity.shortComponentName).append(")");
    }
    info.append("\n");
    info.append("PID: ").append(app.pid).append("\n");
    if (annotation != null) {
        info.append("Reason: ").append(annotation).append("\n");
    }
    if (parent != null && parent != activity) {
        info.append("Parent: ").append(parent.shortComponentName).append("\n");
    }

    final ProcessCpuTracker processCpuTracker = new ProcessCpuTracker(true);

    // 执行此函数将dump相关进程中的线程堆栈信息到traces.txt文件中
    File tracesFile = dumpStackTraces(true, firstPids, processCpuTracker, lastPids,
            NATIVE_STACKS_OF_INTEREST);

    String cpuInfo = null;
    // 打印CPU usage相关信息
    if (MONITOR_CPU_USAGE) {
        updateCpuStatsNow();
        synchronized (mProcessCpuTracker) {
            cpuInfo = mProcessCpuTracker.printCurrentState(anrTime);
        }
        info.append(processCpuTracker.printCurrentLoad());
        info.append(cpuInfo);
    }

    info.append(processCpuTracker.printCurrentState(anrTime));

    Slog.e(TAG, info.toString());
    if (tracesFile == null) {
        // There is no trace file, so dump (only) the alleged culprit's threads to the log
        Process.sendSignal(app.pid, Process.SIGNAL_QUIT);
    }

    // 添加ANR信息至DropBox，默认有效期为3天
    addErrorToDropBox("anr", app, app.processName, activity, parent, annotation,
            cpuInfo, tracesFile, null);

    ...

    // 此处获取开发者选项—>高级—>显示所有"应用程序无响应"中的值，若勾选了显示Background ANR，则会显示Broadcast等后台组件所产生的ANR Dialog
    // Unless configured otherwise, swallow ANRs in background processes & kill the process.
    boolean showBackground = Settings.Secure.getInt(mContext.getContentResolver(),
            Settings.Secure.ANR_SHOW_BACKGROUND, 0) != 0;

    synchronized (this) {
        mBatteryStatsService.noteProcessAnr(app.processName, app.uid);

        if (!showBackground && !app.isInterestingToUserLocked() && app.pid != MY_PID) {
            app.kill("bg anr", true);
            return;
        }

        // Set the app's notResponding state, and look up the errorReportReceiver
        makeAppNotRespondingLocked(app,
                activity != null ? activity.shortComponentName : null,
                annotation != null ? "ANR " + annotation : "ANR",
                info.toString());

        // 通过hander发送消息，通知显示ANR Dialog
        // Bring up the infamous App Not Responding dialog
        Message msg = Message.obtain();
        HashMap<String, Object> map = new HashMap<String, Object>();
        msg.what = SHOW_NOT_RESPONDING_MSG;
        msg.obj = map;
        msg.arg1 = aboveSystem ? 1 : 0;
        map.put("app", app);
        if (activity != null) {
            map.put("activity", activity);
        }

        mHandler.sendMessage(msg);
    }
}
```

2) 我们来详细看下`dumpStackTraces()`这个方法，此处将dump出`firstPids`与`lastPids`进程的相关线程堆栈信息至`traces.txt`，中文注释为相关代码的解读。

```java
public static File dumpStackTraces(boolean clearTraces, ArrayList<Integer> firstPids,
        ProcessCpuTracker processCpuTracker, SparseArray<Boolean> lastPids, String[] nativeProcs) {
    // 根据此环境变量获取traces.txt生成路径，默认值为/data/anr/traces.txt
    String tracesPath = SystemProperties.get("dalvik.vm.stack-trace-file", null);
    if (tracesPath == null || tracesPath.length() == 0) {
        return null;
    }

    File tracesFile = new File(tracesPath);
    try {
        File tracesDir = tracesFile.getParentFile();
        if (!tracesDir.exists()) {
            tracesDir.mkdirs();
            if (!SELinux.restorecon(tracesDir)) {
                return null;
            }
        }
        // 删除旧的traces.txt文件，并创建新文件
        FileUtils.setPermissions(tracesDir.getPath(), 0775, -1, -1);  // drwxrwxr-x

        if (clearTraces && tracesFile.exists()) tracesFile.delete();
        tracesFile.createNewFile();
        FileUtils.setPermissions(tracesFile.getPath(), 0666, -1, -1); // -rw-rw-rw-
    } catch (IOException e) {
        Slog.w(TAG, "Unable to prepare ANR traces file: " + tracesPath, e);
        return null;
    }

    dumpStackTraces(tracesPath, firstPids, processCpuTracker, lastPids, nativeProcs);
    return tracesFile;
}

private static void dumpStackTraces(String tracesPath, ArrayList<Integer> firstPids,
        ProcessCpuTracker processCpuTracker, SparseArray<Boolean> lastPids, String[] nativeProcs) {
    // Use a FileObserver to detect when traces finish writing.
    // The order of traces is considered important to maintain for legibility.
    // 每个进程是按照先后顺序dump信息至traces.txt文件中的
    // 通过FileObserver监听完成写入的操作，并通过wait()/notify()机制等待/唤醒，并继续发送Signal给下一个进程，见下面的for循环
    FileObserver observer = new FileObserver(tracesPath, FileObserver.CLOSE_WRITE) {
        @Override
        public synchronized void onEvent(int event, String path) { notify(); }
    };

    try {
        observer.startWatching();

        // First collect all of the stacks of the most important pids.
        if (firstPids != null) {
            try {
                int num = firstPids.size();
                for (int i = 0; i < num; i++) {
                    synchronized (observer) {
                        // 目标进程的虚拟机实例接收到SIGNAL_QUIT信号后会由"Signal Catcher"线程将进程中各个线程的函数堆栈信息输出到traces.txt文件中.
                        // 优先输出firstPids中的进程堆栈信息
                        Process.sendSignal(firstPids.get(i), Process.SIGNAL_QUIT);
                        observer.wait(200);  // Wait for write-close, give up after 200msec
                    }
                }
            } catch (InterruptedException e) {
                Slog.wtf(TAG, e);
            }
        }

        // Next collect the stacks of the native pids
        if (nativeProcs != null) {
            int[] pids = Process.getPidsForCommands(nativeProcs);
            if (pids != null) {
                for (int pid : pids) {
                    Debug.dumpNativeBacktraceToFile(pid, tracesPath);
                }
            }
        }

        // Lastly, measure CPU usage.
        if (processCpuTracker != null) {
            processCpuTracker.init();
            System.gc();
            processCpuTracker.update();
            try {
                synchronized (processCpuTracker) {
                    processCpuTracker.wait(500); // measure over 1/2 second.
                }
            } catch (InterruptedException e) {
            }
            processCpuTracker.update();

            // 获取最近频繁使用CPU的进程
            // We'll take the stack crawls of just the top apps using CPU.
            final int N = processCpuTracker.countWorkingStats();
            int numProcs = 0;
            for (int i=0; i<N && numProcs<5; i++) {
                ProcessCpuTracker.Stats stats = processCpuTracker.getWorkingStats(i);
                // 根据频繁使用CPU的进程与lastPids输出相关进程堆栈信息
                if (lastPids.indexOfKey(stats.pid) >= 0) {
                    numProcs++;
                    try {
                        synchronized (observer) {
                            Process.sendSignal(stats.pid, Process.SIGNAL_QUIT);
                            observer.wait(200);  // Wait for write-close, give up after 200msec
                        }
                    } catch (InterruptedException e) {
                        Slog.wtf(TAG, e);
                    }

                }
            }
        }
    } finally {
        observer.stopWatching();
    }
}
```



## 去哪里获取？

### 1. Cause reason:

- 关于reason信息的获取，到目前为止，我们只知道能在logcat中能检索到相关信息，难道要开个线程不断循环去检测logs？这想法看来还是Too Young Too Simple。
- 这里先说下结论，可通过ActivityManagerService.getProcessesInErrorState()方法获取进程的ANR信息，此方法是通过逆向Bugly时发现的，后面会讲到。
- 此方法会遍历mLruProcesses，并根据进程目前的异常状态如crash或者anr类型，返回具体的ProcessErrorStateInfo，具体看代码，比较简单：

```java
public List<ActivityManager.ProcessErrorStateInfo> getProcessesInErrorState() {
    ...

    synchronized (this) {

        // iterate across all processes
        for (int i=mLruProcesses.size()-1; i>=0; i--) {
            ProcessRecord app = mLruProcesses.get(i);
            if (!allUsers && app.userId != userId) {
                continue;
            }
            if ((app.thread != null) && (app.crashing || app.notResponding)) {
                // This one's in trouble, so we'll generate a report for it
                // crashes are higher priority (in case there's a crash *and* an anr)
                ActivityManager.ProcessErrorStateInfo report = null;
                if (app.crashing) {
                    report = app.crashingReport;
                } else if (app.notResponding) {
                    report = app.notRespondingReport;
                }

                if (report != null) {
                    if (errList == null) {
                        errList = new ArrayList<ActivityManager.ProcessErrorStateInfo>(1);
                    }
                    errList.add(report);
                } else {
                    Slog.w(TAG, "Missing app error report, app = " + app.processName +
                            " crashing = " + app.crashing +
                            " notResponding = " + app.notResponding);
                }
            }
        }
    }

    return errList;
}
```

注意app.notRespondingReport非空的时候才会返回，那它是什么时候初始化的呢？是在makeAppNotRespondingLocked()方法中。其中此方法又是在appNotResponding()中被调用的（在所有进程写完traces.txt之后，可回看上面AMS相关代码）

```java
private void makeAppNotRespondingLocked(ProcessRecord app,
        String activity, String shortMsg, String longMsg) {
    app.notResponding = true;
    app.notRespondingReport = generateProcessError(app,
            ActivityManager.ProcessErrorStateInfo.NOT_RESPONDING,
            activity, shortMsg, longMsg, null);
    startAppProblemLocked(app);
    app.stopFreezingAllLocked();
}
```

### 2. ANR traces

这部分内容获取比较简单，直接读取/data/anr/traces.txt里面第一个进程的信息即可，能保证首个进程即是当前ANR的进程，至于为什么上面分析AMS源码中已经说明了，当前进的pid会首先被add进firstPids中被优先输出。此处的难点是如何从traces中过滤出相关的信息，如进程名，进程pid，生成时间，各线程名、tid、优先级、状态、堆栈信息等。这里就要用到强大的正则表达式来进行过滤了，此处忽略一万字…（大家可以反编译Bugly的SDK，参考里面的正则表达式）

## 什么时候去获取？

在上面AMS的源码分析中，我们可以关注到dumpStackTraces()方法中的FileObserver，系统通过该类监听文件/data/anr/traces.txt来达到顺序依次写入各个进程的traces信息。按照这个思路，当ANR发生的时候，我们也可以通过监听该文件的写入情况来判断是否发生了ANR，看起来这是一个不错的时机。需要注意的一点是，所有应用发生ANR的时候都会进行回调，因此需要做一些过滤与判断，如包名、进程号等。

在实现前，我们先来看看Bugly中是如何实现的。这里笔者反编译的是Bugly-v1.2.8版本，搜索关键字`FileObserver`，果不其然很快发现了一些相关代码，位于`com.tencent.bugly.crashreport.crash.anr`包下的`b.class`：

```java
protected synchronized void b() {
    if(this.d()) {
        z.d("start when started!", new Object[0]);
    } else {
        this.o = new FileObserver("/data/anr/", 8) {
            public void onEvent(int event, String path) {
                if(path != null) {
                    String var3 = "/data/anr/" + path;
                    if(!var3.contains("trace")) {
                        z.d("not anr file %s", new Object[]{var3});
                    } else {
                        b.this.a(var3);
                    }
                }
            }
        };
        try {
            this.o.startWatching();
            z.a("start anr monitor!", new Object[0]);
            ...
        } catch (Throwable var2) {
            this.o = null;
            z.d("start anr monitor failed!", new Object[0]);
            ...
        }
    }
}
```

上面这段代码比较简单，就是一个启动monitor的方法，监听/data/anr/这个目录，并过滤包含trace的文件名。在FileObserver创建的时候可以传入一个mask参数，8正是代表着CLOSE_WRITE这个常量，当有写入并且close的时候将会回调，跟AMS中的使用基本吻合。

继续翻看b.class的代码，当过滤出trace文件的时候，会执行b.this.a(var3)这个方法。从代码逻辑上可以看出，这是一个对trace文件有效性判断的方法，精简过后的代码如下：

```java
public final void a(String var1) {
    ....
    try {
        z.c("read trace first dump for create time!", new Object[0]);
        long var2 = -1L;
        com.tencent.bugly.crashreport.crash.anr.c.a var4 = com.tencent.bugly.crashreport.crash.anr.c.a(var1, false);
        if(var4 != null) {
            var2 = var4.c;
        }
        if(var2 == -1L) {
            z.d("trace dump fail could not get time!", new Object[0]);
            var2 = (new Date()).getTime();
        }
        if(Math.abs(var2 - this.f) < 10000L) {
            z.d("should not process ANR too Fre in %d", new Object[]{Integer.valueOf(10000)});
        } else {
            ...
            if(var5 != null && var5.size() > 0) {
                ProcessErrorStateInfo var6 = this.a(this.g, 10000L);
                if(var6 == null) {
                    z.c("proc state is unvisiable!", new Object[0]);
                } else if(var6.pid != Process.myPid()) {
                    z.c("not mind proc!", new Object[]{var6.processName});
                } else {
                    z.a("found visiable anr , start to process!", new Object[0]);
                    this.a(this.g, var1, var6, var2, var5);
                }
            } else {
                z.d("can\'t get all thread skip this anr", new Object[0]);
            }
        }
    } catch (Throwable var13) {
        ...
        z.e("handle anr error %s", new Object[]{var13.getClass().toString()});
    }
    ...
}
```

上面这段代码的意思也比较好理解，先解析出时间，对一些重复的回调或太频繁的ANR进行过滤（为什么会重复回调，因为上面阅读AMS源码的时候也说明了，firstPids中各个进程的信息会依次写入trace文件中）。然后对进程异常状态和进程号进行判断，过滤掉无效或其他应用的回调，最后对有效的trace进行处理。

这个时候ProcessErrorStateInfo这个类引起了我的注意，我们继续翻代码看他到底获取的是什么信息，进入this.a(this.g, 10000L)这个方法：

```java
protected ProcessErrorStateInfo a(Context var1, long var2) {
    var2 = var2 < 0L?0L:var2;
    z.c("to find!", new Object[0]);
    ActivityManager var4 = (ActivityManager)var1.getSystemService("activity");
    long var5 = var2 / 500L;
    int var7 = 0;
    do {
        z.c("waiting!", new Object[0]);
        List var8 = var4.getProcessesInErrorState();
        if(var8 != null) {
            Iterator var9 = var8.iterator();

            while(var9.hasNext()) {
                ProcessErrorStateInfo var10 = (ProcessErrorStateInfo)var9.next();
                if(var10.condition == 2) {
                    z.c("found!", new Object[0]);
                    return var10;
                }
            }
        }

        ag.a(500L);
    } while((long)(var7++) < var5);
    z.c("end!", new Object[0]);
    return null;
}
```

可以把这段代码copy到自己的项目中跑一下，首先通过ActivityManager.getProcessesInErrorState()来获取系统中有所有异常进程的信息，通过condition来过滤出目标进程，而2正是代表着NOT_RESPONDING这个常量，即ANR异常。而ProcessErrorStateInfo中的shortMsg和longMsg变量正是我们之前在logcat中看到的Cause reason！

可以看到，其实Bugly对于ANR的触发时机监听也正是使用FileObserver来实现的。而且之前一直在思考logcat中的Cause reason是从哪里获取的现在也有了答案，反编译有些时候还真是个好法宝，嘿嘿嘿~

# 开关机发生了什么



# Binder

Binder使用 `Client－Server` 通信方式。Binder框架定义了四个角色： Server , Client , ServiceManager 以及 Binder驱动 。

其 中 Server , Client , ServiceManager 运行于用户空间，驱动运行于内核空间。Binder驱动程序 提供设备文件 /dev/binder 与用户空间交互， Client 、 Server 和 Service Manager 通 过 open 和 ioctl 文件操作函数与Binder驱动程序进行通信。

## Binder架构

Binder通信机制采用C/S架构

![binder](https://upload-images.jianshu.io/upload_images/2968643-f4e4b7c033c65d4f.png?imageMogr2/auto-orient/strip|imageView2/2/w/798/format/webp)

- Binder框架中主要涉及到4个角色**Client**、**Server**、**Service Manager**及**Binder驱动**，其中**Client**、**Server**、**Service Manager**运行在**用户空间**，**Binder驱动**运行在内核空间
- **Client**代表客户端进程，**Server**代表客户端进程提供各种服务，如音视频等
- **Service Manager**用来管理各种系统服务
- **Binder驱动**提供进程间通信的能力
- 用户空间的**Client**、**Server**、**ServiceManager**通过**open**、**mmap**和**ioctl**等标准文件操作(详见Unix环境编程)来访问**/dev/binder**，进而实现进程间通信

## Binder原理简述 

- Server创建了Binder实体，为其取一个字符形式，可读易记的名字。 
- 将这个Binder连同名字以数据包的形式通过Binder驱动发送给 ServiceManager ，通 知 ServiceManager 注册一个名字为XX的Binder，它位于Server中。 
- 驱动为这个穿过进程边界的Binder创建位于内核中的实体结点以及ServiceManager对实 体的引用，将名字以及新建的引用打包给ServiceManager。 
- ServiceManager 收数据包后，从中取出名字和引用填入一张查找表中。但是一个Server 若向ServiceManager注册自己Binder就必须通过这个引用和 ServiceManager 的Binder通 信。 
- Server向 ServiceManager 注册了Binder实体及其名字后，Client就可以通过名字获得该 Binder的引用了。Clent也利用保留的引用向 ServiceManager 请求访问某个Binder：我申 请名字叫XX的Binder的引用。 
- ServiceManager 收到这个连接请求，从请求数据包里获得Binder的名字，在查找表里找 到该名字对应的条目，从条目中取出Binder引用，将该引用作为回复发送给发起请求的 Client。 

当然，不是所有的Binder都需要注册给 ServiceManager 广而告之的。Server端可以通过已经建立的Binder连接将创建的Binder实体传给Client，当然这条已经建立的Binder连接必须是通过实名Binder实现。由于这个Binder没有向ServiceManager注册名字，所以是 匿名**Binder**。Client将会收到这个匿名Binder的引用，通过这个引用向位于Server中的实体发送请求。匿名Binder为通信双方建立一条私密通道，只要Server没有把匿名Binder发给别的进程，别的进程就无法通过穷举或猜测等任何方式获得该Binder的引用，向该Binder发送请求。 



# 常用组件

## 一、ListView

### 1. 什么是ListView：

ListView就是一个能数据集合以动态滚动的方式显示在用户界面上的View。

### 2. ListView适配器模式：

![listview-adapter](https://images2018.cnblogs.com/blog/324374/201805/324374-20180504140524563-1623152268.png)

有了Adapter可以将数据源与view进行分离

### 3. ListView的RecycleBin机制：

​		对于列表可能会有成千上万条数据，那ListView是如何可以做到不oom呢？这就需要了解它的recycleBin机制了，下面从源码来分析一下：

​		在自定义Adapter时，我们常常会重写Adapter的getView方法，该方法的签名如下所示：

```java
public abstract View getView (int position, View convertView, ViewGroup parent) 
```

​		此处会传入一个convertView变量，它的值有可能是null，也有可能不是null，如果不为null，我们就可以复用该convertView，对convertView里面的一些控件赋值后可以将convertView作为getView的返回值返回，这么做的目的是减少LayoutInflater.inflate()的调用次数，从而提升了性能（LayoutInflater.inflate()比较消耗性能）。

​		首先，我们知道，Adapter是数据源，AdapterView是展示数据源的UI控件，Adapter是给AdapterView使用的，通过调用AdapterView的setAdapter方法就可以让一个AdapterView绑定Adapter对象，从而AdapterView会将Adapter中的数据展示出来。
AdapterView的子类有AbsListView和AbsSpinner等，其中AbsListView的子类又有ListView、GridView等，所以ListView继承自AdapterView。

​		如果Adapter中有10000条数据，将这个Adapter对象赋给ListView，如果ListView创建10000个子View，那么App肯定崩溃了，因为Android没有能力同时绘制这么多的子View。而且，即便能同时绘制这10000个子View也没什么意义，因为手机的屏幕大小是有限的，有可能ListView的高度只能最多显示10个子View。基于此，Android在设计ListView这个类的时候，引入了RecycleBin机制—–对子View进行回收利用，RecycleBin直译过来就是回收站的意思。

#### RecycleBin基本原理

下面先简要说一下RecycleBin中的工作原理，后面会结合源码详细说明。

在某一时刻，我们看到ListView中有许多View呈现在UI上，这些View对我们来说是可见的，这些可见的View可以称作OnScreen的View，即在屏幕中能看到的View，也可以叫做ActiveView，因为它们是在UI上可操作的。

当触摸ListView并向上滑动时，ListView上部的一些OnScreen的View位置上移，并移除了ListView的屏幕范围，此时这些OnScreen的View就变得不可见了，不可见的View叫做OffScreen的View，即这些View已经不在屏幕可见范围内了，也可以叫做ScrapView，Scrap表示废弃的意思，ScrapView的意思是这些OffScreen的View不再处于可以交互的Active状态了。ListView会把那些ScrapView（即OffScreen的View）删除，这样就不用绘制这些本来就不可见的View了，同时，ListView会把这些删除的ScrapView放入到RecycleBin中存起来，就像把暂时无用的资源放到回收站一样。

当ListView的底部需要显示新的View的时候，会从RecycleBin中取出一个ScrapView，将其作为convertView参数传递给Adapter的getView方法，从而达到View复用的目的，这样就不必在Adapter的getView方法中执行LayoutInflater.inflate()方法了。

RecycleBin中有两个重要的View数组，分别是mActiveViews和mScrapViews。这两个数组中所存储的View都是用来复用的，只不过mActiveViews中存储的是OnScreen的View，这些View很有可能被直接复用；而mScrapViews中存储的是OffScreen的View，这些View主要是用来间接复用的。

#### 源码解析

AdapterView是继承自ViewGroup的，ViewGroup中有addView方法可以向ViewGroup中添加子View，但是AdapterView重写了addView方法，如下所示：

```java
@Override
public void addView(View child) {
	throw new UnsupportedOperationException("addView(View) is not supported in AdapterView");
}

@Override
public void addView(View child, int index) {
	 throw new UnsupportedOperationException("addView(View, int) is not supported in AdapterView");
}
```

在AdapterView的addView方法中会抛出异常，也就是说AdapterView禁用了addView方法。

在具体讲解之前，我们还是先花一点时间简要说一下View的每一帧的显示流程，当然，ListView也肯定遵循此流程。一个View要想在界面上呈现出来，需要经过三个阶段：measure->layout->draw。

View是一帧一帧绘制的，每一帧绘制都经历了measure->layout->draw这三个阶段，绘制完一帧之后，如果UI需要更新，比如用户滚动了ListView，那么又会绘制下一帧，再次经历measure->layout->draw方法。

上面说了，AdapterView把addView方法给禁用了，那么ListView怎么向其中添加child呢？奥秘就在layout中，在布局的时候，ListView会执行layoutChildren方法，该方法是ListView对View进行添加以及回收的关键方法，RecycleBin的很多方法都在layoutChildren方法中被调用。在layoutChildren方法中实现对子View的增删，经过layoutChildren方法之后，ListView中所有的子View都是在屏幕中可见的，也就是说layoutChildren方法为接下来的帧绘制把子View准备完善了，这就保证了在后面的draw方法的执行过程中能够正确绘制ListView。

ListView的layoutChildren方法代码比较多，我们只研究和View增删相关的关键代码，主要分以下三个阶段：

- ListView的children->RecycleBin
- ListView清空children
- RecycleBin->ListView的children

**在layout这个方法刚刚开始执行的时候，ListView中的children其实还是上一帧中需要绘制的子View的集合，在layout这个方法执行完成的时候，ListView中的children就变成了当前帧马上要进行绘制的子View的集合。**

下面对以上这三个阶段分别说明。

##### 1. ListView的children->RecycleBin

该阶段的关键代码如下所示：

```java
//mFirstPosition是ListView的成员变量，存储着第一个显示的child所对应的adapter的position
final int firstPosition = mFirstPosition;
final RecycleBin recycleBin = mRecycler;
if (dataChanged) {
	//如果数据发生了变化，那么就把ListView的所有子View都放入到RecycleBin的mScrapViews数组中
	for (int i = 0; i < childCount; i++) {
	//addScrapView方法会传入一个View，以及这个View所对应的position
		recycleBin.addScrapView(getChildAt(i), firstPosition+i);
	}
} else {
	//如果数据没发生变化，那么把ListView的所有子View都放入到RecycleBin的mActiveViews数组中
	recycleBin.fillActiveViews(childCount, firstPosition);
}
```

再次强调一下，在上面的代码刚开始的时候，ListView的中的children还是上一帧需要绘制的子View。

1. 如果Adapter调用了notifyDataSetChanged方法，那么AdapterView就会知道Adapter的数据源发生了变化，此时dataChanged变量就为true，这种情况下，ListView会认为children中的View都是不合格的了，这时候会用getChildAt方法遍历children中所有的child，并把这些child通过RecycleBin的addScrapView方法将其放入RecycleBin的mScrapViews数组中。

2. 如果adapter的数据没有发生变化，那么会调用RecycleBin的fillActiveViews方法将所有的children都放入到RecycleBin的mActiveViews数组中。

经过上面的操作之后，ListView所有的子View都放入到了RecycleBin中，这就实现了ListView的children->RecycleBin的迁移过程，放到RecycleBin的目的是为了分类缓存ListView中的children，以便在后续过程中对这些View进行复用。



##### 2. ListView清空children

然后调用ViewGroup的detachAllViewsFromParent方法，该方法将所有的子View从ListView中分离，也就是清空了children，该方法源码如下所示：

```java
protected void detachAllViewsFromParent() {
    final int count = mChildrenCount;
    if (count <= 0) {
        return;
    }
		final View[] children = mChildren;
		mChildrenCount = 0;

		for (int i = count - 1; i >= 0; i--) {
    	children[i].mParent = null;
    	children[i] = null;
    }
}
```
##### 3. RecycleBin->ListView的children

然后ListView会根据mLayoutMode进行判断，源码如下所示：

```java
switch (mLayoutMode) {
        case LAYOUT_SET_SELECTION:
            if (newSel != null) {
                sel = fillFromSelection(newSel.getTop(), childrenTop, childrenBottom);
            } else {
                sel = fillFromMiddle(childrenTop, childrenBottom);
            }
            break;
        case LAYOUT_SYNC:
            sel = fillSpecific(mSyncPosition, mSpecificTop);
            break;
        case LAYOUT_FORCE_BOTTOM:
            sel = fillUp(mItemCount - 1, childrenBottom);
            adjustViewsUpOrDown();
            break;
        case LAYOUT_FORCE_TOP:
            mFirstPosition = 0;
            sel = fillFromTop(childrenTop);
            adjustViewsUpOrDown();
            break;
        case LAYOUT_SPECIFIC:
            sel = fillSpecific(reconcileSelectedPosition(), mSpecificTop);
            break;
        case LAYOUT_MOVE_SELECTION:
            sel = moveSelection(oldSel, newSel, delta, childrenTop, childrenBottom);
            break;
        default:
            if (childCount == 0) {
                if (!mStackFromBottom) {
                    final int position = lookForSelectablePosition(0, true);
                    setSelectedPositionInt(position);
                    sel = fillFromTop(childrenTop);
                } else {
                    final int position = lookForSelectablePosition(mItemCount - 1, false);
                    setSelectedPositionInt(position);
                    sel = fillUp(mItemCount - 1, childrenBottom);
                }
            } else {
                if (mSelectedPosition >= 0 && mSelectedPosition < mItemCount) {
                    sel = fillSpecific(mSelectedPosition,
                            oldSel == null ? childrenTop : oldSel.getTop());
                } else if (mFirstPosition < mItemCount) {
                    sel = fillSpecific(mFirstPosition,
                            oldFirst == null ? childrenTop : oldFirst.getTop());
                } else {
                    sel = fillSpecific(0, childrenTop);
                }
            }
            break;
        }
```

在该switch代码段中，会根据不同情况增删子View，这些方法的代码逻辑大部分最终调用了fillDown、fillUp等方法。
fillDown用子View从指定的position自上而下填充ListView，fillUp则是自下而上填充，我们以fillDown方法为例详细说明。
fillDown方法的源码如下所示：

```java
private View fillDown(int pos, int nextTop) {
    View selectedView = null;
//end表示ListView的高度
int end = (mBottom - mTop);
if ((mGroupFlags & CLIP_TO_PADDING_MASK) == CLIP_TO_PADDING_MASK) {
    end -= mListPadding.bottom;
}

//nextTop < end确保了我们只要将新增的子View能够覆盖ListView的界面就可以了
//pos < mItemCount确保了我们新增的子View在Adapter中都有对应的数据源item
while (nextTop < end && pos < mItemCount) {
    // is this the selected item?
    boolean selected = pos == mSelectedPosition;
    View child = makeAndAddView(pos, nextTop, true, mListPadding.left, selected);
    //将最新child的bottom值作为下一个child的top值，存储在nextTop中
    nextTop = child.getBottom() + mDividerHeight;
    if (selected) {
        selectedView = child;
    }
    //position自增
    pos++;
}

setVisibleRangeHint(mFirstPosition, mFirstPosition + getChildCount() - 1);
return selectedView;
}
```
1. fillDown接收两个参数，pos表示列表中第一个要绘制的item的position，其对应着Adapter中的索引，nextTop表示第一个要绘制的item在ListView中实际的位置， 即该item所对应的子View的顶部到ListView的顶部的像素数。

2. 首先将mBottom - mTop的值作为end，end表示ListView的高度。

3. 然后在while循环中添加子View，我们先不看while循环的具体条件，先看一下循环体。在循环体中，将pos和nextTop传递给makeAndAddView方法，该方法返回一个View作为child，该方法会创建View，并把该View作为child添加到ListView的children数组中。

4. 然后执行nextTop = child.getBottom() + mDividerHeight，child的bottom值表示的是该child的底部到ListView顶部的距离，将该child的bottom作为下一个child的top，也就是说nextTop一直保存着下一个child的top值。

5. 最后调用pos++实现position指针下移。现在我们回过头来看一下while循环的条件while (nextTop < end && pos < mItemCount)。

6. nextTop < end确保了我们只要将新增的子View能够覆盖ListView的界面就可以了，比如ListView的高度最多显示10个子View，我们没必要向ListView中加入11个子View。

7. pos < mItemCount确保了我们新增的子View在Adapter中都有对应的数据源item，比如ListView的高度最多显示10个子View，但是我们Adapter中一共才有5条数据，这种情况下只能向ListView中加入5个子View，从而不能填充满ListView的全部高度。

经过了上面的while循环之后，ListView对子View的增删就完成了，即children中存放的就是要在后面绘图过程中即将渲染的子View的集合。

上面while循环的方法体中调用了makeAndAddView方法，通过该方法会获得一个子View，并把该子View添加到ListView的children中。该方法的方法签名如下所示：

```java
private View makeAndAddView(int position, int y, boolean flow, int childrenLeft,
            boolean selected)
```

其源码如下所示：

```java
private View makeAndAddView(int position, int y, boolean flow, int childrenLeft,
            boolean selected) {
        View child;


        if (!mDataChanged) {
            // 如果数据源没发生变化，那么尝试用该position从RecycleBin的mActiveViews中获取可复用的View
            child = mRecycler.getActiveView(position);
            if (child != null) {
                // 如果child 不为空，说明我们找到了一个已经存在的child，这样mActiveViews中存储的View就被直接复用了
                // 调用setupChild，对child进行定位
                setupChild(child, position, y, flow, childrenLeft, selected, true);

                return child;
            }
        }

        // 如果没能够从mActivieViews中直接复用View，那么就要调用obtainView方法获取View，该方法尝试间接复用RecycleBin中的mScrapViews中的View，如果不能间接复用，则创建新的View
        child = obtainView(position, mIsScrap);

        // 调用setupChild方法，进行定位和量算
        setupChild(child, position, y, flow, childrenLeft, selected, mIsScrap[0]);

        return child;
    }
```

我们重点说一下前两个参数position和y，position表示的是数据源item在Adapter中的索引，y表示要生成的View的top值或bottom值。如果第三个参数flow是true，那么y表示top值，否则表示bottom值。

- 如果数据源没发生变化，那么尝试用该position从RecycleBin的mActiveViews中获取可复用的View。RecycleBin的getActiveView方法接收一个position参数，可以在RecycleBin的mActiveViews数组中查找有没有对应position的View，如果能找到就可以直接复用该View作为child了。举一个例子，假设在某一时刻ListView中显示了10个子View，position依次为从0到9。然后我们手指向上滑动，且向上滑动了一个子View的高度，ListView需要绘制下一帧。这时候ListView在layoutChildren方法中把这10个子View都放入到了RecycleBin的mActiveViews数组中了，然后清空了children数组，然后调用fillDown方法，向ListView中依次添加position1到10的子View，在添加position为1的子View的时候，由于在上一帧中position为1的子View已经被放到mActiveViews数组中了，这次直接可以将其从mActiveViews数组中取出来，这样就是直接复用子View，所以说RecycleBin的mActiveViews数组主要是用于直接复用的。在直接复用了子View后，我们需要调用setupChild方法，该方法会将child添加到ListView的children数组中，并对child进行定位。

- 如果没能够从mActivieViews中直接复用View，那么就要调用obtainView方法获取View，该方法尝试间接复用RecycleBin中的mScrapViews中的View，如果不能间接复用，则创建新的View。在通过obtainView获取了View之后，调用setupChild方法，该方法会将child添加到ListView的children数组中，并对child进行定位和量算。


下面我们再来看一下obtainView方法，该方法的方法签名如下所示：

```java
View obtainView(int position, boolean[] isScrap)
```

该方法接收position参数，其关键的源码有以下两行：

```java
final View scrapView = mRecycler.getScrapView(position);
final View child = mAdapter.getView(position, scrapView, this);
```

通过调用RecycleBin的getScrapView方法，从mScrapViews数组中获取一个View，该View是用来间接复用的，该View可能为null，也可能不为null，将其作为我们熟悉的convertView传递给Adapter的getView方法，这样我们就可以在AdapterView的getView方法中通过判断convertView是否为空进行间接复用了。

#### recycleBin机制是什么？

adapter为每一个数据制作view，然后交给listview来显示。adapter的出现就是保证数据和view 的分离。这也是一种mvc的设计模式。他只会通过adapter来处理数据源。同时adapter的接口又是统一的，所以这会让listview不用去担心数据适配方面的问题。

- 有人会问，listview如果数据有成千上万的数据，会不会造成内存泄露，这里是不会，因为这牵扯到recycle机制。
- 问：recycle机制是什么东西？

在源码中，listview继承的是AbsListView，而recycelBin其实就是AbListview里面的内部类。

![recycle-bin](/Users/fuerkang/Android Guide/pics/Android/recycle-bin.png)

![recycle-bin-view](https://img-blog.csdn.net/20170922145941668?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYm9ibzg5NDU1MTAw/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

也就是显示在当前屏幕可间范围的数据是存储在内存中的，其他的都是存储在recycleBin当中。加入元素6将要显示在界面中的时候，又会通过getview获取到元素0的这个位置，然后达到复用的效果。

### 4.  listview的优化问题？

**convertView复用/viewHolder**

在geiview()方法里面，他有一个参数叫做convertView，而它的作用就是缓存的。利用缓存的convertView可以做判断，如果缓存中它不存在，也就是convertView为空的时候我们才会创建它。如果已经存在就可以调用已经有的view。

```java
public View getView(final int position, View convertView, ViewGroup parent) {
	// TODO Auto-generated method stub
	final ViewHolder viewHolder;
	//convertView为空的时候我们才会创建。
	if(convertView==null){
		viewHolder=new ViewHolder();
		convertView = inflater.inflate(R.layout.two_activity_untreted_item, null);
		viewHolder.untreted_name_tv=(TextView) convertView.findViewById(
		convertView.setTag(viewHolder);
	}else{
		//如果已经存在就可以调用已经有的view。
		viewHolder=(ViewHolder)convertView.getTag();
	}
}
```

这种方在初次显示的时候，每显示一个item，就会就会调用一次getView（）方法，并且每次调用getview（）方法时convertView 都为空。当它移除屏幕的时候convertView就不在为空，他就是移除屏幕的那个item值。所以convertView是listview性能优化最重要的一点。

viewHolder：
viewHolder的作用，可以避免多次的在getView进行findviewById()，我们知道所有的view都是二叉树的结构，每次遍历都很耗时，利用viewHolder减少findviewById()的次数，就提高了遍历的时间。

## 二、RecyclerView

### 1. RecyclerView是什么

> RecycleView是Android5.0后谷歌推出的一个用于在有限的窗口中展示大量数据集的控件，位于support-v7包中。它可以实现与ListView和GridView一样的效果，提供了一种插拔式的体验，高度的解耦，异常的灵活，只需设置其提供的不同的LayoutManager，ItemAnimator和ItemDecoration，就能实现不同的效果。

### 2. RecyclerView的优点

1. 支持局部刷新。
2. 可以自定义item增删时的动画。
3. 能够实现item拖拽和侧滑删除等功能。
4. 默认已实现View的复用，而且回收机制更加完善。

### 3. RecyclerView复用机制

**`RecyclerView`**有回收复用机制，那么回收复用机制是如何作用的？

细分下来，是两个概念: **回收** 和 **复用** 有如下几个问题。

> **回收的是什么？复用的又是什么？**
> **回收到哪里去了？复用又是从哪里拿？**
> **什么时候回收？什么时候复用？**

先明确一个概念，`RecyclerView`是支持滑动，那么一定可以确定一点------回收和复用一定是基于滑动事件的，不然一个静止的`view`，谈不上回收复用.
既然如此，那么我们探索的起点，应该是 **`RecyclerView`的`onTouchEvent`的`move`事件**

> **回收**：*当一个`itemView`从可见到不可见时，`RecyclerView`利用回收机制，将它存放到了内存中，以便其他`item`出现时，不用每次都去`new`一个新的`itemView`,而是只去* *`onBindViewHolder`绑定数据就行了.*

**大概流程如下:**

![img](https://pic4.zhimg.com/80/v2-8048787853b1985e44330cb6e9ca6f87_1440w.jpg)

> **复用**:滑动过程中出现了新的itemView，不用每次都去new，而是优先从缓存中去拿，缓存不能满足需求，再去 执行onCreateViewHolder创建新的itemView并封装到viewHolder中

**大概流程如下:**

![img](https://pic4.zhimg.com/80/v2-312cc7d176c40fdf99c6afc90649c3ff_1440w.jpg)

#### 如果追踪一遍上面的源码，那么就可以回答之前的问题

> **回收的是什么？复用的又是什么？**
> **回收到哪里去了？复用又是从哪里拿？**

***答：回收和复用的都是`ViewHolder`对象，在`RecyclerView`的内部类`Recycler`中，可以看到四重缓存中的关键数据结构都和`ArrayList<ViewHolder>`有关,`ViewHolder`是`itemView`的封装。***
***说明无论回收还是复用，都是以`ViewHolder`为单位去存取。***

> *什么时候回收？什么时候复用？*

***答：我们追踪程序，是以*** ***`RecyclerView`的*** **`*onTouchEvnet*`** ***`move`事件为起点。结合追踪到的源码，可以发现，回收发生在*** ***`itemView`消失的时候，复用则发生在*** ***`itemView`由不可见到可见的时候***

#### 其他重要结论

**1.`RecyclerView`本身只是一个容器(`RecyclerView extends ViewGroup`), 它的`onLayout`方法重写，决定了`itemView`的排布方式，追踪进去，`onLayout`** **==>`dispatchLayout()`==>** **`dispatchLayoutStep1()`** **`dispatchLayoutStep2()`** **`dispatchLayoutStep3();`看来`layout`过程分为三步，而进入这3个方法，都能找到** **`mLayout.XXX`方法，这是因为** **`RecyclerView`本身只是一个`ViewGroup`，它的布局方式，全权委托给了`LayoutManager`这个内部类的实现，而这个实现的`关键方法`则是：`onLayoutChildren`,重写这个方法将会决定`RecyclerView`的`itemView`如何布局**

**2.看过了源码，在去理解之前写的一些`RecyclerView`的`Adapter`,认识深刻了很多，为什么它有这么几个方法** **`onCreateViewHolder`,`onBindViewHolder`, 为什么`Adapter`的类定义时要这样** **`Adapter<VH extends ViewHolder>`. 因为`Adapter`是`RecyclerView`的数据和`itemView`的连接层，`itemView`都是要封装到`ViewHolder`中的，绑定数据就要和`ViewHolder`发生关系**

**3.`RecyclerView`这个东西，如果看成是一个知识体系，那么它有这么几个关键因素：**
**（1）容器 ，`RecyclerView`本身**
**（2） 布局管理器，`RecyclerView.LayoutManager`**
**（3）回收复用机制,** **`RecyclerView.Recycler`**> **4. 适配器,`RecyclerView.Adapter`**
*当然，它的内部类当然不止这么几个，各有各的作用，今天探索复用机制，就涉及到了这么几个。*

### 4.RecyclerView中每层缓存有什么作用？

#### mChangedScrap

该层缓存目的是为了当调用notifyItemChanged(pos),notifyItemRangeChanged(pos,count)后该位置信息发生改变的缓存,一般用于change动画，注意mChangedScrap并不是说存储改变的位置并直接复用，而是在预布局时存储改变的holder，重新创建新holder并绑定数据来充当改变位置的数据刷新,然后根据新老holder执行change动画。动画执行完毕后新的holder会被缓存到mRecyclerPool中。那如何复用notifyItemChanged(pos)改变的holder呢？答案在 `mAttachedScrap` vs `mChangedScrap`中

#### mAttachedScrap

该层缓存目的是在调用notfyXxx时未改变的item，以及影响RecyclerView重新绘制的情况。

mChangedScrap和mAttachedScrap可以看做是一个层级，都是屏幕上可见itemView,只不过区分了状态(改变和未改变)。

#### mAttachedScrap vs mChangedScrap

> Recycler 类中，我们可以看到两个单独的 scrap 容器: mAttachedScrap 和 mChangedScrap。为什么需要两个呢？
>  ViewHolder 只有在满足下面情况才会被添加到 mChangedScrap：当它关联的 item 发生了变化（notifyItemChanged 或者 notifyItemRangeChanged 被调用），并且 ItemAnimator 调用 ViewHolder#canReuseUpdatedViewHolder 方法时，返回了 false。否则，ViewHolder 会被添加到mAttachedScrap 中。
>  canReuseUpdatedViewHolder 返回 “false” 表示我们要执行用一个 view 替换另一个 view 的动画，例如淡入淡出动画。 “true”表示动画在 view 内部发生。
>  mAttachedScrap 在 整个布局过程中都能使用，但是mChangedScrap 只能在预布局阶段使用。
>  这是有道理的：在布局后，新的 ViewHolder 应该替换掉“改变了的”视图，因此 AttachedScrap 在布局后是没有用的。 更改动画执行完成后，mChangedScrap 将按预期方式转存到 mRecyclerPool 中
>  可以在 3 种情况下重用更新的 ViewHolder：
>
> setSupportsChangeAnimations(false)。
>  notifyDataSetChanged 而不是 notifyItemChanged 或 notifyItemRangeChanged
>  notifyItemChanged(index，anyObject)。
>
> 最后一种情况显示了一种很好的方法，当只想更改一些内部元素时，可以避免创建/绑定新的 ViewHolder。

#### mViewCacheExtension

用户自定义缓存，感觉没什么用。

#### mCachedViews

作用在滑动，当滑进屏幕或滑出屏幕，为了避免多次bind，是一个大小为2的List

#### mRecyclerPool

作用在滑动,当超过mCachedViews缓存的大小时会将mCachedViews最老的数据移除放入到mRecyclerPool中
 根据itemType拿 holder集合，该集合默认大小为5，每次从mRecyclerPool取出的holder都要重置视图信息，也就是需要从新bind。当mRecyclerPool 找不到缓存的holder时会调用adapter的onCreateViewHolder和onBindViewHolder

#### 预测动画

> 为什么要调用notifyXxx后要执行两次布局呢？一次预布局，一次实际布局？
>  因为RecyclerView 要执行预测动画。比如有A,B,C三个itemView，其中A和B被加载到屏幕上，这时候删除B后，按照最终效果我们会看到C移动到B的位置；因为我们只知道 C 最终的位置，但是不知道 C 的起始位置在哪里(即C还未被加载)。
>  第一次 预先布局
>  将之前原状态 下的 item 都布局出来。并且根据 Adapter 的 notify 信息，我们知道哪些 item 即将变化了，所以可以加载出另外的 View。在上述例子中，因为知道 B 已经被删除了，所以可以把屏幕之外的 C 也加载出来。
>  第二次，实际布局，也就是变化完成之后的布局。
>  这样只要比较前后布局的变化，就能得出应该执行什么动画了，就称为预测动画。

#### 刷新回收复用机制

前面我们知道了调用notifyXxx后会RecyclerView会进行两次布局，一次预布局，一次实际布局，然后执行动画操作。具体执行方法如下：

- dispatchLayoutStep1 预布局
- dispatchLayoutStep2 实际布局
- dispatchLayoutStep3 触发动画

1. dispatchLayoutStep1
    在预布局时就会查找改变holder，并保存在mChangedScrap中；其他未改变的保存到mAttachedScrap中；在预布局中获取holder时有以下代码片段，所以mChangedScrap保存的holder信息只有预布局时才会被复用，另外预布局后会将旧的holder信息保存，用于在dispatchLayoutStep3中执行change动画

```java
//tryGetViewHolderForPositionByDeadline
if (mState.isPreLayout()) {
    holder = getChangedScrapViewForPosition(position);
    fromScrapOrHiddenOrCache = holder != null;
}
```

其他未改变的位置holder从mAttachedScrap中获取

1. dispatchLayoutStep2

   实际布局，此步骤会创建一个新的holder并执行绑定数据，充当改变位置的holder。因为执行这一步骤时mState.isPreLayout就为false。然后holder为空，就会重新创建holder,并绑定数据。其他位置holder从mAttachedScrap中获取

2. dispatchLayoutStep3
    获取新老holder,执行change动画，动画完后新的holder会被保存到mRecyclerPool中。而notifyDataSetChanged会导致RecyclerView上所有可见itemView全部remove,然后缓存在mRecyclerPool中，而此时mRecyclerPool中默认情况下每种itemType最大缓存5个，所以当缓存满时，就不会被缓存。导致接下来获取缓存holder时前5个直接获取，但是需要bind,超过5个，会从新adapter的onCreateViewHolder和onBindViewHolder。所以这也就解释了为什么notifyItemChanged(pos),notifyItemRangeChanged(pos,count) 会比notifyDataSetChanged高效

#### 滑动回收复用机制

将滑出屏幕的缓存在mCachedViews中，默认大小为2，如果mCachedViews满，则删除mCachedViews最先被缓存的holder,放入到mRecyclerPool中。为什么要先放入到mCachedViews而不是直接放入mRecyclerPool，为什么要这样做？
 因为刚滑出屏幕的itemView可能会被滑动进来，所以加了一层mCachedViews缓存，而从mCachedViews中获取的holder是不需要重新bind数据的。mRecyclerPool取出的holder会被重置信息，重新bind数据的。

#### 总结

mChangedScrap，mAttachedScrap  针对的是屏幕可见itemView信息发生变化时的回收与复用mCachedViews，mRecyclerPool 针对的是滑动回收与复用,另外可以通过setItemViewCacheSize 设置mCachedViews缓存大小，可以通过 recycledViewPool.setMaxRecycledViews() 修改mRecyclerPool缓存大小

## 三、ListView和RecyclerView区别

### ListView

- ListView的Adapter继承的是BaseAdapter；
- ListView的ViewHolder不是强制要写的， 只是不写的话导致的后果就是如果数据一多，可能会导致OOM或者界面卡顿；
- ListView的分割线直接在布局中设置  divider
- ListView的点击事件直接是setOnItemClickListener

### RecyclerView

- RecyclerView的Adapter继承的是RecyclerView.Adapter
- RecyclerView的ViewHolder是必须要写的，是强制的，如果不写的话，就不能重写RecyclerView.Adapter中的3个方法 getItemCount()、onCreateViewHolder()、onBindViewHolder()分别表示   总共显示多少条目、创建ViewHolder、绑定数据；
- RecyclerView在setAdapter之前一定要设置显示的样式，否则数据不能显示
   new  LinearLayoutManager(this);    ->   表示ListView
   new  GridLayoutManager(this , 3);  ->   表示GridView，3表示1列显示的个数
   new  StraggeredGridLayoutManager()；
- RecyclerView不支持直接在布局中添加分割线
- RecyclerView不支持点击事件，只能用回调接口来设置点击事件， 在adapter中写

```java
// 利用接口 -> 给RecyclerView设置点击事件
    private ItemClickListener mItemClickListener ;
    public interface ItemClickListener{
        public void onItemClick(int position) ;
    }
    public void setOnItemClickListener(ItemClickListener itemClickListener){
        this.mItemClickListener = itemClickListener ;

    }
```

- 在绑定数据的onBindViewHolder中给所有控件设置完点击事件后判断mItemClickListener不为空的话，设置点击事件，利用回调接口来设置点击事件

```java
		@Override
    public void onBindViewHolder(CategoryListAdapter.ViewHolder holder, final int position) {
        // 在这里取出 Activity中请求接口的list集合数据，然后给 item 中 每个子控件去设置数据
        ChannelListResult.DataBean.
                CategoriesBean.CategoryListBean item = mData.get(position) ;
        Glide.with(mContext).load(item.getIcon_url()).into(holder.channel_icon) ;
        // 名字
        holder.channel_text.setText(item.getName());
        // 内容
        holder.channel_topic.setText(item.getIntro());
        // 显示数据  因为最下边数据是：左边灰色，右边粉红色，所以这里使用html
        String str = item.getSubscribe_count() + " 订阅 | " +
                "总帖数 <font color='#FF678D'>" + item.getTotal_updates() + "</font>";
        holder.channel_update_info.setText(Html.fromHtml(str));
        // 点击事件一般都写在绑定数据这里，当然写到上边的创建布局时候也是可以的
        if (mItemClickListener != null){
            holder.itemView.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    // 这里利用回调来给RecyclerView设置点击事件
                    mItemClickListener.onItemClick(position);
                }
            });
        }
    }
```



## 四、Fragment

Fragment 是Google于Android3.0推出的, 是用于解决Android设备碎片化的方案, 说起Fragment, 大部分人第一时间想到的应该是和UI相关, 但今天我要说的, 是Fragment除去绘制界面之外的用途。

#### Fragment用途

- 绘制界面
- 检测Activity生命周期
- 存储变量(相当于Activity的扩展变量)

#### 检测Activity生命周期

最简单的一个例子，就是我们所熟知Glide，其源码中就用到了Fragment来检测Activity的声明周期, 如下是关键代码:

![fragment](https://img-blog.csdnimg.cn/20190605152013450.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzI3MDcwMTE3,size_16,color_FFFFFF,t_70#pic_center)

那么这么做有什么好处呢?

- 可以达到监听Activity生命周期的目的
- 无需重写Activity生命周期方法
- 在任意地方都可以使用, 只需要一个 Activity 对象
- 请求权限时无需重写 onRequestPermissionsResult() 方法
- startActivityForResult()时无需在Activity中重写onActivityResult()方法

##### 1. 监听Activity生命周期(实现前三点)

准确来讲, 是监听Activity除onCreate()之外的其他常用生命周期。我们知道, 当我们创建一个Fragment, 有时会重写下面几个方法:

- onActivityCreated(Bundle savedInstanceState)

- onResume()

- onPause()

- onStart()

- onStop()

- onDestroy()

- onSaveInstanceState(Bundle outState)

  我们首先要明确一点, 这些方法并非是Fragment的声明周期方法, 而是Activity的声明周期方法, 大家可以自行写Demo测试或者查看源码。今天所说的Fragment的用途全部都是建立在此基础之上的。**要想利用Fragment检测Activity声明周期, 其实只需要创建一个Fragment添加至Activity中, 就可以监听Activity的声明周期。**

```java
public DemoView(@NonNull Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
	super(context, attrs, defStyleAttr);
	Activity activity = ActivityHelper.getActivity(getContext());
	activity.getFragmentManager().beginTransaction().add(new Fragment(){
		@Override
		public void onDestroy() {
			super.onDestroy();
		}
	}, "TEST").commitAllowingStateLoss();
}
```

那么每次需要监听Activity声明周期都要创建一个Fragment吗?显然是否定的, 我们只需要创建一个特殊的Fragment, 在其中定义一个集合供外加添加或移除监听, 仅需要一个Fragment就可以达到目的。

```java
public class ActivityLifecycleFragment extends android.support.v4.app.Fragment{
	private static final int CAPACITY = 5;
	private List<ActivityLifecycle> mCallbacks = new ArrayList<>(CAPACITY);

	public ActivityLifecycleFragment addCallback(ActivityLifecycle callbacks) {
		mCallbacks.add(callbacks);
		return this;
	}

	public ActivityLifecycleFragment removeCallback(ActivityLifecycle callbacks){
		mCallbacks.remove(callbacks);
		return this;
	}

	//...然后在 onResume() onPause() 等方法中调用 mCallbacks 一一触发监听
	@Override
	public void onResume() {
		super.onResume();
		if(mCallbacks != null){
			for (ActivityLifecycle callback : mCallbacks) {
				if(callback == null)
					continue;
				callback.onActivityResumed(getActivity());
			}
		}
	}
	
	interface ActivityLifecycle{

		void onActivityCreated(Activity activity, Bundle savedInstanceState);

		void onActivityStarted(Activity activity);

		void onActivityResumed(Activity activity);

		void onActivityPaused(Activity activity);

		void onActivityStopped(Activity activity);

		void onActivitySaveInstanceState(Activity activity, Bundle outState);

		void onActivityDestroyed(Activity activity);
	}
}
```

对外提供方法注册生命周期:

```java
public static class ActivityHelper{
	public static void registeActivityLifecycle(FragmentActivity activity, ActivityLifecycleFragment.ActivityLifecycle lifecycle){
		if(activity == null)
			return;
		getFragment(activity).addCallback(lifecycle);
	}

	private static ActivityLifecycleFragment getFragment(FragmentActivity activity) {
		final String TAG = "LifecycleFragment";
		FragmentManager fm = activity.getSupportFragmentManager();
		android.support.v4.app.Fragment fragment = fm.findFragmentByTag(TAG);
		ActivityLifecycleFragment target = null;
		if(fragment instanceof ActivityLifecycleFragment){
			target = (ActivityLifecycleFragment) fragment;
		}

		if(target == null){
			target = new ActivityLifecycleFragment();
			fm.beginTransaction().add(target, TAG).commitAllowingStateLoss();
		}
		return target;
	}
}
```

代码很简单, 但其中有几个需要注意的点: 

- Fragment有 android.app.Fragment也有`android.support.v4.app.Fragment`, 其中V4包下的必须需要使用` FragmentActivity`而非 `android.app.Activity`, 需要对其做兼容处理, 其实无论是v4还是app包下的Fragment, 其内部逻辑都是一样的; 
- 我文章中开启Fragment事务`fm.beginTransaction().add(target, TAG).commitAllowingStateLoss();`都是用的commitAllowingStateLoss()进行提交的, 之所以不用` commit()`方法是因为` commit() `方法在Activity的`onResume()`或`onPause()`方法中调用, 有可能会抛出异常导致提交失败, 感兴趣的可以去查一下 `commitAllowingStateLoss()`方法。

##### 2. startActivityForResult与请求权限无需在Activity中重写回调方法

要想实现这一点, 我们需要关注 Fragment 中的两个生命周期方法:

- onActivityResult(int requestCode, int resultCode, Intent data)
- onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults)

以及Fragment的另外两个方法(startActivity和请求权限):

```java
ActivityLifecycleFragment fragment = getFragment(activity);
fragment.startActivityForResult(new Intent(), 111);
fragment.requestPermissions(new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE}, 111);
```

要知道一点, 如果我们使用Fragment的 startActivityForResult 方法跳转Activity, 将触发该Fragment的 onActivityResult, 如果我们使用 Fragment 的 requestPermissions 方法请求权限, 将触发该Fragment 的 onRequestPermissionsResult 函数, 只要我们将其封装一下, 将请求权限和跳转Activity全部交给Fragment代理, 就能实现无需重写Activity onActivityForReuslt() 方法。

#### 利用Fragment扩展Activity成员变量

我们写代码的时候会用到大量的单例类, 而有的场景我们需要让单例类在Activity被销毁的时候也跟着销毁, 通常我们会在 onDestory() 方法内调用XXX.destory()类似这样的静态方法手动销毁, 看似没有什么问题, 但在某些设备上, Activity 被finish()并非会立即回调 onDestory()方法, 在公司项目中, 我曾遇到一种情景:

在ActivityonCreate()方法中给单例类赋值, onDestory()时销毁单例类, 但 finish()时单例销毁的代码并没有调用, 而是在再次进入该Activity时, onCreate()执行后上个Activity被销毁, 导致单例类的数据丢失。

如果我们避免使用单例就能解决这个问题, 这也是我要说的, 以Activity为载体, 利用Fragment进行存储, 来创建一个依赖Activity的单例类。我们只需要在上面的Fragment中定义一个 Map 集合, 对外暴露方法去取值和赋值。



#### Fragment Manager

为了管理Activity中的fragments，需要使用FragmentManager。可以通过调用getFragmentManager() | getSupportFragmentManager()获取FragmentManager。

> 因为FragmentManager的API是在Android 3.0，也即API level 11开始引入的，所以对于之前的版本，需要使用support library中的FragmentActivity，并且使用getSupportFragmentManager()方法。



#### Fragment Transactions

使用Fragment时，可以通过用户交互来执行一些动作，比如增加、移除、替换等。所有这些改变构成一个集合，这个集合被叫做一个transaction。

```java
如何获取FragmentTransaction类的实例：
FragmentManager fragmentManager = getFragmentManager();
FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
```

每个transaction是一组同时执行的变化的集合。用add(), remove(), replace()方法，把所有需要的变化加进去，然后调用commit()方法，将这些变化应用。
在commit()方法之前，你可以调用addToBackStack()，把这个transaction加入back stack中去，这个back stack是由activity管理的，当用户按返回键时，就会回到上一个fragment的状态。比如下面的代码就是用一个新的fragment取代之前的fragment，并且将前次的状态存储在back stack中。

```java
// Create new fragment and transaction
Fragment newFragment = new ExampleFragment();
FragmentTransaction transaction = getFragmentManager().beginTransaction();

// Replace whatever is in the fragment_container view with this fragment,
// and add the transaction to the back stack
transaction.replace(R.id.fragment_container, newFragment);
transaction.addToBackStack(null);

// Commit the transaction
transaction.commit();
```

在这个例子中：

- newFragment将取代在R.id.fragment_container容器中的fragment，如果没有，将直接添加新的fragment。
- 通过调用addToBackStack()，commit()的一系列转换作为一个transaction被存储在back stack中，用户按Back键可以返回上一个转换前的状态。
- 当你移除一个fragment的时候，如果commit()之前没有调用addToBackStack()，那个fragment将会是destroyed；如果调用了addToBackStack()，这个fragment会是stopped，可以通过返回键来恢复。

#### commit()方法

调用commit()方法并不能立即执行transaction中包含的改变动作，commit()方法把transaction加入activity的UI线程队列中。但是，如果觉得有必要的话，可以调用executePendingTransactions()方法来立即执行commit()提供的transaction。（这样做通常是没有必要的，除非这个transaction被其他线程依赖。）

注意：你只能在activity存储它的状态（当用户要离开activity时）之前调用commit()，如果在存储状态之后调用commit()，将会抛出一个异常。这是因为当activity再次被恢复时commit之后的状态将丢失。如果丢失也没关系，那么使用commitAllowingStateLoss()方法。





# 内存泄漏

> 内存空间使用完毕之后未回收, 会导致内存泄漏。
>
> **有人会问：Java不是有垃圾自动回收机制么？**
>
> 不幸的是，在Java中仍存在很多容易导致**内存泄漏的逻辑(logical leak)**。虽然垃圾回收器会帮我们干掉大部分无用的内存空间，但是对于还保持着引用，但逻辑上已经不会再用到的对象，垃圾回收器不会回收它们。

- 忘记释放分配的内存的。（Cursor忘记关闭等）。
- 应用不再需要这个对象，未释放该对象的所有引用。
- 强引用持有的对象，垃圾回收器是无法在内存中回收这个对象。
- 持有对象生命周期过长，导致无法回收。

从定义上讲，Android（Java）平台的内存泄漏是指**没有用的对象资源任与GC-Root保持可达路径，导致系统无法进行回收。**

## 内存泄漏带来的危害

- 用户对单次的内存泄漏并没有什么感知，但当泄漏积累到内存都被消耗完，就会导致卡顿，崩溃。
- 内存泄露是内存溢出OOM的重要原因之一，会导致Crash

## Android中常见的可能发生内存泄漏的地方

### 1.在Android开发中，最容易引发的内存泄漏问题的是[Context](https://developer.android.com/reference/android/content/Context)。

比如[Activity](https://developer.android.com/reference/android/app/Activity)的`Context`，就包含大量的内存引用，一旦泄漏了`Context`，也意味泄漏它指向的所有对象。

造成Activity泄漏的常见原因：

- Static Activities

在类中定义了静态Activity变量，把当前运行的Activity实例赋值于这个静态变量。
如果这个静态变量在Activity生命周期结束后没有清空，就导致内存泄漏。
因为static变量是贯穿这个应用的生命周期的，所以被泄漏的Activity就会一直存在于应用的进程中，不会被垃圾回收器回收。

```java
static Activity activity; //这种代码要避免
```

- 单例中保存Activity

在单例模式中，如果Activity经常被用到，那么在内存中保存一个Activity实例是很实用的。但是由于单例的生命周期是应用程序的生命周期，这样会强制延长Activity的生命周期，这是相当危险而且不必要的，无论如何都不能在单例子中保存类似Activity的对象。
举例：

```java
public class Singleton {
    private static Singleton instance;
    private Context mContext;
    private Singleton(Context context){
        this.mContext = context;
    }

    public static Singleton getInstance(Context context){
        if (instance == null){
            synchronized (Singleton.class){
                if (instance == null){
                    instance = new Singleton(context);
                }
            }
        }
        return instance;
    }
}
```

在调用Singleton的getInstance()方法时传入了Activity。那么当instance没有释放时，这个Activity会一直存在。因此造成内存泄露。

解决方法:

> 可以将new Singleton(context)改为new Singleton(context.getApplicationContext())即可，这样便和传入的Activity没关系了。

- Static Views

同理，静态的View也是不建议的

- Inner Classes

内部类的优势可以提高可读性和封装性，而且可以访问外部类，不幸的是，导致内存泄漏的原因，就是内部类持有外部类实例的强引用。 例如在内部类中持有Activity对象

解决方法：

> 1.将内部类变成静态内部类;
> 2.如果有强引用Activity中的属性，则将该属性的引用方式改为弱引用;
> 3.在业务允许的情况下，当Activity执行onDestory时，结束这些耗时任务;

例如：
发生内存泄漏的代码：

```java
public class LeakAct extends Activity {  
     @Override
     protected void onCreate(Bundle savedInstanceState) {    
         super.onCreate(savedInstanceState);
         setContentView(R.layout.aty_leak);
         test();
     } 
     //这儿发生泄漏    
     public void test() {    
         new Thread(new Runnable() {      
             @Override
             public void run() {        
                 while (true) {          
                     try {
                         Thread.sleep(1000);
                     } catch (InterruptedException e) {
                         e.printStackTrace();
                     }
                 }
             }
         }).start();
     }
 }
```

解决方法：

```java
public class LeakAct extends Activity {  
     @Override
     protected void onCreate(Bundle savedInstanceState) {    
         super.onCreate(savedInstanceState);
         setContentView(R.layout.aty_leak);
         test();
     }  
     //加上static，变成静态匿名内部类
     public static void test() {    
         new Thread(new Runnable() {     
             @Override
             public void run() {        
                 while (true) {          
                     try {
                         Thread.sleep(1000);
                     } catch (InterruptedException e) {
                         e.printStackTrace();
                     }
                 }
             }
         }).start();
     }
 }
```

- Anonymous Classes

匿名类也维护了外部类的引用。当你在匿名类中执行耗时任务，如果用户退出，会导致匿名类持有的Activity实例就不会被垃圾回收器回收，直到异步任务结束。

- Handler

handler中，Runnable内部类会持有外部类的隐式引用，被传递到Handler的消息队列MessageQueue中，在Message消息没有被处理之前，Activity实例不会被销毁了，于是导致内存泄漏。
解决方法：

> 1.可以把Handler类放在单独的类文件中，或者使用静态内部类便可以避免泄露;
> 2.如果想在Handler内部去调用所在的Activity,那么可以在handler内部使用弱引用的方式去指向所在Activity.使用Static + WeakReference的方式来达到断开Handler与Activity之间存在引用关系的目的.
> 3.在界面销毁是，释放handler资源

```
@Override
 protected void doOnDestroy() {        
     super.doOnDestroy();        
     if (mHandler != null) {
         mHandler.removeCallbacksAndMessages(null);
     }
     mHandler = null;
     mRenderCallback = null;
 }
```

- 同样还有其他匿名类实例，如TimerTask、Threads等，执行耗时任务持有Activity的引用，都可能导致内存泄漏。

线程产生内存泄露的主要原因在于线程生命周期的不可控。如果我们的线程是Activity的内部类，所以MyThread中保存了Activity的一个引用，当MyThread的run函数没有结束时，MyThread是不会被销毁的，因此它所引用的老的Activity也不会被销毁，因此就出现了内存泄露的问题。

### 要解决Activity的长期持有造成的内存泄漏，可以通过以下方法：

- 传入Application 的 Context，因为 Application 的生命周期就是整个应用的生命周期，所以这将没有任何问题。
- 如果此时传入的是 Activity 的 Context，当这个 Context 所对应的 Activity 退出时，主动结束执行的任务，并释放Activity资源。
- 将线程的内部类，改为静态内部类。

因为非静态内部类会自动持有一个所属类的实例，如果所属类的实例已经结束生命周期，但内部类的方法仍在执行，就会hold其主体（引用）。也就使主体不能被释放，亦即内存泄露。静态类编译后和非内部类是一样的，有自己独立的类名。不会悄悄引用所属类的实例，所以就不容易泄露。

- 如果需要引用Acitivity，使用弱引用。
- 谨慎对context使用static关键字。

### 2.Bitmap没调用recycle()

Bitmap对象在不使用时,我们应该先调用recycle()释放内存，然后才设置为null.

### 3.集合中对象没清理造成的内存泄露

我们通常把一些对象的引用加入到了集合中，当我们不需要该对象时，并没有把它的引用从集合中清理掉，这样这个集合就会越来越大。如果这个集合是static的话，那情况就更严重了。
解决方案：

> 在Activity退出之前，将集合里的东西clear，然后置为null，再退出程序。

### 4.注册没取消造成的内存泄露

这种Android的内存泄露比纯Java的内存泄漏还要严重，因为其他一些Android程序可能引用系统的Android程序的对象（比如注册机制）。即使Android程序已经结束了，但是别的应用程序仍然还有对Android程序的某个对象的引用，泄漏的内存依然不能被垃圾回收。
解决方案：

> 1.使用ApplicationContext代替ActivityContext;
> 2.在Activity执行onDestory时，调用反注册;

### 5.资源对象没关闭造成的内存泄露

资源性对象比如（Cursor，File文件等）往往都用了一些缓冲，我们在不使用的时候，应该及时关闭它们，以便它们的缓冲及时回收内存。而不是等待GC来处理。

### 6.占用内存较多的对象(图片过大)造成内存溢出

因为Bitmap占用的内存实在是太多了，特别是分辨率大的图片，如果要显示多张那问题就更显著了。Android分配给Bitmap的大小只有8M.
解决方法：

- 1.等比例缩小图片

```
BitmapFactory.Options options = new BitmapFactory.Options(); 
options.inSampleSize = 2;//图片宽高都为原来的二分之一，即图片为原来的四分之一 
```

- 2.对图片采用软引用，及时地进行recycle()操作

```
//软引用
 SoftReference<Bitmap> bitmap = new SoftReference<Bitmap>(pBitmap); 
//回收操作
 if(bitmap != null) {  
       if(bitmap.get() != null && !bitmap.get().isRecycled()){ 
           bitmap.get().recycle(); 
           bitmap = null;  
       } 
} 
```

### 7.WebView内存泄露（影响较大）

解决方案:

> 用新的进程起含有WebView的Activity,并且在该Activity 的onDestory() 最后加上 System.exit(0); 杀死当前进程。



## 检测内存泄漏的方法

- 1.使用 **静态代码分析工具-Lint** 检查内存泄漏

Lint 是 Android Studio 自带的工具，使用姿势很简单 Analyze -> Inspect Code 然后选择想要扫面的区域即可

![img](http://upload-images.jianshu.io/upload_images/679754-45660ec202d56c2a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/640)

![img](http://upload-images.jianshu.io/upload_images/679754-983dd636a06d18f1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/640)

对可能引起泄漏的编码，Lint 都会进行温馨提示：

![img](http://upload-images.jianshu.io/upload_images/679754-6c1ffe1a6d4c0c0f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/640)

- 2.LeakCanary 工具

![img](http://upload-images.jianshu.io/upload_images/679754-ca1f77c33d38cee8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/240)

Square 公司出品的内存分析工具，官方地址如下：[https://github.com/square/lea...](https://github.com/square/leakcanary/)
LeakCanary 需要在项目代码中集成，不过代码也非常简单，如下的官方示例：

在你的 build.gradle:

```
dependencies {
 debugImplementation 'com.squareup.leakcanary:leakcanary-android:1.6.3'
 releaseImplementation 'com.squareup.leakcanary:leakcanary-android-no-op:1.6.3'
 // Optional, if you use support library fragments:
 debugImplementation 'com.squareup.leakcanary:leakcanary-support-fragment:1.6.3'
}
```

在 Application 类：

```
public class ExampleApplication extends Application {

  @Override public void onCreate() {
    super.onCreate();
    if (LeakCanary.isInAnalyzerProcess(this)) {
      // This process is dedicated to LeakCanary for heap analysis.
      // You should not init your app in this process.
      return;
    }
    LeakCanary.install(this);
    // Normal app init code...
  }
}
```

当内存泄漏发生时，LeakCanary 会弹窗提示并生成对应的堆存储信息记录

-3.Android Monitor

开Android Studio，编译代码，在模拟器或者真机上运行App，然后点击![img](http://upload-images.jianshu.io/upload_images/679754-e6486dbd162610e5?imageMogr2/auto-orient/strip%7CimageView2/2/w/440)

，在Android Monitor下点击Monitor对应的Tab，进入如下界面

![img](http://upload-images.jianshu.io/upload_images/679754-52b89e8e66946369?imageMogr2/auto-orient/strip%7CimageView2/2/w/640)

在Memory一栏中，可以观察不同时间App内存的动态使用情况，点击![img](http://upload-images.jianshu.io/upload_images/679754-760b7d3931c95ac7?imageMogr2/auto-orient/strip%7CimageView2/2/w/440)

可以手动触发GC，点击![img](http://upload-images.jianshu.io/upload_images/679754-c7ed121d9b089cb2?imageMogr2/auto-orient/strip%7CimageView2/2/w/440)

可以进入HPROF Viewer界面，查看Java的Heap，如下图

![img](http://upload-images.jianshu.io/upload_images/679754-cf86cf4711762b8c?imageMogr2/auto-orient/strip%7CimageView2/2/w/640)
Reference Tree代表指向该实例的引用，可以从这里面查看内存泄漏的原因，Shallow Size指的是该对象本身占用内存的大小，Retained Size代表该对象被释放后，垃圾回收器能回收的内存总和。



## 扩展知识

### 四种引用类型的介绍

- 强引用(StrongReference)：JVM 宁可抛出 OOM ，也不会让 GC 回收具有强引用的对象；
- 软引用(SoftReference)：只有在内存空间不足时，才会被回的对象；
- 弱引用(WeakReference)：在 GC 时，一旦发现了只具有弱引用的对象，不管当前内存空间足够与否，都会回收它的内存；
- 虚引用(PhantomReference)：任何时候都可以被GC回收，当垃圾回收器准备回收一个对象时，如果发现它还有虚引用，就会在回收对象的内存之前，把这个虚引用加入到与之关联的引用队列中。程序可以通过判断引用队列中是否存在该对象的虚引用，来了解这个对象是否将要被回收。可以用来作为GC回收Object的标志。



# 定位一次OOM

## OOM

OOM(Out Of Memory)是Android应用开发中相信每个人都遇到过的问题，而OOM在crash log中的stack trace一般没有实际意义，因为是在分配内存的时候才会抛出OOM异常，而这个时候的stack trace和OOM的原因没有任何关系。所以OOM问题的定位和分析就需要多花费一些功夫。

下面，我就结合一个例子，来讲讲怎么定位OOM问题。

## 问题

在程序员们把代码写完，基本流程测试无误，准备要发布的时候，[云测](http://www.testin.cn/)的结果却是：一大波OOM异常。没办法，只好重新打开电脑定位问题。
由于不是我一个人写的代码，所以直接看代码定位问题有点困难，这个时候就要上工具了。

## 定性问题

### 1.定位问题，先定性

这是一个内存泄漏导致的OOM，还是应用本身设计不当，导致一次需要加载的内存过多，导致的OOM？

定位问题的方法很简单，看内存是不是一直在增长，如果在使用的过程中内存一直在增长，则很有可能是内存泄漏导致的。

### 2.推荐使用的工具

Android Studio自带的Memory Monitor，很简单的一个小工具，能够把应用内存实时展现出来，简单到我认为不需要多说了。如下图：

![Memory Monitor](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000006766602.jpeg)

在摆弄了几分钟之后，我发现了几个问题：

1. app刚刚启动的时候，内存占用就很大，因为用了很多的贴图（设计不当）
2. app在进入播放界面并且推出之后，即使什么操作都不做，内存一直在缓慢增长（内存泄漏）
3. app在我退出再进的时候，内存占用几乎翻番（内存泄漏）

其中，问题2很快就能猜出来，播放结束后`MediaPlayer`没有被释放，之后验证了下，解决。

## 设计不当？优化！

这个问题就很泛了，比如，纯色的背景就不用图片来实现，不用超过需要像素值的图片，不加载显示范围之外的图片，等等。

最终找到了几张图片，只需要1280x720，给的图是1920x1080。同时简单实现了图片的LazyLoading。问题1基本凑合搞定。

## 内存泄漏？

如果在使用过程中，内存曲线一直是上涨趋势，这就很有可能存在内存泄漏了。

### 1.查看堆的信息

Android SDK的工具集中就提供这样一个工具：Device Monitor。使用方法如下：

1. 打开Android Device Monitor
2. 选择你要调试的进程
3. 点击Update Heap按钮

基本情况如下图：

![image](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000005180635.jpeg)

可以看到基本的堆情况，以及堆内对象的概览。

### 2.查看Activity泄漏

常见的内存泄漏很多都是由于Activity对象不能被释放导致的，用下面的adb命令可以快速的定位到这个问题：

```
adb shell dumpsys meminfo <package_name>
```

得到结果如下：

```
** MEMINFO in pid 9953 [com.google.android.gm] **
                 Pss     Pss  Shared Private  Shared Private    Heap    Heap    Heap
               Total   Clean   Dirty   Dirty   Clean   Clean    Size   Alloc    Free
              ------  ------  ------  ------  ------  ------  ------  ------  ------
  Native Heap      0       0       0       0       0       0    7800    7637(6)  126
  Dalvik Heap   5110(3)    0    4136    4988(3)    0       0    9168    8958(6)  210
 Dalvik Other   2850       0    2684    2772       0       0
        Stack     36       0       8      36       0       0
       Cursor    136       0       0     136       0       0
       Ashmem     12       0      28       0       0       0
    Other dev    380       0      24     376       0       4
     .so mmap   5443(5) 1996    2584    2664(5) 5788    1996(5)
    .apk mmap    235      32       0       0    1252      32
    .ttf mmap     36      12       0       0      88      12
    .dex mmap   3019(5) 2148       0       0    8936    2148(5)
   Other mmap    107       0       8       8     324      68
      Unknown   6994(4)    0     252    6992(4)    0       0
        TOTAL  24358(1) 4188    9724   17972(2)16388    4260(2)16968   16595     336

 Objects
               Views:    426         ViewRootImpl:        3(8)
         AppContexts:      6(7)        Activities:        2(7)
              Assets:      2        AssetManagers:        2
       Local Binders:     64        Proxy Binders:       34
    Death Recipients:      0
     OpenSSL Sockets:      1

 SQL
         MEMORY_USED:   1739
  PAGECACHE_OVERFLOW:   1164          MALLOC_SIZE:       62
  
```

其中的ViewRootImpl、Activities、AppContexts数量很值得关注。
关于其他的输出含义，见[developer docs](https://developer.android.com/tools/debugging/debugging-memory.html#ViewingAllocations)

### 3.取heap dump

在基本确定内存有泄漏之后，就需要定位具体是哪个对象泄漏，好定位相关代码，这个时候就可以对heap dump进行分析。

heap dump就是一个内存heap的快照，可以用来很具体的分析内存里到底有什么。

首先，我们用Device Manager需要导出一个heap dump，如图所示

![导出heap dump](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000005180633.jpeg)

然后转化成java dump，用 [Eclipse Memory Analyzer Tool](http://www.eclipse.org/mat/downloads.php) (MAT) 来分析。

用platform-tools里的hprof-conv来转化：

```
hprof-conv heap-original.hprof heap-converted.hprof
```

转化完成之后，我们就可以用MAT来打开分析。

## Eclipse Memory Analyzer Tool (MAT)

当我们用MAT打开dump时，看到的基本界面如下:

![img](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000005180631.jpeg)

这里有几个概念需要了解：

1. Shallow Heap & Retained Heap
   - Shallow Heap的大小就是对象所占的内存空间，一般一个Object持有一个引用会需要32或者64bit的空间（取决于JVM）。
   - 由于A对象持有B对象引用会导致B对象在GC中不会被销毁，所以由于被对象直接或者间接持有引用而不会被释放的对象的占用的内存总和，就是Retained Heap。
   - 简单来说，Shallow heap就是对象占用的空间，Retained Heap就是假如对象被释放，连带能够释放出来的空间。
2. Dominator Tree
   - 定义在[这里](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.mat.ui.help%2Fconcepts%2Fdominatortree.html&cp=39_2_2)。简单来说，Dominator Tree可以很好地观察Retained Heap大小。
   - 通常，在dump中查看Histogram和dominator_tree就可以看出一些端倪，例如这个例子中，histogram图中，占用内存最多的是byte[]对象，通过`右键 -> List object`菜单，可以看到

![img](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000005180625.jpeg)

基本上都是Bitmap对象，而且Bitmap有重复数据：

![img](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000005180627.jpeg)

到这一步，可以继续追查是谁导致两份相同的数据不能得到释放，通过
`右键 -> Path to CG root `功能，可以追查到最终是被哪个对象持有导致不能被释放，结果如下：

![img](/Users/fuerkang/Android Guide/docs/Android/Android.assets/1460000005180623.jpeg)

到这里，问题基本就明白了：

`DBHelper`是一个单例静态对象，这个对象会持有一个`Context`对象，在代码中被当成`Context`传入`DBHelper`的是一个`Activity`对象，所以这个`Activity`不会被释放；当这个`Activity`被销毁重建时，新的`Activity`会重新加载ContentView,而老的`Activity`所持有的整个View的树全部不会被释放，同时View持有的图片也不会被释放，导致内存不够。

至此，整个问题基本已经找到，同时告诉我们，用单例**最好不要**持有`Context`对象，如果需求需要，查看下这个设计是否合理，以及使用的时候谨慎。

## 一个常用的MAT技巧

在分析内存占用的时候，通常可以看到各种占用最多的时`Bitmap`对象，这个时候，如果能直接显示这个`Bitmap`内容，那么找起来会方便很多。下面是一个查看的方法：

[stackoverflow上回答见这里](http://stackoverflow.com/questions/12709603/mat-eclipse-memory-analyzer-how-to-view-bitmaps-from-memory-dump)

## 结尾

整个过程我基本是参照Google官方文档 [Investigating Your RAM Usage](https://developer.android.com/tools/debugging/debugging-memory.html)，可以读下这份文档。



# 常用框架解析



## [OkHttp](https://juejin.cn/post/6949467524064870408?utm_source=gold_browser_extension)

众所周知，OkHttp是一个客户端用来发送HTTP消息并对服务器的响应做出处理的应用层框架。而且现在流行的Retrofit的底层同样也是基于Okhttp的。那么OkHttp有什么优点呢？我们来看下：

- 无缝的支持GZIP减少数据流量
- 缓存响应数据减少重复的网络请求
- 请求失败自动重试主机的其他ip，自动重定向。
- 如果 HTTP/2 不可用, 使用连接池复用减少请求延迟。
- ....

#### 使用方式

```java
OkHttpClient client = new OkHttpClient();
Request request = new Request.Builder()
      .url(url)
      .build();
//同步
Response response = client.newCall(request).execute()；
//异步
Response response = client.newCall(request).enqueue()；
```

我们可以看到同步和异步是调用Call的execute和enqueue方法，我们来看下具体的实现：

```kotlin
 override fun execute(): Response {
    check(executed.compareAndSet(false, true)) { "Already Executed" }
    timeout.enter()
    callStart()
    try {
      client.dispatcher.executed(this)
      return getResponseWithInterceptorChain()
    } finally {
      client.dispatcher.finished(this)
    }
  }

  override fun enqueue(responseCallback: Callback) {
    check(executed.compareAndSet(false, true)) { "Already Executed" }
    callStart()
    client.dispatcher.enqueue(AsyncCall(responseCallback))
  }
```

可以看出，不管是同步还是异步，都会使用dispatcher，也就是任务分发器。



#### Dispatcher分发器

前面我们说到了不管同步还是异步，都会使用dispatcher，dispatcher内部会有一个线程池，也就是使用异步请求的时候我们会用到的。我们先来看下Dispatcher内部基本的成员变量：

```kotlin
 //异步请求的最大数量
 var maxRequests = 64
 //每个主机同时请求的最大数量
 var maxRequestsPerHost = 5
 //闲置任务
 var idleCallback: Runnable? = null
 //异步请求线程池
 private var executorServiceOrNull: ExecutorService? = null
 val executorService: ExecutorService
 //异步请求等待队列
 private val readyAsyncCalls = ArrayDeque<AsyncCall>()
 //异步请求执行队列
 private val runningAsyncCalls = ArrayDeque<AsyncCall>()
 //同步请求执行队列
 private val runningSyncCalls = ArrayDeque<RealCall>()
```

#### 同步请求

```kotlin
 @Synchronized internal fun executed(call: RealCall) {
    runningSyncCalls.add(call)
  }
```

因为是同步请求，所以无需做任何操作，只需要把执行的callback放入同步队列中即可。

#### 异步请求

```kotlin
internal fun enqueue(call: AsyncCall) {
    synchronized(this) {
      readyAsyncCalls.add(call)
      if (!call.call.forWebSocket) {
        val existingCall = findExistingCallWithHost(call.host)
        if (existingCall != null) call.reuseCallsPerHostFrom(existingCall)
      }
    }
    promoteAndExecute()
  }
```

可以看到执行异步请求的时候，我们先把请求放入等待队列中，然后调用promoteAndExecute。我们看下这段代码是用来干什么的？

```kotlin
private fun promoteAndExecute(): Boolean {
    this.assertThreadDoesntHoldLock()
    
    val executableCalls = mutableListOf<AsyncCall>()
    val isRunning: Boolean
    synchronized(this) {
      val i = readyAsyncCalls.iterator()
      while (i.hasNext()) {
        val asyncCall = i.next()
        
        if (runningAsyncCalls.size >= this.maxRequests) break // Max capacity.
        if (asyncCall.callsPerHost.get() >= this.maxRequestsPerHost) continue // Host max capacity.
        
        i.remove()
        asyncCall.callsPerHost.incrementAndGet()
        executableCalls.add(asyncCall)
        runningAsyncCalls.add(asyncCall)
      }
      isRunning = runningCallsCount() > 0
    }

    for (i in 0 until executableCalls.size) {
      val asyncCall = executableCalls[i]
      asyncCall.executeOn(executorService)
    }

    return isRunning
  }
```

当正在执行的请求没有超过最大请求数64个时，并且同一个host的请求没有超过5个时，将它加入到执行队列。开始执行。

当请求执行完成后，还会调用分发器当finish方法，我们看下finish方法：

```kotlin
 /** Used by [AsyncCall.run] to signal completion. */
  internal fun finished(call: AsyncCall) {
    call.callsPerHost.decrementAndGet()
    finished(runningAsyncCalls, call)
  }

  /** Used by [Call.execute] to signal completion. */
  internal fun finished(call: RealCall) {
    finished(runningSyncCalls, call)
  }

  private fun <T> finished(calls: Deque<T>, call: T) {
    val idleCallback: Runnable?
    synchronized(this) {
      if (!calls.remove(call)) throw AssertionError("Call wasn't in-flight!")
      idleCallback = this.idleCallback
    }

    val isRunning = promoteAndExecute()

    if (!isRunning && idleCallback != null) {
      idleCallback.run()
    }
  }
```

不管同步还是异步，执行完成后，都需要从队列中移除，然后判断是否有正在执行的任务，如果没有的话，就执行闲置任务。

#### 请求流程

前面梳理了分发器的同步和异步操作，但是真正的请求流程还是在RealCall中。我们来看下它的同步和异步方法：

```kotlin
 override fun execute(): Response {
    check(executed.compareAndSet(false, true)) { "Already Executed" }

    timeout.enter()
    callStart()
    try {
      client.dispatcher.executed(this)
      return getResponseWithInterceptorChain()
    } finally {
      client.dispatcher.finished(this)
    }
  }
```

可以看到同步请求直接return了`getResponseWithInterceptorChain()`方法。我们在看看异步的请求：

```kotlin
override fun enqueue(responseCallback: Callback) {
    check(executed.compareAndSet(false, true)) { "Already Executed" }

    callStart()
    client.dispatcher.enqueue(AsyncCall(responseCallback))
  }
```

可以看到，在异步请求的时候丢给了AsyncCall去处理。而AsyncCall是一个Runnable。我们直接看看它的run方法。

```kotlin
 override fun run() {
      threadName("OkHttp ${redactedUrl()}") {
        var signalledCallback = false
        timeout.enter()
        try {
          val response = getResponseWithInterceptorChain()
          signalledCallback = true
          responseCallback.onResponse(this@RealCall, response)
        } catch (e: IOException) {
          if (signalledCallback) {
            // Do not signal the callback twice!
            Platform.get().log("Callback failure for ${toLoggableString()}", Platform.INFO, e)
          } else {
            responseCallback.onFailure(this@RealCall, e)
          }
        } catch (t: Throwable) {
          cancel()
          if (!signalledCallback) {
            val canceledException = IOException("canceled due to $t")
            canceledException.addSuppressed(t)
            responseCallback.onFailure(this@RealCall, canceledException)
          }
          throw t
        } finally {
          client.dispatcher.finished(this)
        }
      }
    }
```

可以看到，这里也是`getResponseWithInterceptorChain()`去拿到它的response。而OkHttp中最核心的也就是这个方法，处理了各种拦截器的逻辑。

#### 拦截器

无论同异步请求都会调用到`getResponseWithInterceptorChain()`，这个方法主要使用责任链模式将整个请求分为几个拦截器调用，简化了各自的责任和逻辑，而且还可以扩展一些自定义的拦截器。如果不清楚责任链模式，请先查看[设计模式之责任链模式](https://silence.blog.csdn.net/article/details/85005112)。

##### 如何进行拦截

前面说到了责任链模式，那我们看下RealCall中是如何进行责任链形式的调用，其实主要方法是在RealInterceptorChain中。我们看下这个方法：

```kotlin
  @Throws(IOException::class)
  override fun proceed(request: Request): Response {
    check(index < interceptors.size)

    calls++

    if (exchange != null) {
      check(exchange.finder.sameHostAndPort(request.url)) {
        "network interceptor ${interceptors[index - 1]} must retain the same host and port"
      }
      check(calls == 1) {
        "network interceptor ${interceptors[index - 1]} must call proceed() exactly once"
      }
    }
    //注释1
    // Call the next interceptor in the chain.
    val next = copy(index = index + 1, request = request)
    val interceptor = interceptors[index]

    @Suppress("USELESS_ELVIS")
    val response = interceptor.intercept(next) ?: throw NullPointerException(
        "interceptor $interceptor returned null")

    if (exchange != null) {
      check(index + 1 >= interceptors.size || next.calls == 1) {
        "network interceptor $interceptor must call proceed() exactly once"
      }
    }

    check(response.body != null) { "interceptor $interceptor returned a response with no body" }

    return response
  }
```

可以看到注释1处，拿到下一级的拦截器，不断执行它的intercept方法，最后return response 然后一层一层向上反馈数据。

##### 拦截器分析

现在我们来看下拦截器具体的逻辑，直接查看`getResponseWithInterceptorChain()`这个方法：

```kotlin
  @Throws(IOException::class)
  internal fun getResponseWithInterceptorChain(): Response {
    // Build a full stack of interceptors.
    val interceptors = mutableListOf<Interceptor>()
    //自定义的拦截器
    interceptors += client.interceptors
    //处理重定向的后续请求和失败重试
    interceptors += RetryAndFollowUpInterceptor(client)
    //补全请求，处理网络桥接的
    interceptors += BridgeInterceptor(client.cookieJar)
    //处理缓存的
    interceptors += CacheInterceptor(client.cache)
    //处理tcp链接的
    interceptors += ConnectInterceptor
    //处理网络的
    if (!forWebSocket) {
      interceptors += client.networkInterceptors
    }
    //处理服务器通信，并封装请求数据与解析响应数据
    interceptors += CallServerInterceptor(forWebSocket)

    val chain = RealInterceptorChain(
        call = this,
        interceptors = interceptors,
        index = 0,
        exchange = null,
        request = originalRequest,
        connectTimeoutMillis = client.connectTimeoutMillis,
        readTimeoutMillis = client.readTimeoutMillis,
        writeTimeoutMillis = client.writeTimeoutMillis
    )

    var calledNoMoreExchanges = false
    try {
      val response = chain.proceed(originalRequest)
      if (isCanceled()) {
        response.closeQuietly()
        throw IOException("Canceled")
      }
      return response
    } catch (e: IOException) {
      calledNoMoreExchanges = true
      throw noMoreExchanges(e) as Throwable
    } finally {
      if (!calledNoMoreExchanges) {
        noMoreExchanges(null)
      }
    }
  }
```

###### RetryAndFollowUpInterceptor

这个拦截器主要处理重试以及重定向的，一般情况下，第一次请求不会涉及到，我们先来看下重试的方法。

```kotlin
    try {
          response = realChain.proceed(request)
          newExchangeFinder = true
        } catch (e: RouteException) {
          // 尝试通过路由链接失败，请求不会发送
          if (!recover(e.lastConnectException, call, request, requestSendStarted = false)) {
            throw e.firstConnectException.withSuppressed(recoveredFailures)
          } else {
            recoveredFailures += e.firstConnectException
          }
          newExchangeFinder = false
          continue
        } catch (e: IOException) {
          // 与服务器通信的时候发生了异常，请求可能已经发送了
          if (!recover(e, call, request, requestSendStarted = e !is ConnectionShutdownException)) {
            throw e.withSuppressed(recoveredFailures)
          } else {
            recoveredFailures += e
          }
          newExchangeFinder = false
          continue
        }
```

可以看到两个异常都是根据recover方法判断是否能够进行重试，如果返回true，则表示允许重试。那么我们来看下recover方法：

```kotlin
private fun recover( e: IOException, call: RealCall, userRequest: Request,
    requestSendStarted: Boolean
  ): Boolean {
    // 本身设置了不允许重试
    if (!client.retryOnConnectionFailure) return false

    // 如果没法再次发送请求
    if (requestSendStarted && requestIsOneShot(e, userRequest)) return false

    // 如果不是重试的异常
    if (!isRecoverable(e, requestSendStarted)) return false

    // 没有其他路径进行链接
    if (!call.retryAfterFailure()) return false

    // For failure recovery, use the same route selector with a new connection.
    return true
  }
```

如果请求结束没有出现异常，不代表当前的响应就是最终交互的，因为我们还需要判断是否需要重定向，而重定向的方法是followUpRequest。我们来看一下：

```kotlin
 @Throws(IOException::class)
  private fun followUpRequest(userResponse: Response, exchange: Exchange?): Request? {
    val route = exchange?.connection?.route()
    val responseCode = userResponse.code

    val method = userResponse.request.method
    when (responseCode) {
    //407：使用了代理服务器，让代理服务器授权
      HTTP_PROXY_AUTH -> {
        val selectedProxy = route!!.proxy
        if (selectedProxy.type() != Proxy.Type.HTTP) {
          throw ProtocolException("Received HTTP_PROXY_AUTH (407) code while not using proxy")
        }
        return client.proxyAuthenticator.authenticate(route, userResponse)
      }
    //401：未经授权，进行授权
      HTTP_UNAUTHORIZED -> return client.authenticator.authenticate(route, userResponse)
    //300，301，302，303，307，308： 需要重定向，进行重定向操作。
      HTTP_PERM_REDIRECT, HTTP_TEMP_REDIRECT, HTTP_MULT_CHOICE, HTTP_MOVED_PERM, HTTP_MOVED_TEMP, HTTP_SEE_OTHER -> {
        return buildRedirectRequest(userResponse, method)
      }
    // 408 ：请求超时
      HTTP_CLIENT_TIMEOUT -> {
      //如果客户端不允许，直接返回null
        if (!client.retryOnConnectionFailure) {
          return null
        }
        //如果尝试了，还是失败，就不管了，返回null
        val requestBody = userResponse.request.body
        if (requestBody != null && requestBody.isOneShot()) {
          return null
        }
        val priorResponse = userResponse.priorResponse
        if (priorResponse != null && priorResponse.code == HTTP_CLIENT_TIMEOUT) {
          return null
        }
        //如果服务器告诉我们重试时间，我们也不管了，返回null
        if (retryAfter(userResponse, 0) > 0) {
          return null
        }

        return userResponse.request
      }
    //503：服务不可用，但是只在服务器告诉你 Retry-After：0（意思就是立即重试） 才重请求
      HTTP_UNAVAILABLE -> {
        val priorResponse = userResponse.priorResponse
        if (priorResponse != null && priorResponse.code == HTTP_UNAVAILABLE) {
          return null
        }

        if (retryAfter(userResponse, Integer.MAX_VALUE) == 0) {
          return userResponse.request
        }

        return null
      }
    //421：即使域名不同，Okhttp还是可以合并Http2链接，当返回421时，可以用其他链接进行重试。
      HTTP_MISDIRECTED_REQUEST -> {
        val requestBody = userResponse.request.body
        if (requestBody != null && requestBody.isOneShot()) {
          return null
        }

        if (exchange == null || !exchange.isCoalescedConnection) {
          return null
        }

        exchange.connection.noCoalescedConnections()
        return userResponse.request
      }

      else -> return null
    }
  }
```

讲了这么多，其实就是如果此方法返回空，那就表示不需要再重定向了，直接返回响应；但是如果返回非空，那就要重新请求返回的Request。

###### BridgeInterceptor

桥接拦截器，其实就是http的请求头，每个网络请求都会有相关请求头才会最终到达服务器。这里不过多介绍。当前拦截器用到的请求头说明如下：

| 请求头                           | 说明                 |
| -------------------------------- | -------------------- |
| Content-Type                     | 请求体类型           |
| Content-Length/Transfer-Encoding | 请求体解析方式       |
| Host                             | 请求的主机站点       |
| Connection: Keep-Alive           | 保持长连接           |
| Accept-Encoding: gzip            | 接受响应支持gzip压缩 |
| Cookie                           | cookie身份辨别       |
| User-Agent                       | 请求的用户信息       |

###### CacheInterceptor

缓存拦截器，主要是做缓存相关的处理，如果本地存在缓存，并且发送时命中了缓存逻辑，就可以直接使用缓存的response。那么我们看下它的intercept方法：

```kotlin
@Throws(IOException::class)
  override fun intercept(chain: Interceptor.Chain): Response {
    val call = chain.call()
    val cacheCandidate = cache?.get(chain.request())

    val now = System.currentTimeMillis()

    val strategy = CacheStrategy.Factory(now, chain.request(), cacheCandidate).compute()
    val networkRequest = strategy.networkRequest
    val cacheResponse = strategy.cacheResponse

    cache?.trackResponse(strategy)
    val listener = (call as? RealCall)?.eventListener ?: EventListener.NONE
    //如果缓存的request不为空，缓存的response为空，则就不适用。直接关闭
    if (cacheCandidate != null && cacheResponse == null) {
      cacheCandidate.body?.closeQuietly()
    }

    //如果网络request为空，缓存response为空，则算是禁用了网络，直接返回504，超时
    if (networkRequest == null && cacheResponse == null) {
      return Response.Builder()
          .request(chain.request())
          .protocol(Protocol.HTTP_1_1)
          .code(HTTP_GATEWAY_TIMEOUT)
          .message("Unsatisfiable Request (only-if-cached)")
          .body(EMPTY_RESPONSE)
          .sentRequestAtMillis(-1L)
          .receivedResponseAtMillis(System.currentTimeMillis())
          .build().also {
            listener.satisfactionFailure(call, it)
          }
    }

    // 如果网络request为空，缓存response不为空，直接使用缓存
    if (networkRequest == null) {
      return cacheResponse!!.newBuilder()
          .cacheResponse(stripBody(cacheResponse))
          .build().also {
            listener.cacheHit(call, it)
          }
    }
    //如果网络request不为空，缓存也不为空，通知命中缓存，如果缓存为空，并且Cache不为空，通知缓存丢失。
    if (cacheResponse != null) {
      listener.cacheConditionalHit(call, cacheResponse)
    } else if (cache != null) {
      listener.cacheMiss(call)
    }

    var networkResponse: Response? = null
    try {
      networkResponse = chain.proceed(networkRequest)
    } finally {　　　　  
      if (networkResponse == null && cacheCandidate != null) {
        cacheCandidate.body?.closeQuietly()
      }
    }

    // 如果网络请求的response拿到的code是304，则证明未修改，更新至缓存中
    if (cacheResponse != null) {
      if (networkResponse?.code == HTTP_NOT_MODIFIED) {
        val response = cacheResponse.newBuilder()
            .headers(combine(cacheResponse.headers, networkResponse.headers))
            .sentRequestAtMillis(networkResponse.sentRequestAtMillis)
            .receivedResponseAtMillis(networkResponse.receivedResponseAtMillis)
            .cacheResponse(stripBody(cacheResponse))
            .networkResponse(stripBody(networkResponse))
            .build()

        networkResponse.body!!.close()
        cache!!.trackConditionalCacheHit()
        cache.update(cacheResponse, response)
        return response.also {
          listener.cacheHit(call, it)
        }
      } else {
        cacheResponse.body?.closeQuietly()
      }
    }

    val response = networkResponse!!.newBuilder()
        .cacheResponse(stripBody(cacheResponse))
        .networkResponse(stripBody(networkResponse))
        .build()

    if (cache != null) {
    //判断是否具有主体 并且 是否可以缓存供后续使用
      if (response.promisesBody() && CacheStrategy.isCacheable(response, networkRequest)) {
        //加入缓存
        val cacheRequest = cache.put(response)
        return cacheWritingResponse(cacheRequest, response).also {
          if (cacheResponse != null) {
            listener.cacheMiss(call)
          }
        }
      }
    //如果请求方法无效 就从缓存中remove掉
      if (HttpMethod.invalidatesCache(networkRequest.method)) {
        try {
          cache.remove(networkRequest)
        } catch (_: IOException) {
          // The cache cannot be written.
        }
      }
    }

    return response
  }
```

缓存拦截器的操作相对来说比较简单，只是稍微有点绕。真正是否可以缓存还是请求服务端都是通过CacheStrategy去判断的。也就是缓存拦截器中的这行代码：

```kotlin
val strategy = CacheStrategy.Factory(now, chain.request(), cacheCandidate).compute()
```

我们直接进去看看：

```kotlin
private fun computeCandidate(): CacheStrategy {
      // 不存在缓存，直接返回
      if (cacheResponse == null) {
        return CacheStrategy(request, null)
      }

      // 如果缺少必要的握手，直接返回
      if (request.isHttps && cacheResponse.handshake == null) {
        return CacheStrategy(request, null)
      }

      // 根据响应头判断是否需要返回
      if (!isCacheable(cacheResponse, request)) {
        return CacheStrategy(request, null)
      }

      val requestCaching = request.cacheControl
      //如果没有缓存，或者用户没有指定缓存，就直接返回
      if (requestCaching.noCache || hasConditions(request)) {
        return CacheStrategy(request, null)
      }

      val responseCaching = cacheResponse.cacheControl

      //获得缓存的响应从创建到现在的时间
      val ageMillis = cacheResponseAge()
      //获取这个响应有效缓存的时长
      var freshMillis = computeFreshnessLifetime()
      //如果请求中指定了 max-age 表示指定了能拿的缓存有效时长，就需要综合响应有效缓存时长与请求能拿缓存的时长，获得最小的能够使用响应缓存的时长
      if (requestCaching.maxAgeSeconds != -1) {
        freshMillis = minOf(freshMillis, SECONDS.toMillis(requestCaching.maxAgeSeconds.toLong()))
      }

      var minFreshMillis: Long = 0
      //请求认为的缓存有效时间
      if (requestCaching.minFreshSeconds != -1) {
        minFreshMillis = SECONDS.toMillis(requestCaching.minFreshSeconds.toLong())
      }

    //Cache-Control:must-revalidate 可缓存但必须再向源服务器进行确认
    //Cache-Control:max-stale 缓存过期后还能使用指定的时长，如果未指定多少秒，则表示无论过期多长时间都可以；如果指定了，则只要是指定时间内就能使用缓存
	// 前者会忽略后者，所以判断了不必须向服务器确认，再获得请求头中的max-stale
      var maxStaleMillis: Long = 0
      if (!responseCaching.mustRevalidate && requestCaching.maxStaleSeconds != -1) {
        maxStaleMillis = SECONDS.toMillis(requestCaching.maxStaleSeconds.toLong())
      }
      //不需要与服务器验证有效性 && 响应存在的时间+请求认为的缓存有效时间 < 缓存有效时长+过期后还可以使用的时间
      //可以使用缓存
      if (!responseCaching.noCache && ageMillis + minFreshMillis < freshMillis + maxStaleMillis) {
        val builder = cacheResponse.newBuilder()
        if (ageMillis + minFreshMillis >= freshMillis) {
          builder.addHeader("Warning", "110 HttpURLConnection \"Response is stale\"")
        }
        val oneDayMillis = 24 * 60 * 60 * 1000L
        if (ageMillis > oneDayMillis && isFreshnessLifetimeHeuristic()) {
          builder.addHeader("Warning", "113 HttpURLConnection \"Heuristic expiration\"")
        }
        return CacheStrategy(null, builder.build())
      }
      
      val conditionName: String
      val conditionValue: String?
      when {
        etag != null -> {
          conditionName = "If-None-Match"
          conditionValue = etag
        }

        lastModified != null -> {
          conditionName = "If-Modified-Since"
          conditionValue = lastModifiedString
        }

        servedDate != null -> {
          conditionName = "If-Modified-Since"
          conditionValue = servedDateString
        }

        else -> return CacheStrategy(request, null)
      }

      val conditionalRequestHeaders = request.headers.newBuilder()
      conditionalRequestHeaders.addLenient(conditionName, conditionValue!!)

      val conditionalRequest = request.newBuilder()
          .headers(conditionalRequestHeaders.build())
          .build()
      return CacheStrategy(conditionalRequest, cacheResponse)
    }
```

###### ConnectInterceptor

此拦截器负责建⽴连接。包含了⽹络请求所需要的TCP连接(HTTP)，或者TCP之前的TLS连接(HTTPS)，并且会创建出对应的HttpCodec对象(⽤于编码解码HTTP请求)。我们来看下代码：

```kotlin
    val realChain = chain as RealInterceptorChain
    val exchange = realChain.call.initExchange(chain)
    val connectedChain = realChain.copy(exchange = exchange)
    return connectedChain.proceed(realChain.request)
```

嗯？怎么就四行代码，我们继续往下看RealCall的initExchange方法：

```kotlin
    internal fun initExchange(chain: RealInterceptorChain): Exchange {
    synchronized(this) {
      check(expectMoreExchanges) { "released" }
      check(!responseBodyOpen)
      check(!requestBodyOpen)
    }

    val exchangeFinder = this.exchangeFinder!!
    val codec = exchangeFinder.find(client, chain)
    val result = Exchange(this, eventListener, exchangeFinder, codec)
    this.interceptorScopedExchange = result
    this.exchange = result
    synchronized(this) {
      this.requestBodyOpen = true
      this.responseBodyOpen = true
    }

    if (canceled) throw IOException("Canceled")
    return result
  }
复制代码
```

这个方法主要是用来查找新的或者合并后的链接以进行即将到来的请求和响应。我们来看一下查找逻辑：

```kotlin
fun find(client: OkHttpClient,chain: RealInterceptorChain): ExchangeCodec {
    try {
      val resultConnection = findHealthyConnection(
          connectTimeout = chain.connectTimeoutMillis,
          readTimeout = chain.readTimeoutMillis,
          writeTimeout = chain.writeTimeoutMillis,
          pingIntervalMillis = client.pingIntervalMillis,
          connectionRetryEnabled = client.retryOnConnectionFailure,
          doExtensiveHealthChecks = chain.request.method != "GET"
      )
      return resultConnection.newCodec(client, chain)
    } catch (e: RouteException) {
      trackFailure(e.lastConnectException)
      throw e
    } catch (e: IOException) {
      trackFailure(e)
      throw RouteException(e)
    }
  }
```

其内部调用了findHealthyConnection，也就是查找一个可用的链接，我们接着往下看：

```kotlin
@Throws(IOException::class)
  private fun findHealthyConnection(connectTimeout: Int, readTimeout: Int, writeTimeout: Int, pingIntervalMillis: Int, connectionRetryEnabled: Boolean, doExtensiveHealthChecks: Boolean ): RealConnection {
    while (true) {
    //查找链接
      val candidate = findConnection(
          connectTimeout = connectTimeout,
          readTimeout = readTimeout,
          writeTimeout = writeTimeout,
          pingIntervalMillis = pingIntervalMillis,
          connectionRetryEnabled = connectionRetryEnabled
      )

      // 确定找到的链接可用并返回
      if (candidate.isHealthy(doExtensiveHealthChecks)) {
        return candidate
      }

      candidate.noNewExchanges()

      if (nextRouteToTry != null) continue

      val routesLeft = routeSelection?.hasNext() ?: true
      if (routesLeft) continue

      val routesSelectionLeft = routeSelector?.hasNext() ?: true
      if (routesSelectionLeft) continue

      throw IOException("exhausted all routes")
    }
  }
```

我们看下查找链接的方法：

```kotlin
 @Throws(IOException::class)
  private fun findConnection(
    connectTimeout: Int,
    readTimeout: Int,
    writeTimeout: Int,
    pingIntervalMillis: Int,
    connectionRetryEnabled: Boolean
  ): RealConnection {
    if (call.isCanceled()) throw IOException("Canceled")

    // 尝试重用call的链接
    val callConnection = call.connection 
    if (callConnection != null) {
      var toClose: Socket? = null
      synchronized(callConnection) {
        if (callConnection.noNewExchanges || !sameHostAndPort(callConnection.route().address.url)) {
          toClose = call.releaseConnectionNoEvents()
        }
      }

      //如果不为null，就返回
      if (call.connection != null) {
        check(toClose == null)
        return callConnection
      }

      toClose?.closeQuietly()
      eventListener.connectionReleased(call, callConnection)
    }

    refusedStreamCount = 0
    connectionShutdownCount = 0
    otherFailureCount = 0

    // 尝试从连接池中找一个连接，如果找到就返回连接
    if (connectionPool.callAcquirePooledConnection(address, call, null, false)) {
      val result = call.connection!!
      eventListener.connectionAcquired(call, result)
      return result
    }

    // 如果连接池没有，找到下一步需要尝试的连接
    val routes: List<Route>?
    val route: Route
    if (nextRouteToTry != null) {
      routes = null
      route = nextRouteToTry!!
      nextRouteToTry = null
    } else if (routeSelection != null && routeSelection!!.hasNext()) {
      routes = null
      route = routeSelection!!.next()
    } else {
      var localRouteSelector = routeSelector
      if (localRouteSelector == null) {
        localRouteSelector = RouteSelector(address, call.client.routeDatabase, call, eventListener)
        this.routeSelector = localRouteSelector
      }
      val localRouteSelection = localRouteSelector.next()
      routeSelection = localRouteSelection
      routes = localRouteSelection.routes

      if (call.isCanceled()) throw IOException("Canceled")

      if (connectionPool.callAcquirePooledConnection(address, call, routes, false)) {
        val result = call.connection!!
        eventListener.connectionAcquired(call, result)
        return result
      }

      route = localRouteSelection.next()
    }

    // 进行连接
    val newConnection = RealConnection(connectionPool, route)
    call.connectionToCancel = newConnection
    try {
      newConnection.connect(
          connectTimeout,
          readTimeout,
          writeTimeout,
          pingIntervalMillis,
          connectionRetryEnabled,
          call,
          eventListener
      )
    } finally {
      call.connectionToCancel = null
    }
    call.client.routeDatabase.connected(newConnection.route())
    //确定是不是多路复用，如果是就进行连接合并。
    if (connectionPool.callAcquirePooledConnection(address, call, routes, true)) {
      val result = call.connection!!
      nextRouteToTry = route
      newConnection.socket().closeQuietly()
      eventListener.connectionAcquired(call, result)
      return result
    }

    //丢到缓存池里面去
    synchronized(newConnection) {
      connectionPool.put(newConnection)
      call.acquireConnectionNoEvents(newConnection)
    }

    eventListener.connectionAcquired(call, newConnection)
    return newConnection
  }
```

我们继续往下看看它到底是怎么建立连接的：

```kotlin
fun connect( connectTimeout: Int, readTimeout: Int, writeTimeout: Int, pingIntervalMillis: Int, connectionRetryEnabled: Boolean, call: Call, eventListener: EventListener) {
    check(protocol == null) { "already connected" }

    var routeException: RouteException? = null
    val connectionSpecs = route.address.connectionSpecs
    val connectionSpecSelector = ConnectionSpecSelector(connectionSpecs)

    if (route.address.sslSocketFactory == null) {
      if (ConnectionSpec.CLEARTEXT !in connectionSpecs) {
        throw RouteException(UnknownServiceException(
            "CLEARTEXT communication not enabled for client"))
      }
      val host = route.address.url.host
      if (!Platform.get().isCleartextTrafficPermitted(host)) {
        throw RouteException(UnknownServiceException(
            "CLEARTEXT communication to $host not permitted by network security policy"))
      }
    } else {
      if (Protocol.H2_PRIOR_KNOWLEDGE in route.address.protocols) {
        throw RouteException(UnknownServiceException(
            "H2_PRIOR_KNOWLEDGE cannot be used with HTTPS"))
      }
    }

    while (true) {
      try {
        //如果需要建立通讯隧道，就建立隧道。也就是通过http代理访问https
        if (route.requiresTunnel()) {
          connectTunnel(connectTimeout, readTimeout, writeTimeout, call, eventListener)
          if (rawSocket == null) {
            // We were unable to connect the tunnel but properly closed down our resources.
            break
          }
        } else {
          //建立socket连接。
          connectSocket(connectTimeout, readTimeout, call, eventListener)
        }
        establishProtocol(connectionSpecSelector, pingIntervalMillis, call, eventListener)
        eventListener.connectEnd(call, route.socketAddress, route.proxy, protocol)
        break
      } catch (e: IOException) {
        socket?.closeQuietly()
        rawSocket?.closeQuietly()
        socket = null
        rawSocket = null
        source = null
        sink = null
        handshake = null
        protocol = null
        http2Connection = null
        allocationLimit = 1

        eventListener.connectFailed(call, route.socketAddress, route.proxy, null, e)

        if (routeException == null) {
          routeException = RouteException(e)
        } else {
          routeException.addConnectException(e)
        }

        if (!connectionRetryEnabled || !connectionSpecSelector.connectionFailed(e)) {
          throw routeException
        }
      }
    }

    if (route.requiresTunnel() && rawSocket == null) {
      throw RouteException(ProtocolException(
          "Too many tunnel connections attempted: $MAX_TUNNEL_ATTEMPTS"))
    }

    idleAtNs = System.nanoTime()
  }
```

到这里，整个连接流程结束。

###### CallServerInterceptor

此拦截器主要负责具体的请求与响应的I/O操作，即往Socket⾥写⼊请求数据，和从Socket⾥读取响应数据。也就是发送请求到服务器然后直到数据解析生成response。话不多说，直接上代码：

```kotlin
  override fun intercept(chain: Interceptor.Chain): Response {
    val realChain = chain as RealInterceptorChain
    val exchange = realChain.exchange!!
    val request = realChain.request
    val requestBody = request.body
    val sentRequestMillis = System.currentTimeMillis()

    exchange.writeRequestHeaders(request)

    var invokeStartEvent = true
    var responseBuilder: Response.Builder? = null
    //判断请求头是不是POST
    if (HttpMethod.permitsRequestBody(request.method) && requestBody != null) {
      // 如果请求头包含"100-continue"的响应，就等待它完成响应，在执行正文，如果没有得到，返回正常的结果。
      if ("100-continue".equals(request.header("Expect"), ignoreCase = true)) {
        exchange.flushRequest()
        responseBuilder = exchange.readResponseHeaders(expectContinue = true)
        exchange.responseHeadersStart()
        invokeStartEvent = false
      }
      if (responseBuilder == null) {
        if (requestBody.isDuplex()) {
          exchange.flushRequest()
          val bufferedRequestBody = exchange.createRequestBody(request, true).buffer()
          requestBody.writeTo(bufferedRequestBody)
        } else {
          val bufferedRequestBody = exchange.createRequestBody(request, false).buffer()
          requestBody.writeTo(bufferedRequestBody)
          bufferedRequestBody.close()
        }
      } else {
        exchange.noRequestBody()
        if (!exchange.connection.isMultiplexed) {
          exchange.noNewExchangesOnConnection()
        }
      }
    } else {
      exchange.noRequestBody()
    }

    if (requestBody == null || !requestBody.isDuplex()) {
      exchange.finishRequest()
    }
    if (responseBuilder == null) {
      responseBuilder = exchange.readResponseHeaders(expectContinue = false)!!
      if (invokeStartEvent) {
        exchange.responseHeadersStart()
        invokeStartEvent = false
      }
    }
    var response = responseBuilder
        .request(request)
        .handshake(exchange.connection.handshake())
        .sentRequestAtMillis(sentRequestMillis)
        .receivedResponseAtMillis(System.currentTimeMillis())
        .build()
    var code = response.code
    //如果响应是100，这代表了是请求Expect: 100-continue成功的响应，需要再读取一份响应头
    if (code == 100) {
      responseBuilder = exchange.readResponseHeaders(expectContinue = false)!!
      if (invokeStartEvent) {
        exchange.responseHeadersStart()
      }
      response = responseBuilder
          .request(request)
          .handshake(exchange.connection.handshake())
          .sentRequestAtMillis(sentRequestMillis)
          .receivedResponseAtMillis(System.currentTimeMillis())
          .build()
      code = response.code
    }

    exchange.responseHeadersEnd(response)

    response = if (forWebSocket && code == 101) {
      response.newBuilder()
          .body(EMPTY_RESPONSE)
          .build()
    } else {
      response.newBuilder()
          .body(exchange.openResponseBody(response))
          .build()
    }
    if ("close".equals(response.request.header("Connection"), ignoreCase = true) ||
        "close".equals(response.header("Connection"), ignoreCase = true)) {
      exchange.noNewExchangesOnConnection()
    }
    if ((code == 204 || code == 205) && response.body?.contentLength() ?: -1L > 0L) {
      throw ProtocolException(
          "HTTP $code had non-zero Content-Length: ${response.body?.contentLength()}")
    }
    return response
  }
```

到此，已经完成了HTTP协议报文的封装与解析。

#### 总结

整个OkHttp功能的实现就在这五个默认的拦截器中。具体的小结如下：

- addInterceptor(Interceptor)，这是由开发者设置的，会按照开发者的要求，在所有的拦截器处理之前进行最早的拦截处理，比如一些公共参数，Header都可以在这里添加。
- RetryAndFollowUpInterceptor，这里会对连接做一些初始化工作，以及请求失败的充实工作，重定向的后续请求工作。跟他的名字一样，就是做重试工作还有一些连接跟踪工作。
- BridgeInterceptor，这里会为用户构建一个能够进行网络访问的请求，同时后续工作将网络请求回来的响应Response转化为用户可用的Response，比如添加文件类型，content-length计算添加，gzip解包。
- CacheInterceptor，这里主要是处理cache相关处理，会根据OkHttpClient的配置以及缓存策略对请求值进行缓存，而且如果本地有了可⽤的Cache，就可以在没有网络交互的情况下就返回缓存结果。
- ConnectInterceptor，这里主要就是负责建立连接了，会建立TCP连接或者TLS连接，以及负责编码解码的HttpCodec。
- networkInterceptors，这里也是开发者自己设置的，所以本质上和第一个拦截器差不多，但是由于位置不同，所以用处也不同。这个位置添加的拦截器可以看到请求和响应的数据了，所以可以做一些网络调试。
- CallServerInterceptor，这里就是进行网络数据的请求和响应了，也就是实际的网络I/O操作，通过socket读写数据。

