## 1.面向对象

### 面向对象介绍

![image-20251031110117808](Images/image-20251031110117808.png)

生活中，当我们需要洗衣服的时候，是去找一个洗衣机来帮我们洗；

​	当我们需要扫地的时候，是去找一个扫地机器人去扫地

比如：我们需要一个随机数，就会先去找到Random类，然后再获取随机数。这个就是面向对象



### 面向对象的重点学习

![](Images/image-20251105101150523.png)

### 类和对象的理解

客观存在的事物皆为对象 ，所以我们也常常说万物皆对象。

* 类
  * 类的理解
    * 类是对现实生活中一类具有共同属性和行为的事物的抽象
    * 类是对象的数据类型，类是具有相同属性和行为的一组对象的集合
    * 简单理解：类就是对现实事物的一种描述
  * 类的组成
    * 属性：指事物的特征，例如：手机事物（品牌，价格，尺寸）
    * 行为：指事物能执行的操作，例如：手机事物（打电话，发短信）
* 类和对象的关系
  * 类：类是对现实生活中一类具有共同属性和行为的事物的抽象
  * 对象：是能够看得到摸的着的真实存在的实体
  * 简单理解：**类是对事物的一种描述，对象则为具体存在的事物**

### 类的定义

类的组成是由属性和行为两部分组成

* 属性：在类中通过成员变量来体现（类中方法外的变量）
* 行为：在类中通过成员方法来体现（和前面的方法相比去掉static关键字即可）

类的定义步骤：

①定义类

②编写类的成员变量

③编写类的成员方法

```java
public class 类名 {
	// 成员变量
	变量1的数据类型 变量1；
	变量2的数据类型 变量2;
	…
	// 成员方法
	方法1;
	方法2;	
}
```

示例代码：

```java
/*
    手机类：
        类名：
        手机(Phone)

        成员变量：
        品牌(brand)
        价格(price)

        成员方法：
        打电话(call)
        发短信(sendMessage)
 */
public class Phone {
    //成员变量
    String brand;
    int price;

    //成员方法
    public void call() {
        System.out.println("打电话");
    }

    public void sendMessage() {
        System.out.println("发短信");
    }
}

```

### 对象的使用

* 创建对象的格式：
  * 类名 对象名 = new 类名();
* 调用成员的格式：
  * 对象名.成员变量
  * 对象名.成员方法();
* 示例代码

```java
/*
    创建对象
        格式：类名 对象名 = new 类名();
        范例：Phone p = new Phone();

    使用对象
        1：使用成员变量
            格式：对象名.变量名
            范例：p.brand
        2：使用成员方法
            格式：对象名.方法名()
            范例：p.call()
 */
public class PhoneDemo {
    public static void main(String[] args) {
        //创建对象
        Phone p = new Phone();

        //使用成员变量
        System.out.println(p.brand);
        System.out.println(p.price);

        p.brand = "小米";
        p.price = 2999;

        System.out.println(p.brand);
        System.out.println(p.price);

        //使用成员方法
        p.call();
        p.sendMessage();
    }
}
```



### 1.1 设计对象并使用

#### 1.1.1 类和对象

生活中的对象，不是凭空产生。是需要设计图制作出来的。

![](Images/image-20251105101641566.png)

在Java中，设计图就是Java中的类

- 类（设计图）：是**对象共同特征的描述**

- 对象：是真实存在的具体东西

**在Java中，必须先设计类，才能获得对象**

##### 1.1.1.1 如何定义类

![](Images/image-20251105102347681.png)

成员变量：代表属性，一般是名词。比如：手机的品牌、价格、颜色等

成员方法：代表行为，一半是动词。比如：手机能打电话、玩游戏、发短信等

示例：

```java
// 1、类名：起名需要作到见名知意，驼峰命名
public class Phone{
  // 属性（成员变量）
  String brand;// 手机品牌
  double price;// 手机价格
  // 行为（方法）
  public void call(){}
  
  public void playGame(){}
  
}
```

##### 1.1.1.2 如何得到类的对象

通过new的方式，得到类的对象

![](Images/image-20251105104618645.png)

##### 1.1.1.3 如何使用类的对象

使用对象

![](Images/image-20251105105454973.png)

总结：

![](Images/image-20251105110157616.png)



#### 1.1.2 类的几个补充注意事项

##### 1.1.2.1 定义类的补充注意事项

- Javabean类：用来描述一类事物的类
- 测试类

![](Images/image-20251105110443597.png)

****



Javabean类

可以编写属性和行为来描述一类事物

![](Images/image-20251105110731428.png)

成员变量一般不指定初始化值

拿图中的student来说，一般来说是指学生这个群体，如果初始化赋值了，那么就证明所有学生都一个名字。

所以只有当我们创建(new)了对象之后，才进行赋值。

****

对象的成员变量的默认值规则

![](Images/image-20251105111249921.png)

****

总结：

![](Images/image-20251105112232654.png)



#### 1.1.3 开发中类的设计

核心：还是根据需求来设计

举例：

![](Images/image-20251105112658136.png)

有4个Javabena类：班级管理、教师管理、学生管理、试卷管理

每个Javabean类中（拿试卷管理举例）：有8个成员属性（试卷编号、试卷名称、题目数量、总分、考试时长、分科情况、难易程度、所属年级）；有5个成员方法（修改、删除、查看实体、添加试题、生成试题）



### 1.2 封装

​	告诉我们，**如何正确设计对象的属性和方法**

#### 1.2.1 封装思想

封装概述
	是面向对象三大特征之一（封装，继承，多态）

原则：**对象代表什么，就得封装对应的数据，并提供数据对应的行为** 

小总结：

![](Images/image-20251107105842221.png)

****

封装代码实现
	将类的某些信息隐藏在类内部，不允许外部程序直接访问，而是通过该类提供的方法来实现对隐藏信息的操作和访问

​	成员变量private，提供对应的getXxx()/setXxx()方法



##### 1.2.1.1 private关键字

- 是一个权限修饰符
- 可以修饰成员（成员变量和成员方法）
- 被private修饰的成员只能再本类中才能访问

被private修饰的成员，只能在本类进行访问，针对private修饰的成员变量，如果需要被其他类使用，提供相应的操作

* 提供“get变量名()”方法，用于获取成员变量的值，方法用public修饰
* 提供“set变量名(参数)”方法，用于设置成员变量的值，方法用public修饰



###### private的示例代码

```java
/*
    学生类
 */
class Student {
    //成员变量
    String name;
    private int age;

    //提供get/set方法
    public void setAge(int a) {
        if(a<0 || a>120) {
            System.out.println("你给的年龄有误");
        } else {
            age = a;
        }
    }

    public int getAge() {
        return age;
    }

    //成员方法
    public void show() {
        System.out.println(name + "," + age);
    }
}
/*
    学生测试类
 */
public class StudentDemo {
    public static void main(String[] args) {
        //创建对象
        Student s = new Student();
        //给成员变量赋值
        s.name = "林青霞";
        s.setAge(30);
        //调用show方法
        s.show();
    }
}
```

###### private的使用

* 需求：定义标准的学生类，要求name和age使用private修饰，并提供set和get方法以及便于显示数据的show方法，测试类中创建对象并使用，最终控制台输出  林青霞，30 

* 示例代码：

  ```java
  /*
      学生类
   */
  class Student {
      //成员变量
      private String name;
      private int age;
  
      //get/set方法
      public void setName(String n) {
          name = n;
      }
  
      public String getName() {
          return name;
      }
  
      public void setAge(int a) {
          age = a;
      }
  
      public int getAge() {
          return age;
      }
  
      public void show() {
          System.out.println(name + "," + age);
      }
  }
  /*
      学生测试类
   */
  public class StudentDemo {
      public static void main(String[] args) {
          //创建对象
          Student s = new Student();
  
          //使用set方法给成员变量赋值
          s.setName("林青霞");
          s.setAge(30);
  
          s.show();
  
          //使用get方法获取成员变量的值
          System.out.println(s.getName() + "---" + s.getAge());
          System.out.println(s.getName() + "," + s.getAge());
  
      }
  }
  ```



##### 1.2.1.2 this关键字

this关键字的作用：可以区分成员变量和局部变量

this修饰的变量用于指代成员变量，其主要作用是（区分局部变量和成员变量的重名问题）

* 方法的形参如果与成员变量同名，不带this修饰的变量指的是形参，而不是成员变量
* 方法的形参没有与成员变量同名，不带this修饰的变量指的是成员变量

###### 成员变量和局部变量

类里的age是成员变量，方法里的age是局部变量

![](Images/image-20251107144707393.png)

此时方法中输出的age需要遵循一个原则：**就近原则**

###### 就近原则

谁离我近，我就用谁

根据就近原则可以知道，方法中输出age的值为：10

但当在sout中加上this关键字（前缀this.），即（System.out.println(this.age)），那此时输出0

****

###### 成员变量和局部变量的区别

* 类中位置不同：成员变量（类中方法外）局部变量（方法内部或方法声明上）
* 内存中位置不同：成员变量（堆内存）局部变量（栈内存）
* 生命周期不同：成员变量（随着对象的存在而存在，随着对象的消失而消失）局部变量（随着方法的调用而存在，醉着方法的调用完毕而消失）
* 初始化值不同：成员变量（有默认初始化值）局部变量（没有默认初始化值，必须先定义，赋值才能使用）



### 1.3 构造方法

构造方法也叫作构造器、构造函数

分为无参数构造函数和有参数构造函数

构造方法概述：创造对象的时候，虚拟机会自动调用构造方法，作用是给成员变量进行初始化的

![](Images/image-20251107155749070.png)

创建对象其实是new关键字的事情

#### 1.3.1 构造方法的作用

**作用**：

1、在创建对象的时候给成员变量进行赋值的

2、创造对象的时候，由虚拟机自动调用，给成员变量进行初始化的

构造方法是一种特殊的方法

* 作用：创建对象   Student stu = **new Student();**

* 格式：

  public class 类名{

  ​        修饰符 类名( 参数 ) {

  ​        }

  }

* 功能：主要是完成对象数据的初始化

* 示例代码：

```java
class Student {
    private String name;
    private int age;

    //构造方法
    public Student() {
        System.out.println("无参构造方法");
    }

    public void show() {
        System.out.println(name + "," + age);
    }
}
/*
    测试类
 */
public class StudentDemo {
    public static void main(String[] args) {
        //创建对象
        Student s = new Student();
        s.show();
    }
}
```



#### 1.3.2 构造方法的格式

格式：

```Java
public class Student{
		修饰符 类名(参数){
				方法体;
		}
}
```

特点：

1. 方法名与类名相同，大小写也要一致
2. 没有返回值类型，连void都没有
3. 没有具体的返回值（不能由return带回结果数据）

执行时机：

1. 创建对象的时候由虚拟机调用，不能手动调用构造方法
2. 每创建一次对象，就会调用一次构造方法

#### 1.3.3 构造方法的注意事项

* 构造方法的创建

如果没有定义构造方法，系统将给出一个默认的无参数构造方法
如果定义了构造方法，系统将不再提供《默认的构造方法》（无参构造）

* 构造方法的重载

如果自定义了带参构造方法，还要使用无参数构造方法，就必须再写一个无参数构造方法

* 推荐的使用方式

无论是否使用，都手工书写无参数构造方法，和带全部参数的构造方法

* 重要功能！

可以使用带参构造，为成员变量进行初始化

* 示例代码

```java
/*
    学生类
 */
class Student {
    private String name;
    private int age;

    public Student() {}

    public Student(String name) {
        this.name = name;
    }

    public Student(int age) {
        this.age = age;
    }

    public Student(String name,int age) {
        this.name = name;
        this.age = age;
    }

    public void show() {
        System.out.println(name + "," + age);
    }
}
/*
    测试类
 */
public class StudentDemo {
    public static void main(String[] args) {
        //创建对象
        Student s1 = new Student();
        s1.show();

        //public Student(String name)
        Student s2 = new Student("林青霞");
        s2.show();

        //public Student(int age)
        Student s3 = new Student(30);
        s3.show();

        //public Student(String name,int age)
        Student s4 = new Student("林青霞",30);
        s4.show();
    }
}
```

#### 1.3.4 小总结

![](Images/image-20251107155514179.png)



### 1.4 标准的JavaBean类

① 类名需要见名知意

② 成员变量使用private修饰

③ 提供至少两个构造方法 

* 无参构造方法
* 带全部参数的构造方法

④ get和set方法 

​	提供每一个成员变量对应的setXxx()/getXxx()

⑤ 如果还有其他行为，也需要写上



### 1.5 对象内存图



![](Images/image-20251110110001964.png)

![](Images/image-20251110110226846.png)

在创建一个对象的时候，一般会作7件事情

![](Images/image-20251110145019590.png)

#### 1.5.1 一个对象的内存图

![](Images/image-20251110145535470.png)

首先是把StudentTest.class字节码文件加载到方法区中临时存储，之后Java虚拟机会自动调用main方法，此时进入栈中

在new了一个Studen对象后

1、加载class文件：把Student.class字节码文件加载到方法区中，这里会有所有的信息、比如成员变量 成员方法

2、申明变量：在栈的main方法里，会开辟一块s的空间，能存储Student类这个对象的地址值

3、在堆内存中开辟了一个空间：只要new了，就会在堆中开辟一个空间，而该空间都是有地址值的。然后会把所有的成员变量拷贝到堆内存中，以及所有成员方法的地址(这里存储的地址是为了以后对象使用方法的时候能找到对应的方法)

![](Images/image-20251110150244095.png)

4、默认初始化：引用类型为null，int类型为0

5、显示初始化：与默认初始化互斥。只有当Student类中直接给name和age赋值，才会显示初始化

6、构造方法初始化：当类没有定义有参和无参构造时，会默认有个无参构造方法

​	构造方法只是创建对象的其中一步

7、将堆内存中的地址值赋值给左边的局部变量：将堆内存中的001通过=符号赋值给了栈内存中的s

![](Images/image-20251110151912885.png)

自此，一个Student对象才算创建完毕

直接打印s，那就是打印s记录的地址值

到调用study()方法的时候，会把study方法加载进栈中

![](Images/image-20251110153137713.png)

当方法执行完毕后，study和main方法都出栈了。此时就没有变量指向001这个空间，这个空间就会消失变成垃圾



