# JDK8

## Lambda表达式

1、当前使用场景：

​	forEach循环

​	简化匿名内部类

原代码：

```java
    //排序
    public void order(ArrayList<Poker> list) {
        // 排序的时候
        // 控制台是从小到大的
        // 但是画面中我们通常会把最大的放左边，也就是需要和控制台的反着来
        Collections.sort(list, new Comparator<Poker>() {
            @Override
            public int compare(Poker o1, Poker o2) {
                System.out.println(list);
                // 黑桃1的名字：1-1
                // 小王的名字： 5-1
                // 获取o1的花色和值的价值
                int color1 = Integer.parseInt(o1.getName().substring(0, 1));
                int value1 = getValue(o1);

                // 获取o2的花色和值的价值
                int color2 = Integer.parseInt(o2.getName().substring(0, 1));
                int value2 = getValue(o2);

                // 对其进行降序排序
                int result = value2 - value1;

                // 对结果进行判断
                if (result == 0){
                    // 数字相同，那就判断花色
                    return color2 - color1;
                }else {
                    // 否则就是按价值来排序
                    return result;
                }
            }
        });
    }
```

改成lambda表达式：

```java
    //排序
    public void order(ArrayList<Poker> list) {
        // 排序的时候
        // 控制台是从小到大的
        // 但是画面中我们通常会把最大的放左边，也就是需要和控制台的反着来
        Collections.sort(list, ( o1,  o2)->{
                System.out.println(list);
                // 黑桃1的名字：1-1
                // 小王的名字： 5-1
                // 获取o1的花色和值的价值
                int color1 = Integer.parseInt(o1.getName().substring(0, 1));
                int value1 = getValue(o1);

                // 获取o2的花色和值的价值
                int color2 = Integer.parseInt(o2.getName().substring(0, 1));
                int value2 = getValue(o2);

                // 对其进行降序排序
                int result = value2 - value1;

                // 对结果进行判断
                if (result == 0){
                    // 数字相同，那就判断花色
                    return color2 - color1;
                }else {
                    // 否则就是按价值来排序
                    return result;
                }
        });
    }
```



### 1.引入

lambda的应用场景：

​	集合框架与Stream API。

​	简化集合操作、结合Stream API处理数据。

其最基本的特点就是可以用来简化匿名内部类的书写

简化匿名内部类的示例代码：

```java
package com.company.demo;

import java.util.Arrays;
import java.util.Comparator;

public class LambdaDemo1 {
    public static void main(String[] args) {
        Integer[] arr = {2,3,1,5,6,7,8,4,9};

        /*Arrays.sort(arr, new Comparator<Integer>() {
            @Override
            public int compare(Integer o1, Integer o2) {
                return o1 - o2;
            }
        });*/

        /*
        * new Comparator<Integer>() {
            @Override
            public int compare
          这一段都可以删掉，然后注意还删除了一个左大括号，那么就需要把对应的右大括号也删除
        * */
        Arrays.sort(arr, (Integer o1, Integer o2)->{
                return o1 - o2;
            }
        );

        System.out.println(Arrays.toString(arr));
    }
}
```

### 2.函数式编程

函数式编程（Functional programming）是一种思想特点。

与之前学习的面向对象区别：

​	面向对象思想：先找对象，让对象做事情

​	函数式编程思想：忽略面向对象的复杂语法，<font color="red">**强调做什么，而不是谁去做**</font>。

而Lambda表达式就是函数式编程思想的体现

### 3.Lambda表达式的标准格式

Lambda表达式是JDK8及以后开始的一种新语法形式。

格式：

- `() ->{}`
  - ()：对应着方法的形参
  - ->：固定格式
  - {}：对应着方法的方法体

![](Images/image-20251224151606810.png)

其中有三个注意点

- Lambda表达式只能<font color="red">**简化函数式接口的匿名内部类**</font>的书写。
- 函数式接口：
  - 有且只有一个抽象方法的接口，叫做函数式接口
  - 接口上方可以加`@FunctionalInterface`注解
    - 如果没法进行校验，就可以加这个注解
    - 满足语法规则，加上这个注解之后它是不会报错的
    - 如果不满足，则代码会报错

报错情况：

![](Images/image-20251224153406462.png)

满足规则情况：

![](Images/image-20251224153435779.png)



#### 小结

好处：说白了就是让我们写的代码更加的简洁，让我们更加的关注于方法体，而不是受限于面向对象的语法特点

