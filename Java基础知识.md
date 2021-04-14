# Java基础知识

## Java入门

### 一、面向对象特性

​		众所周知面向对象语言三大特性**封装**、**继承**、**多态**，和C++的区别，面向过程让计算机有步骤地做一件事，是过程化思维，使用面向过程语言开发的大型项目，软件复用和维护存在着很大问题，模块之间耦合严重。面向对象向对面向过程更适合解决规模较大的问题，可以拆解问题的复杂度，对现实事物进行抽象映射为开发对象，更接近于人类的思维。

​		例如开门这个动作，面向过程是open(Door door)，动宾结构，door作为操作对象的参数传入方法，方法内定义开门的具体步骤。面向对象的方式首先会定义一个Door类，抽象出门的属性（如尺寸、材质）和行为（如open和close），主谓结构。

​		面向过程代码松散，强调流程化解决问题。面向对象代码强调高内聚、低耦合，先抽象模型定义共性行为，在解决实际问题。

1. **与C++的共同点：C++和Java都是强类型语言，都有类的概念，并且都有private、protected、public关键字来限定属性、方法的访问权限。**

2. **与C++的区别：**

**（1）封装的区别：**C++和Java的private、protected、public表示的范围不同。C++中，private 表示只能在类自己的方法中访问;protected 表示类自己和类的子类可以访问;public 表示任何地方均可访问。Java 中，private 表示类自己的方法中访问;protected 表示类自己和类的子类;public 表示任 何地方均可以访问;不加任何限定字表示同一包下的其他类可以访问。

**（2）继承的区别：**

| ***C++\******的继承方式\*** | **父类的** **public** **成员** | **父类的** **protected** **成员** | **父类的** **private** **成员** |
| --------------------------- | ------------------------------ | --------------------------------- | ------------------------------- |
| **public** **继承**         | **public**                     | **protected**                     | **无法访问**                    |
| **protected** **继承**      | **protected**                  | **protected**                     | **无法访问**                    |
| **private** **继承**        | **private**                    | **private**                       | **无法访问**                    |

​	Java 只保留了 public 继承的这种继承方式，从替换原则的角度来说，这样实际上更符合面向 对象的思想。C++可以继承多个类，继承之后就拥有了所有子类的属性和方法。Java 只能继承自一个类，但可以实现多个接口。另外 Java 语言本身除了提供了 Java 语法外，还和 Java 标准库进行了高度的结合，所有的 Java 类，都是 Objcect 类的子类。并且不需要程序员显示的继承 Object 类，编译机默认所有类均 直接或间接的继承自 Object 类。所以说 Java 是单根继承的。

**（3）**不管是 C++和 Java，为了实现多态，都需要将对象的方法进行晚绑定，即在运行时决 定调用对象的哪一个方法，而不是在编译期间确定。C++方法的晚绑定是通过虚函数实现。 虚函数又分为纯虚函数和虚函数，定义纯虚函数的类可以不实现它，而交给子类区实现，定 义虚函数的类需要同时实现它。无论是虚函数还是纯虚函数，编译器在编译时，不会直接决 定该执行哪一个函数，而是通过虚函数表中的函数指针去调用。如此实现了对象方法调用的 晚绑定。Java 的除了 **private** 方法和 **static** 之外的所有方法均为晚绑定，所以 Java 中没有虚 函数的概念。

#### 1. 封装

​		把客观的事物封装成抽象的类，并且类可以吧自己的数据和方法只让可信的类活着对象操作，对不可信的进行信息隐藏。封装是面向对象的特征之一，是对象和类概念的主要特性。简单的说，一个类就是一个封装了数据以及操作这些数据的代码的逻辑实体。在一个对象内部，某些代码或是某些数据可以是私有的，不能被外界访问。通过这种方式，对象对内部数据提供了不同级别的保护，以防止程序中无关的部分意外的改变或错误的使用了对象的私有部分。

#### 2. 继承

​		是指可以让某个类型的对象获得另一个类型的对象的属性的方法。它支持按级分类的 概念。继承是指这样一种能力:它可以使用现有类的所有功能，并在无需重新编写原来的类 的情况下对这些功能进行扩展。 通过继承创建的新类称为“子类”或“派生类”，被继承 的类称为“基类”、“父类”或“超类”。继承的过程，就是从一般到特殊的过程。要实现 继承，可以通过“继承”(Inheritance)和“组合”(Composition)来实现。继承概念的实 现方式有二类:实现继承与接口继承。实现继承是指直接使用基类的属性和方法而无需额外 编码的能力;接口继承是指仅使用属性和方法的名称、但是子类必须提供实现的能力。

#### 3. 多态

