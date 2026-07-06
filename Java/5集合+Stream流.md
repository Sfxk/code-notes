# 集合

## 1.集合

为什么要有集合？

​	数组的长度是不可变的。需要一个长度可变的容器

​	集合的长度会根据你添加元素**自动扩容**

集合和数组的对比：

- 长度
  - 数组：长度固定
  - 集合：长度可变
- 存储类型
  - 数组：可以存基本数据类型和引用数据类型
  - 集合：可以存引用数据类型
    - 存储基本数据类型时，需要变成对应的包装类

![](Images/image-20251116160358196.png)

集合和数组的优势比对：

- 长度可变

- 添加数据的时候不需要考虑索引，默认将数据添加到末尾

### 1.1 集合概述

- 什么是集合

  ​	提供一种存储空间可变的存储模型，存储的数据容量可以发生改变

- ArrayList集合的特点

  ​	长度可以变化，只能存储引用数据类型。

- 泛型的使用

  ​	用于约束集合中存储元素的数据类型

### 1.2 集合和数组的区别

- 相同点

  都是容器,可以存储多个数据

- 不同点

  - 数组的长度是不可变的,集合的长度是可变的

  - 数组可以存基本数据类型和引用数据类型

    集合只能存引用数据类型,如果要存基本数据类型,需要存对应的包装类

### 1.3 泛型扩展

泛型：是JDK5中引入的特性，可以在编译阶段约束操作的数据结构，并进行检查

- 泛型的格式：<数据类型>
- <类型>: 指定一种类型的格式.尖括号里面可以任意书写,一般只写一个字母.例如: <E> <T>
- <类型1,类型2…>: 指定多种类型的格式,多种类型之间用逗号隔开.例如: <E,T> <K,V>
  - 数据类型：泛型只能支持**引用数据类型**。
  - 如果想写基本数据类型，那就得转换成包装类

#### 如果没有泛型？

没有泛型的集合，也就是可以存储任意引用数据类型的数据

![](Images/image-20251216160015764.png)

这里就体现了多态的弊端，也是没有泛型的弊端。

1、不能访问子类的特有功能。此时是通过Object类来接收的变量

所以可以得出一个结论：

如果没有给集合指定类型，就会默认认为所有的数据类型都是Object类型，

此时虽然可以往集合添加任意的数据类型，

但是在获取数据的时候，无法使用他的特有行为

#### 泛型的好处

- 统一数据类型
- 把运行时期的问题提前到了编译期间，避免了强制类型转换可能出现的异常，因为在编译阶段类型就能确定下来

#### Java中的泛型是伪泛型

Java中的泛型是伪泛型：也就是说Java中的泛型其实是一个假的限定类型，这个泛型只在编译时期有效

##### 泛型的擦除

假设现在有了一个集合，集合的门口有个String的泛型，此时所有的字符串都可以存进去，但是数据添加到了集合中的时候，泛型仅仅是在门口检查数据是否符合数据类型，是字符串就能添加成功。当数据真正的添加到集合里面的时候，集合还是会把里面的数据当作是Object类型来处理。只不过当我们在往外获取的时候，集合底层会额外多做了一件事，把这些Object类型的数据再按照泛型中的数据类型进行强转。

代码中的体现就是《泛型的擦除》

Java文件中是有泛型的，但是当java文件编译成class字节码文件的时候，泛型就消失了

![](Images/image-20251217093404498.png)

##### 原因

JDK5以前是没有泛型的，如果直接修改源码会导致之前所有版本都不兼容。

在不改动源代码的前提下，就想到了在门口加一个泛型检查数据类型



#### 泛型的细节

- 泛型中不能写基本数据类型
  - 其实就是因为基本数据类型没办法转化成Object类型，参考伪泛型解释
    - 基本数据类型不是对象，不是类
- 指定泛型的具体类型后，传递数据时，可以传入该类类型或者其子类类型
- 如果不写泛型，类型默认是Object



#### 泛型可以在很多地方定义

- 类后面
  - 这个类称为：泛型类
- 方法上面
  - 这个方法称为：泛型方法
- 接口后面
  - 这个接口称为：泛型接口

##### 泛型类

使用场景：当一个类中，某个变量的数据类型不确定时，就可以定义带有泛型的类

格式：`修饰符 class 类名<类型>{}`

![](Images/image-20251217143441754.png)

在编写ArrayList的时候，并不确定要用什么数据类型，用E和泛型表示。

但是当真正用的时候，此时的String就会赋值给E，就能确定数据类型类

![](Images/image-20251217143620934.png)

泛型类的示例代码：

```java
package com.company.generic;

import java.util.Arrays;

/*
* 当我在编写一个类的时候，如果不确定类型
* 那么这个类就可以定义为泛型类
* */
public class MyArrayList<E> {

    Object[] obj = new Object[10];

    int size;

    /*
    * E：表示时不确定的类型。该类型在类名后面已经定义过了
    * e：形参的名字，变量名
    * */


    /*
    * 添加
    * */
    public boolean add(E e){
        obj[size] = e;
        size++;
        return true;
    }

    public E get(int index){
        return (E) obj[index];
    }

    @Override
    public String toString() {
        return Arrays.toString(obj);
    }
}
```



##### 泛型方法

方法中形参类型不确定时，有两个方案可以解决

方案一：使用类名后面定义的泛型

​	这种定义的泛型在当前类的所有方法都能用

​	可参考泛型类的示例代码

方案二：在方法申明上定义自己的泛型

​	这种定义的泛型只能在本方法用

格式：`修饰符<类型>返回值类型 方法名(类型 变量名){}`

![](Images/image-20251217145819631.png)



方案二示例代码：

```java
package com.company.generic;

import java.util.ArrayList;

public class ListUtil {

    public static<T> void addAll(ArrayList<T> list, T t1, T t2, T t3){
        list.add(t1);
        list.add(t2);
        list.add(t3);
    }

    // ... 后面的知识点。此处简单理解为可变参数
    // 这里添加几个都没问题，而不是一开始写的添加4个
    public static<T> void addAllPlus(ArrayList<T> list, T...t){
        for (T tt : t) {
            list.add(tt);
        }
    }
}

// 测试类
package com.company.generic;

import java.util.ArrayList;

public class Test {
    public static void main(String[] args) {
        ArrayList<String> arrayList = new ArrayList<>();
        ListUtil.addAll(arrayList, "aaa", "bbb", "ccc");
        System.out.println(arrayList);

        ArrayList<Integer> list = new ArrayList<>();
        ListUtil.addAllPlus(list, 1,2,3,4,5,6,7);
        System.out.println(list);
    }
}
```

###### 弊端：

​	利用泛型方法的话，那就可以接受任意的数据类型

​	解决方法：参考泛型的继承和通配符章节

##### 泛型接口

格式：`修饰符 interface 接口名<类型>{}`

泛型接口书写容易，难点在于是如何使用它，有两种使用方式

方式一：实现类给出具体类型

方式二：实现类延续泛型，创建对象时再确定

![](Images/image-20251217151532880.png)

示例代码：

```java
package com.company.generic;

import java.util.*;

/*
* 泛型接口使用的方式一：
* 实现类给出具体的类型
* 这里就指定了String类型，以后只能使用String类型
* */
public class ListImplTest implements List<String> {
    @Override
    public int size() {
        return 0;
    }

    @Override
    public boolean isEmpty() {
        return false;
    }

    @Override
    public boolean contains(Object o) {
        return false;
    }

    @Override
    public Iterator<String> iterator() {
        return null;
    }

    @Override
    public Object[] toArray() {
        return new Object[0];
    }

    @Override
    public <T> T[] toArray(T[] a) {
        return null;
    }

    @Override
    public boolean add(String s) {
        return false;
    }

    @Override
    public boolean remove(Object o) {
        return false;
    }

    @Override
    public boolean containsAll(Collection<?> c) {
        return false;
    }

    @Override
    public boolean addAll(Collection<? extends String> c) {
        return false;
    }

    @Override
    public boolean addAll(int index, Collection<? extends String> c) {
        return false;
    }

    @Override
    public boolean removeAll(Collection<?> c) {
        return false;
    }

    @Override
    public boolean retainAll(Collection<?> c) {
        return false;
    }

    @Override
    public void clear() {

    }

    @Override
    public String get(int index) {
        return "";
    }

    @Override
    public String set(int index, String element) {
        return "";
    }

    @Override
    public void add(int index, String element) {

    }

    @Override
    public String remove(int index) {
        return "";
    }

    @Override
    public int indexOf(Object o) {
        return 0;
    }

    @Override
    public int lastIndexOf(Object o) {
        return 0;
    }

    @Override
    public ListIterator<String> listIterator() {
        return null;
    }

    @Override
    public ListIterator<String> listIterator(int index) {
        return null;
    }

    @Override
    public List<String> subList(int fromIndex, int toIndex) {
        return Collections.emptyList();
    }
}

package com.company.generic;

import java.util.*;

/*
* 泛型接口使用的方式二：
* 实现类延续泛型
* 但是当创建实现类对象的时候，就必须指定了
* */
public class ListImplTest2<E> implements List<E> {
    @Override
    public int size() {
        return 0;
    }

    @Override
    public boolean isEmpty() {
        return false;
    }

    @Override
    public boolean contains(Object o) {
        return false;
    }

    @Override
    public Iterator<E> iterator() {
        return null;
    }

    @Override
    public Object[] toArray() {
        return new Object[0];
    }

    @Override
    public <T> T[] toArray(T[] a) {
        return null;
    }

    @Override
    public boolean add(E e) {
        return false;
    }

    @Override
    public boolean remove(Object o) {
        return false;
    }

    @Override
    public boolean containsAll(Collection<?> c) {
        return false;
    }

    @Override
    public boolean addAll(Collection<? extends E> c) {
        return false;
    }

    @Override
    public boolean addAll(int index, Collection<? extends E> c) {
        return false;
    }

    @Override
    public boolean removeAll(Collection<?> c) {
        return false;
    }

    @Override
    public boolean retainAll(Collection<?> c) {
        return false;
    }

    @Override
    public void clear() {

    }

    @Override
    public E get(int index) {
        return null;
    }

    @Override
    public E set(int index, E element) {
        return null;
    }

    @Override
    public void add(int index, E element) {

    }

    @Override
    public E remove(int index) {
        return null;
    }

    @Override
    public int indexOf(Object o) {
        return 0;
    }

    @Override
    public int lastIndexOf(Object o) {
        return 0;
    }

    @Override
    public ListIterator<E> listIterator() {
        return null;
    }

    @Override
    public ListIterator<E> listIterator(int index) {
        return null;
    }

    @Override
    public List<E> subList(int fromIndex, int toIndex) {
        return Collections.emptyList();
    }
}


// 测试类
package com.company.generic;

public class Test2 {
    public static void main(String[] args) {
        ListImplTest list1 = new ListImplTest();
        list1.add("abc");

      	// 这里创建方式二的类时就和创建泛型类一样，必须指定数据类型了
        ListImplTest2<String> list2 = new ListImplTest2<>();
        list2.add("ccc");
    }
}
```



#### 泛型的继承和通配符

###### 一：泛型的继承

**泛型不具备继承性，但是数据具备继承性**

泛型不具备继承性：

如下图可以看出，传递子类对象会报错

methond方法参数的泛型里写的是什么数据类型，那么就只能传递什么数据类型的数据

![](Images/image-20251217160609645.png)

但是数据具备继承性：

下图可以看出集合传递数据的时候，子类是没有报错的

![](Images/image-20251217160842827.png)



###### 二：泛型方法弊端的解决方案

使用泛型的通配符：`?`

?是通配符，也表示不确定的类型

通配符的特点可以进行类型的限定

​	? extends E：表示可以传递E或者E所有的子类类型

​	? super E：表示可以传递E或者E所有的父类类型

泛型的通配符，关键点在于**可以限定类型的范围**。

![](Images/image-20251217163615794.png)

#### 泛型的使用场景

1、如果我们在定义类、方法、接口的时候，如果类型不确定，就可以定义泛型类、泛型方法、泛型接口

2、如果类型不确定，但是能知道以后只能传递某个继承体系中的，就可以泛型的通配符

泛型的通配符，关键点在于**可以限定类型的范围**。



## 2.集合体系结构

许多的集合可以分为两类：

- Collection
  - 单列集合
    - 特点：在添加数据的时候，每次只能添加《一个元素》
  - 单列集合最顶层的是Collection

单列集合的体系结构，图解：

![](Images/image-20251213160440109.png)

其中

- List系列集合：添加元素是《有序、可重复、有索引》
  - 有序：指的是《存》和《取》的顺序是一样的
  - 可重复：表示集合中存储的元素是可以重复的
  - 有索引：表示可以通过索引去获取集合里面的每一个元素
- Set系列集合：添加的元素是《无序、不重复、无索引》
  - 无序：指的是存和取的顺序有可能是不一样的
  - 不重复：表示集合中不能存储重复的元素
    - 比如可以进行数据的去重
  - 无索引：表示不能通过索引去获取集合里面的每一个元素

****

- Map
  - 双列集合
    - 特点：在添加数据的时候，每次添加是《一对数据》，分别为键和值
      - 键值对：其中键：不可以重复；值：可以重复
      - 键跟值之间是一一对应关系
    - ![](Images/image-20251225145923373.png)
    - 键值对：又称为键值对对象，Java中也叫Entry对象
  - 双列集合最顶层的是Map

双列集合的体系结构，图解：

![](Images/image-20251226200328396.png)



**下面的知识需先掌握Lambda表达式，可先跳转6JDK8的新特性学习Lambda表达式章节**

# Collection（接口）

- **Collection是单列集合的祖宗借口，它的功能是全部单列集合都可以继承使用的**。

- JDK不提供此接口的任何直接实现，它提供更具体的子接口（如Set和List）实现

注意点：

