

# 异常

## 1.异常引入+异常体系

异常：<span style="color:red;">异常就是代表程序出现的问题</span>。

误区：不是让我们以后不出异常，而是程序出了一场之后，该如何处理



### 体系

![](Images/image-20260119191212950.png)

异常机制其实是帮助我们**找到**程序中的问题，异常的根类是`java.lang.Throwable`，其下有两个子类：`java.lang.Error`与`java.lang.Exception`，平常所说的异常指`java.lang.Exception`。

![异常体系.png](Images/异常体系.png)

**Throwable体系：**

* **Error**:严重错误Error，无法通过处理的错误，只能事先避免，好比绝症。
* **Exception**:表示异常，异常产生后程序员可以通过代码的方式纠正，使程序继续运行，是必须要处理的。好比感冒、阑尾炎。

**Throwable中的常用方法：**

* `public void printStackTrace()`:打印异常的详细信息。

  *包含了异常的类型,异常的原因,还包括异常出现的位置,在开发和调试阶段,都得使用printStackTrace。*

* `public String getMessage()`:获取发生异常的原因。

  *提示给用户的时候,就提示错误原因。*

* `public String toString()`:获取异常的类型和异常描述信息(不用)。

***出现异常,不要紧张,把异常的简单类名,拷贝到API中去查。***

![](Images/简单的异常查看.bmp)

#### Error

​	代表的系统级别错误（属于严重问题）。

系统一旦出现问题，sun公司会把这些错误封装成Error对象。

Error是给sun公司自己用的，不是给我们程序员用的。

因此我们开发人员不用管它

![](Images/image-20260119205253343.png)

#### Exception

Exception及其子类才是我们说的异常体系

​	叫做异常，代表程序可能出现的问题。

​	我们通常会用Exception以及它的子类来封装程序出现的问题。

<span style="color:red;">运行时异常</span>：RuntimeException及其子类，编译阶段不会出现异常提醒。

​	运行时出现的异常（如：数组索引越界异常）

<span style="color:red;">编译时异常</span>：编译阶段就会出现异常提醒的。（如：日期解析异常）

![](Images/image-20260119205418845.png)

### 小结

![](Images/image-20260119210449134.png)

## 2.异常概念

​	**异常** ：指的是程序在执行过程中，出现的非正常的情况，最终会导致JVM的非正常停止。

​	在Java等面向对象的编程语言中，异常本身是一个类，产生异常就是创建异常对象并抛出了一个异常对象。Java处理异常的方式是中断处理。

​	异常指的<span style="color:red;">并不是语法错误</span>,语法错了,编译不通过,不会产生字节码文件,根本不能运行.

## 3. 异常分类

我们平常说的异常就是指Exception，因为这类异常一旦出现，我们就要对代码进行更正，修复程序。

![image-20260120194356027](Images/image-20260120194356027.png)

**异常(Exception)的分类**:根据在编译时期还是运行时期去检查异常

* **编译时期异常**:checked异常。在编译时期,就会检查,如果没有处理异常,则编译失败。(如日期格式化异常)
  * 编译时异常在编译阶段，必须要手动处理，否则代码报错

* **运行时期异常**:runtime异常。在运行时期,检查异常.在编译时期,运行异常不会编译器检测(不报错)。(如数学异常) 
  * 在编译阶段是不需要处理的，是代码运行时出现的异常


   ![](Images/异常的分类.png)

### 3.1 为什么区分编译时异常和运行时异常？

为什么Java要区分这两种异常？

为什么不能把所有的异常归为一类呢？

编译阶段：

​	Java不会运行代码，只会检查语法是否错误，或者做一些性能的优化(String s = "a" + "b" + "c"优化后就是图中的样子)

![image-20260120194840803](Images/image-20260120194840803.png)

运行时异常：

​	比如ArrayIndexOutOfBoundsException(索引越界)

先获取随机数，然后通过随机数来创建相应长度的数组，最后获取索引10上的元素。

只有代码真正运行了，才能确定数组的长度，也才能确定索引10是否超出范围

![image-20260120195354913](Images/image-20260120195354913.png)

****

那为什么Java不把所有的异常都放在运行时异常中？

因为编译时期异常更多是在于<span style="color:red;">提醒程序员检查本地信息</span>，如果有问题就会出这个异常。

举个例子：

​	日期解析异常。

此方法在底层会设计到本地操作系统当中时区的相关信息

![image-20260120195610815](Images/image-20260120195610815.png)

​	IO读取本地文件的数据

a.txt也是在本地操作系统当中，提醒程序员本地中是否真的存在a.txt这个文件

![image-20260120195717295](Images/image-20260120195717295.png)

****

而运行时异常不在于提醒，<span style="color:red;">就是由于代码出错而导致程序出现的问题</span>。

****

小结：

![image-20260120200318425](Images/image-20260120200318425.png)

## 4.异常的产生过程

先运行下面的程序，程序会产生一个数组索引越界异常ArrayIndexOfBoundsException。我们通过图解来解析下异常产生的过程。

 工具类

```java
public class ArrayTools {
    // 对给定的数组通过给定的角标获取元素。
    public static int getElement(int[] arr, int index) {
        int element = arr[index];
        return element;
    }
}
```

 测试类

```java
public class ExceptionDemo {
    public static void main(String[] args) {
        int[] arr = { 34, 12, 67 };
        intnum = ArrayTools.getElement(arr, 4)
        System.out.println("num=" + num);
        System.out.println("over");
    }
}
```

上述程序执行过程图解： ![](Images/异常产生过程.png)



## 5.异常的作用

- 异常是用来查询bug的关键参考信息
  - 报错时，先看Create breakpoint，再从下往上看
- 异常可以作为方法内部的一种特殊返回值，以便通知调用者底层的执行情况（重点）
  - 举例：创建一个学生对象（name,age），并对年龄进行限定范围，然后给年龄赋值。
    - 这个过程有三个角色，1Javabean代码，2main方法里调用setAge方法，3控制台
    - 如果是以往的做法，不符合要求就sout一个语句，会导致调用者无法知道赋值的情况
    - ![image-20260120214534966](Images/image-20260120214534966.png)
    - ![image-20260120214035370](Images/image-20260120214035370.png)
    - 学习了异常之后就应该在setAge方法中给调用者返回一个异常，这样调用者就知道当前赋值的情况了
    - ![image-20260120214605521](Images/image-20260120214605521.png)
    - 调用者此时可以自行选择处理异常
    - ![image-20260120214627677](Images/image-20260120214627677.png)



## 6.异常的处理方式

### 6.1 JVM默认的处理方式

- 把异常的名称，异常原因及异常出现的位置等信息输出在了控制台
- 程序停止执行，下面的代码不会再执行了

### 6.2 捕获异常(try..catch..)

目的(好处)：<span style="color:red;">当代码出现异常时，可以让程序继续往下执行</span>。

**try-catch**的方式就是捕获异常。

* **捕获异常**：Java中对异常有针对性的语句进行捕获，可以对出现的异常进行指定方式的处理。

捕获异常语法如下：

```java
try{
     编写可能会出现异常的代码
}catch(异常类名  变量名){
     处理异常的代码
     //记录日志/打印异常信息/继续抛出异常
}
```

**try：**该代码块中编写可能产生异常的代码。

**catch：**用来进行某种异常的捕获，实现对捕获到的异常进行处理。

> 注意:try和catch都不能单独使用,必须连用。

示例代码：

```java
package com.company.demo3;

public class ExceptionDemo3 {
    public static void main(String[] args) {
        /*
         * try...catch()...
         * */

        int[] arr = {1, 2, 3, 4, 5, 6};
        try {
            // 编写可能出现异常的代码
            System.out.println(arr[10]); // 此处出现了异常，程序就会在这里创建一个ArrayIndexOutOfBoundsException对象
                                         // 底层就是会new ArrayIndexOutOfBoundsException();这个对象
                                         // 然后会拿着这个底层创建的对象，到catch的小括号中比对，看括号中的变量是否可以接收这个对象
                                         // 如果能被接收，就表示该异常能被捕获（抓住），然后执行catch里面的代码
                                         // 当catch里面所有的代码都执行完毕之后，继续执行try..catch体系下面的其他代码
        }catch (ArrayIndexOutOfBoundsException e){
            // 可能出现什么异常，就用什么异常类型
            e.printStackTrace();
        }
        System.out.println("看看我执行了吗？");
    }
}
```



#### 6.2.1 灵魂一问

如果try中没有遇到问题，怎么执行？

如果try中没有遇到问题，会把try里面所有的代码全部执行完毕，不会执行catch里面的代码

注意：只有当出现了异常才会执行catch里面的代码

#### 6.2.2 灵魂二问

如果try中可能会遇到多个问题，怎么执行？

如果try中可能会遇到多个问题，会写多个catch与之对应

注意：如果我们要捕获多个异常，这些异常中如果存在父子关系的话，那么父类一定要写在下面

在JDK7之后，catch可以捕获多个异常，示例代码如下

```java
package com.company.demo3;

public class ExceptionDemo1 {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5};
        try {
            System.out.println(arr[10]);
            System.out.println(2/0);
        } catch (ArrayIndexOutOfBoundsException | ArithmeticException e) {
            System.out.println("索引越界了");
        }

        System.out.println("看看我执行了吗？");
    }
}
```

#### 6.2.3 灵魂三问

如果try中遇到的问题没有被捕获，怎么执行？

如果try中遇到的问题没有被捕获，相当于try...catch的代码白写了，最终还是会交给虚拟机进行处理

#### 6.2.4 灵魂四问

如果try中遇到了问题，那么try下面的其他代码还会执行吗？

如果try中遇到了问题，try下面的其他代码就不会执行，而是直接跳转到catch当中，执行catch里面的语句体。

但是如果没有与之对应的catch匹配，那么还是会交给虚拟机处理

#### 小结

![image-20260121211509519](Images/image-20260121211509519.png)

### 6.3 finally代码块

特点：<span style="color:red;">finally里面的代码一定被执行，除非虚拟机停止</span>。

**finally**：有一些特定的代码无论异常是否发生，都需要执行。另外，因为异常会引发程序跳转，导致有些语句执行不到。而finally就是解决这个问题的，在finally代码块中存放的代码都是一定会被执行的。

什么时候的代码必须最终执行？

当我们在try语句块中打开了一些物理资源(磁盘文件/网络连接/数据库连接等),我们都得在使用完之后,最终关闭打开的资源。

finally的语法:

 try...catch....finally:自身需要处理异常,最终还得关闭资源。

> 注意:finally不能单独使用。

比如在我们之后学习的IO流中，当打开了一个关联文件的资源，最后程序不管结果如何，都需要把这个资源关闭掉。

finally代码参考如下：

```java
public class TryCatchDemo4 {
    public static void main(String[] args) {
        try {
            read("a.txt");
        } catch (FileNotFoundException e) {
            //抓取到的是编译期异常  抛出去的是运行期 
            throw new RuntimeException(e);
        } finally {
            System.out.println("不管程序怎样，这里都将会被执行。");
        }
        System.out.println("over");
    }
    /*
     *
     * 我们 当前的这个方法中 有异常  有编译期异常
     */
    public static void read(String path) throws FileNotFoundException {
        if (!path.equals("a.txt")) {//如果不是 a.txt这个文件 
            // 我假设  如果不是 a.txt 认为 该文件不存在 是一个错误 也就是异常  throw
            throw new FileNotFoundException("文件不存在");
        }
    }
}
```

> 当只有在try或者catch中调用退出JVM的相关方法,此时finally才不会执行,否则finally永远会执行。

## 7.异常中的常见方法

Throwable的成员方法

- `public String getMessage()`
  - 返回此throwable的详细信息字符串
- `public String toString()`
  - 返回此可抛出的简短描述
- `public void printStackTrace()`
  - 以红色的字体把异常的错误信息输出在控制台
  - 细节：仅仅是打印信息，不会停止程序运行
  - <span style="color:red;">最常用的，因为能得到报错的信息最多</span>，比如异常类型，及报错的位置
    - 其底层代码就是
    - ![image-20260126195129996](Images/image-20260126195129996.png)
  - 扩展
    - 正常的输出语句：`System.out.println(123)`
    - 错误的输出语句（用来打印错误信息）：`System.err.println(123)`
    - 会以红色的字体打印到控制台，但通常不会自己使用，而是Java底层或者一些第三方框架会用到
      - ![image-20260126195011673](Images/image-20260126195011673.png)
      - 并且，err和out在一起打印的时候，打印的顺序有可能跟代码的顺序是不一致的，具体解释在多线程章节



## 8.抛出异常throw

写在方法里面，表示结束方法用来手动抛出异常对象

手动抛出异常对象，把异常对象交给调用者处理

那么方法的下面其他的代码就不再执行了

****

在编写程序时，我们必须要考虑程序出现问题的情况。比如，在定义方法时，方法需要接受参数。那么，当调用方法使用接受到的参数时，首先需要先对参数数据进行合法的判断，数据若不合法，就应该告诉调用者，传递合法的数据进来。这时需要使用抛出异常的方式来告诉调用者。

在java中，提供了一个**throw**关键字，它用来抛出一个指定的异常对象。那么，抛出一个异常具体如何操作呢？

1. 创建一个异常对象。封装一些提示信息(信息可以自己编写)。

2. 需要将这个异常对象告知给调用者。怎么告知呢？怎么将这个异常对象传递到调用者处呢？通过关键字throw就可以完成。throw 异常对象。

   throw**用在方法内**，用来抛出一个异常对象，将这个异常对象传递到调用者处，并结束当前方法的执行。

**使用格式：**

```
throw new 异常类名(参数);
```

 例如：

```java
throw new NullPointerException("要访问的arr数组不存在");

throw new ArrayIndexOutOfBoundsException("该索引在数组中不存在，已超出范围");
```

> 注意：如果产生了问题，我们就会throw将问题描述类即异常进行抛出，也就是将问题返回给该方法的调用者。
>
> 那么对于调用者来说，该怎么处理呢？一种是进行捕获处理，另一种就是继续讲问题声明出去，使用throws声明处理。

## 9.声明异常throws

写在方法定义出，表示声明一个异常

告诉调用者，使用本方法可能会有哪些异常

- 编译时异常：**必须**要写。
- 运行时异常：可以不写。

****

**声明异常**：将问题标识出来，报告给调用者。如果方法内通过throw抛出了编译时异常，而没有捕获处理（稍后讲解该方式），那么必须通过throws进行声明，让调用者去处理。

关键字**throws**运用于方法声明之上,用于表示当前方法不处理异常,而是提醒该方法的调用者来处理异常(抛出异常).

**声明异常格式：**

```
修饰符 返回值类型 方法名(参数) throws 异常类名1,异常类名2…{   }	
```

声明异常的代码演示：

```java
public class ThrowsDemo {
    public static void main(String[] args) throws FileNotFoundException {
        read("a.txt");
    }

    // 如果定义功能时有问题发生需要报告给调用者。可以通过在方法上使用throws关键字进行声明
    public static void read(String path) throws FileNotFoundException {
        if (!path.equals("a.txt")) {//如果不是 a.txt这个文件 
            // 我假设  如果不是 a.txt 认为 该文件不存在 是一个错误 也就是异常  throw
            throw new FileNotFoundException("文件不存在");
        }
    }
}
```

throws用于进行异常类的声明，若该方法可能有多种异常情况产生，那么在throws后面可以写多个异常类，用逗号隔开。

```java
public class ThrowsDemo2 {
    public static void main(String[] args) throws IOException {
        read("a.txt");
    }

    public static void read(String path)throws FileNotFoundException, IOException {
        if (!path.equals("a.txt")) {//如果不是 a.txt这个文件 
            // 我假设  如果不是 a.txt 认为 该文件不存在 是一个错误 也就是异常  throw
            throw new FileNotFoundException("文件不存在");
        }
        if (!path.equals("b.txt")) {
            throw new IOException();
        }
    }
}
```

****

8 9 示例代码：

```java
package com.company.demo4;

public class ExceptionDemo1 {
    public static void main(String[] args) {
//        int[] arr = {1, 2, 3, 4, 5};
//        int[] arr = {};
        int[] arr = null;
        int max = 0;
        try {
            max = getMax(arr);
        } catch (ArrayIndexOutOfBoundsException e) {
            e.printStackTrace();
        } catch (NullPointerException e){
            e.printStackTrace();
        }

        System.out.println(max);
    }

    public static int getMax(int[] array) /*throws ArrayIndexOutOfBoundsException, NullPointerException*/{
        // 防止数组是空或者长度为0
        // 否则在这两种情况直接获取0索引就会报错
        if (array == null){
            throw new NullPointerException();
        }
        if (array.length == 0){
            throw new ArrayIndexOutOfBoundsException();
        }
        int max = array[0];
        for (int i = 1; i < array.length; i++) {
            if (array[i] > max){
                max = array[i];
            }
        }
        return max;
    }
}
```