#### 1.5.2 多个对象的内存图



![](Images/image-20251110165127076.png)

第一个对象和一个对象图相同。当study()方法执行完毕出栈后，创建第二个Student对象的时候，Studen.class字节码文件是否要再加载一次？

答案是**不需要**。因为每个类在首次使用时都会独立加载一次(第一次已经把class文件加载到方法区中临时存储了)。需要注意的是，不同包的同名类也需要再次加载。

​	Java中累的全限定名（包含包路径）是类的唯一标识。

![](Images/image-20251110170139831.png)

重复七个步骤等，直到study方法入栈。值得注意的是，此时s1的study方法和s2的study方法是相同的地址。

![](Images/image-20251110170540563.png)



#### 1.5.3 两个变量指向同一个对象内存图

其实就是把第一次new对象时产生的地址值赋值给stu2，他们俩所记录的地址值是一样的

![](Images/image-20251110172002116.png)

![](Images/image-20251110174722886.png)

当用null赋值给stu1之后，stu2不影响

此时stu1.name会报错：NullPointerException(空指针异常)

![](Images/image-20251110175016114.png)



![](Images/image-20251110175302980.png)

当stu2也赋值null之后，堆内存中的地址也就没有变量指向它了，此时会成为垃圾

当main方法执行完后，main方法出栈

#### 1.5.4 基本数据类型和引用数据类型的区别

基本数据类型：

内存图：

![](Images/image-20251110190658505.png)

引用数据类型：

对象内存图：

![](Images/image-20251110193157062.png)

变量s中存储的是Student对象的地址值

 数组内存图：

![](Images/image-20251110193425185.png)

数组(arr)是引用数据类型

****

从内存角度去解释基本数据类型和引用数据类型

基本数据类型：

​	数据值是存储在自己的空间中

​	特点：赋值给其它变量，也是赋的真实的值

引用数据类型：

​	数据值是存储在其他空间中，自己空间中存储的是地址值

​	特点：赋值给其它变量，赋的地址值

![](Images/image-20251110194336079.png)



#### 1.5.5 this的内存原理

this的作用：区分局部变量和成员变量

**this的本质：所在方法调用者的地址值**

****

在new了Student对象后，会进行七个步骤：加载对应的字节码文件临时存储在方法区中、申明变量、在堆内存中开辟对应空间、静态初始化（显示初始化）、构造方法初始化、堆内存地址值赋值给变量s

然后method()方法入栈

![](Images/image-20251110194807521.png)

method()方法是由s调用的，调用者s的地址值为001，this记录的也是调用者的地址值001

![](Images/image-20251110195426960.png)

打印age的时候，没加this关键字则遵循就近原则，此时age=10

加this关键字后，就证明此时需要找的是001地址值下的age，所以为0

![](Images/image-20251110195651690.png)

****

通过setter赋值的时候：首先setName()方法入栈，实参（"竹小玲"）会把值传递给形参（setName(String name)中String类型的name），根据就近原则，等号右边的name没有this前缀，那么此时name=实参。而等号左边的name有this关键字前缀，根据this的本质可知，等号左边的name是001地址值(s1调用者的地址值)下的name，此时为null。

最后就是将实参赋值给001地址值下的name 

![](Images/image-20251110200218374.png)

赋值完成后，s1的setName()方法出栈

第二个Studen对象，就是将实参("桥小久")赋值给002地址值(s2调用者的地址值)下的name

![](Images/image-20251110200926635.png)

赋值完成后，s2的setName()方法出栈

main方法执行完毕后，也出栈，随后其余会被当为垃圾

****

从内存中可以看出：

​	**this就是记录方法调用者的地址值**



#### 1.5.6 局部变量和成员变量的区别

成员变量：类中方法外的变量

​	其中成员变量没有上下顺序之分。为了方便阅读，约定把成员变量写在最上面

图中的成员变量为：name、age

![](Images/image-20251110201411662.png)

局部变量：方法中的变量

图中的局部变量为：i、j

![](Images/image-20251110201732255.png)

****



他们之间的区别

类中位置不同：

​	局部变量：方法申明上（其实就是指的形参）。

内存位置不同：

​	成员变量：堆内存的对象中

​	局部变量：栈内存的方法中

![](Images/image-20251110201826364.png)



根据内存图来看

局部变量a是在栈内存中的main方法中

成员变量name、age是在堆内存中的7ef20235地址值记录的对象中

![](Images/image-20251110202410494.png)

当main方法执行完毕出栈后，局部变量a会从内存中消失，而成员变量name和age如果没有变量去指向他们所在的对象地址值（人话：没人用），也会变成垃圾然后回收



### 1.6 其它扩展

#### souf

​	System.out.printf()

这个至少会有两个参数：

第一个：要输出的内容%s（占位）

第二个：填充的数据

有多少个%s，就需要填充多少个数据

举例：

​	System.out.printf("%s向%s问好了", "张三", "李四")

#### 键盘录入

第一套体系：

​	nextInt()：接收整数

​	nextDouble()：接收小数

​	next()：接收字符串

第一套体系遇到空格、制表符、回车就停止接收。这些符号后面的数据本次就不会接收了

```java
Scanner scanner = new Scanner(System.in);
System.out.println("请输入第一个整数");
int num1 = scanner.nextInt();
System.out.println(num1);
System.out.println("请输入第二个整数");
int num2 = scanner.nextInt();
System.out.println(num2);

// 结果：
请输入第一个整数
123 123
123
请输入第二个整数
123
```

空格后面的数字会让第二个nextInt()、nextDouble()、next()接收

第二套体系：（后续常用）

​	nextLine()：接收字符串

第二套体系可以接收空格、制表符，遇到回车才停止接收数据

```java
Scanner scanner = new Scanner(System.in);
System.out.println("请输入第一个字符串");
String line1 = scanner.nextLine();
System.out.println(line1);
System.out.println("请输入第二个字符串");
String line2 = scanner.nextLine();
System.out.println(line2);

// 结果：
请输入第一个字符串
你好 abc
你好 abc
请输入第二个字符串
edf 好
edf 好
```



第一套和第二套体系不要混用

弊端：先用nextInt，再用nextLine会导致下面的nextLine接收不到数据



## 2.面向对象进阶

### 2.1 static关键字

#### 2.1.1 概述

以前我们定义过如下类：

```java
public class Student {
    // 成员变量
    public String name;
    public char sex; // '男'  '女'
    public int age;

    // 无参数构造方法
    public Student() {

    }
    
    // 有参数构造方法
    public Student(String  a) {

    }
}
```

我们已经知道面向对象中，存在类和对象的概念，我们在类中定义了一些成员变量，例如name,age,sex ,结果发现这些成员变量，每个对象都存在（因为每个对象都可以访问）。

而像name ,age , sex确实是每个学生对象都应该有的属性，应该属于每个对象。

所以Java中成员（**变量和方法**）等是存在所属性的，Java是通过static关键字来区分的。**static关键字在Java开发非常的重要，对于理解面向对象非常关键。**

关于 `static` 关键字的使用，它可以用来修饰的成员变量和成员方法，被static修饰的成员是**属于类**的是放在静态区中，没有static修饰的成员变量和方法则是**属于对象**的。我们上面案例中的成员变量都是没有static修饰的，所以属于每个对象。



#### 2.1.2 静态变量

##### 2.1.2.1 静态变量定义格式和使用

static表示静态的意思。是Java中一个修饰符，能修饰成员变量，也能修饰成员方法

- 静态变量：被static修饰的成员变量
  - 特点：
    - 被该类所有对象共享（即这个类的所有对象都用同一个值）
    - 不属于对象，属于类
    - 随着类的加载而加载，优先于对象存在
  - 调用方式：
    - 类名调用（推荐） ==> 类名.静态变量
    - 对象名调用 ==> 对象.静态变量
- 静态方法：被static修饰的成员方法



![](Images/image-20251118152028652.png)



##### 2.1.2.2 静态变量内存图

内存图中，当main方法进栈后，就直接通过类名调用了静态变量，也就用到了Student类。也就会把Student类的字节码文件加载到方法区中，并在内存当中创建了一个**单独存放静态变量**的空间，这个空间的名字称之为静态区

![](Images/image-20251118154035364.png)

JDK8以前，静态区是在方法区里面的

JDK8以后，静态区就在堆空间中了

静态区里面就存着这个类所有的静态变量，是String类型，所以初始化值为：null

并且此时内存中是没有对象的，因为代码还没有执行到new那一行

**可以得到一个结论：静态变量是随着类的加载而加载的，优先于对象出现的**

实际上：

**只要被static修饰的，都是随着类的加载而加载的，优先于对象出现**

![](Images/image-20251118154446690.png)

然后把阿伟老师这个值赋值给静态区中的teacherName，覆盖了初始化的null值

![](Images/image-20251118154752180.png)

此时student对象调用show成员方法，就会通过对象去访问静态区

![](Images/image-20251118155302665.png)

根据内存图的学习，有以下总结

![](Images/image-20251118160401503.png)



#### 2.1.3 实例变量

无static修饰的成员变量属于每个对象的，这个成员变量叫**实例变量**，之前我们写成员变量就是实例成员变量。

**需要注意的是**：实例成员变量属于每个对象，必须创建类的对象才可以访问。   

##### 2.1.3.1 实例变量定义格式和使用

**格式：对象.实例成员变量**

#### 2.1.4 静态方法

- 静态方法：被static修饰的成员方法
  - 特点：
    - 多用在测试类和工具类中
    - Javabean类中很少会用
  - 调用方式：
    - 类名调用（推荐）
    - 对象名调用

##### 2.1.4.1 静态方法定义和使用

有static修饰成员方法，说明这个成员方法是属于类的，这个成员方法称为**类方法或者静态方法**。 直接用《类名》访问即可。因为类只有一个，所以静态方法在内存区域中也只存在一份。所有的对象都可以共享这个方法。

与静态成员变量一样，静态方法也是直接通过**类名.方法名称**即可访问。

**静态成员变量的访问:**

**格式：类名.静态方法**

应用场景：工具类

##### 2.1.4.2 工具类（静态方法的应用场景之一）

不是用来描述一类事物的，而是帮我们做一些事情的类

![](Images/image-20251118163803892.png)

标准的工具类

- 类名见名知意
- 私有化构造方法：比如：private 类名 (){}
  - 私有化的意义是：创建工具类的对象没有意义，不描述事物
- 方法定义为静态：比如：public static int getMax(...){...}





#### 2.1.5 实例方法

##### 2.1.5.1 实例方法定义和使用

无static修饰的成员方法属于每个对象的，这个成员方法也叫做**实例方法**。

**需要注意的是**：实例方法是属于每个对象，必须创建类的对象才可以访问。  

**格式：对象.实例方法**



#### 2.1.6 static的注意事项

- 静态方法只能访问静态变量和静态方法
- 非静态方法可以访问静态变量或者静态方法，也可以访问非静态的成员变量和非静态的成员方法
- 静态方法中是没有this关键字

简化总结：

- 静态方法中，只能访问静态
- 非静态方法可以访问所有
- 静态方法中没有this关键字

![](Images/image-20251118174747219.png)

##### 2.1.6.1 从代码角度理解

没有this关键字，那也就证明非静态方法是有this关键字的

这个this可以理解也是变量，但我们不能赋值，是由虚拟机赋值，这里的this也同样是表示当前方法调用者的地址值

![](Images/image-20251118190650519.png)

如果是show1中调用其他方法，实际上方法前缀也有隐藏的“this.”

![](Images/image-20251118191243440.png)

核心：**this设计是因为非静态方法和对象相关，需要区分是哪个对象。而静态方法是这个类共享的，所有对象都一样，不需要区分。**



##### 2.1.6.2 从内存图角度理解

main方法进栈后，会把Student类的字节码文件加载到方法区中，并在堆内存的静态区存储了静态变量(teacherName)

![](Images/image-20251118200920697.png)

当代码进行到第二行.method()的时候，由于是通过类调用的静态方法，此时并没有对象，也就无法找到name，代码会报错

静态方法不能调用非静态成员变量

![](Images/image-20251118201125659.png)

非静态成员方法属于对象，此时还没有对象，找不到调用者。所以静态方法调用非静态成员方法也就无法实现，代码报错

![](Images/image-20251118201526610.png)



非静态为什么可以访问所有

main方法入栈，这里new了一个Student对象，也就是用到了Student对象，静态变量随着类的加载而加载，Student的字节码文件加载到方法区。到这里才算是Student的字节码文件加载完成，但是还没有在堆内存中开辟一块新空间给Student对象

![](Images/image-20251118201749907.png)

非静态同样可以调用静态方法，show()方法是s1调用的，这个s1对象又是属于Student类的，那也就能在方法区中找到Student类的静态方法method()

![](Images/image-20251118202256444.png)



总结：

![](Images/image-20251118202603028.png)

![](Images/image-20251118203112493.png)

1.当 `static` 修饰成员变量或者成员方法时，该变量称为**静态变量**，该方法称为**静态方法**。该类的每个对象都**共享**同一个类的静态变量和静态方法。任何对象都可以更改该静态变量的值或者访问静态方法。但是不推荐这种方式去访问。因为静态变量或者静态方法直接通过类名访问即可，完全没有必要用对象去访问。

2.无static修饰的成员变量或者成员方法，称为**实例变量，实例方法**，实例变量和实例方法必须创建类的对象，然后通过对象来访问。

3.static修饰的成员属于类，会存储在静态区，是随着类的加载而加载的，且只加载一次，所以只有一份，节省内存。存储于一块固定的内存区域（静态区），所以，可以直接被类名调用。它优先于对象存在，所以，可以被所有对象共享。

4.无static修饰的成员，是属于对象，对象有多少个，他们就会出现多少份。所以必须由对象调用。

#### 2.1.7 重新认识main方法

![](Images/image-20251118203404312.png)



### 2.2 继承

面向对象的三大特征之一。

就是类与类之间的父子关系

#### 2.2.1 继承前言

##### 2.2.1.1 引言

假如我们要定义如下类:
学生类,老师类和工人类，分析如下。

1. 学生类
   属性:姓名,年龄
   行为:吃饭,睡觉

2. 老师类
   属性:姓名,年龄，薪水
   行为:吃饭,睡觉，教书

3. 班主任
   属性:姓名,年龄，薪水
   行为:吃饭,睡觉，管理