Collection是一个接口，我们不能直接创建它的对象。只能创建它实现类的对象，比如ArrayList。

通过多态的方式创建

创建举例：`Collection<String> coll = new ArrayList<>();`



## 1.常用方法

- `public boolean add(E e)`
  - 把给定的对象添加到当前集合中
  - 细节1:如果往List系列集合中添加数据，返回值永远是true，因为List系列集合允许元素重复
  - 细节2:如果往Set系列集合中添加数据，因为Set系列集合不允许元素重复，所以有两种情况
    - 情况1:当前添加的元素不存在，方法返回true，表示添加成功
    - 情况2:当前添加的元素已存在，方法返回false，表示失败
- `public void clear()`
  - 清空集合中所有的元素
- `public boolean remove(E e)`
  - 把给定的对象在当前集合中删除
  - 细节1:因为Collection里面定义的是共性的方法，所以此时不能通过索引进行删除
  - 细节2:删除不存在的元素才会返回false，否则都是true
- `public boolean contains(Object obj)`
  - 判断当前集合中是否包含给定的对象
  - 细节：底层是依赖equals方法进行判断是否存在的。
    - 所以如果集合中存储的是自定义对象，也想通过contains方法来判断是否包含，那么在Javabean类中一定要重写equals方法
    - 如果没有重写，则存储自定义对象的时候，默认使用Object类中的equals方法进行判断，而Object类中的equals方法，依赖地址值进行判断
- `public boolean isEmpty()`
  - 判断当前集合是否为空
- `public int size()`
  - 返回集合中元素的个数/集合的长度

## 2.Collection系列集合的通用遍历方式

### 2.1 迭代器遍历



- 迭代器介绍
  - 迭代器不依赖索引
  - 迭代器在Java中的类是Iterator，迭代器是集合专用的遍历方式
    - Iterator<E> iterator():
    - 返回此集合中元素的迭代器，通过集合对象的iterator()方法得到

#### 2.1.1 迭代器常用方法及前言图解

Collection集合获取迭代器

- 方法：Iterator<E> iterator()
  - 返回迭代器对象，默认指向**当前集合的0索引(指向第一个元素)**

Iterator中的常用方法

- boolean hasNext()
  - 判断当前位置是否有元素，有元素返回true，没有元素返回false
- E next()
  - 获取当前位置的元素，并将迭代器对象移向下一个位置
- void remove(),了解
  - 删除迭代器对象当前指向的元素


前言图解：

先通过集合调用iterator()方法获取迭代器对象，然后再通过迭代器调用next()方法就能获取到集合中的元素。

下图中是通过迭代器获取集合中的第一个元素

![](Images/image-20251215143805053.png)

如果要获取其他元素，则可以这样改进：

使用it.hasNext()作为循环的结束条件

![](Images/image-20251215144246602.png)

示例代码：

```java
package com.company.test;

import java.util.ArrayList;
import java.util.Collection;
import java.util.Iterator;

public class CollDemo2 {
    public static void main(String[] args) {
        // 1、创建集合并添加元素
        Collection<String> coll = new ArrayList<>();
        coll.add("aaa");
        coll.add("bbb");
        coll.add("ccc");
        coll.add("ddd");

        // 2、获取迭代器对象
        // 这里迭代器好比一个箭头，默认指向集合的0索引处
        Iterator<String> it = coll.iterator();

        // 3、通过迭代器去遍历
        // 利用循环不断的去获取集合中的每一个元素
        while (it.hasNext()) {
            // .next()方法做两件事：获取元素并移动指针
            String s = it.next();
            System.out.println(s);
        }
    }
}
```



#### 2.1.2 使用迭代器的注意点

- 当迭代器已经指向了最后没有元素的位置时，再调用.next()方法会报错：《NoSuchElementException》没有这个元素异常
- 迭代器遍历完毕，指针不会复位
  - 如果想重新遍历集合，只能重新创建一个新的迭代器
- 循环中只能用一次next方法
  - 如果用两次或多次，那就会出现第二个next方法或者第n个next报《NoSuchElementException》错误
  - 所以后续使用的时候，.hasNext()方法和.next()方法一般会配套使用，并一一对应
- 迭代器遍历时，不能用《集合的方法》进行增加或者删除
  - 会报错：《ConcurrentModificationException》并发修改异常
  - 如果实在要删除，可以使用迭代器提供的remove方法来删除
  - 添加则暂时没有办法

遍历时删除元素的示例代码：

```java
public class IteratorDemo2 {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<>();
        list.add("a");
        list.add("b");
        list.add("b");
        list.add("c");
        list.add("d");

        Iterator<String> it = list.iterator();
        while(it.hasNext()){
            String s = it.next();
            if("b".equals(s)){
                //指向谁,那么此时就删除谁.
                it.remove();
            }
        }
        System.out.println(list);
    }
}
```

#### 2.1.3 迭代器源码分析

当底层调用list.iterator()的时候，也就是new了一个内部类

具体解释：

底层实际上就是创建了一个内部类的对象，这个内部类就表示是ArrayList的迭代器，

所以当我们调用多次这个方法的时候，那么相当于就是创建了多个迭代器的对象

![](Images/image-20251216112554080.png)

这里有三个变量，前两个分别是光标，默认指向0索引、上一次操作的索引

![](Images/image-20251216113057572.png)

hasNext()这个方法底层中是反着来写的，也需要反着理解

size是集合的长度。

光标指向0索引的时候，cursor也就是0，0肯定不等于3，所以是true，也就表明0索引上有元素

光标指向1索引的时候，cursor为1，1也不等于3，返回为true，也表明1索引上有元素

知道光标指向3索引的时候，cursor为3，返回false，表明3索引没有元素

![](Images/image-20251216113756789.png)

ArrayList.this.elementData实际上就是获取了集合底层的数组，并赋值给elementData

下面再用的时候直接用elementData就可以了，不需要到外部类去找了，可以提高效率

![](Images/image-20251216114252438.png)

最后两行代码就是常说的获取数据并移动指针

cursor = i + 1，i记录的是当前指针的索引位置，+1其实就是下一个索引的位置

然后elementData[n]就是获取当前索引上对应的值

![](Images/image-20251216114629211.png)

int expectedModCount = modCount;

checkForComodification()

这两行代码则是和并发修改异常相关

1、modCount是表示集合变化的次数，在集合的add或者remove方法中，都有modCount自增

在创建迭代器对象的时候，就会把这个modCount次数一起告诉迭代器，并用变量expectedModCount记录。

也就是当我们调用了集合的增删方法，这个变量就会自增一次

2、checkForComodification()这个方法是在迭代器的next()方法里面第一行的，这里会判断《最开始创建迭代器时记录的modCount》和《此时调用迭代器next()方法时候的modCount》，如果两者不一样，那就证明在迭代器遍历的时候调用过集合的add或者remove方法，那就抛出并发修改异常。

![](Images/image-20251216115650762.png)

完整分析图：配合视频

![](Images/迭代器源码分析.png)



### 2.2 增强for遍历

- 增强for的底层就是迭代器，为了简化迭代器的代码书写的
- 是JDK5之后出现的，其内部原来就是一个Iterator迭代器
- **所有的单列集合和数组**才能用增强for进行遍历

格式：

​	`for(元素的数据类型 变量名：数组或者集合){`

​	`// 已经将当前遍历到的元素封装到变量中了，直接使用变量即可`

​	`}`

idea中快速生成增强for循环的方式：`集合.for`

#### 2.2.1 增强for的细节

修改增强for中的变量，不会改变集合中原本的数据

示例代码及结果：

```java
package com.company.test;

import java.util.ArrayList;
import java.util.Collection;

public class CollDemo3 {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        coll.add("aaa");
        coll.add("bbb");
        coll.add("ccc");
        coll.add("ddd");

        for (String s : coll){
            s = "qqq";
            System.out.println(s);
        }
        System.out.println(coll);
    }
}

// 结果：
qqq
qqq
qqq
qqq
[aaa, bbb, ccc, ddd]
```





### 2.3 Lambda表达式遍历

得益于JDK8开始的新技术Lambda表达式，提供了一种更简单、更直接的遍历集合的方式

- `default void forEach(Consumer<? super T> action):`
  - 结合Lambda遍历集合

#### forEach()方法底层

​	当前只需要关注红框的两行代码即可。

​	能够看到就是普通的for循环，这里的i就是依次表示集合中的每一个索引

​	elementData[i]:就是通过索引i就能够获取到集合中的每一个元素

​	获取到的每一个元素就交给accept()方法，也就是我们重写的accept方法

![](Images/image-20251224164824416.png)

​	而ArrayList实现类重写的forEach()方法里参数Consumer再进去能够看到，其是一个函数式接口

​	![](Images/image-20251224164027797.png)

示例代码

```java
package com.company.test;

import java.util.ArrayList;
import java.util.Collection;
import java.util.function.Consumer;

public class CollDemo4 {
    public static void main(String[] args) {
        Collection<String> coll = new ArrayList<>();
        coll.add("aaa");
        coll.add("bbb");
        coll.add("ccc");
        coll.add("ddd");

        // 先通过匿名内部类来书写
        /*coll.forEach(new Consumer<String>() {
            @Override
            // 这里的参数s
            // 就依次表示集合中的每一个数据
            public void accept(String s) {
                // 如果要对数组中的数据进行操作，那么对s进行操作就可以了
                System.out.println(s);
            }
        });*/

        // 使用lambda表达式遍历（这里是省略版）
        coll.forEach( s->System.out.println(s));
    }
}
```



## 3.Collection总结

![](Images/image-20251224165553060.png)



# List系列集合

## 1.List（接口）

List是Collection集合的一种

List继承于Collection集合

### 1.1 List集合的概述和特点

- List集合的概述
  - 有序集合,这里的有序指的是存取顺序
  - 用户可以精确控制列表中每个元素的插入位置,用户可以通过整数索引访问元素,并搜索列表中的元素
  - 与Set集合不同,列表通常允许重复的元素
- List集合的特点
  - 存取有序
  - 可以重复
  - 有索引

### 1.2 List集合的特有方法

Collection的方法List都继承了

因为List集合有索引，所以多了很多索引操作的方法

- boolean add(E element) --非独有，列在此作比较
  - 在集合的末尾添加元素
- void add(int index, E element)
  - 在此集合中的指定位置插入指定的元素
- E remove(int index)
  - 删除指定索引处的元素，返回被删除的元素
- void remove(E element) --非独有，列在此作比较
  - 直接删除指定元素
- E set(int index, E element)
  - 修改指定索引处的元素，返回被修改的元素
- E get(int index)
  - 返回指定索引处的元素



List集合中删除的一个细节

**在调用方法的时候，如果方法出现了重载现象**

**会优先调用 实参和形餐类型一致的那个方法**

删除示例代码：

```java
package com.company.listdemo;

import java.util.ArrayList;
import java.util.List;

public class ListDemo1 {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();

        list.add(1);
        list.add(2);
        list.add(3);

        /*
        * 方法重载的细节：
        * 在调用方法的时候，如果方法出现了重载现象。
        * 那就会优先调用 实参和形餐类型一致的那个方法
        * */

        // 此时如果直接写1，Java中的1默认是基本数据类型int
        // 如果是删除元素1，还需要Java底层自动装箱
        // 下面这个方法删除的索引1上的元素
        list.remove(1);

        // 如果想要删除元素1，则需要手动装箱
        Integer i = Integer.valueOf(1);
        // 此时删除的就是集合中的元素1了
        list.remove(i);

        System.out.println(list);

    }
}
```

### 1.3 List集合的遍历方式

从父类Collection集合中继承的遍历方式

- 迭代器遍历
- 增强for遍历
- Lambda表达式遍历

其独有的遍历方式

- 普通for循环
- 列表迭代器遍历
  - 由于List是有索引的，所以其《独有的列表迭代器》中可以反向遍历
    - 涉及的方法有两个，了解即可
      - boolean hasPrevious(); void previous()
  
  - 该方式中有一个添加元素的方法：`void add(E e)`
    - 这个是迭代器提供的添加元素方法
  

示例代码：

```java
package com.company.listdemo;

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.ListIterator;

public class ListDemo2 {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();

        list.add("aaa");
        list.add("bbb");
        list.add("ccc");
        list.add("ddd");
        // List集合的特有遍历方式

        // 普通for
        // 就是利用size和get以及循环结合
        /*for (int i = 0; i < list.size(); i++) {
            System.out.println(list.get(i));
        }*/

        // 列表迭代器遍历
        ListIterator<String> it = list.listIterator();
        while (it.hasNext()) {
            String s = it.next();
            System.out.println(s);
            if ("ccc".equals(s)){
                it.add("ABCD");
            }
            if ("ddd".equals(s)){
                it.remove();
            }
        }
      
      	// lambda表达式遍历
        list.forEach(s -> System.out.println(s));
      
        System.out.println(list);
    }
}
```

### 1.4 List五种遍历方式对比

![](Images/image-20251215171628514.png)

## 2.ArrayList（实现类）

### 2.1 构造方法

- 空参：ArrayList arrayList = new ArrayList();
  - 创建一个初始容量为10的集合对象
  - JDK7以前：如果要限定集合存储的类型，则需要用到泛型
    - ArrayList<String> arrayList = new ArrayList<String>();
  - JDK7及以后：后面泛型的String可以不写，但是<>要留着
    - ArrayList<String> arrayList = new ArrayList<>();
  - 当直接创建一个ArrayList对象且没往里存入任何数据的时候，直接打印会直接输出“[]”
    - ArrayList是java已经写好的一个类，这个类在底层做了一些处理，打印对象的时候不是其地址值，而是集合中存储的数据内容。然后在展示的时候会拿[]把所有的数据进行包裹
- 有参：ArrayList arrayList = new ArrayList(int initialCapacity);
  - 用指定的初始容量创建



