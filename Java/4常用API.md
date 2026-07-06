## 1.API

### 1.1 API概述

- 什么是API

  ​	API (Application Programming Interface) ：应用程序编程接口

- java中的API

  ​	指的就是 JDK 中提供的各种功能的 Java类，这些类将底层的实现封装了起来，我们不需要关心这些类是如何实现的，只需要学习这些类如何使用即可，我们可以通过帮助文档来学习这些API如何使用。

#### 1.1.1 API和API帮助文档

- API：目前是JDK中提供的各种功能的Java类，这些类将底层的实现封装了起来，我们不需要关心这些类是如何实现的，只需要学习这些类如何使用即可
- API帮助文档：帮助开发人员更好的使用API和查询API的一个工具



## 2.String类

### 2.1 String

#### 2.1.1 String概述

​	String 类代表字符串，Java 程序中的所有字符串文字（例如“abc”）都被实现为此类的实例。也就是说，Java 程序中所有的双引号字符串，都是 String 类的对象。String 类在 java.lang 包下，所以使用的时候不需要导包！

#### 2.1.2 String类的特点

- 字符串不可变，它们的值在创建后不能被更改
- 虽然 String 的值是不可变的，但是它们可以被共享
- 字符串效果上相当于字符数组( char[] )，但是底层原理是字节数组( byte[] )



#### 2.1.3 创建String对象的两种方式

直接赋值、字符数组、字节数组三种方式创建字符串需要掌握

1、直接赋值：String name = "李南希";

2、new：

​	![](Images/image-20251112144506069.png)

示例代码：

```java
package com.company.string;

public class StringDemo1 {
    public static void main(String[] args) {
        // 直接赋值
        String s1 = "abc";
        System.out.println(s1);
        // new
        // 空参构造
        String s2 = new String();
        System.out.println("x"+s2+"x");
        // 有参构造
        // 传一个字符串再创建
        String s3 = new String("abcd");
        System.out.println(s3);
        // 传字符数组
        // 应用场景：当需要改变某个字符串时，可以先将其变成字符数组，然后再替换
        // 比如：abc =》 Qbc
        // {'a','b','c'} ==> {'Q','b','c'}
        char[] chs = {'a','b','c'};
        String s4 = new String(chs);
        System.out.println(s4);
        // 传字节数组
        // 应用场景：以后在网络当中传输的数据其实都是字节信息
        // 我们一般要把字节信息进行转换，换成字符串，此时就要用到这个构造了
        byte[] bytes = {97,98,99,100,101};
        String s5 = new String(bytes);
        System.out.println(s5);
    }
}

```



##### 2.1.3.1 创建String对象时的不同内存图

字符串常量池（StringTable(串池)）

![](Images/image-20251112151022028.png)

**直接赋值**

直接赋值的方式创建字符串，在Java中会放入字符串常量池中。如果是串池中未存在的，则会新建一个，如果已经存在则会复用

即：**当使用双引号直接赋值时，系统会检查该字符串在串池中是否存在。不存在：创建新的；存在则：复用**

![](Images/image-20251112153816887.png)

**new出来的**

如果是new出来的，那么每次new一个字符串就会在堆内存中新开辟一个空间，即使字符串相同也不会复用，而是会新开辟一个空间。可以看到s1和s2的地址值是不同的

所以new出来的字符串如果重复多的话就会浪费内存空间

![](Images/image-20251112161359710.png)

#### 2.1.4 字符串的比较

##### 2.1.4.1 ==号的作用

- 基本数据类型：比较的是具体的数据值
- 引用数据类型：比较的是对象的地址值

![](Images/image-20251112162017429.png)

##### 2.1.4.2 equals方法

equals比较的是：两个字符串内容是否相同、并且区分大小写

字符串比较有两种方法：

- boolean equals
  - 内容完全一样结果才是true，否则为false
- boolean equalsIgnoreCase
  - 内容忽略大小写的比较

扩展：

通过查询源码，可以知道sc.next()这个字符串是new出来的

和直接赋值的abc的字符串

他们的地址值一定是不一样的

```java
package com.company.string;

import java.util.Scanner;

public class StringDemo3 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String str2 = sc.next();
        String str1 = "abc";

        System.out.println(str1 == str2);
    }
}

// 结果：
abc
false
```



#### 2.1.5 遍历字符串

##### 2.1.5.1 根据索引返回字符

方法：

​	public char charAt(int index): 根据索引返回字符

##### 2.1.5.2 返回此字符串的长度

方法：

​	public int length(): 返回此字符串的长度

```java
数组的长度：数组名.length
字符串的长度：字符串对象.length()
```



示例代码（遍历字符串）：

```java
package com.company.string;

import java.util.Scanner;

public class StringDemo5 {
    public static void main(String[] args) {
        // 键盘录入一个字符串，使用程序实现 在控制台 遍历该字符串

        Scanner scanner = new Scanner(System.in);
        System.out.println("请输入一个字符串");
        String str = scanner.next();
        // 遍历该字符串
        for (int i = 0; i < str.length(); i++) {
            System.out.println(str.charAt(i));
        }
    }
}

// 结果
请输入一个字符串
abc123你好
a
b
c
1
2
3
你
好

Process finished with exit code 0
```



示例代码（统计字符串中的大小写字母字符以及数字字符）：

```java
package com.company.string;

import java.util.Scanner;

public class StringDemo6 {
    public static void main(String[] args) {
        // 键盘录入一个字符串，统计该字符串中大写字母字符，小写字母字符，数字字符出现的次数
        Scanner scanner = new Scanner(System.in);
        System.out.println("请输入一个字符串");
        String str = scanner.next();

        // 给三个计数器
        int bigCount = 0;
        int smallCount = 0;
        int numberCount = 0;
        // 对字符串进行遍历
        for (int i = 0; i < str.length(); i++) {
            char c = str.charAt(i);
            if (c >= 'a' && c <= 'z'){
                smallCount++;
            } else if (c >= 'A' && c <= 'Z') {
                bigCount++;
            } else if (c >= '0' && c <= '9') {
                numberCount++;
            }
        }
        System.out.println("大写字母字符出现的次数为：" + bigCount);
        System.out.println("小写字母字符出现的次数为：" + smallCount);
        System.out.println("数字字符出现的次数为：" + numberCount);
    }
}
```



示例代码（反转字符串）：

```java
package com.company.string;

import java.util.Scanner;

public class StringDemo8 {
    public static void main(String[] args) {
        // 键盘录入一个字符串
        Scanner scanner = new Scanner(System.in);
        String str = scanner.next();
        // 反转字符串
        String s = inversionString(str);
        System.out.println(s);
    }

    public static String inversionString(String str){
        String result = "";
        for (int i = str.length() - 1; i >= 0; i--) {
            char c = str.charAt(i);
            result = result + c;
        }
        return result;
    }
}
```



示例代码(金额转化)：

把2135变成：零佰零拾零万贰仟壹佰叁拾伍元 

把789变成：零佰零拾零万零仟柒佰捌拾玖元

```java
package com.company.string;

import java.util.Scanner;

public class StringDemo9 {
    public static void main(String[] args) {
        // 金额转换
        // 1、键盘录入一个金额
        Scanner sc = new Scanner(System.in);
        int money;
        // 需要对输入的金额进行非空判断
        while (true) {
            System.out.println("请输入一个整数");
            money = sc.nextInt();
            if (money >= 0 && money <= 9999999){
                System.out.println("输入的金额为："+money);
                break;
            }else {
                System.out.println("输入的金额无效");
            }
        }

        // 2、获得数字之后，要逐个获取
        /*String reversalCapitalNumber = "";
        while (true){
            int ge = money % 10;
            money = money / 10;
            if (ge == 0){
                break;
            }else {
                reversalCapitalNumber = reversalCapitalNumber + getCapitalNumber(ge);
                // 这里有个小技巧，可以把方法返回的string放到字符串前拼接，这样就不需要再反转字符串了
                System.out.println("money:"+money);
                System.out.println("capitalNumber:"+reversalCapitalNumber);
            }
        }
        // 此时得到的是反过来的字符串，还需要反转
        String tempCapitalNumber = "";
        for (int i = reversalCapitalNumber.length() - 1; i >= 0; i--) {
            char c = reversalCapitalNumber.charAt(i);
            tempCapitalNumber = tempCapitalNumber + c;
        }
        System.out.println("tempCapitalNumber:"+tempCapitalNumber);
        // 此时已经拿到用户输入的数字并转换成大写了，但如果不足七位仍需在前补零*/
        String capitalNumber = "";
        while (true){
            int ge = money % 10;
            money = money / 10;
            if (ge == 0){
                break;
            }else {
                capitalNumber = getCapitalNumber(ge) + capitalNumber;
                // 这里有个小技巧，可以把方法返回的string放到字符串前拼接，这样就不需要再反转字符串了
                System.out.println("money:"+money);
                System.out.println("capitalNumber:"+capitalNumber);
            }
        }
        // 此时已经拿到用户输入的数字并转换成大写了，但如果不足七位仍需在前补零
        // 计算是否需要补零
        int count = 7 - capitalNumber.length();
        for (int i = 0; i < count; i++) {
            capitalNumber = "零" + capitalNumber;
        }
        System.out.println(capitalNumber);
        // 得到大写的数字之后，还需要在相应的位置后面加上单位
        // 仍然使用查表法，同getCapitalNumber(int number)
        String str = getUnit(capitalNumber);
        System.out.println(str);
    }

    public static String getCapitalNumber(int number){
        // 一次只对一个数字进行大写转换
        // 所以数字就是索引
        String[] capitalNumber = {"零", "壹", "贰", "叁", "肆", "伍", "陆", "柒", "捌", "玖"};
        return capitalNumber[number];
    }

    public static String getUnit(String str){
        String s = "";
        String[] unit = {"佰","拾","万","仟","佰","拾","元"};
        for (int i = 0; i < str.length(); i++) {
            s = s + str.charAt(i) + unit[i];
        }
        return s;
    }

}
```