如果我们定义了这三个类去开发一个系统，那么这三个类中就存在大量重复的信息（属性:姓名，年龄。行为：吃饭，睡觉）。这样就导致了相同代码大量重复，代码显得很臃肿和冗余，那么如何解决呢？

假如多个类中存在相同属性和行为时，我们可以将这些内容抽取到单独一个类中，那么多个类无需再定义这些属性和行为，只要**继承**那一个类即可。如图所示：
![](Images/1.jpg)

其中，多个类可以称为**子类**，单独被继承的那一个类称为**父类**、**超类（superclass）**或者**基类**。

##### 2.2.1.2 继承的含义

父类更通用，子类更具体。

**继承**：就是子类继承父类的**属性**和**行为**，使得子类对象可以直接具有与父类相同的属性、相同的行为。子类可以直接访问父类中的**非私有**的属性和行为。

- Java中提供一个关键字extends，用这个关键字，就可以让一个类和另一个类建立起继承关系
- 下图中的Student称之为子类，Person称为父类

![](Images/image-20251118205530617.png)

##### 2.2.1.3 继承的好处

1. 提高**代码的复用性**（减少代码冗余，相同代码重复利用）。
2. 使类与类之间产生了关系。

##### 2.2.1.4 继承需要学习的点

- 如何自己设计
  - 难点：什么时候用继承？
    - 当类与类之间，存在相同（共性）的内容，并满足子类是父类中的一种，就可以考虑使用继承，来优化代码

- 如何用别人设计好的



##### 2.2.1.5 继承的格式

通过 `extends` 关键字，可以声明一个子类继承另外一个父类，定义格式如下：

```java
public class 子类 extends 父类 {}
```

```java
class 父类 {
	...
}

class 子类 extends 父类 {
	...
}
```

**需要注意：Java是单继承的，一个类只能继承一个直接父类，跟现实世界很像，但是Java中的子类是更加强大的。**

##### 2.2.1.6 继承后子类的特点

- 子类可以得到父类的属性和行为，子类可以使用
- 子类可以在父类的基础上新增其他功能，子类更强大

#### 2.2.2 继承需要学习的点

- 什么是继承？继承的好处
- 继承的特点
- 子类到底能继承父类中的哪些内容？（内存图/内存分析工具)
- 继承中：成员变量的访问特点
- 继承中：成员方法的访问特点
- 继承中：构造方法的特点
- this、super使用总结

![](Images/image-20251118211640721.png)

![](Images/image-20251118211816260.png)



#### 2.2.3 继承的特点

​	Java只支持单继承，不支持多继承，但支持多层继承

![](Images/image-20251118212151364.png)

不支持多继承

如果支持多继承，两个父类有相同的方法但是不同的实现，子类就无法区分了

![](Images/image-20251118212752671.png)

多层继承

b是a的直接父类，c是a的间接父类

![](Images/image-20251118212851373.png)

**其中每一个类都直接或者间接的继承于Object**

继承体系

子类1可以使用直接父类（父类1）或者间接父类（爷爷或者Object）的内容

但是子类1不可以使用父类2的成员变量和方法

![](Images/image-20251118213521253.png)

小结：

![](Images/image-20251118213629967.png)



小练习：

![](Images/image-20251118215415521.png)

复杂的继承可以用画图法，如下图所示

![](Images/image-20251118215349631.png)



##### 总结

![](Images/image-20251118220659395.png)



#### 2.2.4 子类能继承父类的哪些内容？

首先父类中有三部分内容

​	构造方法：非私有的不能被子类继承；private的也不能被子类继承

​	成员变量：非私有的能被子类继承；private能被子类继承，但不能直接使用

​	成员方法：非私有的能被子类继承；private的不能被子类继承

这三者统称为类的成员

![](Images/image-20251119102740681.png)

##### 2.2.4.1 成员变量

###### 非私有成员变量的内存图

这里需要注意的是方法区加载的字节码文件

首先是TestStudent的字节码文件会加载，然后用到了Zi类也就会把Zi的字节码文件加载，而Zi又继承父类Fu，也会把Fu的字节码文件加载，而Fu又继承于Object类，同样会把Object的字节码文件加载到方法区中，这才算字节码文件加载结束

![](Images/image-20251119105431370.png)

在没有继承关系之前，如果new了一个对象，堆内存中只有一个对象的空间。但是当有了继承关系后，在堆中的新开辟的内存区域会一分为二，一部分会记录父类的成员变量，另一部分则记录子类的成员变量

![](Images/image-20251119110355792.png)

当通过子类去给name赋值的时候，首先会先去子类的堆内存空间找name这个变量，如果没有找到则再去父类的堆内存空间寻找，而不是直接去的存储父类成员变量的内存找。

![](Images/image-20251119110834196.png)

可以看出当有了继承关系后，方法区的加载以及堆内存空间的使用都和以往不一样。



###### 私有成员变量的内存图

从内存图中可以看出，父类的私有成员变量也被继承下来了

![](Images/image-20251119120552306.png)

但是当通过子类去给私有成员变量赋值的时候，能找到该成员变量，但是有private修饰，无法赋值，不能通过这种方式去赋值，代码报错

![](Images/image-20251119143022853.png)



###### 成员方法的内存图

1、虚方法表

Java中，最顶层的父类设置了一个虚方法表，这个表会把经常使用的方法抽取出来放到表中（而满足了非private、非static、非final三个条件的都是常用方法）

![](Images/image-20251119145234766.png)

而当B继承了C之后，C会把自己的方法表也继承给B，B在C虚方法表的基础上也添加满足条件的的方法，A继承了B之后同样也会做这件事情

虚方法表的作用不仅能提高程序性能，后续也会体现在方法重写。

![](Images/image-20251119151906139.png)

下图中，只有方法c是虚方法时，A才能调用。如果方法c不是虚方法，则不会在虚方法表中，那就需要一层一层的往上去找这个方法，直到找到为止

![](Images/image-20251119152635672.png)

也能得到一个结论：只有父类中的虚方法才能被子类继承



2、内存图

main方法进栈，加载字节码文件等都是常规操作，正常加载字节码文件的时候会把所有的成员变量和所有的成员方法都加载进去，但是这里Zi类没有成员变量，所有可以忽略只看成员方法。

![](Images/image-20251119153047082.png)

字节码文件继续加载，Zi的父类Fu字节码文件会加载，Fu的父类Object字节码也会被加载到方法区中，然后此时Object会有虚方法表、虚方法表中有5个，Fu会继承这个虚方法表并把自己的虚方法添加到虚方法表中，Zi也会继承这个虚方法表并把自己的虚方法添加到虚方法表中，此时字节码文件才算加载完成

![](Images/image-20251119153837629.png)

ziShow和fuShow1两个方法在调用前会检查一下是否时虚方法，如果是的话会直接从虚方法表中调用，然后入栈并执行

![](Images/image-20251119154557185.png)

当调用的fuShow2不是虚方法时，就不会在虚方法表中找，而是先在自己的成员方法找，找不到再去上一级的父类寻找，此时在Fu类中找到了该方法，但发现时private私有的，那就无法调用，代码会报错

![](Images/image-20251119155112950.png)



最后通过虚方法表和内存图可以知道，子类能继承父类的以下东西：

构造方法都不能继承；成员变量都能继承，但是只有非私有的能调用；成员方法只能继承虚方法表，其他都不能继承

![](Images/image-20251119155322359.png)



#### 2.2.5 继承中：成员变量的访问特点

遵循一个原则：

​	就近原则：谁离我近，我就用谁

在使用一个变量的时候，首先会找在局部找，局部找不到就在本类找，本类找不到就往父类（往上一级）找

![](Images/image-20251119173142618.png)

this.name表示的是本类的成员变量，而super.name则表示的是父类的成员变量

![](Images/image-20251119173358288.png)

1、成员变量不重名

子类父类中出现了不重名的成员变量，这时访问时没有影响的

2、成员变量重名

子父类中出现了同名的成员变量时，子类会优先访问自己对象中的成员变量。如果此时想访问父类成员变量如何解决呢？我们可以使用super关键字。

##### super访问父类成员变量

子父类中出现了同名的成员变量时，在子类中需要访问父类中非私有成员变量时，需要使用`super` 关键字，修饰父类成员变量，类似于之前学过的 `this` 。

需要注意的是：**super代表的是父类对象的引用，this代表的是当前对象的引用。**

**使用格式：**

```java
super.父类成员变量名
```

类方法需要修改，代码如下：

```java
class Fu {
	// Fu中的成员变量。
	int num = 5;
}

class Zi extends Fu {
	// Zi中的成员变量
	int num = 6;
  
	public void show() {
        int num = 1;
      
        // 访问方法中的num
        System.out.println("method num=" + num);
        // 访问子类中的num
        System.out.println("Zi num=" + this.num);
        // 访问父类中的num
        System.out.println("Fu num=" + super.num);
	}
}

class Demo04 {
	public static void main(String[] args) {
      	// 创建子类对象
		Zi1 z = new Zi1(); 
      	// 调用子类中的show方法
		z1.show(); 
	}
}

演示结果：
method num=1
Zi num=6
Fu num=5
```

> 小贴士：Fu 类中的成员变量是非私有的，子类中可以直接访问。若Fu 类中的成员变量私有了，子类是不能直接访问的。通常编码时，我们遵循封装的原则，使用private修饰成员变量，那么如何访问父类的私有成员变量呢？对！可以在父类中提供公共的getXxx方法和setXxx方法。

##### 总结

![](Images/image-20251119174354428.png)



#### 2.2.6 继承中：成员方法的访问特点

直接调用满足就近原则：谁离我近，我就用谁

super调用，直接访问父类

调用方法时，前面有个隐藏的this.，这是因为方法调用时需要一个调用者，此时隐藏的this就是调用者

![](Images/image-20251119174858533.png)

![](Images/image-20251119175359402.png)

1、成员方法不重名

如果子类父类中出现**不重名**的成员方法，这时的调用是**没有影响的**。对象调用方法时，会先在子类中查找有没有对应的方法，若子类中存在就会执行子类中的方法，若子类中不存在就会执行父类中相应的方法。

2、成员方法重名

如果子类父类中出现**重名**的成员方法，则创建子类对象调用该方法的时候，子类对象会优先调用自己的方法。

##### 方法重写

概念：**方法重写** ：子类中出现与父类一模一样的方法时（返回值类型，方法名和参数列表都相同），会出现覆盖效果，也称为重写或者复写。**声明不变，重新实现**。

使用场景：当父类的方法不能满足子类现在的需求时，需要进行方法重写

![](Images/image-20251119204949281.png)

例如：我们定义了一个动物类代码如下：

```java
public class Animal  {
    public void run(){
        System.out.println("动物跑的很快！");
    }
    public void cry(){
        System.out.println("动物都可以叫~~~");
    }
}
```

然后定义一个猫类，猫可能认为父类cry()方法不能满足自己的需求

代码如下：

```java
public class Cat extends Animal {
    public void cry(){
        System.out.println("我们一起学猫叫，喵喵喵！喵的非常好听！");
    }
}

public class Test {
	public static void main(String[] args) {
      	// 创建子类对象
      	Cat ddm = new Cat()；
        // 调用父类继承而来的方法
        ddm.run();
      	// 调用子类重写的方法
      	ddm.cry();
	}
}
```

* @Override:注解，重写注解校验！

* 这个注解标记的方法，就说明这个方法必须是重写父类的方法，否则编译阶段报错。

* 建议重写都加上这个注解，一方面可以提高代码的可读性，一方面可以防止重写出错！

  加上后的子类代码形式如下：

  ``` java
  public class Cat extends Animal {
       // 声明不变，重新实现
      // 方法名称与父类全部一样，只是方法体中的功能重写写了！
      @Override
      public void cry(){
          System.out.println("我们一起学猫叫，喵喵喵！喵的非常好听！");
      }
  }
  ```

方法重写的本质

重写一定是建立在继承关系之上的

首先每个类都有自己的虚方法表

![](Images/image-20251119211338174.png)

如果子类发生了方法重写，那么子类的方法就会进行覆盖

B继承了C的虚方法表，此时B发生了重写，重写的是虚方法表上的方法

![](Images/image-20251119211532670.png)

如果A中没发生方法重写，那就会继承B中的虚方法表；但若A也发生了方法重写，那重写的也是A中虚方法表上的方法

![](Images/image-20251119211640109.png)

当new一个新对象后，如果是new的B对象，在B中调用method1和method2那就是B虚方法表上的

![](Images/image-20251119213222467.png)

可以看出方法重写的本质：

方法重写：子类覆盖了从父类当中继承下来虚方法表里面的方法



方法重写的注意事项

1. 方法重写是发生在子父类之间的关系。
2. 子类方法覆盖父类方法，必须要保证权限大于等于父类权限。
3. 子类方法覆盖父类方法，返回值类型、函数名和参数列表都要一模一样。

![](Images/image-20251119213705807.png)



总结：

![](Images/image-20251119220618406.png)



#### 2.2.7 继承中：构造方法的访问特点

父类的构造方法不会被子类继承

如果能继承，那么子类中的构造方法名称就和类名不一致，和构造方法定义冲突

![](Images/image-20251119221117935.png)

子类中所有的构造方法都会默认先访问父类的无参构造，再执行自己

​	子类构造方法的第一行语句默认都是：**super()**

![](Images/image-20251119221701999.png)



总结

- 子类不能继承父类的构造方法，但可以通过super调用
- 子类构造方法的第一行，会有一个默认的super();，没有主动写Java虚拟机也会帮你自动加上
- 执行构造方法时，默认先父类的构造方法，再执行自己（子类）的构造方法
- 如果想要方法中有父类有参构造，必须自己主动书写创建

![](Images/image-20251119222809505.png)



#### 2.2.8 this、super使用总结

super和this的用法格式：

super和this完整的用法如下，其中this，super访问成员我们已经接触过了。

```java
this.成员变量    	--    本类的
super.成员变量    	--    父类的

this.成员方法名()  	--    本类的    
super.成员方法名()   --    父类的
```

接下来我们使用调用构造方法格式：

```java
super(...) -- 调用父类的构造方法，根据参数匹配确认
this(...) -- 调用本类的其他构造方法，根据参数匹配确认
```



​	this

- 理解为一个变量，表示当前方法调用者的地址值，可看下图