### 2.2 常用的成员方法

其成员方法可以概括为：增删改查

以后学习容器类的知识点时，只要抓住《增删改查》就可以了

![](Images/image-20251116174751246.png)

e是element（元素）的缩写

- 添加
  - public boolean add(E e)
    - 说明：将指定的元素追加到此集合的末尾
  - public void add(int index,E e)
    - 说明：将指定的元素追加到指定的索引位置上插入
- 删除
  - public boolean remove(E e)
    - 说明：删除指定元素，返回值表示是否删除成功
  - public E remove(int index)
    - 说明：删除指定索引处的元素，返回被删除的元素
- 修改
  - public E set(int index, E e) 
    - 说明：修改指定索引处的元素，返回被修改的元素(返回旧值)
- 查询
  - public E get(int index)
    - 说明：返回指定索引处的元素
  - public int size()
    - 说明：返回集合中元素的总个数

遍历集合

通过arrayList.size().fori循环，然后通过arrayList.get(i)获取每个元素

通过对集合Collection和LIst的学习，可以知道不止这一种遍历。

### 2.3 ArrayList集合底层原理

1、利用空参创建的集合，Java会在底层创建一个默认长度为0的数组

该数组的名字是：elementData。

在底层还有一个成员变量叫做size，用来记录元素的个数。

2、当添加第一个元素时，底层会创建一个新的长度为10的数组

右边的数组只有当添加第一个元素时才会出现

此时的size有两重含义：1.元素的个数（也能表示集合的长度），2.下次元素存入的位置

![](Images/image-20251215205052262.png)

3、当长度10的数组存满的时候。此时有两种情况：

情况一：一个一个添加元素的时候。

会扩容1.5倍，也就是长度为15的新数组

扩容完后，然后会把所有的元素拷贝到新数组当中

如果第一次扩容长度15的数组也存满了，后面会再扩容1.5倍

![](Images/image-20251215205354342.png)

情况二：一次添加多个元素，1.5倍放不下的时候，则新创建的数组长度以实际为准

当开始长度10的数组存满了，然后一次添加100个数据的时候，此时扩容1.5倍也是不够的

那么此时就会以添加数据+原来数据的长度作为新数组长度

![](Images/image-20251215205847876.png)

这两种情况，就是**Arraylist集合完整的扩容机制**。

****

分析过程：视频配合图解

**添加一个元素时的扩容：**

![](Images/第一次添加数据.png)

**添加多个元素时的扩容：**

![](Images/第11次添加数据.png)



## 3.LinkedList（实现类）

### 3.1 LinkedList概述

底层数据结构是双向链表

弊端：

- 查询慢

特点：

- 增删快
- 操作的是首尾元素，速度也是极快的
- LinkedList本身多了很多直接操作首尾元素的特有API

### 3.2 LinkedList特有方法（了解）

- public void addFirst(E e)
  - 在该列表开头插入指定的元素
- public void addLast(E e)
  - 将制定的元素追加到此列表的末尾
- public E getFirst()
  - 返回此列表中的第一个元素
- public E getLast()
  - 返回此列表中的最后一个元素
- public E removeFirst()
  - 从此列表中删除并返回第一个元素
- public E removeLast()
  - 从此列表中删除并返回最后一个元素

### 3.3 LinkedList底层原理

LinkedList底层中，当new了LinkedList之后，Java就会在堆内存开辟一个新空间

然后会有一个变量：size，两个Node对象：first，last

![](Images/image-20251216105131033.png)

在添加第一个元素的时候，调用add()方法

![](Images/image-20251216105452896.png)

add()方法中又直接调用了linkLast(e)方法

然后在这里会new一个Node，并赋值前结点地址值、存储的数据e，下一结点地址值

![](Images/image-20251216105505469.png)

![](Images/image-20251216104601965.png)

在内存中就是这样

![](Images/image-20251216105634897.png)

****

核心步骤如下：

1. 刚开始创建的时候，底层创建了两个变量：一个记录头结点first，一个记录尾结点last，默认为null
2. 添加第一个元素时，底层创建一个结点对象，first和last都记录这个结点的地址值
3. 添加第二个元素时，底层创建一个结点对象，第一个结点会记录第二个结点的地址值，last会记录新结点的地址值

具体分析搭配视频

![](Images/LinkedList源码分析.png)



# Set系列集合

## 1.Set（接口）

Set系列集合的特点

- 无序
  - 存取顺序不一致
- 不可重复
  - 可以去除重复
  - 场景：利用该特性进行数据的去重
- 无索引
  - 表示Set系列集合是没有带索引的方法，所以不能使用普通for循环遍历，也不能通过索引来获取元素

Set集合的实现类

- HashSet：**无序**、不重复、无索引
  - LinkedHashSet：**有序**、不重复、无索引
- TreeSet：**可排序**、不重复、无索引

Set接口是继承于Collection接口的

Set接口中的方法上基本上与Collection的API一致，可以直接使用Coll中常见的方法

需要注意的点：添加方法`boolean add(e)`，在List集合中这个布尔返回值是没有意义的，但是现在Set集合中**元素是不允许重复的**，这个时候布尔返回值就有意义了，需要处理。



Set系列集合的小总结

![](Images/image-20251219174037180.png)



## 2.HashSet（实现类）

HashSet本身没有额外的新方法

HashSet集合底层采取**哈希表**存储数据

这里重点学习HashSet底层原理，参考《数据结构-哈希表》

### 2.1 HashSet底层原理

参考《数据结构-哈希表》

### 2.2 HashSet集合概述和特点【应用】

- 底层数据结构是哈希表
- 存取无序
- 不可以存储重复元素
- 没有索引,不能使用普通for循环遍历

### 2.3 HashSet集合的基本应用【应用】

存储字符串并遍历

```java
public class HashSetDemo {
    public static void main(String[] args) {
        //创建集合对象
        HashSet<String> set = new HashSet<String>();

        //添加元素
        set.add("hello");
        set.add("world");
        set.add("java");
        //不包含重复元素的集合
        set.add("world");

        //遍历
        for(String s : set) {
            System.out.println(s);
        }
    }
}
```

### 2.4 HashSet的三个问题

问题1:HashSet为什么存和取的顺序不一样？

HashSet在遍历的时候，是从数组的0索引开始一条链表一条链表这样子取遍历的

![](Images/image-20251220155136735.png)

当0索引是null的时候就跳过，1索引上有一条链表，那么就会遍历这个链表，遍历完成之后则接着遍历其余索引

拿1索引的黄色来举例，这个数组第一个存入的元素不一定是黄色，也可能是4索引上的深蓝色，所以存和取的顺序是有可能不一样的。



问题2:HashSet为什么没有索引？

如果有索引，那黄色这条链表里数据的索引又是多少？没法表示

![](Images/image-20251220155453761.png)



问题3:HashSet是利用什么机制保证数据去重的？

利用两个方法：HashCode方法、equals方法

hashCode方法可以得到哈希值，而哈希值可以确定当前元素是添加在数组的哪个位置

再去调用equals方法去比较对象内部的属性值是不是相同

当存储的是自定义对象(Student,Animal)等时，必须要重写HashCode方法和equals方法



## 3.LinkedHashSet（实现类）

LinkedHashSet是HashSet的子类，本身也没有什么额外的新方法

和父类HashSet集合一样直接使用Collection的API即可

### 3.1 LinkedHashSet底层原理

- **有序**、不重复、无索引
  - 有序：指的是保证存储和取出的元素顺序一致
    - 原理：底层数据结构依然是哈希表，只是每个元素又额外的多了一个双链表的机制记录存储的顺序
  - 其中不重复和无索引和HashSet是一样的



有序原理：

添加元素的时候，依然是先拿到哈希值，并根据公式`(数组长度 - 1) & 哈希值`计算出应存入的索引

图中从左到右分别是元素1、元素2、元素3、元素4

![](Images/image-20251220162628594.png)

比如，元素1添加到数组中后，底层中还多了一个链表，而且是双向链表

链表的头节点就是刚刚添加的元素1

![](Images/image-20251220163015476.png)

元素2添加进去之后，此时：

元素1的内部会记录元素2的地址值，元素2也会记录元素1的地址值

这样就会形成一条双向链表

![](Images/image-20251220163123923.png)

元素3此时添加的索引为也为3，先用equals方法比较是否和元素2一样，不一样则JDK8及以后会挂在元素2下面，此时：

![](Images/image-20251220163314848.png)

元素2会记录元素3的地址值，元素3也会记录元素2的地址值

这样，双向链表中元素1、元素2、元素3连在了一起

![](Images/image-20251220163537567.png)

元素4添加之后，仍会重复之前的操作，与元素3形成双向链表

头节点就是元素1，尾节点就是元素4

![](Images/image-20251220163649561.png)

遍历的时候就与HashSet集合不一样了

HashSet是从数组0索引开始，一条链表一条链表的遍历下去

而LinkedHashSet则是遍历底层中的双向链表

这样在获取数据的时候，就与存储数据时的顺序一模一样了



### 总结

仅仅需要数据去重，默认使用HashSet

因为LinkedHashSet底层多做了一些事情，查找效率没有HashSet高

除非是数据去重且存取有序，才用LinkedHashSet

![](Images/image-20251220164602524.png)

## 4.TreeSet（实现类）

### 4.1 TreeSet的特点

- 不重复、无索引、**可排序**
  - 可排序：按照元素的默认规则（由小到大）排序
- TreeSet集合底层是基于**红黑树的数据结构**实现排序的，增删改查性能都较好



### 4.2 TreeSet集合默认的排序规则（数值、字符）

- 对于数值类型：Integer、Double 默认按照从小到大的顺序进行排序
- 对于字符、字符串类型：按照字符在ASCII码表中的数字**升序**进行排序。



举例：现在排序a、c、d、e、b字符

![](Images/image-20251220171927901.png)

最终结果就是：

![](Images/image-20251220172056062.png)

再举例，当字符串内容不止一个字符的时候又是如何排序？

![](Images/image-20251220172231696.png)

字符串内容比较多的时候，此时和字符串长度无关

从首字母开始挨个比较的

排序的结果如下：

![](Images/image-20251220172839314.png)

比如aaa和ab，这里首先比较的是首字母，发现都是a

那么继续比较第二个字符，一个是a一个是b，a<b，此时就能确定aaa和ab的大小关系了，后面就不会再进行比较了。有一个字符能确定大小关系后，后面的就不会再看了

再比如ab和aba，前两个字符都是一样的。但是ab没有第三个字符，而aba有第三个字符，那么就能认为有第三个字符的aba更大。

****

那对于自定义对象，又该如何排序？

按照之前的写法，还没遍历集合，在添加集合的时候就已经报错了

![](Images/image-20251220180238083.png)

原因是：此时创建的Student对象并没有添加一个**默认的比较规则**。

那TreeSet也不知道怎么比较，所以在添加元素的时候就已经报错了

### 4.3 TreeSet的两种排序方式比较（重要）（自定义对象）

当方式一和方式二都存在时，以方式二为准

![](Images/image-20251220191808150.png)

#### 4.3.1 自然排序（默认排序）

默认排序/自然排序：Javabena类实现Comparable接口指定比较规则

Javabean类实现Comparable接口，重写里面的抽象方法，再指定比较规则

- 案例需求

  - 存储学生对象并遍历，创建TreeSet集合使用无参构造方法
  - 要求：按照年龄从小到大排序，年龄相同时，按照姓名的字母顺序排序

- 实现步骤

  1. 使用空参构造创建TreeSet集合
     + 用TreeSet集合存储自定义对象，无参构造方法使用的是自然排序对元素进行排序的
  2. 自定义的Student类实现Comparable接口
     + 自然排序，就是让元素所属的类实现Comparable接口，重写compareTo(T o)方法
  3. 重写接口中的compareTo方法
     + 重写方法时，一定要注意排序规则必须按照要求的主要条件和次要条件来写

示例代码：

```java
package com.company.demo2;

import java.util.Objects;

public class Student implements Comparable<Student> {

    private String name;

    private int age;


    @Override
    public String toString() {
        return "Student{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }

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

    /*
    this：表示当前要添加的元素
    o：表示已经在红黑树存在的元素
    返回值：是一个int类型
        负数：认为要添加的元素是小的，存左边
        正数：认为要添加的元素是大的，存右边
        0：认为要添加的元素已经存在，需舍弃
    */
    @Override
    public int compareTo(Student o) {
        System.out.println("==================");
        System.out.println("this:"+this);
        System.out.println("o:"+o);
        // 指定排序的规则
        // 这里代码是只看年龄
        return this.getAge() - o.getAge();
    }
}

// 结果
==================
this:Student{name='wangwu', age=25}
o:Student{name='wangwu', age=25}
==================
this:Student{name='zhangsan', age=23}
o:Student{name='wangwu', age=25}
==================
this:Student{name='lisi', age=24}
o:Student{name='wangwu', age=25}
==================
this:Student{name='lisi', age=24}
o:Student{name='zhangsan', age=23}
[Student{name='zhangsan', age=23}, Student{name='lisi', age=24}, Student{name='wangwu', age=25}]
```

这里是implements Comparable<Student> ，Comparable是个泛型接口，实现泛型接口的时候要么延续其泛型，要么实现类中指定其类型。

这里因为明确要比较的是Student对象，那么直接指定Student类型就可以了

还需理解`return this.getAge() - o.getAge();`这段代码

this：表示当前要添加的元素

o：表示已经在红黑树存在的元素

返回值：是一个int类型

​	负数：认为要添加的元素是小的，存左边

​	正数：认为要添加的元素是大的，存右边

​	0：认为要添加的元素已经存在，需舍弃

****

示例代码图解：

首先添加s3，那么此时s3为根节点，需变为黑色

![](Images/image-20251220184319353.png)

然后再添加s2，此时程序是通过图右边的排序规则来判断s2是在s3的左边还是右边