#### 2.1.6 截取字符串

- String substring(int beginIndex, int endIndex)
  - 此方法：包头不包尾，包左不包右
- 重载方法：String substring(int beginIndex)
  - 截取到末尾

记住，这里传的参数是索引值

示例代码：

![](Images/image-20251113123947994.png)

```java
package com.company.string;

public class StringDemo11 {
    public static void main(String[] args) {
        // 身份证信息：
        // 7-14位：出生年、月、日
        // 17位：性别
        String idCard = "450923200008050031";

        // 获取年月日
        String year = idCard.substring(6,10);
        String month = idCard.substring(10,12);
        String day = idCard.substring(12,14);

        String birthday = year+"年"+month+"月"+day+"日";
        System.out.println("出生年月日："+birthday);
        // 获取性别
        char c = idCard.charAt(16);
        // 判断男女
        // 查询ASCII码表，能知道 ‘0’ = 48
        // 用 '0' - 48 = 0
        int genderNumber = c - 48;
        if (genderNumber % 2 != 0){
            System.out.println("性别为：男");
        }else {
            System.out.println("性别为：女");
        }
    }
}
```



##### 2.1.6.1 应用场景

当看到需要修改字符串内容的时候

一般有两个办法：

- 用subString进行截取

- 可以把字符串先变成一个字符数组，然后调整字符数组里面的数据，最后再把字符数组变成字符串
  - String str = "abc"; str.toCharArray();
    - toCharArray()可以把字符串转换成字符数组，不需要再通过str.length().fori遍历了



#### 2.1.7 替换字符串

- String replace(旧值，新值)
  - 注意点：只有返回值才是替换之后的结果

```java
package com.company.string;

public class StringDemo12 {
    public static void main(String[] args) {
        String talk = "你玩的很好，不要再玩了，TMD";
        // 一般有个敏感词库
        String[] arr = {"TMD","CNM","SB"};
        for (int i = 0; i < arr.length; i++) {
            talk = talk.replace(arr[i], "***");
        }
        // 需要把敏感词替换

        System.out.println(talk);

    }
}
```



#### 2.1.8 切割字符串

- String[] split(String regex)
  - 按`regex`规则拆分字符串，等价于`split(regex, 0)`
- String[] split(String regex, int limit)
  - `limit`控制拆分次数 / 结果数组的长度，是解决 “空字符串” 问题的关键
  - limit有三种取值
    - 大于0
      - 最多拆分`limit-1`次，结果数组长度≤limit
        - 比如 limit=2，只拆分 1 次
    - 等于0
      - （默认）拆分所有能拆分的部分，**忽略结果数组末尾的空字符串**。
    - 小于0
      - 拆分所有能拆分的部分，**保留结果数组中所有空字符串（包括开头 / 末尾）**。



注意点：

1. 不要忘记转义正则元字符：如果分隔符是正则中的 “元字符”（如`.、|、*、+、\`等），必须用`\\`转义，否则会拆分失败
2. 忽略末尾空字符串：如果需要保留末尾空字符串，必须用limit=-1
3. 拆分null/空字符串：调用split()方法前要先判空，否则会抛出NullPointerException（空指针异常）
4. split()相比toCharArray()方法，后者在拆分单个字符效率更高



### 2.2 StringBuilder

StringBuilder 可以看成是一个容器，创建之后里面的内容是可变的。

应用场景：当我们在**拼接字符串**和**反转字符串**的时候会使用到

#### 2.2.1 StringBuilder构造方法

- 无参构造：public StringBuilder()
  - 说明：创建一个空白可变字符串对象，不含有任何内容
- 有参构造：public StringBuilder(String str)
  - 说明：根据字符串的内容，来创建可变字符串对象

![](Images/image-20251113153332718.png)

#### 2.2.2 StringBuilder常用方法

- public StringBuilder append (任意类型)
  - 说明：添加数据，并返回对象本身
- public StringBuilder reverse()
  - 说明：反转容器中的内容
- public int length()
  - 说明：返回长度（字符出现的个数）
- public String toString()
  - 说明：通过toString()就可以实现把StringBuilder转换为String

![](Images/image-20251113153737315.png)



注意点：直接打印StringBuilder对象，输出的不是地址值，而是属性值。

​	原因：Java在底层对其做了特殊处理

#### 2.2.3 链式编程

含义：当我们在调用一个方法的时候，不需要用变量接收他的结果，可以继续调用其他方法

```java
public class StringBuilderDemo4 {
    public static void main(String[] args) {
        //1.创建对象
        StringBuilder sb = new StringBuilder();

        //2.添加字符串
        sb.append("aaa").append("bbb").append("ccc").append("ddd");

        System.out.println(sb);//aaabbbcccddd

        //3.再把StringBuilder变回字符串
        String str = sb.toString();
        System.out.println(str);//aaabbbcccddd

    }
}
```



### 2.3 StringJoiner

StringJoiner概述：

* StringJoiner跟StringBuilder一样，也可以看成是一个容器，创建之后里面的内容是可变的。
* 作用：提高字符串的操作效率，而且代码编写特别简洁，但是目前市场上很少有人用。 
* JDK8出现的



#### 2.3.1 StringJoiner的构造方法

只有有参构造

- public StringJoiner(间隔符号)
  - 说明：创建一个StringJoiner对象，指定拼接时的间隔符号
- public StringJoiner(间隔符号，开始符号，结束符号)
  - 说明：创建一个StringJoiner对象，指定拼接时的间隔符号、开始符号、结束符号

![](Images/image-20251113171935519.png)



#### 2.3.2 StringJoiner的成员方法

- public StringJoiner add (添加的内容)
  - 说明：添加数据，并返回对象本身
- public int length()
  - 说明：返回长度（字符出现的个数）
    - 这里空格、逗号等都会计算在内
- public String toString()
  - 说明：返回一个字符串（该字符串就是拼接之后的结果）

![](Images/image-20251113172143187.png)





### 2.4 字符串原理

#### 2.4.1 字符串存储的内存原理

- 直接复制会复用字符串常量池中的
- new出来不会复用，而是开辟一个新的空间

#### 2.4.2 ==号比较的到底是什么

- 基本数据类型比较的是：数据值
- 引用数据类型比较的是：地址值

#### 2.4.3 字符串拼接的底层原理

两种情况

##### 情况1、等号的右边没有变量

class文件的时候实际上就已经是整个字符串了

![](Images/image-20251113191213070.png)



##### 情况2、等号的右边有变量

在拼接的时候有变量

###### JDK8以前底层会使用StringBuilder

![](Images/image-20251113210338498.png)

当有多个变量参与字符串拼接的时候，也就会创建多个StringBuilder对象，一个加号就会在堆内存中创建两对象，会很浪费内存

![](Images/image-20251114144110426.png)



###### JDK8优化了拼接

通常情况下：首先它会预估最终字符串的长度，并创建一个相应长度的数组，最后再把该数组拼接成一个新的字符串

该下图：

​	如果是JDK8以前，首先会创建一个StringBuilder对象，把s1和s2拼接起来，toString之后再生成一个对象；然后（s1和s2的结果）和s3拼接的时候再创建一个新的StringBuilder，拿着（s1和s2的结果）和s3进行拼接起来，最后再toString生成一个新的对象，此过程至少会产生四个对象

​	而到了JDK8则如刚开始所说，会预估一个最终字符长度等，但是如果是图二中多行字符串进行拼接，仍然会多次预估字符串最终长度，仍然会创建多个对象

![](Images/image-20251114145027864.png)

![](Images/image-20251114150227777.png)

字符串拼接的时候有变量参与：在内存中创建了很多对象浪费空间，时间也非常慢

![](Images/image-20251114150423277.png)

**结论：如果很多字符串变量拼接，不要直接+。在底层会创建多个对象，浪费时间，浪费性能**



- 如果没有变量参与，都是字符串直接相加，编译之后就是拼接之后的结果，会复用串池中的字符串
- 如果有变量参与，每一行拼接的代码，都会在内存中创建新的字符串，浪费内存



#### 2.4.4 StringBuilder提高效率原理图

当我们自己手动创建一个StringBuilder对象后，并仅对该对象进行操作（append），速度是非常快的

![](Images/image-20251114151050598.png)



- 所有要拼接的内容都会往同一个StringBuilder对象中放，不会创建很多无用的空间，节约内存

#### 2.4.5 StringBuilder源码分析

当我们new（创建）一个StringBuilder对象的时候，底层会默认创建一个容量16，长度为0的字节数组。（类比银行卡，容量：一张银行卡的容量可以存全世界的钱，长度：但实际上存的钱并没有那么多）

![](Images/image-20251114152038715.png)

当向StringBuilder对象append（abc）的时候，底层存储的其实是ASCII码表上对应的数据。此时长度为3，容量仍为16

![](Images/image-20251114152407322.png)

如果此时一次性存入的长度大于默认容量，就会进行自动扩容

扩容遵循一个原则：老容量*2+2

第一次扩容就是：老容量*2+2=34

此时就会创建一个新的字节数组，长度为26个，容量为34的新的字节数组

![](Images/image-20251114152858836.png)

第三种情况，如果一次性存入的长度就已经超过了默认扩容的容量(34)，那么容量就会以实际存入的长度为准。

此时直接存入26个英文字母+0～9阿拉伯数字，此时总共长度为36，已经大于34，那么就会直接创建一个长度36，容量也为36的字节数组。

![](Images/image-20251114153043398.png)

上面的小总结

![](Images/image-20251114153220155.png)

查看容量和长度的方法：

- StringBuilder sb = new StringBuilder();
  - 容量：int i = sb.capacity();
  - 长度：int j = sb.length();



通过查看源码能知道，其实StringBuiler有最大长度限制

也就是int的最大值

![](Images/image-20251114154923166.png)



#### 2.4.6 字符串原理总结

![](Images/image-20251114155503105.png)



### 2.5 StringBuffer

此章节是在学习完《多线程-同步方法》后补充的。

StringBuffer和StringBuilder几乎是一模一样的

​	StringBuffer在所有的成员方法中，都多了synchronized关键字

区别在于：StringBuilder在多线程中是不安全的，如果需要同步，则建议使用StringBuffer



两者如何选择？

代码是单线程的时候，且不需要考虑数据安全，就选择StringBuilder

代码在多线程环境下，且需要考虑数据安全，则选择StringBuffer

## 3.Math类

### 3.1 常见方法

- public static int abs(int a)
  - 返回参数的绝对值
    - 此方法有个小Bug，当传入的值是int的最小值时，会没有对应的正数匹配

![](Images/image-20251204192221487.png)

- public static double ceil(double a)
  - 向上取整（返回大于或等于参数的最小整数）
  - 即向正无穷大方向获取距离最近的整数
- public static double floor(double a)
  - 向下取整（返回小于或等于参数的最大整数）
  - 去尾法
  - 即向负无穷大发现获取距离最近的整数
- public static int round(float a)
  - 四舍五入（按照四舍五入返回最接近参数的int类型的值）
    - 下图可以看到-3.54最近的int类型值是-4

![](Images/image-20251204192626585.png)

- public static int max(int a, int b)
  - 获取两个int值中的较大值
- public static int min(int a, int b)
  - 获取两个int值中的较小值
- public static double pow(double a, double b)
  - 计算a的b次幂的值
- public static double sqrt(double a)
  - 计算a的平方根
- public static double cbrt(double a)
  - 计算a的立方根
- public static double random()
  - 返回一个[0.0 , 1.0)的随机值

![](Images/image-20251204203708233.png)



### 3.2 算法小题

#### 判断质数

一个整数的一对因子，一个必定小于等于平方根，另一个必定大于等于平方根

![](Images/image-20251204204231194.png)

代码：

```java
package com.company.test1;