8 9 小结

![image-20260126211904643](Images/image-20260126211904643.png)



## 10.抛出和捕获的时机

- 抛出throw
  - 核心思想：告诉调用者方法里面有问题了，所以抛出<span style="color:red;">更多是写在方法里面</span>的
- 捕获
  - 核心思想：<span style="color:red;">更多的是写在方法的调用出</span>，核心是想让程序不要停止，程序能继续的运行下去

其他：

1、编译时异常并非只能直接抛出，抛出（throws）和捕获（try-catch）是两种不同的 “责任转移 / 处理” 策略，各有适用场景；你的误区在于 —— 捕获异常的核心不是 “强行让程序运行下去”，而是 “可控地处理错误”（比如友好提示、补救操作、优雅终止），而非放任程序崩溃。

## 11.异常注意事项

* 运行时异常被抛出可以不处理。即不捕获也不声明抛出。
* 如果父类抛出了多个异常,子类覆盖父类方法时,只能抛出相同的异常或者是他的子集。
* 父类方法没有抛出异常，子类覆盖父类该方法时也不可抛出异常。此时子类产生该异常，只能捕获处理，不能声明抛出
* 当多异常处理时，捕获处理，前边的类不能是后边类的父类
* 在try/catch后可以追加finally代码块，其中的代码一定会被执行，通常用于资源回收。

## 11.自定义异常

### 11.1 概述

**为什么需要自定义异常类:**

我们说了Java中不同的异常类,分别表示着某一种具体的异常情况,那么在开发中总是有些异常情况是SUN没有定义好的,此时我们根据自己业务的异常情况来定义异常类。,例如年龄负数问题,考试成绩负数问题。

在上述代码中，发现这些异常都是JDK内部定义好的，但是实际开发中也会出现很多异常,这些异常很可能在JDK中没有定义过,例如年龄负数问题,考试成绩负数问题.那么能不能自己定义异常呢？

**什么是自定义异常类:**

在开发中根据自己业务的异常情况来定义异常类.

自定义一个业务逻辑异常: **LoginException**。一个登陆异常类。

**异常类如何定义:**

1. 自定义一个编译期异常: 自定义类 并继承于`java.lang.Exception`。
2. 自定义一个运行时期的异常类:自定义类 并继承于`java.lang.RuntimeException`。



### 11.2 如何书写

1. 定义异常类
   1. 类名一定要见名知意
2. 写继承关系
   1. 运行时异常就继承RuntimeException
   2. 编译时异常就继承Exception
3. 空参构造
4. 带参构造

意义：<span style="color:red;">就是为了让控制台的报错信息更加的见名知意</span>。



示例代码：

异常类

```java
package com.company.test1;

public class NameFormatException extends RuntimeException{
    public NameFormatException() {
    }

    public NameFormatException(String message) {
        super(message);
    }
}
```

```java
package com.company.test1;

public class AgeOutOfBoundsException extends RuntimeException{
    public AgeOutOfBoundsException() {
    }

    public AgeOutOfBoundsException(String message) {
        super(message);
    }
}
```

Javabean

```java
package com.company.test1;

public class Friend {
    private String name;
    private int age;

    public Friend() {
    }

    public Friend(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        if (name.length() < 2 || name.length() > 10) {
            throw new NameFormatException(name + "姓名格式有误，应为张三");
        }
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age < 18 || age > 40) {
            throw new AgeOutOfBoundsException(age + "年龄的范围有误，范围应为18～40");
        }
        this.age = age;
    }

    @Override
    public String toString() {
        return "Friend{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}
```

测试类

```java
package com.company.test1;

import java.util.Scanner;

public class ExceptionTest1 {
    public static void main(String[] args) {
        /*
        * 需求：
        *   键盘录入自己心仪的女朋友姓名和年龄
        *   姓名的长度在3～10之间
        *   年龄的范围为18～40岁
        *   超出这个范围是异常数据不能赋值，需要重新录入，直到录入正确为止
        * */

        Scanner sc = new Scanner(System.in);
        Friend f1 = new Friend();
        while (true) {
            try {
                System.out.println("请输入姓名");
                String name = sc.nextLine();
                f1.setName(name);

                System.out.println("请输入年龄");
                String ageStr = sc.nextLine();
                int age = Integer.parseInt(ageStr);
                f1.setAge(age);
                // 没有异常该怎么出来
                // 直接break
                break;
            } catch (NumberFormatException e) {
                e.printStackTrace();
            } catch (NameFormatException e) {
                e.printStackTrace();
            } catch (AgeOutOfBoundsException e) {
                e.printStackTrace();
            }
        }
        System.out.println(f1);
    }


}
```





# File

## 1.引入

之前做的拼图小游戏，如果能保存游戏进度的功能，如何把游戏的进度保存到本地？

这个功能涉及到两个功能：

​	1.路径：需要知道txt文本文件保存在哪里--文件的位置

​	2.IO流：数据如何进行传输--如何保存到文件中

## 2.概述

`java.io.File` 类是<span style="color:red;">文件和目录路径名</span>的<span style="color:red;">抽象</span>表示，主要用于文件和目录的创建、查找和删除等操作。

- File对象就表示一个路径，可以是文件的路径、也可以是文件夹的路径
- 这个路径可以是存在的，也允许是不存在的



## 3.构造方法

- `public File(String pathname)`
  - 根据文件路径创建文件对象
- `public File(String parent, String child)`
  - 根据父路径名字符串和子路径名字符串创建文件对象
- `public File(File parent, String child)`
  - 根据父路径对应文件对象和子路径名字符串创建文件对象



构造方法小结

三个问题：

- File表示什么
- 绝对路径和相对路径是什么意思
- File三种构造方法的作用

![image-20260203102307756](Images/image-20260203102307756.png)

变成file对象是为了使用file的方法，否则路径在Java眼中就是一个字符串

小贴士：

1. 一个File对象代表硬盘中实际存在的一个文件或者目录。
2. 无论该路径下是否存在文件或者目录，都不影响File对象的创建。



## 4.成员方法（判断、获取）

思路：

​	一个路径可以存在，也可以不存在。存在后还需判断是文件还是文件夹

​	一个文件夹或文件一般还会需要知道其路径、大小、名称，最后修改时间

- `public boolean exists()`
  - 判断此路径名表示的File是否存在
- `public boolean isFile()`
  - 判断此路径名表示的File是否为文件
- `public boolean isDirectory()`
  - 判断此路径名表示的File是否文件夹
- `public String getAbsolutePath()`
  - 返回文件的绝对路径
  - 无论创建File对象时的参数是绝对路径还是相对路径，最终该方法返回都会是绝对路径
- `public String getPath()`
  - 返回定义文件时使用的路径
  - 该方法返回是：创建File对象时的参数
- `public long length()`
  - 返回文件的大小（字节数量）
  - 如果需要KB，那就除一次1024
  - MB，除两次1024
  - GB，除三次1024
  - <span style="color:red;">该方法无法获取文件夹的大小</span>，如果需要获取文件夹大小，需要把其里面所有的文件大小累加在一起
- `public String getName()`
  - 返回文件的名称，带后缀
  - 调用者是文件就会返回文件名+后缀名(扩展名)
  - 调用者是文件夹就会返回文件夹名
- `public long lastModified()`
  - 返回文件的最后修改时间（毫秒值）



## 5.成员方法（创建、删除）

- `public booean createNewFile()`
  - 创建一个新的空的文件
  - 细节
    - 如果当前路径表示的文件是不存在的，则创建成功
    - 如果当前路径表示的文件是存在的，则创建失败
    - 如果父级路径是不存在的，那么方法会有异常IOException
    - 该方法创建出来的一定是文件
- `public booean mkdir()`
  - 创建单级文件夹（不常用）
  - 细节
    - 路径是唯一的，如果当前路径已经存在，则创建失败
    - mkdir方法只能创建单级文件夹，无法创建多级文件夹
- `public booean mkdirs()`
  - 创建多级文件夹（常用）
  - 细节
    - mkdirs方法既能创建单级文件夹，又能创建多级文件夹
- `public booean delete()`
  - 删除文件、空文件夹
  - <span style="color:red;">delete方法默认只能删除文件和空文件夹</span>，且delete方法直接删除不走回收站
  - 如果是有内容的文件夹，则删除失败



## 6.成员方法（获取并遍历）

- `public String[] list()`
  - 返回一个String数组，表示该File目录中《所有子文件或目录》的名称
- `public File[] listFiles()`
  - 返回一个File数组，表示该File目录中的《所有的子文件或目录》的路径



listFiles()方法的重点

1. 当调用者File表示的路径不存在时，返回null
2. 当调用者File表示的路径是文件时，返回null
3. 当调用者File表示的路径是一个空文件夹时，返回一个长度为0的数组
4. 当调用者File表示的路径是一个有内容的文件夹时，将里面所有文件和文件夹的路径放在File数组中返回
5. 当调用者File表示的路径是一个有隐藏文件的文件夹时，将里面所有文件和文件夹的路径放在File数组中返回，包含隐藏文件
6. 当调用者File表示的路径是需要权限才能访问的文件夹时，返回null



```java
package com.company.demo;

import java.io.File;

public class FileMethodDemo5 {
    public static void main(String[] args) {
        /*
        * 查找某个文件夹下所有的csv文件
        * */
        String directoryPath = "/Users/zy/Temp/other/hwn_test_csv";
        File f = new File(directoryPath);

        File[] files = f.listFiles();
        for (File file : files) {
            if (file.isFile() && file.getName().endsWith(".csv")){
                System.out.println(file);
            }
        }
    }
}
```



下面的遍历方法了解即可

- `public static File[] listRoots()`
  - 列出可用的文件系统根
  - 获取系统中所有的盘符
- `public String[] list()`
  - 获取当前该路径下所有内容
- `public String[] list(FilenameFilter filter)`
  - 利用文件名过滤器获取当前该路径下所有内容
- `public File[] listFiles(FileFilter filter)`
  - 利用文件名过滤器获取当前该路径下所有内容
- `public File[] listFiles(FilenameFilter filter)`
  - 利用文件名过滤器获取当前该路径下所有内容

FileFilter和FilenameFilter的区别：

他们都是一个函数式接口，方法都是aceept()，区别在于形参不同

FileFilter的形参是(File pathname)：完整的路径

FilenameFilter的形参是(File dir, String name)：dir是父级路径，name是子级路径





# IO

IO流：<span style="color:red;">存储和读取数据的解决方案</span>。

## 1.引入

之前做的拼图小游戏，如果能保存游戏进度的功能，如何把游戏的进度保存到本地？

这个功能涉及到两个功能：

​	1.路径：需要知道txt文本文件保存在哪里--文件的位置

​	2.IO流：数据如何进行传输--如何保存到文件中

拼图游戏在运行的过程中，数据都是保存在内存中的

内存中数据的特点就是不能永久化的存储。程序停止数据丢失

把数据保存在硬盘的文件中，就可以永久化存储数据了

而学习了File的知识点后：

​	File类只能对文件本身进行操作，<span style="color:red;">不能读写文件里面存储的数据</span>。

学习IO流：

​	用于读写文件中的数据（可以读写文件，或网络中的数据...）



IO流能做的事情主要是两点：

1、写出数据(output)：是指可以把程序中的数据保存到本地文件当中

2、读取数据(input)：是指可以把文件中的数据加载到程序当中

小问题：

​	IO流中，谁在读，谁在写？以谁为参照物看读写的方向？



## 2.概述

### 2.1 什么是IO

生活中，你肯定经历过这样的场景。当你编辑一个文本文件，忘记了`ctrl+s` ，可能文件就白白编辑了。当你电脑上插入一个U盘，可以把一个视频，拷贝到你的电脑硬盘里。那么数据都是在哪些设备上的呢？键盘、内存、硬盘、外接设备等等。

我们把这种数据的传输，可以看做是一种数据的流动，按照流动的方向，以内存为基准，分为`输入input` 和`输出output` ，即流向内存是输入流，流出内存的输出流。

Java中I/O操作主要是指使用`java.io`包下的内容，进行输入、输出操作。**输入**也叫做**读取**数据，**输出**也叫做作**写出**数据。

### 2.2 IO的分类

有两种分类方式

根据数据的流向分为：**输入流**和**输出流**。

* **输入流** ：把数据从`其他设备`上读取到`内存`中的流。 
* **输出流** ：把数据从`内存` 中写出到`其他设备`上的流。

格局数据的类型分为：**字节流**和**字符流**。

* **字节流** ：以字节为单位，读写数据的流。
  * 可以操作所有类型的文件
* **字符流** ：以字符为单位，读写数据的流。
  * 只能操作纯文本文件
    * 纯文本文件：利用Windows操作系统自带的记事本打开，并且能读得懂的就是纯文本文件
      * txt、md、xml、lrc等文件格式的文件是纯文本文件



![image-20260205084333599](Images/image-20260205084333599.png)

小结：

五个问题：

​	什么是IO流

​	IO流的作用

​	IO流按照流向可以分类哪两种流

​	IO流根据操作文件的类型可以分类哪两种流

​	什么是纯文本文件

![image-20260205085515086](Images/image-20260205085515086.png)

### 2.3 IO的流向说明图解

![](Images/1_io.jpg)

### 2.4 顶级父类们

|            |           **输入流**            |              输出流              |
| :--------: | :-----------------------------: | :------------------------------: |
| **字节流** | 字节输入流<br />**InputStream** | 字节输出流<br />**OutputStream** |
| **字符流** |   字符输入流<br />**Reader**    |    字符输出流<br />**Writer**    |



### 2.5 IO流使用原则

1. 随用随创建
   1. 什么时候用就在什么时候创建
2. 什么时候不用，什么时候关闭



## 3.IO流体系

![image-20260205085822197](Images/image-20260205085822197.png)



![image-20260205090118868](Images/image-20260205090118868.png)

![image-20260209155625758](Images/image-20260209155625758.png)

上述是基本流（File~）

****

还有高级流，就是把上面的基本流做了一个封装，额外又添加了一些新的功能

![image-20260311152451221](Images/image-20260311152451221.png)

## 4.字节流

### 4.1 一切皆为字节

一切文件数据(文本、图片、视频等)在存储时，都是以二进制数字的形式保存，都一个一个的字节，那么传输时一样如此。所以，字节流可以传输任意文件数据。在操作流的时候，我们要时刻明确，无论使用什么样的流对象，底层传输的始终为二进制数据。

### 4.2 字节输出流(OutputStream)

`OutputStream`有很多子类。

`java.io.OutputStream `抽象类是表示字节输出流的所有类的超类，将指定的字节信息写出到目的地。它定义了字节输出流的基本共性功能方法。

* `public void close()` ：关闭此输出流并释放与此流相关联的任何系统资源。  
* `public void flush() ` ：刷新此输出流并强制任何缓冲的输出字节被写出。  
* `public void write(byte[] b)`：将 b.length字节从指定的字节数组写入此输出流。  
* `public void write(byte[] b, int off, int len)` ：从指定的字节数组写入 len字节，从偏移量 off开始输出到此输出流。  
* `public abstract void write(int b)` ：将指定的字节输出流。

> 小贴士：
>
> close方法，当完成流的操作时，必须调用此方法，释放系统资源。

****

概述：操作本地文件的字节输出流，可以把程序中的数据写到本地文件中

书写步骤：

- 创建字节输出流对象:`FileOutputStream fos = new FileOutputStream()`
  - 细节
    - 参数是字符串表示的路径或者是File对象都是可以的
    - 如果文件不存在会创建一个新的文件，但是需要保证父级路径是存在的
    - 如果文件已经存在，则会清空文件

- 写数据
  - 细节
    - write方法的参数是整数，但是实际上写到文件本地中的是整数在ASCII上对应的字符

- 释放资源
  - 每次使用完流之后都要释放资源
  - 相当于解除了资源的占用

![](Images/image-20260205095820537.png)

#### 4.2.1 FileOutputStream

`OutputStream`有很多子类，我们从最简单的一个子类开始。

`java.io.FileOutputStream `类是文件输出流，用于将数据写出到文件。

##### 构造方法

* `public FileOutputStream(File file)`：创建文件输出流以写入由指定的 File对象表示的文件。 
* `public FileOutputStream(String name)`： 创建文件输出流以指定的名称写入文件。

当你创建一个流对象时，必须传入一个文件路径。该路径下，如果没有这个文件，会创建该文件。如果有这个文件，会清空这个文件的数据。

##### 构造方法（追加续写）