![](Images/image-20251220184521663.png)

此时s2就是添加的元素，那么就是this。

o就是红黑树中已经存在的元素，那么就是s3。

根据我们重写的规则，此时结果是负数，那么程序就会认为s2应该在s3的左边

![](Images/image-20251220184652009.png)

s2添加完毕之后，现在开始添加s1

那么显而易见，现在this就是s1。

但是o又是谁呢？

树：**树的比较一定是从根节点开始比较的**。

那么此时o就是s3。

判断的结果就是存在s3的左边。

![](Images/image-20251220185007730.png)

但是此时，s1发现s3的左边已经有s2了。

那么s1还会继续调用compareTo方法，再和s2比较

这里可以知道：**在添加一个元素的时候，该元素会反复不断的去调用compareTo方法，直到确定了自己的位置**。

最后s1就在s2左边。但是此时两个红色节点相连，不符合红黑规则。

![](Images/image-20251220185423420.png)

通过《添加节点规则》进行相应调整完毕后，此时s1就添加成功了

![](Images/image-20251220190121099.png)

****



#### 4.3.2 比较器排序

当自然排序无法满足需求的时候，此时就需要使用比较器排序方式了。

- 案例需求

  - 存储老师对象并遍历，创建TreeSet集合使用带参构造方法
  - 要求：按照年龄从小到大排序，年龄相同时，按照姓名的字母顺序排序

- 实现步骤

  - 用TreeSet集合存储自定义对象，带参构造方法使用的是比较器排序对元素进行排序的
  - 比较器排序，就是让集合构造方法接收Comparator的实现类对象，重写compare(T o1,T o2)方法
  - **重写方法时，一定要注意排序规则必须按照要求的主要条件和次要条件来写**。

示例代码：

```java
package com.company.demo3;

import java.util.Comparator;
import java.util.TreeSet;

public class TreeSetDemo {
    public static void main(String[] args) {

        /*
        * 存入四个字符串：c、ab、df、qwer
        * 要求：按照长度排序，如果一样长则按照首字母排序
        * */

        // 使用空参构造的时候，是使用默认/自然排序
        // 如果不符合我们需求，那就需要使用有参构造（比较器排序）
        // 此时需要创建比较器的对象
        TreeSet<String> ts = new TreeSet<>(new Comparator<String>() {
            @Override
            public int compare(String o1, String o2) {
                /*
                * o1：就是添加的元素
                * 02：红黑树里已经存在的元素
                * 返回值规则：和默认/自然排序规则一样
                * */
                int len = o1.length() - o2.length();
                // 如果长度为0，相等的话，那就使用默认排序
                /*if (len == 0){
                    len = o1.compareTo(o2);
                }*/
                // 也可以使用三元运算符
                len = len == 0 ? o1.compareTo(o2) : len;
                return len;
            }
        });

        ts.add("c");
        ts.add("ab");
        ts.add("df");
        ts.add("qwer");

        System.out.println(ts);
    }
}
```



综合小联系，示例代码

```java
package com.company.test1;

public class Student implements Comparable<Student> {

    private String name;

    private int age;

    private double chineseResult;

    private double mathResult;

    private double englishResult;

    @Override
    public String toString() {
        return "Student{" +
                "name='" + name + '\'' +
                ", age=" + age +
                ", chineseResult=" + chineseResult +
                ", mathResult=" + mathResult +
                ", englishResult=" + englishResult +
                '}';
    }

    public Student() {
    }

    public Student(String name, int age, double chineseResult, double mathResult, double englishResult) {
        this.name = name;
        this.age = age;
        this.chineseResult = chineseResult;
        this.mathResult = mathResult;
        this.englishResult = englishResult;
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

    public double getChineseResult() {
        return chineseResult;
    }

    public void setChineseResult(double chineseResult) {
        this.chineseResult = chineseResult;
    }

    public double getMathResult() {
        return mathResult;
    }

    public void setMathResult(double mathResult) {
        this.mathResult = mathResult;
    }

    public double getEnglishResult() {
        return englishResult;
    }

    public void setEnglishResult(double englishResult) {
        this.englishResult = englishResult;
    }

    @Override
    public int compareTo(Student o) {
        // 先按总分排序
        double sum1 = this.getChineseResult() + this.getMathResult() + this.getEnglishResult();
        double sum2 = o.getChineseResult() + o.getMathResult() + o.getEnglishResult();
        if (sum1 != sum2) {
            return (int) (sum1 - sum2);
        }
        // 总分一样，按语文成绩排
        if (this.getChineseResult() != o.getChineseResult()) {
            return (int) (this.getChineseResult() - o.getChineseResult());
        }
        // 语文一样，按数学排
        if (this.getMathResult() != o.getMathResult()) {
            return (int) (this.getMathResult() - o.getMathResult());
        }
        // 数学一样，按英语排（总分一样，语数也一样，那其他英语可以不用比较了，可省略）
        if (this.getEnglishResult() != o.getEnglishResult()) {
            return (int) (this.getEnglishResult() - o.getEnglishResult());
        }
        // 英语一样，按年龄排
        if (this.getAge()!= o.getAge()){
            return this.getAge()-o.getAge();
        }
        // 年龄一样，按姓名首字母排
        int i = this.getName().compareTo(o.getName());
        // 都一样，则认为是同一个学生，不存
        return i;
    }
}

package com.company.test1;

import java.util.Comparator;
import java.util.TreeSet;

public class Test {
    public static void main(String[] args) {
        Student s1 = new Student("zhangsan", 23, 80, 85, 90); //255
        Student s2 = new Student("lisi", 24, 85, 70, 60); //215
        Student s3 = new Student("wangwu", 25, 90, 30, 49); //169
        Student s4 = new Student("zhaoliu", 26, 77, 60, 66); //203
        Student s5 = new Student("tom", 27, 80, 85, 90); //255
        Student s6 = new Student("jerry", 23, 80, 85, 90); //255

        TreeSet<Student> ts = new TreeSet<>();

        System.out.println(ts.add(s4));
        System.out.println(ts.add(s3));
        System.out.println(ts.add(s1));
        System.out.println(ts.add(s2));
        System.out.println(ts.add(s5));
        System.out.println(ts.add(s6));

        for (Student t : ts) {
            System.out.println(t);
        }
    }
}
```



#### 4.3.3 两种比较方式总结

+ 两种比较方式小结
  + 自然排序: 自定义类实现Comparable接口,重写compareTo方法,根据返回值进行排序
  + 比较器排序: 创建TreeSet对象的时候传递Comparator的实现类对象,重写compare方法,根据返回值进行排序
  + 在使用的时候,默认使用自然排序,当自然排序不满足现在的需求时,必须使用比较器排序
+ 两种方式中关于返回值的规则
  + 如果返回值为负数，表示当前存入的元素是较小值，存左边
  + 如果返回值为0，表示当前存入的元素跟集合中元素重复了，不存
  + 如果返回值为正数，表示当前存入的元素是较大值，存右边



### 总结

![](Images/image-20251220204817890.png)



# List系列集合和Set系列集合选择



![](Images/image-20251220205021400.png)



# Map（接口）

## 1.常见方法

Map集合概述：`interface Map<K,V>  K：键的类型；V：值的类型`。

Map是双列集合的顶层接口，它的功能是全部双列集合都可以继承使用的

- V put(K key, V vale)
  - 添加(/覆盖)元素
    - 在添加数据的时候，如果键不存在，那么直接把键值对对象添加到map集合当中，此时方法的返回值是null
    - 在添加数据的时候，如果键已经存在，那么会把原有的键值对对象覆盖，会把被覆盖的值进行返回
- V remove(Object key)
  - 根据键删除键值对元素
  - 返回值是对应的值
- void clear()
  - 移除所有的键值对元素
- boolean containsKey(Object key)
  - 判断集合是否包含指定的键
- boolean containsValue(Object value)
  - 判断集合是否包含指定的值
- boolean isEmpty()
  - 判断集合是否为空
- int size()
  - 集合的长度，也就是集合中键值对的个数



## 2.常见获取方法

- V get(Object, key)
  - 根据键获取值
- Set<K> keySet()
  - 获取所有键的集合
- Collection<V> values()
  - 获取所有值的集合
- Set<Map.Entry<K,V>> entrySet()
  - 获取所有键值对对象的集合

示例代码：

```java
package com.company.demo;

import java.util.Collection;
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class MapDemo2 {
    public static void main(String[] args) {
        Map<String, String> map = new HashMap<>();

        map.put("a", "1");
        map.put("b", "2");
        map.put("f", "3");
        map.put("d", "1");
        map.put("e", "5");

        // 1、根据键获取值
        System.out.println(map.get("a"));
        System.out.println(map.get("e"));
        System.out.println("===========================");
        // 2、获取所有键的集合
        Set<String> keySet = map.keySet();
        for (String s : keySet) {
            System.out.println(s);
        }
        System.out.println("===========================");
        // 3、获取所有值的集合
        Collection<String> values = map.values();
        for (String value : values) {
            System.out.println(value);
        }
        System.out.println("===========================");
        // 4、获取所有键值对对象的集合
        Set<Map.Entry<String, String>> entries = map.entrySet();
        for (Map.Entry<String, String> entry : entries) {
            System.out.println(entry);
        }
        System.out.println("===========================");
    }
}
```



## 3.Map集合的三种遍历方式

### 3.1 键找值

通过键去找值

1、先获取所有的键，把这些键放到一个单列集合中。通过`Set<K> keySet()`方法获取

​	可以这样理解keySet()方法：把map集合里面的key放到一个set集合当中

2、遍历得到的装着键的set单列集合，得到每一个键

3、利用map集合中的键获取对应的值。通过`V get(Object, key)`方法获取

示例代码：

```java
package com.company.demo;

import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;
import java.util.Set;
import java.util.function.Consumer;

public class MapDemo3 {
    public static void main(String[] args) {
        Map<String, String> map = new HashMap<>();

        map.put("a", "1");
        map.put("b", "2");
        map.put("f", "3");
        map.put("d", "1");
        map.put("e", "5");

        // 1、增强for
        Set<String> keys = map.keySet();
        /*for (String key : keys) {
            System.out.println(key);
        }*/
        // 2、迭代器
        /*Iterator<String> it = keys.iterator();
        while (it.hasNext()) {
            System.out.println(it.next());
        }*/
        // 3、lambda
        keys.forEach(s-> System.out.println(s));
    }
}
```



### 3.2 键值对

1、依次获取map集合里的每一个键值对对象，把他们放到一个Set集合中。通过`Set<Map.Entry<K,V>> entrySet()`获取

​	这个方法：Set集合的泛型是<Entry<String, String>>这个整体

​	![](Images/image-20251226172558996.png)

​	Entry是键值对对象，所以entry里面也有两个泛型：<键,值>

2、遍历得到的装着键值对对象的set单列集合，得到每一个键值对对象

3、然后再通过`getKey()`和`getValue()`方法分别获取里面的键和值

示例代码：

```java
package com.company.demo;

import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;
import java.util.Set;
import java.util.function.Consumer;

public class MapDemo4 {
    public static void main(String[] args) {
        Map<String, String> map = new HashMap<>();

        map.put("a", "1");
        map.put("b", "2");
        map.put("f", "3");
        map.put("d", "1");
        map.put("e", "5");

        Set<Map.Entry<String, String>> entries = map.entrySet();
        // 1、增强for
//        for (Map.Entry<String, String> entry : entries) {
//            System.out.println("key:"+entry.getKey());
//            System.out.println("value:"+entry.getValue());
//        }
        // 2、迭代器
        /*Iterator<Map.Entry<String, String>> it = entries.iterator();
        while (it.hasNext()) {
            Map.Entry<String, String> entry = it.next();
            String key = entry.getKey();
            String value = entry.getValue();
            System.out.println(key+"="+value);
        }*/
        // 3、lambda
        entries.forEach(entry->{
                String key = entry.getKey();
                String value = entry.getValue();
                System.out.println(key+"="+value);
            }
        );
    }
}
```



### 3.3 Lambda表达式

- `default void forEach(BiConsumer<? super K, ? super V> action)`
  - 结合lambda遍历Map集合
  - forEach方法底层也并不难理解
  - 可以看到先通过entrySet()方法得到键值对集合
  - 然后再通过增强for循环遍历键值对集合，通过getKey和getValue得到每一个键值
  - 最后再把键值传给accept方法（就是我们重写的accept方法～知识点虚方法表）
  - ![](Images/image-20251226175045580.png)
  - 再进到BiConsumer里可知其是一个接口，还是一个函数式接口
  - ![](Images/image-20251226175141163.png)





# HashMap(实现类)

## 1.HashMap集合概述

- HashMap底层和HashSet底层都是哈希表结构
- HashMap的特点都是由键决定的
  - 无序、不重复、无索引均指的是键，而非值
- 依赖hashCode方法和equals方法保证键的唯一
- 如果键要存储的是自定义对象，需要重写hashCode和equals方法
  - 如果值存储自定义对象，不需要重写hashCode和equals方法

## 2.底层概述

当我们创建了一个HashMap集合之后，底层还是会创建一个长度为16，默认加载因子为0.75的数组

通过put方法就可以往集合中添加数据了。

put方法底层会先创建一个Entry对象，其记录的就是要添加的键和值

然后利用<font color="red">键</font>**计算出键的哈希值**。

再根据公式:`(数组长度-1)&哈希值`得出索引值，即该数据应存入的位置

若对应索引值上为null，则直接添加

![](Images/image-20251227093741354.png)

若不为null，步骤也和hashSet一样

先调用equals方法，但是这里<font color="tomato">只比较键的属性值</font>，不比较值的属性值。

此时会有两种情况

![](Images/image-20251227095652392.png)

第一种：如果键的属性值是一样的，那么就会**覆盖**原有的entry对象，这就是put方法隐含的覆盖功能