![](Images/image-20251224153723873.png)

### 4.Lambda表达式的省略写法

省略核心：**可推导，可省略**。

Lambda的省略规则：

- 参数类型可以省略不写
- 如果只有一个参数，参数类型可以省略，同时()也可以省略
- 如果Lambda表达式的方法体只有一行，大括号，分号，return可以省略不写，但需要同时省略

省略的示例代码：

```java
package com.company.demo;

import java.util.Arrays;
import java.util.Comparator;

public class LambdaDemo3 {
    public static void main(String[] args) {
        Integer[] arr = {2,3,1,5,6,7,8,4,9};

        /*Arrays.sort(arr, new Comparator<Integer>() {
            @Override
            public int compare(Integer o1, Integer o2) {
                return o1 - o2;
            }
        });*/

        // lambda的完整格式
        /*Arrays.sort(arr, (Integer o1, Integer o2)->{
                    return o1 - o2;
                }
        );*/

        /*
        Lambda的省略规则：
        - 参数类型可以省略不写
        - 如果只有一个参数，参数类型可以省略，同时()也可以省略
        - 如果Lambda表达式的方法体只有一行，大括号，分号，return可以省略不写，但需要同时省略
        * */
        // 根据省略规则再进行省略
        // 1、首先是()里的数据类型可以省略
        //  原因：(o1, o2)两个形参的数据类型都是Integer，且与匿名内部类的(Integer o1, Integer o2)能够一一对应，可省略
        //      如果这里形参只有一个，能够把小括号也省略了，但是这里有两个，不能省略
        // 2、此时方法体只有一行：return o1 - o2;
        //  所以大括号{}，分号;，return 这三个可省略，但需要同时省略
        Arrays.sort(arr, (o1, o2)-> o1 - o2);

        System.out.println(Arrays.toString(arr));
    }
}
```



#### 省略写法小结

省略核心：<font color="red">可推导，可省略</font>。

- 参数类型可以省略不写
- 如果只有一个参数，参数类型可以省略，同时小括号()也可以省略
- 如果Lambda表达式的方法体只有一行，大括号{}，分号;，return 这三个可省略，但需要同时省略





## 方法引用

**需先学习完Stream流再来学习方法引用**

### 1.引入

介绍：

​	把已经有的方法拿过来用，当做函数式接口中抽象方法的方法体

****

写Arrays工具类的sort排序方法的时候，第一个参数是要排序的数组。

第二个参数就是排序的规则，Comparator接口又是一个函数式接口，所以可以使用Lambda表达式简化。但是Lambda表达式不是最简单的，还可以进一步简化。

![](Images/image-20260115200514304.png)

简化的时候，排序的规则甚至不需要写。可以把已经存在的方法直接拿过来用，

把这个已经存在的方法当作是函数式接口中抽象方法的方法体

![](Images/image-20260115202835281.png)

比如说现在已经有一个写好的subtraction，在第二个参数比较规则里就可以直接去使用它，这就是方法引用

![](Images/image-20260115203826814.png)

但不是所有的方法都能引用，需要满足四个条件

其中第一个条件是对引用处的要求：

​	1、<span style="color:red;">引用处必须是函数式接口</span>。

剩余三个条件则是对被引用方法的要求：

​	2、<span style="color:red;">被引用的方法必须已经存在</span>。

​	3、<span style="color:red;">被引用方法的形参和返回值需要跟抽象方法保持一致</span>。

​		比如下图的compare方法和subtraction方法在**参数**和**返回值**是一模一样的

​	4、<span style="color:red;">被引用方法的功能要满足当前需求</span>。	

​		比如下图的compare方法和subtraction方法都是用第二个参数减第一个参数

​	这个被引用的方法可以是Java已经写好的，也可以是第三方的工具类

![](Images/image-20260115204620409.png)

示例代码：

```java
package com.company.demo1;

import java.util.Arrays;
import java.util.Comparator;

public class MethodReferenceDemo1 {
    public static void main(String[] args) {
        // 需求：创建一个数组，进行倒叙排序
        Integer[] arr = {3, 5, 4, 1, 6, 2};

        // 匿名内部类
        /*Arrays.sort(arr, new Comparator<Integer>() {
            @Override
            public int compare(Integer o1, Integer o2) {
                return o2-o1;
            }
        });*/

        // Lambda表达式
//        Arrays.sort(arr, ( o1, o2) -> o2 - o1);

        // 方法引用
        // 表示引用MethodReferenceDemo1类里面的subtraction方法
        // 把这个方法当作抽象方法的方法体
        Arrays.sort(arr, MethodReferenceDemo1::subtraction);

        // 验证
        System.out.println(Arrays.toString(arr));
    }

    public static int subtraction(int num1, int num2) {
        return num2 - num1;
    }
}
```