- 换行写
  - 操作系统的换行符是不一样的
  - Windows: `\r\n`
  - Linux:   `\n`
  - macOS:   早期是`\r`，现在和Linux一样是`\n`。
  - 细节：
    - 在Windows操作系统当中，Java对回车缓缓进行了优化。
    - 虽然完整的是`\r\n`，但是写其中一个`\n`或`\r`，Java也可以实现换行，因为Java在底层会补全。（但是建议不省略，写全）

> * 回车符`\r`和换行符`\n` ：
>   * 回车符：回到一行的开头（return）。
>   * 换行符：下一行（newline）。
> * 系统中的换行：
>   * Windows系统里，每行结尾是 `回车+换行` ，即`\r\n`；
>   * Unix系统里，每行结尾只有 `换行` ，即`\n`；
>   * Mac系统里，每行结尾是 `回车` ，即`\r`。从 Mac OS X开始与Linux统一。

在原有的构造方法中，有第二个参数boolean append，是作为续写开关

- `public FileOutputStream(File file, boolean append)`
  - 创建文件输出流以写入由指定的File对象表示的文件。  

- `public FileOutputStream(String name, boolean append)`
  - 创建文件输出流以指定的名称写入文件。  


这两个构造方法，参数中都需要传入一个boolean类型的值，`true` 表示追加数据，`false`表示清空原有数据。这样创建的输出流对象，就可以指定是否追加续写了。



##### 成员方法（写）

- `void write(int b)`
  - 一次写一个字节数据
  - 虽然参数为int类型四个字节，但是只会保留一个字节的信息写出。
  - 如果写的数据超过一个字节，那就会产生乱码
- `void write(byte[] b)`
  - 一次写一个字节数组数据
- `void write(byte[] b, int off, int len)`
  - 一次写一个字节数组的部分数据
  - 参数一：数组；参数二：起始索引；参数三：个数（即从起始索引开始要写多少个）



##### FileOutputStream小结

三个问题

1、FileOutputStream的作用

2、书写步骤

3、三步操作的细节

![image-20260205144048261](Images/image-20260205144048261.png)

### 4.3 字节输入流(InputStream)

`java.io.InputStream `抽象类是表示字节输入流的所有类的超类，可以读取字节信息到内存中。它定义了字节输入流的基本共性功能方法。

- `public void close()` ：关闭此输入流并释放与此流相关联的任何系统资源。    
- `public abstract int read()`： 从输入流读取数据的下一个字节。 
- `public int read(byte[] b)`： 从输入流中读取一些字节数，并将它们存储到字节数组 b中 。

> 小贴士：
>
> close方法，当完成流的操作时，必须调用此方法，释放系统资源。

****

概述：操作本地文件的字节输入流，可以把本地文件中的数据读取到程序中来

书写步骤：

- 创建字节输入流对象
  - 细节
    - 如果文件不存在，就直接报错
    - 首先明确一点：程序中最重要的是：数据。
    - 输出流的时候是写数据到文件中，数据已经有了，文件没有可以新建
    - 但是输入流是读取数据，没有对应的文件，再怎么创建也无法读到有效数据，所以不会有创建文件这种无意义步骤，而是直接报错
- 读数据
  - 细节
    - 一次读一个字节，读出来的是数据在ASCII上对应的数字
    - 读到文件末尾了，read方法返回-1
      - 如果末尾是-1，那会先读-负号，再读1，而不会把-1当作一个整体。
- 释放资源



#### 4.3.1 FileInputStream

`java.io.FileInputStream `类是文件输入流，从文件中读取字节。

##### 构造方法

* `FileInputStream(File file)`
  * 通过打开与实际文件的连接来创建一个 FileInputStream ，该文件由文件系统中的 File对象 file命名。 

* `FileInputStream(String name)`
  * 通过打开与实际文件的连接来创建一个 FileInputStream ，该文件由文件系统中的路径名 name命名。  


当你创建一个流对象时，必须传入一个文件路径。该路径下，如果没有该文件,会抛出`FileNotFoundException`。



##### 成员方法（读）

- `int read()`
  - **读取字节**：`read`方法，每次可以读取一个字节的数据，提升为int类型，读取到文件末尾，返回`-1`。

> 小贴士：
>
> 1. 虽然读取了一个字节，但是会自动提升为int类型。
> 2. 流操作完毕后，必须释放系统资源，调用close方法，千万记得。

- `read(byte[] b)`

  - 使用字节数组读取：`read(byte[] b)`，每次读取b的长度个字节到数组中，返回读取到的有效字节个数，读取到末尾时，返回`-1` 。

  - 返回值是本次读取到了多少个字节数据

  - 一次读一个字节数组的数据，每次读取会尽可能把数组装满。其中数组的长度一般会用1024的整数倍

  - ```java
    public class FISRead {
        public static void main(String[] args) throws IOException{
          	// 使用文件名称创建流对象.
           	FileInputStream fis = new FileInputStream("read.txt"); // 文件中为abcde
          	// 定义变量，作为有效个数
            int len ；
            // 定义字节数组，作为装字节数据的容器   
            byte[] b = new byte[2];
            // 循环读取
            while (( len= fis.read(b))!=-1) {
               	// 每次读取后,把数组变成字符串打印
                System.out.println(new String(b));
            }
    		// 关闭资源
            fis.close();
        }
    }
    
    输出结果：
    ab
    cd
    ed  // 错误的结果，应该只有一个e
      
      
    public class FISRead {
        public static void main(String[] args) throws IOException{
          	// 使用文件名称创建流对象.
           	FileInputStream fis = new FileInputStream("read.txt"); // 文件中为abcde
          	// 定义变量，作为有效个数
            int len ；
            // 定义字节数组，作为装字节数据的容器   
            byte[] b = new byte[2];
            // 循环读取
            while (( len= fis.read(b))!=-1) {
               	// 每次读取后,把数组的有效字节部分，变成字符串打印
                System.out.println(new String(b，0，len));//  len 每次读取的有效字节个数
            }
    		// 关闭资源
            fis.close();
        }
    }
    
    输出结果：
    ab
    cd
    e
    ```

  - 直接使用new String(byte[] b)来转化的话，会在最后一次读取数据的时候出现异常数据。

  - 使用`String(byte bytes[], int offset, int length)`这个构造方法，可以避免这个问题

    - off参数是第一个要解码的索引
    - len参数是需要解码的字节数

- `read(byte[] b, int off, int len)`

> 小贴士：
>
> 使用数组读取，每次读取多个字节，减少了系统间的IO操作次数，从而提高了读写的效率，建议开发中使用。



### 4.4 字节流练习

##### 复制原理图解

![](Images/2_copy.jpg)

##### 案例实现

复制图片文件，代码使用演示：

```java
public class Copy {
    public static void main(String[] args) throws IOException {
        // 1.创建流对象
        // 1.1 指定数据源
        FileInputStream fis = new FileInputStream("D:\\test.jpg");
        // 1.2 指定目的地
        FileOutputStream fos = new FileOutputStream("test_copy.jpg");

        // 2.读写数据
        // 2.1 定义数组
        byte[] b = new byte[1024];
        // 2.2 定义长度
        int len;
        // 2.3 循环读取
        while ((len = fis.read(b))!=-1) {
            // 2.4 写出数据
            fos.write(b, 0 , len);
        }

        // 3.关闭资源
        fos.close();
        fis.close();
    }
}
```

> 小贴士：
>
> 流的关闭原则：先开后关，后开先关。



## 5.IO异常的处理

![image-20260206142139221](Images/image-20260206142139221.png)

<span style="color:red;">只有实现了AutoCloseable接口的类，才能在小括号中创建对象</span>。

### JDK7前处理

之前的入门练习，我们一直把异常抛出，而实际开发中并不能这样处理，建议使用`try...catch...finally` 代码块，处理异常部分，代码使用演示：

```java  
public class HandleException1 {
    public static void main(String[] args) {
      	// 声明变量
        FileWriter fw = null;
        try {
            //创建流对象
            fw = new FileWriter("fw.txt");
            // 写出数据
            fw.write("黑马程序员"); //黑马程序员
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                if (fw != null) {
                    fw.close();
                }
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
}
```

### JDK7的处理(扩展知识点了解内容)

还可以使用JDK7优化后的`try-with-resource` 语句，该语句确保了每个资源在语句结束时关闭。所谓的资源（resource）是指在程序完成后，必须关闭的对象。

**格式**：

```java
try (创建流对象语句，如果多个,使用';'隔开) {
	// 读写数据
} catch (IOException e) {
	e.printStackTrace();
}
```

代码使用演示：

```java
public class HandleException2 {
    public static void main(String[] args) {
      	// 创建流对象
        try ( FileWriter fw = new FileWriter("fw.txt"); ) {
            // 写出数据
            fw.write("黑马程序员"); //黑马程序员
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### JDK9的改进(扩展知识点了解内容)

JDK9中`try-with-resource` 的改进，对于**引入对象**的方式，支持的更加简洁。被引入的对象，同样可以自动关闭，无需手动close，我们来了解一下格式。

**改进前格式**：

```java
// 被final修饰的对象
final Resource resource1 = new Resource("resource1");
// 普通对象
Resource resource2 = new Resource("resource2");
// 引入方式：创建新的变量保存
try (Resource r1 = resource1;
     Resource r2 = resource2) {
     // 使用对象
}
```

**改进后格式**：

```java
// 被final修饰的对象
final Resource resource1 = new Resource("resource1");
// 普通对象
Resource resource2 = new Resource("resource2");