![image-20251119223541992](Images/image-20251119223541992.png)



​	super

- 代表父类存储空间



![](Images/image-20251119223806447.png)

其中this(...)表示的是：调用本类的其他构造方法

使用场景如下图所示：个人理解是需要覆盖程序自动初始化的值

![](Images/image-20251119224341061.png)

* **子类的每个构造方法中均有默认的super()，调用父类的空参构造。手动调用父类构造会覆盖默认的super()。**

* **super() 和 this() 都必须是在构造方法的第一行，所以不能同时出现。**

* **super(..)和this(...)是根据参数去确定调用父类哪个构造方法的。**
* super(..)可以调用父类构造方法初始化继承自父类的成员变量的数据。
* this(..)可以调用本类中的其他构造方法。



#### 2.2.9 含有继承结构的标准Javabean类

练习题目：

![](Images/image-20251119230740432.png)

代码：

父类

```java
package com.company.extendstest.test4;

public class Employee {

    private String id;

    private String name;

    private double salary;

    public void eat(){
        System.out.println("吃饭（吃米饭）");
    }

    public void work(){
        System.out.println("工作");
    }

    public Employee() {
    }

    public Employee(String id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        this.salary = salary;
    }
}
```

子类1

子类值得注意的是，子类的有参构造必须要把父类的成员变量也带上

```java
package com.company.extendstest.test4;

public class Manager extends Employee{

    private double bonus;

    @Override
    public void work(){
        System.out.println("工作（管理其他人）");
    }

    public Manager(){

    }

    // 标准的Javabean类中，子类创建有参构造函数时
    // 需要把父类的成员变量也加上，书写如下
    public Manager(String id, String name, double salary, double bonus) {
        super(id, name, salary);
        this.bonus = bonus;
    }

    public double getBonus() {
        return bonus;
    }

    public void setBonus(double bonus) {
        this.bonus = bonus;
    }
}
```

子类2

```java
package com.company.extendstest.test4;

public class Cook extends Employee{

    public Cook() {
    }

    public Cook(String id, String name, double salary) {
        super(id, name, salary);
    }

    @Override
    public void work(){
        System.out.println("工作（炒菜）");
    }
}
```

测试类

```java
package com.company.extendstest.test4;

public class Test {
    public static void main(String[] args) {
        Manager manager = new Manager();
        manager.setId("aaa");
        manager.setName("zhangsan");
        manager.setSalary(20000.0);
        manager.setBonus(5000.0);
        manager.eat();
        manager.work();
        System.out.println(manager.getId()+","+manager.getName()+","+manager.getSalary()+","+manager.getBonus());

        Cook cook = new Cook();
        cook.setId("bbb");
        cook.setName("cooker?");
        cook.setSalary(15000.0);
        cook.eat();
        cook.work();
        System.out.println(cook.getId()+","+cook.getName()+","+cook.getSalary()+",");
    }
}
```



### 2.3 多态

多态：指对象的多种形态

如下面new了一个Student对象，可以是学生形态，也可以是人的形态

![](Images/image-20251120110753010.png)

没有封装就没有面向对象。没有面向对象就没有继承和多态。没有继承也就没有多态

也就是：

​	多态是出现在继承或者实现关系中的



#### 2.3.1 多态前言

##### 2.3.1.1 多态的应用场景

现有一个学生管理系统，有三个身份（后续可添加）去使用它，现有老师、学生、管理员。如果没有多态，就需要写三个不同的注册方法对应不同的身份这是不合理的，那么多态的出现可以让其全部统一赋值给父类，只要他们继承于Person父类，无论后续什么身份都能用这个方法注册，具有通用性且代码简洁

![](Images/image-20251120111112983.png)

**要注意的是：**

* 当一个方法的形参是一个类，我们可以传递这个类所有的子类对象。
* 当一个方法的形参是一个接口，我们可以传递这个接口所有的实现类对象（后面会学）。
* 而且多态还可以根据传递的不同对象来调用不同类中的方法。



##### 2.3.1.2 多态的定义和前提

**多态**： 是指同一行为，具有多个不同表现形式。

从上面案例可以看出，Cat和Dog都是动物，都是吃这一行为，但是出现的效果（表现形式）是不一样的。

 **前提【重点】**

1. 有继承或者实现关系

2. 方法的重写【意义体现：不重写，无意义】

3. 父类引用指向子类对象【格式体现】

   > 父类类型：指子类对象继承的父类类型，或者实现的父接口类型。

#### 2.3.2 什么是多态？

- 同类型的对象，表现出的不同形态

- 多态的体现格式：

```java
父类类型 对象名称 = new 子类/实现类构造期;
变量名.方法名();
```

- 多态的前提
  - 有继承关系
  - 有父类引用指向子类对象
    - Fu f = new Zi();
  - 有方法重写

![](Images/image-20251120111711329.png)

总结：

![](Images/image-20251120132802789.png)



#### 2.3.3 多态调用成员的特点

- 调用成员变量
  - 编译看左边，运行也看左边
    - 编译看左边：javac编译代码的时候，会看左边的父类中有没有这个变量，如果有编译成功，如果没有则编译失败
    - 运行也看左边：java运行代码的时候，实际获取的就是左边父类中成员变量的值
- 调用成员方法
  - 编译看左边，运行看右边
    - 编译看左边：javac编译代码的时候，会看左边的父类中有没有这个方法，如果有编译成功，如果没有则编译失败
    - 运行看右边：java运行代码的时候，实际运行的就是右边子类中的方法

```java
package com.company.polymorphism.test2;

public class Test {
    public static void main(String[] args) {
        // 多态的方式创建对象
        Animal a = new Dog();
        // 调用成员变量：编译看左边，运行也看左边
        // 编译看左边：javac编译代码的时候，会看左边的父类中有没有这个变量，如果有编译成功，如果没有则编译失败
        // 运行也看左边：java运行代码的时候，实际获取的就是左边父类中成员变量的值
        System.out.println(a.name);

        Animal animal = new Cat();
        // 调用成员方法：编译看左边，运行看右边
        // 编译看左边：javac编译代码的时候，会看左边的父类中有没有这个方法，如果有编译成功，如果没有则编译失败
        // 运行看右边：java运行代码的时候，实际运行的就是右边子类中的方法
        animal.show();

        /* 如何理解？
         Animal a = new Dog();
         Animal animal = new Cat();
         现在是用a去调用变量和方法
         而a/animal是Animal类型的，所以默认都会从Animal这个类中去找
         
         成员变量：在子类对象中，会把父类的成员变量也继承下的。那么通过a去调用变量的时候也就是调用的父类的变量
         成员方法：如果子类对方法进行了重写，那么在虚方法表中是会把父类的方法进行覆盖的
         */

    }
}

class Animal{
    String name = "动物";

    public void show(){
        System.out.println("Animal -- show");
    }
}

class Dog extends Animal{
    String name = "狗";

    @Override
    public void show(){
        System.out.println("Dog -- show");
    }
}

class Cat extends Animal{
    String name  = "猫";

    @Override
    public void show(){
        System.out.println("Cat -- show");
    }
}
```



##### 2.3.3.1 多肽调用成员的内存图解

首先是Test类的字节码文件加载到方法区，然后自动调用main方法，开始执行main方法的第一行代码

![](Images/image-20251120163713393.png)

第一行代码用到了两个类，一个是Animal类一个是Dog类，其中Animal类是Dog的父类，在Java加载字节码文件时，**永远是先加载父类，再加载子类**。

那这里的字节码加载顺序就是Object类 》Animal类 》Dog类

加载Object类会有其所有的成员变量和成员方法以及**虚方法表**，然后加载Animal类的时候其所有的成员变量和成员方法以及继承下来的虚方法表，把自己的虚方法添加虚方法表之后，加载Dog类的字节码文件，同样有其所有的成员变量和成员方法以及继承下来的虚方法表，把自己的虚方法添加虚方法表

但是子类中对show()方法进行了重写，那么Dog类就会重写虚方法表中的show()方法



![](Images/image-20251120164037710.png)

最后由于Animal是Dog的父类，Dog的字节码文件中还会记录自己父类Animal类这个字节码文件的位置

![](Images/image-20251120164547780.png)

然后创建变量，赋值地址值等。到下图才算是第一行代码运行完毕

![](Images/image-20251120164738887.png)

当通过多态方式建立对象后，如果调用的是变量，那么就会先从子类继承的父类变量中寻找，只有找不到才会到子类中查找

如果是Dog d = new Dog();的方式，那就会先从自己的类中寻找这个成员变量name，没有才会往上一级去寻找

![](Images/image-20251120165116918.png)

而当调用的是方法时：

在编译的时候，它首先会去父类的字节码文件中寻找show()方法，如果找到了就不会报错，代码正常。但是如果找不到，就会报错

![](Images/image-20251120165305833.png)

在实际运行的时候，则会直接去子类的虚方法表中查找show()方法，而又因为show()方法在子类中已经重写并覆盖了，那么就会执行重写后的方法

![](Images/image-20251120165453387.png)



#### 2.3.4 多态的优势和弊端

##### 优势

- 在多态形式下，右边对象可以实现解耦合，便于扩展和维护

如下图，当业务逻辑发生变化时，我不想让学生去工作了，想让老师去工作，那么只需要修改代码右边的部分就可以了，即：Person p = new Teacher();

而当业务逻辑又发生变更的时候，同样只需要修改右边部分的代码即可

这是多态的第一个优势：便于维护

![](Images/image-20251120171042869.png)

- 定义方法的时候，使用父类型作为参数，可以接受所有子类对象，体现多态的扩展性与便利

```java
package com.company.polymorphism.test1;

public class Test {
    public static void main(String[] args) {
        Student s = new Student();
        s.setName("张三");
        s.setAge(19);

        Teacher t = new Teacher();
        t.setName("李四");
        t.setAge(30);

        Administrator admin = new Administrator();
        admin.setName("管理员");
        admin.setAge(39);

        register(s);
        register(t);
        register(admin);

    }
		// 这里就是多态的第二个优势，可以用父类作为形参
  	// 那么这个参数就可以接受该父类以及所有子类的数据类型
    public static void register(Person person){
        person.show();
    }
}
```



##### 弊端

我们已经知道多态编译阶段是看左边父类类型的，如果子类有些独有的功能，此时**多态的写法就无法访问子类独有功能了**。

当调用成员方法的时候，编译看左边，运行看右边

那么在编译的时候会先检查左边的父类中有没有这个方法，如果没有直接报错

```java 
class Animal{
    public  void eat()｛
        System.out.println("动物吃东西！")
    ｝
}
class Cat extends Animal {  
  	@Override
    public void eat() {  
        System.out.println("吃鱼");  
    }  
   
    public void catchMouse() {  
        System.out.println("抓老鼠");  
    }  
}  

class Dog extends Animal {  
  	@Override
    public void eat() {  
        System.out.println("吃骨头");  
    }  
  
  	public void lookHome(){
      	System.out.println("看家")
    }
}

class Test{
    public static void main(String[] args){
        Animal a = new Cat();
        a.eat();
        a.catchMouse();//编译报错，编译看左边，Animal没有这个方法
    }
}
```



###### 弊端的解决方案(instance)

所以，想要调用子类特有的方法，必须做向下转型。

把调用者a变化子类类型就可以了

```java
class Test{
    public static void main(String[] args){
        Animal a = new Cat();
        a.eat();
      	// 转换的时候不能瞎转，如果转成其他类的类型，就会报错
      	Cat c = (Cat) a;
        a.catchMouse();//编译没报错，编译看左边，Cat中有这个方法
    }
}
```

###### 类型转换

回顾基本数据类型转换

- 自动转换: 范围小的赋值给范围大的.自动完成:double d = 5; 
- 强制转换: 范围大的赋值给范围小的,强制转换:int i = (int)3.14 

​     多态的转型分为向上转型（自动转换）与向下转型（强制转换）两种。

**向上转型（自动转换）**

- **向上转型**：多态本身是子类类型向父类类型向上转换（自动转换）的过程，这个过程是默认的。
  当父类引用指向一个子类对象时，便是向上转型。
  使用格式：

```java
父类类型  变量名 = new 子类类型();
如：Animal a = new Cat();
```

**原因是：父类类型相对与子类来说是大范围的类型，Animal是动物类，是父类类型。Cat是猫类，是子类类型。Animal类型的范围当然很大，包含一切动物。**所以子类范围小可以直接自动转型给父类类型的变量。

**向下转型（强制转换）**

- **向下转型**：父类类型向子类类型向下转换的过程，这个过程是强制的。
  一个已经向上转型的子类对象，将父类引用转为子类引用，可以使用强制类型转换的格式，便是向下转型。

使用格式：

```java
子类类型 变量名 = (子类类型) 父类变量名;
如:Aniaml a = new Cat();
   Cat c =(Cat) a;  
```



###### 类型转换的异常（使用instanceof关键字解决）

为了避免ClassCastException的发生，Java提供了 `instanceof` 关键字，给引用变量做类型的校验，格式如下：

```java
变量名 instanceof 数据类型 
如果变量属于该数据类型或者其子类类型，返回true。
如果变量不属于该数据类型或者其子类类型，返回false。
```

但是转换类型的时候如果转类型错了，就会发生ClassCastException(类型转换异常)

比如上面的代码，你最开始创建是Cat类型，后面转换类型的时候不能转为Dog类型，否则就会报类型转换异常

仍需要补全类型转换的代码

 ```java
 class Test{
     public static void main(String[] args){
         Animal a = new Cat();
         a.eat();
       	// 转换的时候不能瞎转，如果转成其他类的类型，就会报错
       	if(a instanceof Dog){
           	Dog d = (Dog) a;
           	d.lookHome();
         }else if (a instanceof Cat){
           	Cat c = (Cat) a;
           	c.catchMouse();
         }else{
           	System.out.println("没有这个类型，无法转换");
         }
     }
 }
 ```



这里引申出了一个instanceof的JDK14的新特性，由于我用的JDK8，这里了解即可

```java
class Test{
    public static void main(String[] args){
        Animal a = new Cat();
        a.eat();
      	// 转换的时候不能瞎转，如果转成其他类的类型，就会报错
      	// JDK14的新特性
      	// 解释：先判断a是否为Dog类型，如果是则强转成Dog类型，转换之后变量名为d
      	// 如果不是，则不强转，结果直接是false
      	if(a instanceof Dog d){
          	d.lookHome();
        }else if (a instanceof Cat c){
          	c.catchMouse();
        }else{
          	System.out.println("没有这个类型，无法转换");
        }
    }
}
```