![](Images/image-20251227095807549.png)

第二种：如果键的属性值不一样

JDK8以前，新元素（新的entry对象）会添加到数组中，原先的会挂在下面形成一条链表

![image-20251227095842824](Images/image-20251227095842824.png)

JDK8及以后，新元素会直接挂在老元素下面形成一条链表

![](Images/image-20251227095954131.png)

如果此时链表长度超过8，而且数组长度>=64，那么就会自动转成红黑树

![](Images/image-20251227100132460.png)



## 3.HashMap集合统计案例

旧的统计思想：定一个变量，然后在合适的时间让其自增

新的统计思想：利用map集合进行统计

- HashMap
  - 如果题目中没有要求对结果进行排序，默认使用HashMap
- TreeMap
  - 如果题目中要求对结果进行排序，则使用TreeMap
- 思想：
  - 键：表示要统计的内容
  - 值：表示次数

```java
package com.company.test2;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;
import java.util.Random;

public class HashMapTest {
    public static void main(String[] args) {
        /*
         * 班里80名学生，提供了四个景点 A、B、C、D
         * 每个学生只能选一个景点
         * 统计最终哪个景点想去的人数最多
         * */

        // String 用于存储景点
        // int 存储字数

        // 1、先定义一个数组存储景点，后续添加也只需要动数组即可
        String[] arr = {"A", "B", "C", "D"};
        // 2、定义一个集合存储随机投票
        ArrayList<String> list = new ArrayList<>();
        Random random = new Random();
        for (int i = 0; i < 80; i++) {
            // 随机得到一个索引
            int index = random.nextInt(arr.length);
            // 把索引对应的值添加到集合中
            String value = arr[index];
            list.add(value);
        }
        // 3、得到同学的投票后，再添加到HashMap集合中
        HashMap<String, Integer> hm = new HashMap<>();
        for (String key : list) {
            // 添加的时候需要对键的属性值作判断
            // 如果存在，那么记录的值就加一
            if (hm.containsKey(key)) {
                // 存在的时候，需要先拿到当前值的属性值
                int value = hm.get(key);
                // 然后其自增一次，就表明投票+1
                value++;
                // 最后再使用put方法覆盖原有的entry对象即可
                hm.put(key, value);
            } else {
                // 否则就直接添加
                hm.put(key, 1);
            }
        }
        System.out.println(hm);
        // 4、得到了80位同学投票数据，现在才能开始统计
        // 统计的时候需要考虑特殊情况
        // 特殊情况一：某个景点没有被投票过
        // 特殊情况二：多个景点投票数相同

        //  5、首先拿到投票最大值
        int max = 0;
        for (Map.Entry<String, Integer> entry : hm.entrySet()) {
            int value = entry.getValue();
            if (value > max){
                max = value;
            }
        }
        System.out.println(max);
        // 6、拿到最大值后，再把最大值对应的key打印出来
        // 防止出现特殊情况二
        for (Map.Entry<String, Integer> entry : hm.entrySet()) {
            int value = entry.getValue();
            if (max == value){
                System.out.println(entry.getKey());
            }
        }

    }
}
```



## 4.HashMap源码分析

### 4.1 idea源码图标解释

- ![](Images/image-20251229094054088.png)蓝色c是class单词的首字母，表示蓝色c后面的HashMap类名

- ![](Images/image-20251229094249512.png)粉红色m是method单词的首字母，表示粉红色m后面的都是方法
  - 跟类名相同的就是构造方法
  - 其他就是普通的成员方法
    - 结构：`方法名(形参):返回值`
  - ![](Images/image-20251229094907458.png)普通成员后面还有灰色的向上箭头
    - 这些表示是重写方法，重写的是父类或者是接口中的方法
    - clear()：就是重写的父类AbstractMap这个里面的方法
  - ![](Images/image-20251229095919490.png)
    - 灰色的方法表示此compute方法是继承于Map这个父类。灰色向右箭头
    - 黑色的方法表示此compute方法重写了父类Map的compute方法，灰色向上箭头
  - ![](Images/image-20251229101910043.png)黄色的f是field单词的首字母，都是HashMap的属性，可能是成员变量，也可能是常量
  - ![](Images/image-20251229103645350.png)像Node这种就是HashMap的内部类



### 4.2 HashMap的元素-Node

HashMap里的元素都是Node，而Node也实现了Map接口中的Entry接口

entry也被称之为键值对对象

其有四个成员变量：

hash就是通过键计算出来的哈希值

key就是键

value就是值

![](Images/image-20251229111220575.png)

next就是记录的相同索引下，链表的下一个元素的地址值

![image-20251229135259130](Images/image-20251229135259130.png)

如果是红黑树的话，内部类的名字就叫做TreeNode

TreeNode继承于LinkedHashMap.Entry<K, V>，其又继承于HashMap.Node<K, V>

parent：记录父节点的地址值

left：左子节点的地址值

right：右子节点的地址值

prev：

red：true红色，false黑色

![](Images/image-20251229144331685.png)

### 4.3 HashMap的成员变量

table是一个数组名，也就是底层中那个默认长度16，加载因子为0.75的数组

![](Images/image-20251229150359342.png)

`DEFAULT_INITIAL_CAPACITY`就是默认的数组长度，1左移4位[左移（针对补码）一次就是*2的1次方]

![](Images/image-20251229150541662.png)

`DEFAULT_LOAD_FACTOR`就是默认加载因子，其值为0.75，决定了HashMap扩容的时机，每当数组的元素超过（数组长度*0.75）的时候，就会进行扩容，每次扩容为原先的两倍

![](Images/image-20251229150911046.png)

hashMap的数组最长长度就是1*2的30次方

![](Images/image-20251229151214880.png)

### 4.4 HashMap的构造方法

HashMap的空参构造只作了一件事情，就是默认加载因子赋值给成员变量loadFactor

由源码可知，此时底层的数组并没有创建，之前的table也是没有长度，只是定义数组的名字

![](Images/image-20251229151352114.png)

数组创建的时机：在调用put()添加方法的时候

hash(key)：一个方法，拿键去计算哈希值

onlyIfAbsent:false：这个参数是表示当前的数据是否保留。false表示重复的数据不保留，会覆盖。true则相反，默认是false

​	举例：第一次添加的是键aaa，值111 。第二次添加的是键aaa，值222

​	第二次添加的就会把第一次的覆盖

put方法隐含的作用：覆盖，也就是第四个参数(onlyIfAbsent)决定的。

![image-20251229151644642](Images/image-20251229151644642.png)

​	覆盖作用补充讲解：通过4.5的源码分析可知，发生覆盖的时候，并不是拿着整个entry对象去覆盖原有的entry对象，而是把新的entry对象的value赋值给旧的entry对象的value。地址值和键没有发生改变。

​	看图的657行

![](Images/image-20251229175218524.png)

调用了putVal()方法，putVal()方法这里是源码的难点。

正式解读看4.5章节。这里提一嘴底层数组到底是什么时候创建的：

在putVal()方法中的resize()方法中：直到705行，才是真正的创建数组，并在706行将创建的数组的地址值赋值给table

![](Images/image-20251229163830070.png)

### 4.5 源码解读

```java
1.看源码之前需要了解的一些内容

Node<K,V>[] table   哈希表结构中数组的名字

DEFAULT_INITIAL_CAPACITY：   数组默认长度16

DEFAULT_LOAD_FACTOR：        默认加载因子0.75



HashMap里面每一个对象包含以下内容：
1.1 链表中的键值对对象
    包含：  
			int hash;         //键的哈希值
            final K key;      //键
            V value;          //值
            Node<K,V> next;   //下一个节点的地址值
			
			
1.2 红黑树中的键值对对象
	包含：
			int hash;         		//键的哈希值
            final K key;      		//键
            V value;         	 	//值
            TreeNode<K,V> parent;  	//父节点的地址值
			TreeNode<K,V> left;		//左子节点的地址值
			TreeNode<K,V> right;	//右子节点的地址值
			boolean red;			//节点的颜色
					


2.添加元素
HashMap<String,Integer> hm = new HashMap<>();
hm.put("aaa" , 111);
hm.put("bbb" , 222);
hm.put("ccc" , 333);
hm.put("ddd" , 444);
hm.put("eee" , 555);

添加元素的时候至少考虑三种情况：
2.1数组位置为null
2.2数组位置不为null，键不重复，挂在下面形成链表或者红黑树
2.3数组位置不为null，键重复，元素覆盖



//参数一：键
//参数二：值

//返回值：被覆盖元素的值，如果没有覆盖，返回null
public V put(K key, V value) {
    return putVal(hash(key), key, value, false, true);
}


//利用键计算出对应的哈希值，再把哈希值进行一些额外的处理
//简单理解：返回值就是返回键的哈希值
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}

//参数一：键的哈希值
//参数二：键
//参数三：值
//参数四：如果键重复了是否保留
//		   true，表示老元素的值保留，不会覆盖
//		   false，表示老元素的值不保留，会进行覆盖
final V putVal(int hash, K key, V value, boolean onlyIfAbsent,boolean evict) {
	    //定义一个局部变量，用来记录哈希表中数组的地址值。
  		// tab其实就是记录的table数组的地址值，但table是在堆中，当前是在putVal方法中，后续需要一直使用，每次都去堆找到数组的地址值效率会比较低。
        Node<K,V>[] tab;
		
		//临时的第三方变量，用来记录键值对对象的地址值
        Node<K,V> p;
        
		//表示当前数组的长度
		int n;
		
		//表示索引
        int i;
		
		//把哈希表中数组的地址值，赋值给局部变量tab
		tab = table;

        if (tab == null || (n = tab.length) == 0){
			//1.如果当前是第一次添加数据，底层会创建一个默认长度为16，加载因子为0.75的数组
			//2.如果不是第一次添加数据，会看数组中的元素是否达到了扩容的条件
			//如果没有达到扩容条件，底层不会做任何操作
			//如果达到了扩容条件，底层会把数组扩容为原先的两倍，并把数据全部转移到新的哈希表中
			tab = resize();
			//表示把当前数组的长度赋值给n
            n = tab.length;
        }

		//拿着数组的长度跟键的哈希值进行计算，计算出当前键值对对象，在数组中应存入的位置
		i = (n - 1) & hash;//index
		//获取数组中对应元素的数据
		p = tab[i];
		
		
        if (p == null){
			//底层会创建一个键值对对象，直接放到数组当中
            tab[i] = newNode(hash, key, value, null);
        }else {
            Node<K,V> e;
            K k;
			
			//等号的左边：数组中键值对的哈希值
			//等号的右边：当前要添加键值对的哈希值
			//如果键不一样，此时返回false
			//如果键一样，返回true
			boolean b1 = p.hash == hash;
			
            if (b1 && ((k = p.key) == key || (key != null && key.equals(k)))){
                e = p;
            } else if (p instanceof TreeNode){
				//判断数组中获取出来的键值对是不是红黑树中的节点
				//如果是，则调用方法putTreeVal，把当前的节点按照红黑树的规则添加到树当中。
                e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value);
            } else {
				//如果从数组中获取出来的键值对不是红黑树中的节点
				//表示此时下面挂的是链表
                for (int binCount = 0; ; ++binCount) {
                    if ((e = p.next) == null) {
						//此时就会创建一个新的节点，挂在下面形成链表
                        p.next = newNode(hash, key, value, null);
						//判断当前链表长度是否超过8，如果超过8，就会调用方法treeifyBin
						//treeifyBin方法的底层还会继续判断
						//判断数组的长度是否大于等于64
						//如果同时满足这两个条件，就会把这个链表转成红黑树
                        if (binCount >= TREEIFY_THRESHOLD - 1)
                            treeifyBin(tab, hash);
                        break;
                    }
					//e：			  0x0044  ddd  444
					//要添加的元素： 0x0055   ddd   555
					//如果哈希值一样，就会调用equals方法比较内部的属性值是否相同
          // &&符合右边为了保守起见还是会再比较一次内部的属性值，为的就是防止哈希碰撞的情况出现
                    if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k)))){
						 break;
					}

                    p = e;
                }
            }
			
			//如果e为null，表示当前不需要覆盖任何元素
			//如果e不为null，表示当前的键是一样的，值会被覆盖
			//e:0x0044  ddd  555
			//要添加的元素： 0x0055   ddd   555
            if (e != null) {
                V oldValue = e.value;
                if (!onlyIfAbsent || oldValue == null){
					
					//等号的右边：当前要添加的值
					//等号的左边：0x0044的值
					e.value = value;
				}
                afterNodeAccess(e);
                return oldValue;
            }
        }
		
        //threshold：记录的就是数组的长度 * 0.75，表示哈希表的扩容时机  16 * 0.75 = 12
        if (++size > threshold){
			 resize();
		}
        
		//表示当前没有覆盖任何元素，返回null
        return null;
    }
```





# LinkedHashMap(实现类)

## 1.LinkedHashMap集合概述

- LinkedHashMap继承于HashMap

- 其特点是：**有序**、不重复、无索引。但同样是由**键**决定，而非值
  - 这里的有序指的是保证存储的和取出的元素顺序一致
- 原理：底层数据结构依然是哈希表，只是每个键值对对象又额外的多了一个双链表的机制记录的顺序



## 2.底层概述

当我们创建一个LinkedHashMap的时候

底层也是会创建一个长度16，加载因子为0.75的数组

通过put方法就可以往集合中添加数据了。

put方法底层会先创建一个Entry对象，其记录的就是要添加的键和值

然后利用<font color="red">键</font>**计算出键的哈希值**。

再根据公式:`(数组长度-1)&哈希值`得出索引值，即该数据应存入的位置

若对应索引值上为null，则直接添加

若对应索引值上不为null，则调用equals方法比较键是否相同

![](Images/image-20251227115441375.png)