// 引入方式：直接引入
try (resource1; resource2) {
     // 使用对象
}
```

改进后，代码使用演示：

```java
public class TryDemo {
    public static void main(String[] args) throws IOException {
       	// 创建流对象
        final  FileReader fr  = new FileReader("in.txt");
        FileWriter fw = new FileWriter("out.txt");
       	// 引入到try中
        try (fr; fw) {
          	// 定义变量
            int b;
          	// 读取数据
          	while ((b = fr.read())!=-1) {
            	// 写出数据
            	fw.write(b);
          	}
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```



## 6.字符编码和字符集

前置知识：

计算机的存储规则

​	在计算机中，任意数据都是以二进制的形式来存储的

二进制就是0和1。一个0或1就叫作bit，中文名为比特位

但是一个bit能存储的数据太少，一般会将8个bit作为一组，这样就可以存储2^8次方(256)个数据，称之为一个字节

字节是计算机最小的存储单元

### 6.1 字符编码和字符集介绍

**一：字符编码**

计算机中储存的信息都是用二进制数表示的，而我们在屏幕上看到的数字、英文、标点符号、汉字等字符是二进制数转换之后的结果。按照某种规则，将字符存储到计算机中，称为**编码** 。反之，将存储在计算机中的二进制数按照某种规则解析显示出来，称为**解码** 。比如说，按照A规则存储，同样按照A规则解析，那么就能显示正确的文本符号。反之，按照A规则存储，再按照B规则解析，就会导致乱码现象。

编码:字符(能看懂的)--字节(看不懂的)

解码:字节(看不懂的)-->字符(能看懂的)

* **字符编码`Character Encoding`** : 就是一套自然语言的字符与二进制数之间的对应规则。

  编码表:生活中文字和计算机中二进制的对应规则

**二：字符集**

* **字符集 `Charset`**：也叫编码表。是一个系统支持的所有字符的集合，包括各国家文字、标点符号、图形符号、数字等。

计算机要准确的存储和识别各种字符集符号，需要进行字符编码，一套字符集必然至少有一套字符编码。常见字符集有ASCII字符集、GBK字符集、Unicode字符集等。![](Images/1_charset.jpg)

可见，当指定了**编码**，它所对应的**字符集**自然就指定了，所以**编码**才是我们最终要关心的。

* **ASCII字符集** ：
  * ASCII（American Standard Code for Information Interchange，美国信息交换标准代码）是基于拉丁字母的一套电脑编码系统，用于显示现代英语，主要包括控制字符（回车键、退格、换行键等）和可显示字符（英文大小写字符、阿拉伯数字和西文符号）。
  * 基本的ASCII字符集，使用7位（bits）表示一个字符，共128字符。ASCII的扩展字符集使用8位（bits）表示一个字符，共256字符，方便支持欧洲常用字符。
* **ISO-8859-1字符集**：
  * 拉丁码表，别名Latin-1，用于显示欧洲使用的语言，包括荷兰、丹麦、德语、意大利语、西班牙语等。
  * ISO-8859-1使用单字节编码，兼容ASCII编码。
* **GBxxx字符集**：
  * GB就是国标的意思，是为了显示中文而设计的一套字符集。
  * **GB2312**：简体中文码表。一个小于127的字符的意义与原来相同。但两个大于127的字符连在一起时，就表示一个汉字，这样大约可以组合了包含7000多个简体汉字，此外数学符号、罗马希腊的字母、日文的假名们都编进去了，连在ASCII里本来就有的数字、标点、字母都统统重新编了两个字节长的编码，这就是常说的"全角"字符，而原来在127号以下的那些就叫"半角"字符了。
  * **GBK**：最常用的中文码表。是在GB2312标准基础上的扩展规范，使用了双字节编码方案，共收录了21003个汉字，完全兼容GB2312标准，同时支持繁体汉字以及日韩汉字等。
  * **GB18030**：最新的中文码表。收录汉字70244个，采用多字节编码，每个字可以由1个、2个或4个字节组成。支持中国国内少数民族的文字，同时支持繁体汉字以及日韩汉字等。
* **Unicode字符集** ：
  * Unicode编码系统为表达任意语言的任意字符而设计，是业界的一种标准，也称为统一码、标准万国码。
  * 它最多使用4个字节的数字来表达每个字母、符号，或者文字。有三种编码方案，UTF-8、UTF-16和UTF-32。最为常用的UTF-8编码。
  * UTF-8编码，可以用来表示Unicode标准中任何字符，它是电子邮件、网页及其他存储或传送文字的应用中，优先采用的编码。互联网工程工作小组（IETF）要求所有互联网协议都必须支持UTF-8编码。所以，我们开发Web应用，也要使用UTF-8编码。它使用一至四个字节为每个字符编码，编码规则：
    1. 128个US-ASCII字符，只需一个字节编码。
    2. 拉丁文等字符，需要二个字节编码。 
    3. 大部分常用字（含中文），使用三个字节编码。
    4. 其他极少使用的Unicode辅助字符，使用四字节编码。

****

而存储英文的时候，一个字节就可以了。

![image-20260206150056349](Images/image-20260206150056349.png)

### 6.2 ASCII字符集

针对ASCII码表，存储英文和读取英文的步骤

![image-20260206152015461](Images/image-20260206152015461.png)

### 6.3 中文使用哪个字符集

而存储中文的时候，ASCII码表并没有中文，所以中文需要一个类似于ASCII码表的编码表

![image-20260206152618552](Images/image-20260206152618552.png)

主要学习就是GBK和Unicode

### 6.4 GBK

学习一个字符集，一般知道英文和中文是如何利用当前的字符集进行存储的就可以了

#### 英文

gbk中英文的存储和ascii码表的存储是一样的，兼容ASCII字符集。

![image-20260206160702930](Images/image-20260206160702930.png)

#### 中文

存储规则

- 汉字两个字节存储
  - 第一个字节称为：高位字节
  - 第二个字节称为：第一位字节
- 高位字节二进制一定以1开头，转成十进制之后是一个负数
  - 参考英文存储规则：英文一个字节存储，兼容ASCII，二进制前面补0。英文二进制一定是以0作为开头的
  - 底层的二进制文件也是通过这个规则来区分中文和英文的

读取

在存储的时候GBK汉字规则是没有任何处理，直接存储的二进制

在读取的时候也直接转化就可以了

![image-20260206163025223](Images/image-20260206163025223.png)



小结

![image-20260206163425991](Images/image-20260206163425991.png)

### 6.5 Unicode

中国有自己的字符集：GBK，那么其他国家也会相应的字符集，这不利于发展。

由此推出了unicode万国码。

介绍：

![image-20260206163854392](Images/image-20260206163854392.png)



unicode也兼容ascii码表，但是在存储英文的时候有很多编码规则

UTF：Unicode Transfer Format。把unicode里面的数字进行转换格式化的一种方式

1、UTF-16编码规则：用2～4个字节保存

​	在这种编码方式当中，最常用的就是转成16个bit位

2、UTF-32编码规则：(无论英文中文)固定使用4个字节保存

​	也就是固定使用32个bit位

3、<span style="color:red;">UTF-8编码规则：用1～4个字节保存</span>

​	针对于unicode字符集的一种可变长度字符编码

​	这种在实际开发中最为常见

​	用几个字节保存的规则：

​		a、如果是ASCII里面的英文字母：统一用1个字节保存

​		b、拉丁文、希腊文等等：统一用2个字节保存

​		c、中日韩、东南亚、中东文字：统一用3个字节保存

​		d、其他语言：统一用4个字节保存

![image-20260209143242904](Images/image-20260209143242904.png)

​	编码的规则

​	1、如果是一个字节的：

​		前面补0就可以了

​	2、如果是二个字节的：

​		参考3

​	3、如果是三个字节的：

​		左边第一个字节前面要加1110，中间第二个字节要加10，右边第三个字节要加10

​		剩余的xxxx就使用unicode当中查询到数字的二进制进行填补

​	4、如果是四个字节的：

​		参考3

![image-20260209143800295](Images/image-20260209143800295.png)

#### 英文

因为所有的字符集都会兼容ASCII码表，根据当前字符集的编码规则进行存储英文就行了

![image-20260209143954188](Images/image-20260209143954188.png)

#### 中文

比如汉这个字，转成二进制如下图所示

![image-20260209144108963](Images/image-20260209144108963.png)

根据utf-8编码规则可知：第一个字节需要1110开头，第二个字节和第三个字节需要10开头，剩余的位置使用对应的二进制进行填充

那么结果如下图所示

红色的是utf-8编码规定需要添加的

黑色的是用其二进制进行填补

![image-20260209144255882](Images/image-20260209144255882.png)

****

也就能得到一个结论

在utf-8的编码规则下：

​	英文用一个字节；

​	中文用三个字节，且第一个字节的首位一定是1

![image-20260209144758047](Images/image-20260209144758047.png)



## 7.乱码

### 7.1 为什么会有乱码

原因一：读取数据时未读完整个汉字

原因二：编码和解码时的方式不统一

****

此时用字节流（一次读取一个字节）读取

![image-20260209150840326](Images/image-20260209150840326.png)

前两个字节读取的没有问题，当到第三个字节的时候就会出现问题了

第三个字节解码变成十进制的-28，字符集中没有对应的数据，操作系统可能就会显示方框或者问号

此时就出现了乱码

![image-20260209151021751](Images/image-20260209151021751.png)

****

比如存储一个字：汉

先通过utf-8来存储汉字

![image-20260209151426162](Images/image-20260209151426162.png)

当编码和解码的方式是一样的时候，这个就没有问题

解码的时候把添加的二进制去掉就可以得到正确的二进制

![image-20260209151529372](Images/image-20260209151529372.png)

如果使用不同的解码方式来解码，那么就会出现乱码

![image-20260209151650471](Images/image-20260209151650471.png)

### 7.2 如何不产生乱码

1、不要用字节流读取文本文件

2、编码解码时使用同一个码表，同一个编码方式



### 扩展问题

疑问:字节流读取中文会乱码，但是为什么拷贝不会乱码呢？

在拷贝的时候，数据并没有丢失。

只需要在目的地打开该文本的时候，所使用的<span style="color:red;">字符集</span>和<span style="color:red;">编码方式</span>与数据源的<span style="color:red;">保持一致</span>这样就不会出现乱码了

![image-20260209152153146](Images/image-20260209152153146.png)



## 8.Java中编码和解码

- Java中编码的方法：String类中的方法
  - `public byte[] getBytes()`
    - 使用默认方式进行编码
      - idea中默认使用utf-8编码方式
      - eclipse默认使用gbk
  - `public byte[] getBytes(String charsetName)`
    - 使用制定方式进行编码
- Java中解码的方法：String类中的构造方法（相当于解码的时候new一个字符串就好了）
  - `String(byte[] bytes)`
    - 使用默认方式进行解码
  - `String(byte[] bytes, String charsetName)`
    - 使用制定方式进行解码



## 9.字符流

字符流的底层其实就是字节流

字符流 = 字节流 + 字符集

特点

​	输入流：一次读一个字节，遇到中文时，一次读多个字节

​	输出流：底层会把数据按照指定的编码方式进行编码，变成字节再写到文件中

使用场景

​	对于纯文本文件进行读写操作

****

当使用字节流读取文本文件时，可能会有一个小问题。就是遇到中文字符时，可能不会显示完整的字符，那是因为一个中文字符可能占用多个字节存储。所以Java提供一些字符流类，以字符为单位读写数据，专门用于处理文本文件。



### 9.1 字符输入流(Reader)

`java.io.Reader`抽象类是表示用于读取字符流的所有类的超类，可以读取字符信息到内存中。它定义了字符输入流的基本共性功能方法。

- `public void close()` ：关闭此流并释放与此流相关联的任何系统资源。    
- `public int read()`： 从输入流读取一个字符。 
- `public int read(char[] cbuf)`： 从输入流中读取一些字符，并将它们存储到字符数组 cbuf中 。

#### 9.1.1 FileReader

`java.io.FileReader `类是读取字符文件的便利类。构造时使用系统默认的字符编码和默认字节缓冲区。

> 小贴士：
>
> 1. 字符编码：字节与字符的对应规则。Windows系统的中文编码默认是GBK编码表。
>
>    idea中UTF-8
>
> 2. 字节缓冲区：一个字节数组，用来临时存储字节数据。

****

使用方法也是三步

​	创建字符输入流对象

​		读取文件不存在则直接报错

​	读取数据

​	释放资源

##### 构造方法

- `public FileReader(File file)`
  - 创建字符输入流关联本地文件
- `public FileReader(String pathname)`
  - 创建字符输入流关联本地文件

##### 成员方法（读）

- `public int read()`
  - 读取数据，读到末尾返回-1
- `public int read(char[] buffer)`
  - 读取多个数据，读到末尾返回-1

read()细节：

1. 按字节进行读取，遇到中文，一次读多个字节，读取后解码，返回一个整数
2. 读到文件末尾了，read方法返回-1
3. 在读取之后，方法的底层还会进行解码并转成十进制，最终把这个十进制的数据作为返回值
   1. 这个十进制数据也表示在字符集上的数字
      1. 如果是英文：比如文件中'a'二进制数据0110 0001，使用read方法读取后解码并转成十进制97
      2. 如果是中文：比如文件里面的'汉'二进制数据11100110 10110001 10001001，使用read方法读取后解码并转成十进制27721
         1. 当如果是中文汉字的时候，想看到中文汉字的话，就把解码后的十进制数据再进行强转(char)(xxx)就好了

read(char[] buffer)细节：

1. 和空参的read()相比，该方法把读取数据、解码、强转三步合并在一起了，把强转之后的字符放到数组当中了
2. 其做的方法就是：read()+强制类型转换



### 9.2 字符输出流(Writer)

`java.io.Writer `抽象类是表示用于写出字符流的所有类的超类，将指定的字符信息写出到目的地。它定义了字节输出流的基本共性功能方法。

- `void write(int c)` 写入单个字符。
- `void write(char[] cbuf) `写入字符数组。 
- `abstract  void write(char[] cbuf, int off, int len) `写入字符数组的某一部分,off数组的开始索引,len写的字符个数。 
- `void write(String str) `写入字符串。 
- `void write(String str, int off, int len)` 写入字符串的某一部分,off字符串的开始索引,len写的字符个数。
- `void flush() `刷新该流的缓冲。  
  - 经过后续写IO的练习，<span style="color:red;">缓冲流一旦写完了就一定要刷新！！！</span>

- `void close()` 关闭此流，但要先刷新它。 

#### 9.2.1 FileWriter

`java.io.FileWriter `类是写出字符到文件的便利类。构造时使用系统默认的字符编码和默认字节缓冲区。

****

使用方法同样是三步

​	创建字符输出流对象

​	写数据

​	释放资源

##### 构造方法

- `public FileWriter(File file)`
  - 创建字符输出流关联本地文件
- `public FileWriter(String pathname)`
  - 创建字符输出流关联本地文件

##### 构造方法（追加续写）

- `public FileWriter(File file, boolean append)`
  - 创建字符输出流关联本地文件，续写
- `public FileWriter(String pathname, boolean append)`
  - 创建字符输出流关联本地文件，续写

构造方法细节：

1. 参数是字符串表示的路径或者File对象都是可以的
2. 如果文件不存在会创建一个新的文件，但是要保证父级路径是存在的
3. 如果文件已经存在，则会清空文件，如果不想清空可以打开续写开关

##### 成员方法

- `void write(int c)`
  - 写出一个字符
  - 和字节流需要区分开
    - 字节流只能操作一个字节，如果超过一个字节的数据就会乱码
- `void write(String str)`
  - 写出一个字符串（此方法最常用）
- `void write(String str, int off, int len)`
  - 写出一个字符串的一部分
- `void write(char[] cbuf)`
  - 写出一个字符数组
- `void write(char[] cbuf, int off, int len)`
  - 写出字符数组的一部分

写数据细节：

1. 如果write方法的参数是整数，但是实际上写到本地文件中的是整数在字符集上对应的字符



### 9.3 字符流(输入)原理解析

在创建FileReader对象的时候，不仅让数据源和内存建立了通道

在底层中还创建了一个**长度为8192**的字节数组（该字节数组也被称为缓冲区）

![image-20260303095857293](Images/image-20260303095857293.png)

通过下图中的代码进行读取

ch变量是没有赋值的

在第一次读取的时候：每次读取的时候，首先会去判断缓冲区中，是否有数据可以被读取。这里是第一次读取，缓冲区内肯定没有数据，如果没有它会从文件中读取数据，尽可能装满缓冲区。

所以现在会把“a我”这四个字节放到缓冲区中，这样每次都会从缓冲区中读取数据，这样效率更高，能减少频繁的到硬盘当中读取数据的这个过程（也就是缓冲区就是为了提高效率的）。

![image-20260303100809805](Images/image-20260303100809805.png)

在第一次读取的时候，英文是一个字节存储，那么就会读取到a，存入到变量ch中就是97，打印的时候强转成char类型的，那么打印的就是a。

无论第几次读取数据，都会先判断缓冲区当中是否有数据，没有就从文件中读取数据并尽可能装满缓冲区/有就直接冲缓冲区读取数据。

第二次读取的时候，发现是个中文，中文是用三个字节存储的，所以这里会一次性读取三个字节，并按照utf-8的形式进行解码转成十进制25105，再赋值给ch变量，打印就是汉字“我”。

![image-20260303115422455](Images/image-20260303115422455.png)

第三次读取的时候，**此时缓冲区已经没有东西了，会再次从文件当中去获取数据**，发现文件中也没有剩余数据了，此时就read方法就会返回-1，然后赋值给ch变量。

![image-20260303133926444](Images/image-20260303133926444.png)

小结

当我们在创建字符流对象的时候，在底层会关联文件，而且会创建一个缓冲区（字节流没有缓冲区）

读取对象的时候则分两种情况，一种是缓冲区有数据，另一种是缓冲区没数据

![image-20260303144215025](Images/image-20260303144215025.png)

****

在demo中，能够看到bb就是缓冲区（长度为8192的字节数组），且此时缓冲区内是没有数据，全部为0

![image-20260304161259869](Images/image-20260304161259869.png)

当读取所在文件中的数据：“ab我”的时候，就能看到刚好只有五个字节全部放到缓冲区了

![image-20260304161438789](Images/image-20260304161438789.png)

utf-8编码规则，中文是三个字节，能够在b3看到就是一次性读取三个字节。当文件中没有数据且缓冲区也没有数据的时候，空参read方法就会返回-1

![image-20260304161935761](Images/image-20260304161935761.png)

****

如果一次性读取的大小超出了8192，那么就会看到，第8193次read的时候，会把剩余的数据读取到缓冲区中并覆盖其剩余数据数量的数据

下面文件中有8192个a+bcdefgh

![image-20260304163008099](Images/image-20260304163008099.png)

****

如果是如下图所示的情况

文件中的数据会被FileWriter清空，但是缓冲区的数据没有，所以只能读取到缓冲区的数据，剩余的数据就没办法读取了

![image-20260304164108240](Images/image-20260304164108240.png)



### 9.4 字符流(输出)原理解析

FileWriter也和FileReader类似，也有一个缓冲区

但是和字节流不一样的地方是：<span style="color:red;">字节流是直接写到目的地（文件中）的</span>；而<span style="color:red;">字符流不一样，字符流是有缓冲区的，会先把数据写到缓冲区中</span>，再写到文件中

![image-20260304164535976](Images/image-20260304164535976.png)

有三种情况会把缓冲区的数据写到文件中

情况一：缓冲区写满了，就会自动把数据写到文件中

情况二：手动刷新。代码中调用flush方法，此时不管缓冲区有多少数据都会全部写到文件中

情况三：关流。代码中调用了close方法，也会把缓冲区的数据写到文件中

![image-20260304164843288](Images/image-20260304164843288.png)

但是情况二和情况三中使用到的两个方法是不一样的。

flush方法刷新之后，还可以继续忘文件中写出数据

而close方法关流之后，无法再往文件中写出数据了

![image-20260304170702318](Images/image-20260304170702318.png)



## 10.字节流和字符流的使用场景

- 字节流
  - 拷贝任意类型的文件
- 字符流
  - 读取纯文本文件中的数据
  - 往纯文本文件中写出数据



## 11.缓冲流

能够高效读写的缓冲流，能够转换编码的转换流，能够持久化存储对象的序列化流等等。这些功能更为强大的流，都是在基本的流对象基础之上创建而来的，就像穿上铠甲的武士一样，相当于是对基本流对象的一种增强。

![image-20260311153006567](Images/image-20260311153006567.png)

其中字符流已经有缓冲区了，提高的效率不是很明显，但是字符缓冲流中会有两个非常好用的方法

### 11.1 体系

![image-20260313102409274](Images/image-20260313102409274.png)

概述：

缓冲流,也叫高效流，是对4个基本的`FileXxx` 流的增强，所以也是4个流，按照数据类型分类：

* **字节缓冲流**：`BufferedInputStream`，`BufferedOutputStream` 
* **字符缓冲流**：`BufferedReader`，`BufferedWriter`

缓冲流的基本原理，是在创建流对象时，会创建一个内置的默认大小的缓冲区数组，通过缓冲区读写，减少系统IO次数，从而提高读写的效率。

### 11.2 字节缓冲流

字节缓冲流原理：底层自带了长度为8192的缓冲区提高性能

这个缓冲区是8192的<span style="color:red;">字节</span>数组（与字符缓冲流不同，需注意区分）

#### 11.2.1 构造方法

- `public BufferedInputStream(InputStream is)`
  - 把基本流包装成高级流，提高读取数据的性能
  - `public BufferedInputStream(InputStream is, int size)`
    - 这里的size是指缓冲区大小，可手动设定缓冲区大小
- `public BufferedOutputStream(OutputStream os)`
  - 把基本流包装成高级流，提高写出数据的性能
  - `public BufferedOutputStream(OutputStream os, int size)`
    - 这里的size是指缓冲区大小，可手动设定缓冲区大小
- 这两个方法都仅仅是包装，真正干活的还是基本流:InputStream OutputStream
- 如何理解包装？[真正干活的还是基本流]

#### 11.2.2 疑问

1、输入流缓冲区在哪？

源码有个静态常量，定义了缓冲区的默认长度

![image-20260313112149688](Images/image-20260313112149688.png)

通过this方法再跟进能够看到缓冲区：buf = new byte[size]

![image-20260313112244053](Images/image-20260313112244053.png)

2、输出流缓冲区在哪？同理

![image-20260313113144999](Images/image-20260313113144999.png)

3、为什么关流不用关创建的基本流？

![image-20260313113304783](Images/image-20260313113304783.png)

jdk8中，会调用底层的close方法，但是此版本异常信息处理不完整

![image-20260313141540398](Images/image-20260313141540398.png)

视频中的jdk17版本，已经有了完善的异常处理机制

![image-20260313141724126](Images/image-20260313141724126.png)

#### 11.2.3 字节缓冲流提高效率的原理

通过下图，看看是如何提高效率的

![image-20260313143148966](Images/image-20260313143148966.png)

创建字节缓冲流对象中，还创建了基本流(FileInputStream)，表示真正从文件中读取数据的还是基本流。然后再把读取出来的数据交给缓冲输入流（准确来说是放到缓冲输入流的缓冲区当中）

写文件的时候也有基本流(FileOutputStream)，表明真正把数据从内存中写到文件的还是基本流。基本流会从缓冲输出流中的缓冲区读取8192长度的数组数据一次写到目的地中

![image-20260313144140207](Images/image-20260313144140207.png)

对象创建完毕之后，是如何读如何写的，为什么能提高效率

左边的缓冲区会一次性读取8192长度的数组数据，变量b就是负责将两个缓冲区的数据不断的倒手，把左边缓冲区的数据一个一个的放到右边的缓冲区当中，当右边的缓冲区填满之后，就会一次性写入8192长度的数组数据（如果这里变量b这个倒手载体变成数组bytes[1024]，也是一样的操作，只不过不是一个一个的放到右边缓冲区中，而是一次到手多个数据，到手的速度会更快）

当左边缓冲区的数据没有了，基本流就会再去文件中读取数据再放到缓冲区中，直到文件末尾

![image-20260313144451700](Images/image-20260313144451700.png)

其中蓝色框这一段的代码都是在内存中进行的，而内存的运算速度是非常快的，这个到手的时间可以几乎忽略不计

![image-20260313144829948](Images/image-20260313144829948.png)

<span style="color:red;">真正节约的是读和写的时候跟硬盘之间打交道的时间</span>。



### 11.3 字符缓冲流

字符缓冲流原理：底层自带了长度为8192的缓冲区提高性能

这个缓冲区是8192的<span style="color:red;">字符</span>数组（与字节缓冲流不同，需注意区分）

在Java中，一个字符底层中等于两个字节

所以其缓冲区的大小也可以说是8192*2的字节数组大小

![image-20260314141525750](Images/image-20260314141525750.png)

#### 11.3.1 构造方法

- `public BufferedReader(Reader r)`
  - 把基本流变成高级流
- `public BufferedWriter(Writer r)`
  - 把基本流变成高级流



#### 11.3.2 特有方法

- `public String readLine()`
  - 字符缓冲输入流特有方法
  - 读取一行数据，如果没有数据可读了，会返回null
  - 细节
    - 在读取的时候，一次读一整行，遇到回车换行结束
    - 但是该方法不会把回车换行读到内存中
    - 如果不手动换行，则所有数据都会在一行显示
    - 该方法是阻塞的，在没有读取到换行符或流结束前都会死等
- `public void newLine()`
  - 字符缓冲输出流特有方法
  - 跨平台换行（各操作系统的换行符不一致）
  - 一般和上述方法搭配使用，否则容易造成线程阻塞



总结

![image-20260314141814531](Images/image-20260314141814531.png)





## 12.转换流

### 12.1 体系

转换流属于字符流下的高级流

![image-20260318153029157](Images/image-20260318153029157.png)

### 12.2 概述

转换流：<span style="color:red;">是字符流和字节流直接的桥梁</span>。

****

InputStreamReader：把数据源的数据读取到内存中：创建转换流对象的时候，需要包装一个字节输入流的，包装完毕之后这个字节流就变成了字符流了，就可以拥有字符流的特性了（比如《读取数据不会乱码》、《可以根据字符集一次读取多个字节》）

​	InputStream就表示其的作用：把字节流变成字符流

​	Reader：表示其属于字符流

![image-20260318161516978](Images/image-20260318161516978.png)

****

OutputStreamWriter：把内存中的数据写入到目的地中：同样在创建转换流的时候需要包装字节输出流，而输出流是把字符流转换成字节流（因为目的地中实际存储的就是一个又一个的字节数据）

​	OutputStream同样表示其作用：把字符流转换成字节流

​	Writer：表示其属于字符流

![image-20260318162015854](Images/image-20260318162015854.png)

****

**转换流是字节与字符间的桥梁！**![](Images/2_zhuanhuan.jpg)



### 12.3 应用场景

#### 12.3.1 jdk11之前

1、指定字符集读写数据（<span style="color:red;">但在jdk11以后被淘汰了</span>）

##### 字符转换输入流

转换流`java.io.InputStreamReader`，是Reader的子类，是从字节流到字符流的桥梁。它读取字节，并使用指定的字符集将其解码为字符。它的字符集可以由名称指定，也可以接受平台的默认字符集。 

###### 构造方法

* `InputStreamReader(InputStream in)`: 创建一个使用默认字符集的字符流。 
* `InputStreamReader(InputStream in, String charsetName)`: 创建一个指定字符集的字符流。

构造举例，代码如下： 

```java
InputStreamReader isr = new InputStreamReader(new FileInputStream("in.txt"));
InputStreamReader isr2 = new InputStreamReader(new FileInputStream("in.txt") , "GBK");
```

示例代码：

```java
package com.company.demo;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;

public class ConvertStreamDemo1 {
    public static void main(String[] args) throws IOException {
        String path = "/Users/zy/SoftwareTemp/io_tmp/gbkfile.txt";
        // 1、创建转换流，文件是gbk，idea默认使用utf-8
        InputStreamReader isr = new InputStreamReader(new FileInputStream(path), "GBK");
        // 2、读取数据
        int ch;
        while ((ch = isr.read()) != -1){
            System.out.print((char) ch);
        }
        // 3、释放资源
        isr.close();
    }
}
```

##### 字符转换输出流

转换流`java.io.OutputStreamWriter` ，是Writer的子类，是从字符流到字节流的桥梁。使用指定的字符集将字符编码为字节。它的字符集可以由名称指定，也可以接受平台的默认字符集。 

###### 构造方法

- `OutputStreamWriter(OutputStream in)`: 创建一个使用默认字符集的字符流。 
- `OutputStreamWriter(OutputStream in, String charsetName)`: 创建一个指定字符集的字符流。

构造举例，代码如下： 

```java
OutputStreamWriter isr = new OutputStreamWriter(new FileOutputStream("out.txt"));
OutputStreamWriter isr2 = new OutputStreamWriter(new FileOutputStream("out.txt") , "GBK");
```

示例代码：

```java
package com.company.demo;

import java.io.*;

public class ConvertStreamDemo2 {
    public static void main(String[] args) throws IOException {
        String srcPath = "/Users/zy/SoftwareTemp/io_tmp/gbkfile.txt";
        String destPath = "/Users/zy/SoftwareTemp/io_tmp/a.txt";
        // 1、读
        InputStreamReader isr = new InputStreamReader(new FileInputStream(srcPath), "GBK");
        int ch;
        // 2、写
        // 不指定字符集默认就以unicode字符集的utf-8的编码规则写入
        OutputStreamWriter osw = new OutputStreamWriter(new FileOutputStream(destPath), "GBK");
        while ((ch = isr.read()) != -1){
            osw.write(ch);
        }

        // 3、释放资源
        osw.close();
        isr.close();
    }
}
```

![image-20260318172328260](Images/image-20260318172328260.png)

#### 12.3.2 jdk11及以后

2、字节流想要使用字符流中的方法

示例代码：这里本人使用的是jdk25

##### 读

```java
package com.company.demo;

import java.io.FileReader;
import java.io.IOException;
import java.nio.charset.Charset;

public class ConvertIODemo1 {
    static void main() throws IOException {
        String path = "/Users/zy/SoftwareTemp/io_tmp/gbkfile.txt";
        // jdk11及以后，FileReader有新的构造方法
        // 这个新的构造方法就能直接指定字符编码
        FileReader fr = new FileReader(path, Charset.forName("GBK"));
        // 2、读取数据
        int ch;
        while ((ch = fr.read()) != -1){
            System.out.print((char) ch);
        }
        // 3、释放资源
        fr.close();

    }
}
```

源码：

![image-20260318171450150](Images/image-20260318171450150.png)

##### 写

```java
package com.company.demo;

import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.nio.charset.Charset;

public class ConvertIODemo2 {
    static void main() throws IOException {
        String srcPath = "/Users/zy/SoftwareTemp/io_tmp/gbkfile.txt";
        String destPath = "/Users/zy/SoftwareTemp/io_tmp/a.txt";

        // 1、读
        FileReader fr = new FileReader(srcPath, Charset.forName("GBK"));
        int ch;
        // 2、写
        FileWriter fw = new FileWriter(destPath, Charset.forName("GBK"));
        while ((ch = fr.read()) != -1){
            fw.write(ch);
        }
        // 3、释放资源
        fw.close();
        fr.close();
    }
}
```

源码：

![image-20260318173225208](Images/image-20260318173225208.png)

### 12.4 总结

![image-20260318175548677](Images/image-20260318175548677.png)

## 13.序列化流

### 13.1 体系

![image-20260319102601648](Images/image-20260319102601648.png)

### 13.2 概述

序列化流：又称<span style="color:red;">对象操作输出流</span>，属于字节流。作用是：可以把Java中的对象写道本地文件中

把数据(Java对象)写到文件中时会有一个特点，我们是看不懂的

但是只需要通过《反序列化流》把数据能读取出来，读取的没错就可以了

****

Java 提供了一种对象**序列化**的机制。用一个字节序列可以表示一个对象，该字节序列包含该`对象的数据`、`对象的类型`和`对象中存储的属性`等信息。字节序列写出到文件之后，相当于文件中**持久保存**了一个对象的信息。 

反之，该字节序列还可以从文件中读取回来，重构对象，对它进行**反序列化**。`对象的数据`、`对象的类型`和`对象中存储的数据`信息，都可以用来在内存中创建对象。看图理解序列化： ![](Images/3_xuliehua.jpg)



### 13.3 序列化流

`java.io.ObjectOutputStream ` 类，将Java对象的原始数据类型写出到文件,实现对象的持久存储。

- 构造方法
  - `public ObjectOutputStream(OutputStream out)`
    - 把基本流包装成高级流
    - 创建一个指定OutputStream的ObjectOutputStream

- 成员方法
  - `public final void writeObject(Object obj)`
    - 把对象序列化（写出）到文件中去



序列化流的小细节

- 使用对象输出流将对象保存到文件时，会出现<span style="color:red;">java.io.NotSerializableException</span>异常。

  - ```java
    public class ObjectStreamDemo1 {
        public static void main(String[] args) throws IOException {
            String destPath = "/Users/zy/SoftwareTemp/io_tmp/aaa.txt";
            // 1、序列化流：又称对象操作输出流
            ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(destPath));
            // 2、输出
            Student s1 = new Student("zhangsan", 23);
            oos.writeObject(s1);
            // 3、释放资源
            oos.close();
        }
    }
    
    
    结果
    Exception in thread "main" java.io.NotSerializableException: com.company.objectstreamdemo.Student
    	at java.io.ObjectOutputStream.writeObject0(ObjectOutputStream.java:1184)
    	at java.io.ObjectOutputStream.writeObject(ObjectOutputStream.java:348)
    	at com.company.objectstreamdemo.ObjectStreamDemo1.main(ObjectStreamDemo1.java:14)
    
    JavaBean
    package com.company.objectstreamdemo;
    
    public class Student {
        private String name;
        private int age;
    
        public Student() {
        }
    
        public Student(String name, int age) {
            this.name = name;
            this.age = age;
        }
    
        public String getName() {
            return name;
        }
    
        public void setName(String name) {
            this.name = name;
        }
    
        public int getAge() {
            return age;
        }
    
        public void setAge(int age) {
            this.age = age;
        }
    
    }
    ```

  - 

- 解决方案：需要让Javabean类实现<span style="color:red;">Serializable接口</span>。

- Serializable接口里面是没有抽象方法的，这种接口被称之为：标记型接口

- 而一旦实现了这个接口，就表示当前的Javabean类可以被序列化

  - ```java
    package com.company.objectstreamdemo;
    
    import java.io.Serializable;
    
    /*
    * Serializable接口里面是没有抽象方法的，这种接口被称之为：标记型接口
    * 一旦实现了这个接口，就表示当前的Javabean类可以被序列化
    * 理解：
    *   一个物品的合格证，有了才合格，没有就不合格。
    * */
    public class Student implements Serializable {
        private String name;
        private int age;
    
        public Student() {
        }
    
        public Student(String name, int age) {
            this.name = name;
            this.age = age;
        }
    
        public String getName() {
            return name;
        }
    
        public void setName(String name) {
            this.name = name;
        }
    
        public int getAge() {
            return age;
        }
    
        public void setAge(int age) {
            this.age = age;
        }
    
    }
    ```

  - 

#### 序列化操作

1. 一个对象要想序列化，必须满足两个条件:

* 该类必须实现`java.io.Serializable ` 接口，`Serializable` 是一个标记接口，不实现此接口的类将不会使任何状态序列化或反序列化，会抛出`NotSerializableException` 。
* 该类的所有属性必须是可序列化的。如果有一个成员变量的值不需要可序列化的，则该属性必须注明是瞬态的，使用`transient` 关键字修饰。
  * 也就是某个成员变量不想序列化到本地的时候，需要用关键字transient来修饰，称为：<span style="color:red;">瞬态关键字</span>
  * 作用：该关键字标记的成员变量不参与序列化过程
  * 使用了瞬态关键字修饰之后，再反序列化则会显示类型的默认值


```java
public class Employee implements java.io.Serializable {
    public String name;
    public String address;
    public transient int age; // transient瞬态修饰成员,不会被序列化
    public void addressCheck() {
      	System.out.println("Address  check : " + name + " -- " + address);
    }
}
```

2.写出对象方法

* `public final void writeObject (Object obj)` : 将指定的对象写出。

```java
public class SerializeDemo{
   	public static void main(String [] args)   {
    	Employee e = new Employee();
    	e.name = "zhangsan";
    	e.address = "beiqinglu";
    	e.age = 20; 
    	try {
      		// 创建序列化流对象
          ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("employee.txt"));
        	// 写出对象
        	out.writeObject(e);
        	// 释放资源
        	out.close();
        	fileOut.close();
        	System.out.println("Serialized data is saved"); // 姓名，地址被序列化，年龄没有被序列化。
        } catch(IOException i)   {
            i.printStackTrace();
        }
   	}
}
输出结果：
Serialized data is saved
```



### 13.4 反序列化流

ObjectInputStream反序列化流，将之前使用ObjectOutputStream序列化的原始数据恢复为对象。 

反序列化流：可以把序列化到本地文件中的对象，读取到程序中来

- 构造方法
  - `public ObjectInputStream(InputStream in)`
    - 把基本流变成高级流
    - 创建一个指定InputStream的ObjectInputStream
- 成员方法
  - `public Object readObject()`
    - 把序列化到本地文件中的对象，读取到程序中来

示例代码：

```java
package com.company.objectstreamdemo;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.ObjectInputStream;

public class ObjectStreamDemo2 {
    public static void main(String[] args) throws IOException, ClassNotFoundException {
        String destPath = "/Users/zy/SoftwareTemp/io_tmp/aaa.txt";
        // 1、反序列化流，又称：对象操作输入流
        ObjectInputStream ois = new ObjectInputStream(new FileInputStream(destPath));
        // 2、写入
        Object obj = ois.readObject();
        System.out.println(obj);
        // 3、释放资源
        ois.close();
    }
}
```

这里读取到程序中的是Object类型，如果想要其原本类型可以直接做强转

`Student obj = (Student) ois.readObject();`。

#### 反序列化操作1

如果能找到一个对象的class文件，我们可以进行反序列化操作，调用`ObjectInputStream`读取对象的方法：

- `public final Object readObject ()` : 读取一个对象。

```java
public class DeserializeDemo {
   public static void main(String [] args)   {
        Employee e = null;
        try {		
             // 创建反序列化流
             FileInputStream fileIn = new FileInputStream("employee.txt");
             ObjectInputStream in = new ObjectInputStream(fileIn);
             // 读取一个对象
             e = (Employee) in.readObject();
             // 释放资源
             in.close();
             fileIn.close();
        }catch(IOException i) {
             // 捕获其他异常
             i.printStackTrace();
             return;
        }catch(ClassNotFoundException c)  {
        	// 捕获类找不到异常
             System.out.println("Employee class not found");
             c.printStackTrace();
             return;
        }
        // 无异常,直接打印输出
        System.out.println("Name: " + e.name);	// zhangsan
        System.out.println("Address: " + e.address); // beiqinglu
        System.out.println("age: " + e.age); // 0
    }
}
```

**对于JVM可以反序列化对象，它必须是能够找到class文件的类。如果找不到该类的class文件，则抛出一个 `ClassNotFoundException` 异常。**  

#### **反序列化操作2**

**另外，当JVM反序列化对象时，能找到class文件，但是class文件在序列化对象之后发生了修改，那么反序列化操作也会失败，抛出一个<span style="color:red;">InvalidClassException</span>异常。**发生这个异常的原因如下：

* 该类的序列版本号与从流中读取的类描述符的版本号不匹配 
* 该类包含未知数据类型 
* 该类没有可访问的无参数构造方法 

`Serializable` 接口给需要序列化的类，提供了一个序列版本号。`serialVersionUID` 该版本号的目的在于验证序列化的对象和对应类是否版本匹配。

```java
public class Employee implements java.io.Serializable {
     // 加入序列版本号
     private static final long serialVersionUID = 1L;
     public String name;
     public String address;
     // 添加新的属性 ,重新编译, 可以反序列化,该属性赋为默认值.
     public int eid; 