public class Test2 {
    public static void main(String[] args) {

        System.out.println(isPrime(997));
        System.out.println(isPrimeOld(997));

    }

    public static boolean isPrime(int number){
        int count = 0;
        for (int i = 2; i <= Math.sqrt(number); i++) {
            count++;
            if (number % i == 0){
                return false;
            }
        }
        System.out.println("所用的循环次数："+count);
        return true;
    }

    public static boolean isPrimeOld(int number){
        int count = 0;
        for (int i = 2; i < number; i++) {
            count++;
            if (number % i == 0){
                return false;
            }
        }
        System.out.println("所用的循环次数："+count);
        return true;
    }
}

所用的循环次数：30
true
所用的循环次数：995
true
```

另一道

![](Images/image-20251204205452680.png)



## 4.System类

前言，系统时间的原点

![](Images/image-20251204221333548.png)

### 4.1 常用方法

- public static void exit(int status)

  - 终止当前正在运行的Java虚拟机，0表示正常退出，非零表示异常退出

- public static long currentTimeMillis()

  - 获取当前时间所对应的毫秒值（当前时间为0时区所对应的时间即就是英国格林尼治天文台旧址所在位置）

- public static void arraycopy(数据源数组, 起始索引, 目的地数组, 起始索引, 拷贝个数)

  - 数组拷贝

    - 也可以完成数组元素的删除操作

  - 注意点

    - 如果数据源数组和目的地数组都是基本数据类型，那么两者的类型必须保持一致，否则会报错

    - 在拷贝的时候需要考虑数组的长度，如果超出范围也会报错

    - 如果数据源数组和目的地数组都是引用数据类型，那么子类类型可以赋值给父类类型

      - ```java
        public class SystemDemo3 {
            public static void main(String[] args) {
                //public static void arraycopy(数据源数组，起始索引，目的地数组，起始索引，拷贝个数) 数组拷贝
                //细节:
                //1.如果数据源数组和目的地数组都是基本数据类型，那么两者的类型必须保持一致，否则会报错
                //2.在拷贝的时候需要考虑数组的长度，如果超出范围也会报错
                //3.如果数据源数组和目的地数组都是引用数据类型，那么子类类型可以赋值给父类类型
        
                Student s1 = new Student("zhangsan", 23);
                Student s2 = new Student("lisi", 24);
                Student s3 = new Student("wangwu", 25);
        
                Student[] arr1 = {s1, s2, s3};
                Person[] arr2 = new Person[3];
                //把arr1中对象的地址值赋值给arr2中
                System.arraycopy(arr1, 0, arr2, 0, 3);
        
                //遍历数组arr2
                for (int i = 0; i < arr2.length; i++) {
                    Student stu = (Student) arr2[i];
                    System.out.println(stu.getName() + "," + stu.getAge());
                }
            }
        }
        
        class Person {
            private String name;
            private int age;
        
            public Person() {
            }
        
            public Person(String name, int age) {
                this.name = name;
                this.age = age;
            }
        
            /**
             * 获取
             *
             * @return name
             */
            public String getName() {
                return name;
            }
        
            /**
             * 设置
             *
             * @param name
             */
            public void setName(String name) {
                this.name = name;
            }
        
            /**
             * 获取
             *
             * @return age
             */
            public int getAge() {
                return age;
            }
        
            /**
             * 设置
             *
             * @param age
             */
            public void setAge(int age) {
                this.age = age;
            }
        
            public String toString() {
                return "Person{name = " + name + ", age = " + age + "}";
            }
        }
        
        
        class Student extends Person {
        
            public Student() {
            }
        
            public Student(String name, int age) {
                super(name, age);
            }
        }
        ```



## 5.Runtime类

​	Runtime表示Java中运行时对象，可以获取到程序运行时设计到的一些信息

### 5.1 常用方法

- public static Runtime getRuntime()
  - 当前系统的运行环境对象
- public void exit(int status)
  - 停止虚拟机，之前学习的System.exit()中底层调用的就是这个方法
- public int availableProcessors()
  - 获得CPU的线程数
- public long maxMemory()
  - JVM能从系统中获取总内存大小（单位byte）
- public long totalMemory()
  - JVM已经从系统中获取总内存大小（单位byte）
- public long freeMemory()
  - JVM剩余内存大小（单位byte）
- public Process exec(String command)
  - 运行cmd命令



## 6.Object类

​	Object是Java中的顶级父类。所有的类都直接或间接的继承于Object类

​	Object类中的方法可以被所有子类访问

一般情况下我们很少去主动的创建Object类的对象，调用其对应的方法。更多的是创建Object类的某个子类对象，然后通过子类对象调用Object类中的方法。

### 6.1 常用方法

Object类中没有成员变量，也就没有带参构造。因为Java中没有一个共性是所有类都共有的，所以没有成员变量

也就解释了，为什么任何一个类的构造方法中，第一行有一个隐藏的super()代码【默认访问父类的无参构造】，因为顶级父类Object中没有有参构造



先说三个常用，其余需要运用到后面的知识，再补充

- public String toString()

  - 返回对象的字符串表示形式
  - 打印对象的时候，直接输出语句打印对象也是一样的地址值，因为底层调用的就是toString()
  - System.out.println()
    - System:类
    - out:静态变量
    - System.out:简单理解就是获取打印的对象
    - println():方法，参数是表示打印的内容
    - 核心逻辑：
      - 当我们打印一个对象的时候，底层会调用对象的toString方法，把对象变成字符串。然后再打印在控制台上，打印完毕换行处理
    - 通常情况下，**在实体类中会重写toString()方法，让其直接返回对象的属性值。在重写的方法中，把对象的属性值进行拼接**。

- public boolean equals(Object obj)

  - 比较两个对象地址值是否相等

  - 同样可以在实体类中重写，重写之后比较的就是内部的属性值

  - ```java
    package com.company.test;
    
    public class Test2 {
        public static void main(String[] args) {
            String s = "abc";
            StringBuilder sb = new StringBuilder("abc");
            System.out.println(s.equals(sb)); // false
            /*
            * 因为equals方法是被s字符串调用的
            * 所以equals需要看String类中的
            * 而String类中的equals方法，是先判断参数是否为字符串
            * 如果是字符串，那就再比较内部的属性
            * 如果不是则直接返回false
            * */
    
            System.out.println(sb.equals(s)); // false
            /*
            * 这里的equals方法则是被sb对象调用的，其本身没有，继承的父类也没有，那就只能是顶级父类Object中的
            * Object中的equals是直接用 == 比较的地址值
            * s在串池中，而sb不在，两者的地址值一定是不一样的，则是false
            * */
        }
    }
    ```

    

- protected Object clone(int a)

  - 对象克隆

  - 首先需要在Javabean(实体类)类中重写Object父类中的clone方法

  - 然后Javabean类还需实现一个Cloneable的接口

    - Cloneable：该接口没有抽象方法
      表示当前的接口是一个标记性接口
      现在Cloneable表示一旦实现了，那么当前类的对象就可以被克隆
      如果没有实现，当前类的对象就不能克隆
  - 最后创建原对象并调用clone方法就可以了

### 6.2 对象克隆clone

把A对象的属性值完全拷贝给B对象，也叫对象拷贝，对象复制

示例代码：

```java
// Javabean类
package com.company.clonetest;

import java.util.StringJoiner;

/*
* Cloneable：该接口没有抽象方法
* 表示当前的接口是一个标记性接口
* 现在Cloneable表示一旦实现了，那么当前类的对象就可以被克隆
* 如果没有实现，当前类的对象就不能克隆
* */
public class User implements Cloneable{

    // 游戏角色
    private int id;

    // 用户名
    private String username;

    // 密码
    private String password;

    // 游戏图片
    private String path;

    // 游戏进度
    private int[] data;

    public User() {
    }