​		是指一个类实例的相同方法在不同情形有不同表现形式。多态机制使具有不同内部结 构的对象可以共享相同的外部接口。这意味着，虽然针对不同对象的具体操作不同，但通过 一个公共的类，它们(那些操作)可以通过相同的方式予以调用。

### 二、多态实现原理

#### 1. 多态的分类

编译时多态(静态多态，重载)和运行时多态(动态多态) 

##### 编译时多态

**方法重载**：如果方法的参数在参数的数量，顺序和数据类型上不同，这允许我们有多个具有相同名称的方法。



**静态多态的例子**：方法重载是 java 支持静态多态的方式之一。这里我们有两个相同方法`add()`的定义，其中`add`方法将在编译时由参数列表确定。这就是为什么它也被称为编译时多态。

```java
class SimpleCalculator
{
    int add(int a, int b)
    {
         return a+b;
    }
    int  add(int a, int b, int c)  
    {
         return a+b+c;
    }
}
public class Demo
{
   public static void main(String args[])
   {
       SimpleCalculator obj = new SimpleCalculator();
       System.out.println(obj.add(10, 20));
       System.out.println(obj.add(10, 20, 30));
   }
}

//输出
//30
//60
```



##### 运行时多态

它也称为动态方法调度。动态多态是一个在运行时解析对重写方法的调用的过程，这就是为什么它被称为运行时多态。

**示例**

在此示例中，我们有两个类`ABC`和`XYZ`。`ABC`是父类，`XYZ`是子类。子类覆盖父类的`myMethod()`方法。在此示例中，我们将子类对象分配给父类引用，因此为了确定将调用哪个方法，将在运行时确定对象的类型。对象的类型决定了要调用哪个版本的方法（而不是引用的类型）。

```java
class ABC{
   public void myMethod(){
    System.out.println("Overridden Method");
   }
}
public class XYZ extends ABC{

   public void myMethod(){
    System.out.println("Overriding Method");
   }
   public static void main(String args[]){
    ABC obj = new XYZ();
    obj.myMethod();
   }
}

//输出
//Overriding Method
```



#### 2. 多态的实现方法

子类继承父类(extends)和类实现接口(implements) 



#### 3. Java 的方法调用方式

Java 的方法调用有两类，动态方法调用与静态方法调用。静态方法 调用是指对于类的静态方法的调用方式，是静态绑定的;而动态方法调用需要有方法调用所 作用的对象，是动态绑定的。类调用 (invokestatic) 是在编译时刻就已经确定好具体调用方 法的情况，而实例调用 (invokevirtual) 则是在调用的时候才确定具体的调用方法，这就是动 态绑定，也是多态要解决的核心问题。JVM 的方法调用指令有四个，分别是 invokestatic， invokespecial，invokesvirtual 和 invokeinterface。前两个是静态绑定，后两个是动态绑定的。 本文也可以说是对于 JVM 后两种调用实现的考察。

#### 4. 常量池(constant pool)

常量池中保存的是一个 Java 类引用的一些常量信息，包含一些 字符串常量及对于类的符号引用信息等。Java 代码编译生成的类文件中的常量池是静态常 量池，当类被载入到虚拟机内部的时候，在内存中产生类的常量池叫运行时常量池。常量池 在逻辑上可以分成多个表，每个表包含一类的常量信息，本文只探讨对于 Java 调用相关的 常量池表。

#### 5. 方法表与方法调用

方法表是动态调用的核心，也是 Java 实现动态调用的主要方式。它被 存储于方法区中的类型信息，包含有该类型所定义的所有方法及指向这些方法代码的指针， 注意这些具体的方法代码可能是被覆写的方法，也可能是继承自基类的方法

### 三、Oracle JDK 和 OpenJDK 的对比

​		对于 Java 7，没什么关键的地方。**OpenJDK 项目主要基于 Sun 捐赠的 HotSpot 源代码。**此外，**OpenJDK 被选为 Java 7 的参考实现，由 Oracle 工程师维护。**关于 JVM，JDK，JRE 和 OpenJDK 之间的区别，Oracle 博客帖子在 2012 年有一个更详细的答案：

> **问：**OpenJDK 存储库中的源代码与用于构建 Oracle JDK 的代码之间有什么区别？
>
> **答：**非常接近 - 我们的 Oracle JDK 版本构建过程基于 OpenJDK 7 构建，只添加了几个部分，例如部署代码，其中包括 Oracle 的 Java 插件和 Java WebStart 的实现，以及一些封闭的源代码派对组件，如图形光栅化器，一些开源的第三方组件，如 Rhino，以及一些零碎的东西，如附加文档或第三方字体。展望未来，我们的目的是开源 Oracle JDK 的所有部分，除了我们考虑商业功能的部分。

**总结：**