##### 总结：

![](Images/image-20251120174926834.png)



### 2.4 包

#### 2.4.1 包的概述以及规则

什么是包？

​	包就是文件夹。用来管理各种不同功能的Java类，方便后期代码维护

包名的规则：

​	公司域名反写+包的作用，需要全部英文小写，见名知意

​	com.company.function(当前包的作用)

而包名+类名又称之为：全类名或者全限定名，这才是类真正的名字

![](Images/image-20251121133338575.png)



#### 2.4.2 使用其他类的规则

​	使用其他类时，需要使用全类名

![](Images/image-20251121134217569.png)

但是这种方式太过麻烦，于是就有了**import关键字**的出现

![](Images/image-20251121134351039.png)

但也不是所有情况都需要导包

- 首先就是使用java.lang包中的类时，不需要导包
  - java.lang包是Java的核心包
- 使用同一个包中的类时，不需要导包

注意事项

- 除了以上两种情况都需要导包
- 其中同时使用两个包中的同名类，需要用全类名



### 2.5 final关键字

​	在Java中，被final修饰的东西就是不可被改变的

引言：继承中子类可以在父类的基础上改写父类内容，比如，方法重写。如果有一个方法我不想别人去改写里面内容，该怎么办呢？Java提供了`final` 关键字，表示修饰的内容不可变。

能被final关键字修饰的有：方法、类、变量

- 方法
  - 表明该方法是最终方法，不能被重写
- 类
  - 表明该类是最终类，不能被继承
- 变量
  - 被修饰后称之为常量，只能被赋值一次

![](Images/image-20251121141322946.png)



#### 2.5.1 修饰类

final修饰的类叫最终类，不能被继承。

格式如下：

```java
final class 类名 {
}
```

代码:

```java
final class Fu {
}
// class Zi extends Fu {} // 报错,不能继承final的类
```

查询API发现像 `public final class String` 、`public final class Math` 、`public final class Scanner` 等，很多我们学习过的类，都是被final修饰的，目的就是供我们使用，而不让我们所以改变其内容。

#### 2.5.2 修饰方法

final修饰的方法叫最终方法，不能被重写。
格式如下：

```java
修饰符 final 返回值类型 方法名(参数列表){
    //方法体
}
```

代码: 

```java
class Fu2 {
	final public void show1() {
		System.out.println("Fu2 show1");
	}
	public void show2() {
		System.out.println("Fu2 show2");
	}
}

class Zi2 extends Fu2 {
//	@Override
//	public void show1() {
//		System.out.println("Zi2 show1");
//	}
	@Override
	public void show2() {
		System.out.println("Zi2 show2");
	}
}
```



#### 2.5.3 修饰变量

​	实际开放中，常量一般作为系统的配置信息，方便维护，提高可读性

常量的命名规范：

- 单个单词：全部大写
- 多个单词：全部大写，单词之间用下划线隔开

细节：

- final修饰的变量是基本数据类型
  - 那么变量存储的**数据值**不能发生改变
- final修饰的变量是引用数据类型
  - 那么变量存储的**地址值**不能发生改变，对象内部的可以改变

核心：

​	常量记录的数据是不能发生改变的

![](Images/image-20251121154720957.png)

##### 局部变量

按照规则来即可

##### 成员变量

成员变量涉及到初始化的问题，初始化方式有显示初始化和构造方法初始化，只能选择其中一个：

- 显示初始化(在定义成员变量的时候立马赋值)（常用）；

```java
public class Student {
    final int num = 10;
}
```

- 构造方法初始化(在构造方法中赋值一次)（不常用，了解即可）。

  **注意：每个构造方法中都要赋值一次！**

```java
public class Student {
    final int num = 10;
    final int num2;

    public Student() {
        this.num2 = 20;
//     this.num2 = 20;
    }
    
     public Student(String name) {
        this.num2 = 20;
//     this.num2 = 20;
    }
}
```



#### 2.5.4 final关键字也就说明了为什么字符串是不可变的

首先解释一下Java底层中，String字符串的本质是《private final char value[]》，其中有个final，证明是当字符串被赋值之后，外加是使用private修饰的，地址值就是不可变的了，同时也无法外界获取这个value数组，没法改数组的数据。

但是JDK版本的不同，底层也不同

JDK8及以前，底层存储用的是字符数组char[] value，内存占用为每个字符2字节

![](Images/image-20251121180211457.png)

JDK9及以后，底层存储使用了byte[] value，内存占用根据内容为1或者2字节，内存更高效

![](Images/image-20251121180759770.png)



### 2.6 权限修饰符

#### 2.6.1 概述

权限修饰符：是用来控制一个成员能够被访问的范围的

可以修饰成员变量、方法、构造方法、内部类



- public：公共的，所有地方都可以访问。

- protected：本类 ，本包，其他包中的子类都可以访问。

- 默认（没有修饰符）：本类 ，本包可以访问。

  注意：默认是空着不写，不是default

- private：私有的，当前类可以访问。

`public > protected > 默认 > private`

#### 2.6.2 权限修饰符的分类

在Java中提供了四种访问权限，使用不同的访问权限修饰符修饰时，被修饰的内容会有不同的访问权限

![](Images/image-20251124161519698.png)

可见，public具有最大权限，而private则是最小权限。

#### 2.6.3 全线修饰符的使用规则

实际开发中，一般只用private和public

- 成员变量：private(私有)
- 方法：public(公开)
- 构造方法：public(公开)

**特例：如果方法中的代码是抽取其他方法中的共性代码，这个方法一般也私有**



### 2.7 代码块

就是下图中的 `{ }`

![image-20251124165550937](Images/image-20251124165550937.png)

根据代码块出现的位置不同，可以把它分为三类

- 局部代码块
  - 可以写在方法里面的局部代码块
- 构造代码块
  - 可以写在成员位置
- 静态代码块
  - 加上了static关键字进行修饰的的静态代码块



#### 2.7.1 局部代码块

局部：指的就是方法里面

代码块就是大括号

所以局部代码块就是：写在方法里面的一段单独的大括号

**作用：提前结束变量的生命周期**

这个是以前的计算机硬件水平过低，不像今天计算机硬件发展起来，内存很大，基本不会使用



#### 2.7.2 构造代码块

构造方法里的sout代码重复了，可以抽取出来并放到构造代码块中

![](Images/image-20251124172300846.png)

构造代码块就是写在成员位置的

当创建本类student对象的时候，会优先于构造方法执行。所以一般会将构造方法重复的代码提取写到构造代码块中

![](Images/image-20251124172349417.png)



构造代码块的三个知识点

- 写在成员位置的代码块
- 作用：可以把多个构造方法中重复的代码抽取出来
- 执行时机：我们在创建本类对象的时候会先执行构造代码块再执行构造方法

但构造代码块也基本不会使用了，原因：必定会执行构造代码块的代码，如果某次new对象的时候不想其执行，就没有办法，太死板，不够灵活



取而代之的是**使用this()的方式**或者**抽取成一个通用的方法**

举例：

1、当一个类中有三个构造方法，其中两个构造方法有重复的代码，此时会把重复的代码写在其中一个构造方法中，在另一个构造方法中使用this()去调用它

2、或者直接提取成一个方法，用的时候调用即可

![](Images/image-20251124173645980.png)



#### 2.7.3 静态代码块（重点）

- 格式：`static{}`
- 特点：需要通过static关键字修饰，随着类的加载而加载，并且自动触发、只执行一次
- 使用场景：在类加载的时候，做一些数据初始化的时候使用



举例：在曾经的学生管理系统中优化

```java
public class main {

    // 学习static静态代码块后，可以使用其初始化一些用户信息
   // 这里记得用static修饰
    static ArrayList<User> userList = new ArrayList<>();

    static {
        // 添加一个默认的管理员
        User testUser = new User("Admin", "admin", "450923200008050099", "12345678910");
        userList.add(testUser);
    }
}
```





### 2.8 抽象类和抽象方法

#### 2.8.1 抽象类前言

##### 2.8.1.1 引言

当继承中，把共有的提取到父类中时，work()这个方法的方法体对于每个对象是不同的，子类只有进行方法重写才能把work()方法变成符合自己的，比如学生的工作是学习；老师的工作是教书。

![](Images/image-20251125104553700.png)

但这会有个弊端，子类也可以不重写work()方法，这时解决的方案是：

如果一个方法抽取到父类中，其到方法体不确定，那就不写方法体，并用abstract关键字修饰方法，这个work方法就会变成抽象方法，而抽象方法子类必须强制重写，否则子类的代码就会报错

而抽象方法所在的类就是抽象类 abstract class xxx

![](Images/image-20251125105054403.png)

##### 2.8.1.2 引入

​	父类中的方法，被它的子类们重写，子类各自的实现都不尽相同。那么父类的方法声明和方法主体，只有声明还有意义，而方法主体则没有存在的意义了(因为子类对象会调用自己重写的方法)。换句话说，父类可能知道子类应该有哪个功能，但是功能具体怎么实现父类是不清楚的（由子类自己决定），父类只需要提供一个没有方法体的定义即可，具体实现交给子类自己去实现。**我们把没有方法体的方法称为抽象方法。Java语法规定，包含抽象方法的类就是抽象类**。

- **抽象方法**：没有方法体的方法。
- **抽象类**：包含抽象方法的类。



#### 2.8.2 定义格式

- 抽象方法
  - 将共性的行为(方法)抽取到父类之后，由于每个子类执行的内容是不一样的，所以在父类中不能确定具体的方法体。该方法就可以定义为抽象方法
- 抽象类
  - 如果一个类中存在抽象方法，那么该类就必须声明为抽象类

![](Images/image-20251125110306048.png)



抽象方法的定义格式：`权限修饰符 abstract 返回值类型 方法名(参数列表);`

抽象类的定义格式：`public abstract class 类名{}`



#### 2.8.3 抽象类的使用

**要求**：继承抽象类的子类**必须重写父类所有的抽象方法**。否则，该子类也必须声明为抽象类。

代码举例：

```java
// 父类,抽象类
abstract class Employee {
	private String id;
	private String name;
	private double salary;
	
	public Employee() {
	}
	
	public Employee(String id, String name, double salary) {
		this.id = id;
		this.name = name;
		this.salary = salary;
	}
	
	// 抽象方法
	// 抽象方法必须要放在抽象类中
	abstract public void work();
}

// 定义一个子类继承抽象类
class Manager extends Employee {
	public Manager() {
	}
	public Manager(String id, String name, double salary) {
		super(id, name, salary);
	}
	// 2.重写父类的抽象方法
	@Override
	public void work() {
		System.out.println("管理其他人");
	}
}

// 定义一个子类继承抽象类
class Cook extends Employee {
	public Cook() {
	}
	public Cook(String id, String name, double salary) {
		super(id, name, salary);
	}
	@Override
	public void work() {
		System.out.println("厨师炒菜多加点盐...");
	}
}

// 测试类
public class Demo10 {
	public static void main(String[] args) {
		// 创建抽象类,抽象类不能创建对象
		// 假设抽象类让我们创建对象,里面的抽象方法没有方法体,无法执行.所以不让我们创建对象
//		Employee e = new Employee();
//		e.work();
		
		// 3.创建子类
		Manager m = new Manager();
		m.work();
		
		Cook c = new Cook("ap002", "库克", 1);
		c.work();
	}
}
```

此时的方法重写，是子类对父类抽象方法的完成实现，我们将这种方法重写的操作，也叫做**实现方法**。



#### 2.8.4 注意事项

- 抽象类不能实例化
  - 实例化就是创建对象的意思
- 抽象类中不一定有抽象方法，但有抽象方法的类一定是抽象类
- 可以有构造方法
  - 虽然抽象类不能实例化，但是当创建其子类对象的时候，可以通过构造方法给属性赋值
    - 父类是抽取了子类共有的属性，如果父类(抽象类)无法实例化，那怎么给共有的属性赋值？此时就用到了构造方法
- 抽象类的子类
  - 要么重写抽象类中的所有抽象方法
  - 要么是抽象类



针对可以有构造方法的示例代码：

```java
// 父类
package com.company.abstracttest;

public abstract class Person {
    private String name;

    private int age;

    public Person() {
    }

    public Person(String name, int age) {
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

    public abstract void work();
}
// 子类
package com.company.abstracttest;

public class Student extends Person{

    public Student() {
    }

    public Student(String name, int age) {
        super(name, age);
    }

    @Override
    public void work(){
        System.out.println("学生在学习");
    }
}
// 测试类
package com.company.abstracttest;

public class Test {
    public static void main(String[] args) {
        Student s = new Student("zhangsan", 23);
        System.out.println(s.getName()+ ", "+s.getAge());
    }
}
```



#### 2.8.5 抽象类和抽象方法的意义

​	抽象类存在的意义是为了被子类继承，否则抽象类将毫无意义。抽象类可以强制让子类，一定要按照规定的格式进行重写。

强制子类必须按照抽象方法的格式进行重写，多人协作时有助于统一性，便于开发

![](Images/image-20251125145630456.png)



#### 2.8.6 总结

- 抽象类的作用？
  - 抽取共性时，无法确定方法体，就把方法定义为抽象的
  - 强制让子类按照某种格式重写
  - 抽象方法所在的类，必须是抽象类
- 抽象类和抽象方法的格式？
  - `权限修饰符 abstract 返回值类型 方法名(参数)`
  - `public abstract class 类名{}`
- 继承抽象类有哪些要注意？
  - 要么重写抽象类中的所有抽象方法
  - 要么是抽象类

不需要背，只要当idea报错之后，知道如何修改即可。

关于抽象类的使用，以下为语法上要注意的细节，虽然条目较多，但若理解了抽象的本质，无需死记硬背。

1. 抽象类**不能创建对象**，如果创建，编译无法通过而报错。只能创建其非抽象子类的对象。

   > 理解：假设创建了抽象类的对象，调用抽象的方法，而抽象方法没有具体的方法体，没有意义。

2. 抽象类中，可以有构造方法，是供子类创建对象时，初始化父类成员使用的。

   > 理解：子类的构造方法中，有默认的super()，需要访问父类构造方法。