底层会多一个链表，而且是双向链表，头节点就是添加的第一个元素

添加第二个元素的时候，第一个元素内会记录第二个元素的地址值，而第二个元素也会记录第一个元素的地址值，这样就能形成双向链表



当添加到当前索引已经存在元素的时候

会通过equals方法去比较键的属性值

如果相同，则会覆盖

如果不相同，在JDK8以后就会挂在老元素下面

然后第二个和第三个元素之间还会互相记录一次地址值

![](Images/image-20251227122543587.png)



# TreeMap(实现类)

## 1.TreeMap集合概述

- TreeMap跟TreeSet底层原理一样，都是红黑树结构
- 由键决定特性：不重复、无索引、可排序
  - 可排序：对键进行排序
  - <font color="red">默认按照键的从小到大怕序，也可以自己规定键的排序规则</font>。
  - 依赖自然排序或者比较器排序,对键进行排序
  - 如果键存储的是自定义对象,需要实现Comparable接口或者在创建TreeMap对象时候给出比较器排序规则



代码书写两种排序规则

- 实现Comparable接口，指定比较规则
- 创建集合时传递Comparator比较器对象，指定比较规则
  - 第一种和第二种都写了则以第二种为准



## 2.TreeMap集合统计案例

```java
package com.company.test3;

import java.util.ArrayList;
import java.util.Map;
import java.util.StringJoiner;
import java.util.TreeMap;
import java.util.function.BiConsumer;

public class TreeMapTest3 {
    public static void main(String[] args) {
        /*
         * 字符串 "aababcabcdabcde"
         * 请统计字符串中每一个字符出现的次数，并按照以下格式输出
         * 输出结果：
         *   a（5）b（4）c（3）d（2）e（1）
         * */

        TreeMap<Character, Integer> tm = new TreeMap<>();
        String s = "aababcabcdabcde";
        for (int i = 0; i < s.length(); i++) {
            char key = s.charAt(i);
            // 存在则拿到当前记录值的属性值，再加一
            // 不存在则直接添加
            if (tm.containsKey(key)) {
                // 存在
                // 先拿到当前记录值的属性值
                int value = tm.get(key);
                // 次数+1
                value++;
                // 然后使用put方法覆盖之前的键值对对象
                tm.put(key, value);
            } else {
                // 不存在
                tm.put(key, 1);
            }
        }

        /*for (Map.Entry<Character, Integer> entry : tm.entrySet()) {
            Character key = entry.getKey();
            int value = entry.getValue();
            // a（5）b（4）c（3）d（2）e（1）
            System.out.print(key+"("+value+")");
        }*/

        // a（5）b（4）c（3）d（2）e（1）
        StringBuilder sb = new StringBuilder();
        tm.forEach((key, value) -> sb.append(key).append(" ( ").append(value).append(" ) "));
        System.out.println(sb);

        /*StringJoiner sj = new StringJoiner("", "", "");
        tm.forEach((key, value) -> sj.add(key+"").add(" ( ").add(value+"").add(" ) "));
        System.out.println(sj);*/
    }
}
```



TreeMap总结

![](Images/image-20251227170321890.png)



## 3.TreeMap集合源码解析

### 3.1 TreeMap的元素-Entry

key：键

value：值

left：左子节点的地址值

right：右子节点的地址值

parent：父节点的地址值

boolean color = BLACK：表示创建一个entry对象的时候，里面节点颜色的初始化值是黑色的，作用就是提高代码的阅读性。

那添加节点的时候不是默认为红色吗？原因是在添加的时候会把节点颜色变成红色，刚创建的时候默认为黑色。

![](Images/image-20251230103821975.png)



### 3.2 TreeMap的成员变量

comparator：表示比较的规则

![](Images/image-20251230104837459.png)

root：会记录红黑树根节点的地址值

![](Images/image-20251230105004302.png)

size：表示集合的长度，也表示红黑树当中节点的个数

![](Images/image-20251230105042116.png)



### 3.3 TreeMap的构造方法

空参构造：把null赋值给了comparator。也就是利用空参构造来创建对象的时候，comparator记录的就是null，表示没有比较器对象

![](Images/image-20251230105210925.png)

带参构造：用带参构造的时候传递过来的值就是我们自己重写的比较器对象

![](Images/image-20251230105341140.png)



### 3.4 源码解读

```java
1.TreeMap中每一个节点的内部属性
K key;					//键
V value;				//值
Entry<K,V> left;		//左子节点
Entry<K,V> right;		//右子节点
Entry<K,V> parent;		//父节点
boolean color;			//节点的颜色




2.TreeMap类中中要知道的一些成员变量
public class TreeMap<K,V>{
   
    //比较器对象
    private final Comparator<? super K> comparator;

	//根节点
    private transient Entry<K,V> root;

	//集合的长度
  // 也表示节点的个数
    private transient int size = 0;

   

3.空参构造
	//空参构造就是没有传递比较器对象
	 public TreeMap() {
        comparator = null;
    }
	
	
	
4.带参构造
	//带参构造就是传递了比较器对象。
	public TreeMap(Comparator<? super K> comparator) {
        this.comparator = comparator;
    }
	
	
5.添加元素
	public V put(K key, V value) {
        return put(key, value, true);
    }

参数一：键
参数二：值
参数三：当键重复的时候，是否需要覆盖值
		true：覆盖
		false：不覆盖
		这里true和false和HashMap是反过来的，HashMap在putVal()方法中，对onlyIfAbsent取反了。
	private V put(K key, V value, boolean replaceOld) {
		//获取根节点的地址值，赋值给局部变量t
        Entry<K,V> t = root;
		//判断根节点是否为null
		//如果为null，表示当前是第一次添加，会把当前要添加的元素，当做根节点
		//如果不为null，表示当前不是第一次添加，跳过这个判断继续执行下面的代码
        if (t == null) {
			//方法的底层，会创建一个Entry对象，把他当做根节点
            addEntryToEmptyMap(key, value);
			//表示此时没有覆盖任何的元素
            return null;
        }
		//表示两个元素的键比较之后的结果
        int cmp;
		//表示当前要添加节点的父节点（需理解此变量，重点）
        Entry<K,V> parent;
		
		//表示当前的比较规则
		//如果我们是采取默认的自然排序，那么此时comparator记录的是null，cpr记录的也是null
		//如果我们是采取比较器排序方式，那么此时comparator记录的是就是比较器
        Comparator<? super K> cpr = comparator;
		//表示判断当前是否有比较器对象
		//如果传递了比较器对象，就执行if里面的代码，此时以比较器的规则为准
		//如果没有传递比较器对象，就执行else里面的代码，此时以自然排序的规则为准
        if (cpr != null) {
            do {
                parent = t;
                cmp = cpr.compare(key, t.key);
                if (cmp < 0)
                    t = t.left;
                else if (cmp > 0)
                    t = t.right;
                else {
                    V oldValue = t.value;
                    if (replaceOld || oldValue == null) {
                        t.value = value;
                    }
                    return oldValue;
                }
            } while (t != null);
        } else {
			//把键进行强转，强转成Comparable类型的
			//要求：键必须要实现Comparable接口，如果没有实现这个接口
			//此时在强转的时候，就会报错。
          // 这里就是之前创建自定义对象的时候，如果没有给自定义对象手动创建比较规则，而是通过空参构造，那么在强转的时候就会报错。这一行代码就是报错的原因
            Comparable<? super K> k = (Comparable<? super K>) key;
            do {
				//把根节点当做当前节点的父节点
                parent = t;
				//调用compareTo方法，比较根节点和当前要添加节点的大小关系
                cmp = k.compareTo(t.key);
				
                if (cmp < 0)
					//如果比较的结果为负数
					//那么继续到根节点的左边去找
                    t = t.left;
                else if (cmp > 0)
					//如果比较的结果为正数
					//那么继续到根节点的右边去找
                    t = t.right;
                else {
					//如果比较的结果为0，会覆盖
          // 这里覆盖的规则和HashMap一致
                    V oldValue = t.value;
                    if (replaceOld || oldValue == null) {
                        t.value = value;
                    }
                    return oldValue;
                }
            } while (t != null);
        }
		//就会把当前节点按照指定的规则进行添加
        addEntry(key, value, parent, cmp < 0);
        return null;
    }	
	
	
	
	 private void addEntry(K key, V value, Entry<K, V> parent, boolean addToLeft) {
        Entry<K,V> e = new Entry<>(key, value, parent);
        if (addToLeft)
            parent.left = e;
        else
            parent.right = e;
		//添加完毕之后，需要按照红黑树的规则进行调整
        fixAfterInsertion(e);
        size++;
        modCount++;
    }
	
	
	
	private void fixAfterInsertion(Entry<K,V> x) {
		//因为红黑树的节点默认就是红色的
    // 这里就能对上之前讲红黑规则的规则其中之一了：添加的节点默认为红色。
    // 也就是说在这里才会把添加的节点变成红色，之前其实都是黑色
        x.color = RED;

		//按照红黑规则进行调整
		
		//parentOf:获取x的父节点
		//parentOf(parentOf(x)):获取x的爷爷节点
		//leftOf:获取左子节点
        while (x != null && x != root && x.parent.color == RED) {
			
			
			//判断当前节点的父节点是爷爷节点的左子节点还是右子节点
			//目的：为了获取当前节点的叔叔节点
            if (parentOf(x) == leftOf(parentOf(parentOf(x)))) {
				//表示当前节点的父节点是爷爷节点的左子节点
				//那么下面就可以用rightOf获取到当前节点的叔叔节点
                Entry<K,V> y = rightOf(parentOf(parentOf(x)));
                if (colorOf(y) == RED) {
					//叔叔节点为红色的处理方案
					
					//把父节点设置为黑色
                    setColor(parentOf(x), BLACK);
					//把叔叔节点设置为黑色
                    setColor(y, BLACK);
					//把爷爷节点设置为红色
                    setColor(parentOf(parentOf(x)), RED);
					
					//把爷爷节点设置为当前节点
                    x = parentOf(parentOf(x));
                } else {
					
					//叔叔节点为黑色的处理方案
					
					
					//表示判断当前节点是否为父节点的右子节点
                    if (x == rightOf(parentOf(x))) {
						
						//表示当前节点是父节点的右子节点
                        x = parentOf(x);
						//左旋
                        rotateLeft(x);
                    }
                    setColor(parentOf(x), BLACK);
                    setColor(parentOf(parentOf(x)), RED);
                    rotateRight(parentOf(parentOf(x)));
                }
            } else {
				//表示当前节点的父节点是爷爷节点的右子节点
				//那么下面就可以用leftOf获取到当前节点的叔叔节点
                Entry<K,V> y = leftOf(parentOf(parentOf(x)));
                if (colorOf(y) == RED) {
                    setColor(parentOf(x), BLACK);
                    setColor(y, BLACK);
                    setColor(parentOf(parentOf(x)), RED);
                    x = parentOf(parentOf(x));
                } else {
                    if (x == leftOf(parentOf(x))) {
                        x = parentOf(x);
                        rotateRight(x);
                    }
                    setColor(parentOf(x), BLACK);
                    setColor(parentOf(parentOf(x)), RED);
                    rotateLeft(parentOf(parentOf(x)));
                }
            }
        }
		
		//把根节点设置为黑色
        root.color = BLACK;
    }
	
	
	
	
	
	
	
6.课堂思考问题：
6.1TreeMap添加元素的时候，键是否需要重写hashCode和equals方法？
此时是不需要重写的。


6.2HashMap是哈希表结构的，JDK8开始由数组，链表，红黑树组成的。
既然有红黑树，HashMap的键是否需要实现Compareable接口或者传递比较器对象呢？
不需要的。
因为在HashMap的底层，默认是利用哈希值的大小关系来创建红黑树的




6.3TreeMap和HashMap谁的效率更高？
如果是最坏情况，添加了8个元素，这8个元素形成了链表，此时TreeMap的效率要更高
但是这种情况出现的几率非常的少。
一般而言，还是HashMap的效率要更高。



6.4你觉得在Map集合中，java会提供一个如果键重复了，不会覆盖的put方法呢？
此时putIfAbsent本身不重要。
传递一个思想：
	代码中的逻辑都有两面性，如果我们只知道了其中的A面，而且代码中还发现了有变量可以控制两面性的发生。
	那么该逻辑一定会有B面。
	
	习惯：
		boolean类型的变量控制，一般只有AB两面，因为boolean只有两个值
		int类型的变量控制，一般至少有三面，因为int可以取多个值。
		



6.5三种双列集合，以后如何选择？
	HashMap LinkedHashMap TreeMap
	
	默认：HashMap（效率最高）
	如果要保证存取有序：LinkedHashMap
	如果要进行排序：TreeMap
```





# 可变参数

## 1.可变参数概要

JDK5之后，推出了可变参数

可变参数中的**可变**指的是：方法形参的个数是可以发生变化的

在**JDK1.5**之后，如果我们定义一个方法需要接受多个参数，并且多个参数类型一致，我们可以对其简化。

**格式：**

```java
修饰符 返回值类型 方法名(参数类型... 形参名){  }

//举例
public static int getSum(int...args){ }
```

**底层：**

​	其实就是一个数组。

​	可变参数底层就是一个数组，只不过不需要我们自己创建了，Java会帮我们创建

**好处：**

​	在传递数据的时候，省的我们自己创建数组并添加元素了，JDK底层帮我们自动创建数组并添加元素了

**注意点**：

​	1、在方法的形参中最多只能写一个可变参数

​	2、在方法中，如果除了可变参数以外，还有其他的形参，那么可变参数要写在最后

![](Images/image-20251230185704344.png)



## 2.总结

![](Images/image-20251230190039012.png)



# Collections类--集合的工具类

## 1.Collections介绍

Collections工具类用于<font color='red'>单列集合</font> ==》Collection接口及其实现类子类