方法引用的出现原因

在使用Lambda表达式的时候，我们实际上传递进去的代码就是一种解决方案：拿参数做操作

那么考虑一种情况：如果我们在Lambda中所指定的操作方案，已经有地方存在相同方案，那是否还有必要再写重复逻辑呢？答案肯定是没有必要

那我们又是如何使用已经存在的方案的呢？

这就是我们要讲解的方法引用，我们是通过方法引用来使用已经存在的方案



总结：

![](Images/image-20260115212541858.png)



### 2.方法引用符

- 方法引用符

  `::`  该符号为<span style="color:red;">引用运算符</span>，而它所在的表达式被称为方法引用

- 推导与省略

  - 如果使用Lambda，那么根据“可推导就是可省略”的原则，无需指定参数类型，也无需指定的重载形式，它们都将被自动推导
  - 如果使用方法引用，也是同样可以根据上下文进行推导
  - 方法引用是Lambda的孪生兄弟



### 3.方法引用的分类



#### 3.1 引用静态方法

也叫引用类方法，被静态修饰的是属于类的，随着类的加载而加载

- 格式：`类名::静态方法`

- 举例：Integer::parseInt

  - Integer类的方法：public static int parseInt(String s) 将此String转换为int类型数据

- 练习描述

  - 定义一个接口(Converter)，里面定义一个抽象方法 int convert(String s);

  - 定义一个测试类(ConverterDemo)，在测试类中提供两个方法

    - 一个方法是：useConverter(Converter c)
    - 一个方法是主方法，在主方法中调用useConverter方法

  - ```java
    public interface Converter {
        int convert(String s);
    }
    
    public class ConverterDemo {
        public static void main(String[] args) {
    
    		//Lambda写法
            useConverter(s -> Integer.parseInt(s));
    
            //引用类方法
            useConverter(Integer::parseInt);
    
        }
    
        private static void useConverter(Converter c) {
            int number = c.convert("666");
            System.out.println(number);
        }
    }
    ```

  - 

代码示例：

下图报错的原因是，这里并非是函数式接口

![](Images/image-20260117112631807.png)

需求是把集合的String类型转换成int类型

思路：首先是找到一个函数式接口，能够看到Function<T,R>就是函数式接口

![](Images/image-20260117113507820.png)

![](Images/image-20260117113521847.png)

然后正常书写匿名内部类

![](Images/image-20260117113727715.png)

查看Integer.parseInt静态方法能够知道，这个方法是Java已经写好的，和我们要写的匿名内部类的形参和返回值都一致，并且功能都是将String类型转换成int类型，符合方法引用的四个条件

那就可以将匿名内部类改写成方法引用的方式

```java
package com.company.demo2;

import java.util.ArrayList;
import java.util.Collections;
import java.util.function.Function;

public class MethodReferenceDemo1 {
    public static void main(String[] args) {
        /*
         * 集合中有以下数字，要求把他们都变成int类型
         * */

        ArrayList<String> list = new ArrayList<>();
        Collections.addAll(list, "1", "2", "3", "4", "5");

        /*list.stream()
                .map(new Function<String, Integer>() {
            @Override
            public Integer apply(String s) {
                return Integer.parseInt(s);
            }
        }).forEach(s -> System.out.println(s));*/
        list.stream()
                .map(Integer::parseInt)
                .forEach(s -> System.out.println(s));
    }
}
```



#### 3.2 引用成员方法

格式：`对象::成员方法`

##### 3.2.1 引用其他类的成员方法

格式：`其他类对象::方法名`

- 示例

  - "HelloWorld"::toUpperCase

  - String类中的方法：public String toUpperCase() 将此String所有字符转换为大写