     public void addressCheck() {
         System.out.println("Address  check : " + name + " -- " + address);
     }
}
```



`InvalidClassException`异常解决思路

1、当一个Javabean类实现Serializable标记型接口，就表明这个类的对象是可被序列化的

然后Java的底层会根据这个类的成员变量、静态变量、构造方法、成员方法等这个类的所有内容进行计算，会计算出一个long类型的序列号(或者理解为Javabean的版本号)

当我们创建了一个对象之后，这个对象里面就包含了这个序列号。当对其序列化操作（写到本地文件中）时，也会把序列号写到文件中

![image-20260319163852702](Images/image-20260319163852702.png)

2、写入本地文件之后，此时如果修改了Javabean类，那么Java底层会重新计算出一个序列号

![image-20260319163915657](Images/image-20260319163915657.png)

3、修改完Javabean之后，再使用反序列化操作把已经存入本地文件中的数据读取到内存（程序）中之后，会发现两个序列号不一致，就会报异常

![image-20260319163934526](Images/image-20260319163934526.png)

原因很明显：文件中的序列号，跟Javabean的序列号不匹配

解决方案就是：固定Javabean这个序列号（版本号）

在定义Javabean类的时候，手动把这个版本号先定义出来（手动定义之后，Java底层就不会计算了），而版本号定义也是有要求的

​	使用private修饰，私有化

​	也不会对版本号提供get和set方法

​	使用static修饰，表明其属于这个Javabean类的

​	使用final修饰，表明版本号的值在定义之后不会再发生变化

​	使用long数据类型，int数据类型取值范围不够

​	版本号的变量名固定：serialVersionUID

![image-20260319164657186](Images/image-20260319164657186.png)

### 序列化流和反序列化流的细节总结

先写（序列化操作）再读（反序列化操作）

![image-20260319170848164](Images/image-20260319170848164.png)

## 14.打印流

### 14.1 体系

![image-20260321095416688](Images/image-20260321095416688.png)

从体系图可以看出来，打印流只能写，不能读

### 14.2 概述

平时我们在控制台打印输出，是调用`print`方法和`println`方法完成的，这两个方法都来自于`java.io.PrintStream`类，该类能够方便地打印各种数据类型的值，是一种便捷的输出方式。

- 分类
  - 打印流一般是指：PrintStream、PrintWriter两个类
- 特点
  - 打印流只操作文件目的地，不操作数据源
  - <span style="color:red;">特有的写出方法</span>可以实现，数据原样写出
    - 例如：打印：97	文件中：97
    - 例如：打印：true。    文件中：true
  - <span style="color:red;">特有的写出方法</span>，可以实现自动刷新，自动换行
    - 也就是打印一次数据 = 写出 + 换行 + 刷新

### 14.3 字节打印流

#### 构造方法

<span style="color:red;">关注第一个和第二个构造即可</span>

- `public PrintStream(OutputStream/File/String)`
  - 关联字节输出流/文件/文件路径
  - 如果使用File/String这两个参数，该方法在底层还是会根据我们传递的参数帮我们去创建一个字节流的基本流
- `public PrintStream(String fileName, Charset charset)`
  - 指定字符编码
- `public PrintStream(OutputStream out, boolean autoFlush)`
  - 自动刷新
  - 但是值得注意的是：字节流底层没有缓冲区，开不开自动刷新都一样
- `public PrintStream(OutputStream out, boolean autoFlush, String encoding)`
  - 指定字符编码且自动刷新
  - 该方法就是把第二个和第三个合在一起了
  - 需要注意是2、4是jdk10出现的

#### 成员方法

- `public void write(int b)`
  - 常规方法：规则跟之前一样，将指定的字节写出
- `public void println(Xxx xx)`
  - 特有方法：打印任意数据，自动刷新，自动换行，数据原样写出
- `public void print(Xxx xx)`
  - 特有方法：打印任意数据，不换行，数据原样写出
- `public void printf(String format, Object...args)`
  - 特有方法：带有占位符的打印语句，不换行，数据原样写出



#### 占位符

```java
package com.company;

import java.io.FileNotFoundException;
import java.io.PrintStream;
import java.util.Date;

public class Placeholder {
    public static void main(String[] args) throws FileNotFoundException {
        PrintStream ps = new PrintStream("a.txt");

        //% n表示换行
        ps.printf("我叫%s %n", "阿玮");
        ps.printf("%s喜欢%s %n", "阿珍", "阿强");
        ps.printf("字母H的大写：%c %n", 'H');
        ps.printf("8>3的结果是：%b %n", 8 > 3);
        ps.printf("100的一半是：%d %n", 100 / 2);
        ps.printf("100的16进制数是：%x %n", 100);
        ps.printf("100的8进制数是：%o %n", 100);
        ps.printf("50元的书打8.5折扣是：%f元%n", 50 * 0.85);
        ps.printf("计算的结果转16进制：%a %n", 50 * 0.85);
        ps.printf("计算的结果转科学计数法表示：%e %n", 50 * 0.85);
        ps.printf("计算的结果转成指数和浮点数，结果的长度较短的是：%g %n", 50 * 0.85);
        ps.printf("带有百分号的符号表示法，以百分之85为例：%d%% %n", 85);
        ps.println("---------------------");

        double num1 = 1.0;
        ps.printf("num: %.4g %n", num1);
        ps.printf("num: %.5g %n", num1);
        ps.printf("num: %.6g %n", num1);

        float num2 = 1.0F;
        ps.printf("num: %.4f %n", num2);
        ps.printf("num: %.5f %n", num2);
        ps.printf("num: %.6f %n", num2);
        ps.println("---------------------");

        ps.printf("数字前面带有0的表示方式：%03d %n", 7);
        ps.printf("数字前面带有0的表示方式：%04d %n", 7);
        ps.printf("数字前面带有空格的表示方式：% 8d %n", 7);
        ps.printf("整数分组的效果是：%,d %n", 9989997);
        ps.println("---------------------");

        //最终结果是10位，小数点后面是5位，不够在前面补空格，补满10位
        //如果实际数字小数点后面过长，但是只规定两位，会四舍五入
        //如果整数部分过长，超出规定的总长度，会以实际为准
        ps.printf("一本书的价格是：%2.5f元%n", 49.8);
        ps.printf("%(f%n", -76.04);

        //%f，默认小数点后面7位，
        //<，表示采取跟前面一样的内容
        ps.printf("%f和%3.2f %n", 86.04, 1.789651);
        ps.printf("%f和%<3.2f %n", 86.04, 1.789651);
        ps.println("---------------------");

        Date date = new Date();
        // %t 表示时间，但是不能单独出现，要指定时间的格式
        // %tc 周二 12月 06 22:08:40 CST 2022
        // %tD 斜线隔开
        // %tF 冒号隔开（12小时制）
        // %tr 冒号隔开（24小时制）
        // %tT 冒号隔开（24小时制，带时分秒）
        ps.printf("全部日期和时间信息：%tc %n", date);
        ps.printf("月/日/年格式：%tD %n", date);
        ps.printf("年-月-日格式：%tF %n", date);
        ps.printf("HH:MM:SS PM格式(12时制)：%tr %n", date);
        ps.printf("HH:MM格式(24时制)：%tR %n", date);
        ps.printf("HH:MM:SS格式(24时制)：%tT %n", date);

        System.out.println("---------------------");
        ps.printf("星期的简称：%ta %n", date);
        ps.printf("星期的全称：%tA %n", date);
        ps.printf("英文月份简称：%tb %n", date);
        ps.printf("英文月份全称：%tB %n", date);
        ps.printf("年的前两位数字(不足两位前面补0)：%tC %n", date);
        ps.printf("年的后两位数字(不足两位前面补0)：%ty %n", date);
        ps.printf("一年中的第几天：%tj %n", date);
        ps.printf("两位数字的月份(不足两位前面补0)：%tm %n", date);
        ps.printf("两位数字的日(不足两位前面补0)：%td %n", date);
        ps.printf("月份的日(前面不补0)：%te  %n", date);

        System.out.println("---------------------");
        ps.printf("两位数字24时制的小时(不足2位前面补0):%tH %n", date);
        ps.printf("两位数字12时制的小时(不足2位前面补0):%tI %n", date);
        ps.printf("两位数字24时制的小时(前面不补0):%tk %n", date);
        ps.printf("两位数字12时制的小时(前面不补0):%tl %n", date);
        ps.printf("两位数字的分钟(不足2位前面补0):%tM %n", date);
        ps.printf("两位数字的秒(不足2位前面补0):%tS %n", date);
        ps.printf("三位数字的毫秒(不足3位前面补0):%tL %n", date);
        ps.printf("九位数字的毫秒数(不足9位前面补0):%tN %n", date);
        ps.printf("小写字母的上午或下午标记(英)：%tp %n", date);
        ps.printf("小写字母的上午或下午标记(中)：%tp %n", date);
        ps.printf("相对于GMT的偏移量:%tz %n", date);
        ps.printf("时区缩写字符串:%tZ%n", date);
        ps.printf("1970-1-1 00:00:00 到现在所经过的秒数：%ts %n", date);
        ps.printf("1970-1-1 00:00:00 到现在所经过的毫秒数：%tQ %n", date);

        ps.close();
    }
}
```





### 14.4 字符打印流

相比字节流，字符流底层有缓冲区，所以自动刷新的参数就有作用了：想要自动刷新就需要开启

​	且相比字节流，字符打印流效率更高，因为有缓冲区

#### 构造方法

<span style="color:red;">关注第一个和第二个构造即可</span>

- `public PrintWriter(Writer/File/String)`
  - 关联字节输出流/文件/文件路径
  - 如果使用File/String这两个参数，该方法在底层还是会根据我们传递的参数帮我们去创建一个字节流的基本流
- `public PrintWriter(String fileName, Charset charset)`
  - 指定字符编码
- `public PrintWriter(Writer w/OutputStream out, boolean autoFlush)`
  - 自动刷新
  - 但是值得注意的是：字节流底层没有缓冲区，开不开自动刷新都一样
- `public PrintWriter(Writer w/OutputStream out, boolean autoFlush, String encoding)`
  - 指定字符编码且自动刷新
  - 该方法就是把第二个和第三个合在一起了
  - 需要注意是2、4是jdk10出现的



#### 成员方法

- `public void write(int b)`
  - 常规方法：规则跟之前一样，将指定的字节写出
- `public void println(Xxx xx)`
  - 特有方法：打印任意数据，自动刷新，自动换行，数据原样写出
- `public void print(Xxx xx)`
  - 特有方法：打印任意数据，不换行，数据原样写出
- `public void printf(String format, Object...args)`
  - 特有方法：带有占位符的打印语句，不换行，数据原样写出



### 14.5 打印流和输出语句

输出语句：`System.out.println`

查看输出语句源码，能够看到静态变量out，且是打印流类型的

所以：System.out 相当于获取的就是一个打印流的对象。但是这个对象不需要我们自己创建，而是当虚拟机启动之后，由虚拟机自己创建

这个打印流默认指向了控制台，而不是文件。

这个打印流也是特殊的打印流，是系统中的标准输出流，且这个流不能关闭，在系统中是唯一的

这个打印流也做了三件事：打印任意数据，自动刷新，自动换行

![image-20260321114359357](Images/image-20260321114359357.png)

示例代码：

```java
package com.company.demo;

import java.io.PrintStream;

public class PrintStreamAndSystem {
    public static void main(String[] args) {
        // 先获取打印流的对象
        PrintStream ps = System.out;
        // 再调用方法打印
        ps.println("123");
    }
}
```

但是我们在日常使用中不会这样写，不会再去定义一个变量

而是通过链式编程来书写的

这个流不能关闭，如果关闭则就无法使用打印了

![image-20260321115523958](Images/image-20260321115523958.png)

所以能够看出<span style="color:red;">我们平时的输出语句其实就是一个打印流</span>。



### 总结

![image-20260321115806221](Images/image-20260321115806221.png)



## 15.压缩流

### 15.1 体系

![image-20260321143011232](Images/image-20260321143011232.png)



### 15.2 解压缩流

这里的压缩包需要以zip结尾

在Java中，压缩包里的每一个文件都是ZipEntry对象

所以解压的本质：就是把每一个ZipEntry对象按照层级拷贝到本地另一个文件夹中

- ZipInputStream构造方法
  - `public ZipInputStream(InputStream in)`
- ZipInputStream成员方法
  - `public ZipEntry getNextEntry()`
    - 获取文件/文件夹的zipEntry对象
- ZipEntry下的成员方法
  - `public boolean isDirectory()`
    - 判断是否为文件夹
  - `public String toString()`
    - 获取文件名

代码：

理解的核心就是拿到zipEntry对象，并不断的操作它

```java
package com.company.zipstreamdemo;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.zip.ZipEntry;
import java.util.zip.ZipInputStream;

public class ZipStreamDemo1 {
    public static void main(String[] args) throws IOException {
        String zipPath = "/Users/zy/SoftwareTemp/io_tmp/dirctoryForZip.zip";
        String zipDestPath = "/Users/zy/SoftwareTemp/io_tmp";

        // 1、创建解压缩对象和目的地对象
        File srcFile = new File(zipPath);
        File destFile = new File(zipDestPath);

        // 2、创建一个解压缩方法
        unzip(srcFile, destFile);

    }