    public User(int id, String username, String password, String path, int[] data) {
        this.id = id;
        this.username = username;
        this.password = password;
        this.path = path;
        this.data = data;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getPath() {
        return path;
    }

    public void setPath(String path) {
        this.path = path;
    }

    public int[] getData() {
        return data;
    }

    public void setData(int[] data) {
        this.data = data;
    }

    @Override
    public String toString() {
        return "角色编号为：" + id + "， 用户名：" + username + "， 密码：" + password + "， 游戏图片：" + path + "， 进度：" + arrToString();
    }

    public String arrToString() {
        StringJoiner sj = new StringJoiner(",", "[", "]");
        for (int i = 0; i < data.length; i++) {
            sj.add(data[i] + "");
        }
        return sj.toString();
    }

    @Override
    protected Object clone() throws CloneNotSupportedException {
        // 调用父类中的clone方法
        // 相当于让Java帮我们克隆一个对象，并把克隆之后的对象返回出去
        return super.clone();
    }
}
// 测试类
package com.company.clonetest;

public class Test {
    public static void main(String[] args) throws CloneNotSupportedException {
        int[] data = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};
        User u1 = new User(1, "zhangsan", "123", "girl7", data);

        User u2 = (User) u1.clone();

        System.out.println(u1);
        System.out.println(u2);

    }
}
```



#### 6.2.1 对象克隆的内存图

这是原对象的内存图

![](Images/image-20251205144142166.png)

克隆会有两种方式

##### 浅克隆（浅拷贝）

第一种：浅克隆

先创建一个对象，然后

基本数据类型会直接拷贝过来，而引用数据类型则会拷贝其的地址值

这种情况下，如果其中一个对象改变了地址值记录的数据，另一个对象也会跟着改变

第一种克隆的特点是：直接拷贝，基本数据类型直接拷贝变量记录的数据值，引用数据类型会直接拷贝变量记录的地址值

![](Images/image-20251205144358549.png)

##### 深克隆（深拷贝）

第二种：深克隆

仍然是先创建一个对象，然后基本数据类型也是会直接拷贝过来，

但是引用数据类型就不会拷贝地址值了，而是会在内存中重新再创建一个对象

以数组为例，深克隆会在内存中重新创建一个数组，并把原数组的数据拷贝到新数组中

原来的对象仍然是0x0044，克隆后的新对象则是0x0055，两者之间互不影响

![](Images/image-20251205145322735.png)

而针对于字符串则具有特殊性，只要不是手动new的，都是直接在串池中进行管理（相同的字符串会复用）

![](Images/image-20251205145615545.png)



##### 小结

Object类的clone方法默认是浅克隆

![](Images/image-20251205145746252.png)

#### 6.2.2 如何重写为深克隆



示例代码：

```java
@Override
protected Object clone() throws CloneNotSupportedException {
    // 调用父类中的clone方法
    // 相当于让Java帮我们克隆一个对象，并把克隆之后的对象返回出去
//  return super.clone();

    // 修改为深克隆

    // 首先获取到原数组
    int[] data = this.data;
    // 创建一个新的数组
    int[] newData = new int[data.length];
    // 遍历数组赋值即可
    for (int i = 0; i < data.length; i++) {
        newData[i] = data[i];
    }
    // 调用父类的clone方法
    User u = (User) super.clone();
    // 但是由于父类的clone是浅克隆，需要手动改变新数组的地址值
    u.data = newData;
    return u;
}
```



### 6.3 Object总结



![](Images/image-20251205152007318.png)



## 7.Objects类

​	Objects是一个工具类，提供了一些方法去完成一些功能

​	其在java.util包下的，用的时候需要导包

### 7.1 常用方法

- public static boolean equals(Object a, Object b)
  - 先做非空判断，再比较两个对象
- public static boolean isNull(Object obj)
  - 判断对象是否为null，为null返回true
- public static boolean nonNull(Object obj)
  - 判断对象是否为null，为null返回false
- public static String toString(object obj)
  - 获取对象的字符串表现形式



需要了解的：

我们要了解的Objects类中的常见方法如下所示：

```java
public static <T> T requireNonNull(T obj)					// 检查对象是否不为null,如果为null直接抛出异常；如果不是null返回该对象；
public static <T> T requireNonNullElse(T obj, T defaultObj) // 检查对象是否不为null，如果不为null，返回该对象；如果为null返回defaultObj值
public static <T> T requireNonNullElseGet(T obj, Supplier<? extends T> supplier)	// 检查对象是否不为null，如果不为null，返回该对象；如果															 // 为null,返回由Supplier所提供的值
```

上述方法中的T可以理解为是Object类型。



## 8.BigInteger类

### 8.1 前言

​	平时在存储整数的时候，Java中默认是int类型，int类型有取值范围：-2147483648 ~ 2147483647。如果数字过大，我们可以使用long类型，但是如果long类型也表示不下怎么办呢？

​	就需要用到BigInteger，可以理解为：大的整数。

​	有多大呢？理论上最大到42亿的21亿次方

​	基本上在内存撑爆之前，都无法达到这个上限。

### 8.2 常用构造方法

- public BigInteger(int num, Random rnd)
  - 获取随机大整数，范围：[0 ~ 2的num次方-1]
- public BigInteger(String val)
  - 获取制定的大整数
- public BigInteger(String val, int radix)
  - 获取制定进制的大整数
    - val是字符串形式的整数，abc或者小数都会报错
    - radix是进制
  - 细节
    - 字符串中的数字必须是整数
    - 字符串中的数字必须要跟进制吻合
      - 比如二进制只能有0和1

下面这个不是构造，而是一个静态方法获取BigInteger对象

- public static BigInteger valueOf(long val) 
  - 静态方法获取BigInteger的对象，内部有优化
  - 与第二个直接获取制定的大整数相比，这个范围要小，因为参数是long类型的
  - 在内部对常用的数字：-16 ～ 16 进行了优化

细节：**对象一旦创建，内部记录的值不能发生改变**。

**构造方法小结：**

* 如果BigInteger表示的数字没有超出long的范围，可以用静态方法获取。
* 如果BigInteger表示的超出long的范围，可以用构造方法获取。
* 对象一旦创建，BigInteger内部记录的值不能发生改变。 
* 只要进行计算都会产生一个新的BigInteger对象

### 8.3 常用成员方法

- public BigInteger add(BigInteger val)
  - 加法
- public BigInteger subtract(BigInteger val)
  - 减法
- public BigInteger multiply(BigInteger val)
  - 乘法
- public BigInteger divide(BigInteger val)
  - 除法，获取商
- public BigInteger[] divideAndRemainder(BigInteger val)
  - 除法，获取商和余数
- public boolean equals(Object x)
  - 比较是否相同
- public BigInteger pow(int exponent)
  - 次幂，次方
- public BigInteger max/min(BigInteger val)
  - 返回较大值/较小值
  - 底层中会直接返回较大或较小值，而不会创建新的BigInteger对象
- public int intValue(BigInteger val)
  - 转为int类型整数，超出范围数据有误

### 8.4 底层存储方式

1、对于计算机而言，其实是没有数据类型的概念的，都是010101

2、数据类型是编程语言自己规定的

底层中的`final int[] mag;`会把其拆分成很多小段，每个小段会都会单独的放入到此数组中。然后

首先会把其变成二进制的补码，从右往左分组，每32位分为一组

![](Images/image-20251205192627106.png)

分别把分组的二进制补码转成各自的十进制数字，然后存入到数组中

![](Images/image-20251205193226061.png)

然后正负号则是通过另一个变量 `final int signum;`来存储的

![](Images/image-20251205193818562.png)

### 8.5 BigInteger存储上限

数组的最大长度是int的最大值：2147483647

数组中每一位能表示的数字：-2147483648 ～ 2147483647

也就是

数组中最多能存储元素个数：21亿多

数组中每一位能表示的数字：42亿多

即：BigInteger能表示的最大数字为：42亿的21亿次方



### 小结

![](Images/image-20251205194242353.png)

## 9.BigDecimal类

作用：**表示较大的小数**和**解决小数运算精度失真问题**。

### 9.1 前言

计算机中不管是运算还是存储，都是转成二进制再进行操作的

比如十进制：69.875；整数部分是：0100 0101；小数部分是：111

![](Images/image-20251208111829941.png)

整数部分的权（2的几次幂）是0 1 2 3 4这样依次递增的

而小数部分的权是-1 -2 -3这样依次递减

![](Images/image-20251209100113141.png)

****

0.875的小数比较特殊，刚好可以用111表示

此时如果更换为0.9，那么就需要45位的二进制才能表示

![](Images/image-20251209100420822.png)

0.226则更长了，需要55位的二进制才能表示

![](Images/image-20251209100904072.png)

这是因为Java中小数类型有float和double，而小数部分的bit位数float是23个，double是52个

![](Images/image-20251209101042422.png)

因此，小数在计算机存储的时候就有可能是不精确的了，0.226最后三位被舍弃了，不精确的数字去参与运算，那结果也只能是不精确的了

****

那么Java就提供了一个BigDecima的类用于小数的**精确计算**。

### 9.2 常用构造方法

- public BigDecimal(int val)
  - 将int转换为BigDecimal
- public BigDecimal(long val)
  - 将long转换为BigDecimal
- public BigDecimal(String val)
  - 将BigDecimal的字符串表示形式转换为BigDecimal
  - 此方法通常是用作将float和double类型转换为BigDecimal首选方法
    - 如果选择public BigDecimal(float val)或者public BigDecimal(double val)则仍有可能是不精确的

下面这个不是构造，而是一个静态方法获取BigDecimal对象

- public static BigDecimal valueOf(double/long val)
  - 此方法如果传入的是整数，比如10实际上运算的时候用的是10.0参与运算

而public BigDecimal(String val)和public static BigDecimal valueOf(double val)是最常用的构造方法。

细节：

- 如果要表示的数字不大且没有超出double的取值范围，建议使用静态方法
- 如果要表示的数字很大且超出了double的取值范围，建议使用构造方法
- 在静态方法底层中，Java已经用static修饰了创建0-10的整数对象（随着类的加载而加载）。如果我们传递的是[0,10]之间的整数，那么方法会返回已经创建好的对象，不会重新new



### 9.3 常用成员方法

- public static BigDecimal valueOf(double val)
  - 获取对象
- public BigDecimal add(BigDecimal val)
  - 加法
- public BigDecimal subtract(BigDecimal val)
  - 减法
- public BigDecimal multiply(BigDecimal val)
  - 乘法
- public BigDecimal divide(BigDecimal val)
  - 除法
  - 此方法只能用除得尽的情况，比如10/2，10/4
  - 如果是10/3则会报错:java.lang.ArithmeticException: Non-terminating decimal expansion; no exact representable decimal result(没有精确的可表示的十进制结果).
- public BigDecimal divide(BigDecimal val, 精确几位, 舍入模式)
  - 除法
  - 舍入模式。这里有两个类可以作为参数：一是BigDecimal中的常量，二是RoundingMode枚举类型。其中BigDecimal在JDK9及以后是过时的
  - 这里介绍RoundingMode下的常用的
    - RoundingMode.UP:远离0方向舍入的舍入模式（直接进一）
      - 正数是远离0，比如1.1舍入就是：2
      - 负数也是远离0，比如-1.2舍入就是：-2
    - RoundingMode.FLOOR:向负无穷大方向舍入的舍入模式（直接删除）
      - 正数向负无穷大，比如1.9舍入就是1
      - 负数也向负无穷大，比如-1.9舍入就是-2
    - RoundingMode.HALF_UP:四舍五入
  - 不常用的
    - RoundingMode.DOWN:向0方向舍入的舍入模式
      - 正数是向0，比如1.9舍入就是：1
      - 负数也是向0，比如-1.9舍入就是：-1
    - RoundingMode.CEILING:向正无穷大方向舍入的舍入模式
      - 正数时向无穷大，比如1.1舍入就是2
      - 负数也是向无穷大，比如-1.9舍入就是-1
    - RoundingMode.HALF_DOWN:向最接近数字方向舍入的舍入模式
      - 与HALF_UP的区别在于对0.5的处理
      - HALF_UP的0.5是进一，即1.5舍入后是2；HALF_DOWN的0.5是退一，1.5舍入后是1

### 9.4 BigDecimal底层存储方式

BigDecimal和BigInteger存储方式并不一样。BigIteger是每32位为一组

而BigDecimal则是先遍历该数字字符串，拿到每一个字符

![](Images/image-20251209120545227.png)

#### JDK9及以后：

拿到每一个字符后，再把每个字符转换成对应的ASCII码表代表的数值进行存储

BigDecimal底层是一个byte数组

![](Images/image-20251209120817558.png)

123.226也是如此，先遍历拿到每个字符，然后再转换成对应的ASCII码表的数值并放入数组中存储

![](Images/image-20251209121049183.png)

负数的话，底层会存储《负数符号》对应的ASCII码表的数值，正数的话则不会存储正数符号

![](Images/image-20251209121241949.png)



#### JDK8及以前：

拿到每一个字符后，直接进行存储，底层是一个char数组

![](Images/image-20251209122237729.png)

#### 存储上限

然后BigDecimal存储也是有上限的，数字的上限是int类型的最大值

也就是说，如果要记录的小数长度超过了int的最大值（21亿多），那也就无法记录了，但是目前电脑内存无法存储那么大的数字



## 10.正则表达式

### 10.1 引入

在Java中，我们经常需要验证一些字符串，例如：年龄必须是2位的数字、用户名必须是8位长度而且只能包含大小写字母、数字等。

正则表达式就是用来验证各种字符串的规则。它内部描述了一些规则，我们可以验证用户输入的字符串是否匹配这个规则。

举例：

- 先看一个不使用正则表达式验证的例子：下面的程序让用户输入一个QQ号码，我们要验证：

  - QQ号码必须是5--15位长度

  - 而且必须全部是数字

  - 而且首位不能为0

```java
package com.itheima.a08regexdemo;