3. 抽象类中，不一定包含抽象方法，但是有抽象方法的类必定是抽象类。

   > 理解：未包含抽象方法的抽象类，目的就是不想让调用者创建该类对象，通常用于某些特殊的类结构设计。

4. 抽象类的子类，必须重写抽象父类中**所有的**抽象方法，否则子类也必须定义成抽象类，编译无法通过而报错。 

   > 理解：假设不重写所有抽象方法，则类中可能包含抽象方法。那么创建对象后，调用抽象的方法，没有意义。

5. 抽象类存在的意义是为了被子类继承。

   > 理解：抽象类中已经实现的是模板中确定的成员，抽象类不确定如何实现的定义成抽象方法，交给具体的子类去实现。



### 2.9 接口

#### 2.9.1 接口前言

##### 2.9.1.1 为什么会有接口？

如下图中，在动物这个继承体系中，吃饭、喝水都是共性行为，提取到父类（动物类）中没什么问题，但是如果想添加一个游泳方法的时候，写在父类此时就不合适了，兔子是不会游泳的，如果写在父类，那就证明子类都有这个功能。

此时可以把游泳写到一个接口中，在这个拥有游泳功能的接口编写游泳的规则

**接口：就是一种规则**。

![](Images/image-20251125152057021.png)

接口是一种规则。

比如在写搬家功能的时候，搬家的方式有许多种，如果限定了某个对象（比如搬家公司、搬家的车、个人等）作为参数，其他对象则无法使用不符合逻辑。

此时可以用接口写明搬家的规则，只要是符合搬家接口规定的规则所编写的方法，都能用搬家这个功能

接口不代表一类事物，是一种规则，是对行为的抽象

![](Images/image-20251125152818518.png)

##### 2.9.1.2 接口和抽象类的异同

抽象类：一般是父类中会出现，因为抽取了共性方法，只是方法体无法确定，此时就需要抽象方法，而抽象类本身就代表了一种事物

接口：不是表示一类事物，更多的侧重于某种行为

![](Images/image-20251125154148753.png)



#### 2.9.2 接口的定义和使用

概述：

类与接口的关系为实现关系，即**类实现接口**，该类可以称为接口的实现类，也可以称为接口的子类。实现的动作类似继承，格式相仿，只是关键字不同，实现使用 ` implements`关键字。

****

定义：

- 接口用关键字interface来定义
  - `public interface 接口名{}`
- 接口不能实例化
- 接口和类之间是实现关系，通过implements关键字表示
  - `public class 类名 implements 接口名{}`
- 接口的子类（实现类）
  - 要么重写接口中的所有抽象方法
  - 要么是抽象类

注意点：

- 接口和类的实现关系，可以单实现，也可以多实现
  - `public class 类名 implements 接口名1, 接口名2{}`
- 实现类还可以在继承一个类的同时，实现多个接口
  - `public class 类名 extends 父类 implements 接口名1, 接口名2{}`

****

要求：

1. 必须重写实现的全部接口中所有抽象方法。
2. 如果一个类实现了接口，但是没有重写完全部接口的全部抽象方法，这个类也必须定义成抽象类。

****

意义：

**接口体现的是一种规范，接口对实现类是一种强制性的约束，要么全部完成接口申明的功能，要么自己也定义成抽象类。这正是一种强制性的规范**。

#### 2.9.3 接口中成员的特点

- 成员变量
  - 只能是常量
  - 默认的修饰符：`public static final`
- 构造方法
  - 没有
    - 没有需要赋值的成员变量，也就不需要构造方法
- 成员方法
  - 只能是抽象方法
  - 默认的修饰符：`public abstract`
  - JDK7以前：接口中只能定义抽象方法
  - JDK8的新特性：接口中可以定义有方法体的方法
  - JDK9的新特性：接口中可以定义私有方法



#### 2.9.4 接口和类之间的关系

- 类和类的关系
  - 继承关系，只能单继承，不能多继承，但是可以多层继承
- 类和接口的关系
  - 实现关系，可以单实现，也可以多实现，还可以在继承一个类的同时实现多个接口
    - 无论实现了多少接口，都必须把所有的抽象方法重写
    - 如果多个接口有重名的方法怎么办？
      - 同名同参数同返回值：多个接口中有重名的方法只需要重写一次就可以了
      - 同名但参数不同（重载）：需要分别实现
      - 同名同参数但返回值不同：编译错误
- 接口和接口的关系
  - 继承关系，可以单继承，也可以多继承
    - 此时如果实现类实现是最下面的子接口的话，就要重写所有抽象方法



综合案例：

![](Images/image-20251126105145443.png)

```java
// 父类人
package com.company.interfacetest.test2;

// 因为现在我不想让外界直接去创建人的对象
// 因为直接创建顶层父类人的对象此时是没有意义的
// 所以我就把他写为抽象的
public abstract class Sportsman {
    private String name;

    private int age;

    public Sportsman() {
    }

    public Sportsman(String name, int age) {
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

// 说英语接口
package com.company.interfacetest.test2;

public interface SpeakEnglish {
    public abstract void speakEnglish();
}

// 子类-教练
package com.company.interfacetest.test2;

public abstract class Coach extends Sportsman{
    public Coach() {
    }

    public Coach(String name, int age) {
        super(name, age);
    }

    public abstract void teach();
}

// 子类-运动员
package com.company.interfacetest.test2;

public abstract class Player extends Sportsman{

    public Player() {
    }

    public Player(String name, int age) {
        super(name, age);
    }

    public abstract void study();
}

// 乒乓球教练
package com.company.interfacetest.test2;

public class TableTennisCoach extends Coach implements SpeakEnglish{

    public TableTennisCoach() {
    }

    public TableTennisCoach(String name, int age) {
        super(name, age);
    }

    @Override
    public void teach() {
        System.out.println("教打乒乓球");
    }

    @Override
    public void speakEnglish() {
        System.out.println("说英语");
    }
}

// 篮球教练
package com.company.interfacetest.test2;

public class BasketballCoach extends Coach{
    public BasketballCoach() {
    }

    public BasketballCoach(String name, int age) {
        super(name, age);
    }

    @Override
    public void teach() {
        System.out.println("教打篮球");
    }
}

// 乒乓球运动员
package com.company.interfacetest.test2;

public class TableTennisPlayer extends Player implements SpeakEnglish{
    public TableTennisPlayer() {
    }

    public TableTennisPlayer(String name, int age) {
        super(name, age);
    }

    @Override
    public void study() {
        System.out.println("学打乒乓球");
    }

    @Override
    public void speakEnglish() {
        System.out.println("说英语");
    }
}

// 篮球运动员
package com.company.interfacetest.test2;

public class BasketballPlayer extends Player{
    public BasketballPlayer() {
    }

    public BasketballPlayer(String name, int age) {
        super(name, age);
    }

    @Override
    public void study() {
        System.out.println("学打篮球");
    }
}

// 测试类
package com.company.interfacetest.test2;

public class Test {
    public static void main(String[] args) {
        TableTennisCoach t = new TableTennisCoach("zhangsan", 35);
        System.out.println(t.getName()+", "+t.getAge());
        t.teach();
        t.speakEnglish();

        BasketballPlayer b = new BasketballPlayer("lisi", 23);
        System.out.println(b.getName()+", "+b.getAge());
        b.study();
    }
}
```



#### 2.9.5 JDK8开始接口中新增的方法

- JDK7以前：接口中只能定义抽象方法。
- JDK8的新特性：接口中可以定义有方法体的方法。（默认、静态）
- JDK9的新特性：接口中可以定义私有方法。

****

JDK8:新特性是为了在接口升级的时候，为了兼容性而使用的。(默认)

- 允许在接口中定义默认方法，需要使用关键字default修饰
  - 作用：解决接口升级的问题
- 接口中**默认方法**的定义格式：
  - 格式：`public default 返回值类型 方法名(参数列表){}`
  - 示例：public default void show(){}
- 接口中默认方法的注意事项：
  - 默认方法不是抽象方法，所以不强制被重写。但是如果被重写，重写的时候需要去掉default关键字（其他实现类也需要跟着重写）
  - public可以省略，default不能省略
  - 如果实现了多个接口，多个接口中存在相同名字的默认方法，子类就必须对该方法进行重写

****

JDK8:新特性是为了在接口升级的时候，为了兼容性而使用的。(静态)

- 允许在接口中定义静态方法，需要用static修饰
- 接口中**静态方法**的定义格式：
  - 格式：`public static 返回值类型 方法名(参数列表){}`
  - 示例：public static void show(){}
- 接口中静态方法的注意事项：
  - 静态方法只能通过接口名调用，不能通过实现类名或者对象名调用
  - public可以省略，static不能省略

****

JDK9新特性：JDK8及以前如果接口中有重复的代码，一般是提取成一个方法然后再调用。但是这个方法只有在接口中调用才有意义，在其他地方调用则没有意义。

于是为了解决这个问题，JDK9以后可以把public方法修改成private，变成私有方法，只允许在接口中调用，不需要外类访问

![](Images/image-20251126143605949.png)

- 接口中私有方法的定义格式
  - 给默认方法使用的
    - 格式：`private 返回值类型 方法名(参数列表){}`
    - 示例：private void show(){}
  - 给静态方法使用的
    - 格式：`private static 返回值类型 方法名(参数列表){}`
    - 示例：private static void method(){}



#### 2.9.6 接口的应用

1、**接口代表规则，是行为的抽象。想要让哪个类拥有一个行为，就让这个类实现对应的接口就可以了**。

- 想要让某个Javabean去拥有对应的行为那就实现对应的接口就可以了

![](Images/image-20251126145208215.png)

****

2、**当一个方法的参数是接口时，可以传递接口所有实现类的对象，这种方式称之为接口多态**。

- 一个方法中的参数写成了接口，那么在调用这个方法的时候，就可以传递这个接口所有的实现类对象
  - 这也是接口的多态

![](Images/image-20251126145437602.png)

当把实现类传递过来之后，就会形成一个叫做《接口类型等于new实现类对象》，在运行的时候也会遵守编译看左边，运行看右边的原则

接口类型 j = new 实现类对象();

![](Images/image-20251126150226593.png)



#### 2.9.7 接口的细节

不需要背，只要当idea报错之后，知道如何修改即可。

关于接口的使用，以下为语法上要注意的细节，虽然条目较多，但若理解了抽象的本质，无需死记硬背。

1. 当两个接口中存在相同抽象方法的时候，该怎么办？

> 只要重写一次即可。此时重写的方法，既表示重写1接口的，也表示重写2接口的。

2. 实现类能不能继承A类的时候，同时实现其他接口呢？

> 继承的父类，就好比是亲爸爸一样
> 实现的接口，就好比是干爹一样
> 可以继承一个类的同时，再实现多个接口，只不过，要把接口里面所有的抽象方法，全部实现。

3. 实现类能不能继承一个抽象类的时候，同时实现其他接口呢？

> 实现类可以继承一个抽象类的同时，再实现其他多个接口，只不过要把里面所有的抽象方法全部重写。

4. 实现类Zi，实现了一个接口，还继承了一个Fu类。假设在接口中有一个方法，父类中也有一个相同的方法。子类如何操作呢？

> 处理办法一：如果父类中的方法体，能满足当前业务的需求，在子类中可以不用重写。
> 处理办法二：如果父类中的方法体，不能满足当前业务的需求，需要在子类中重写。

5. 如果一个接口中，有10个抽象方法，但是我在实现类中，只需要用其中一个，该怎么办?

> 可以在接口跟实现类中间，新建一个中间类（适配器类）
> 让这个适配器类去实现接口，对接口里面的所有的方法做空重写。
> 让子类继承这个适配器类，想要用到哪个方法，就重写哪个方法。
> 因为中间类没有什么实际的意义，所以一般会把中间类定义为抽象的，不让外界创建对象



### 2.10 内部类

内部类属于类的五大成员之一

类的五大成员：属性、方法、构造方法、代码块、内部类

#### 2.10.1 内部类前言

什么是内部类：将一个类A定义在另一个类B里面，里面的那个类A就称为**内部类**，B则称为**外部类**。可以把内部类理解成寄生，外部类理解成宿主。

什么时候使用内部类：一个事物内部还有一个独立的事物，内部的事物脱离外部的事物无法独立使用，（人里面有一颗心脏；汽车内部有一个发动机等等）也是为了实现更好的封装性

##### 2.10.1.1 什么是内部类？

在一个类的里面，再定义一个类

Outer是外部类，Inner是内部类。

与内外部类没有任何关系的统称为：**外部其他类**。

以后就可以在外部其他类中创建内部类的对象，并调用其的方法

![](Images/image-20251126160725456.png)

##### 2.10.1.2 为什么要学习内部类

如下图：发动机定义在车类中不合适，但其又不能单独作为一个类（因为发动机依赖车）

所以：

- 内部类表示的事物是外部类的一部分
- 内部类丹毒出现没有任何意义



内部类的访问特点

- 内部类可以直接访问外部类的成员，包括私有
- 外部类要访问内部类的成员，必须创建对象

![](Images/image-20251126161238391.png)

##### 2.10.1.3 内部类的分类

按定义的位置来分

1. **成员内部内**，类定义在了成员位置 (类中方法外称为成员位置，无static修饰的内部类)
2. **静态内部类**，类定义在了成员位置 (类中方法外称为成员位置，有static修饰的内部类)
3. **局部内部类**，类定义在方法内
4. **匿名内部类**，没有名字的内部类，可以在方法中，也可以在类中方法外。

#### 2.10.2 成员内部类

1、写在成员位置的，没有用static修饰的，属于外部类的成员

2、成员内部类可以被一些修饰符所修饰，比如：private、默认、protected、public等

3、在成员内部类里面，JDK16之前不能定义静态变量，JDK16开始才可以定义静态变量

4、创建内部类对象时，**对象中有一个隐含的Outer.this（外部类.this）记录外部类对象的地址值**。

**内部类的使用格式**：

```java
 外部类.内部类。 // 访问内部类的类型都是用 外部类.内部类
```

**获取成员内部类对象的两种方式**：

方式一：外部直接创建成员内部类的对象

```java
外部类.内部类 变量 = new 外部类（）.new 内部类（）;
```

方式二：在外部类中定义一个方法提供内部类的对象

**案例演示**