    /*
    * 解压缩的方法
    *   参数一：表示要解压缩的文件
    *   参数二：解压后文件存放的目录
    * */
    private static void unzip(File srcFile, File destFile) throws IOException {
        /*解压缩的本质：把每一个ZipEntry对象按照层级拷贝到本地另一个文件夹中*/
        // 创建解压缩流关联压缩包
        ZipInputStream zis = new ZipInputStream(new FileInputStream(srcFile));
        // 表示压缩包中的一个zipEntry对象
        ZipEntry zipEntry;
        // 获取压缩包中的每一个ZipEntry对象
        while ((zipEntry = zis.getNextEntry()) != null){
            System.out.println(zipEntry);
            // 获取到zipEntry对象后，判断是否为文件夹
            if (zipEntry.isDirectory()){
                // 文件夹：需要在目的地创建一个同样的文件
                File file = new File(destFile, zipEntry.toString());
                file.mkdirs();
            }else {
                // 文件：需要读取到压缩包中的文件，并把它存放到目的地文件夹中（且需按照层级目录进行存放）
                FileOutputStream fos = new FileOutputStream(new File(destFile, zipEntry.toString()));
                // 拷贝文件中的数据
                int b;
                while ((b = zis.read()) != -1){
                    // 将数据写入到目的地文件中
                    fos.write(b);
                }
                fos.close();
                // 表示在压缩包中的一个文件处理完毕了
                zis.closeEntry();
            }
        }
        zis.close();

    }
}
```



### 15.3 压缩流

和解压缩类似。在Java中压缩包中的每一个文件或文件夹都是一个ZipEntry对象

压缩的本质：就是把每一个（文件/文件夹）看成ZipEntry对象放到压缩包中

- ZipOutputStream构造方法
  - `public ZipOutputStream(OutputStream out)`
- ZipOutputStream成员方法
  - `public void putNextEntry(ZipEntry e)`
    - 把ZipEntry对象放到压缩包中
  - `public void write()`
    - 同FileOutputStream

#### 压缩单个文件的代码：

```java
package com.company.zipstreamdemo;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

public class ZipStreamDemo2 {
    public static void main(String[] args) throws IOException {
        String srcPath = "/Users/zy/SoftwareTemp/io_tmp/占位符.txt";
        String destPath = "/Users/zy/SoftwareTemp/io_tmp";

        // 1、创建需要进行压缩文件的对象
        File srcFile = new File(srcPath);
        // 2、创建压缩包存放的目的地
        File destFile = new File(destPath);
        // 3、创建一个方法来进行压缩
        toZip(srcFile, destFile);
    }