1. Oracle JDK 大概每 6 个月发一次主要版本，而 OpenJDK 版本大概每三个月发布一次。但这不是固定的，我觉得了解这个没啥用处。详情参见：https://blogs.oracle.com/java-platform-group/update-and-faq-on-the-java-se-release-cadence 。
2. OpenJDK 是一个参考模型并且是完全开源的，而 Oracle JDK 是 OpenJDK 的一个实现，并不是完全开源的；
3. Oracle JDK 比 OpenJDK 更稳定。OpenJDK 和 Oracle JDK 的代码几乎相同，但 Oracle JDK 有更多的类和一些错误修复。因此，如果您想开发企业/商业软件，我建议您选择 Oracle JDK，因为它经过了彻底的测试和稳定。某些情况下，有些人提到在使用 OpenJDK 可能会遇到了许多应用程序崩溃的问题，但是，只需切换到 Oracle JDK 就可以解决问题；
4. 在响应性和 JVM 性能方面，Oracle JDK 与 OpenJDK 相比提供了更好的性能；
5. Oracle JDK 不会为即将发布的版本提供长期支持，用户每次都必须通过更新到最新版本获得支持来获取最新版本；
6. Oracle JDK 根据二进制代码许可协议获得许可，而 OpenJDK 根据 GPL v2 许可获得许可。

### 四、import java 和 javax 有什么区别

​		刚开始的时候 JavaAPI 所必需的包是 java 开头的包，javax 当时只是扩展 API 包来使用。然而随着时间的推移，javax 逐渐地扩展成为 Java API 的组成部分。但是，将扩展从 javax 包移动到 java 包确实太麻烦了，最终会破坏一堆现有的代码。因此，最终决定 javax 包将成为标准 API 的一部分。

​		**所以，实际上 java 和 javax 没有区别。这都是一个名字。**

## Java语法

### 一、数据类型

| 基本类型 | 大小(bit) |  最小值   |      最大值      | 包容器类型 |
| :------: | :-------: | :-------: | :--------------: | :--------: |
| boolean  |     -     |     -     |        -         |  Boolean   |
|   char   |    16     | Unicode 0 | Unicode 2^16 - 1 | Character  |
|   byte   |     8     |   -128    |       +127       |    Byte    |
|  short   |    16     |   -2^15   |     +2^15-1      |   Short    |
|   int    |    32     |   -2^31   |     +2^31-1      |  Integer   |
|   long   |    64     |   -2^63   |     +2^63-1      |    Long    |
|  float   |    32     |  IEEE754  |     IEEE754      |   Float    |
|  double  |    64     |  IEEE754  |     IEEE754      |   Double   |
|   void   |     -     |     -     |        -         |    Void    |

#### 1. 字符型常量和字符串常量的区别

1. 形式上: 字符常量是单引号引起的一个字符; 字符串常量是双引号引起的 0 个或若干个字符
2. 含义上: 字符常量相当于一个整型值( ASCII 值),可以参加表达式运算; 字符串常量代表一个地址值(该字符串在内存中存放位置)
3. 占内存大小 字符常量只占 2 个字节; 字符串常量占若干个字节 (**注意： char 在 Java 中占两个字节**)。

> 字符封装类 `Character` 有一个成员常量 `Character.SIZE` 值为 16,单位是`bits`,该值除以 8(`1byte=8bits`)后就可以得到 2 个字节

#### 2. 8大基本数据类型

1. 6 种数字类型 ：byte、short、int、long、float、double
2. 1 种字符类型：char
3. 1 种布尔型：boolean。

这八种基本类型都有对应的包装类分别为：Byte、Short、Integer、Long、Float、Double、Character、Boolean

| 基本类型 | 位数 | 字节 | 默认值  |
| -------- | ---- | ---- | ------- |
| int      | 32   | 4    | 0       |
| short    | 16   | 2    | 0       |
| long     | 64   | 8    | 0L      |
| byte     | 8    | 1    | 0       |
| char     | 16   | 2    | 'u0000' |
| float    | 32   | 4    | 0f      |
| double   | 64   | 8    | 0d      |
| boolean  | 1    |      | false   |



#### 3. 装箱与拆箱

- **装箱**：将基本类型用它们对应的引用类型包装起来；
- **拆箱**：将包装类型转换为基本数据类型；



### 二、==和equals的区别

**`==`** : 它的作用是判断两个对象的地址是不是相等。即判断两个对象是不是同一个对象。(**基本数据类型==比较的是值，引用数据类型==比较的是内存地址**)

> 因为 Java 只有值传递，所以，对于 == 来说，不管是比较基本数据类型，还是引用数据类型的变量，其本质比较的都是值，只是引用类型变量存的值是对象的地址。

**`equals()`** : 它的作用也是判断两个对象是否相等，它不能用于比较基本数据类型的变量。`equals()`方法存在于`Object`类中，而`Object`类是所有类的直接或间接父类。

`Object`类`equals()`方法：