public class RegexDemo1 {
    public static void main(String[] args) {
        /* 假如现在要求校验一个qq号码是否正确。
            规则:6位及20位之内，日不能在开头，必须全部是数字。
            先使用目前所学知识完成校验需求然后体验一下正则表达式检验。
        */

        String qq ="1234567890";
        System.out.println(checkQQ(qq));

        System.out.println(qq.matches("[1-9]\\d{5,19}"));

    }

    public static boolean checkQQ(String qq) {
        //规则:6位及20位之内，日不能在开头，必须全部是数字 。
        //核心思想:
        //先把异常数据进行过滤
        //下面的就是满足要求的数据了。
        int len = qq.length();
        if (len < 6 || len > 20) {
            return false;
        }
        //0不能在开头
        if (qq.startsWith("0")) {
            return false;
        }
        //必须全部是数字
        for (int i = 0; i < qq.length(); i++) {
            char c = qq.charAt(i);
            if (c < '0' | c > '9') {
                return false;
            }
        }
        return true;
    }
}
```

- 使用正则表达式验证：

```java
public class Demo {
    public static void main(String[] args) {
        String qq ="1234567890";
        System.out.println(qq.matches("[1-9]\\d{5,19}"));
    }
}
```



### 10.2 作用与使用

- 作用一：**校验字符串是否满足规则**
- 作用二：**在一段文本中查找满足要求的内容**

作用一的使用：

- `public boolean matches(String regex)`
  - 判断是否与正则表达式匹配，匹配返回true

作用一的使用技巧：

- 拿着一个正确的数据，从左到右依次去写
  - 比如判断手机号：13112345678
    - `String regex = "1[3-9]\\d{9}";`
    - 表示第一位只能是1，第二位是3～9之间，第三位到第十一位是数字就可以了

### 10.3 字符类

字符类（只匹配一个字符）

- `[abc]`
  - 只能是a、b、c
- `[^abc]`
  - ^是《取反》的意思
  - 除了a、b、c之外的任意字符
- `[a-zA-Z]`
  - 字符串在《a～z和A～Z的两个范围之内》都可以
- `[a-d[m-p]]`
  - 方括号嵌套表示《或者》的意思
  - a～d的范围或者m～p到范围
- `[a-z&&[def]]`
  - &&表示《而且》的意思
  - 这里的规则是表示：前后两个条件的交集
  - 首先满足a～z之间的字符，然后还需满足是d、e、f三个字符
  - 结果其实就是d、e、f
  - 注意点：要表示且必须是&&，不能是&，如果只写了一个&则表示它本身符号的意思
- `[a-z&&[^bc]]`
  - 表示a-z和非bc的交集
  - 等同于：[ad-z]/[a[d-z]]
- `a-z&&[^m-p]]`
  - 表示a-z和非mnop的交集
  - 等同于：[a-lq-z]/[a-l[q-z]]

### 10.4 预定义字符

和字符类一样，都只能匹配一个字符

在Java中，反斜线`\`，是转义字符，改变后面那个字符原本的含义

- `.`
  - 任意字符
- `\d`
  - 一个数字：[0-9]
- `\D`
  - 非数字：`[^0-9]`
- `\s`
  - 一个空白字符：`[\t\n\x0B\f\r]`，加上空格
    - `\t`，ACSII码：9
      - 水平制表符（tab）
    - `\n`，ACSII码：10
      - 换行符
    - `\x0B`，ACSII码：11
      - 垂直制表符（源自打字机时代），作用是将光标向下移动到下一个垂直制表符
    - `\f`，ACSII码：12
      - 换页符
    - `\r`，ACSII码：13
      - 回车符
    - 空格，ACSII码：32
- `\S`
  - 非空白字符：`[^\s]`
- `\w`
  - `[a-zA-Z_0-9]`英文、数字、下划线
- `\W`
  - 一个非单词字符：`[^\w]`



### 10.5 逻辑运算符

- 语法示例：
  1. &&：并且
  2. |    ：或者
  3. \  ：转义字符



### 10.6 数量词



- X?
  - X出现，一次或零次
- X*
  - X出现，零次或多次
- X+
  - X出现，一次或多次
- X{n}
  - X出现，正好n次
- X{n,}
  - X出现，至少n次
- X{n,m}
  - X出现，至少n但不超过m次

### 10.7 扩展知识

#### 忽略大小写的书写方式

- `(?i)xx`：(?i)会忽略后面所有字符的大小写
- 如果只想对某个字符忽略大小写，可以：`a((?i)b)c`
  - 比如：`a(?i)Bc`，a必须大写，然后bc可大写可小写

#### 分组及分组思想（重要）

PS：非捕获分组的小括号是不占用组号的

![](Images/image-20251211191842213.png)

##### 捕获分组

后续还要继续使用本组的数据

**正则内部使用：`\\组号`**。

**正则外部使用：`$组号`**。

- 每组是有组号的，也就是序号
  - 规则1:从1开始，连续不间断
  - 规则2:以左括号为基准，最左边的是第一组，其次为第二组，以此类推
    - 举例：(\d+(\D+))(\d+)中的\D+是第二组

![](Images/image-20251211170932408.png)

- `\\组号`：表示把第n组的内容拿出来再用一次

##### 非捕获分组

分组之后不需要再用本组数据，仅仅是把数据括起来

需要注意的是，这个非捕获分组的小括号是不占用组号的！



示例代码

```java
package com.company.test;