    /*
    * 压缩的方法
    *   参数一：表示需要压缩的文件
    *   参数二：表示压缩包的位置
    * */
    private static void toZip(File srcFile, File destFile) throws IOException {
        // 4、创建压缩流的对象
        ZipOutputStream zos = new ZipOutputStream(new FileOutputStream(new File(destFile, "test_a.zip")));
        // 5、获取ZipEntry对象，表示压缩包里面的每一个文件和文件夹
        //  参数就是要压缩文件在压缩包中的名字
      	//  也表示压缩包中的路径，如"aaa/abc/bc.txt"
        ZipEntry zipEntry = new ZipEntry("占位符1.txt");
        // 6、把ZipEntry对象放到压缩包中
        zos.putNextEntry(zipEntry);
        // 7、把文件中的数据拷贝到压缩包中
        FileInputStream fis = new FileInputStream(srcFile);
        int b;
        while((b = fis.read()) != -1){
            zos.write(b);
        }
        // 8、释放资源
        zos.closeEntry();
        zos.close();
    }
}
```



#### 压缩整个文件夹的代码：重难点

```java
package com.company.zipstreamdemo;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

public class ZipStreamDemo3 {
    public static void main(String[] args) throws IOException {
        String srcPath = "/Users/zy/SoftwareTemp/io_tmp/test_dir";

        // 1、创建压缩的File对象
        File srcFile = new File(srcPath);
        // 2、创建压缩包父级路径的File对象
        File destParent = srcFile.getParentFile();
        // 3、创建压缩包的File对象
        File destFile = new File(destParent, srcFile.getName() + ".zip");
        // 4、创建压缩流对象关联压缩包
        ZipOutputStream zos = new ZipOutputStream(new FileOutputStream(destFile));
        // 5、获取压缩包中的每一个文件（ZipEntry对象），再放入到压缩包中
        // 此步非常关键，需要理解第三个参数为什么这样写
        toZip(srcFile, zos, srcFile.getName());
        // 6、释放资源
        zos.close();
    }

    /*
     * 压缩整个文件夹
     *   参数一：表示要压缩的整个文件夹
     *   参数二：压缩流
     *   参数三：压缩包内部的路径
     * */
    private static void toZip(File srcFile, ZipOutputStream zos, String name) throws IOException {
        // 1、进入到src中，获取src中的文件或文件夹
        File[] files = srcFile.listFiles();
        // 2、便利数组
        for (File file : files) {
            // 判断file是文件还是文件夹
            if (file.isFile()) {
                // 文件：需要把文件拷贝到压缩包中，包括其数据
                // 参考单个文件压缩的步骤
                // 1、获取文件的ZipEntry对象
                //  参数：表示该文件在压缩包内部中的路径
                //  回到第五步中，思考第三个参数的含义
                ZipEntry entry = new ZipEntry(name + "/" + file.getName());
                // 2、把ZipEntry对象放到压缩包中
                zos.putNextEntry(entry);
                // 3、把该文件的数据拷贝到压缩包中
                FileInputStream fis = new FileInputStream(file);
                int b;
                while ((b = fis.read()) != -1) {
                    zos.write(b);
                }
                fis.close();
                zos.closeEntry();
            } else {
                // 文件夹：使用递归方式处理
                toZip(file, zos, name+"/"+file.getName());
            }
        }
    }
}
```





## 16.Commons-io

Commons是apache开源基金组织提供的工具包，里面有很多帮助我们提高开发效率的API

### 16.1 概述

Commons-io是apache开源基金组织提供的一组<span style="color:red;">有关IO操作的开源工具包</span>。

作用：提高IO流的开发效率

****

比如：

​	StringUtils   字符串工具类

​	NumberUtils   数字工具类 

​	ArrayUtils   数组工具类  

​	RandomUtils   随机数工具类

​	DateUtils   日期工具类 

​	StopWatch   秒表工具类 

​	ClassUtils   反射工具类  

​	SystemUtils   系统工具类  

​	MapUtils   集合工具类

​	Beanutils   bean工具类

​	Commons-io io的工具类

​	等等.....

****

使用方式：

1，新建lib文件夹

2，把第三方jar包粘贴到文件夹中

3，右键点击add as a library



### 16.2 常见方法

FileUtils类（文件/文件夹相关）

- `static void copyFile(File srcFile, File destFile)`
  - 复制文件
- `static void copyDirectory(File srcDir, File destDir)`
  - 复制文件夹
  - 直接拷贝文件夹里面的内容
- `static void copyDirectoryToDirectory(File srcDir, File destDir)`
  - 复制文件夹
  - 相当于把数据源（这个文件夹）原封不动的直接拷贝到目的地文件夹中
- `static void deleteDirectory(File directory)`
  - 删除文件夹
- `static void cleanDirectory(File directory)`
  - 清空文件夹
- `static String readFileToString(File file, Charset encoding)`
  - 读取文件中的数据变成字符串
- `static void write(File file, CharSequence data, String encoding)`
  - 写出数据



IOUtils类（流相关）

- `public static int copy(InputStream input, OutputStream output)`
  - 复制文件
- `public static int copyLarge(Reader input, Writer output)`
  - 复制大文件
- `public static String readLines(Reader input)`
  - 读取数据
- `public static void write(String data, OutputStream output)`
  - 写出数据



### 16.3 IOUtils（数据相关）

#### 拷贝方法：

copy方法有多个重载方法，满足不同的输入输出流

IOUtils.copy(InputStream input, OutputStream output)

IOUtils.copy(InputStream input, OutputStream output, int bufferSize)//可指定缓冲区大小

IOUtils.copy(InputStream input, Writer output, String inputEncoding)//可指定输入流的编码表

IOUtils.copy(Reader input, Writer output)

IOUtils.copy(Reader input, OutputStream output, String outputEncoding)//可指定输出流的编码表



#### 拷贝大文件的方法：

// 这个方法适合拷贝较大的数据流，比如2G以上

IOUtils.copyLarge(Reader input, Writer output) // 默认会用1024*4的buffer来读取

IOUtils.copyLarge(Reader input, Writer output, char[] buffer)//可指定缓冲区大小

 

#### 将输入流转换成字符串

IOUtils.toString(Reader input)

IOUtils.toString(byte[] input, String encoding)

IOUtils.toString(InputStream input, Charset encoding)

IOUtils.toString(InputStream input, String encoding)

IOUtils.toString(URI uri, String encoding)

IOUtils.toString(URL url, String encoding)

 

#### 将输入流转换成字符数组

IOUtils.toByteArray(InputStream input)

IOUtils.toByteArray(InputStream input, int size)

IOUtils.toByteArray(URI uri)

IOUtils.toByteArray(URL url)

IOUtils.toByteArray(URLConnection urlConn)

IOUtils.toByteArray(Reader input, String encoding)

 

#### 字符串读写

IOUtils.readLines(Reader input)

IOUtils.readLines(InputStream input, Charset encoding)

IOUtils.readLines(InputStream input, String encoding)

IOUtils.writeLines(Collection<?> lines, String lineEnding, Writer writer)

IOUtils.writeLines(Collection<?> lines, String lineEnding, OutputStream output, Charset encoding)

IOUtils.writeLines(Collection<?> lines, String lineEnding, OutputStream output, String encoding)





#### 从一个流中读取内容

IOUtils.read(InputStream input, byte[] buffer)

IOUtils.read(InputStream input, byte[] buffer, int offset, int length) IOUtils.read(Reader input, char[] buffer)

IOUtils.read(Reader input, char[] buffer, int offset, int length)





#### 把数据写入到输出流中

IOUtils.write(byte[] data, OutputStream output)

IOUtils.write(byte[] data, Writer output, Charset encoding)

IOUtils.write(byte[] data, Writer output, String encoding)

IOUtils.write(char[] data, Writer output)

IOUtils.write(char[] data, OutputStream output, Charset encoding)

IOUtils.write(char[] data, OutputStream output, String encoding)

IOUtils.write(String data, Writer output)

IOUtils.write(CharSequence data, Writer output)

 

#### 从一个流中读取内容，如果读取的长度不够，就会抛出异常

IOUtils.readFully(InputStream input, int length)

IOUtils.readFully(InputStream input, byte[] buffer)

IOUtils.readFully(InputStream input, byte[] buffer, int offset, int length) IOUtils.readFully(Reader input, char[] buffer)

IOUtils.readFully(Reader input, char[] buffer, int offset, int length)



#### 比较

IOUtils.contentEquals(InputStream input1, InputStream input2) // 比较两个流是否相等

IOUtils.contentEquals(Reader input1, Reader input2)

IOUtils.contentEqualsIgnoreEOL(Reader input1, Reader input2) // 比较两个流，忽略换行符

 

#### 其他方法

IOUtils.skip(InputStream input, long toSkip) // 跳过指定长度的流

IOUtils.skip(Reader input, long toSkip)

IOUtils.skipFully(InputStream input, long toSkip) // 如果忽略的长度大于现有的长度，就会抛出异常

IOUtils.skipFully(Reader input, long toSkip)

 

### 16.4 FileUtils（文件/文件夹相关）

#### 复制文件夹

FileUtils.copyDirectory(File srcDir, File destDir) // 复制文件夹（文件夹里面的文件内容也会复制）

FileUtils.copyDirectory(File srcDir, File destDir, FileFilter filter) // 复制文件夹，带有文件过滤功能

FileUtils.copyDirectoryToDirectory(File srcDir, File destDir) // 以子目录的形式将文件夹复制到到另一个文件夹下

 

#### 复制文件

FileUtils.copyFile(File srcFile, File destFile) // 复制文件

FileUtils.copyFile(File input, OutputStream output) // 复制文件到输出流

FileUtils.copyFileToDirectory(File srcFile, File destDir) // 复制文件到一个指定的目录

FileUtils.copyInputStreamToFile(InputStream source, File destination) // 把输入流里面的内容复制到指定文件

FileUtils.copyURLToFile(URL source, File destination) // 把URL 里面内容复制到文件(可以下载文件)

FileUtils.copyURLToFile(URL source, File destination, int connectionTimeout, int readTimeout)

 

#### 把字符串写入文件

FileUtils.writeStringToFile(File file, String data, String encoding)

FileUtils.writeStringToFile(File file, String data, String encoding, boolean append)

#### 把字节数组写入文件

FileUtils.writeByteArrayToFile(File file, byte[] data)

FileUtils.writeByteArrayToFile(File file, byte[] data, boolean append) FileUtils.writeByteArrayToFile(File file, byte[] data, int off, int len) FileUtils.writeByteArrayToFile(File file, byte[] data, int off, int len, boolean append)



#### 把集合里面的内容写入文件

// encoding：文件编码，lineEnding：每行以什么结尾

FileUtils.writeLines(File file, Collection<?> lines)

FileUtils.writeLines(File file, Collection<?> lines, boolean append)

FileUtils.writeLines(File file, Collection<?> lines, String lineEnding)

FileUtils.writeLines(File file, Collection<?> lines, String lineEnding, boolean append)

FileUtils.writeLines(File file, String encoding, Collection<?> lines)

FileUtils.writeLines(File file, String encoding, Collection<?> lines, boolean append)

FileUtils.writeLines(File file, String encoding, Collection<?> lines, String lineEnding)

FileUtils.writeLines(File file, String encoding, Collection<?> lines, String lineEnding, boolean append)



#### 往文件里面写内容

FileUtils.write(File file, CharSequence data, Charset encoding)

FileUtils.write(File file, CharSequence data, Charset encoding, boolean append)

FileUtils.write(File file, CharSequence data, String encoding)

FileUtils.write(File file, CharSequence data, String encoding, boolean append)

 

#### 文件移动

FileUtils.moveDirectory(File srcDir, File destDir) // 文件夹在内的所有文件都将移动FileUtils.moveDirectoryToDirectory(File src, File destDir, boolean createDestDir) // 以子文件夹的形式移动到另外一个文件下

FileUtils.moveFile(File srcFile, File destFile) // 移动文件

FileUtils.moveFileToDirectory(File srcFile, File destDir, boolean createDestDir) // 以子文件的形式移动到另外一个文件夹下

FileUtils.moveToDirectory(File src, File destDir, boolean createDestDir) // 移动文件或者目录到指定的文件夹内

 

#### 清空和删除文件夹

FileUtils.deleteDirectory(File directory) // 删除文件夹，包括文件夹和文件夹里面所有的文件

FileUtils.cleanDirectory(File directory) // 清空文件夹里面的所有的内容

FileUtils.forceDelete(File file) // 删除，会抛出异常

FileUtils.deleteQuietly(File file) // 删除，不会抛出异常

 

#### 创建文件夹

FileUtils.forceMkdir(File directory) // 创建文件夹(可创建多级)

FileUtils.forceMkdirParent(File file) // 创建文件的父级目录

 

#### 获取文件输入/输出流

FileUtils.openInputStream(File file)

FileUtils.openOutputStream(File file)

#### 读取文件

FileUtils.readFileToByteArray(File file) // 把文件读取到字节数组

FileUtils.readFileToString(File file, Charset encoding) // 把文件读取成字符串

FileUtils.readFileToString(File file, String encoding)

FileUtils.readLines(File file, Charset encoding) // 把文件读取成字符串集合

FileUtils.readLines(File file, String encoding)

 

#### 测试两个文件的修改时间

FileUtils.isFileNewer(File file, Date date)

FileUtils.isFileNewer(File file, File reference)

FileUtils.isFileNewer(File file, long timeMillis)

FileUtils.isFileOlder(File file, Date date)

FileUtils.isFileOlder(File file, File reference)

FileUtils.isFileOlder(File file, long timeMillis)

 

 

#### 文件/文件夹的迭代

FileUtils.iterateFiles(File directory, IOFileFilter fileFilter, IOFileFilter dirFilter)

FileUtils.iterateFiles(File directory, String[] extensions, boolean recursive)

FileUtils.iterateFilesAndDirs(File directory, IOFileFilter fileFilter, IOFileFilter dirFilter)

FileUtils.lineIterator(File file)

FileUtils.lineIterator(File file, String encoding)

 

FileUtils.listFiles(File directory, IOFileFilter fileFilter, IOFileFilter dirFilter)

FileUtils.listFiles(File directory, String[] extensions, boolean recursive)

FileUtils.listFilesAndDirs(File directory, IOFileFilter fileFilter, IOFileFilter dirFilter)

 

#### 其他

FileUtils.isSymlink(File file) // 判断是否是符号链接

FileUtils.directoryContains(File directory, File child) // 判断文件夹内是否包含某个文件或者文件夹

 FileUtils.sizeOf(File file) // 获取文件或者文件夹的大小

FileUtils.getTempDirectory()// 获取临时目录文件

FileUtils.getTempDirectoryPath()// 获取临时目录路径

FileUtils.getUserDirectory()// 获取用户目录文件

FileUtils.getUserDirectoryPath()// 获取用户目录路径

FileUtils.touch(File file) // 创建文件

FileUtils.contentEquals(File file1, File file2) // 比较两个文件内容是否相同


### 16.5 FilenameUtils（文件名/后缀名相关）

FilenameUtils.concat(String basePath, String fullFilenameToAdd) // 合并目录和文件名为文件全路径

FilenameUtils.getBaseName(String filename) // 去除目录和后缀后的文件名

FilenameUtils.getExtension(String filename) // 获取文件的后缀

FilenameUtils.getFullPath(String filename) // 获取文件的目录

FilenameUtils.getName(String filename) // 获取文件名

FilenameUtils.getPath(String filename) // 去除盘符后的路径

FilenameUtils.getPrefix(String filename) // 盘符

FilenameUtils.indexOfExtension(String filename) // 获取最后一个.的位置

FilenameUtils.indexOfLastSeparator(String filename) // 获取最后一个/的位置

FilenameUtils.normalize(String filename) // 获取当前系统格式化路径

FilenameUtils.removeExtension(String filename) // 移除文件的扩展名

FilenameUtils.separatorsToSystem(String path) // 转换分隔符为当前系统分隔符

FilenameUtils.separatorsToUnix(String path) // 转换分隔符为linux系统分隔符

FilenameUtils.separatorsToWindows(String path) // 转换分隔符为windows系统分隔符

FilenameUtils.equals(String filename1, String filename2) // 判断文件路径是否相同，非格式化

FilenameUtils.equalsNormalized(String filename1, String filename2) // 判断文件路径是否相同，格式化

FilenameUtils.directoryContains(String canonicalParent, String canonicalChild) // 判断目录下是否包含指定文件或目录

FilenameUtils.isExtension(String filename, String extension) // 判断文件扩展名是否包含在指定集合(数组、字符串)中

FilenameUtils.wildcardMatch(String filename, String wildcardMatcher) // 判断文件扩展名是否和指定规则匹配	



## 17.Hutool工具包

### 17.1 概述

Commons是国人开发的开源工具包，里面有很多帮助我们提高开发效率的API

****

比如：

​	DateUtil  日期时间工具类 

​	TimeInterval  计时器工具类 

​	StrUtil  字符串工具类

​	HexUtil   16进制工具类

​	HashUtil   Hash算法类

​	ObjectUtil  对象工具类

​	ReflectUtil   反射工具类

​	TypeUtil  泛型类型工具类

​	PageUtil  分页工具类

​	NumberUtil  数字工具类



### 17.2 IO相关

- IOUtil
  - 流操作工具类
- FileUtil
  - 文件读写和操作的工具类
- FileTypeUtil
  - 文件类型判断工具类
- WatchMonitor
  - 目录、文件监听
- ClassPathResource
  - 针对ClassPath中资源的访问封装
- FileReader
  - 封装文件读取
- FileWriter
  - 封装文件写入



### 17.3 常见方法

FileUtil类

- static file
  - 根据参数创建一个file对象
- static touch
  - 根据参数创建文件
- static writeLines
  - 把集合中的数据写出到文件中，覆盖模式
- static appendLines
  - 把集合中的数据写出到文件中，续写模式
- static readLines
  - 指定字符编码，把文件中的数据，读到集合中
- static readUtf8Lines
  - 按照UTF-8的形式，把文件中的数据，读到集合中
- copy
  - 拷贝文件或者文件夹



## 18.综合练习

### 18.1 制造假数据

示例代码：

```java
package com.company.test1;

import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.MalformedURLException;
import java.net.URL;
import java.net.URLConnection;
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashSet;
import java.util.Random;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Test1 {
    public static void main(String[] args) throws IOException {
        /*
         制造假数据：
             获取姓氏：https://hanyu.baidu.com/shici/detail?pid=0b2f26d4c0ddb3ee693fdb1137ee1b0d&from=kg0
             获取男生名字：http://www.haoming8.cn/baobao/10881.html
             获取女生名字：http://www.haoming8.cn/baobao/7641.html
        */

        // 1、定义变量记录网址
        String familyNameNet = "https://hanyu.baidu.com/shici/detail?pid=0b2f26d4c0ddb3ee693fdb1137ee1b0d&from=kg0";
        String boyNameNet = "http://www.haoming8.cn/baobao/10881.html";
        String girlNameNet = "http://www.haoming8.cn/baobao/7641.html";
        // 2、爬取数据
        String familyNameStr = webCrawler(familyNameNet);
        String boyNameStr = webCrawler(boyNameNet);
        String girlNameStr = webCrawler(girlNameNet);
        // 3、处理数据得到有效数据
        // 这里采用正则表达式处理，符合条件的就留下
//        ArrayList<String> list = getData(familyNameStr, "(.{4})(，|。)", 1);
        ArrayList<String> familyNameTempList = getData(familyNameStr, "([\\u4E00-\\u9FA5]{4})(，|。)", 1);
        // 更改后的方法会多余这两个四字词，仅适用于familyNameNet该网页
        familyNameTempList.remove("子渠道号");
        familyNameTempList.remove("经被定义");
        ArrayList<String> boyNameTempList = getData(boyNameStr, "([\\u4E00-\\u9FA5]{2})(、|。)", 1);
        ArrayList<String> girlNameTempList = getData(girlNameStr, "(.. ){4}..", 0);

        // 4、处理数据
        // 4.1 姓氏集合，每四个一组，拆开单独放入新集合即可
        ArrayList<String> familyNameList = new ArrayList<>();
        for (String str : familyNameTempList) {
            // 得到每四个一组的姓氏，再对该字符串遍历
            for (int i = 0; i < str.length(); i++) {
                familyNameList.add(String.valueOf(str.charAt(i)));
            }
        }

        // 4.2 男生名字集合，去重后即可存入新集合
        ArrayList<String> boyNameList = new ArrayList<>();
        for (String str : boyNameTempList) {
            if (!boyNameList.contains(str)) {
                boyNameList.add(str);
            }
        }

        // 4.3 女生名字集合
        // 按照空格切割放入新集合即可
        ArrayList<String> girlNameList = new ArrayList<>();
        for (String str : girlNameTempList) {
            String[] split = str.split(" ");
            for (int i = 0; i < split.length; i++) {
                girlNameList.add(split[i]);
            }
        }

        // 5、生成数据
        // 格式：姓名（唯一）-性别-年龄
        // 张三-男-23
        int boyCount = 50;
        int girlCount = 50;
        ArrayList<String> list = getInfos(familyNameList, boyNameList, girlNameList, boyCount, girlCount);


        // 6、写出数据到本地中
        BufferedWriter bw = new BufferedWriter(new FileWriter("/Users/zy/SoftwareTemp/io_tmp/name_list.txt"));
        for (String s : list) {
            bw.write(s);
            bw.newLine();
        }
        bw.close();
    }

    /*
     * 作用：获取男生和女生的信息：张三-男-23
     * 形参：
     *   参数一：姓氏的集合
     *   参数二：男生名字的集合
     *   参数三：女生名字的集合
     *   参数四：男生的个数
     *   参数五：女生的个数
     * */
    private static ArrayList<String> getInfos(ArrayList<String> familyNameList, ArrayList<String> boyNameList, ArrayList<String> girlNameList, int boyCount, int girlCount) {
        // 1、获取男生姓名
        HashSet<String> boyhs = new HashSet<>();
        // 将集合打乱之后，获取集合第一个元素组合在一起就可以了
        // 顺便将人数作为while循环的结束条件
        while (true) {
            if (boyhs.size() == boyCount) {
                break;
            }
            Collections.shuffle(familyNameList);
            Collections.shuffle(boyNameList);
            boyhs.add(familyNameList.get(0) + boyNameList.get(0));
        }
        // 2、女生同理
        HashSet<String> girlhs = new HashSet<>();
        while (true) {
            if (girlhs.size() == girlCount) {
                break;
            }
            Collections.shuffle(familyNameList);
            Collections.shuffle(girlNameList);
            girlhs.add(familyNameList.get(0) + girlNameList.get(0));
        }

        // 3、用一个最终的集合存储男生和女生的信息
        ArrayList<String> list = new ArrayList<>();
        // 格式：姓名-性别-年龄
        // 男生的年龄：18～30
        Random random = new Random();
        for (String boyName : boyhs) {
            int boyAge = random.nextInt(12) + 18;
            list.add(boyName + "-男-" + boyAge);
        }
        // 女生的年龄：18～27
        for (String girlName : girlhs) {
            int girlAge = random.nextInt(12) + 15;
            list.add(girlName + "-女-" + girlAge);
        }
        return list;
    }

    /*
     * 作用：
     *   把符合正则表达式的字符串返回
     * 参数一：
     *   需处理的字符串
     * 参数二：
     *   正则表达式
     * 参数三：
     *   处理后字符串的第几部分
     *   0表示完整
     *   1表示前面部分
     *   2表示后面部分
     * */
    private static ArrayList<String> getData(String str, String regex, int index) {
        // 1、获取正则表达式对象
        Pattern pattern = Pattern.compile(regex);
        // 2、获取文本匹配器对象
        Matcher matcher = pattern.matcher(str);
        // 3、开始寻找符合正则表达式的字符串
        // 并存入到一个集合中
        ArrayList<String> list = new ArrayList<>();
        while (matcher.find()) {
            // 使用group方法获取符合的字符串
            list.add(matcher.group(index));
        }
        return list;
    }

    /*
     * 作用：
     *   从网络中爬取数据，把数据拼接成字符串
     * 形参：
     *   网址
     * 返回值：
     *   爬取到的所有数据（未处理）
     * */
    private static String webCrawler(String net) throws IOException {
        // 1、与网址建立连接
        URL url = new URL(net);
        URLConnection conn = url.openConnection();
        // 2、从网址中获取数据
        // conn.getInputStream()得到的是字节流，遇到中文会有问题，需要把它转换成字符流
        InputStreamReader isr = new InputStreamReader(conn.getInputStream());
        // 3、创建一个容器来存储读取的字符串
        StringBuilder sb = new StringBuilder();
        int ch;
        while ((ch = isr.read()) != -1) {
            // 将读取的数据加入到容器中
            sb.append((char) ch);
        }
        // 4、释放资源
        isr.close();
        return sb.toString();
    }
}
```



### 18.2 带权重的随机算法

#### 引入

在本地txt文件中，有学生的数据

给所有的学生都去设置权重，最初每一个人的权重都为1，表示每一个人被随机到的概率是一样的

这个概率也被称之为：<span style="color:red;">权重占比</span>。

![image-20260403104920462](Images/image-20260403104920462.png)

在图中10个人中，总权重为10，每个人的权重占比就是0.1，也就是10%的概率

![image-20260403105004271](Images/image-20260403105004271.png)

如何求：每个数据的<span style="color:red;">权重占比范围</span>？

用一个数轴来表示，现在每个学生的权重占比是0.1，那么在数轴中就占据其中一份

![image-20260403105544795](Images/image-20260403105544795.png)

也就是如下图中这样理解。比如：在0.0～0.1之间的随机数都表示是钦逸抒

![image-20260403105633831](Images/image-20260403105633831.png)

按照此权重思想来作练习

#### 练习

示例代码：

原始数据：

```
孙海波-男-23-1
梁羽海-男-27-1
柯林依-男-25-1
梁强歌-男-25-1
苏宇辉-男-26-1
解荷燕-女-21-1
乐梦菡-女-24-1
许听筠-女-25-1
危玉英-女-25-1
鄢晓欣-女-26-1
```

Javabean类

```java
package com.company.test2;

public class Student {
    private String name;
    private String gender;
    private int age;
    private double weight;