```java
public boolean equals(Object obj) {
     return (this == obj);
}
```

`equals()` 方法存在两种使用情况：

- 情况 1：类没有覆盖 `equals()`方法。则通过`equals()`比较该类的两个对象时，等价于通过“==”比较这两个对象。使用的默认是 `Object`类`equals()`方法。
- 情况 2：类覆盖了 `equals()`方法。一般，我们都覆盖 `equals()`方法来两个对象的内容相等；若它们的内容相等，则返回 true(即，认为这两个对象相等)。

**举个例子：**

```java
public class test1 {
    public static void main(String[] args) {
        String a = new String("ab"); // a 为一个引用
        String b = new String("ab"); // b为另一个引用,对象的内容一样
        String aa = "ab"; // 放在常量池中
        String bb = "ab"; // 从常量池中查找
        if (aa == bb) // true
            System.out.println("aa==bb");
        if (a == b) // false，非同一对象
            System.out.println("a==b");
        if (a.equals(b)) // true
            System.out.println("aEQb");
        if (42 == 42.0) { // true
            System.out.println("true");
        }
    }
}Copy to clipboardErrorCopied
```

**说明：**

- `String` 中的 `equals` 方法是被重写过的，因为 `Object` 的 `equals` 方法是比较的对象的内存地址，而 `String` 的 `equals` 方法比较的是对象的值。
- 当创建 `String` 类型的对象时，虚拟机会在常量池中查找有没有已经存在的值和要创建的值相同的对象，如果有就把它赋给当前引用。如果没有就在常量池中重新创建一个 `String` 对象。

`String`类`equals()`方法：

```java
public boolean equals(Object anObject) {
    if (this == anObject) {
        return true;
    }
    if (anObject instanceof String) {
        String anotherString = (String)anObject;
        int n = value.length;
        if (n == anotherString.value.length) {
            char v1[] = value;
            char v2[] = anotherString.value;
            int i = 0;
            while (n-- != 0) {
                if (v1[i] != v2[i])
                    return false;
                i++;
            }
            return true;
        }
    }
    return false;
}Copy to clipboardErrorCopied
```

### 三、hashCode()与 equals()

#### 1.hashCode()介绍

`hashCode()` 的作用是获取哈希码，也称为散列码；它实际上是返回一个 int 整数。这个哈希码的作用是确定该对象在哈希表中的索引位置。`hashCode()`定义在 JDK 的 `Object` 类中，这就意味着 Java 中的任何类都包含有 `hashCode()` 函数。另外需要注意的是： `Object` 的 hashcode 方法是本地方法，也就是用 c 语言或 c++ 实现的，该方法通常用来将对象的 内存地址 转换为整数之后返回。

```java
public native int hashCode();
```

散列表存储的是键值对(key-value)，它的特点是：能根据“键”快速的检索出对应的“值”。这其中就利用到了散列码！（可以快速找到所需要的对象）

#### 2.为什么要有hashCode

我们以“`HashSet` 如何检查重复”为例子来说明为什么要有 hashCode？

当你把对象加入 `HashSet` 时，`HashSet` 会先计算对象的 hashcode 值来判断对象加入的位置，同时也会与其他已经加入的对象的 hashcode 值作比较，如果没有相符的 hashcode，`HashSet` 会假设对象没有重复出现。但是如果发现有相同 hashcode 值的对象，这时会调用 `equals()` 方法来检查 hashcode 相等的对象是否真的相同。如果两者相同，`HashSet` 就不会让其加入操作成功。如果不同的话，就会重新散列到其他位置。（摘自《Head First Java》第二版）。这样我们就大大减少了 equals 的次数，相应就大大提高了执行速度。

#### 3.为什么重写equals时必须重写hashCode方法

如果两个对象相等，则 hashcode 一定也是相同的。两个对象相等,对两个对象分别调用 equals 方法都返回 true。但是，两个对象有相同的 hashcode 值，它们也不一定是相等的 。**因此，equals 方法被覆盖过，则 `hashCode` 方法也必须被覆盖。**

> `hashCode()`的默认行为是对堆上的对象产生独特值。如果没有重写 `hashCode()`，则该 class 的两个对象无论如何都不会相等（即使这两个对象指向相同的数据）

#### 4.为什么两个对象有相同的hashCode也不一定相等

因为 `hashCode()` 所使用的杂凑算法也许刚好会让多个对象传回相同的杂凑值。越糟糕的杂凑算法越容易碰撞，但这也与数据值域分布的特性有关（所谓碰撞也就是指的是不同的对象得到相同的 `hashCode`。

刚刚也提到了 `HashSet`,如果 `HashSet` 在对比的时候，同样的 hashcode 有多个对象，它会使用 `equals()` 来判断是否真的相同。也就是说 `hashcode` 只是用来缩小查找成本。