public class Demo8 {
    public static void main(String[] args) {
        //需求1:判断一个字符串的开始字符和结束字符是否一致?只考虑一个字符
        //举例: a123a b456b 17891 &abc& a123b(false)

        //需求2:判断一个字符串的开始部分和结束部分是否一致?可以有多个字符
        //举例: abc123abc b456b 123789123 &!@abc&!@ abc123abd(false)

        //需求3:判断一个字符串的开始部分和结束部分是否一致?开始部分内部每个字符也需要一致
        //举例: aaa123aaa bbb456bbb 111789111 &&abc&&

        // 运用分组的知识
        // 需求1
        // \\组号，就表示把第n组的内容拿出来再用一次
        String regex1 = "(.).+\\1";
        System.out.println("a123a".matches(regex1));
        System.out.println("b456b".matches(regex1));
        System.out.println("17891".matches(regex1));
        System.out.println("&abc&".matches(regex1));
        System.out.println("a123b".matches(regex1));
        System.out.println("===========================");

        // 需求2
        String regex2 = "(.+).+\\1";
        System.out.println("abc123abc".matches(regex2));
        System.out.println("b456b".matches(regex2));
        System.out.println("123789123".matches(regex2));
        System.out.println("&!@abc&!@".matches(regex2));
        System.out.println("abc123abd".matches(regex2));
        System.out.println("===========================");

        // 需求3
        /*
        * 思路顺序1
        * 首先是(.)首字符为一组
        * 然后\\1表示重复的内容
        * *则表示出现0次或多次
        * 那么合起来理解就是，任意首字符(.)需要重复出现0次或多次
        * */
        String regex3a = "(.)\\1*";
        /*
        * 思路顺序2
        * (.)\1*.+:这里的最后一个点就是表示中间的内容，.+就表示出现一次或多次
        * 然后结束的部分需要一致，那么此时就需要拿(.)\1*这一部分的数据重复使用
        * (.)\1*.+\组号：这里的组号就需要填(.)\1*这一部分的组号，但此时还没有加上小括号将其分为一组
        * 加上小括号之后就是((.)\1*).+\组号
        * 此时！由于在之前的组号1左括号又多了一个左括号，那么相当于原来的组号1变成了组号2，正则表达式也就需要相应的发生改变
        * 改变成：((.)\2*).+\组号。因为此时\2才表示的(.)首字符的重复内容
        * */
        String regex3b = "((.)\\1*).+\\组号";
        // 思路顺序3
        // (.)：表示首字符为一组
        // \\2: 把首字母拿出来再次使用
        // *:   作用于\\2，表示后面重复的内容出现0次或多次
        // \\1也就表示的之前的《(.)\1*这一部分的数据》
        // 最后也就形成了regex3的正则表达式
        String regex3 = "((.)\\2*).+\\1";
    }
}
```

示例代码：

```java
package com.company.test;

public class Demo9 {
    public static void main(String[] args) {
        String str = "我要学学编编编编程程程程程程";
        // 替换为：我要学编程
        // 核心思想：就是把里面重复的内容给去掉

        // (.):表示把重复内容的首个字符看做一组
        // \\1:表示首字符再次出现
        // +:  表示出现一次或多次
        // $组号：表示把正则表达式中第一组的内容再拿出来用，只不过是在正则表达式外使用
        String s = str.replaceAll("(.)\\1+", "$1");
        System.out.println(s);
    }
}
```



##### 分组总结



![](Images/image-20251211194423310.png)



### 10.8 Regex小练习

一个小的新知识：

- ^是字符串的开始标志，$是字符串结束标志，如果使用String.matches()方法则可以不写这两个
  - 举例：qq号的正则表达式：`String regexTest = "^[1-9][0-9]{4,10}$";`

需求：

​	请编写正则表达式验证用户输入的手机号码是否满足要求。

​	请编写正则表达式验证用户输入的邮箱号是否满足要求。

​	请编写正则表达式验证用户输入的电话号码是否满足要求。

​	验证手机号码 13112345678 13712345667 13945679027 139456790271

​	验证座机电话号码 020-2324242 02122442 027-42424 0712-3242434

​	验证邮箱号码 3232323@qq.com zhangsan@itcast.cnn dlei0009@163.com dlei0009@pci.com.cn

```java
public class RegexDemo4 {
    public static void main(String[] args) {
				//邮箱号码
        //3232323@qq.com zhangsan@itcast.cnn dlei0009@163.com dlei0009@pci.com.cn
        //思路:
        //在书写邮箱号码正则的时候需要把正确的数据分为三部分
        //第一部分:@的左边 \\w+
        //      任意的字母数字下划线，至少出现一次就可以了
        //第二部分:@ 只能出现一次
        //第三部分:
        //      3.1         .的左边[\\w&&[^_]]{2,6}
        //                  任意的字母加数字，总共出现2-6次(此时不能出现下划线)
        //      3.2         . \\.
        //      3.3         大写字母，小写字母都可以，只能出现2-3次[a-zA-Z]{2,3}
        //      我们可以把3.2和3.3看成一组，这一组可以出现1次或者两次
        String regex3 = "\\w+@[\\w&&[^_]]{2,6}(\\.[a-zA-Z]{2,3}){1,2}";
        System.out.println("3232323@qq.com".matches(regex3));
        System.out.println("zhangsan@itcast.cnn".matches(regex3));
        System.out.println("dlei0009@163.com".matches(regex3));
        System.out.println("dlei0009@pci.com.cn".matches(regex3));
    }
}
```

### 10.9 Regex小总结



![](Images/image-20251209212111310.png)

![](Images/image-20251209213119280.png)



### 10.10 数据爬取

#### 10.10.1 本地数据爬取

Pattern：表示正则表达式
Matcher：文本匹配器，作用按照正则表达式的规则去读取字符串，从头开始读取。
         	在大串中去找符合匹配规则的子串。



示例代码：

引入代码

```java
package com.company.test;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Demo3 {
    public static void main(String[] args) {
        // 获取所有的JavaXX
        String str = "Java自从95年问世以来，经历了很多版本，目前企业中用的最多的是Java8和Java11，" +
                "因为这两个是长期支持版本，下一个长期支持版本是Java17，相信在未来不久Java17也会逐渐登上历史舞台";

        // 本地爬取数据
        // 1、先获取正则表达式的对象（只能通过静态方法获取，无法new）
        Pattern regex = Pattern.compile("Java\\d{0,2}");
        // 2、再获取文本匹配器的对象（通过正则表达式的对象去获取）
        // matcher：文本匹配器的对象
        // str：大串
        // regex：正则表达式(规则)
        // 这段代码就是：matcher要在str中找到符合regex规则的小串
        Matcher matcher = regex.matcher(str);

        // 该方法会从文本匹配器从头开始读区，寻找是否有满足规则的子串
        // 如果没有，返回false
        // 如果有，返回true。并且在find()方法底层中还会记录符合规则子串的（起始索引） 和 （结束索引+1）
        matcher.find();

        // 当如果找到了，可以通过group()方法获取到当前符合规则的子串对象
        String s = matcher.group();
        System.out.println(s);
        // 完全的一个步骤下来会找到一个符合规则的字符串


        // 下面还需重复步骤继续获取
        // 第二次通过find()方法继续获取下一个符合规则的小串
        matcher.find();
        String s2 = matcher.group();
        System.out.println(s2);

        // 由此可以知道，每一个步骤是获取一个，那此时就需要用循环来解决
    }
}
```



最终代码

```java
package com.company.test;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Demo3 {
    public static void main(String[] args) {
        // 获取所有的JavaXX
        String str = "Java自从95年问世以来，经历了很多版本，目前企业中用的最多的是Java8和Java11，" +
                "因为这两个是长期支持版本，下一个长期支持版本是Java17，相信在未来不久Java17也会逐渐登上历史舞台";

        // 本地爬取数据
        // 1、获取正则表达式对象
        Pattern p = Pattern.compile("Java\\d{0,2}");
        // 2、获取文本匹配器对象
        Matcher matcher = p.matcher(str);
        // 循环获取所有符合规则的字符串
        while (matcher.find()){
            String s = matcher.group();
            System.out.println(s);
        }
    }
}