1、`java.util.Collections`：是集合工具类

2、作用：Collections不是集合，而是集合的工具类

3、`java.utils.Collections`是集合工具类，用来对集合进行操作。

## 2.Collections常用方法

常用方法如下：

- `public static <T> boolean addAll(Collection<T> c, T...elements)`
  - 批量添加元素

- `public static void shuffle(List<?> list) `:
  - 打乱集合顺序
- `public static <T> void sort(List<T> list)`:
  - 将集合中元素按照默认规则排序
- `public static <T> void sort(List<T> list，Comparator<? super T> )`:
  - 将集合中元素按照指定规则排序。
- `public static <T> int binarySearch(List<T> list, T key)`
  - 以二分查找法查找元素
- `public static <T> void copy(List<T> dest, List<T> src)`
  - 拷贝集合中的元素
  - dest
    - 目标列表
  - src
    - 源列表
  - 此方法还有个要求：目标列表的长度必须>=源列表的长度
- `public static <T> int fill(List<T> list, T obj)`
  - 使用指定的元素填充集合
- `public static <T> void max/min(Collection<T> coll)`
  - 根据默认的自然排序获取最大/小值
- `public static <T> void swap(List<?> list, int i, int j)`
  - 交换集合中指定位置的元素



# 斗地主项目

## 1.牌的两种排序方式

### 1.1 利用序号进行排序

比如图中的牌，想要直接对牌进行排序非常困难，牌不仅有数字，还有符号

![](Images/image-20260106160505112.png)

![](Images/image-20260106160620185.png)

思路：**利用编程圈里的<font color="red">对应思想</font>**

先把牌按照指定的规则先手动的进行排序，然后再跟12345678910这些数字一一对应

使用Map集合将这个对应关系存起来

作为键时遵循一个规则：**谁主导则谁作为键**

还需要一个单列集合来存储序号



对应思想

- 如果原始数据的规律非常复杂，我们可以先手动排序让每一个数据跟唯一的序号产生对应关系
- 序号就是数字，规律非常简单，后续的所有操作，我们以序号为准
- 当真正需要操作原始数据时候，再通过序号找到原始数据即可



### 1.2 给每一张牌计算价值

我们可以人为的为每一张牌规定价值

![](Images/image-20260106185653516.png)

只需要满足斗地主牌的大小关系即可

![](Images/image-20260107110935149.png)

手动定义牌的价值后，那么牌就有序了

![](Images/image-20260107141401908.png)

代码中是通过HashMap集合实现，键存牌，值存牌的价值

```java
    // 4.2 创建一个map集合，存储牌与其价值
    static HashMap<String, Integer> hm = new HashMap<>(); 
		static{
				// 4.1 人为的赋予牌价值
        // 3～10 其本身数字就是其价值
        // J：11， Q：12， K：13， A：14， 2：15， joker：50， Joker：100
        hm.put("J", 11);
        hm.put("Q", 12);
        hm.put("K", 13);
        hm.put("A", 14);
        hm.put("2", 15);
        hm.put("joker", 50);
        hm.put("Joker", 100);
    }
```



## 2.登录界面

![](Images/image-20260108094854345.png)

![](Images/image-20260108094953812.png)

## 3.游戏界面

![](Images/image-20260108094716355.png)

思路

1、牌盒需要一个集合来存储

2、底牌+三个玩家的牌用四个集合存储

3、玩家的牌又需要在很多地方使用，那么就需要统一管理，也就是还需要一个大集合存储，涉及到集合的嵌套（比如0索引就是玩家1，1索引就是玩家2，2索引就是玩家3）

4、还需要三个集合存储玩家打出的牌，外加一个大集合统一管理

​	数据移动的方式是这样的：这里玩家的牌的集合remove->打出的牌add

也就是，打牌需要用到8个集合来存储

5、还有游戏提示（倒计时），需要用JLable进行管理，再用一个大数组存储并管理

​	这里用数组的意义是：没有像打牌一样涉及到频繁的添加和删除，只需要修改其中的数据，而且直接通过=赋值就能完成（而不是像集合一样还需要调用set方法），效率更高

6、抢地主/不抢，出牌/不出：四个按钮分为两组JButton，再分别用大数组来进行管理

​	0索引就是抢地主，1索引就是不抢

​	出牌同理

7、地主的图标，也用一个JLable保存



## 4.Poker的面向对象设计

<span style="color:red;">不能脱离业务逻辑去设计面向对象</span>。

### 4.1 成员属性

一张牌：

第一个属性可以想到是牌的名字：

​	比如♠️A，但是面向对象的不能够这样设计

​	可以使用 数字-数字 的方式进行表示

​	第一个数字表示花色

​	第二个数字表示牌

![](Images/image-20260108143742656.png)

​	根据图可知，黑桃A的名字就是：1-1

第二个属性

​	斗地主的时候只能看到自己的牌，其他人的牌和底牌(非地主的时候)都不能被看见

​	那么就可以想到是：牌的正反面

第三个属性

​	斗地主的时候只能点击自己的牌，其他人的牌和底牌都不能被点击

​	那么就可以想到还需要一个属性来表示：牌是否可点击

第四个属性

​	点击自己的牌的时候，牌可以弹起，再点一次可以收起来

​	那么就可以想到第四个属性：是否已经被点击



### 4.2 成员方法

显示正面的方法

显示反面的方法

被点击（只能实现鼠标监听）

​	Swing 组件的监听体系中，`ActionListener`（动作监听）是为 **“可操作组件”** 设计的（比如 `JButton`、`JCheckBox`、`JMenuItem`），这类组件继承了 `AbstractButton` 抽象类，内置了 `addActionListener()` 方法，天然支持 “点击触发动作”。

​	而 `JLabel` 的设计定位是**静态显示组件**（仅展示文本 / 图片），不属于 “可操作组件”，因此它没有 `addActionListener()` 方法，也无法直接绑定 `ActionListener`。

三个方法



# 不可变集合

JDK8及以前的做法是这样：

并不算真正意义上的不可变

```java
// JDK 8及更早的“不可修改视图”
List<String> mutableList = new ArrayList<>();
mutableList.add("a");
// 包装为不可修改视图
List<String> unmodifiableList = Collections.unmodifiableList(mutableList);

// 尝试修改视图：抛UnsupportedOperationException
// unmodifiableList.add("b"); 

// 修改原集合：视图会同步变化（这是最大问题）
mutableList.add("b");
System.out.println(unmodifiableList); // 输出 [a, b]
```

## 1.不可变集合概述

<span style="color:red;">JDK9及以后才开始支持</span>。

- 不可变集合：不可以被修改的集合
  - 长度无法修改
  - 内容也无法修改



- 使用场景

  - 如果某个数据不能被修改，把它防御性地拷贝到不可变集合中是个很好的实践

  - 当集合对象被不可信的库调用时，不可变形式时安全的

  - 简单理解：<span style="color:red;">不想让别人修改集合中的内容</span>。

  - 比如说：

    1、斗地主的54张牌，是不能添加，不能删除，不能修改的

    2、斗地主的打牌规则：单张，对子，三张，顺子等，也是不能修改的

    3、用代码获取的操作系统硬件信息，也是不能被修改的



## 2.创建不可变集合的书写格式

在List、Set、Map接口中，都存在静态的of方法，可以获取一个不可变的集合

- `static<E> List<E> of(E...elements)`
  - 创建一个具有指定元素的List集合对象
- `static<E> Set<E> of(E...elements)`
  - 创建一个具有指定元素的Set集合对象
- `static<K,V> Map<K,V> of(E...elements)`
  - 创建一个具有指定元素的Map集合对象
- 上述获得的集合<span style="color:red;">不能添加，不能删除，不能修改</span>。



## 3.不可变List集合

这里使用的是JDK25.0.1

示例代码：

```java
package com.company.demo1;

import java.util.List;
import java.util.function.Consumer;

public class ImmutableDemo1 {
    static void main() {
        List<String> list = List.of("张三", "李四", "王五", "赵六");

        // JDK9+才有不可变集合
        // 只能查询，不能添加、修改、删除
        System.out.println(list);
        System.out.println("=================");

        // 添加
//        list.add("a");

        // 可以遍历
        // 普通/增强for、迭代器
        // lambda
        list.forEach(( s)-> System.out.print(s + " "));
        System.out.println();
        System.out.println("=================");
    }
}
```

如果进行添加等操作就会报错

UnsupportedOperationException

```java
Exception in thread "main" java.lang.UnsupportedOperationException
	at java.base/java.util.ImmutableCollections.uoe(ImmutableCollections.java:159)
	at java.base/java.util.ImmutableCollections$AbstractImmutableCollection.add(ImmutableCollections.java:164)
	at com.company.demo1.ImmutableDemo1.main(ImmutableDemo1.java:16)
```

### 3.1 参数

List的参数是无限的，从底层中可以看出

![](Images/image-20260109142102762.png)

其中，在10个参数以内底层已经提前创建了，超过10个才会使用可变参数

![](Images/image-20260109142133528.png)



## 4.不可变Set集合

<span style="color:red;">当我们要获取一个不可变的Set集合时，里面的参数一定要保证唯一性</span>

否则就会报错：`Exception in thread "main" java.lang.IllegalArgumentException: duplicate element: 张三`。

示例代码：

```java
package com.company.demo1;

import java.util.Set;

public class ImmutableDemo2 {
    static void main() {
        Set<String> set = Set.of("张三", "李四", "王五", "赵六");
        for (String s : set) {
            System.out.print(s+" ");
        }
    }
}
```

如果进行添加操作，报错也和List一样

### 4.1 参数

底层和List类似

10个参数以内，底层会提前创建好

![](Images/image-20260109142332466.png)

超过10个就会用到可变参数

![](Images/image-20260109142355096.png)



## 5.不可变Map集合

示例代码：

```java
package com.company.demo2;

import java.util.Map;
import java.util.Set;

public class ImmutableDemo3 {
    static void main() {
        Map<String, String> map = Map.of("张三", "南京", "李四", "北京", "王五", "上海",
                "赵六", "广州", "孙七", "深圳", "周八", "杭州",
                "吴九", "宁波", "郑十", "苏州", "刘一", "无锡",
                "陈二", "嘉兴");

        Set<Map.Entry<String, String>> entries = map.entrySet();
        for (Map.Entry<String, String> entry : entries) {
            String key = entry.getKey();
            String value = entry.getValue();
            System.out.println(key + " = " + value);
        }
        
    }
}
```



### 5.1 参数

- 细节
  - <span style="color:red;">键</span>是不能重复的
  - Map的of方法，参数是有上限的，最多只能传递20个参数（也就是10个键值对对象）

底层中的of方法，最多只有10个键值对对象

![](Images/image-20260109141931547.png)

为什么不能设置键值都可变呢？

在学习可变参数的时候就已经有答案了

![](Images/image-20260109145757238.png)

那如果超过10个键值对对象怎么办？

此时使用的方法就不是of()了，而是ofEntries

具体代码实现：

```java
package com.company.demo2;

import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class ImmutableDemo4 {
    static void main() {
        // 想要创建键值对对象大于10的不可变map集合

        // 1、创建一个普通的Map集合
        HashMap<String, String> hm = new HashMap<>();
        hm.put("张三", "南京");
        hm.put("李四", "北京");
        hm.put("王五", "上海");
        hm.put("赵六", "北京");
        hm.put("孙七", "深圳");
        hm.put("周八", "杭州");
        hm.put("吴九", "宁波");
        hm.put("郑十", "苏州");
        hm.put("刘一", "无锡");
        hm.put("陈二", "嘉兴");
        hm.put("aaa", "111");

        // 2、获取hashMap集合中的所有键值对对象
        Set<Map.Entry<String, String>> entries = hm.entrySet();

        // 3、ofEntries()方法可以传递可变参数，可变参数底层是一个数组
        // 所以要先把键值对对象变成一个数组
        // 3.1 先创建一个Entry对象的数组
        Map.Entry[] arr = new Map.Entry[0];
        // 3.2 然后使用toArray()方法，将键值对对象放到刚刚创建的数组中
        // 然后会返回一个新的数组
        Map.Entry[] brr = entries.toArray(arr);
        // 4、把新数组作为参数传递到ofEntries()方法中
        // map就是一个超过10个键值对对象的不可变map集合
        Map map = Map.ofEntries(brr);

//        map.put("a","1"); // 这个时候就会报错：《UnsupportedOperationException》
    }
}
```

### 5.2 toArray(T[] a)注意点

- toArray方法在底层会<span style="color:red;">比较集合的长度跟数组的长度两者的大小</span>。
  - 如果**集合的长度** > **数组的长度** 
    - 数据在数组中放不下，此时会根据实际数据的个数，重新创建数组
  - 如果**集合的长度** <= **数组的长度** 
    - 数据在数组中放得下，此时不会创建新的数组，而是直接用
  - 这就是在`// 3.1 先创建一个Entry对象的数组
            Map.Entry[] arr = new Map.Entry[0];`中，为什么可以直接new一个长度为0的数组，底层自己会判断



熟悉之后，把代码进行简化

初步简化版代码：

```java
Map<Object, Object> map = Map.ofEntries(hm.entrySet().toArray(new Map.Entry[0]));
```



### 5.3 copyOf()方法

但是Java认为这还是很麻烦，还能继续简化

但是此方法是在**JDK10**以后才出现

Map中还有一个方法：`copyOf()`

这个方法会对你传过来的map集合作一个判断

- 如果参数map本身就是一个不可变map集合，那就直接会把本身的集合给你返回

- 如果参数map是一个可变map集合，那就会帮你变成一个不可变map集合并返回
  - 这里可以看图中的else语句，其实就和我们简化版1的代码一模一样

![](Images/image-20260109152747148.png)

简化版代码：

```java
Map<String, String> map = Map.copyOf(hm);
```