- 练习描述

  - 定义一个类(PrintString)，里面定义一个方法

    public void printUpper(String s)：把字符串参数变成大写的数据，然后在控制台输出

  - 定义一个接口(Printer)，里面定义一个抽象方法

    void printUpperCase(String s)

  - 定义一个测试类(PrinterDemo)，在测试类中提供两个方法

    - 一个方法是：usePrinter(Printer p)
    - 一个方法是主方法，在主方法中调用usePrinter方法

  - 代码演示


  ```java
  public class PrintString {
      //把字符串参数变成大写的数据，然后在控制台输出
      public void printUpper(String s) {
          String result = s.toUpperCase();
          System.out.println(result);
      }
  }
  
  public interface Printer {
      void printUpperCase(String s);
  }
  
  public class PrinterDemo {
      public static void main(String[] args) {
  
  		//Lambda简化写法
          usePrinter(s -> System.out.println(s.toUpperCase()));
  
          //引用对象的实例方法
          PrintString ps = new PrintString();
          usePrinter(ps::printUpper);
  
      }
  
      private static void usePrinter(Printer p) {
          p.printUpperCase("HelloWorld");
      }
  }
  
  ```

- 使用说明

  Lambda表达式被对象的实例方法替代的时候，它的形式参数全部传递给该方法作为参数

示例代码：

```java
package com.company.demo3;

import java.util.ArrayList;
import java.util.Collections;
import java.util.function.Predicate;

public class MethodReferenceDemo1 {
    public static void main(String[] args) {
        /*
         * 引用成员方法
         * 需求：
         *   集合中有一些名字，按照要求过滤数据
         *   数据："张无忌","周芷若","赵敏","张强","张三丰"
         * 要求：
         *   只要以张开头，而且名字是三个字的
         * */

        ArrayList<String> list = new ArrayList<>();
        Collections.addAll(list, "张无忌", "周芷若", "赵敏", "张强", "张三丰");

        /*list.stream()
                .filter(name->name.startsWith("张"))
                .filter(name->name.length()==3)
                .forEach(name-> System.out.println(name));*/

        /*list.stream().filter(new Predicate<String>() {
            @Override
            public boolean test(String s) {
                return s.startsWith("张") && s.length() == 3;
            }
        });*/

        /*list.stream()
                .filter(new StringOperation()::stringJudge)
                .forEach(s-> System.out.println(s));*/

        // 静态方法中是没有this的，只能new一个本类自己的对象来调用
        list.stream()
                .filter(new MethodReferenceDemo1()::stringJudge)
                .forEach(s-> System.out.println(s));
    }

    public boolean stringJudge(String s) {
        return s.startsWith("张") && s.length() == 3;
    }
}
```





##### 3.2.2 引用本类的成员方法

格式：`this::方法名`

小细节：引用处不能是静态方法（因为静态方法是没有this和super关键字）

- 比如下图的代码，当在static方法中引用成员方法，此时如果直接使用this::stringJudge方法的话是会报错的
- <span style="color:red;">静态方法中是没有this的，只能new一个本类自己的对象来调用</span>。

```java
package com.company.demo3;

import java.util.ArrayList;
import java.util.Collections;
import java.util.function.Predicate;

public class MethodReferenceDemo1 {
    public static void main(String[] args) {
        /*
         * 引用成员方法
         * 需求：
         *   集合中有一些名字，按照要求过滤数据
         *   数据："张无忌","周芷若","赵敏","张强","张三丰"
         * 要求：
         *   只要以张开头，而且名字是三个字的
         * */

        ArrayList<String> list = new ArrayList<>();
        Collections.addAll(list, "张无忌", "周芷若", "赵敏", "张强", "张三丰");

        list.stream()
                .filter(new MethodReferenceDemo1()::stringJudge)
                .forEach(s-> System.out.println(s));
    }

    public boolean stringJudge(String s) {
        return s.startsWith("张") && s.length() == 3;
    }
}
```





##### 3.2.3 引用父类的成员方法

格式：`super::方法名`

小细节：引用处不能是静态方法（因为静态方法是没有this和super关键字）



#### 3.3 引用构造方法

为什么要引用构造方法？

很简单，就是为了创建对象

格式：`类名::new`

示例：`Student::new`

注意点：只要能保证构造方法结束之后生成的对象，和引用处的抽象方法返回值保持一致即可



示例代码：