```



#### 10.10.2 网络数据爬取（了解）

需求：

​	把连接:https://m.sengzan.com/jiaoyu/29104.html?ivk sa=1025883i中所有的身份证号码都爬取出来。

代码示例：

```java
public class RegexDemo7 {
    public static void main(String[] args) throws IOException {
        /* 扩展需求2:
            把连接:https://m.sengzan.com/jiaoyu/29104.html?ivk sa=1025883i
            中所有的身份证号码都爬取出来。
        */

        //创建一个URL对象
        URL url = new URL("https://m.sengzan.com/jiaoyu/29104.html?ivk sa=1025883i");
        //连接上这个网址
        //细节:保证网络是畅通
        URLConnection conn = url.openConnection();
      	//创建一个对象去读取网络中的数据
        BufferedReader br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
        String line;
        //获取正则表达式的对象pattern
        String regex = "[1-9]\\d{17}";
        Pattern pattern = Pattern.compile(regex);//在读取的时候每次读一整行
        while ((line = br.readLine()) != null) {
            //拿着文本匹配器的对象matcher按照pattern的规则去读取当前的这一行信息
            Matcher matcher = pattern.matcher(line);
            while (matcher.find()) {
                System.out.println(matcher.group());
            }
        }
        br.close();
    }
}
```



#### 10.10.3 带条件的数据爬取

首先是占位符：`?`

然后有三个符号分别有三个意思

- `?=`
  - 比如正则表达式：`((?i)Java)(?=8|11|17)`。
    - 这里获取的就是符合Javaxx的字符串，但是只会获取到=号前面的Java
- `?:`
  - 比如正则表达式：`((?i)Java)(?:8|11|17)`。
    - 这里获取的就是符合Javaxx的字符串，是完整的数据即Javaxx
- `?!`
  - 比如正则表达式：`((?i)Java)(?!8|11|17)`。
    - 这里获取的就是去除了?后面字符的Java字符串，

示例代码：

```java
package com.company.test;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Demo5 {
    public static void main(String[] args) {
        String str = "java自从95年问世以来，经历了很多版本，" +
                "目前企业中用的最多的是Java8和JAva11，因为这两个是长期支持版本，" +
                "下一个长期支持版本是JAVa17，相信在未来不久JAVA17也会逐渐登上历史舞台。";

        // 要求1:爬取版本号为8，11.17的Java文本，但是只要Java，不显示版本号。
        // (?i)就是忽略后面所有字符或者小括号内的字符串的大小写
        // (?=8|11|17)
        // ?是占位符，指的是前面java这个字符串
        // =8|11|17 表示的是java后面拼上字符8或者11或者17
        // 此规则获取的是：必须符合JavaXX规则的?(Java)占位符
        // 或者是获取的是《=号前面的((?i)Java)这个数据》，也就是占位符?指代的数据
        String regex1 = "((?i)Java)(?=8|11|17)";
        Pattern p1 = Pattern.compile(regex1);
        Matcher m1 = p1.matcher(str);
        while (m1.find()){
            System.out.println(m1.group());
        }
        System.out.println("==========================================");
        // 要求2:爬取版本号为8，11，17的Java文本。正确爬取结果为：Java8 Java11 Java17 Java17
        // 这里是获取符合规则JavaXX的所有子串
        // 其中冒号:是表示获取《完整的数据》
        String regex2 = "((?i)Java)(?:8|11|17)";
        // 这里也可以用老的写法
        String oldRegex2 = "((?i)Java)(8|11|17)";
        Pattern p2 = Pattern.compile(regex2);
        Matcher m2 = p2.matcher(str);
        while (m2.find()){
            System.out.println(m2.group());
        }
        System.out.println("==========================================");
        // 要求3:爬取除了版本号为8，11，17的Java文本。
        // !的意思就是去除占位符?后面的数据
        String regex3 = "((?i)Java)(?!8|11|17)";
        Pattern p3 = Pattern.compile(regex3);
        Matcher m3 = p3.matcher(str);
        while (m3.find()){
            System.out.println(m3.group());
        }
    }
}
```



#### 10.10.4 贪婪爬取和非贪婪爬取

**Java中默认是贪婪爬取**。

贪婪爬取：在爬取数据的时候尽可能的《多》获取数据

非贪婪爬取：在爬取数据的时候尽可能的《少》获取数据

只写`《+加号》或《*星号》`表示贪婪匹配

如果在`《+加号》或《*星号》`后面加`《?问号》`表示非贪婪爬取

举例：对于某字符串abbbbbbbbbbbbaaaaaaaaaaaaaaaaaa
如果获取数据：ab+
贪婪爬取获取结果:abbbbbbbbbbbb
非贪婪爬取获取结果:ab

```java
package com.company.test;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Demo6 {
    public static void main(String[] args) {
        String str = "Java自从95年问世以来，abbbbbbbbbbbbaaaaaaaaaaaaaaaaaa" +
                "经历了很多版木，目前企业中用的最多的是]ava8和]ava11，因为这两个是长期支持版木。" +
                "下一个长期支持版本是Java17，相信在未来不久Java17也会逐渐登上历史舞台";

        // 贪婪爬取
        String regex1 = "ab+";
        // 非贪婪爬取
        String regex2 = "ab+?";

        Pattern p1 = Pattern.compile(regex1);
        Matcher m1 = p1.matcher(str);
        while (m1.find()){
            System.out.println(m1.group());
        }
    }
}
```



### 10.11 正则表达式在字符串方法中的使用

- `public boolean matches(String regex)`
  - 判断是否与正则表达式匹配，匹配返回true
- `public String replaceAll(String regex, String newStr)`
  - 按照正则表达式的规则进行替换
- `public String[] split(String regex)`
  - 按照正则表达式的规则切割字符串



替换和切割的示例代码

```java
package com.company.test;

public class Demo7 {
    public static void main(String[] args) {
        String s = "小诗诗dqwefqwfqwfwq12312小丹丹dqwefqwfqwfwq12312小惠惠";

        // 要求1:把字符串中三个姓名之间的字母替换为vs
        // 要求2:把字符串中的三个姓名切割出来

        // 替换
        String regexReplace = "[\\w&&[^_]]+";
        String result1 = s.replaceAll(regexReplace, "vs");
        System.out.println(result1);

        // 切割
        String regexSplit = "[\\w&&[^_]]+";
        String[] arrStr = s.split(regexSplit);
        for (int i = 0; i < arrStr.length; i++) {
            System.out.println(arrStr[i]);
        }

    }
}
```





## 11.JDK7前时间相关类

前言：时间的相关知识点

​	全世界的时间，有一个统一的计算标准

![](Images/image-20251211200353201.png)

### 11.1 Date类

Date类是一个JDK写好的Javabean类，用来描述时间，精确到**毫秒**。

利用空参构造创建的对象，默认表示系统当前时间。

利用有参构造创建的对象，表示指定的时间。

#### 11.1.1 常用构造方法

java.util.Date类：表示特定的瞬间，精确到毫秒。

继续查阅Date类的描述，发现Date拥有多个构造函数，只是部分已经过时，我们重点看以下两个构造函数

- `public Date()`：
  - 从运行程序的此时此刻到时间原点经历的毫秒值,转换成Date对象，分配Date对象并初始化此对象，以表示分配它的时间（精确到毫秒）。
- `public Date(long date)`：
  - 将指定参数的毫秒值date,转换成Date对象，分配Date对象并初始化此对象，以表示自从标准基准时间（称为“历元（epoch）”，即1970年1月1日00:00:00 GMT）以来的指定毫秒数。

> tips: 由于中国处于东八区（GMT+08:00）是比世界协调时间/格林尼治时间（GMT）快8小时的时区，当格林尼治标准时间为0:00时，东八区的标准时间为08:00。

简单来说：

使用无参构造，可以自动设置当前系统时间的毫秒时刻；

指定long类型的构造参数，可以自定义毫秒时刻。

tips:在使用println方法时，会自动调用Date类中的toString方法。Date类对Object类中的toString方法进行了覆盖重写，所以结果为指定格式的字符串。

#### 11.1.2 常用方法

Date类中的多数方法已经过时，常用的方法有：

- `public long getTime()` 把日期对象转换成对应的时间毫秒值。
- `public void setTime(long time)` 把方法参数给定的毫秒值设置给日期对象

小结：Date表示特定的时间瞬间，我们可以使用Date对象对时间进行操作。

#### date总结

![](Images/image-20251211212329942.png)



### 11.2 SimpleDateFormat类

SimpleDateFormat类的作用

- 格式化：把时间变成我们喜欢的格式
- 解析：把字符串表示的时间变成Date对象

`java.text.SimpleDateFormat` 是日期/时间格式化类，

我们通过这个类可以帮我们完成《日期和文本》之间的*转换*,

也就是可以在《Date对象与String对象》之间进行来回*转换*。

#### 11.2.1 常用构造方法

由于DateFormat为抽象类，不能直接使用，所以需要常用的子类`java.text.SimpleDateFormat`。这个类需要一个模式（格式）来指定格式化或解析的标准。构造方法为：

- `public SimleDateFormat()`
  - 构造一个SimpleDateFormat，使用默认的格式
- `public SimpleDateFormat(String pattern)`
  - 构造一个SimpleDateFormat，使用指定的格式
  - 参数pattern是一个字符串，代表日期时间的自定义格式。
  - 常用格式：`yyyy-MM-dd HH:mm:ss`

常用的格式规则为：

| 标识字母（区分大小写） | 含义 |
| :--------------------: | :--: |
|           y            |  年  |
|           M            |  月  |
|           d            |  日  |
|           H            |  时  |
|           m            |  分  |
|           s            |  秒  |

> 备注：更详细的格式规则，可以参考SimpleDateFormat类的API文档。



#### 11.2.2 常用方法

- `public final String format(Date date)`
  - 格式化（日期对象 -> 字符串）
- `public Date parse(String source)`
  - 解析（字符串 -> 日期对象）



#### Sdf总结

![](Images/image-20251212103917227.png)



### 11.3 Calendar类

java.util.Calendar类表示一个“日历类”，可以进行日期运算。

Calendar代表了系统当前时间的日历对象，可以单独修改、获取时间中的年月日

其中Calendar是一个抽象类，不能直接创建对象，我们可以使用它的子类：java.util.GregorianCalendar类

- 有两种方式可以获取GregorianCalendar对象：
  - 直接创建GregorianCalendar对象；
  - 通过Calendar的静态方法getInstance()方法获取GregorianCalendar对象
    - `public static Calendar getInstance()`：获取当前时间的日历对象
      - 底层原理：会根据系统的不同时区来获取不同的日历对象，默认表示当前时间。会把时间中的纪元、年、月、日、时、分、秒、星期等等的都放到一个数组当中
        - 该数组索引中代表的：0 纪元、1 年、2 月、3 一年中的第几周、 4 一个月中的第几周、5 一个月中的第几天（日期）..16
      - 该方法获取的月份范围是0～11，如果获取的是0实际上是1月，以此类推
      - 该方法获取的星期：1(周天)、2(周一)、3(周二)、4(周三)、5(周四)、6(周五)、7(周六)



#### 11.3.1 常用方法

- `public final Date getTime()`
  - 获取日期对象
- `public final setTime(Date date)`
  - 给日历设置日期对象
- `public long getTimeInMillis()`
  - 拿到时间毫秒值
- `public void setTimeInMillis(long millis)`
  - 给日历设置时间毫秒值
- `public int get(int field)`
  - 取日历中的某个字段信息
    - 不记得常量值可以通过Calendar.YEAR的方式去获取对应的字段
- `public void set(int field, int value)`
  - 修改日历的某个字段信息
    - 在通过set方法设置月份的时候`c.set(Calendar.MONTH, xx)`由于月份的范围是0～11，如果超出了这个范围不会报错，而是会顺延。比如输入了12，那年会相应的+1，月份则会变成0月（实际上是1月）
- `public void add(int field, int amount)`
  - 为某个字段增加/减少指定的值
    - amount为正数就是增加，amount为负数就是减少

#### calendar总结

![](Images/image-20251212115224114.png)



## 12.JDK8时间相关类

JDK8新增的时间对象都是不可变的

无论是修改、减少还是增加，调用者（原对象）都是不会发生改变的

### 12.1 前言

为什么JDK8要新增时间相关类，两个方面：代码层面和安全层面

![](Images/image-20251212134741542.png)

JDK8中新增的时间类

![](Images/image-20251212134859783.png)



### 12.2 Date~ZoneId类-JDK8时间基础

#### 12.2.1 常用方法

- `static Set<String> getAvailableZoneIds()`
  - 获取Java中支持的所有时区
- `static ZoneId systemDefault()`
  - 获取系统默认时区
- `static ZoneId of(String zoneId)`
  - 获取一个指定时区



### 12.3 Date~Instant-JDK8时间基础

#### 12.3.1 常用方法

- `static Instant now()`
  - 获取当前时间的Instant对象（标准时间）
- `static Instant ofXxxx(long epochMilli)`
  - 根据（秒/毫秒/纳秒）获取Instant对象
  - ofEpochMilli通过毫秒获取
  - ofEpochSecond通过秒获取
  - ofEpochSecond(epochSecond, nanoAdjustment)通过秒和纳秒获取
- `ZonedDateTime atZone(ZoneId zone)`
  - 指定时区
- `boolean isXxx(Instant otherInstant)`
  - 判断系列的方法
  - isAfter：判断调用者的时间是否在参数时间之后
  - isBefore：判断调用者的时间是否在参数时间之前
- `Instant minusXxx(long millisToSubtract)`
  - 减少时间系列的方法
  - 和获取Instant对象类似，比如minusMillis就是减少xxx毫秒
- `Instant plusXxx(long millisToSubtract)`
  - 增加时间系列的方法
  - 和获取Instant对象类似，比如plusMillis就是增加xxx毫秒

### 12.4 Date~ZonedDateTime类

#### 12.4.1 常用方法

- `static ZonedDateTime now()`
  - 获取当前时间的ZonedDateTime对象
- `static ZonedDateTime ofXxx()`
  - 获取指定时间的ZonedDateTime对象
- `ZonedDateTime withXxx(时间)`
  - 修改时间系列的方法
- `ZonedDateTime minusXxx(时间)`
  - 减少时间系列的方法
- `ZonedDateTime plusXxx(时间)`
  - 增加时间系列的方法



### 12.5 SimpleDateFormat~DateTimeFormatter类

#### 12.5.1 常用方法

- `static DateTimeFormatter ofPattern(格式)`
  - 获取格式对象
- `String format(时间对象)`
  - 按照指定方式格式化

示例代码：

```java
package com.company.datetimeformatter;