### 四、方法（函数）

#### 1. 重载和重写

> 重载就是同样的一个方法能够根据输入数据的不同，做出不同的处理。
>
> 重写就是当子类继承自父类的相同方法，输入数据一样，但要做出有别于父类的响应时，你就要覆盖父类方法。

**重载：**

发生在同一个类中（或者父类和子类之间），方法名必须相同，参数类型不同、个数不同、顺序不同，方法返回值和访问修饰符可以不同。

下面是《Java 核心技术》对重载这个概念的介绍：

![desktopjava核心技术-重载](/Users/fuerkang/Android Guide/pics/Java/desktopjava核心技术-重载.png)

**综上：重载就是同一个类中多个同名方法根据不同的传参来执行不同的逻辑处理。**

**重写：**

重写发生在运行期，是子类对父类的允许访问的方法的实现过程进行重新编写。

1. 返回值类型、方法名、参数列表必须相同，抛出的异常范围小于等于父类，访问修饰符范围大于等于父类。
2. 如果父类方法访问修饰符为 `private/final/static` 则子类就不能重写该方法，但是被 static 修饰的方法能够被再次声明。
3. 构造方法无法被重写

**综上：重写就是子类对父类方法的重新改造，外部样子不能改变，内部逻辑可以改变**

| 区别点     | 重载方法 | 重写方法                                                     |
| ---------- | -------- | ------------------------------------------------------------ |
| 发生范围   | 同一个类 | 子类                                                         |
| 参数列表   | 必须修改 | 一定不能修改                                                 |
| 返回类型   | 可修改   | 子类方法返回值类型应比父类方法返回值类型更小或相等           |
| 异常       | 可修改   | 子类方法声明抛出的异常类应比父类方法声明抛出的异常类更小或相等； |
| 访问修饰符 | 可修改   | 一定不能做更严格的限制（可以降低限制）                       |
| 发生阶段   | 编译期   | 运行期                                                       |