```java
package com.company.demo4;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class MethodReferenceDemo1 {
    public static void main(String[] args) {
        /*
         * 集合里面存储姓名和年龄，比如：张无忌,15
         * 要求：将数据封装成Student对象并收集到List集合中
         * */
        ArrayList<String> list = new ArrayList<>();
        Collections.addAll(list,
                "张无忌,15", "周芷若,14", "赵敏,13",
                "张强,20", "张三丰,100", "张翠山,40",
                "张良,35", "王二麻子,37", "谢广坤,40");

        // 匿名内部类形式
        /*List<Student> studentList = list.stream()
                .map(new Function<String, Student>() {
                    @Override
                    public Student apply(String s) {
                        String name = s.split(",")[0];
                        int age = Integer.parseInt(s.split(",")[1]);
                        return new Student(name, age);
                    }
                })
                .collect(Collectors.toList());*/

        // Lambda表达式
        /*List<Student> studentList = list.stream()
                .map(s -> new Student(s.split(",")[0], Integer.parseInt(s.split(",")[1])))
                .collect(Collectors.toList());*/

        List<Student> studentList = list.stream()
                .map(Student::new)
                .collect(Collectors.toList());

        for (Student stu : studentList) {
            System.out.println(stu);
        }

    }
}
```



#### 3.4 其他调用方式

##### 3.4.1 使用类名引用成员方法

格式：`类名::成员方法`

示例：`string::substring`

针对使用《类名引用成员方法》有《独有的方法引用规则》

1、需要有函数式接口

2、被引用的方法必须已经存在

3、<span style="color:red;">被引用方法的形参，需要跟抽象方法的第二个形参到最后一个形参保持一致，返回值需要保持一致</span>

4、被引用方法的功能需要满足当前的需求

其中关于第三点形参的详解：

第一个参数：

​	表示被引用方法的调用者，决定了可以引用哪些类中的方法

​	在Stream流当中，第一个参数一般都表示流里面的每一个数据

​	假设流里面的数据是字符串，那么使用这种方式进行方法引用，只能引用String这个类中的方法

第二个参数到最后一个参数：

​	跟被引用方法的形参保持一致，如果没有第二个参数，说明被引用的方法需要是无参的成员方法

这种方法引用的**局限性**：

​	不能引用所有类中的成员方法

​	是跟抽象方法的第一个参数有关，这个参数是什么类型的，那么就只能引用这个类中的方法

****

示例代码：

```java
package com.company.demo5;

import java.util.ArrayList;
import java.util.Collections;
import java.util.function.Function;

public class MethodReferenceDemo5 {
    public static void main(String[] args) {
        /*
        * 集合里面有一些字符串，要求变成大写后进行输出
        * */

        ArrayList<String> list = new ArrayList<>();
        Collections.addAll(list, "aaa","bbb","ccc","ddd");

        /*list.stream().map(new Function<String, String>() {
            @Override
            public String apply(String s) {
                return s.toUpperCase();
            }
        }).forEach(s-> System.out.println(s));*/

        list.stream()
                .map(String::toUpperCase)
                .forEach(s -> System.out.println(s));
    }
}
```

代码解析：

![](Images/image-20260117182755842.png)

`        list.stream()
                .map(String::toUpperCase)
                .forEach(s -> System.out.println(s));`

这一段代码可以这样理解：

拿着流里面的每一个数据，去调用String类中的toUpperCase方法，方法的返回值就是转换之后的结果



##### 3.4.2 引用数组的构造方法

格式：`数据类型[]::new`

示例：`int[]::new`

目的就是为了创建一个xxx类型的数组

注意点：

​	数组的类型必须要跟流中数据的类型保持一致

​	下面的示例代码中，toArray方法返回的是Integer类型类型的数组，那么等号左边也必须是Integer，不能写int，目前没出来有自动装箱

示例代码：

```java
package com.company.demo6;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.function.IntFunction;

public class MethodReferenceDemo6 {
    public static void main(String[] args) {
        /*
         * 集合中存储一些整数，收集到数组中
         * */

        ArrayList<Integer> list = new ArrayList<>();
        Collections.addAll(list, 1, 2, 3, 4, 5, 6);

        /*Integer[] arr = list.stream()
                .toArray(new IntFunction<Integer[]>() {
                    @Override
                    public Integer[] apply(int value) {
                        return new Integer[value];
                    }
                });*/

        Integer[] brr = list.stream().toArray(Integer[]::new);
        // 验证
//        System.out.println(Arrays.toString(arr));
        System.out.println(Arrays.toString(brr));

    }
}
```



#### 3.5 总结

![](Images/image-20260117193410812.png)

![](Images/image-20260117193753963.png)

方法引用使用技巧：

1、现在有没有一个方法符合我当前的需求

2、如果有这样的方法，这个方法是否满足引用的规则

3、区分这个方法是静态还是非静态（成员？or构造？）