import java.time.Instant;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class DateTimeFormatterDemo1 {
    public static void main(String[] args) {
        // 获取时间对象
        ZonedDateTime now = Instant.now().atZone(ZoneId.of("Asia/Shanghai"));
        // 获取指定时间格式的对象
        DateTimeFormatter dtf = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss EE a");
        // 格式化时间
        String s = dtf.format(now);
        System.out.println(s);
    }
}
```



### 12.6 Calendar~LocalDate类、LocalTime类、LocalDateTime类

三者通用方法

- static XXX now()
  - 获取当前时间的对象
    - date只有年月日
    - time只有时分秒
    - LocalDateTime才能获取到年月日时分秒
- static XXX of()
  - 获取指定时间的对象
- get开头的方法
  - 获取日历中的年、月、日、时、分、秒等信息
- isBefore, isAfter
  - 比较两个LocalDate
- with开头的
  - 修改时间系列的方法
- minus开头的
  - 减少时间系列的方法
- plus开头的
  - 增加时间系列的方法

其中《LocalDate类》有一个判断是否是闰年的方法

- `boolean isLeapYear()`
  - 如果是则返回true，否则为false

这三者之间有转换关系

LocalDateTime可以转换成LocalDate或者LocalTime

通过下面两个方法：

- `public LocalDate toLocalDate()`
  - 将LocalDateTime转换成一个LocalDate对象
- `public LocalTime toLocalTime()`
  - 将LocalDateTime转换成一个LocalTime对象



如何判断当天是否是生日

```java
// 如何判断今天是否是我生日
LocalDate birthday = LocalDate.of(2000, 8, 5);
MonthDay bir = MonthDay.of(birthday.getMonth(), birthday.getDayOfMonth());
LocalDate nowTime = LocalDate.now();
MonthDay monthDay = MonthDay.of(nowTime.getMonth(), nowTime.getDayOfMonth());
if (bir == monthDay){
    System.out.println("Happy Birthday");
}else {
    System.out.println("Nothing");
}
```



#### LocalDateTime转换为可读时间(个人常用)

```java
// 指定时间格式
String pattern = "yyyy-MM-dd HH:mm:ss.SSS";
DateTimeFormatter dtf = DateTimeFormatter.ofPattern(pattern);
System.out.println(dtf.format(now));
```



### 12.7 工具类～Duration类

计算两个时间间隔，测重于《秒、纳秒》

常用方法

- `Duration.between(Temporal startInclusive, Temporal endExclusive)`
  - 第二个参数减第一个参数
  - 结果是Duration对象的值
    - 比如《PT222240H40M39.585S》，表示间隔222240小时40分钟39.585秒
- `d.toDays()`
  - 两个时间差的天数
- `d.toHours`
  - 两个时间差的小时数
- `d.toMinutes()`
  - 两个时间差的分钟数
- `d.toMillis()`
  - 两个时间差的毫秒数
- `d.toNanos`
  - 两个时间差的纳秒数



### 12.8 工具类～Period类

计算两个时间间隔，测重于《年、月、日》

常用方法

- `Period.between(LocalDate startDate, LocalDate endDate)`
  - 第二个参数减第一个参数
  - 结果是Period对象的值
    - 比如：《P25Y4M7D》，表示两个时间间隔25年4个月7天
- `p.toTotalMonths`
  - 表示两个时间间隔相差的月份



### 12.9 工具类～ChronoUnit类（掌握）

计算两个时间间隔（所有单位）

方法都是通过此方式：`ChronoUnit.XXX.between(startTime, endTime)`获取相差的时间间隔

示例代码：

```java
package com.company.chronounit;

import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;

public class ChronoUnitDemo {
    public static void main(String[] args) {
        LocalDateTime now = LocalDateTime.now();
        LocalDateTime ldt = LocalDateTime.of(2000, 8, 5, 22, 00, 00);

        System.out.println("相差的年数："+ChronoUnit.YEARS.between(ldt, now));
        System.out.println("相差的月数："+ChronoUnit.MONTHS.between(ldt, now));
        System.out.println("相差的周数："+ChronoUnit.WEEKS.between(ldt, now));
        System.out.println("相差的天数："+ChronoUnit.DAYS.between(ldt, now));
        System.out.println("相差的时数："+ChronoUnit.HOURS.between(ldt, now));
        System.out.println("相差的分数："+ChronoUnit.MINUTES.between(ldt, now));
        System.out.println("相差的秒数："+ChronoUnit.SECONDS.between(ldt, now));
        System.out.println("相差的毫秒数："+ChronoUnit.MILLIS.between(ldt, now));
        System.out.println("相差的微秒数："+ChronoUnit.MICROS.between(ldt, now));
        System.out.println("相差的纳秒数："+ChronoUnit.NANOS.between(ldt, now));
        System.out.println("相差的半天数："+ChronoUnit.HALF_DAYS.between(ldt, now));
        System.out.println("相差的十年数："+ChronoUnit.DECADES.between(ldt, now));
        System.out.println("相差的世纪（百年）数："+ChronoUnit.CENTURIES.between(ldt, now));
        System.out.println("相差的千年数："+ChronoUnit.MILLENNIA.between(ldt, now));
        System.out.println("相差的纪元数："+ChronoUnit.ERAS.between(ldt, now));
    }
}

// 结果
相差的年数：25
相差的月数：304
相差的周数：1322
相差的天数：9260
相差的时数：222240
相差的分数：13334454
相差的秒数：800067295
相差的毫秒数：800067295126
相差的微秒数：800067295126000
相差的纳秒数：800067295126000000
相差的半天数：18520
相差的十年数：2
相差的世纪（百年）数：0
相差的千年数：0
相差的纪元数：0

Process finished with exit code 0
```



### 12.10 个人常用

毫秒时间戳->可读时间

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;

public class TimestampToTime {
    public static void main(String[] args) {
        // 1. 准备毫秒时间戳（示例：当前系统时间的时间戳）
        long timestamp = System.currentTimeMillis(); 
        // 也可以用自定义时间戳，比如 1735000000000L
        
        // 2. 定义目标格式化器（固定格式：年-月-日 时:分:秒.毫秒）
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS");
        
        // 3. 时间戳转LocalDateTime（关键：指定时区，避免时区偏移）
        // Instant：基于UTC的时间戳，转LocalDateTime需要关联时区（这里用系统默认时区）
        LocalDateTime localDateTime = LocalDateTime.ofInstant(
                Instant.ofEpochMilli(timestamp), // 毫秒时间戳转Instant
                ZoneId.systemDefault() // 系统默认时区（如Asia/Shanghai）
        );
        
        // 4. 格式化LocalDateTime为目标字符串
        String readableTime = localDateTime.format(formatter);
        
        // 输出结果（示例：2025-12-23 10:20:30.123）
        System.out.println("格式化后的时间：" + readableTime);
      
      	// 一行写法
      	String nowStr = LocalDateTime.ofInstant(Instant.ofEpochMilli(System.currentTimeMillis()), ZoneId.systemDefault()).format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS"));
    }
}
```



## 13.Arrays

参考算法md中的Arrays，因为这是算法相关的Api