## 不可变集合总结

![image-20260109153444979](Images/image-20260109153444979.png)





# Stream流

## 1.Stream流引入

前置代码：

```java
package com.company.demo1;

import java.util.ArrayList;
import java.util.function.Predicate;

public class StreamDemo1 {
    public static void main(String[] args) {
        /*
        - 创建一个集合，存储多个字符串元素
        - 把集合中所有以"张"开头的元素存储到一个新的集合
        - 把"张"开头的集合中的长度为3的元素存储到一个新的集合
        - 遍历上一步得到的集合
        * */
        ArrayList<String> list = new ArrayList<>();

        list.add("张无忌");
        list.add("周芷若");
        list.add("赵敏");
        list.add("张强");
        list.add("张三丰");

        // 链式编程
        list.stream().filter(name->name.startsWith("张")).filter(name->name.length() == 3).forEach(name->System.out.println(name));

    }
}
```



### 1.1 Stream流的思想

以前置代码为例：

首先会把要操作的数据都放到流水线上，进行过滤操作

![image-20260109164323229](Images/image-20260109164323229.png)

留下以张开头的数据，其他就舍弃

![](Images/image-20260109164525128.png)

再把长度为3的数据留下，其他舍弃

![](Images/image-20260109164938588.png)

总结：

![](Images/01_Stream流思想.png)



### 1.2 Stream流的作用以及使用

- 作用
  - 结合了Lambda表达式，简化集合、数组的操作
- 使用步骤
  - 先得到一条Stream流，并把数据放上去
  - 利用Stream流中的API进行各种操作
    - 操作又分为两种
    - 中间方法
      - 方法调用完毕之后，还可以调用其他方法
      - 比如对数据过滤，就是一个中间方法
    - 终结方法
      - 最后一步，调用完毕之后，不能调用其他方法
      - 对结果进行打印，就是一个终结方法

![](Images/image-20260109165240176.png)



也能够看出Stream流编程通常也是以链式编程：

`数据源 → 生成流 → 中间操作1 → 中间操作2 → ... → 终端操作`

数据源：`Collection`（List/Set）、数组、`Stream.of()` 等；

生成流：`stream()`（串行流）、`parallelStream()`（并行流）；

中间操作：可无限串联（过滤、映射、排序、去重等）；

终端操作：只能有一个，触发整个流的执行并返回结果。



Java 中的 Stream 流在实际开发中**几乎都是以链式编程的形式使用**，这是 Stream 设计的核心初衷，也是它最典型、最高效的使用方式。



## 2.Stream流的常见生成方式

如何获取Stream流并把数据放到流上？

- 单列集合

  - `default Stream<E> stream()`

    - **Collection接口**中的默认方法

    - ```java
      package com.company.demo2;
      
      import java.util.ArrayList;
      import java.util.Collections;
      import java.util.stream.Stream;
      
      public class StreamDemo1 {
          public static void main(String[] args) {
              // 单列集合获取Stream流
              ArrayList<String> list = new ArrayList<>();
              Collections.addAll(list,"a","b","c","d","e");
              /*// 中间方法：单列集合可以直接使用Collection接口中的stream()方法
              Stream<String> stream = list.stream();
              // 终结方法：forEach遍历
              stream.forEach(s -> System.out.println(s));*/
      
              // 但是通常stream流是链式编程
              list.stream().forEach(s -> System.out.println(s));
          }
      }
      ```

    - 

- 双列集合

  - 无法直接使用stream流

  - 需要通过`keySet()`或者`entrySet()`方法先转化成单列集合，再获取Stream流

  - ```java
    package com.company.demo2;
    
    import java.util.HashMap;
    import java.util.Map;
    import java.util.Set;
    import java.util.function.Consumer;
    
    public class StreamDemo2 {
        public static void main(String[] args) {
            // 双列集合获取Stream流
            HashMap<String, String> hm = new HashMap<>();
    
            hm.put("a", "1");
            hm.put("b", "2");
            hm.put("c", "3");
            hm.put("d", "4");
            hm.put("e", "5");
    
            hm.entrySet().stream().forEach(entry -> System.out.println(entry.getKey() + " = " + entry.getValue()));
        }
    }
    ```

  - 

- 数组

  - `public static<T> Stream<T> stream(T[] array)`

    - **Arrays工具类**中的静态方法

    - ```java
      package com.company.demo2;
      
      import java.util.Arrays;
      
      public class StreamDemo3 {
          public static void main(String[] args) {
              // 数组获得Stream流
              String[] strArray = {"hello","world","java"};
              // 数组可以通过Arrays工具类中的静态方法stream()获得
              Arrays.stream(strArray).forEach(s -> System.out.println(s));
          }
      }
      ```

    - 

- 一堆零散数据

  - `public static<T> Stream<T> of(T...values)`

    - **Stream接口**中的静态方法

    - 但是这里的数据需要都是同一种数据类型

    - ```java
      package com.company.demo2;
      
      import java.util.stream.Stream;
      
      public class StreamDemo4 {
          public static void main(String[] args) {
              // 零散的数据获取Stream流
              // 但是这些零散的数据必须是同一种数据类型
      
              // 通过Stream流的静态方法of()可以获得Stream流
              Stream.of("hello","world","java").forEach(s -> System.out.println(s));
          }
      }
      ```

  - 此方法还有一个细节，之前学习可变参数的时候，可变参数底层是不是就一个数组？，那么就证明该of()方法参数也能传一个数组进去

  - 但是<span style="color:red;">数组必须是引用数据类型</span>，如果是基本数据类型数组，它不会整体的自动装箱，而是会把整个基本数据类型数组当作一个元素，放到Stream当中



## 3.Stream流的中间操作方法

概念：中间操作的意思是,执行完此方法之后,Stream流依然可以继续执行其他操作

常见的有6个中间方法

- `Stream<T> filter(Predicate<? super T> predicate)`

  - 过滤
  - 通过底层可知，参数是一个函数式接口，返回值类型为boolean
    - true表明当前数据留下
    - false表明当前数据舍弃不要

- `Stream<T> limit(long maxSize)`

  - 获取前几个元素

- `Stream<T> skip(long n)`

  - 跳过前几个元素

- `Stream<T> distinct()`

  - 元素去重(底层依赖hashCode和equals方法)
    - 如果存储的是自定义对象，一定要在Javabean中重写hashCode和equals方法

- `static<T> Stream<T> concat(Stream a, Stream b)`

  - 合并a和b两个流为一个流
    - 两个流的数据类型尽可能保持一致
    - 如果不一致，合并后的流数据类型就是他们两个共同的父类
      - 会体现多态的弊端：父类无法使用子类特有的方法

- `Stream<R> map(Function<T, R> mapper)`

  - 转换 流中的数据类型

  - 参数是一个函数式接口

    - T就是当前流的数据类型，R就是要替换成的数据类型

    - 匿名内部类里的返回值类型需要和R一致

    - ```java
      ArrayList<String> list = new ArrayList<>();
      Collections.addAll(list, "张无忌-15","周芷若-14","赵敏-13","张强-20","张三丰-100","张翠山-40","张良-35","王二麻子-37","谢广坤-40");
      
      
      list.stream().map(new Function<String, Integer>() {
          @Override
          public Integer apply(String s) {
              return 0;
          }
      }).forEach(s-> System.out.println(s));
      
      // 初步代码：
      ArrayList<String> list = new ArrayList<>();
      Collections.addAll(list, "张无忌-15","周芷若-14","赵敏-13","张强-20","张三丰-100","张翠山-40","张良-35","王二麻子-37","谢广坤-40");
      
      // map：转换流中的数据类型
      // 需求：只获取里面的年龄并进行打印
      
      // String->int
      list.stream().map(new Function<String, Integer>() {
          @Override
          // apply的形参s：依次表示流里面的每一个数据
          // 返回值：表示转换之后的数据
      
          // 当map方法执行完毕之后，流上的数据就变成了证书
          // 所以在下面forEach当中，s一次表示流里面的每一个数据，这个数据现在就是整数了
          public Integer apply(String s) {
              // 通过split方法，在-字符中切割
              // 能得到一个数组，0索引就是-字符的左边，1索引就是-字符的右边
              String[] split = s.split("-");
              // 年龄上在右边，所以获取1索引
              String str = split[1];
              // 还需要把String类型转换成int类型
              int i = Integer.parseInt(str);
              return i;
          }
      }).forEach(s-> System.out.println(s));
      
      // 最终简化的lambda代码
      list.stream().map(s-> Integer.parseInt(s.split("-")[1])).forEach(s-> System.out.println(s));
      ```

- `Stream<T> sorted();`

  - 从小到大排序




中间方法的两个注意点

1. 中间方法，返回新的Stream流，<span style="color:red;">原来的Stream流只能使用一次</span>，建议使用链式编程
2. 修改Stream流中的数据，不会影响原来集合或者数组中的数据



## 4.Stream流的终结操作方法

常用四个方法

- `void forEach(Consumer action)`

  - 遍历

- `long count()`

  - 统计

- `toArray()`

  - 收集流中的数据，放到数组中

  - 空参的时候，会放到Object[]中

  - ```java
    // IntFunction的泛型：具体类型的数组
    // apply方法的形参value：流中数据的个数，要跟数组的长度保持一致
    // apply方法的返回值：具体类型的数组
    // apply的方法体：创建数组
    
    // toArray方法的参数的作用：负责创建一个指定类型的数组
    // toArray方法的底层，会一次得到流里面的每一个数据，并把数据放到数组当中
    // toArray方法的返回值：是一个装着流里面所有数据的数组
    String[] brr = list.stream().toArray(new IntFunction<String[]>() {
        @Override
        public String[] apply(int value) {
            return new String[value];
        }
    });
    System.out.println(Arrays.toString(brr));
    
    // 改成Lambda表达式之后
    System.out.println(Arrays.toString(list.stream().toArray(s -> new String[s])));
    ```

  - 

- `collect(Collector collector)`

  - 收集流中的数据，放到集合中

  - 可以收集到List、Set、Map

  - 其中List和Set的代码没有大的区别，区别在于

    - 放入Set集合中可以去重

  - ```java
    ArrayList<String> list = new ArrayList<>();
    Collections.addAll(list, "张无忌-男-15","周芷若-女-14","赵敏-女-13","张强-男-20","张三丰-男-100","张翠山-男-40","张良-男-35","王二麻子-男-37","谢广坤-男-40");
    
    
    // 收集到List集合中
    list.stream()
            .filter(s -> "男".equals(s.split("-")[1]))
            .collect(Collectors.toList())
            .forEach(s -> System.out.println(s));
    System.out.println("=================================");
    
    // 收集到Set集合中
    
    list.stream()
            .filter(s->"女".equals(s.split("-")[1]))
            .collect(Collectors.toSet())
            .forEach(s -> System.out.println(s));
    System.out.println("=================================");
    ```

  - 而放到Map集合中就比较复杂了

  - 首先是注意点：如果要收集到Map集合中，<span style="color:red;">键不能重复，否则会报错</span>。

  - Collectors.toMap()方法中，有两个参数

    - 参数一：键的生成规则
    - 参数二：值的生成规则

  - ```java
    ArrayList<String> list = new ArrayList<>();
    Collections.addAll(list, "张无忌-男-15","周芷若-女-14","赵敏-女-13","张强-男-20","张三丰-男-100","张翠山-男-40","张良-男-35","王二麻子-男-37","谢广坤-男-40");
    
    
    // 收集到Map集合中
    // 首先要分清，谁作为键、谁作为值
    list.stream().collect(Collectors.toMap(键的生成规则,值的生成规则));
      
    
    // 收集到Map集合中
    // 需求，收集性别女的数据放到Map集合中
    // 首先要分清，谁作为键、谁作为值
    // 键：姓名，值：年龄
    list.stream()
            .filter(s -> "女".equals(s.split("-")[1]))
            .collect(Collectors.toMap(
                    // 第一个Function的泛型
                    //  泛型一：表示流中每一个数据的类型
                    //  泛型二：表示Map集合中键的数据类型
                    new Function<String, String>() {
                        // apply方法的形参s：依次表示流中每一个数据
                        // apply方法的方法体：生成键的代码
                        // apply方法的返回值：已经生成的键
                        // 这里也能够看出《泛型一的数据类型》需要和《apply方法的形参数据类型》保持一致
                        // 《泛型二的数据类型》也和《apply方法的返回值类型》保持一致
                        @Override
                        public String apply(String s) {
                            // 流的数据：周芷若-女-14
                            // 这里就是获取键的代码
                            return s.split("-")[0];
                        }
                    }
                    ,
                    // 第二个Function的泛型
                    //  泛型一：表示流中每一个数据的类型
                    //  泛型二：表示Map集合中值的数据类型
                    new Function<String, Integer>() {
                        // apply方法的形参s：依次表示流中每一个数据
                        // apply方法的方法体：生成值的代码
                        // apply方法的返回值：已经生成的值
                        // 这里也能够看出《泛型一的数据类型》需要和《apply方法的形参数据类型》保持一致
                        // 《泛型二的数据类型》也和《apply方法的返回值类型》保持一致
                        @Override
                        public Integer apply(String s) {
                            // 流的数据：周芷若-女-14
                            // 这里就是获取值（年龄）的代码
                            return Integer.parseInt(s.split("-")[2]);
                        }
                    }
            ))
            .forEach((key, value) -> System.out.println(key + " = " + value));
    
    // 最后简化成Lambda表达式
    list.stream()
            .filter(s -> "女".equals(s.split("-")[1]))
            .collect(Collectors.toMap(
                    s -> s.split("-")[0]
                    ,
                    s -> Integer.parseInt(s.split("-")[2])
            ))
            .forEach((key, value) -> System.out.println(key + " = " + value));
    ```

  - 

## 5.总结

![](Images/image-20260110153516143.png)