**方法的重写要遵循“两同两小一大”**（以下内容摘录自《疯狂 Java 讲义》,[issue#892](https://github.com/Snailclimb/JavaGuide/issues/892) ）：

- “两同”即方法名相同、形参列表相同；
- “两小”指的是子类方法返回值类型应比父类方法返回值类型更小或相等，子类方法声明抛出的异常类应比父类方法声明抛出的异常类更小或相等；
- “一大”指的是子类方法的访问权限应比父类方法的访问权限更大或相等。

⭐️ 关于 **重写的返回值类**型 这里需要额外多说明一下，上面的表述不太清晰准确：如果方法的返回类型是void和基本数据类型，则返回值重写时不可修改。但是如果方法的返回值是引用类型，重写时是可以返回该引用类型的子类的。

```java
public class Hero {
    public String name() {
        return "超级英雄";
    }
}
public class SuperMan extends Hero{
    @Override
    public String name() {
        return "超人";
    }
    public Hero hero() {
        return new Hero();
    }
}

public class SuperSuperMan extends SuperMan {
    public String name() {
        return "超级超级英雄";
    }

    @Override
    public SuperMan hero() {
        return new SuperMan();
    }
}
```

#### 2. 深拷贝和浅拷贝

1. **浅拷贝**：对基本数据类型进行值传递，对引用数据类型进行引用传递般的拷贝，此为浅拷贝。
2. **深拷贝**：对基本数据类型进行值传递，对引用数据类型，创建一个新的对象，并复制其内容，此为深拷贝。

![java-deep-and-shallow-copy](/Users/fuerkang/Android Guide/pics/Java/java-deep-and-shallow-copy.png)



# Java核心技术

## 一、反射机制

​		Java 反射机制是在运行状态中，对于任意一个类，都能够知道这个类的所有属性和方法；对于任意一个对象，都能够调用它的任意一个方法和属性；这种动态获取的信息以及动态调用对象的方法的功能称为 Java 语言的反射机制。

### 1. 静态编译

- **静态编译：** 在编译时确定类型，绑定对象
- **动态编译：** 运行时确定类型，绑定对象

### 2. 优缺点

- **优点：** 运行期类型的判断，动态加载类，提高代码灵活度。

- **缺点：**

  - 性能瓶颈：反射相当于一系列解释操作，通知 JVM 要做的事情，性能比直接的 java 代码要慢很多。
  - 安全问题，让我们可以动态操作改变类的属性同时也增加了类的安全隐患。

  

### 3. 应用场景

**反射是框架设计的灵魂。**

在我们平时的项目开发过程中，基本上很少会直接使用到反射机制，但这不能说明反射机制没有用，实际上有很多设计、开发都与反射机制有关，例如模块化的开发，通过反射去调用对应的字节码；动态代理设计模式也采用了反射机制，还有我们日常使用的 Spring／Hibernate 等框架也大量使用到了反射机制。

## 二、异常

### 1. 异常结构图

![Java异常类层次结构图](/Users/fuerkang/Android Guide/pics/Java/Java异常类层次结构图.png)

![Java异常类层次结构图2](/Users/fuerkang/Android Guide/pics/Java/Java异常类层次结构图2.png)

​		在 Java 中，所有的异常都有一个共同的祖先 `java.lang` 包中的 `Throwable` 类。`Throwable` 类有两个重要的子类 `Exception`（异常）和 `Error`（错误）。`Exception` 能被程序本身处理(`try-catch`)， `Error` 是无法处理的(只能尽量避免)。

`Exception` 和 `Error` 二者都是 Java 异常处理的重要子类，各自都包含大量子类。

- **`Exception`** :程序本身可以处理的异常，可以通过 `catch` 来进行捕获。`Exception` 又可以分为 受检查异常(必须处理) 和 不受检查异常(可以不处理)。
- **`Error`** ：`Error` 属于程序无法处理的错误 ，我们没办法通过 `catch` 来进行捕获 。例如，Java 虚拟机运行错误（`Virtual MachineError`）、虚拟机内存不够错误(`OutOfMemoryError`)、类定义错误（`NoClassDefFoundError`）等 。这些异常发生时，Java 虚拟机（JVM）一般会选择线程终止。

**受检查异常**

Java 代码在编译过程中，如果受检查异常没有被 `catch`/`throw` 处理的话，就没办法通过编译 。

除了`RuntimeException`及其子类以外，其他的`Exception`类及其子类都属于受检查异常 。常见的受检查异常有： IO 相关的异常、`ClassNotFoundException` 、`SQLException`...

**不受检查异常**

Java 代码在编译过程中 ，我们即使不处理不受检查异常也可以正常通过编译。

`RuntimeException` 及其子类都统称为非受检查异常，例如：`NullPointerException`、`NumberFormatException`（字符串转换为数字）、`ArrayIndexOutOfBoundsException`（数组越界）、`ClassCastException`（类型转换错误）、`ArithmeticException`（算术错误）等。



### 2. Throwable类常用方法

- **`public string getMessage()`**:返回异常发生时的简要描述
- **`public string toString()`**:返回异常发生时的详细信息
- **`public string getLocalizedMessage()`**:返回异常对象的本地化信息。使用 `Throwable` 的子类覆盖这个方法，可以生成本地化信息。如果子类没有覆盖该方法，则该方法返回的信息与 `getMessage（）`返回的结果相同
- **`public void printStackTrace()`**:在控制台上打印 `Throwable` 对象封装的异常信息

### 3. try-catch-finally

- **`try`块：** 用于捕获异常。其后可接零个或多个 `catch` 块，如果没有 `catch` 块，则必须跟一个 `finally` 块。
- **`catch`块：** 用于处理 try 捕获到的异常。
- **`finally` 块：** 无论是否捕获或处理异常，`finally` 块里的语句都会被执行。当在 `try` 块或 `catch` 块中遇到 `return` 语句时，`finally` 语句块将在方法返回之前被执行。

**在以下 3 种特殊情况下，`finally` 块不会被执行：**

1. 在 `try` 或 `finally `块中用了 `System.exit(int)`退出程序。但是，如果 `System.exit(int)` 在异常语句之后，`finally` 还是会被执行
2. 程序所在的线程死亡。
3. 关闭 CPU。

**注意：** 当 try 语句和 finally 语句中都有 return 语句时，在方法返回之前，finally 语句的内容将被执行，并且 finally 语句的返回值将会覆盖原始的返回值。如下：

```java
public class Test {
    public static int f(int value) {
        try {
            return value * value;
        } finally {
            if (value == 2) {
                return 0;
            }
        }
    }
}Copy to clipboardErrorCopied
```

如果调用 `f(2)`，返回值将是 0，因为 finally 语句的返回值覆盖了 try 语句块的返回值。



### 4. 使用 `try-with-resources` 来代替`try-catch-finally`

1. **适用范围（资源的定义）：** 任何实现 `java.lang.AutoCloseable`或者 `java.io.Closeable` 的对象
2. **关闭资源和 final 的执行顺序：** 在 `try-with-resources` 语句中，任何 catch 或 finally 块在声明的资源关闭后运行

《Effecitve Java》中明确指出：

> 面对必须要关闭的资源，我们总是应该优先使用 `try-with-resources` 而不是`try-finally`。随之产生的代码更简短，更清晰，产生的异常对我们也更有用。`try-with-resources`语句让我们更容易编写必须要关闭的资源的代码，若采用`try-finally`则几乎做不到这点。

Java 中类似于`InputStream`、`OutputStream` 、`Scanner` 、`PrintWriter`等的资源都需要我们调用`close()`方法来手动关闭，一般情况下我们都是通过`try-catch-finally`语句来实现这个需求，如下：

```java
        //读取文本文件的内容
        Scanner scanner = null;
        try {
            scanner = new Scanner(new File("D://read.txt"));
            while (scanner.hasNext()) {
                System.out.println(scanner.nextLine());
            }
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        } finally {
            if (scanner != null) {
                scanner.close();
            }
        }Copy to clipboardErrorCopied
```

使用 Java 7 之后的 `try-with-resources` 语句改造上面的代码:

```java
try (Scanner scanner = new Scanner(new File("test.txt"))) {
    while (scanner.hasNext()) {
        System.out.println(scanner.nextLine());
    }
} catch (FileNotFoundException fnfe) {
    fnfe.printStackTrace();
}Copy to clipboardErrorCopied
```

当然多个资源需要关闭的时候，使用 `try-with-resources` 实现起来也非常简单，如果你还是用`try-catch-finally`可能会带来很多问题。

通过使用分号分隔，可以在`try-with-resources`块中声明多个资源。

```java
try (BufferedInputStream bin = new BufferedInputStream(new FileInputStream(new File("test.txt")));
             BufferedOutputStream bout = new BufferedOutputStream(new FileOutputStream(new File("out.txt")))) {
            int b;
            while ((b = bin.read()) != -1) {
                bout.write(b);
            }
        }
        catch (IOException e) {
            e.printStackTrace();
        }Copy to clipboardErrorCopied
```



## 三、多线程

### 1. 进程、线程、程序的基本概念和关系

​		**线程**与**进程**相似，但线程是一个比进程更小的执行单位。一个进程在其执行的过程中可以产生多个线程。与进程不同的是同类的多个线程共享同一块内存空间和一组系统资源，所以系统在产生一个线程，或是在各个线程之间作切换工作时，负担要比进程小得多，也正因为如此，线程也被称为轻量级进程。

​		**程序**是含有指令和数据的文件，被存储在磁盘或其他的数据存储设备中，也就是说程序是静态的代码。

​		**进程**是程序的一次执行过程，是系统运行程序的基本单位，因此进程是动态的。系统运行一个程序即是一个进程从创建，运行到消亡的过程。简单来说，一个进程就是一个执行中的程序，它在计算机中一个指令接着一个指令地执行着，同时，每个进程还占有某些系统资源如 CPU 时间，内存空间，文件，输入输出设备的使用权等等。换句话说，当程序在执行时，将会被操作系统载入内存中。 线程是进程划分成的更小的运行单位。线程和进程最大的不同在于基本上各进程是独立的，而各线程则不一定，因为同一进程中的线程极有可能会相互影响。从另一角度来说，进程属于操作系统的范畴，主要是同一段时间内，可以同时执行一个以上的程序，而线程则是在同一程序内几乎同时执行一个以上的程序段。

### 2. 线程基本状态

**6种：NEW、RUNNABLE、BLOCKED、WAITING、TIME_WAITING、TERMINATED**

| 状态         | 说明                                                         |
| ------------ | ------------------------------------------------------------ |
| NEW          | 初始状态，线程呗构建，但是还没有start                        |
| RUNNABLE     | 运行状态，Java线程将操作系统中的**就绪**和**运行**合并统称**运行中** |
| BLOCKED      | 阻塞状态，表示线程阻塞于锁                                   |
| WAITING      | 等待状态，表示该线程需要等待其他线程做出一些动作（通知和中断） |
| TIME_WAITING | 超时等待，不同于上状态，可以指定时间自行返回                 |
| TERMINATED   | 终止状态，线程执行完毕                                       |

线程在生命周期中并不是固定处于某一个状态而是随着代码的执行在不同状态之间切换。Java 线程状态变迁如下图所示（图源《Java 并发编程艺术》4.1.4 节）：![Java 线程状态变迁](/Users/fuerkang/Android Guide/pics/Java/Java 线程状态变迁.png)

由上图可以看出：

线程创建之后它将处于 **NEW（新建）** 状态，调用 `start()` 方法后开始运行，线程这时候处于 **READY（可运行）** 状态。可运行状态的线程获得了 cpu 时间片（timeslice）后就处于 **RUNNING（运行）** 状态。

> 操作系统隐藏 Java 虚拟机（JVM）中的 READY 和 RUNNING 状态，它只能看到 RUNNABLE 状态（图源：[HowToDoInJava](https://howtodoinjava.com/)：[Java Thread Life Cycle and Thread States](https://howtodoinjava.com/java/multi-threading/java-thread-life-cycle-and-thread-states/)），所以 Java 系统一般将这两个状态统称为 **RUNNABLE（运行中）** 状态 。

![RUNNABLE-VS-RUNNING](/Users/fuerkang/Android Guide/pics/Java/RUNNABLE-VS-RUNNING.png)

​		当线程执行 `wait()`方法之后，线程进入 **WAITING（等待）** 状态。进入等待状态的线程需要依靠其他线程的通知才能够返回到运行状态，而 **TIME_WAITING(超时等待)** 状态相当于在等待状态的基础上增加了超时限制，比如通过 `sleep（long millis）`方法或 `wait（long millis）`方法可以将 Java 线程置于 TIMED WAITING 状态。当超时时间到达后 Java 线程将会返回到 RUNNABLE 状态。当线程调用同步方法时，在没有获取到锁的情况下，线程将会进入到 **BLOCKED（阻塞）** 状态。线程在执行 Runnable 的`run()`方法之后将会进入到 **TERMINATED（终止）** 状态。

# String、StringBuffer、StringBuilder

#### 概念：

1、用来处理字符串常用的类有3种：String、StringBuffer和StringBuilder

2、三者之间的区别：

- 都是final类，都不允许被继承；
- String类长度是不可变的，StringBuffer和StringBuilder类长度是可以改变的；
- StringBuffer类是线程安全的，StringBuilder不是线程安全的；

#### String 和 StringBuffer：

1、String类型和StringBuffer类型的主要性能区别：String是不可变的对象，因此每次在对String类进行改变的时候都会生成一个新的string对象，然后将指针指向新的string对象，所以经常要改变字符串长度的话不要使用string，因为每次生成对象都会对系统性能产生影响，特别是当内存中引用的对象多了以后，JVM的GC就会开始工作，性能就会降低；

2、使用StringBuffer类时，每次都会对StringBuffer对象本身进行操作，而不是生成新的对象并改变对象引用，所以多数情况下推荐使用StringBuffer，特别是字符串对象经常要改变的情况；

3、在某些情况下，String对象的字符串拼接其实是被Java Compiler编译成了StringBuffer对象的拼接，所以这些时候String对象的速度并不会比StringBuffer对象慢，例如：

> String s1 = “This is only a” + “ simple” + “ test”;
>
> StringBuffer Sb = new StringBuilder(“This is only a”).append(“ simple”).append(“ test”);

生成 String s1对象的速度并不比 StringBuffer慢。其实在Java Compiler里，自动做了如下转换：

> Java Compiler直接把上述第一条语句编译为：
>
> String s2 = “This is only a”;
>
> String s3 = “ simple”;
>
> String s4 = “ test”;
>
> String s1 = s2 + s3 + s4;

这时候，Java Compiler会规规矩矩的按照原来的方式去做，String的concatenation（即+）操作利用了StringBuilder（或StringBuffer）的append方法实现，此时，对于上述情况，若s2，s3，s4采用String定义，拼接时需要额外创建一个StringBuffer（或StringBuilder），之后将StringBuffer转换为String；若采用StringBuffer（或StringBuilder），则不需额外创建StringBuffer。

#### StringBuilder：

StringBuilder是5.0新增的，此类提供一个与 StringBuffer 兼容的 API，但不保证同步。该类被设计用作 StringBuffer 的一个简易替换，用在字符串缓冲区被单个线程使用的时候（这种情况很普遍）。如果可能，建议优先采用该类，因为在大多数实现中，它比 StringBuffer 要快。两者的方法基本相同

使用策略

1、基本原则：如果要操作少量的数据，用String ；单线程操作大量数据，用StringBuilder ；多线程操作大量数据，用StringBuffer。

2、不要使用String类的”+”来进行频繁的拼接，因为那样的性能极差的，应该使用StringBuffer或StringBuilder类，这在Java的优化上是一条比较重要的原则，例如：

> String result = "";
>
> for (String s : hugeArray) {
>
> ​	result = result + s;
>
> }
>
> // 使用StringBuilder
>
> StringBuilder sb = new StringBuilder();
>
> for (String s : hugeArray) {
>
> ​	sb.append(s);
>
> }
>
> String result = sb.toString();

当出现上面的情况时，显然我们要采用第二种方法，因为第一种方法，每次循环都会创建一个String result用于保存结果，除此之外二者基本相同

3、 StringBuilder一般使用在方法内部来完成类似”+”功能，因为是线程不安全的，所以用完以后可以丢弃。StringBuffer主要用在全局变量中

4、相同情况下使用 StirngBuilder 相比使用 StringBuffer 仅能获得 10%~15% 左右的性能提升，但却要冒多线程不安全的风险。而在现实的模块化编程中，负责某一模块的程序员不一定能清晰地判断该模块是否会放入多线程的环境中运行，因此：除非确定系统的瓶颈是在 StringBuffer 上，并且确定你的模块不会运行在多线程模式下，才可以采用StringBuilder；否则还是用StringBuffer