```java
方式一：
public class Test {
    public static void main(String[] args) {
        //  宿主：外部类对象。
       // Outer out = new Outer();
        // 创建内部类对象。
        Outer.Inner oi = new Outer().new Inner();
        oi.method();
    }
}

class Outer {
    // 成员内部类，属于外部类对象的。
    // 拓展：成员内部类不能定义静态成员。
    public class Inner{
        // 这里面的东西与类是完全一样的。
        public void method(){
            System.out.println("内部类中的方法被调用了");
        }
    }
}


方式二：
public class Outer {
    String name;
    private class Inner{
        static int a = 10;
    }
    public Inner getInstance(){
        return new Inner();
    }
}

public class Test {
    public static void main(String[] args) {
        Outer o = new Outer();
        System.out.println(o.getInstance());


    }
}
```

##### 2.10.2.1 成员内部类的代码如何书写

```java
public class Car{ // 外部类
  	String carName;
  	int carAge;
  	class Engine{	// 成员内部类（没有被static修饰）
      	String engineName;
      	int engineAge;
    }
}
```

##### 2.10.2.2 获取成员内部类对象

- 方式一：在外部类中编写方法，对外提供内部类的对象
  - 使用场景：使用private修饰了内部类的时候
- 方式二：直接创建格式：外部类名.内部类名 对象名 = 外部类对象.内部类对象;
  - 使用场景：除上边private修饰内部类以外的场景，通常都使用这种方式

##### 2.10.2.3 成员内部类如何获取外部类的成员变量

案例引入：

```java
// 内部类所在类
package com.company.innerclass.test3;

public class Outer {
    private int a = 10;

    class Inner{
        // 实际上内部类不止a一个成员变量
        // 还有一个Outer this
        // private final Outer this$0 = outerInstance(指向创建内部类是的外部类实例);
        private int a = 20;

        public void show(){
            int a = 30;
            // System.out.println(??); //10
            // System.out.println(??); //20
            // System.out.println(??); //30

            /*
            * 作此题的时候需要记得就近原则
            * 30直接打印a
            * 20打印this.a
            * */
            // 至于10
            System.out.println(Outer.this.a);
            // 20
            System.out.println(this.a);
            // 30
            System.out.println(a);
        }
    }
}


// 测试类
package com.company.innerclass.test3;

public class Test {
    public static void main(String[] args) {
        Outer.Inner oi = new Outer().new Inner();
        oi.show();

    }
}
```

##### 2.10.2.4 内部类的内存图

Test的字节码文件加载到方法区，自动调用main方法并入栈

![](Images/image-20251126200641586.png)

此时第一行代码用到了Outer（外部类）和Inner（内部类），那么就会把内部类和外部类的字节码文件加载到方法区中，值得注意的是在内存中，外部类和内部类是相互独立的字节码文件

![](Images/image-20251126201553586.png)

然后等号的右边new了两个对象，那就会在内存中创建两个空间，分别用于存储外部类对象和内部类对象。

其中内部类对象Java还会给其加一个**隐藏的成员变量Outer this**，这个变量就用来记录外部类对象的地址值。Outer.this就是获取了外部类对象的地址值

![](Images/image-20251126204155424.png)

然后把002内部类的地址值赋值给栈内存中的oi变量

![](Images/image-20251126202053721.png)

oi调用了show方法，此时show方法入栈，那么this记录的就是oi调用者的地址值

![](Images/image-20251126202304857.png)

直接打印a的时候，触发就近原则，打印就是30

打印this.a的时候，那意思就是打印002地址值下a的变量值，那就是20

![](Images/image-20251126203156092.png)

打印Outer.this.a的时候，之前说的内部类对象Java会隐藏的给一个this（记录的是外部类的地址值）。

打印的时候会先找到内部类，然后去找内部类对应的外部类对象，找到了外部类对象也就得到了其的地址值（001），那么此时打印的就是001地址值下的变量a的值

![](Images/image-20251126203316900.png)



#### 2.10.3 静态内部类

成员内部类的特殊情况，使用了static修饰内部类，称之为静态内部类

**静态内部类的使用格式**：

```
外部类.内部类。
```

**静态内部类对象的创建格式**：

```java
外部类.内部类  变量名 = new  外部类.内部类构造器;
```

**调用方法的格式：**

* 调用非静态方法的格式：先创建对象，用对象调用
* 调用静态方法的格式：外部类名.内部类名.方法名();

静态内部类：

- 静态内部类只能访问外部类中的静态变量和静态方法，如果想要访问非静态的需要创建对象
  - 即静态只能访问静态
- 创建静态内部类对象的格式
  - `外部类名.内部类名 对象名 = new 外部类名.内部类名();`
  - 调用非静态方法的格式
    - 已经创建了静态内部类的对象，直接通过对象调用即可
- 调用静态方法的格式
  - 不需要创建对象
  - `外部类名.内部类名.方法名();`
- 想要访问非静态的变量或方法，那就需要创建外部类的对象

总结：

![](Images/image-20251126212520342.png)

- 总结：静态内部类与其他类的用法完全一样。只是访问的时候需要加上外部类.内部类。
- **拓展1**:静态内部类可以直接访问外部类的静态成员。
- **拓展2**:静态内部类不可以直接访问外部类的非静态成员，如果要访问需要创建外部类的对象。
- **拓展3**:静态内部类中没有隐含的Outer.this。

#### 2.10.4 局部内部类

- 将内部类定义在**方法里面**就叫做局部内部类，类似于方法里面的局部变量
- 外界是无法直接使用局部内部类，需要在方法内部创建局部内部类的对象并使用
- 该类可以直接访问外部类的成员，也可以访问方法内的局部变量

定义格式:

```java
class 外部类名 {
	数据类型 变量名;
	
	修饰符 返回值类型 方法名(参数列表) {
		// …
		class 内部类 {
			// 成员变量
			// 成员方法
		}
	}
}
```

示例代码：

```java
package com.company.innerclass.test5;

public class Outer {

    // 成员变量
    int a = 20;

    public void method1(){

        // 局部变量
        int b = 10;

        // 局部内部类
        class Inner{
            int c = 3;
            // JDK16+
//            static int d = 40;

            public void show1(){
                System.out.println("局部内部类的show1方法");
            }

            // JDK16+
            /*public static void show2(){
                System.out.println("局部内部类的show2方法");
            }*/

        }

        // JDK8中，内部类没法创建静态变量和静态方法
        // 想要使用局部内部类，就得在该方法内部创建其对象
        Inner i = new Inner();
        System.out.println(i.c);
        i.show1();
    }
}
```



#### 2.10.5 匿名内部类

##### 2.10.5.1 概述

匿名内部类本质上就是隐藏了名字的内部类

格式：包含了三个部分（继承\实现、方法重写、创建对象）

```java
new 类名或者接口名(){
 		重写方法;
};
```

从语法上来讲，这个整体其实是匿名内部类对象

****

举例：（接口）

```java
// 接口
package com.company.innerclass.test6;

public interface Swim {
    public abstract void swim();
}

// 测试类+匿名内部类
package com.company.innerclass.test6;

public class Test {
    public static void main(String[] args) {
        // 匿名内部类（接口）
        new Swim(){
            @Override
            public void swim() {
                System.out.println("重写了Swim接口中的swim方法");
            }
        };
    }
}
```

如何理解这个匿名内部类的写法？

1、这一段就是类，只是他没有名字，也就是匿名内部类

{ ==》类的开始
      @Override
       public void swim() {
            System.out.println("重写了Swim接口中的swim方法");
				}
} ==》类的结束

2、然后无名类实现了Swim接口，那么就需要重写这个接口所有的抽象方法

3、new是new的无名类

4、()小括号的理解：就是new这个无名类的对象的时候，用的是空参构造去创建的

所以从语法上来讲，这个整体其实是匿名内部类的对象

****

举例：（类）

```java
// 类
package com.company.innerclass.test6;

public abstract class Animal {
    public abstract void eat();
}

// 测试类+匿名内部类
package com.company.innerclass.test6;

public class Test {
    public static void main(String[] args) {
        // 匿名内部类（类）
        new Animal(){
            @Override
            public void eat() {
                System.out.println("重写了Animal类中的抽象方法eat");
            }
        };
    }
}
```

如何理解这个匿名内部类的写法？

1、这一段就是类，只是他没有名字，也就是匿名内部类

{ ==》类的开始
            @Override
            public void eat() {
                System.out.println("重写了Animal类中的抽象方法eat");
            }
}; ==》类的结束

2、然后无名类继承了抽象类Animal，那么就需要重写这个接口所有的抽象方法

3、new是new的无名类

4、()小括号的理解：就是new这个无名类的对象的时候，用的是空参构造去创建的

所以从语法上来讲，这个整体其实是匿名内部类的对象

****

 小扩展：实际上匿名内部类也有名字，可以去out文件下查看字节码文件的文件名，一般是由《外部类+$+序号》组成名字，只是不需要我们写，Java会帮忙起名字

##### 2.10.5.2 匿名内部类的使用

**实际上，如果我们希望定义一个只要使用一次的类，就可考虑使用匿名内部类。匿名内部类的本质作用就是为了*简化代码***。 

之前我们使用接口时，似乎得做如下几步操作：

1. 定义子类
2. 重写接口中的方法
3. 创建子类对象
4. 调用重写后的方法

简化以上操作的代码示例：

```java
package com.company.innerclass.test6;

public class Test {
    public static void main(String[] args) {
        // 使用例子
        // 如何调用method方法？
        method(
            //在内部里直接用匿名内部类
            new Animal() {
                @Override
                public void eat() {
                    System.out.println("狗吃骨头");
                }
            }
        );

    }

    public static void method(Animal animal){
        // 匿名内部类是Animal的子类，可以知道是多态的形式
        // 调用方法时遵循的原则：编译看左边，运行看右边
        animal.eat();
    }
}
```

##### 2.10.5.3 匿名内部类的前提和格式

匿名内部类必须**继承一个父类**或者**实现一个父接口**。

**匿名内部类格式**

```java
new 父类名或者接口名(){
    // 方法重写
    @Override 
    public void method() {
        // 执行语句
    }
};
```



##### 总结：

- 什么是匿名内部类？
  - 隐藏了名字的内部类，**可以写在成员位置，也可以写在局部位置**。
- 匿名内部类的格式？
  - new 类名/接口名(){方法重写;};
- 格式的细节
  - 包含了继承或者实现、方法重写、创建对象
  - 整体就是《一个类的子类对象》或者《接口的实现类对象》
- 使用场景
  - 当方法的参数是接口或者抽象类时，可以将匿名内部类作为参数传递
    - 以接口为例，可以传递这个接口所有的实现类对象。如果实现类只要使用一次，就可以用匿名内部类简化代码

```java
package com.company.innerclass.test6;

public class Test {
    public static void main(String[] args) {
        // 匿名内部类（接口）
        new Swim(){
            @Override
            public void swim() {
                System.out.println("重写了Swim接口中的swim方法");
            }
        };

        // 匿名内部类（类）
        new Animal(){
            @Override
            public void eat() {
                System.out.println("重写了Animal类中的抽象方法eat");
            }
        };

        // 使用例子
        // 如何调用method方法？
        method(
            //在内部里直接用匿名内部类
            new Animal() {
                @Override
                public void eat() {
                    System.out.println("狗吃骨头");
                }
            }
        );

    }

    public static void method(Animal animal){
        // 匿名内部类是Animal的子类，可以知道是多态的形式
        // 调用方法时遵循的原则：编译看左边，运行看右边
        animal.eat();
    }
}
```



## 3.华容道项目

### JFrame

1、javax.swing.JFrame对象可以生成一个界面

2、jFrame.setSize(int, int)可以设置界面的宽高

3、jFrame.setTitle(String)可以设置界面的标题

4、jFrame.setLocationRelativeTo(null)可以设置界面到屏幕的正中央

5、jFrame.setAlwaysOnTop(true)可以设置界面置顶

6、jFrame.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE)可以设置关闭界面的时候让代码一起停止

7、jFrame.setLayout(null)可以取消布局管理器的默认设置（放正中央）



### JMenuBar

JMenuBar是菜单的整个对象，菜单下有选项(JMenu)，选项下有条目(JMenuItem)

1、javax.swing.JMenuBar对象可以生成一个菜单

2、javax.swing.JMenu(String)对象可以生成一个菜单的选项

3、javax.swing.JMenuItem(String)对象可以生成一个选项下的条目

4、把条目添加到选项中：`jMenu.add(jMenuItem)`

5、把选项添加到菜单中：`jMenuBar.add(jMenu)`

6、给整个界面设置菜单：`jFrame.setJMenuBar(jMenuBar)`



### JLabel

JLabel是图片管理容器，ImageIcon是单个图像对象

1、javax.swing.ImageIcon对象可以存放一张图片

2、javax.swing.JLabel对象可以创建一个图片管理容器

3、jLabel.setBounds(x,y,width,height)可以按照坐标放入到管理容器中

4、getContentPane().add(jLabel)把管理容器放入界面的第三部分【隐藏的容器（panel）】中

5、jLabel.setBorder(new BevelBorder(BevelBorder.LOWERED));

​	0(BevelBorder.RAISED)是边框突出来，1(BevelBorder.LOWERED)是凹进去



补充：

坐标

![](Images/坐标.png)

界面左上角的点可以看做是坐标的原点，横向的是X轴，纵向的是Y轴。

图片的位置其实取决于图片左上角的点，在坐标中的位置。

如果是（0,0）那么该图片会显示再屏幕的左上角。



### 事件

事件是可以被组件识别的操作

当你对组件干了某件事情之后，就会执行对应的代码

- 事件源：按钮、图片、窗体等
- 事件：对事件源进行的操作叫做事件
- 绑定监听：当事件源上发生了某个事件，则执行某段代码
  - KeyListener(键盘监听)
    - 就是对组件用键盘进行了操作
  - MouseListener(鼠标监听)
    - 就是对组件用鼠标进行了操作
  - ActionListener(动作监听)
    - 简单理解是键盘和鼠标监听的精简版
      - 鼠标左键点击
      - 空格

#### 监听的三种实现方式

* 定义实现类实现接口
* 匿名内部类
* 本类实现接口



#### 监听一个按钮的单机事件

- 动作监听
- 鼠标监听中的单机事件
- 鼠标监听中的松开事件



#### 动作监听

一个抽象方法