    public Student() {
    }

    public Student(String name, String gender, int age, double weight) {
        this.name = name;
        this.gender = gender;
        this.age = age;
        this.weight = weight;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getGender() {
        return gender;
    }

    public void setGender(String gender) {
        this.gender = gender;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public double getWeight() {
        return weight;
    }

    public void setWeight(double weight) {
        this.weight = weight;
    }

    @Override
    public String toString() {
        return name + "-" + gender + "-" + age + "-" + weight;
    }
}
```

测试类：

```java
package com.company.test2;

import java.io.*;
import java.sql.SQLOutput;
import java.util.ArrayList;
import java.util.Arrays;

public class RCDTest5 {
    /*
     * txt文件中事先准备好一些学生信息，每个学生的信息独占一行
     * 要求1:每次被点到的学生，再次被点到的概率在原先的基础上降低一半
     * 举例：80个学生，点名5次，每次都点到小A，概率变化情况如下：
     *   第一次每人概率：1.25%。
     *   第二次小A概率：0.625%。     其他学生概率：1.2579%
     *   第三次小A概率：0.3125%。    其他学生概率：1.261867%
     *   第四次小A概率：0.15625%。   其他学生概率：1.2638449%
     *   第五次小A概率：0.078125%。  其他学生概率：1.26483386%
     *
     * 核心：带权重的随机
     * */
    public static void main(String[] args) throws IOException {
        String path = "/Users/zy/SoftwareTemp/io_tmp/name_list_2.txt";
        // 1、把所有的学生信息读取到内存中
        BufferedReader br = new BufferedReader(new FileReader(path));
        String line;
        // 2、创建一个学生集合用于存储信息
        ArrayList<Student> stuList = new ArrayList<>();
        while ((line = br.readLine()) != null) {
            String[] split = line.split("-");
            Student stu = new Student(split[0], split[1], Integer.parseInt(split[2]), Double.parseDouble(split[3]));
            stuList.add(stu);
        }
        br.close();

        // 2、计算权重的总和
        double weight = 0.0;
        for (Student stu : stuList) {
            weight = weight + stu.getWeight();
        }

        // 3、计算每一个人的权重占比
        // 个人权重/总权重
        double[] doubles = new double[stuList.size()];
        for (int i = 0; i < stuList.size(); i++) {
            doubles[i] = stuList.get(i).getWeight() / weight;
        }

        // 4、计算每一个人的权重占比范围
        // [0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1]
        // 自身+前一个数就是权重占比范围
        // [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]
        for (int i = 1; i < doubles.length; i++) {
            doubles[i] = doubles[i] + doubles[i - 1];
        }

        // 5、随机点名
        double number = Math.random();
        // 判断number在范围中的位置
        // 使用二分查找法
        // 该方法的返回值是： - 插入点 - 1
        int index = -Arrays.binarySearch(doubles, number) - 1;
        System.out.println(stuList);
        System.out.println(Arrays.toString(doubles));
        System.out.println(number);
        System.out.println(index);

        Student student = stuList.get(index);
        System.out.println(student);

        // 6、修改被点名学生的权重
        // 每次被抽到后，都需要将学生权重减半
        // index就是stu集合中被抽到学生的索引
        student.setWeight(student.getWeight() / 2);
        System.out.println(stuList);
        // 7、将更改后的数据更新到集合并写入文件中
        BufferedWriter bw = new BufferedWriter(new FileWriter(path));
        for (Student stu : stuList) {
            bw.write(stu.toString());
            bw.newLine();
        }
        bw.close();
    }
}
```



# properties配置文件+集合

## 配置文件

常见的配置文件有：XML、properties、ini、YAML

配置文件有两个好处

1. 可以把软件的设置永久化存储
2. 如果我们要修改参数，不需要改动代码，直接修改配置文件就可以了



## properties集合

- 文件的后缀名是：properties
- 文件的所有数据都是按照：键值对的形式进行存储的

在Java中为了方便从properties配置文件当中读取和写出数据，专门设计了一个类就叫properties

![image-20260410095527560](Images/image-20260410095527560.png)

### 简介

properties是一个双列集合，拥有Map集合所有的特点

重点：有一些特有的方法，可以把集合中的数据，按照键值对的形式写到配置文件当中。也可以把配置文件中的数据，读取到集合中来



### properties作为双列集合的方法

properties不是泛型类，证明可以添加任何的数据类型。

但通常情况下只会添加字符串类型的数据

也就是Map集合的通用写法

```java
package com.company.demo1;

import java.util.Map;
import java.util.Properties;
import java.util.Set;

public class PropertiesDemo1 {
    public static void main(String[] args) {
        /*
         * properties集合属于Map集合
         * */

        // 1、创建对象
        Properties prop = new Properties();
        // 2、添加数据
        prop.put("aaa", "111");
        prop.put("bbb", "222");
        prop.put("ccc", "333");
        prop.put("ddd", "444");
        // 3、遍历
        // keySet or entrySet
        Set<Map.Entry<Object, Object>> entries = prop.entrySet();
        for (Map.Entry<Object, Object> entry : entries) {
            Object key = entry.getKey();
            Object value = entry.getValue();
            System.out.println(key + "=" + value);
        }
    }
}
```



### properties中特有的读写方法

也就properties跟IO流结合的操作

- `void load(Reader reader)`
- `void load(InputStream inStream)`
  - 加载
  - 表示会把properties文件里面的数据读取，并按照键值对的形式存到了properties集合中
- `void store(Writer writer, String comments)`
- `void store(OutputStream out, String comments)`
  - 保存
  - 表示会把集合里面的数据保存到本地文件当中
  - 第二个参数表示：文件里面的注释信息（一般不写中文）



#### 写

```java
package com.company.demo1;

import java.io.BufferedWriter;
import java.io.FileOutputStream;
import java.io.FileWriter;
import java.io.IOException;
import java.util.Map;
import java.util.Properties;
import java.util.Set;

public class PropertiesDemo2 {
    public static void main(String[] args) throws IOException {
        /*
        * Properties跟IO流结合的操作
        * */
        // 1、创建对象
        Properties prop = new Properties();
        // 2、添加数据
        prop.put("aaa", "111");
        prop.put("bbb", "222");
        prop.put("ccc", "333");
        prop.put("ddd", "444");

        // 3、写入到配置文件中的第一种方法：旧方法
        String path = "/Users/zy/SoftwareTemp/io_tmp/demo_a.properties";
        /*BufferedWriter bw = new BufferedWriter(new FileWriter(path));
        Set<Map.Entry<Object, Object>> entries = prop.entrySet();
        for (Map.Entry<Object, Object> entry : entries) {
            Object key = entry.getKey();
            Object value = entry.getValue();
            bw.write(key+"="+value);
            bw.newLine();
        }
        bw.close();*/

        // 4、使用特有方法写入
        FileOutputStream fos = new FileOutputStream(path);
        prop.store(fos, "test from zy");
        fos.close();
    }
}
```



```properties
#test from zy
#Fri Apr 10 10:24:21 CST 2026
bbb=222
aaa=111
ddd=444
ccc=333
```



#### 读

```java
package com.company.demo1;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

public class PropertiesDemo3 {
    public static void main(String[] args) throws IOException {
        /*
         * Properties跟IO流结合的操作
         * */
        // 1、创建对象
        Properties prop = new Properties();
        // 2、从本地配置文件中读取数据
        String path = "/Users/zy/SoftwareTemp/io_tmp/demo_a.properties";
        FileInputStream fis = new FileInputStream(path  );
        prop.load(fis);
        fis.close();

        // 3、打印集合
        System.out.println(prop);
    }
}
```



# IO大作业-每日一记

## 新JFrame知识

### 表格

标题，一维数组：Object[] tableTitles = {};

内容，二维数组：Object[][] tabledatas = {{}};

表格组件；JTable table = new JTable(tabledatas（内容）, tableTitles（标题）);



### 可滚动组件

创建可滚动组件，并把表格组件放到滚动组件中间：JScrollPane jScrollPane = new JScrollPane(table)