- actionPerformed(ActionEvent e)
  - 使用前记得先获取操作的按钮对象
    - Object source = e.getSource();



#### 鼠标监听

五个抽象方法

- mouseClicked(MouseEvent e)
  - 在组件上单击（按下并松开）鼠标按钮时调用
- mouseEntered(MouseEvent e)
  - 在鼠标滑入组件时调用
- mouseExited(MouseEvent e)
  - 在鼠标滑出组件时调用
- mousePressed(MouseEvent e)
  - 在组件上按下（不松）鼠标按钮时调用
- mouseReleased(MouseEvent e)
  - 在组件上松开鼠标按钮时调用

![](Images/image-20251203142059656.png)



#### 键盘监听

三个抽象方法

- keyPressed(KeyEvent e)
  - 按下（不松）某个键时调用
    - 如果按下某个键之后没有松开，会一直重复调用该方法
- keyReleased(KeyEvent e)
  - 松开某个键时调用
  - 那如何区分按下键是哪个呢？
    - int code = e.getKeyCode();
    - 每个按键都有一个编号与之对应（但与ASCII码表无关），a是65
- keyTyped(KeyEvent e) --不常用
  - 键入键时调用

![](Images/image-20251203143203028.png)



### 路径

* 绝对路径

  从判断开始的路径，此时路径是固定的。

```java
C:\\a.txt
```

* 相对路径

  没有从判断开始的路径

```java
aaa\\bbb\\a.txt
```

目前为止，在idea中，相对路径是相对当前项目而言的。



## 4.包装类

包装类：基本数据类型对应的饮用类型

### 4.1 前言

#### 4.1.1 如何理解包装类

说白了就是把基本数据类型变成了一个对象

包装类就需要通过new关键字来创建一个对象，所以栈内存中变量n存储的是地址值，对象中记录的对应的数据值

包装类：就是用一个对象，把基本数据类型给包起来

![](Images/image-20251213092218642.png)

#### 4.1.2 为什么要学习包装类

Java中万物皆对象，整数也不例外。对于一个方法的参数可以用Object对象来接收，但是如果传入的是基本数据类型则就无法接收，程序具有局限性

![](Images/image-20251213092637843.png)

其中，学习的集合，也只能存储对象，不能存储基本数据类型，这时就需要用到包装类

![](Images/image-20251213092829595.png)



### 4.2 概述

Java提供了两个类型系统，基本类型与引用类型，使用基本类型在于效率，然而很多情况，会创建对象使用，因为对象可以做更多的功能，如果想要我们的基本类型像对象一样操作，就可以使用基本类型对应的包装类

| 基本数据类型 | 对应包装类    |
| :----------: | ------------- |
|     byte     | Byte          |
|    short     | Short         |
|     char     | **Character** |
|     int      | **Integer**   |
|     long     | Long          |
|    float     | Float         |
|    double    | Double        |
|   boolean    | Boolean       |

其中char和int的两个包装类记一下就好，其余都是首字母变大，后续使用最多的也是Integer包装类

### 4.3 Integer

#### 4.3.1 获取Integer对象的方式，区别（掌握）

JDK5以前利用《构造方法》获取Integer对象

- `public Integer(int value)`
  - 根据传递的整数创建一个Integer对象
- `public Integer(String s)`
  - 根据传递的字符串创建一个Integer对象

JDK5以前利用《静态方法》获取Integer对象

- `public static Integer valueOf(int i)`
  - 根据传递的整数创建一个Integer对象
- `public static Integer valueOf(String s)`
  - 根据传递的字符串创建一个Integer对象
- `public static Integer valueOf(String s, int radix)`
  - 根据传递的字符串和进制创建一个Integer对象

以上两种获取Integer对象的方式了解即可

需要掌握的是这两种方式获取对象的区别

代码：

```java
package com.company.integertest;

public class IntegerDemo1 {
    public static void main(String[] args) {
        // Integer获取对象两种方式的区别
        Integer i1 = Integer.valueOf(127);
        Integer i2 = Integer.valueOf(127);
        System.out.println(i1 == i2);

        Integer i3 = Integer.valueOf(128);
        Integer i4 = Integer.valueOf(128);
        System.out.println(i3 == i4);

        Integer i5 = new Integer(127);
        Integer i6 = new Integer(127);
        System.out.println(i5 == i6);

        Integer i7 = new Integer(128);
        Integer i8 = new Integer(128);
        System.out.println(i7 == i8);
    }
}
```

****

结果是：true、false、false、false

底层原理：

查看valueOf()方法的源码可以得知，在[IntegerCache.low, IntegerCache.high]（也就是[-128,127]范围之间会直接拿底层已经创建好的对象使用

超出了这个范围那就会new一个

![](Images/image-20251213101254365.png)

这里是high值的由来以及便利创建[-128,127]共266个对象

![](Images/image-20251213101811748.png)

那么为什么底层需要这样设计？

因为在实际开发中，-128～127之间的数据，用的比较多

如果每次使用都是new对象，那么太浪费内存了

所以Java底层提前把这个范围之间的每一个数据都创建好对象

如果要用到了不会创建新的，而是返回已经创建好的对象



### 4.4 装箱和拆箱

基本数据类型与对应的包装类对象之间，来回转换的过程称之为**装箱**与**拆箱**。

- **装箱**：从基本类型转换为对应的包装类对象。
- **拆箱**：从包装类对象转换为对应的基本类型。

JDK5以前，包装类的计算很麻烦，需要包装类和基本数据类型之间不停的转换

用Integer与 int为例：（看懂代码即可）

基本数值---->包装对象

```java
Integer i = new Integer(4);//使用构造函数函数
Integer iii = Integer.valueOf(4);//使用包装类中的valueOf方法
```

包装对象---->基本数值

```java
int num = i.intValue();
```

示例：

```java
Integer i1 = new Integer(1);
Integer i2 = new Integer(2);
// 1、把对象进行拆箱，变成基本数据类型
// 2、基本数据类型相加
// 3、把得到的结果再此进行装箱（再变回包装类）
int result = i1.intValue() + i2.intValue();
Integer i3 = new Integer(result);
System.out.println(i3);
```



### 4.5 自动装箱和自动拆箱

- 自动装箱
  - 把基本数据类型会自动的变成其对应的包装类
- 自动拆箱
  - 把包装类自动的变成其对应的基本数据类型

JDK5及以后：对于做基本类型与包装类之间的转换进行了优化

基本数据类型与包装类的装箱、拆箱动作可以自动完成

`Integer i = 10;`在底层：会去自动调用静态方法valueOf得到一个Integer对象，只不过这个动作不需要手动操作

```java
Integer i = 4;//自动装箱。相当于Integer i = Integer.valueOf(4);
i = i + 5;//等号右边：将i对象转成基本数值(自动拆箱) i.intValue() + 5;
//加法运算完成后，再次装箱，把基本数值转成对象。
```

因此：**在JDK5及以后，int和Integer可以看做是同一个东西，因为在内部可以自动转化**。



### 4.3~4.5 小结：

![](Images/image-20251213104521328.png)



### 4.6 Integer常见的成员方法

#### 4.6.1 转化对应的进制

- `static String toBinaryString(int i)`

  - 得到对应的二进制

- `static String toOctalString(int i)`

  - 得到对应的八进制

- `static String toHexString(int i)`

  - 得到对应的十六进制

    - 在Object类的clone()方法中，就用到了这个

    - ```java
      public String toString() {
          return getClass().getName() + "@" + Integer.toHexString(hashCode());
      }
      ```

#### 4.6.2 String类型转化成基本数据类型（重要）

- `static int parseInt(String s)`[非常重要]
  - 将字符串类型的整数转换成int类型的整数

前三个方法返回值是String类型是有原因的，字符串中可以0开头，而且二进制可能会非常长超过int类型或long类型的长度

第四个方法非常重要：

​	Java是强类型语言：每种数据在Java中都有各自的数据类型

​	在计算的时候，如果不是同一种数据类型就无法直接计算

> 注意:如果字符串参数的内容无法正确转换为对应的基本类型，则会抛出`java.lang.NumberFormatException`异常。

除了**Character类**之外，其他所有包装类都具有`parseXxx静态方法`可以将字符串参数转换为对应的基本类型：

- `public static byte parseByte(String s)`
  - 将字符串参数转换为对应的byte基本类型。
- `public static short parseShort(String s)`
  - 将字符串参数转换为对应的short基本类型。
- **`public static int parseInt(String s)`**
  - **将字符串参数转换为对应的int基本类型。**
- **`public static long parseLong(String s)`**
  - **将字符串参数转换为对应的long基本类型。**
- `public static float parseFloat(String s)`
  - 将字符串参数转换为对应的float基本类型。
- `public static double parseDouble(String s)`
  - 将字符串参数转换为对应的double基本类型。
- `public static boolean parseBoolean(String s)`
  - 将字符串参数转换为对应的boolean基本类型。



#### 4.6.3 基本数据类型转化为String类型（重要）

- 转换方式
  - 方式一：直接在数字后加一个空字符串
  - 方式二：通过String类静态方法valueOf()

- 示例代码：

```java
public class IntegerDemo {
    public static void main(String[] args) {
        //int --- String
        int number = 100;
        //方式1
        String s1 = number + "";
        System.out.println(s1);
        //方式2
        //public static String valueOf(int i)
        String s2 = String.valueOf(number);
        System.out.println(s2);
        System.out.println("--------");
    }
}
```

### 4.7 此时可改进键盘录入

之前用的都是第一套体系，现在有了字符串转换成基本数据类型后，使用第二套（好处查看前面）

应该使用`String line = sc.nextLine()`方法

然后结合`包装类.parse包装类(line)`方法得到想要的数据





## 5.枚举类

### 引入

在Java中，有时会遇到某个变量只能有固定几个值的情况，比如

- 星期（只能是星期一至星期日）
- 性别（男/女）
- 方向（东南西北）

如果用int或者String来表示，有可能会遇到非法值（比如"hello"作为星期，999作为方向），这个使用**枚举（Enum）**就能解决这个问题



### 特点

枚举的特点

1. 是一种特殊的类，但只能有**有限个实例**（不能动态创建新实例）。

2. 所有实例在编译时已知，可以避免非法值。

3. 更加可读、可维护，比 int 或 String 更安全。

4. 默认继承 `java.lang.Enum`，不能再继承其他类（但可以实现接口）。

5. 线程安全、单例

   1. 枚举实例是类加载时初始化的，由 JVM 保证只实例化一次，天生就是单例模式，且线程安全。

6. 默认是final的

7. 可以用在switch语句中

   1. Java 对枚举有专门的语法支持，switch 里写枚举代码非常简洁。

   2. ```java
      public void handleStatus(UserStatus status) {
          switch (status) {
              case NORMAL:
                  System.out.println("正常用户逻辑");
                  break;
              case DISABLED:
                  System.out.println("禁用用户逻辑");
                  break;
              case FROZEN:
                  System.out.println("冻结用户逻辑");
                  break;
          }
      }
      ```

   3. 

8. 默认实现了`Comparable` 和 `Serializable` 接口

   1. 枚举天然可排序、可序列化，且序列化机制有特殊保护，不会被序列化破坏单例。



### 如何定义

最简单的方式，以性别为例

```java
/**
 * 用户性别枚举
 */
public enum Gender {
    // 所有合法实例，必须写在枚举类的最前面
    MALE,   // 男
    FEMALE, // 女
    UNKNOWN // 未知
}
```

使用方式也很简单：`枚举名.常量名`。

```java
// 直接用 枚举名.常量名 获取实例
Gender gender = Gender.MALE;
```



### 使用场景

**核心判断标准：值是固定、有限、很少变动的**

1. **状态类**：用户状态、订单状态、审核状态（待审核、通过、驳回）
2. **类型类**：性别、支付方式（微信、支付宝、银行卡）、操作类型（新增、修改、删除）
3. **错误码类**：业务错误码 + 错误信息的统一管理
4. **常量分组**：把同一类的常量打包管理，比如星期几、月份、季节



### 常用方法

以用户状态为例

```java
/**
 * 用户状态枚举
 */
public enum UserStatus {
    // 1. 先列出所有实例，调用构造方法赋值
    NORMAL(1, "正常"),
    DISABLED(2, "禁用"),
    FROZEN(3, "冻结");

    // 2. 定义枚举的属性（一般用 final 修饰，不可修改）
    private final Integer code;
    private final String desc; // 描述

    // 3. 私有构造方法：默认就是 private，写不写都一样
    // 作用：给上面的常量实例初始化属性
    UserStatus(Integer code, String desc) {
        this.code = code;
        this.desc = desc;
    }

    // 4. 提供 getter 方法获取属性值（枚举属性一般是只读的，只给getter不给setter）
    public Integer getCode() {
        return code;
    }

    public String getDesc() {
        return desc;
    }
  
  	// 还能写业务方法:根据 code 反查枚举实例
    // 自定义方法：根据状态码获取对应的枚举实例
    public static UserStatus getByCode(Integer code) {
        if (code == null) {
            return null;
        }
        // 遍历所有枚举实例
        for (UserStatus status : values()) {
            if (status.code.equals(code)) {
                return status;
            }
        }
        return null;
    }
}
```



| 方法                   | 作用                                            | 示例                                           |
| :--------------------- | :---------------------------------------------- | :--------------------------------------------- |
| `values()`             | 返回包含所有枚举实例的数组，顺序和定义顺序一致  | `UserStatus[] all = UserStatus.values();`      |
| `valueOf(String name)` | 根据枚举常量的名称字符串，返回对应的枚举实例    | `UserStatus s = UserStatus.valueOf("NORMAL");` |
| `name()`               | 返回枚举常量的名称字符串（和常量名完全一致）    | `UserStatus.NORMAL.name()` → `"NORMAL"`        |
| `ordinal()`            | 返回枚举常量的序号（从 0 开始，按定义顺序排序） | `UserStatus.NORMAL.ordinal()` → `0`            |

其中，

1、不要使用ordinal()存数据库

​	它的值完全由定义顺序决定，如果你以后在中间插入一个新枚举，后面所有常量的 ordinal 都会变，数据库里的数据直接全乱了。

​	存数据库一定要用自定义的 `code` 字段，和顺序无关。

2、比较枚举的时候用`==`号即可

​	枚举是单例的，用`==`比`equals()`更高效，也不会空指针报错
