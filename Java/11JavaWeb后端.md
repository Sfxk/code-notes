# Maven

## 1.概要

Maven是一款用于管理和构建Java项目的工具，是Apache旗下的一个开源项目

​	基于项目对象模型 【Project Object Model（POM）】的概念，通过一小段描述信息来管理项目的构建

****

Maven的作用

1、依赖管理

​	方便快捷的管理项目依赖的资源（jar包）

2、项目构建

​	标准化的跨平台（Linux、Windows、macOS）的自动化项目构建方式

3、统一项目结构

​	提供标准、统一的项目结构

****

Maven的结构

由三大部分组成：POM + Dependency + Build lifecycle & phases

其中插件执行（如编译、打包、发布等）操作的过程当中产生的临时文件，就会放在target中

![image-20260509181756829](Images/image-20260509181756829.png)

仓库：用于存储资源，管理各种jar包

- 本地仓库：自己计算机上的一个目录
- 中央仓库：由Maven团队维护的全球唯一的。仓库地址：`http://repo1.maven.org/maven2/`
- 远程仓库（私服）：一般由公司团队搭建的私有仓库

****

小结

![image-20260509184354171](Images/image-20260509184354171.png)



## 2.安装与配置

1、下载maven压缩包apache-maven-3.8.8.zip

2、配置本地仓库

​	修改`conf/settings.xml`中的`<localRepository>`为一个指定目录

​	`<localRepository>本地仓库路径</localRepository>`

3、配置阿里云私服

​	修改`conf/settings.xml`中的`<mirrors>`标签，为其添加如下子标签

 ```xml
   <mirror>
     <id>aliyunmaven</id>
     <mirrorOf>*</mirrorOf>
     <name>阿里云公共仓库</name>
     <url>https://maven.aliyun.com/repository/public</url>
   </mirror>
 ```

4、配置环境变量

​	`MAVEN_HOME` 为maven的解压目录，并将其bin目录加入Path环境变量

​	

## 3.入门

创建Maven项目（省略）

### Maven坐标

什么是坐标？

1. Maven中的坐标是资源（jar包）的唯一标识，通过该坐标可以唯一定位资源位置
2. 使用坐标来定义项目或引入项目中需要的依赖

****

Maven坐标主要组成

以下三个部分就组成了Maven的坐标（也就是jar的唯一标识）

- groupId
  - 定义当前Maven项目隶属组织名称（通常是域名反写，例如：org.slf4j）
- artifactId
  - 定义当前Maven项目名称（通常是模块名称，例如：sl4j-api）
- version
  - 定义当前项目版本号
  - SHAPSHOT
    - 功能不稳定、尚处于开发中的版本，即快照版本
  - RELEASE
    - 功能趋于稳定、当前更新停止，可以用于发行的版本

****

Maven项目的目录结构

![image-20260512215043420](Images/image-20260512215043420.png)



### 导入Maven项目

如何导入他人Maven项目？

先把项目文件完整拷贝到JavaProject目录下

方式一：

![image-20260509201344744](Images/image-20260509201344744.png)

方式二：

![image-20260509201427199](Images/image-20260509201427199.png)



### 依赖管理

依赖：指当前项目运行所需要的jar包，一个项目可以引入多个依赖

配置

1. 在pom.xml中编写`<dependencies>`标签
2. 在`<dependencies>`标签中使用`<dependency>`引入坐标
3. 定义坐标的groupId、artifactId、version
4. 点击刷新按钮，引入最新加入的坐标

****

Maven的特性之一：依赖传递。

​	当我们导入依赖A（A依赖了B，B依赖了C，C依赖了D）时，只需要导入依赖A，依赖BCD都会自动导入

****

如果我们不需要依赖传递中的某一个依赖，是可以排除依赖的

排除依赖：指主动断开依赖的资源，被排除的资源无需指定版本

使用标签`<exclusions>`和`<exclusion>` 排除指定的资源

![image-20260511101700413](Images/image-20260511101700413.png)

****

小结

![image-20260511102040364](Images/image-20260511102040364.png)



### 依赖范围

依赖的jar包，默认情况下，可以在任何地方使用。

也可以通过`<scope>...</scope>`设置其作用范围

作用范围：

​	1、主程序范围有效。（main文件夹范围内）

​	2、测试程序范围有效。（test文件夹范围内）

​	3、是否参与打包运行。（package指令范围内）

****

scope的取值

![image-20260512172657608](Images/image-20260512172657608.png)

通常开发中，scope的取值是compile（默认值）。

### 生命周期

​	Maven的生命周期就是为了对所有的maven项目构建过程进行抽象和统一

简单理解就是一个maven项目从创建->使用->开发->最终发布的整个流程称之为maven的生命周期



Maven中有3套<span style="color:red;">相互独立</span>的生命周期

- clean
  - 清理工作
  - 主要负责一些清理操作
  - 比如上一次编译产生的字节码文件、上一次打包产生的一些打包文件
- default
  - 核心工作。如：编译、测试、打包、安装、部署等
  - 测试可以跳过
  - ![image-20260512173054419](Images/image-20260512173054419.png)
- site
  - 生成报告、发布站点等

且每套生命周期包含一些阶段，阶段是有顺序的，后面的阶段依赖于前面的阶段

![image-20260511112535160](Images/image-20260511112535160.png)

主要关注标红的五个阶段即可

- clean
  - 移除上一次构建生成的文件
- compile
  - 编译项目源代码
- test
  - 使用合适的单元测试框架运行测试（Junit）
- package
  - 将编译后的文件打包，如：jar、war等
- install
  - 安装项目到本地仓库

注意：<span style="color:red;">在同一套生命周期中，当运行后面的阶段时，前面的阶段都会运行</span>。 

****

如何执行指定生命周期的两种方式？

![image-20260511155320346](Images/image-20260511155320346.png)

![image-20260511161432880](Images/image-20260511161432880.png)

这样看出Maven的底层它更是相当于一个插件执行框架，底层的这些功能都是基于插件帮我们完成的



### 测试

#### 概要

使用一种用来促进鉴定软件的正确性、完整性、安全性和质量的过程

测试阶段划分：

- 单元测试
  - 介绍：对软件的基本组成单位进行测试，最小测试单位
  - 目的：检验软件基本组成单位的正确性
  - 测试人员：开发人员
- 集成测试
  - 介绍：将已分别通过测试的单元，按设计要求组合成系统或仔细听，再进行的测试
  - 目的：检查单元之间的协作是否正常
  - 测试人员：开发人员
- 系统测试
  - 介绍：对已经集成好的软件系统进行彻底的测试
  - 目的：验证软件系统的正确性、性能是否满足指定的要求
  - 测试人员：测试人员
- 验收测试
  - 介绍：交付测试，是针对用户需求、业务流程进行的正式的测试
  - 目的：验证软件系统是否满足验收标准
  - 测试人员：客户/需求方

![image-20260511190030076](Images/image-20260511190030076.png)

测试方法：

- 白盒测试
  - ![image-20260511185613812](Images/image-20260511185613812.png)
  - 清楚软件内部结构、代码逻辑
  - 用于验证代码、逻辑正确性
- 黑盒测试
  - ![image-20260511185723594](Images/image-20260511185723594.png)
  - 不清楚软件内部结构、代码逻辑
  - 用于验证软件的功能、兼容性等方面
- 灰盒测试
  - ![image-20260511185737484](Images/image-20260511185737484.png)
  - 结合了白盒测试和黑盒测试的特点，既关注软件的内部结构又考虑外部表现（功能）



#### 单元测试

就是针对最小的功能单元（方法），编写测试代码对其正确性进行测试

Junit：最流行的Java测试框架之一，提供了一些功能，方便程序进行单元测试（第三方公司提供）

使用main方法测试的问题

![image-20260511190420840](Images/image-20260511190420840.png)

相比mani方法使用Junit单元测试的优势

1、测试代码与源代码分开，便于维护

2、可根据需要进行自动化测试

3、可自动分析测试结果，产出测试报告



#### Junit5

Maven坐标

```xml
<dependencies>
  <!-- JUnit5 聚合坐标，包含下面三个dp -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.13.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<dependencies>
    <!-- JUnit5 核心API：写测试用例必须 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-api</artifactId>
        <version>5.13.0</version>
        <scope>test</scope>
    </dependency>

    <!-- JUnit5 运行时引擎：执行测试必须 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-engine</artifactId>
        <version>5.13.0</version>
        <scope>test</scope>
    </dependency>

    <!-- 可选：参数化测试支持（学习阶段建议加上） -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-params</artifactId>
        <version>5.13.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <!-- Maven Surefire 插件：执行单元测试必须 -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.5.0</version> <!-- 2026年最新稳定版 -->
        </plugin>
    </plugins>
</build>
```



****

使用Junit5，对UserService中业务方法进行单元测试

1、在pom.xml中，引入JUnit5依赖

2、在test/java目录下，创建测试类，并编写对应的测试方法，并在方法上声明@Test注解

3、运行单元测试（测试通过：<span style="color:green;">绿色</span>；测试失败：<span style="color:red;">红色</span>）

注意：<span style="color:red;">JUnit单元测试类名命名规范为：XxxTest【规范】</span>。JUnit单元测试的方法，必须声明为public void【规定】。



示例代码

UserService

```java
package com.company.service;

import java.time.LocalDate;
import java.time.Period;
import java.time.format.DateTimeFormatter;

public class UserService {

    /**
     * 给定一个身份证号, 计算出该用户的年龄
     * @param idCard 身份证号
     */
    public Integer getAge(String idCard){
        if (idCard == null || idCard.length() != 18) {
            throw new IllegalArgumentException("无效的身份证号码");
        }
        String birthday = idCard.substring(6, 14);
        LocalDate parse = LocalDate.parse(birthday, DateTimeFormatter.ofPattern("yyyyMMdd"));
        return Period.between(parse, LocalDate.now()).getYears();
    }

    /**
     * 给定一个身份证号, 计算出该用户的性别
     * @param idCard 身份证号
     */
    public String getGender(String idCard){
        if (idCard == null || idCard.length() != 18) {
            throw new IllegalArgumentException("无效的身份证号码");
        }
        return Integer.parseInt(idCard.substring(16,17)) % 2 == 1 ? "男" : "女";
    }

}
```



test

```java
package com.company.service;

import org.junit.jupiter.api.Test;

public class UserServiceTest {

    @Test
    public void testGetAage(){
        UserService userService = new UserService();
        Integer age = userService.getAge("110101200012011234");
        System.out.println(age);
    }
}
```

****

小结

![image-20260512101445966](Images/image-20260512101445966.png)





##### 断言

单元测试运行不报错（绿色），不代表代码没问题

只能说明我们的测试方法编写的没问题

不代表被测试的业务方法的逻辑就没有问题



JUnit5提供了一些辅助方法，用来帮我们确定被测试的方法是否按照预期的效果正常工作，这种方式称为<span style="color:red;">断言</span>。

- `Assertions.assertEquals(Object exp, Object act, String msg)`
  - 检查两个值是否相等，不相等就报错
- `Assertions.assertNotEquals(Object unexp, Object act, String msg)`
  - 检查两个值是否不想等，相等就报错
- `Assertions.assertNull(Object act, String msg)`
  - 检查对象是否为null，不为null就报错
- `Assertions.assertNotNull(Object act, String msg)`
  - 检查对象是否不为null，为null就报错
- `Assertions.assertTrue(boolean condition, String msg)`
  - 检查条件是否为true，不为true就报错
- `Assertions.assertFalse(boolean condition, String msg)`
  - 检查条件是否为false，不为false就报错
- `Assertions.assertThrows(Class expType, Executable exec, String msg)`
  - 检查程序运行抛出的异常，是否符合预期
  - 参数一：预期抛出的异常是什么
  - 参数二：函数式接口，这里就可以调用被测试的方法



上述方法形参中的最后一个参数msg，表示错误提示信息，可以不指定（有对应的重载方法）

****

所以在JUnit5单元测试中，需要使用断言

- 单元测试方法运行不报错，不代表业务方法没问题
- 通过断言可以检测方法运行结果是否和预期一致，从而判断业务方法的正确性
- `Assertions.assertXxx(parms)`



##### 注解

在JUnit5中还提供了一些注解，还增强其功能，常见的注解如下

- `@Test`
  - 测试类中的方法用它修饰才能称为测试方法，才能启动执行
  - 单元测试
- `@ParameterizedTest`
  - 参数化测试的注解（可以让单个测试运行多次，每次运行时仅参数不同）
  - 用了该注解，就不需要@Test注解了
  - 与@ValueSource搭配使用
- `@ValueSource`
  - 参数化测试的参数来源，赋予测试方法参数
  - 与参数化测试注解（@ParameterizedTest）配合使用
- `@DisplayName`
  - 指定测试类、测试方法显示的名称（默认为类名、方法名）
- `@BeforeEach`
  - 用来修饰一个实例方法，该方法会在每一个测试方法执行之前执行一次
  - 初始化资源（准备工作）
- `@AfterEach`
  - 用来修饰一个实例方法，该方法会在每一个测试方法执行之后执行一次
  - 释放资源（清理工作）
- `@BeforeAll`
  - 用来修饰一个静态方法，该方法会在所有测试方法之前只执行一次
  - 初始化资源（准备工作）
- `@AfterAll`
  - 用来修饰一个静态方法，该方法会在所有测试方法之后只执行一次
  - 释放资源（清理工作）



##### 示例代码

UserService

```java
package com.company.service;

import java.time.LocalDate;
import java.time.Period;
import java.time.format.DateTimeFormatter;

public class UserService {

    /**
     * 给定一个身份证号, 计算出该用户的年龄
     * @param idCard 身份证号
     */
    public Integer getAge(String idCard){
        if (idCard == null || idCard.length() != 18) {
            throw new IllegalArgumentException("无效的身份证号码");
        }
        String birthday = idCard.substring(6, 14);
        LocalDate parse = LocalDate.parse(birthday, DateTimeFormatter.ofPattern("yyyyMMdd"));
        return Period.between(parse, LocalDate.now()).getYears();
    }

    /**
     * 给定一个身份证号, 计算出该用户的性别
     * @param idCard 身份证号
     */
    public String getGender(String idCard){
        if (idCard == null || idCard.length() != 18) {
            throw new IllegalArgumentException("无效的身份证号码");
        }
        return Integer.parseInt(idCard.substring(16,17)) % 2 == 1 ? "男" : "女";
    }

}
```





test

```java
package com.company.service;

import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

@DisplayName("用户信息测试类")
public class UserServiceTest {

    @BeforeAll
    public static void beforeAll(){
        // 在所有的测试方法之前，只执行一次
        System.out.println("Before All");
    }

    @AfterAll
    public static void afterAll(){
        // 在所有的测试方法之后，只执行一次
        System.out.println("After All");
    }

    @BeforeEach
    public void beforeEach(){
        // 在所有的测试方法之前，只执行一次
        System.out.println("Before Each");
    }

    @AfterEach
    public void afterEach(){
        // 在所有的测试方法之前，只执行一次
        System.out.println("After Each");
    }

    @Test
    public void testGetAage() {
        UserService userService = new UserService();
        Integer age = userService.getAge("110101200012011234");
        System.out.println("One:"+age);
    }

    @Test
    public void testGenderWithAssert1() {
        UserService userService = new UserService();
        String gender = userService.getGender("110101200012011234");
        // 断言
        Assertions.assertEquals("男", gender, "性别错误");
        System.out.println("Two:"+gender);
    }

    @Test
    public void testGenderWithAssert2() {
        UserService userService = new UserService();
        Assertions.assertThrows(IllegalArgumentException.class, () -> userService.getGender(null), "抛出的异常不一致");
        System.out.println("Three:");
    }

    /*
    * 参数化测试
    * */
    @DisplayName("用户性别测试方法")
    @ParameterizedTest
    @ValueSource(strings = {"110101200012011234", "110101200012011214", "110101200012011254"})
    public void testGetGender(String idCard){
        UserService userService = new UserService();
        String gender = userService.getGender(idCard);
        System.out.println(idCard);
        Assertions.assertEquals("男", gender, "性别错误");
    }

}
```



##### 小结

![image-20260512121014568](Images/image-20260512121014568.png)



#### 单元测试-企业开发规范

原则：<span style="color:red;">编写测试方法时，要尽可能的覆盖业务方法中所有可能的情况（尤其是边界值）</span>。

当对一个业务方法测试的断言全部通过后，也不一定能代码这个业务代码就没有问题了

根据运行时的第三个选项，可以看到对某个类的单元测试的覆盖率

![image-20260512162416451](Images/image-20260512162416451.png)

这里能够看到方法只覆盖到了一个，因为还有个getAge方法没有测试，line（代码覆盖率只有37%），branch（分支，比如if else）也没有完全覆盖，证明针对这个类的单元测试并没有完整，还需补充

完整之后，查看覆盖率就能够看到都达到100%了

![image-20260512165252387](Images/image-20260512165252387.png)

test代码

这一段也可以借助AI工具生成

基于AI测试UserService中的getGender方法

点一下就行，然后检查生成的代码，没问题即可

![image-20260512171409329](Images/image-20260512171409329.png)

下面以手动书写为例

```java
package com.company.service;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.function.Executable;

@DisplayName("用户信息测试类")
public class UserServiceTest2 {

    private UserService userService;

    @BeforeEach
    public void before(){
        userService = new UserService();
    }

    /*
    * 性别测试
    * */

    @Test
    @DisplayName("获取性别-null值")
    public void testGender1(){
        Assertions.assertThrows(IllegalArgumentException.class, ()-> userService.getGender(null));
    }

    @Test
    @DisplayName("获取性别-空字符串")
    public void testGender2(){
        Assertions.assertThrows(IllegalArgumentException.class, ()-> userService.getGender(""));
    }

    @Test
    @DisplayName("获取性别-长度不足18位")
    public void testGender3(){
        Assertions.assertThrows(IllegalArgumentException.class, ()-> userService.getGender("123456"));
    }

    @Test
    @DisplayName("获取性别-长度超过18位")
    public void testGender4(){
        Assertions.assertThrows(IllegalArgumentException.class, ()-> userService.getGender("1101012000120112341234"));
    }

    @Test
    @DisplayName("获取正常男性")
    public void testGender5(){
        Assertions.assertEquals("男", userService.getGender("110101200012011234"));
    }

    @Test
    @DisplayName("获取正常女性")
    public void testGender6(){
        Assertions.assertEquals("女", userService.getGender("110101200012011244"));
    }

    /*
    * 年龄测试
    * */

    @Test
    @DisplayName("获取正常的年龄")
    public void testGetAge1(){
        Assertions.assertEquals(25, userService.getAge("110101200012011234"));
    }

    @Test
    @DisplayName("获取null的年龄")
    public void testGetAge2(){
        Assertions.assertThrows(IllegalArgumentException.class, () -> userService.getAge(null));
    }

    @Test
    @DisplayName("获取身份证长度不足18的年龄")
    public void testGetAge3(){
        Assertions.assertThrows(IllegalArgumentException.class, () -> userService.getAge("789456"));
    }

    @Test
    @DisplayName("获取身份证长度超过18的年龄")
    public void testGetAge4(){
        Assertions.assertThrows(IllegalArgumentException.class, () -> userService.getAge("11010120001201123412345"));
    }
}
```



### Maven常见问题解决方案

1、网络不好导致jar包下载不完全

![image-20260512173657512](Images/image-20260512173657512.png)



# SpringBoot入门

## 1.引入

html、css、js、图片、视频等资源文件都属于静态文件，是放在web服务器上的

而类似于动态资源目前则一般由Spring框架来完成。

浏览器和Web服务器之间就通过http协议来进行通信

![image-20260512183858336](Images/image-20260512183858336.png)



## 2.Spring

Spring发展到今天已经形成了一种开发生态圈，Spring提供了若干个子项目，每个项目用于完成特定的功能

而Spring全家桶都基于Spring Framework

![image-20260512191602838](Images/image-20260512191602838.png)

Spring Framework作为初学者会有两个问题：配置繁琐，入门难度大

![image-20260512191836888](Images/image-20260512191836888.png)

所以Spring推出了SpringBoot，简化开发

<span style="color:red;">Srping Boot 可以帮助我们非常快速的构建应用程序、简化开发、提高效率</span>。



## 3.SpringBoot Web入门

### 入门程序

需求：基于SpringBoot开发一个Web应用，浏览器发起/hello之后，给浏览器返回一个字符串"Hello Xxx"

![image-20260512192632460](Images/image-20260512192632460.png)

1、创建SpringBoot工程，并勾选web开发相关依赖

2、定义HelloController类，添加方法hello，并添加注解（@RestController, @RequestMapping）



1、创建SpringBoot工程（需要联网）

官方连不上就用阿里云的：`https://start.aliyun.com`

![image-20260512215347588](Images/image-20260512215347588.png)

2、定义HelloController类

```java
package com.company;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController // 标识当前类是一个请求处理类
public class HelloController {

    @RequestMapping("/hello")   // 标识请求路径
    public String hello(String name) {
        System.out.println(name);
        return "Hello " + name + " ~ ";
    }

}
```





### 入门程序剖析

首先明确一个问题：为什么我们运行启动类当中的这个main方法就能直接将我们的web应用程序直接启动了呢？

![image-20260513152748310](Images/image-20260513152748310.png)

SpringBoot有起步依赖，比如当需要测试的时候，只需要引入一个测试的起步依赖即可（利用了Maven的依赖传递特性）

起步依赖

- `spring-boot-starter-web`
  - 包含了web应用开发所需要的常见依赖
- `spring-boot-starter-test`
  - 包含了单元测试所需要的常见依赖
- 官方提供的starter
  - `https://docs.spring.io/spring-boot/docs/3.1.3/reference/htmlsingle/`



![image-20260513153410327](Images/image-20260513153410327.png)

在web起步依赖中，有个tomcat的依赖，属于内嵌tomcat（不需要再单独按照tomcat了）



## 4.SpringBootWeb案例

需求：完成用户列表的渲染展示

![image-20260514153407582](Images/image-20260514153407582.png)

1、准备工作

​	创建一个SpringBoot工程，引入web依赖和Lombok

​	引入准备好的用户数据文件，以及前端静态页面

​	定义一个实体类，用来封装用户信息

2、开发服务端程序，接收请求，读取文本数据并响应



注意事项：

​	1、定义实体类的时候推荐直接使用包装类，因为基本数据类型会有默认值

类加载器新知识点：

1、getClass()是通过反射获取某一个类的Class对象

​	<span style="color:red;">每个Class对象都持有一个指向加载它的类加载器的引用</span>：这是连接反射和类加载器的桥梁

​	所以，能在getClass()后再获取到类加载器

2、类加载器的基本职责是将.class字节码文件从磁盘（网络）加载到JVM内吃中，并转换为Class对象

​	以及还有个非常重要的职责：<span style="color:red;">不仅能加载.class文件，还能加载【类路径】下的任何资源文件</span>（如txt, properties, xml, jpg等）

3、什么是类路径？

​	定义：类路径就是JVM在运行时，用来搜索.class字节码文件和资源文件的【目录列表】。

​    类路径有两部份组成

​	一半是：`src/main/java`下的所有.java 文件，编译后会生成.class 文件，放到`target/classes`目录

​	另一半是：`src/main/resources`下的所有文件，会被**原封不动地复制**到`target/classes`目录

​	

疑问：

​	1、为什么在服务端响应一个list集合或者一个对象，在浏览器就能看到是json格式的数据呢？

​	核心就在于@RestController注解中的@ResponseBody注解

​	![image-20260514185449431](Images/image-20260514185449431.png)

​	当返回值如果是对象or集合的时候，会先将其转换为json数据，再进行响应

![image-20260514175557720](Images/image-20260514175557720.png)

代码实现

html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>用户列表数据</title>
    <style>
        /*定义css，美化表格*/
        table{
            border-collapse: collapse;
            width: 100%;
            margin-top: 20px;
            border: 1px solid #ccc;
            text-align: center;
            font-size: 14px;
        }
        tr {
            height: 40px;
        }
        th,td{
            border: 1px solid #ccc;
        }
        thead{
            background-color: #e8e8e8;
        }
        h1{
            text-align: center;
            font-family: 楷体;
        }
    </style>
</head>
<body>
    <div id="app">
        <h1>用户列表数据</h1>
        <!--定义一个表格,包括6列,分别是: ID, 用户名, 密码, 姓名, 年龄, 更新时间-->
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>用户名</th>
                    <th>密码</th>
                    <th>姓名</th>
                    <th>年龄</th>
                    <th>更新时间</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="user in userList">
                    <td>{{user.id}}</td>
                    <td>{{user.username}}</td>
                    <td>{{user.password}}</td>
                    <td>{{user.name}}</td>
                    <td>{{user.age}}</td>
                    <td>{{user.updateTime}}</td>
                </tr>
            </tbody>
        </table>
    </div>

    <!--引入axios-->
    <script src="js/axios.min.js"></script>
    <script type="module">
        import { createApp } from './js/vue.esm-browser.js'
        createApp({
            data() {
                return {
                    userList: []
                }
            },
            methods: {
                async search(){
                    const result = await axios.get('/list');
                    this.userList = result.data;
                }
            },
            mounted() {
                this.search();
            }
        }).mount('#app')
    </script>
</body>
</html>
```



UserTxt

```txt
1,daqiao,1234567890,大乔,22,2024-07-15 15:05:45
2,xiaoqiao,1234567890,小乔,18,2024-07-15 15:12:09
3,diaochan,1234567890,貂蝉,21,2024-07-15 15:07:16
4,lvbu,1234567890,吕布,28,2024-07-16 10:05:15
5,zhaoyun,1234567890,赵云,27,2024-07-16 11:03:28
6,zhangfei,1234567890,张飞,31,2024-07-16 11:03:28
7,guanyu,1234567890,关羽,34,2024-07-16 12:05:12
8,liubei,1234567890,刘备,37,2024-07-16 15:03:28
```





User

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Integer id;
    private String username;
    private String password;
    private String name;
    private Integer age;
    private LocalDateTime updateTime;
}
```



UserController

```java
package com.company.controller;

import cn.hutool.core.io.IoUtil;
import com.company.pojo.User;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

@RestController
public class UserController {

    @RequestMapping("/list")
    public List<User> list() {
        // 1、从本地文件中获取用户信息
        // 使用类加载器，通过类路径来获取资源文件
        InputStream is = this.getClass().getClassLoader().getResourceAsStream("user.txt");
        ArrayList<String> lines = IoUtil.readLines(is, StandardCharsets.UTF_8, new ArrayList<>());
        // 2、解析用户信息，并打包整理为list集合
        List<User> userList = lines.stream().map(line -> {
            String[] split = line.split(",");
            Integer id = Integer.parseInt(split[0]);
            String username = split[1];
            String password = split[2];
            String name = split[3];
            Integer age = Integer.parseInt(split[4]);
            LocalDateTime updateTime = LocalDateTime.parse(split[5], DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
            return new User(id, username, password, name, age, updateTime);
        }).toList();
        // 3、返回json数据
        return userList;
    }
}
```



****

小结

![image-20260514185934361](Images/image-20260514185934361.png)



# Http协议

## 1.概述

HTTP（Hyper Text Transfer Protocol），超文本传输协议，规定了浏览器和服务器之间数据传输的规则

这里的规则指的是：客户端与服务端进行数据交互的数据格式

浏览器发送给服务器的请求数据 和 服务器发送给浏览器的响应数据 这些数据格式都在HTTP协议中规定了

![image-20260513161333074](Images/image-20260513161333074.png)

****

HTTP特点

1. 基于TCP协议：
   1. 面向连接，安全
2. 基于请求-相应模型的：
   1. 一次请求对应一次相应
3. HTTP协议是无状态的协议：
   1. 无状态：指的是每一次请求和响应都是互相独立的
   2. 对于事务处理没有记忆能力。
   3. 每次请求-响应都是独立的
   4. 缺点：多次请求间不能共享数据
   5. 优点：速度快（因为后一次请求的数据不会携带上一次的请求数据）





## 2.HTTP-请求协议

### 请求数据格式

请求数据是由三个部份组成的

- 请求行
  - 请求数据第一行（请求方式、资源路径、协议）
  - Get请求方式可以携带对应的请求参数
- 请求头
  - 第二行开始，格式为 key:value形式
  - 常见的请求头含义如下图所示
  - ![image-20260513173441977](Images/image-20260513173441977.png)
- 请求体
  - POST请求独有
  - 请求体和请求头之间有一个空行隔开
  - 对于POST这一类的请求来说，它的请求参数是在请求体当中传递到服务端到
- 所以能看出来，在form表单当中，两种提交方式get和post是有区别的
  - get的请求参数
    - 是在URL后面提交到服务器端的，而且URL后面所提交到服务器端到这一步数据是有大小限制的
  - post的请求参数
    - 在请求体中，post请求大小是没有限制的



![image-20260513173632026](Images/image-20260513173632026.png)



### 请求数据获取

服务器端又是如何获取传递过来的请求数据？

Web服务器（Tomcat）对HTTP协议的请求数据进行解析，并进行了封装(HttpServletRequest)，在调用Controller方法的时候传递给了该方法。这样就让程序员不必之间对协议进行操作，让Web开发更加便捷

也就是Tomcat已经对请求行、请求头、请求体这些都一一解析并封装到一个HttpServletRequest对象中了。

当我们调用Controller方法的时候会自动将这个hsr对象自动的传递给这个方法

![image-20260513200321804](Images/image-20260513200321804.png)



#### 常用方法

统一通过HttpServletRequest 对象获取

- `String getMethod()`
  - 获取请求方式
- `String getRequestURL()`
  - 获取请求URL地址
- `String getRequestURI()`
  - 获取请求URI地址
- `String getProtocol()`
  - 获取请求协议
- `String getParameter()`
  - 获取请求参数
- `String getHeader()`
  - 获取请求头



示例代码以及结果

```java
package com.company;

import jakarta.servlet.http.HttpServletRequest;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class RequestController {

    @RequestMapping("/request")
    public String request(HttpServletRequest request){
        // 1、获取请求方式
        String method = request.getMethod();
        System.out.println("请求方式："+method);

        // 2、获取请求URL地址
        StringBuffer url = request.getRequestURL();
        System.out.println("请求URL地址："+url);
        // 获取URI地址
        String uri = request.getRequestURI();
        System.out.println("请求URI地址："+uri);

        // 3、获取请求协议
        String protocol = request.getProtocol();
        System.out.println("请求协议：" + protocol);

        // 4、获取请求参数
        String name = request.getParameter("name");
        System.out.println("请求参数name："+name);
        // 如果获取多个参数
        String age = request.getParameter("age");
        System.out.println("请求参数age：" + age);

        // 5、获取请求头 - Accept
        String accept = request.getHeader("Accept");
        System.out.println("Accept：" + accept);

        return "OK";
    }
}
```



![image-20260513195821965](Images/image-20260513195821965.png)



## 3.HTTP-响应协议

### 响应数据格式

和请求数据格式一样也也有三个部分

- 响应行
  - 响应数据第一行（协议、状态码、描述）
  - 有五类状态码，如下图所示
  - ![image-20260513201751568](Images/image-20260513201751568.png)
  - 常见的状态码（200、404、500最为常见需要记忆）
  - ![image-20260513201842048](Images/image-20260513201842048.png)
  - 状态码大全网址：`https://cloud.tencent.com/developer/chapter/13553 `
- 响应头
  - 第二行开始，格式为key:value形式
  - 各响应头代表的意思
  - ![image-20260513202059731](Images/image-20260513202059731.png)
- 响应体
  - 响应体和响应头之间<span style="color:red;">也</span>有一个空行隔开
  - 最后一部分，存放响应数据

![image-20260513200752560](Images/image-20260513200752560.png)







### 响应数据设置

Web服务器对HTTP协议的响应数据<span style="color:red;">也</span>进行了封装(HttpServletResponse)，并在调用Controller方法的时候传递给了该方法。

程序员也就不必之间对协议进行操作，让Web开发更加便捷

![image-20260514104934064](Images/image-20260514104934064.png)



#### 基于HttpServletResponse封装

示例代码

```java
package com.company;

import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.IOException;

@RestController
public class ResponseController {

    /*
    * 方式一：基于HttpServletResponse
    * */
    @RequestMapping("/response")
    public void response1(HttpServletResponse response) throws IOException {
        // 1、设置状态码
        /*
        * 但一般情况下，除非是特殊需求否则我们不会主动设置状态码和响应头
        * 因为服务端请求处理完毕之后会自动对设置
        * */
        response.setStatus(HttpServletResponse.SC_OK);
        // 2、设置响应头
        response.setHeader("name", "zy");
        // 3、设置响应体
        // 响应体需要通过IO流来，以流的形式将数据响应给前端
        response.getWriter().write("<h1>hello zy ~</h1>");
    }
}
```



#### 基于ResponseEntity封装

示例代码

```java
package com.company;

import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.IOException;

@RestController
public class ResponseController {
    /*
    * 方式二：基于Spring提供的ResponseEntity<T>
    * */
    @RequestMapping("/response2")
    public ResponseEntity<String> response2(){
        return ResponseEntity
                .status(401)
                .header("name", "Xxx")
                .body("<h1>hello Xxx ~</h1>");
    }
}
```



注意：<span style="color:red;">响应状态码和响应头如果没有特殊要求，通常不手动设定</span>。服务器会根据请求处理的逻辑，自动设置响应状态码和响应头。





# 分层解耦



回过头看SpringBoot案例的代码

可以发现我们把所有的代码都写在了一个方法当中，包括里面数据加载数据读取的代码、逻辑处理的代码以及接收请求想要数据的代码

这样做功能能实现，但是会存在一些问题，比如：

​	这个代码的复用性和可扩展性比较差：想要复用代码中的某一段逻辑，之前写的代码是无法做到的

​	维护性差：如果项目中所有的代码都像之前那样写，代码就会变得难以维护



使用分层解耦就能解决这个问题



## 1.三层架构

### 1.1 引入

查看之前缩写的代码，能够发现有三部份：数据访问、逻辑处理、接收请求和响应数据

![image-20260515095210307](Images/image-20260515095210307.png)

而我们在进行软件设计以及软件开发的过程中，我们需要尽量让每一个接口，每一个类以及每一个方法，它的职责尽量单一

也就是一个接口或一个类或一个方法，它进来只做一件事情，只管一块功能，也就是所谓的<span style="color:red;">单一职责原则</span>。

这样就使得我们所定义的这个接口类以及方法，它的复杂度更低，可读性更强，扩展性也会更好，也就更利于项目的后期维护。

所以基于此，在Web开发当中才有了三层架构



### 1.2 三层架构

三层架构分别是：

​	Controller

​	Service

​	Dao：数据有时候会来源于数据库，有时候来源于网络，所以通常情况下会为Dao的多种实现提供一个统一的接口，在接口当中来定一套统一的规范。

​		然后其下面可以允许不同的实现

​		也就是所谓的面向接口编程（也可以为Service提供一个统一的接口）

​	关于Dao层，还可以写成Mapper层。

​		Mapper是在运用了MyBatis中项目的叫法。

![image-20260515100036135](Images/image-20260515100036135.png)

#### 改造SpringBootWeb案例代码

Dao

```java
package com.company.dao;

import java.util.List;

public interface UserDao {
    public List<String> findAll();
}
```

```java
package com.company.dao.impl;

import cn.hutool.core.io.IoUtil;
import com.company.dao.UserDao;

import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

public class UserDaoImpl implements UserDao {
    @Override
    public List<String> findAll() {
        // 1、从本地文件中获取用户信息
        // 使用类加载器，通过类路径来获取资源文件
        InputStream is = this.getClass().getClassLoader().getResourceAsStream("user.txt");
        ArrayList<String> lines = IoUtil.readLines(is, StandardCharsets.UTF_8, new ArrayList<>());
        return lines;
    }
}
```



Service

```java
package com.company.service;

import com.company.pojo.User;

import java.util.List;

public interface UserService {
    public List<User> findAll();
}
```

```java
package com.company.service.impl;

import com.company.dao.UserDao;
import com.company.dao.impl.UserDaoImpl;
import com.company.pojo.User;
import com.company.service.UserService;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.List;

public class UserServiceImpl implements UserService {

    private UserDao userDao = new UserDaoImpl();

    @Override
    public List<User> findAll() {
        // 1、调用Dao层获取数据
        List<String> lines = userDao.findAll();
        // 2、解析用户信息，并打包整理为list集合
        List<User> userList = lines.stream().map(line -> {
            String[] split = line.split(",");
            Integer id = Integer.parseInt(split[0]);
            String username = split[1];
            String password = split[2];
            String name = split[3];
            Integer age = Integer.parseInt(split[4]);
            LocalDateTime updateTime = LocalDateTime.parse(split[5], DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
            return new User(id, username, password, name, age, updateTime);
        }).toList(); // toList是jdk16以后才提出来的，否则就要用终端方法collect

        return userList;
    }
}
```



Controller

```java
package com.company.controller;

import com.company.pojo.User;
import com.company.service.UserService;
import com.company.service.impl.UserServiceImpl;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class UserController {

    private UserService userService = new UserServiceImpl();

    @RequestMapping("/list")
    public List<User> list() {

        // 1、调用service层获取处理后的数据
        List<User> userList = userService.findAll();

        // 3、返回json数据
        return userList;
    }
}
```





#### 小结

![image-20260515110449971](Images/image-20260515110449971.png)



## 2.分层解耦

### 2.1 耦合和内聚

- 耦合
  - 衡量软件中各个层/各个模块的依赖关联程度
  - 依赖关联程度越高，耦合度越高
    - 如![image-20260515152126278](Images/image-20260515152126278.png)
    - 当业务逻辑代码发生改变：new UserServiceImpl() -> new UserServiceImpl2()就需要改变controller层的代码，这就是controller层和service层的耦合。service层和dao层也一样，也是service层和dao层的耦合
  - 所以耦合也就是模块与模块 或者是 层与层之间的依赖关联程度
- 内聚
  - 软件中各个功能模块内部的功能联系
    - 如：之前编写的UserService是用户信息操作的service，仅会处理用户相关的逻辑。非用户相关的逻辑并不会定义在这个类(UserService)中，此时我们就称这个类**内聚程度**比较高，叫高内聚
- 软件设计原则
  - <span style="color:red;">高内聚，低耦合</span>
    - 高内聚：模块内部的功能联系越紧密越好
    - 低耦合：层与层之间或者是模块与模块之间要尽可能的降低耦合，最好是能够做到接触耦合，也就是<span style="color:red;">解耦</span>。
    - 如果解耦了：那么此时service层的业务代码变动是不会影响controller层（也就是完全不需要改变controller层），同样的dao层的代码变动也不会影响service层（也就是完全不需要改变service层）



### 2.2 解耦

#### 2.2.1 解耦思路的引入

那么，在改造的代码中，如何进行解耦？（因为此时层与层之间还是有耦合的）



首先提供一个容器，容器可以用来存放对象

比如现在想用的是UserServiceImpl这个实现类产生的对象，那此时就可以将这个实现类产生的对象交给容器管理

此时容器内就会有UserServiceImpl这个实现类产生的对象

![image-20260515154810545](Images/image-20260515154810545.png)

接下来controller程序在运行的时候需要用到UserService类型的对象

此时就可以从容器中查找这个对象，让容器给我们的应用程序来提供这个类型的对象

容器中已经有一个实现了UserService接口的实现类UserServiceImpl的对象，那么controller程序在运行的时候，容器就会为其提供这个类型的对象

最终就会调用userService增对象当中的list方法来查询用户信息

![image-20260515155312144](Images/image-20260515155312144.png)

****

如果此时想切换一个实现类，换成UserServiceImpl2这个实现类

那么就把UserServiceImpl2这个实现类产生的对象交给容器管理，得到一个2号对象

接下来应用程序在运行的时候，依然需要依赖于容器给它提供这个类型的对象。

当程序运行需要UserService类型的对象的时候，2号对象也是实现了UserService接口的实现类UserServiceImpl2的对象，容器就会提供这个2号对象给controller程序

![image-20260515155721570](Images/image-20260515155721570.png)



这样下来，即使我们service层实现类的类名已经发生了变化（或者说切换了一个实现类），对于controller层来说是完全无感的，controller层不用动任何代码

这样就完成了层与层之间的解耦。（这就是解除耦合的思路）



但是新的问题也出现了

1、如何将这个类产生的对象来交给容器管理？

2、容器怎么样才能为程序在运行时提供其所依赖的对象

这里也就涉及到了Spring当中两个非常重要的概念：<span style="color:red">控制反转、依赖注入</span>。



#### 2.2.2 控制反转和依赖注入的介绍

- 控制反转：简称IOC
  - 是Spring框架的第一大核心
  - 对象的创建控制器由程序自身转移到外部（容器），这种思想称为：控制反转
    - 这个容器称为：IOC容器，也称之为Spring容器
- 依赖注入：简称DI
  - 容器为应用程序提供运行时所依赖的资源
- Bean对象
  - IOC容器中创建、管理的对象

![image-20260515160338838](Images/image-20260515160338838.png)



我们通过Spring当中提供的IOC控制反转和DI依赖注入，就可以完成三层架构当中层与层之间的解耦



### 小结

![image-20260515160946166](Images/image-20260515160946166.png)





## 3.IOC、DI入门

核心就是两步

1. 将Dao及Service层的实现类，交给IOC容器管理
2. 为Controller及Service注入运行时所依赖的对象



第一步：

​	在Service层和Dap层的实现类上加上一个注解<span style="color:red;">@Component</span>

​	加上这个注解后，表明这个类交给了IOC容器管理，由IOC容器来负责这个对象的创建

第二步：

​	在成员变量（申明了userService和userDao）上加上一个注解<span style="color:red;">@Autowire</span>

​	加上这个注解后，代表程序在运行的时候，它会自动的从容器当中去找到这个类型的bean对象，并且赋值给成员变量

![image-20260515163839106](Images/image-20260515163839106.png)





#### 基于此对SpringBootWeb案例代码再次进行改造

UserDaoImpl

```java
package com.company.dao.impl;

import cn.hutool.core.io.IoUtil;
import com.company.dao.UserDao;
import org.springframework.stereotype.Component;

import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

@Component
public class UserDaoImpl implements UserDao {
    @Override
    public List<String> findAll() {
        // 1、从本地文件中获取用户信息
        // 使用类加载器，通过类路径来获取资源文件
        InputStream is = this.getClass().getClassLoader().getResourceAsStream("user.txt");
        ArrayList<String> lines = IoUtil.readLines(is, StandardCharsets.UTF_8, new ArrayList<>());
        return lines;
    }
}
```



UserServiceImpl

```java
package com.company.service.impl;

import com.company.dao.UserDao;
import com.company.dao.impl.UserDaoImpl;
import com.company.pojo.User;
import com.company.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.List;

@Component
public class UserServiceImpl implements UserService {

    @Autowired
    private UserDao userDao;

    @Override
    public List<User> findAll() {
        // 1、调用Dao层获取数据
        List<String> lines = userDao.findAll();
        // 2、解析用户信息，并打包整理为list集合
        List<User> userList = lines.stream().map(line -> {
            String[] split = line.split(",");
            Integer id = Integer.parseInt(split[0]);
            String username = split[1];
            String password = split[2];
            String name = split[3];
            Integer age = Integer.parseInt(split[4]);
            LocalDateTime updateTime = LocalDateTime.parse(split[5], DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
            return new User(id, username, password, name, age, updateTime);
        }).toList(); // toList是jdk16以后才提出来的，否则就要用终端方法collect

        return userList;
    }
}
```



UserController

```java
package com.company.controller;

import com.company.pojo.User;
import com.company.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class UserController {

    @Autowired
    private UserService userService;

    @RequestMapping("/list")
    public List<User> list() {

        // 1、调用service层获取处理后的数据
        List<User> userList = userService.findAll();

        // 3、返回json数据
        return userList;
    }
}
```



![image-20260515164658216](Images/image-20260515164658216.png)



#### 小结

![image-20260515164803692](Images/image-20260515164803692.png)



## 4.IOC详解

### Component注解及其衍生注解-bean对象

要把某个对象交给IOC容器管理，需要在对应的类上加上如下注解之一

- `@Component`
  - 声明bean的基础注解
  - 不属于以下三类时，用此注解
    - 比如一些工具类，就不属于三层架构
- `@Controller`
  - @Component的衍生注解
  - 标注在控制层类上，用来声明controller层的bean
  - 在SpringBoot集成Web开发中，此注解只能用来声明controller层，其他层都不允许
- `@Service`
  - @Component的衍生注解
  - 标注在业务层类上，用来声明service层的bean
- `@Respository`
  - @Component的衍生注解
  - 标注在数据访问层类上（由于与mybatis整合，用的少），用来声明dao层的bean
- 声明bean的时候，可以通过注解的value属性指定bean的名字，如果没有指定，默认为类名首字母小写

![image-20260515172209717](Images/image-20260515172209717.png)

除了Component注解，其余三个注解都是基于Component注解的，底层就是对Component注解进行了一层封装

​	那为什么Spring框架当中要提供这四个注解来声明bean？

因为在web开发当中，我们讲究三层架构。为了清楚的标识这个对象或者说bean对象是属于哪一层的，所以又提供了三个衍生注解

****

把Component注解替换成相应层的注解后

此时在IOC容器当中就有很多个bean了，有控制层的、业务层的、数据访问层的

​	那么在IOC容器中，它是怎么区分每一个bean的？

在IOC容器中，每一个bean都有一个名字。

如果我们在声明这个bean的时候没有指定名字，那这个bean的名字默认就是类名的首字母小写

![image-20260515180315132](Images/image-20260515180315132.png)

当然也可以手动为bean指定名字，只需要在@Component（及其三个衍生注解）上 -> `@Respository(value="userDao")`，其中value=可以省略不写

![image-20260515180518661](Images/image-20260515180518661.png)

但是通常情况下，我们不会为bean去指定名字，直接使用默认值



### 组件扫描

加上Component及其衍生的四个注解后，还不能保证一定能够把bean对象声明处理，也不能保证一定能够将这个类交给IOC容器管理

还需要被<span style="color:red;">组件注解@ComponentScan扫描</span>。

- 前面声明bean的四大注解，要想生效，还需要被组件注解@ComponentScan扫描
  - 这里扫描的对象指的就是：@Component,@Controller,@Service,@Repository这四个注解
- 该注解虽然没有显式配置，但是实际上已经包含在了<span style="color:red;">启动类声明注解@SpringBootApplication</span>中，默认扫描的范围是<span style="color:red;">启动类所在包及其子包</span>。

![image-20260516094233482](Images/image-20260516094233482.png)



### 小结

![image-20260516094358403](Images/image-20260516094358403.png)



## 5.DI详解

### 基于@Autowired进行依赖注入的常见方式

有三种

1、属性注入

![image-20260516095418727](Images/image-20260516095418727.png)

​	优点：代码简洁、方便快速开发。提高开发效率

​	缺点：1:隐藏了类之间的依赖关系

​		controller中是依赖了service的，但是在类的结构上并没有直接去关联这个service。不像构造函数及set方法都明显关联了service

​		这种方式在类的结构层面上并没有清楚的去描述这两个类之间的依赖关系

​	     2:可能会破坏类的封装性

​		在面向对象的时候，针对一个成员变量它本身是私有的，对外提供get和set方法。

​		但是此时属性注入的方式并没有对外提供get和set方法，而是在底层中用反射为属性赋值了

​		所以从面向对象的层面来说，它是破坏了类的封装性

2、构造函数注入

![image-20260516095429047](Images/image-20260516095429047.png)

​	如果此时这个类中只存在一个构造函数，注解@Autowired可以省略

​		省略之后，在构造UserController这个类的时候，会自动的到IOC容器当中去查找UserService这个类型的bean对象，拿到之后就会赋值给成员变量this.userService

​	优点：能清晰的看到类的依赖关系，并且提高了代码的安全性（成员变量使用了final修饰）

​	缺点：代码繁琐；如果构造参数过多，可能会导致构造函数臃肿

​	注意：如果只有一个构造函数，@Autowired注解可以省略

3、setter注入

![image-20260516095440127](Images/image-20260516095440127.png)

​	使用set方法注入的时候，当构造UserController这个类的时候，会自动的调用setUserService方法，从IOC容器当中去查找UserService这个类型的bean对象，拿到之后就会赋值给成员变量this.userService

​	优点：保持了类的封装性，依赖关系更清晰

​	缺点：需要额外编写setter方法，增加了代码量

​	setter注入使用的比较少



****

那么在项目开发当中，选择哪种方式？

​	Spring官方推荐的是：使用构造函数注入

​	而在真实企业开发中，一般从两方面入手：简洁性 或者 规范性

​	如果是简洁性则选择属性注入

​	如果是规范性则选择构造函数注入



###  @Autowired注解的注意事项

- @Autowired注解，默认是按照<span style="color:red;">类型</span>进行注入的
  - 当IOC容器如果有多个相同类型的bean对象，则会直接报错
  - 此时有三种解决方案



- 解决方案
  - @Primary
    - 表示优先注入bean对象
    - ![image-20260516104130263](Images/image-20260516104130263.png)
  - @Qualifier
    - 需搭配@Autowired注解使用，在@Qualifier的value属性中，指定注入的bean名字
    - ![image-20260516104341314](Images/image-20260516104341314.png)
  - @Resource
    - 在其name属性中，指定注入的bean名字
    - ![image-20260516104422209](Images/image-20260516104422209.png)
    - 此注解是JavaEE规范提供的，非Spring框架提供



### 小结

问题2面试题常见

![image-20260516104947238](Images/image-20260516104947238.png)









# Java程序操作数据库

Java程序操作数据库的技术呢，有很多，而最为底层、最为基础的就是JDBC。

**JDBC：**（Java DataBase Connectivity），sun公司提供的一套操作关系型数据库的API（规范）。就是使用Java语言操作关系型数据库的一套API。 【是操作数据库最为基础、底层的技术】

但是使用JDBC来操作数据库，会比较繁琐，所以现在在企业项目开发中呢，一般都会使用基于JDBC的封装的高级框架，比如：Mybatis、MybatisPlus、Hibernate、SpringDataJPA。 

而目前最为主流的就是Mybatis，其次是MybatisPlus。



## JDBC

### 概要

JDBC:(Java DataBase Connectivity)，就是使用Java语言操作关系型数据库的一套API

本质

- sun公司官方定义的一套操作所有关系型数据库的规范，即接口。
- 各个数据库厂商去实现这套接口，提供数据库<span style="color:red;">驱动jar包</span>。
- 我们可以使用这套接口（JDBC）编程，真正执行的代码是驱动jar包中的实现类。

![image-20260520100641002](Images/image-20260520100641002.png)



MySQL的JDBC Maven坐标

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.0.33</version>
</dependency>
```



### JDBC-增删改

需求：基于JDBC程序，执行update语句（update user set age=25 where id=1）

步骤：

1、准备工作：创建一个maven项目，引入依赖；并准备数据库表user

2、代码实现：编写JDBC程序，操作数据库

​	1.注册驱动

​	2.获取数据库连接

​	3.获取SQL语句执行对象

​	4.执行SQL

​	5.释放资源



```java
package com.company.demo;

import org.junit.jupiter.api.Test;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

public class JdbcTest {

    @Test
    public void test() throws Exception {
        // 1、注册驱动
        Class.forName("com.mysql.cj.jdbc.Driver");
        // 2、获取数据库连接
        String url = "jdbc:mysql://localhost:3306/web01";
        String username = "root";
        String password = "lnx_pwd_122@1826";
        Connection conn = DriverManager.getConnection(url, username, password);
        // 3、获取SQL语句执行对象
        Statement statement = conn.createStatement();
        // 4、执行SQL
        int i = statement.executeUpdate("update user set age = 25 where id = 1");
        System.out.println("SQL执行完毕，影响的记录数为："+i);
        // 5、释放资源
        statement.close();
        conn.close();
    }
}
```





小结

![image-20260520114552840](Images/image-20260520114552840.png)



### JDBC-查询

需求：基于JDBC执行如下select语句，将查询结果封装到User对象中

SQL:select * from user where username = 'daqiao' and password = '123456'



#### 结果集对象

ResultSet rs = statement.executeQuery()

该结果集对象实际上有个光标

![image-20260520144046707](Images/image-20260520144046707.png)

调用了next()方法就会往下移动一行，并判断是否是有效行。

****

常用方法

- next()
  - 将光标从当前位置向前移动一行，并判断当前行是否为有效行，返回值为boolean
  - true：有效行，当前行有数据
  - false：无效行，当前行没有数据
- getXxx(...)
  - 获取数据，可以根据列的编号获取，也可以根据列名获取（推荐）





代码实现

User

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Integer id;
    private String username;
    private String password;
    private String name;
    private Integer age;
}
```





Test

```java
  public void testSelect() throws Exception{
      String url = "jdbc:mysql://localhost:3306/web01";
      String username = "root";
      String password = "lnx_pwd_122@1826";

      Connection conn = null;
      PreparedStatement stmt = null;
      ResultSet rs = null;

      try {
          // 1、注册驱动
          Class.forName("com.mysql.cj.jdbc.Driver");
          // 2、获取数据库连接
          conn = DriverManager.getConnection(url, username, password);
          // 3、获取SQL语句执行对象
          String sql = "SELECT id, username, password, name, age FROM user WHERE username = ? AND password = ?";
          // 4、执行SQL
          stmt = conn.prepareStatement(sql);
          stmt.setString(1, "daqiao");
          stmt.setString(2, "123456");
          rs = stmt.executeQuery();

          while (rs.next()){
              User user = new User(
                rs.getInt("id"),
                rs.getString("username"),
                rs.getString("password"),
                rs.getString("name"),
                rs.getInt("age")
              );
              System.out.println(user);
          }

      } catch (ClassNotFoundException e) {

      } catch (SQLException e) {
          throw new RuntimeException(e);
      } finally {
          // 5、释放资源
          rs.close();
          stmt.close();
          conn.close();
      }
  }
```





#### 小结

![image-20260520150821220](Images/image-20260520150821220.png)



### 预编译SQL

在编写SQL语句的时候，有两种风格

- 静态SQL（参数硬编码）

```java
conn.prepareStatement("SELECT * FROM user WHERE username = 'daqiao' AND password = '123456'");
ResultSet resultSet = pstmt.executeQuery();
```

这种呢，就是参数值，直接拼接在SQL语句中，参数值是写死的。



- 预编译SQL（参数动态传递）

```java
conn.prepareStatement("SELECT * FROM user WHERE username = ? AND password = ?");
pstmt.setString(1, "daqiao");
pstmt.setString(2, "123456");
ResultSet resultSet = pstmt.executeQuery();
```

这种呢，并未将参数值在SQL语句中写死，而是使用 ？ 进行占位，然后再指定每一个占位符对应的值是多少，而最终在执行SQL语句的时候，程序会将SQL语句（SELECT * FROM user WHERE username = ? AND password = ?），以及参数值（"daqiao", "123456"）都发送给数据库，然后在执行的时候，会使用参数值，将？占位符替换掉。



预编译SQL也是项目开发中推荐使用的SQL语句，主要的作用有两个

- 防止SQL注入
- 性能更高



#### SQL注入

通过控制输入来修改事先定义好的SQL语句，以达到执行代码对服务器进行攻击的方法

SQL注入最典型的场景，就是用户登录功能

如下图所示

![image-20260520153427854](Images/image-20260520153427854.png)

登录本质是一个查询语句，只需要结果>0，就能登录成功。

第二条SQL语句，输入的用户名：`sjdkjkdjfks`，密码是：`' or '1'='1'`。

此时就能把第一条正常的登录SQL语句改变原有的含义了，此时就完成了SQL注入

而如果采用预编译SQL，那么就能解决这个问题，



****



性能为什么会更高？

如下图是MySQL中执行一条SQL语句的步骤

![image-20260520154257382](Images/image-20260520154257382.png)

而编译后的SQL会被缓存到内存中，当有下一条SQL语句需要执行的时候，会先在内存查找是否有相同的SQL，如果有则直接执行

![image-20260520154341162](Images/image-20260520154341162.png)

如果采用的静态SQL，会因为参数的不同，需要数据库进行语法检查、优化、编译3次，因为SQL语句不同

而如果采用的是预编译SQL，参数是有问号占位符占位的。那么语法检查、优化、编译只需要一次，因为三次SQL都是相同的，在执行的时候再把传递的参数把问号替换掉就可以了

![image-20260520154714540](Images/image-20260520154714540.png)





小结

![image-20260520155048503](Images/image-20260520155048503.png)

- JDBC程序执行DML语句：int rowsUpdated = pstmt.executeUpdate(); //返回值是影响的记录数
- JDBC程序执行DQL语句：ResultSet resultSet = pstmt.executeQuery(); //返回值是查询结果集





## MyBatis

### 概要

MyBatis是一款优秀的<span style="color:red;">持久层</span>框架，用于<span style="color:red;">简化JDBC的开发</span>。

![image-20260520155648796](Images/image-20260520155648796.png)

- 框架：是一个半成品软件，是一套可重用的、通用的、软件基础代码模型。在框架的基础上进行软件开发更加高效、规范、通用、可拓展。



MyBatis相比于JDBC简化了多少？

![image-20260520155852761](Images/image-20260520155852761.png)



MyBatis免除了几乎所有的JDBC代码以及设置参数和获取结果集的工作





### 入门程序

准备工作

​	创建SpringBoot工程、引入MyBatis相关依赖

​	准备数据库表user、实体类User

​	配置MyBatis（在application.properties中配置数据库连接信息）

编写MyBatis程序

​	编写MyBatis的持久层接口，定义SQL（<span style="color:red;">注解</span>/XML）



MyBatis的持久层接口命名规范为XxxMapper，也称为Mapper接口

****

#### 代码实现

配置MyBatis

properties

这个配置是固定的开头：`spring.datasource.xxx`

```properties
spring.application.name=springboot-mybatis-quickstart

#数据库访问的url地址
spring.datasource.url=jdbc:mysql://localhost:3306/web01
#数据库驱动类类名
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
#访问数据库-用户名
spring.datasource.username=root
#访问数据库-密码
spring.datasource.password=lnx_pwd_122@1826

```



User

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Integer id;
    private String username;
    private String password;
    private String name;
    private Integer age;
}
```



UserMapper

```java
package com.company.mapper;

import com.company.pojo.User;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

/*
*  应用程序在运行时，会自动的为该接口创建一个实现类对象（代理对象），并且会自动将该实现类对象存入IOC容器 - bean
* */
@Mapper
public interface UserMapper {

    @Select("select * from user")
    public List<User> findAll();
}
```



UserTest

```java
package com.company;

import com.company.mapper.UserMapper;
import com.company.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.List;

/*
* SpringBoot单元测试的注解 - 当前测试类中测试方法运行时，会启动SpringBoot项目。
* 而一旦启动了SpringBoot项目，那么IOC容器就会创建好，此时要测试IOC容器当中的哪个bean直接注入该bean就可以了
 * */
@SpringBootTest
class SpringbootMybatisQuickstartApplicationTests {

    @Autowired
    private UserMapper userMapper;

    @Test
    public void test(){
        List<User> userList = userMapper.findAll();

        userList.forEach(System.out::println);
    }

}
```



#### 新增的注解

- `@Mapper`
  - 表示是mybatis中的Mapper接口
  - 程序运行时，框架会自动生成接口的实现类对象(代理对象)，并交给Spring的IOC容器管理
- `@Select`
  - 代表的就是select查询，用于书写select查询语句
  - 同样的，也会有增加、修改、删除的注解，分别是@Insert,@Update,@Delete
- `@SpringBootTest`
  - SpringBoot单元测试的注解 - 当前测试类中测试方法运行时，会启动SpringBoot项目。
  - 而一旦启动了SpringBoot项目，那么IOC容器就会创建好，此时要测试IOC容器当中的哪个bean直接注入该bean就可以了



****

#### 小结

![image-20260520165156814](Images/image-20260520165156814.png)





### 注解开发-辅助配置

MyBatis应用程序开发时所涉及的一些辅助配置，这些辅助配置可以提高开发效率

- 配置SQL提示
  - 默认在MyBatis中配置的SQL语句时不识别的。可以做如下配置
  - ![image-20260520171344977](Images/image-20260520171344977.png)
  - 配置完成后，SQL语句中的关键字有提示了，但可能还存在不识别表名（列名）的情况
    - 产生的原因：idea和数据库没有建立连接，不识别表信息
    - 解决方案：在idea中国呢配置MySQL数据库连接
  - ![image-20260520171625588](Images/image-20260520171625588.png)
- 该配置的目的，<span style="color:red;">仅仅是为了在编写SQL语句时，有语法提示（写错了会报错），不会影响运行，即使不配置也是可以的</span>。



- 配置MyBatis的日志输出

  - 默认情况下，在MyBatis中，SQL语句执行时，我们病看不到SQL语句到执行日志

  - ```properties
    #mybatis的配置
    mybatis.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
    ```

  - 



### MyBatis VS JDBC

JDBC的缺点

- url、username、password 等相关参数全部硬编码在java代码中。
- 查询结果的解析、封装比较繁琐。
- 每一次操作数据库之前，先获取连接，操作完毕之后，关闭连接。 频繁的获取连接、释放连接造成资源浪费。



分析了JDBC的缺点之后，我们再来看一下在mybatis中，是如何解决这些问题的：

- 数据库连接四要素(驱动、链接、用户名、密码)，都配置在springboot默认的配置文件 application.properties中
- 查询结果的解析及封装，由mybatis自动完成映射封装，我们无需关注
- 在mybatis中使用了数据库连接池技术，从而避免了频繁的创建连接、销毁连接而带来的资源浪费。
  - 连接池中就有很多的连接，当需要执行SQL的时候就拿一个连接出来用，用完不会关闭，而是放回连接池，能够复用



![image-20260520184617776](Images/image-20260520184617776.png)



所以：使用SpringBoot+Mybatis的方式操作数据库，能够提升开发效率、降低资源浪费



### 数据库连接池

#### 概要

- 数据库连接池是个容器，负责分配、管理数据库连接(Connection)
- 它允许应用程序重复使用一个现有的数据库连接，而不是再建立一个
- 释放空间时间超过最大空闲时间的连接，来避免因为没有释放连接而引起的数据库连接遗漏
  - 连接遗漏：指的是数据库连接池当中的连接越用越少
- 优势
  - 资源重用
  - 提升系统响应速度
  - 避免数据库连接遗漏



#### 实现--Druid

sun公司提供有一个标准的数据库连接池的接口：DataSource

- 官方sun公司提供数据库连接池的接口，由第三方组织实现此接口
- 功能：获取链接
  - `public Connection getConnection() throws SQLException;`



![image-20260520200432044](Images/image-20260520200432044.png)



Hikari（追光者）连接池是SpringBoot里默认的

另一个常用的连接池是阿里巴巴开源的Druid（德鲁伊）连接池

- Druid
  - Druid连接池是阿里巴巴开源的数据库连接池项目
  - 功能强大，性能优秀，是Java语言最好的数据库连接池之一
  - 比Hikari性能更优越



Druid

maven坐标

```xml
<!-- Source: https://mvnrepository.com/artifact/com.alibaba/druid-spring-boot-starter -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-starter</artifactId>
    <version>1.2.28</version>
    <!-- <scope>runtime</scope> -->
</dependency>
```



配置文件

```properties
# 正确的Druid配置方式（Spring Boot 3.x + Druid 1.2.28）
spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
# mysql8.0需要加时区
spring.datasource.url=jdbc:mysql://localhost:3306/web01?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=lnx_pwd_122@1826

# Druid特定配置（如果需要）
spring.datasource.druid.initial-size=5
spring.datasource.druid.max-active=20
spring.datasource.druid.min-idle=5
spring.datasource.druid.max-wait=60000
```



```yml
spring:
  datasource:
    druid:
      url: jdbc:mysql://localhost:3306/your_database?serverTimezone=Asia/Shanghai
      username: root
      password: your_password
      driver-class-name: com.mysql.cj.jdbc.Driver
      
      # 连接池配置（生产环境建议值）
      initial-size: 5
      min-idle: 5
      max-active: 20
      max-wait: 60000
      
      # 开启监控页面
      stat-view-servlet:
        enabled: true
        login-username: admin
        login-password: admin
```





### 特殊字符转义

| 原始 SQL 符号 | XML 转义字符 | 含义     |
| :------------ | :----------- | :------- |
| `>`           | `&gt;`       | 大于号   |
| `<`           | `&lt;`       | 小于号   |
| `>=`          | `&gt;=`      | 大于等于 |
| `<=`          | `&lt;=`      | 小于等于 |
| `&`           | `&amp;`      | 和号     |
| `"`           | `&quot;`     | 双引号   |
| `'`           | `&apos;`     | 单引号   |



### 占位符

MyBatis中有两个符号

- `#{..}`：占位符

  - 执行时，会讲#{..}替换为?，生成预编译SQL
  - 使用场景
    - 参数值传递
  - 安全、性能高（推荐）

- `${..}：拼接符`

  - 直接将参数拼接在SQL语句中，存在SQL注入问题

  - 使用场景，一般只有如下一个

    - 表名、字段名动态设置时使用

    - ```java
      @Select("SELECT id,name,score FROM %{tableName} ORDER BY %{sortField}")
      ```

  - 不安全、性能低

****

- `#{}`：是<span style="color:red;">占位符语法</span>

- `#{id}`：是<span style="color:red;">占位符</span>。其中id是占位符的<span style="color:red;">参数名</span>

- 当只有一个（基本类型/包装类型/String）参数时

  - MyBatis会直接使用这个参数值，忽略参数名

- 而当不止一个参数时，即两个或两个以上时，参数名不可以随意写了

  - 当方法有多个参数时，（默认情况下，定义接口方法时，接口方法的形参无论单个还是多个，编译成字节码文件的时候，参数名是不编译的不保留，只保留参数类型）

    - MyBatis会把这些参数封装一个Map，默认的key是：

    - arg0,arg1,arg2..

    - param1,param2,param3..

    - ```java
      // 可以运行，但可读性极差
      @Update("update user set name = #{arg1} where id = #{arg0}")
      @Update("update user set name = #{param2} where id = #{param1}")
      public void updateUser(Integer id, String name);
      ```

    - 

  - 但是正确的做法应该是使用`@Param`注解

    - ```java
      import org.apache.ibatis.annotations.Param;
      
      // 推荐写法：清晰明了，不会出错
      @Update("update user set name = #{name} where id = #{id}")
      public void updateUser(
          @Param("id") Integer id, 
          @Param("name") String name
      );
      ```

      - 关于@Param注解的一个注意事项：基于<span style="color:red;">官方骨架创建的SpringBoot项目</span>中，接口编译时会保留方法形参名，那么<span style="color:red;">此时@Param注解就可以省略[@{形参名}]</span>
      - 原因可以通过查看源码得知
      - ![image-20260521141214301](Images/image-20260521141214301.png)
      - 

- 当参数是一个Java对象时，`#{}`里的名字必须是<span style="color:red;">对象的属性名</span>，也不能随意写

  - ```java
    // User类有id、name、age三个属性
    @Insert("insert into user(id, name, age) values(#{id}, #{name}, #{age})")
    public void insertUser(User user);
    ```

  - 



### 增删改

删除--delete

<span style="color:red;">单个参数占位符情况 -- 单参数</span>

需求：根据ID删除用户信息

SQL: delete from user where id = 5;

MyBatis中同样不能把参数写死，需要写预编译SQL。

实现的方式就是：把SQL参数用方法的参数传递过来，如下图所示：

![image-20260521100032580](Images/image-20260521100032580.png)

增删改这类SQL实际上是有返回值的，返回值是执行完毕影响的记录数

![image-20260521105635714](Images/image-20260521105635714.png)



代码实现

UserMapper

```java
package com.company.mapper;

import com.company.pojo.User;
import org.apache.ibatis.annotations.Delete;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

/*
*  应用程序在运行时，会自动的为该接口创建一个实现类对象（代理对象），并且会自动将该实现类对象存入IOC容器 - bean
* */
@Mapper
public interface UserMapper {
    @Delete("delete from user where id = #{id}")
    public Integer deleteById(Integer id);
}
```



Test

```java
  @Test
  public void testDeleteById() {
      Integer i = userMapper.deleteById(5);
      System.out.println("执行完毕后影响的记录数：" + i);
  }
```





小结

![image-20260521110925355](Images/image-20260521110925355.png)

****

新增--insert

<span style="color:red;">单个参数占位符 -- 对象</span>

需求：添加一个用户

SQL：insert into user(username, password, name, age) values('zhouyu', '123456', '周瑜', 20)

![image-20260521111913435](Images/image-20260521111913435.png)

代码实现

UserMapper

```java
import com.company.pojo.User;

@Insert("insert into user(username, password, name, age) values (#{username},#{password},#{name},#{age})")
public Integer insertByUser(User user);
```



Test

这里因为只用到了除id外的四个参数，所以id可以随便填，这里填的是null

```java
@Test
public void testInsert(){
    Integer i = userMapper.insertByUser(new User(null,"zhouyu", "123456", "周瑜", 20));
    System.out.println("执行完毕后影响的记录数：" + i);
}
```





****

修改--update

<span style="color:red;">多个参数占位符 -- 注解@Param</span>

需求：根据ID更新用户信息

SQL：update user set username = 'longni', password = '789456', name = '隆妮', age = 19 where id = 1;



代码实现

UserMapper

```java
@Update("update user set username = #{username}, password = #{password}, name = #{name}, age = #{age} where id = #{id}")
public Integer update(@Param("id") Integer id, @Param("username") String username, @Param("password") String password, @Param("name") String name, @Param("age") Integer age);
```



Test

```java
@Test
public void testUpdate(){
    Integer i = userMapper.update(1, "longni", "789456", "隆妮", 19);
    System.out.println("执行完毕后影响的记录数：" + i);
}
```





### 查询

需求：根据用户名和密码查询用户信息

SQL：select * from user where username = 'zhouyu' and password = '123456';



代码实现

UserMapper

```java
@Select("select id, username, password, name, age from user where username = #{username} and password = #{password}")
public List<User> findSingle(@Param("username") String username, @Param("password") String password);
```



Test

```java
@Test
public void testSelect(){
    List<User> userList = userMapper.findSingle("zhouyu", "123456");
    userList.forEach(System.out::println);
}
```





### XML映射配置

- 在MyBatis中，既可以通过注解配置SQL语句，也可以通过XML配置文件配置SQL语句
- 默认规则
  - XML映射文件的名称与Mapper接口名称一直，并且将XML映射文件和Mapper接口放置在相同包下（<span style="color:red;">同包同名</span>）
  - XML映射文件的namespace属性为Mapper接口全限定名一致
  - XML映射文件中sql语句的id与Mapper接口中的方法名一致，并保持返回类型一致



对于MyBatis的XML文件其实有个头信息`<!DOCTYPE mapper~~`的，但是是固定的，可以从官网中查看到

如下所示，就是基本结构

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="">
    
</mapper>
```

讲解

![image-20260521150446839](Images/image-20260521150446839.png)

代码示例：

UserMapper.java

```java
@Mapper
public interface UserMapper {
    //@Select("select id, username, password, name, age from user")
    public List<User> findAll();
}
```



UserMapper.xml

查询就用select标签

添加就用insert标签，其他同理

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.UserMapper">
<!--    resultType：查询返回到单条记录所封装的类型-->
    <select id="findAll" resultType="com.company.pojo.User">
        select id, username, password, name, age from user
    </select>
</mapper>
```



#### 如何选择

在MyBatis开发中，使用注解开发还是XML开发？

​	使用MyBatis的注解，主要是来完成一些简单的增删改查功能

​	如果要实现复杂的SQL功能，建议使用XML来配置映射语句



官方解释：

​	使用注解来映射简单语句会使代码显得更加简洁，但对于稍微复杂一点的语句，Java 注解不仅力不从心，还会让你本就复杂的 SQL 语句更加混乱不堪。 因此，如果你需要做一些很复杂的操作，最好用 XML 来映射语句。

​	选择何种方式来配置映射，以及认为是否应该要统一映射语句定义的形式，完全取决于你和你的团队。 换句话说，永远不要拘泥于一种方式，你可以很轻松的在基于注解和 XML 的语句映射方式间自由移植和切换。





### XML开发-辅助配置

- 自定义配置XML映射文件的位置

  - 在application.properties中配置

  - ```properties
    # 指定XML映射配置文件的位置
    mybatis.mapper-locations=classpath:com/company/mapper/*.xml
    ```

- MyBatisX插件，idea中的。





# SpringBoot配置文件

前面我们一直使用springboot项目创建完毕后自带的`application.properties`进行属性的配置，而如果在项目中，我们需要配置大量的属性，采用properties配置文件这种 `key=value` 的配置形式，就会显得配置文件的层级结构不清晰，也比较臃肿。

那么此时就可以用到yaml或者yml配置文件

## 1.配置文件格式

- SpringBoot项目提供了多种属性配置方式
  - properties
    - 配置多之后，就会显得臃肿，且结构不清晰
    - ![image-20260521154744116](Images/image-20260521154744116.png)
  - yaml
  - yml
    - 实际上和yaml一样
    - 特点：
    - ![image-20260521154830375](Images/image-20260521154830375.png)



## 2.yml配置文件

### 2.1 历史介绍

为什么会有两种扩展名？

这纯粹是**历史遗留问题**，和技术本身没有任何关系。

1. 官方标准扩展名：`.yaml`

YAML 语言的官方定义中，推荐的文件扩展名是 **`.yaml`**。

- YAML 的全称是 "YAML Ain't Markup Language"
- 官方网站和早期文档中统一使用 `.yaml` 作为扩展名

2. 民间流行扩展名：`.yml`

`.yml`的流行完全是因为**Windows 系统的历史限制**：

- 早期的 Windows 系统（DOS、Windows 95/98）有一个著名的 "8.3 文件名限制"
- 文件名最多 8 个字符，扩展名最多 3 个字符
- `.yaml`有 4 个字符，超过了 3 个字符的限制，无法在这些系统上使用

于是，社区就自发地使用了更短的 **`.yml`** 作为扩展名，这个习惯一直保留到了今天。



企业中如何选择就看企业

但是注意点：<span style="color:red;">不能在同一个项目中同时使用.yaml和.yml</span>。



### 2.2 格式

语法格式

- 数值前边必须有空格，作为分隔符
- 使用缩进表示层级关系。
  - 缩进时，不允许使用Tab键（制表符），只能用空格（idea中会自动将Tab转换为空格）
- 缩进点空格数目不重要，只要相同层级的元素左侧对其即可
- #表示注释，从这个字符一一直到行尾，都会被解析器忽略



如何在yml配置文件中定义常见的一些数据类型

![image-20260521160216603](Images/image-20260521160216603.png)



PS：<span style="color:red;">在yml格式的配置文件中，如果配置项的值时以0开头的，值需要用单引号引起来。因为以0开头在yml中表示8进制的数据</span>。





### 2.3 把properties改写成yml



```yaml
spring:
  application:
    name: springboot-mybatis-quickstart
  # 数据库连接信息
  datasource:
    type: com.alibaba.druid.pool.DruidDataSource
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/web01?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
    username: root
    password: lnx_pwd_122@1826
    # Druid连接池的特定配置
    druid:
      initial-size: 5
      max-active: 20
      min-idle: 5
      max-wait: 60000

mybatis:
  configuration:
    # 日志配置
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  # 指定XML映射配置文件的位置
  mapper-locations: classpath:com/company/mapper/*.xml
```





# 开发规范

## 1.开发模式

当前最为主流的开发模式：前后端分离

前后端开发都基于接口文档开发

![image-20260521184921705](Images/image-20260521184921705.png)



### 1.1 开发流程

![image-20260521190105600](Images/image-20260521190105600.png)



## 2.软件架构风格

Restful风格

前后端基于Restful风格的接口进行交互的

![image-20260521193205237](Images/image-20260521193205237.png)



### 2.1 Restful

<span style="color:red;">基于Rest风格所开发的功能接口也称之为Restful风格的接口</span>

- REST(Representational State Transfer)，表述性状态转换，它是一种软件架构风格

传统风格和Restful风格，url相比

![image-20260521192151526](Images/image-20260521192151526.png)

Restful风格中，以请求方式来判断是什么操作

- GET
  - 查询
- POST
  - 新增
- PUT
  - 修改
- DELETE
  - 删除

****

Rest的核心思想：<span style="color:red;">把服务器上的所有东西都看作“资源“，用HTTP协议的原生语义来操作这些资源</span>。

- 资源
  - 就是要操作的对象。比如用户、商品、订单、文章等
- 操作
  - 就是对资源的增删改查
- HTTP语义
  - GET, POST, PUT, DELETE这些HTTP方法

****

Rest的核心约定：

- 用HTTP方法表示操作意图
  - 不同的HTTP方法对应不同的数据库操作
  - ![image-20260521193910965](Images/image-20260521193910965.png)
  - 幂等性：执行一次和执行多次的效果完全相同。比如删除 id=1 的用户，执行 1 次和执行 10 次，结果都是 id=1 的用户被删除了。
  - 安全性：操作不会改变服务器上的资源状态。比如查询用户信息，不会对数据库产生任何修改。
- 用URL定位资源
  - URL 中只用名词，不用动词
  - REST 风格的 URL**永远只包含名词**，不包含动词。因为动词已经由 HTTP 方法表示了。
    - 名词使用复数形式
    - 层级关系用斜杠/表示
    - 过滤、排序、分页用查询参数：`/users?page=1&size=10&sort=id,desc`
- 用HTTP状态码表示操作结果
  - REST 风格的接口**应该使用标准的 HTTP 状态码**来表示操作的结果，而不是所有请求都返回 200，然后在响应体中用自定义的 code 表示状态
  - ![image-20260521194533963](Images/image-20260521194533963.png)
- 无状态
  - REST接口应该是无状态的
    - 服务器不应该保存客户端的任何状态信息。每个请求都必须包含处理该请求所需的全部信息
  - 服务器端没有会话（Session）
  - 客户端的身份信息应该放在请求头中（如JWT Token）
  - 每个请求都是独立的，服务器不需要知道上一个请求做了什么

****

PS：

​	1、REST是风格，是约定方式，约定不是规定，可以打破

​	2、描述功能模块通常使用复数形式（加s），表示此类资源，而非单个资源。如：users, books...





### 小结

![image-20260521193009980](Images/image-20260521193009980.png)





## 3.Apifox

![image-20260521195208230](Images/image-20260521195208230.png)

思考

- 前后端都在并行开发，后端开发完对应的接口之后，如何对接口进行请求测试？
- 前后端都在并行开发，前端开发过程中，如何获取到数据，测试页面的渲染展示？



Apifox

- Apifox是一款集成了Api文档、Api调试、Api Mock、Api测试的一体化协作平台
- 作用：接口文档管理、接口请求测试、Mock服务
  - Mock服务就是Apifox为前端提供的一个模拟url地址，访问这个模拟的url地址就会返回对应的测试数据

****

为什么要使用Apifox？

由于浏览器地址栏发起的请求，都是GET方式的请求

如果我们需要发起POST, PUT, DELETE方式的请求，就需要借助于这类工具







# 事务管理

## 1.引入

正常情况下测试，数据可以正常保存到数据库表中。

但实际项目运行的过程中，可能会因为网络等各种各样的原因，造成应用程序在运行的过程当中出现异常

​	<span style="color:red;">那如果程序出现异常，如何保证数据库当中所存储的数据的正确性</span>？

以Tlias系统新增员工信息为例：操作了两次数据库，执行了两次insert操作

第一次：保存员工的基本信息到emp表中

第二次：保存员工的工作经历到emp_expr表中

​	此时模拟程序出现异常的情况，在两次insert方法直接加入：`int i = 1/0;`，人为的制造异常

结果是：保存员工的基本信息成功了，而保存工作经历失败了

​	这是不正常的现象。

<span style="color:red;">因为这两者属于一个业务操作，如果保存员工信息成功了，保存工作经历信息失败了，就会造成数据库数据的不完整、不一致</span>。



## 2.介绍&操作

### 2.1 介绍

事务概念：

​	事务是一组操作的集合。它是一个不可分割的工作单位。

​	事务会把所有的操作作为一个整体一起向系统提交或撤销操作请求，即这些操作<span style="color:red;">要么同时成功，要么同时失败</span>。

PS：默认MySQL的事务是自动提交的，也就是说，当执行了一条DML语句，MySQL会立即隐式的提交事务

****

如何在MySQL中开启事务？

事务控制主要三步操作：

- 开启事务
  - `start transaction;`
  - `begin;`
- 提交事务
  - 执行SQL语句
- 提交事务（全部成功），与回滚事务互斥
  - `commit;`
- 回滚事务（有一个失败），与提交事务互斥
  - `rollback;`



****

### 2.2 操作

提交事务

当开启了事务，且成功执行如下两个SQL后

```sql
-- 开启事务
START TRANSACTION;

-- 1. 保存员工基本信息
insert into emp (id, username, password, name, gender, phone, job, salary, image, entry_date, dept_id, create_time, update_time)
values (39, 'Tom', '123456', '汤姆', 1, '13300001111', 1, 4000, '1.jpg', '2023-11-01', 1, now(), now());

-- 2. 保存员工的工作经历信息
insert into emp_expr(emp_id, begin, end, company, job)
values (39, '2019-01-01', '2020-01-01', '百度', '开发'),
       (39, '2020-01-10', '2022-02-01', '阿里', '架构');
```

![image-20260530193555951](Images/image-20260530193555951.png)

<span style="color:red;">都执行成功之后，但没有提交事务，此时在表中就无法查看到新增的数据，但是能通过select 语句查询出来，这是事务的隔离性的体现</span>

```sql
-- 都执行成功之后，但没有提交事务，此时在表中就无法查看到新增的数据，但是能通过select 语句查询出来，这是事务的隔离性的体现

SELECT * FROM emp;
SELECT * FROM emp_expr;

COMMIT ;
```

提交COMMIT之后

![image-20260530193738266](Images/image-20260530193738266.png)



回滚事务

当开启事务，但其中一条SQL语句执行失败

```sql
-- 开启事务
START TRANSACTION;

-- 1. 保存员工基本信息
insert into emp (id, username, password, name, gender, phone, job, salary, image, entry_date, dept_id, create_time, update_time)
values (40, 'Tom123', '123456', '汤姆123', 1, '13300001311', 1, 4000, '1.jpg', '2023-11-01', 1, now(), now());

-- 2. 保存员工的工作经历信息
insert into emp_expr(emp_id, begin, end, company, job)
values (40, '2019-01-01', '2020-01-01', '百度', '开发')
       (40, '2020-01-10', '2022-02-01', '阿里', '架构');

```

![image-20260530193838413](Images/image-20260530193838413.png)

一条失败后，查看数据库表数据以及SELECT查询语句

通过SELECT语句能够看到保存员工基本信息是成功了，工作经历的则失败了

![image-20260530194047196](Images/image-20260530194047196.png)

执行ROLLBACK之后，再使用SELECT语句查询

```sql
-- 有任意一条SQL执行失败，则需要回滚事务
ROLLBACK ;
```

![image-20260530194242393](Images/image-20260530194242393.png)

能够看到40的Tom123被撤销了

这样就保证了两张表当中数据的一致性和完整性



### 2.3 小结

![image-20260530194510903](Images/image-20260530194510903.png)





## 3.Spring事务管理（@Transactional）

Spring提供了一个注解：<span style="color:red;">@Transactional</span>（非常重要）。

作用：

​	将当前方法交给Spring进行事务管理，方法执行前，开启事务；

​	成功执行完毕，提交事务；

​	出现异常，回滚事务

位置：业务(service)层的方法上、类上、接口上

​	推荐加在方法上，因为不是所有的方法都会操作数据库且操作两次



![image-20260601105317923](Images/image-20260601105317923.png)

如果想要清晰的看到事务管理底层的日志，可以在yml中配置

![image-20260601110659741](Images/image-20260601110659741.png)

模拟异常的情况

可以看到回滚事务了

![image-20260601112425530](Images/image-20260601112425530.png)

成功的情况

![image-20260601112609530](Images/image-20260601112609530.png)



小结

![image-20260601113033000](Images/image-20260601113033000.png)





## 4.事务进阶-Transactionnal注解的属性

### rollbackFor

rollbackFor属性用于控制出现何种异常类型，回滚事务

先思考为什么需要这样的属性？

​	因为@Transactional注解：<span style="color:red;">默认出现运行时异常RuntimeException才会回滚</span>。

这里手动抛出Exception异常，但是事务并没有回滚

![image-20260601114211307](Images/image-20260601114211307.png)

那么此时就可以通过rollbackFor属性指定Exception异常：只要出现异常就回滚

使用方法：

- `@Transactionnal(rollbackFor = {Exception.class})`
  - rollbackFor属性的值是一个数组，可以指定多个异常



### propagation

事务传播行为

​	指的是当一个事务方法被另一个事务方法调用时，这个事务方法应该如何进行事务控制

propagation的取值

- REQUIRED
  - 属性的默认值
  - 需要事务，有则加入，无则创建新事务
- REQUIRES_NEW
  - 需要新事务，无论有无，总是创建新事务

- SUPPORTS
  - 支持事务，有则加入，无则在无事务状态中运行

- NOT_SUPPORTS
  - 不支持事务，在无事务状态下运行，如果当前存在已有事务，则挂起当前事务

- MANDATORY
  - 必须有事务，否则抛异常

- NEVER
  - 必须没事务，否则抛异常


![image-20260601115202391](Images/image-20260601115202391.png)

****

案例

需求：在新增员工信息时，无论成功还是失败，都要记录操作日志

步骤：

1、准备日志表emp_log、实体类EmpLog、Mapper接口EmpLogMapper

2、在新增员工时记录日志



示例代码

EmpLog

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class EmpLog {
    // id
    private Integer id;
    // 操作时间
    private LocalDateTime operateTime;
    // 详细信息
    private String info;
}
```



EmpLogMapper

```java
package com.company.mapper;

import com.company.pojo.EmpLog;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;

@Mapper
public interface EmpLogMapper {

    @Insert("INSERT INTO emp_log (operate_time, info) VALUES (#{operateTime}, #{info})")
    public void insert(EmpLog empLog);
}
```



EmpLogService

```java
package com.company.service;

import com.company.pojo.EmpLog;

public interface EmpLogService {

    public void insertLog(EmpLog empLog);
}
```



EmpLogServiceImpl

如果在insertLog方法上不加Transactional注解并把属性propagation设置为REQUIRES_NEW，那么就会被save方法的事务控制，当save方法报错了，那么记录日志的SQL语句也会被回滚

```java
package com.company.service.impl;

import com.company.mapper.EmpLogMapper;
import com.company.pojo.EmpLog;
import com.company.service.EmpLogService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Service
public class EmpLogServiceImpl implements EmpLogService {

    @Autowired
    private EmpLogMapper empLogMapper;

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    @Override
    public void insertLog(EmpLog empLog) {
        empLogMapper.insert(empLog);
    }
}
```



EmpServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpExprMapper;
import com.company.mapper.EmpMapper;
import com.company.pojo.*;
import com.company.service.EmpLogService;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.function.Consumer;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Autowired
    private EmpExprMapper empExprMapper;

    @Autowired
    private EmpLogService empLogService;

    @Override
    public PageResult<Emp> page(EmpQueryParam empQueryParam) {
        // 1、设置分页参数
        PageHelper.startPage(empQueryParam.getPage(), empQueryParam.getPageSize());
        // 2、查询
        List<Emp> empList = empMapper.list(empQueryParam);

        // 3、封装数据
        Page<Emp> p = (Page<Emp>) empList;
        return new PageResult<>(p.getTotal(), p.getResult());
    }

    @Transactional
    @Override
    public void save(Emp emp) {
        try {
            // 1、基础字段赋值
            emp.setCreateTime(LocalDateTime.now());
            emp.setUpdateTime(LocalDateTime.now());
            // 2、保存员工基本信息
            // 7、当使用了主键返回，且执行了insert方法后，emp的id属性就有值了
            empMapper.insert(emp);

            // 人为制作异常
//        int a = 1/0;

            // 3、保存员工工作经历
            List<EmpExpr> exprList = emp.getExprList();
            // 4、工作经历可以没有（应届生），也可以有多段
            // 集合为空，即没有工作经历就不需要再进行下一步了
            if (!CollectionUtils.isEmpty(exprList)){
                // 5、有工作经历，则需要继续下一步
                // 6、但此时集合中只有前端传的四个数据，没有包含主键id，此时需要通过MyBatis框架中的@Options注解获取主键（主键返回）
                // 8、拿到员工ID后，还需要赋值给EmpExpr对象的员工id属性(即empId)
                exprList.forEach(empExpr -> empExpr.setEmpId(emp.getId()));
                empExprMapper.insertBatch(exprList);
            }
        } finally {
            // 无论成功还是失败，都记录日志
            EmpLog empLog = new EmpLog(null, LocalDateTime.now(), "新增员工的信息："+emp);
            empLogService.insertLog(empLog);
        }
    }
}
```



### 小结

![image-20260602145819069](Images/image-20260602145819069.png)



## 5.事务四大特性(ACID)

- 原子性（Atomicity）
  - 事务是不可分割的最小单元，要么全部成功，要么全部失败
    - 在一个事务当中所涉及到的多项操作，要么同时成功，要么同时失败，是最小的操作单元，不可再分
- 一致性（Consistency）
  - 事务完成时，必须使所有的数据都保持一致状态
    - 比如银行转账，a转给B1000元，那么a的账户上就少1000，b的账户上多1000，在转账的前后a和b的总金额是不会变的
- 隔离性（Isolation）
  - 数据库系统提供的隔离机制，保证事务在不受外部并发操作影响的独立环境下运行
- 持久性（Durability）
  - 事务一旦提交或回滚，它对数据库中的数据的改变就是永久的





# Tlias智能学习辅助系统

## 一、准备工作

1、创建SpringBoot工程，并引入web开发起步依赖、mybatis、mysql驱动、lombok

2、创建数据库表dept，并在application.yml中配置数据库的基本信息

3、准备基础代码结构，并引入实体类Dept及统一的响应结果封装类Result



## 二、功能接口开发

### 查询部门（MyBatis数据封装规则）

1、先查看页面原型，得知查询部门的需求

![image-20260522193040748](Images/image-20260522193040748.png)

2、再查看接口文档

![image-20260522193109231](Images/image-20260522193109231.png)

3、明确三层架构中每一层的职责

![image-20260522193135437](Images/image-20260522193135437.png)

代码初步实现：

Dept：部门实体类

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class Dept {
    private Integer id;
    private String name;
    private LocalDateTime createTime;
    private LocalDateTime updateTime;
}
```

Result：返回前端信息实体类

```java
package com.company.pojo;

import lombok.Data;

@Data
public class Result {
    private Integer code; //编码：1成功，0为失败
    private String msg; //错误信息
    private Object data; //数据

    public static Result success() {
        Result result = new Result();
        result.code = 1;
        result.msg = "success";
        return result;
    }

    public static Result success(Object object) {
        Result result = new Result();
        result.data = object;
        result.code = 1;
        result.msg = "success";
        return result;
    }

    public static Result error(String msg) {
        Result result = new Result();
        result.msg = msg;
        result.code = 0;
        return result;
    }

}
```

DeptMapper

```java
package com.company.mapper;

import com.company.pojo.Dept;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper
public interface DeptMapper {

    @Select("select id, name, create_time, update_time from dept order by update_time desc")
    public List<Dept> findAll();
}
```

DeptService

```java
package com.company.service;

import com.company.pojo.Dept;

import java.util.List;

public interface DeptService {
    List<Dept> findAll();
}
```

DeptServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.DeptMapper;
import com.company.pojo.Dept;
import com.company.service.DeptService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class DeptServiceImpl implements DeptService {

    @Autowired
    private DeptMapper deptMapper;

    @Override
    public List<Dept> findAll() {
        return deptMapper.findAll();
    }
}
```

DeptController

```java
package com.company.controller;

import com.company.pojo.Dept;
import com.company.pojo.Result;
import com.company.service.DeptService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class DeptController {

    @Autowired
    private DeptService deptService;

    @GetMapping("/depts")
    public Result findAll(){
        List<Dept> deptList =  deptService.findAll();
        return Result.success(deptList);
    }
}
```

代码目前是有些问题的，如下图所示：只有id、name两个字段成功返回信息了，创建时间和更新时间则没有成功返回

![image-20260523104725051](Images/image-20260523104725051.png)

产生的原因是<span style="color:red;">Mybatis当中数据封装的规则</span>。

- 【实体类属性名】和【数据库表查询返回的字段名】一致，MyBatis会自动封装
- 但【实体类属性名】和【数据库表查询返回的字段名】不一致时，不能自动封装
  - 所以createTime和updateTime封装失败



**解决方案**

第一种：

- 手动结果映射
  - 通过@Results及@Result 两个注解进行手动结果映射

DeptMapper

```java
package com.company.mapper;

import com.company.pojo.Dept;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper
public interface DeptMapper {
    @Results({
            @Result(column = "create_time", property = "createTime"),
            @Result(column = "update_time", property = "updateTime")
    })
    @Select("select id, name, create_time, update_time from dept order by update_time desc")
    public List<Dept> findAll();
}
```



第二种：

- 起别名
  - 在SQL语句中，对不一样的列名起别名，别名和实体类属性名一样

DeptMapper

```java
package com.company.mapper;

import com.company.pojo.Dept;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper
public interface DeptMapper {
    @Select("select id, name, create_time createTime, update_time updateTime from dept order by update_time desc")
    public List<Dept> findAll();
}

```



终极解决方案：项目中推荐方式

- 开启MyBatis驼峰命名
  - 如果字段名与属性名复合驼峰命名规则，MyBatis会自动通过驼峰命名规则映射
    - 字段名（数据库字段名）是下划线分割的
    - 属性名（实体类属性名）是驼峰命名
    - 开启之后MyBatis且符合上述两个规则就会自动将<span style="color:red;">对应的字段名的值 封装到 属性名</span>。
  - 注意事项：需保证符合驼峰命名规则

```yaml
mybatis:
  configuration:
    # 开启驼峰命名映射开关
    map-underscore-to-camel-case: true
```





#### 小结

![image-20260523112104023](Images/image-20260523112104023.png)



#### 前后端联调测试

前后端联调测试指的是：

我们服务端的功能接口开发完毕，并且我们也自测通过了；前端开发工程师将前端页面也开发好，并且也自测通过了。

接下来就需要将前端项目和后端项目都启动起来，然后在前端页面当中发起HTTP请求来访问服务器端，访问到了服务器端的功能接口之后，服务器端的功能接口对这个请求进行处理，处理完毕之后，再给前端响应对应的数据。

然后在前端页面当中来看一下响应回来的数据能不能正常的展示。这就是一个整体联合起来进行一个测试

****

前端工程是需要运行在前端服务器当中，而现在主流的前端服务器就是Nginx

本人电脑是macOS15.7.3，仅针对本电脑能生效，其余电脑未测试

1、安装Nginx：`brew install nginx`

2、备份Mac Nginx默认的www文件夹

![image-20260523144624199](Images/image-20260523144624199.png)

3、把老师提供的html整个文件夹放入www文件夹中

![image-20260523144653761](Images/image-20260523144653761.png)

4、修复权限问题

```bash
# Apple Silicon 芯片
sudo chown -R _www:_www /opt/homebrew/var/www/html
sudo chmod -R 755 /opt/homebrew/var/www/html
```

5、修改Nginx配置文件

```conf

#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       90; # 前端页面访问端口
        server_name  localhost;
        client_max_body_size 10m;
        
        location / {
            root   /opt/homebrew/var/www/html; # 指向前端项目文件路径
            index  index.html index.htm;
            try_files $uri $uri/ /index.html; # 解决Vue/React单页应用路由刷新404问题
        }
				
        location ^~ /api/ {
			rewrite ^/api/(.*)$ /$1 break;
			proxy_pass http://localhost:8080; # Spring Boot 后端端口
        }
        
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }

}
```



6、测试并重启Nginx

```bash
# 测试配置文件语法是否正确
nginx -t

# 重启 Nginx 使配置生效
brew services restart nginx

# 或者：重新加载配置（不中断ngxin）
nginx -s reload
```



7、附：常用命令

```bash
# 启动 Nginx
brew services start nginx

# 停止 Nginx
brew services stop nginx

# 重启 Nginx
brew services restart nginx

# 查看 Nginx 状态
brew services list | grep nginx

# 实时查看访问日志
tail -f /opt/homebrew/var/log/nginx/access.log

# 实时查看错误日志
tail -f /opt/homebrew/var/log/nginx/error.log
```



****

前后端项目分别启动后，浏览器访问路径：`http://localhost:90`

能够看到已经成功

![image-20260523145510914](Images/image-20260523145510914.png)



#### Nginx反向代理

疑问：

现在访问的是localhost:90，也就是Nginx服务器

那前端发起一个请求后，又是如何访问到我们后端的这个tomcat服务器的呢？

然后又如何访问到我们项目当中的/depts这个接口的呢？

****

解析：

通过浏览器的网络窗口筛选fetch/XHR可得，仅有depts是Ajax请求

![image-20260523151255861](Images/image-20260523151255861.png)

查看Headers能知道，请求的路径是`http://localhost:90/api/depts`，

它并没有直接去访问8080端口的tomcat，而是访问了localhost的90端口这台Nginx

查看Response headers / Server 得知这一次响应是Nginx服务器给前端的响应

![image-20260523151243976](Images/image-20260523151243976.png)

它并没有访问后端的8080端口的tomcat，那又是如何获取数据的？

查看Response，服务端确实给前端响应了数据，是tomcat响应的

![image-20260523151750883](Images/image-20260523151750883.png)

在前端页面是如何访问到后端8080端口的tomcat？

这里涉及到Nginx当中的一个功能：<span style="color:red;">Nginx的反向代理</span>。

如果前端直接访问后端tomcat服务器会不安全且并发量不高

在前后端中间使用一台代理服务器的话，前端只需要访问一台代理服务器就可以了，后端服务器的改动对前端是无感知的

且有三个好处：安全、灵活、负载均衡

![image-20260523152658279](Images/image-20260523152658279.png)

反向代理是<span style="color:red;">一种网络架构，通过代理服务器为后端的服务器做代理，客户端的请求直接请求代理服务器，然后转发给后端的服务器</span>。（安全、灵活、负载均衡）

****

反向代理核心在于Nginx.conf配置文件中

下面以本系统的配置文件为例：

![image-20260523153505529](Images/image-20260523153505529.png)

- `server`：表示的是Nginx的一台虚拟服务器，端口是90
- `location`：用于定义匹配路径匹配的规则
- `^~ /api/`：表示精确匹配，即只匹配以/api/开头的路径
- `rewrite`：该指令用于重写匹配到的路径。
  - 简单理解就是将：`^/api/(.*)$` 重写为-> `/$1`
  - `^/api/(.*)$`
    - 就是一条正则表达式，^是正则的开始符号，$是正则的结束符号
    - `(.*)`就是匹配到的路径：depts
  - `$1`就是指前半段匹配到的路径：depts
- `proxy_pass`：该指令用于代理转发，它将匹配到的请求转发给位于后端的指令服务器
  - 也就是将rewrite匹配到的请求(/depts)转交给`http://localhost:8080`这台服务器处理

![image-20260523154434274](Images/image-20260523154434274.png)



#### 小结

![image-20260523155056215](Images/image-20260523155056215.png)



### 删除部门（接收请求参数-简单参数）

简单参数也称之为Query参数

明确三层各层职责

![image-20260523161744103](Images/image-20260523161744103.png)



从职责分析可以知道，前端需要传递一个参数id给服务端

![image-20260523161931917](Images/image-20260523161931917.png)

有如下方式：

- 方式一：通过原始的`HttpServletRequest`对象获取请求参数

  - ![image-20260523162046505](Images/image-20260523162046505.png)
  - 但此种方式：繁琐、需要手动类型转换，并不推荐

- 方式二：通过Spring提供的`@RequestParam`注解，将请求参数绑定给方法形参

  - ![image-20260523164720667](Images/image-20260523164720667.png)

  - ![image-20260523165337146](Images/image-20260523165337146.png)

  - 该注解中的value值或name值需要和请求参数名一致，其中value可省略

    - 当后端方法参数名和前端 URL 参数名不同时，必须显式指定`value`或`name`属性

    - value/name：指定要绑定的URL参数名。必须和前端传递的参数名完全一致

    - ```java
      // 前端URL: localhost:90/depts?id=1
      @GetMapping("/depts")
      public Result getDeptById(
          @RequestParam("id") Integer departmentId,  // 推荐写法
          // 或者 @RequestParam(value = "id") Integer departmentId,
          // 或者 @RequestParam(name = "id") Integer departmentId
          @RequestParam("name") String deptName
      ) {
          return Result.success(deptService.getByIdAndName(departmentId, deptName));
      }
      ```

    - 当前端不传参数时，使用的默认值就是defaultValue

  - 该注解中的required属性：参数是否为必传

    - 如果为值为true，前端必须传参数（id），不传则直接报错
    - 可以将值设置为false，需要依具体情况而定

- 方式三：如果【前端传递的请求参数名】与【服务端方法形参名】变量名相同，直接定义方法形参即可接收。[<span style="color:red;">省略@RequestParam</span>(也是项目开发中推荐的方式)]

  - ![image-20260523165937499](Images/image-20260523165937499.png)
  - 和前端的请求参数id名字相同



#### 小结

![image-20260523170443595](Images/image-20260523170443595.png)



### 添加部门（接收Json参数）

Json格式的参数不是Query参数，而是在请求体当中传递的

依旧先明确三层架构各职责

![image-20260523182239667](Images/image-20260523182239667.png)



- Json格式的参数，通常会使用一个实体对象进行接收
- 规则：Json数据的键名与方法形参对象的属性名相同，并需要使用@RequestBody注解标识
  - 此时必须保证该实体类对象中得有一个属性，这个属性名需要和Json格式当中的键key的名字要完全保持一致
  - 我们已有实体类Dept，里面就有name属性，可以直接使用
  - ![image-20260523184702327](Images/image-20260523184702327.png)
  - 最终json格式的请求数据就会封装到Dept这个实体类对象中，其中name这个key对应的值就会封装到Dept这个实体类对象当中的name这个属性当中



#### 小结

![image-20260523191713058](Images/image-20260523191713058.png)



### 修改部门（接收路径参数）

#### 查询回显

修改一般有两个步骤

1、查询回显：点击编辑按钮之后，要加载出部门的数据。（也就是根据id查询出部门的数据）

2、修改数据：将数据修改好了之后，点击确定，此时就要修改数据库表中的数据



明确三层架构各职责

![image-20260526110742895](Images/image-20260526110742895.png)



****

Controller接收路径参数

`/depts/1`，`/depts/2`在url中传递的参数为路径参数。（路径参数可以传递多个）

在注解上需要使用<span style="color:red;">占位符{..}</span>来标识该路径参数

![image-20260526111721758](Images/image-20260526111721758.png)

PS：如果路径参数名与controller方法形参名称一致，`@PathVariable`注解的value属性是可以省略的。

![image-20260526113128791](Images/image-20260526113128791.png)



##### 小结

![image-20260526120234237](Images/image-20260526120234237.png)



#### 修改数据

![image-20260526143023761](Images/image-20260526143023761.png)





### 部门信息管理增删改查小结（公共路径抽取）

可以看出每个方法上都有一个公共的路径`/depts`，可以抽取到类上，这样方法就不需要再写了

![image-20260526144158345](Images/image-20260526144158345.png)



这也能看得出来，最终前端程序在访问服务器端的时候
一个完整的请求路径应该是：<span style="color:red;">类上的@RequestMapping的value属性 + 方法上的@RequestMapping的value属性</span>。





### 查询员工（接收分页参数+动态SQL`<where><if>`）

#### 准备工作

```sql
-- 员工表
create table emp(
    id int unsigned primary key auto_increment comment 'ID,主键',
    username varchar(20) not null unique comment '用户名',
    password varchar(32) default '123456' comment '密码',
    name varchar(10) not null comment '姓名',
    gender tinyint unsigned not null comment '性别, 1:男, 2:女',
    phone char(11) not null unique comment '手机号',
    job tinyint unsigned comment '职位, 1 班主任, 2 讲师 , 3 学工主管, 4 教研主管, 5 咨询师',
    salary int unsigned comment '薪资',
    image varchar(255) comment '头像',
    entry_date date comment '入职日期',
    dept_id int unsigned comment '部门ID',
    create_time datetime comment '创建时间',
    update_time datetime comment '修改时间'
) comment '员工表';


INSERT INTO emp VALUES
(1,'shinaian','123456','施耐庵',1,'13309090001',4,15000,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2000-01-01',2,'2023-10-20 16:35:33','2023-11-16 16:11:26'),
(2,'songjiang','123456','宋江',1,'13309090002',2,8600,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2015-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:37'),
(3,'lujunyi','123456','卢俊义',1,'13309090003',2,8900,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2008-05-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:39'),
(4,'wuyong','123456','吴用',1,'13309090004',2,9200,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2007-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:41'),
(5,'gongsunsheng','123456','公孙胜',1,'13309090005',2,9500,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2012-12-05',2,'2023-10-20 16:35:33','2023-10-20 16:35:43'),
(6,'huosanniang','123456','扈三娘',2,'13309090006',3,6500,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2013-09-05',1,'2023-10-20 16:35:33','2023-10-20 16:35:45'),
(7,'chaijin','123456','柴进',1,'13309090007',1,4700,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2005-08-01',1,'2023-10-20 16:35:33','2023-10-20 16:35:47'),
(8,'likui','123456','李逵',1,'13309090008',1,4800,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2014-11-09',1,'2023-10-20 16:35:33','2023-10-20 16:35:49'),
(9,'wusong','123456','武松',1,'13309090009',1,4900,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2011-03-11',1,'2023-10-20 16:35:33','2023-10-20 16:35:51'),
(10,'linchong','123456','林冲',1,'13309090010',1,5000,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2013-09-05',1,'2023-10-20 16:35:33','2023-10-20 16:35:53'),
(11,'huyanzhuo','123456','呼延灼',1,'13309090011',2,9700,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2007-02-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:55'),
(12,'xiaoliguang','123456','小李广',1,'13309090012',2,10000,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2008-08-18',2,'2023-10-20 16:35:33','2023-10-20 16:35:57'),
(13,'yangzhi','123456','杨志',1,'13309090013',1,5300,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2012-11-01',1,'2023-10-20 16:35:33','2023-10-20 16:35:59'),
(14,'shijin','123456','史进',1,'13309090014',2,10600,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2002-08-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:01'),
(15,'sunerniang','123456','孙二娘',2,'13309090015',2,10900,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2011-05-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:03'),
(16,'luzhishen','123456','鲁智深',1,'13309090016',2,9600,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2010-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:05'),
(17,'liying','12345678','李应',1,'13309090017',1,5800,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2015-03-21',1,'2023-10-20 16:35:33','2023-10-20 16:36:07'),
(18,'shiqian','123456','时迁',1,'13309090018',2,10200,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2015-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:09'),
(19,'gudasao','123456','顾大嫂',2,'13309090019',2,10500,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2008-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:11'),
(20,'ruanxiaoer','123456','阮小二',1,'13309090020',2,10800,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2018-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:13'),
(21,'ruanxiaowu','123456','阮小五',1,'13309090021',5,5200,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2015-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:15'),
(22,'ruanxiaoqi','123456','阮小七',1,'13309090022',5,5500,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2016-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:17'),
(23,'ruanji','123456','阮籍',1,'13309090023',5,5800,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2012-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:19'),
(24,'tongwei','123456','童威',1,'13309090024',5,5000,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2006-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:21'),
(25,'tongmeng','123456','童猛',1,'13309090025',5,4800,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2002-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:23'),
(26,'yanshun','123456','燕顺',1,'13309090026',5,5400,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2011-01-01',3,'2023-10-20 16:35:33','2023-11-08 22:12:46'),
(27,'lijun','123456','李俊',1,'13309090027',2,6600,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2004-01-01',2,'2023-10-20 16:35:33','2023-11-16 17:56:59'),
(28,'lizhong','123456','李忠',1,'13309090028',5,5000,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2007-01-01',3,'2023-10-20 16:35:33','2023-11-17 16:34:22'),
(30,'liyun','123456','李云',1,'13309090030',NULL,NULL,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2020-03-01',NULL,'2023-10-20 16:35:33','2023-10-20 16:36:31'),
(36,'linghuchong','123456','令狐冲',1,'18809091212',2,6800,'https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg','2023-10-19',2,'2023-10-20 20:44:54','2023-11-09 09:41:04');


-- 员工工作经历信息
create table emp_expr(
    id int unsigned primary key auto_increment comment 'ID, 主键',
    emp_id int unsigned comment '员工ID',
    begin date comment '开始时间',
    end  date comment '结束时间',
    company varchar(50) comment '公司名称',
    job varchar(50) comment '职位'
)comment '工作经历';
```



三层架构创建好

其中EmpExpr就不需要单独的Service和Controller层了，因为工作经历会跟随员工信息一起提交或变更



#### 分页查询

有两种实现的方式

##### 原始方式 --理解分页查询底层原理

分析

通过对页面原型的分析能够得出

服务端给前端响应的数据：

​	员工的信息数据+总共数据条数，两个数据是需要服务端将数据返回给前端的

​	并书写对应的sql语句

![image-20260528163317399](Images/image-20260528163317399.png)

前端给服务端需要传递的数据：

​	页码

​	每页展示记录数



最后能够得出前端以及后端相互需要响应的数据

![image-20260528163708426](Images/image-20260528163708426.png)



小结

![image-20260528164210050](Images/image-20260528164210050.png)

****

代码实现

![image-20260528165308093](Images/image-20260528165308093.png)

Mapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper
public interface EmpMapper {

    @Select("select count(*) from emp e left join dept d on e.dept_id = d.id")
    public Long count();

    @Select("select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time, d.name deptName from emp e left join dept d on e.dept_id = d.id order by e.update_time desc limit #{start}, #{pageSize}")
    public List<Emp> list(Integer start, Integer pageSize);
}
```

Service

```java
package com.company.service;

import com.company.pojo.Emp;
import com.company.pojo.PageResult;

public interface EmpService {
    PageResult<Emp> page(Integer page, Integer pageSize);
}
```

ServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpMapper;
import com.company.pojo.Emp;
import com.company.pojo.PageResult;
import com.company.service.EmpService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Override
    public PageResult<Emp> page(Integer page, Integer pageSize) {
        // 1、查询总记录数
        Long totalCount = empMapper.count();
        // 2、查询结果列表
        List<Emp> empList = empMapper.list((page - 1) * pageSize, pageSize);
        // 3、封装PageResult对象
        PageResult<Emp> pr = new PageResult<Emp>();
        pr.setTotal(totalCount);
        pr.setRows(empList);
        return  pr;
    }
}
```

Controller

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.PageResult;
import com.company.pojo.Result;
import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
@RequestMapping("/emps")
public class EmpController {

    @Autowired
    private EmpService empService;

    /*
    * 查询总记录数
    * */
    @GetMapping
    public Result page(@RequestParam(defaultValue = "1") Integer page,
                       @RequestParam(defaultValue = "10") Integer pageSize){
        log.info("分页查询：{}, {}", page, pageSize);
        PageResult<Emp> pageResult = empService.page(page, pageSize);
        return Result.success(pageResult);
    }
}
```



新增了注解：`@RequestParam`，使用defaultValue属性可以设置参数的默认值



小结

![image-20260528192559956](Images/image-20260528192559956.png)



##### PageHelper分页插件 --企业常用

分页查询功能编写起来比较繁琐。 而分页查询的功能是非常常见的，我们查询员工信息需要分页查询，将来在做其他项目时，查询用户信息、订单信息、商品信息等等都是需要进行分页查询的。

而分页查询的思路、步骤是比较固定的。 在Mapper接口中定义两个方法执行两条不同的SQL语句：

1. 查询总记录数
2. 指定页码的数据列表

在Service当中，调用Mapper接口的两个方法，分别获取：总记录数、查询结果列表，然后在将获取的数据结果封装到PageBean对象中。

只要涉及到分页查询功能(例：订单、用户、支付、商品)，都必须按照以上操作完成功能开发

结论：原始方式的分页查询，存在着"步骤固定"、"代码频繁"的问题

<span style="color:red;">解决方案：可以使用一些现成的分页插件完成。对于Mybatis来讲现在最主流的就是PageHelper</span>。

![image-20260528195203826](Images/image-20260528195203826.png)

****

使用步骤

1、引入PageHelper的依赖

2、定义Mapper接口的查询方法（无需考虑分页）

3、在Service方法中实现分页查询

![image-20260528195354347](Images/image-20260528195354347.png)

Maven坐标

```xml
<!-- Source: https://mvnrepository.com/artifact/com.github.pagehelper/pagehelper-spring-boot-starter -->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>2.1.1</version>
    <scope>compile</scope>
</dependency>
```



Mapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper
public interface EmpMapper {
    /*
    * 基于PageHelper插件实现
    * 无需考虑分页操作，SQL就是一条普通的SQL语句
    * */
    @Select("select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time, d.name deptName from emp e left join dept d on e.dept_id = d.id order by e.update_time desc ")
    public List<Emp> list();
}

```



Service

```java
package com.company.service;

import com.company.pojo.Emp;
import com.company.pojo.PageResult;

public interface EmpService {
    PageResult<Emp> page(Integer page, Integer pageSize);
}
```



ServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpMapper;
import com.company.pojo.Emp;
import com.company.pojo.PageResult;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Override
    public PageResult<Emp> page(Integer page, Integer pageSize) {
        /*
         * 基于PageHelper插件实现
         * */
        // 1、设置分页参数
        PageHelper.startPage(page, pageSize);
        // 2、执行查询
        List<Emp> empList = empMapper.list();
        // 3、解析查询结果，并封装
        // Page的泛型就是分页查询的结果列表数据的泛型
        // empList实际上就是Page类型
        // 然后Page是继承了ArrayList的，而ArrayList又实现了List集合，所以能进行强转
        Page<Emp> p = (Page<Emp>) empList;
        return new PageResult<Emp>(p.getTotal(), p.getResult());
    }
}
```



Controller的代码不变

****

**PageHelper实现机制**

查看日志可以知道，PageHelper分页插件帮我们生成了两个SQL语句

![image-20260529102420025](Images/image-20260529102420025.png)

但我们在Mapper层实际上只写了一条普通的SQL

我们指定了我们要从哪一张表当中要查询返回哪些字段，还指定了排序的方式

![image-20260529102440882](Images/image-20260529102440882.png)

当我们调用mapper层的list()方法的时候，PageHelper会对我们这条SQL语句进行拦截，拦截之后对其进行改造

第一步改造：改造成查询总记录数的SQL

字段列表会变成聚合函数：COUNT(0)

会把排序给删掉，因为在统计记录数的时候，是否排序不影响总数，提升性能效率

![image-20260529102858007](Images/image-20260529102858007.png)

第二步改造：改造成分页查询SQL

在排序后加上LIMIT

![image-20260529103133610](Images/image-20260529103133610.png)

然后就生成了这两条SQL语句并执行，从而获得了总记录数和结果列表

最终把总记录数和结果列表封装到`Page<T>`中。

****

PageHelper注意事项

1. 在Mapper层定义的SQL语句结尾不能加分号
   1. 因为插件在加LIMIT的时候，如果加了分号，就会直接在分号后直接拼起来，会导致SQL语句错误
2. PageHelper仅仅能对紧跟在其后的第一个查询语句进行分页处理
   1. 如果连续写第二个查询语句，那么第二个查询语句就不会进行分页处理



****

小结

![image-20260529104703543](Images/image-20260529104703543.png)



#### 条件分页查询

![image-20260529173534767](Images/image-20260529173534767.png)

##### 基本实现

代码实现

Mapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.EmpMapper">
    <select id="list" resultType="com.company.pojo.Emp">
        SELECT e.id,
               e.username,
               e.password,
               e.name,
               e.gender,
               e.phone,
               e.job,
               e.salary,
               e.image,
               e.entry_date,
               e.dept_id,
               e.create_time,
               e.update_time,
               d.name
        FROM emp e
                 LEFT JOIN dept d
                           ON
                               e.dept_id = d.id
        WHERE
            e.name LIKE CONCAT('%',#{name},'%')
          AND e.gender = #{gender}
          AND e.entry_date BETWEEN #{begin} AND #{end}
        ORDER BY e.update_time DESC
    </select>
</mapper>
```



Mapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.time.LocalDate;
import java.util.List;

@Mapper
public interface EmpMapper {

    /*
    * 原始方式-- 分页查询
    * *//*
    @Select("select count(*) from emp e left join dept d on e.dept_id = d.id")
    public Long count();

    @Select("select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time, d.name deptName from emp e left join dept d on e.dept_id = d.id order by e.update_time desc limit #{start}, #{pageSize}")
    public List<Emp> list(Integer start, Integer pageSize);*/

    /*
    * 基于PageHelper插件实现
    * 无需考虑分页操作，SQL就是一条普通的SQL语句
    * */
    // @Select("select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time, d.name deptName from emp e left join dept d on e.dept_id = d.id order by e.update_time desc ")
    public List<Emp> list(String name, String gender, LocalDate begin, LocalDate end);

}
```



Service

```java
package com.company.service;

import com.company.pojo.Emp;
import com.company.pojo.PageResult;
import org.springframework.format.annotation.DateTimeFormat;

import java.time.LocalDate;

public interface EmpService {
    PageResult<Emp> page(Integer page, Integer pageSize, String name, String gender, LocalDate begin, LocalDate end);
}
```



ServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpMapper;
import com.company.pojo.Emp;
import com.company.pojo.PageResult;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Override
    public PageResult<Emp> page(Integer page, Integer pageSize, String name, String gender, LocalDate begin, LocalDate end) {
        /*
         * 原始方式 --分页查询
         * *//*
        // 1、查询总记录数
        Long totalCount = empMapper.count();
        // 2、查询结果列表
        List<Emp> empList = empMapper.list((page - 1) * pageSize, pageSize);
        // 3、封装PageResult对象
        PageResult<Emp> pr = new PageResult<Emp>();
        pr.setTotal(totalCount);
        pr.setRows(empList);
        return  pr;*/

        /*
         * 基于PageHelper插件实现
         * */
        // 1、设置分页参数
        PageHelper.startPage(page, pageSize);
        // 2、执行查询
        List<Emp> empList = empMapper.list(name, gender, begin, end);
        // 3、解析查询结果，并封装
        // Page的泛型就是分页查询的结果列表数据的泛型
        // empList实际上就是Page类型
        // 然后Page是继承了ArrayList的，而ArrayList又实现了List集合，所以能进行强转
        Page<Emp> p = (Page<Emp>) empList;
        return new PageResult<Emp>(p.getTotal(), p.getResult());
    }
}
```





Controller

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.PageResult;
import com.company.pojo.Result;
import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;

@Slf4j
@RestController
@RequestMapping("/emps")
public class EmpController {

    @Autowired
    private EmpService empService;

    /*
    * 查询总记录数
    * */
    @GetMapping
    public Result page(@RequestParam(defaultValue = "1") Integer page,
                       @RequestParam(defaultValue = "10") Integer pageSize,
                       String name, String gender,
                       @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate begin,
                       @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate end){
        log.info("分页查询：{}, {}, {}, {}, {}, {}", page, pageSize, name, gender, begin, end);
        PageResult<Emp> pageResult = empService.page(page, pageSize, name, gender, begin, end);
        return Result.success(pageResult);
    }
}
```



小结

![image-20260529173851683](Images/image-20260529173851683.png)



****

优化前的问题

1、接收参数过多，直接写在了Controller层

​	解决方案：如果Controller方法的参数较多，且未来可能继续增加，这会使得方法签名变得复杂难以维护，此时可以考虑将多个请求参数封装为一个对象

​	封装成对象只有一个原则：<span style="color:red;">实体类当中的这个属性名需要与前端所传递过来的请求参数的参数名保持一致</span>。



新封装的实体类对象，如果后续有新增的参数，直接修改实体类即可，无需动其他代码

EmpQueryParam

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.springframework.format.annotation.DateTimeFormat;

import java.time.LocalDate;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class EmpQueryParam {
    private Integer page = 1;
    private Integer pageSize = 10;
    private String name;
    private Integer gender;
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate begin;
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate end;
}
```





Mapper.xml 不用改



Mapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.time.LocalDate;
import java.util.List;

@Mapper
public interface EmpMapper {
    public List<Emp> list(EmpQueryParam empQueryParam);
}
```



Service

```java
package com.company.service;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import org.springframework.format.annotation.DateTimeFormat;

import java.time.LocalDate;

public interface EmpService {
    PageResult<Emp> page(EmpQueryParam empQueryParam);
}
```



ServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpMapper;
import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Override
    public PageResult<Emp> page(EmpQueryParam empQueryParam) {
        // 1、设置分页参数
        PageHelper.startPage(empQueryParam.getPage(), empQueryParam.getPageSize());
        // 2、查询
        List<Emp> empList = empMapper.list(empQueryParam);

        // 3、封装数据
        Page<Emp> p = (Page<Emp>) empList;
        return new PageResult<>(p.getTotal(), p.getResult());
    }
}
```



Controller

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import com.company.pojo.Result;
import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;

@Slf4j
@RestController
@RequestMapping("/emps")
public class EmpController {

    @Autowired
    private EmpService empService;

    @GetMapping
    public Result page(EmpQueryParam empQueryParam){
        log.info("分页查询：{}", empQueryParam);
        PageResult<Emp> pageResult = empService.page(empQueryParam);
        return Result.success(pageResult);
    }
}
```



小结

![image-20260529201735868](Images/image-20260529201735868.png)



****

2、我们的SQL语句条件写死了，但是查询条件是随着用户输入的条件变化而变化

![image-20260530093727876](Images/image-20260530093727876.png)



##### 动态SQL

随着用户的输入或外部条件的变化而变化的SQL语句

动态SQL标签

- if标签：`<if test="条件"></if>`
  - 判断条件是否成立，如果条件为true，则拼接SQL
- where标签：`<where></where>`
  - 根据查询条件，来生成where关键字，并会自动去除条件前面多余的and或or



最终优化

mapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.EmpMapper">
    <select id="list" resultType="com.company.pojo.Emp">
        SELECT e.id,
               e.username,
               e.password,
               e.name,
               e.gender,
               e.phone,
               e.job,
               e.salary,
               e.image,
               e.entry_date,
               e.dept_id,
               e.create_time,
               e.update_time,
               d.name
        FROM emp e
                 LEFT JOIN dept d
                           ON
                               e.dept_id = d.id
        <where>
            <if test="name != null and null != ''">
                e.name LIKE CONCAT('%',#{name},'%')
            </if>
            <if test="gender != null">
                AND e.gender = #{gender}
            </if>
            <if test="begin != null and end != null">
                AND e.entry_date BETWEEN #{begin} AND #{end}
            </if>
        </where>
        ORDER BY e.update_time DESC
    </select>
</mapper>
```



小结

![image-20260530100645794](Images/image-20260530100645794.png)





### 新增员工（接收Json参数+动态SQL`<foreach>`）

![image-20260530114345251](Images/image-20260530114345251.png)

新增员工列表--保存员工基本信息

![image-20260530120137933](Images/image-20260530120137933.png)

新增员工列表-批量保存员工工作经历

![image-20260530142038407](Images/image-20260530142038407.png)

前端所传递的工作经历都已经封装到`List<EmpExpr>`

而最终要往这张表当中到底插入几条数据

取决于这个List的集合当中有几个对象

- 标签`<foreach>`
- 属性说明
  - collection
    - 集合名称
  - item
    - 集合遍历出来的元素/项
  - separator
    - 每一次遍历使用的分隔符
  - open
    - 遍历开始前拼接的片段
  - close
    - 遍历结束后拼接的片段





完整实现代码

Emp

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class Emp {
    private Integer id; //ID,主键
    private String username; //用户名
    private String password; //密码
    private String name; //姓名
    private Integer gender; //性别, 1:男, 2:女
    private String phone; //手机号
    private Integer job; //职位, 1:班主任,2:讲师,3:学工主管,4:教研主管,5:咨询师
    private Integer salary; //薪资
    private String image; //头像
    private LocalDate entryDate; //入职日期
    private Integer deptId; //关联的部门ID
    private LocalDateTime createTime; //创建时间
    private LocalDateTime updateTime; //修改时间

    // 新增部门名称
    private String deptName;

    private List<EmpExpr> exprList;
}
```



EmpExprMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.EmpExprMapper">
    <insert id="insertBatch">
        INSERT INTO emp_expr(emp_id, begin, end, company, job)
        VALUES
        <foreach collection="exprList" item="expr" separator=",">
            (#{expr.empId},#{expr.begin},#{expr.end},#{expr.company},#{expr.job})
        </foreach>
    </insert>
</mapper>
```



EmpMapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Options;
import org.apache.ibatis.annotations.Select;

import java.time.LocalDate;
import java.util.List;

@Mapper
public interface EmpMapper {

    /*
    * 原始方式-- 分页查询
    * *//*
    @Select("select count(*) from emp e left join dept d on e.dept_id = d.id")
    public Long count();

    @Select("select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time, d.name deptName from emp e left join dept d on e.dept_id = d.id order by e.update_time desc limit #{start}, #{pageSize}")
    public List<Emp> list(Integer start, Integer pageSize);*/

    /*
    * 基于PageHelper插件实现
    * 无需考虑分页操作，SQL就是一条普通的SQL语句
    * */
    // @Select("select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time, d.name deptName from emp e left join dept d on e.dept_id = d.id order by e.update_time desc ")
    // 优化前的代码
//    public List<Emp> list(String name, Integer gender, LocalDate begin, LocalDate end);

    public List<Emp> list(EmpQueryParam empQueryParam);

    /*
    * 通过@Options注解可以获取生成的主键，称为主键返回
    * useGeneratedKeys属性设置为true表明：需要使用数据库生成的主键
    * keyProperty属性则是：指定当前获取的主键要往emp对象中哪个属性封装（id）
    * */
    @Options(useGeneratedKeys = true, keyProperty = "id")
    @Insert("insert into emp(username, name, gender, phone, job, salary, image, entry_date, dept_id, create_time, update_time) " +
            "VALUES(#{username},#{name},#{gender},#{phone},#{job},#{salary},#{image},#{entryDate},#{deptId},#{createTime},#{updateTime}) ")
    void insert(Emp emp);
}
```



EmpExprMapper

```java
package com.company.mapper;

import com.company.pojo.EmpExpr;
import org.apache.ibatis.annotations.Mapper;

import java.util.List;

@Mapper
public interface EmpExprMapper {
    void insertBatch(List<EmpExpr> exprList);
}
```





Service

```java
package com.company.service;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import org.springframework.format.annotation.DateTimeFormat;

import java.time.LocalDate;

public interface EmpService {

    /*// 优化前的代码
    PageResult<Emp> page(Integer page, Integer pageSize, String name, Integer gender, LocalDate begin, LocalDate end);*/

    PageResult<Emp> page(EmpQueryParam empQueryParam);

    void save(Emp emp);
}
```



ServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpExprMapper;
import com.company.mapper.EmpMapper;
import com.company.pojo.Emp;
import com.company.pojo.EmpExpr;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.util.CollectionUtils;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.function.Consumer;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Autowired
    private EmpExprMapper empExprMapper;

    @Override
    public PageResult<Emp> page(EmpQueryParam empQueryParam) {
        // 1、设置分页参数
        PageHelper.startPage(empQueryParam.getPage(), empQueryParam.getPageSize());
        // 2、查询
        List<Emp> empList = empMapper.list(empQueryParam);

        // 3、封装数据
        Page<Emp> p = (Page<Emp>) empList;
        return new PageResult<>(p.getTotal(), p.getResult());
    }

    @Override
    public void save(Emp emp) {
        // 1、基础字段赋值
        emp.setCreateTime(LocalDateTime.now());
        emp.setUpdateTime(LocalDateTime.now());
        // 2、保存员工基本信息
        // 7、当使用了主键返回，且执行了insert方法后，emp的id属性就有值了
        empMapper.insert(emp);
        // 3、保存员工工作经历
        List<EmpExpr> exprList = emp.getExprList();
        // 4、工作经历可以没有（应届生），也可以有多段
        // 集合为空，即没有工作经历就不需要再进行下一步了
        if (!CollectionUtils.isEmpty(exprList)){
            // 5、有工作经历，则需要继续下一步
            // 6、但此时集合中只有前端传的四个数据，没有包含主键id，此时需要通过MyBatis框架中的@Options注解获取主键（主键返回）
            // 8、拿到员工ID后，还需要赋值给EmpExpr对象的员工id属性(即empId)
            exprList.forEach(empExpr -> empExpr.setEmpId(emp.getId()));
            empExprMapper.insertBatch(exprList);
        }
    }

    /*// 优化前的代码
    @Override
    public PageResult<Emp> page(Integer page, Integer pageSize, String name, Integer gender, LocalDate begin, LocalDate end) {
        *//*
         * 原始方式 --分页查询
         * *//**//*
        // 1、查询总记录数
        Long totalCount = empMapper.count();
        // 2、查询结果列表
        List<Emp> empList = empMapper.list((page - 1) * pageSize, pageSize);
        // 3、封装PageResult对象
        PageResult<Emp> pr = new PageResult<Emp>();
        pr.setTotal(totalCount);
        pr.setRows(empList);
        return  pr;*//*

        *//*
         * 基于PageHelper插件实现
         * *//*
        // 1、设置分页参数
        PageHelper.startPage(page, pageSize);
        // 2、执行查询
        List<Emp> empList = empMapper.list(name, gender, begin, end);
        // 3、解析查询结果，并封装
        // Page的泛型就是分页查询的结果列表数据的泛型
        // empList实际上就是Page类型
        // 然后Page是继承了ArrayList的，而ArrayList又实现了List集合，所以能进行强转
        Page<Emp> p = (Page<Emp>) empList;
        return new PageResult<Emp>(p.getTotal(), p.getResult());
    }*/

}
```



Controller

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import com.company.pojo.Result;
import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;

@Slf4j
@RestController
@RequestMapping("/emps")
public class EmpController {

    @Autowired
    private EmpService empService;

    /*
    * 查询总记录数
    * */
    /* // 优化前的代码
    @GetMapping
    public Result page(@RequestParam(defaultValue = "1") Integer page,
                       @RequestParam(defaultValue = "10") Integer pageSize,
                       String name, Integer gender,
                       @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate begin,
                       @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate end){
        log.info("分页查询：{}, {}, {}, {}, {}, {}", page, pageSize, name, gender, begin, end);
        PageResult<Emp> pageResult = empService.page(page, pageSize, name, gender, begin, end);
        return Result.success(pageResult);
    }*/

    @GetMapping
    public Result page(EmpQueryParam empQueryParam){
        log.info("分页查询：{}", empQueryParam);
        PageResult<Emp> pageResult = empService.page(empQueryParam);
        return Result.success(pageResult);
    }

    /*
    * 新增员工
    * */
    @PostMapping
    public Result save(@RequestBody Emp emp){
        log.info("新增员工：{}", emp);
        empService.save(emp);
        return Result.success();
    }
}
```



小结

![image-20260530161819751](Images/image-20260530161819751.png)



#### 解决事务问题

目前的代码还有些问题，在应用程序发生异常的时候，无法保证数据库的一致性。

保存员工信息成功了，但保存工作经历信息失败了

具体参见《事务管理》章节

解决办法就是：让保存员工信息和保存工作经历信息在一个事务当中

Spring框架已经为我们提供了事务管理的功能，只需要直接用就可以了

![image-20260601104628620](Images/image-20260601104628620.png)





### 文件上传

#### 概要

文件上传：是指将本地图片、视频、音频等文件上传到服务器，供其他用户浏览或下载的过程

文件上传在项目中应用非常广泛，我们经常发微博、发微信朋友圈都用到了文件上传功能



那么文件上传时，前端和服务器端具体如何交互？前端怎么做才能让其选择本地电脑上的文件，并且将这个文件传递到服务端，服务器端又如何才能接收到这个文件？

1、首先是前端三要素

上传文件的原始form表单，要求表单必须具备以下三点（上传文件页面三要素）：

- 表单必须有file域，用于选择要上传的文件
- 表单提交方式必须为POST：通常上传的文件会比较大，所以需要使用 POST 提交方式
- 表单的编码类型enctype必须要设置为：multipart/form-data：普通默认的编码格式是不适合传输大型的二进制数据的，所以在文件上传时，表单的编码格式必须设置为multipart/form-data

![image-20260602153617963](Images/image-20260602153617963.png)

2、后端需要使用MultipartFile这个API

MultipartFile是Spring提供的，使用这个API就可以来接收到上传到文件



**问题：如果表单项的名字和方法中形参名不一致，该怎么办？**

```Java
public Result upload(String username, 
                        Integer age,  
                        MultipartFile image) //image形参名和请求参数名file不一致
```

**解决：使用@RequestParam注解进行参数绑定**

```Java
public Result upload(String username,
                     Integer age, 
                     @RequestParam("file") MultipartFile image)
```



在进行文件上传的时候，可以发现，上传的文件只是临时存放

一旦请求响应完毕了，这个临时文件也会被删掉

![image-20260602164920743](Images/image-20260602164920743.png)

所以需要将上传的文件保存起来



#### 本地存储



![image-20260602165513141](Images/image-20260602165513141.png)

##### MultipartFile常见方法

- `String getOriginalFileName()`
  - 获取原始文件名
- `void transferTo(File dest)`
  - 将接收的文件转存到磁盘文件中
- `long getSize()`
  - 获取文件的大小，单位：字节
- `byte[] getBytes()`
  - 获取文件内容的字节数组
- `InputStream getInputStream()`
  - 获取接收到的文件内容的输入流



示例代码

upload.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>上传文件</title>
</head>
<body>

    <form action="/upload" method="post" enctype="multipart/form-data">
        姓名: <input type="text" name="name"><br>
        年龄: <input type="text" name="age"><br>
        头像: <input type="file" name="file"><br>
        <input type="submit" value="提交">
    </form>

</body>
</html>
```



UploadController.java

```java
package com.company.controller;

import com.company.pojo.Result;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import java.io.File;
import java.io.IOException;
import java.util.UUID;

@Slf4j
@RestController
public class UploadController {

    @PostMapping("/upload")
    public Result uploadFromLocal(String name, Integer age, MultipartFile file) throws IOException {
        log.info("接收到的参数：{}, {}, {}", name, age, file);
        // 1、获取原文件的后缀名
        if (file.isEmpty()) {
            log.error("文件为空");
        }
        String originalFilename = file.getOriginalFilename();
        // isBlank()方法：专门用来判断字符串是否为空字符串或只包含空白字符
        if (originalFilename == null || originalFilename.isBlank()) {
            log.error("文件名为空");
        }
        String extension = originalFilename.substring(originalFilename.lastIndexOf("."));
        // 2、使用UUID得到一个不重复的字符串
        String newFileName = UUID.randomUUID().toString() + extension;
        // 3、将1、2拼接起来得到一个新的文件名，防止文件存储时覆盖，并保存起来
        file.transferTo(new File("/Users/zy/JavaProject/web-ai-project02/tlias-web-management/src/main/resources/templates/" + newFileName));
        return Result.success();
    }
}
```

目前这个代码有个小问题：

那就是上传的文件过大就会警告，上传失败

原因是因为SpringBoot当中，进行文件上传时，默认<span style="color:red;">单个文件最大大小为：1MB</span>。

![image-20260602191708068](Images/image-20260602191708068.png)

下面的max-request-size是指<span style="color:red;">单个请求最大大小为10MB</span>。

​	单个请求：包括所有文件和表单数据

****

此时需要去yml配置文件中，对文件大小进行设置，搜索关键字：<span style="color:red;">multipart</span>。

```yaml
spring:
  servlet:
    multipart:
      # 最大单个文件大小
      max-file-size: 10MB
      # 最大请求大小（包括所有文件和表单数据）
      max-request-size: 100MB
```



##### 小结

![image-20260602192207616](Images/image-20260602192207616.png)



#### 云存储

本地存储有如下问题：

- 不安全：磁盘如果损坏，所有的文件就会丢失
- 容量有限：如果存储大量的图片，磁盘空间有限(磁盘不可能无限制扩容)
- 无法直接访问



为了解决上述问题呢，通常有两种解决方案：

- 自己搭建存储服务器，如：fastDFS 、MinIO
- 使用现成的云服务，如：阿里云，腾讯云，华为云



##### 第三方服务-通用使用思路

- 准备工作
  - 注册阿里云（实名认证）
  - 充值
  - 开通对象存储服务（OSS）
  - 创建bucket
    - Bucket：存储空间是用户用于存储对象(Object，就是文件)的容器，所有的对象都必须隶属于某个存储空间
  - 获取并配置AccessKey（密钥）
  - ![image-20260602195148709](Images/image-20260602195148709.png)

- 参照官方SDK编写入门程序
  - SDK：Software Development Kit 的缩写，软件开发工具包，包括辅助软件开发的依赖（jar包）、代码示例等，都可以叫做SDK
  - 简单说，sdk中包含了我们使用第三方云服务时所需要的依赖，以及一些示例代码。我们可以参照sdk所提供的示例代码就可以完成入门程序
    - 在使用第三方提供的云服务或技术时，一定要参照对应的官方文档进行开发和测试
- 集成使用



##### 阿里云OSS

**云服务**指的就是通过互联网对外提供的各种各样的服务，比如像：语音服务、短信服务、邮件服务、视频直播服务、文字识别服务、对象存储服务等等。

当我们在项目开发时需要用到某个或某些服务，就不需要自己来开发了，可以直接使用阿里云提供好的这些现成服务就可以了。比如：在项目开发当中，我们要实现一个短信发送的功能，如果我们项目组自己实现，将会非常繁琐，因为你需要和各个运营商进行对接。而此时阿里云完成了和三大运营商对接，并对外提供了一个短信服务。我们项目组只需要调用阿里云提供的短信服务，就可以很方便的来发送短信了。这样就降低了我们项目的开发难度，同时也提高了项目的开发效率。（大白话：别人帮我们实现好了功能，我们只要调用即可）

云服务提供商给我们提供的软件服务通常是需要收取一部分费用的。

![image-20260602194158010](Images/image-20260602194158010.png)

![image-20260602194439468](Images/image-20260602194439468.png)



获取到AccessKey之后，还需要在本地配置

官方教程链接：`https://help.aliyun.com/zh/cloud-control-api/developer-reference/configure-the-alibaba-cloud-accesskey-environment-variable-on-linux-macos-and-windows-systems?spm=5176.smartservice_service_robot_chat_new.console-base_help.dexternal.44483a9815MmRD#9e3c63d735771`

这里以macOS操作系统为例

*****

环境变量的方式：

配置AccessKey ID

```bash
# 将<ACCESS_KEY_ID>替换为您自己的AccessKey ID。
export ALIBABA_CLOUD_ACCESS_KEY_ID=yourAccessKeyID
```

配置AcessKey Secret

```bash
# 将<ACCESS_KEY_SECRET>替换为您自己的AccessKey Secret。
export ALIBABA_CLOUD_ACCESS_KEY_SECRET=yourAccessKeySecret
```

验证是否配置成功

如果返回正确的AccessKey ID，则说明配置成功。

```bash
echo $ALIBABA_CLOUD_ACCESS_KEY_ID
```



****

通过aliyun-cli的方式

安装阿里云cli

```bash
# macOS用Homebrew
brew install aliyun-cli
# 官方一键安装脚本
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/aliyun/aliyun-cli/HEAD/install.sh)"

# 验证
aliyun --version
```



配置AccessKey

```bash
# 运行交互式配置命令
aliyun configure

# 然后按照提示依次输入以下信息
Configuring profile 'default' in 'AK' authenticate mode...
Access Key Id []: 你的AccessKey ID
Access Key Secret []: 你的AccessKey Secret
Default Region Id []: cn-hangzhou（你的OSS所在地域，比如上海是cn-shanghai）
Default Output Format [json]: json（直接回车即可）
Default Language [zh|en] en: zh（输入zh使用中文）
Saving profile[default] ...Done.
```



验证查看OSS Bucket

```bash
aliyun oss ls
```



****

将阿里云OSS集成到案例中

controller层访问阿里云oss，获取访问url

前端再根据访问url访问图片

![image-20260604102609425](Images/image-20260604102609425.png)

步骤

1、引入阿里云OSS文件上传工具类（由官方的示例代码改造而来）

2、上传文件接口开发



准备工作：参数配置化

![image-20260604141219214](Images/image-20260604141219214.png)

但上图这种局限于配置项较少的情况，如果较多，注入繁琐，不便于维护管理和复用

可以使用注解`@ConfigurationProperties`将配置文件封装成实体类并交给IOC容器管理

然后再依赖注入到程序中

![image-20260604152546155](Images/image-20260604152546155.png)



1、前置工作：配置AccessKey

2、引入阿里云OSS SDK Java V2依赖

pom.xml

```xml
<!-- Source: https://mvnrepository.com/artifact/com.aliyun/alibabacloud-oss-v2 -->
<dependency>
    <groupId>com.aliyun</groupId>
    <artifactId>alibabacloud-oss-v2</artifactId>
    <version>0.4.0</version>
    <scope>compile</scope>
</dependency>

<!-- Source: https://mvnrepository.com/artifact/com.aliyun/credentials-java -->
<dependency>
    <groupId>com.aliyun</groupId>
    <artifactId>credentials-java</artifactId>
    <version>1.0.3</version>
    <scope>compile</scope>
</dependency>
```

3、在项目配置文件中配置阿里云OSS

```yaml
# 阿里云OSS配置
aliyun:
  oss:
    endpoint: https://oss-cn-shanghai.aliyuncs.com  # OSS访问域名，根据地域修改
    bucketName: java-study-from-sh-a       # 替换为您的Bucket名称
    region: cn-shanghai                     # OSS地域，根据实际修改
```

并创建对应实体类，交给IOC容器管理

```java
package com.company.utils;

import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Data
@Component
@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSProperties {
    private String endpoint;
    private String bucketName;
    private String region;
}
```

4、根据官方资料，编写适合自己的工具类（以上传文件为例）

这里是V2版本，此时官方文档说明为0（垃圾阿里云）

```java
package com.company.utils;

import com.aliyun.credentials.Client;
import com.aliyun.credentials.models.CredentialModel;
import com.aliyun.sdk.service.oss2.OSSClient;
import com.aliyun.sdk.service.oss2.OSSClientBuilder;
import com.aliyun.sdk.service.oss2.credentials.Credentials;
import com.aliyun.sdk.service.oss2.credentials.CredentialsProvider;
import com.aliyun.sdk.service.oss2.credentials.EnvironmentVariableCredentialsProvider;
import com.aliyun.sdk.service.oss2.exceptions.ServiceException;
import com.aliyun.sdk.service.oss2.models.PutObjectRequest;
import com.aliyun.sdk.service.oss2.transport.BinaryData;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.UUID;

@Slf4j
@Component
public class AliyunOSSOperator {

    /*
    * 方式一：通过@Value注解一个属性一个属性的注入
    * *//*
    @Value("${aliyun.oss.endpoint}")
    private String endpoint;
    @Value("${aliyun.oss.bucketName}")
    private String bucketName;
    @Value("${aliyun.oss.region}")
    private String region;*/

    /*
    * 方式二：通过实体类注入
    * */
    @Autowired
    private AliyunOSSProperties aliyunOSSProperties;


    public String upload(byte[] content, String originalFilename) {
        String region = aliyunOSSProperties.getRegion();
        String endpoint = aliyunOSSProperties.getEndpoint();
        String bucketName = aliyunOSSProperties.getBucketName();

        // 从环境变量中获取访问凭证。运行本代码示例之前，请确保已设置环境变量OSS_ACCESS_KEY_ID和OSS_ACCESS_KEY_SECRET。
//        CredentialsProvider credentialsProvider = new EnvironmentVariableCredentialsProvider();

        // 如果是通过aliyun-cli配置的access，则如下
        // 创建 credentials-java 的默认客户端（自动走凭据链）
        Client credentialClient = new Client();

        // 包装为 OSS SDK V2 所需的 CredentialsProvider
        CredentialsProvider credentialsProvider = () -> {
            try {
                CredentialModel cred = credentialClient.getCredential();
                return new Credentials(
                        cred.getAccessKeyId(),
                        cred.getAccessKeySecret(),
                        cred.getSecurityToken() // 可为 null（长期 AK）
                );
            } catch (Exception e) {
                throw new RuntimeException("Failed to load credentials from aliyun-cli config", e);
            }
        };


        // 填写Object完整路径，例如202406/1.png。Object完整路径中不能包含Bucket名称。
        //获取当前系统日期的字符串,格式为 yyyy/MM
        String dir = LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy/MM"));
        //生成一个新的不重复的文件名
        String newFileName = UUID.randomUUID() + originalFilename.substring(originalFilename.lastIndexOf("."));
        String objectName = dir + "/" + newFileName;


        // v2 官方创建oss实例
        try (OSSClient ossClient = OSSClient.newBuilder()
                .credentialsProvider(credentialsProvider)
                .region(region)
                .build()) {
            // v2 将所有传统构造器模式的请求创建替换为 Builder 模式
            ossClient.putObject(
                    PutObjectRequest.newBuilder()
                            .bucket(bucketName)
                            .key(objectName)
                            .body(BinaryData.fromBytes(content))
                            .build());
        } catch (Exception e) {
            ServiceException se = ServiceException.asCause(e);
            if (se != null) {
                // 服务端错误
                log.error("服务端错误：requestId={}, errorCode={}, message={}", se.requestId(), se.errorCode(), se.getMessage());
            } else {
                // 客户端错误
                log.error("客户端错误：{}", e.getMessage());
            }
        }

        return endpoint.split("//")[0] + "//" + bucketName + "." + endpoint.split("//")[1] + "/" + objectName;
    }

}
```

5、在对应controller层编写

```java
package com.company.controller;

import com.company.pojo.Result;
import com.company.utils.AliyunOSSOperator;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import java.io.File;
import java.io.IOException;
import java.util.UUID;

@Slf4j
@RestController
public class UploadController {

    @Autowired
    private AliyunOSSOperator aliyunOSSOperator;

    /*
    * 本地存储
    * */
    /*@PostMapping("/upload")
    public Result uploadFromLocal(String name, Integer age, MultipartFile file) throws IOException {
        log.info("接收到的参数：{}, {}, {}", name, age, file);
        // 1、获取原文件的后缀名
        if (file.isEmpty()) {
            log.error("文件为空");
        }
        String originalFilename = file.getOriginalFilename();
        // isBlank()方法：专门用来判断字符串是否为空字符串或只包含空白字符
        if (originalFilename == null || originalFilename.isBlank()) {
            log.error("文件名为空");
        }
        String extension = originalFilename.substring(originalFilename.lastIndexOf("."));
        // 2、使用UUID得到一个不重复的字符串
        String newFileName = UUID.randomUUID().toString() + extension;
        // 3、将1、2拼接起来得到一个新的文件名，防止文件存储时覆盖，并保存起来
        file.transferTo(new File("/Users/zy/JavaProject/web-ai-project02/tlias-web-management/src/main/resources/templates/" + newFileName));
        return Result.success();
    }*/

    /*
    * 阿里云OSS云存储
    * */
    @PostMapping("/upload")
    public Result upload(MultipartFile file) throws IOException {
        log.info("文件上传：{}", file.getOriginalFilename());
        // 将文件交给阿里云OSS存储管理
        String url = aliyunOSSOperator.upload(file.getBytes(), file.getOriginalFilename());
        return Result.success(url);
    }
}
```



小结

![image-20260604155047135](Images/image-20260604155047135.png)



### 删除员工（接收多个请求参数+动态SQL`<foreach>`）

三层架构各职责

![image-20260604161121632](Images/image-20260604161121632.png)



在controller层请求多个简单参数的时候，一般有两种方法

第一种：通过数组来接收

第二种：通过集合（复杂类型）接收

​	此时<span style="color:red;">注解@RequestParam不能省略</span>

​	开发中也通常使用第二种方式来接收，可以使用集合的工具来对数据进行操作

![image-20260604161349062](Images/image-20260604161349062.png)

示例代码

EmpController

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import com.company.pojo.Result;
import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.List;

@Slf4j
@RestController
@RequestMapping("/emps")
public class EmpController {

    @Autowired
    private EmpService empService;

    /*
    * 删除员工
    * */
    @DeleteMapping
    public Result delete(@RequestParam List<Integer> ids){
        log.info("根据id批量删除员工：{}", ids);
        empService.delete(ids);
        return Result.success();
    }
}
```



EmpServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpExprMapper;
import com.company.mapper.EmpMapper;
import com.company.pojo.*;
import com.company.service.EmpLogService;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.function.Consumer;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Autowired
    private EmpExprMapper empExprMapper;

    @Autowired
    private EmpLogService empLogService;

    @Transactional(rollbackFor = {Exception.class})
    @Override
    public void delete(List<Integer> ids) {
        // 1、删除员工基本信息
        empMapper.deleteByIds(ids);
        // 2、删除员工工作经历信息
        empExprMapper.deleteByEmpIds(ids);
    }
}
```



EmpService

```java
package com.company.service;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import org.springframework.format.annotation.DateTimeFormat;

import java.time.LocalDate;
import java.util.List;

public interface EmpService {
    void delete(List<Integer> ids);
}
```



EmpMapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Options;
import org.apache.ibatis.annotations.Select;

import java.time.LocalDate;
import java.util.List;

@Mapper
public interface EmpMapper {
    void deleteByIds(List<Integer> ids);
}
```



EmpMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.EmpMapper">
    <delete id="deleteByIds">
        DELETE FROM emp e WHERE e.id IN
        <foreach collection="ids" item="id" separator="," open="(" close=")">
            #{id}
        </foreach>
    </delete>
</mapper>
```



EmpExprMapper

```java
package com.company.mapper;

import com.company.pojo.EmpExpr;
import org.apache.ibatis.annotations.Mapper;

import java.util.List;

@Mapper
public interface EmpExprMapper {
    void deleteByEmpIds(List<Integer> empIds);
}
```



EmpExprMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.EmpExprMapper">
    <delete id="deleteByEmpIds">
        DELETE FROM emp_expr expr WHERE expr.emp_id IN
        <foreach collection="empIds" item="empId" separator="," open="(" close=")">
            #{empId}
        </foreach>
    </delete>
</mapper>
```





### 修改员工（手动封装resultMap+动态SQL`<if>和<set>`标签）

#### 查询回显

![image-20260604190811430](Images/image-20260604190811430.png)

使用MyBatis自动封装(<span style="color:red;">resultType</span>)的时候：<span style="color:red;">一个对象，只能封装一条数据</span>

此时就得手动封装(<span style="color:red;">resultMap</span>)，一个属性一个属性的进行封装

![image-20260604191833737](Images/image-20260604191833737.png)

- 使用`<resultMap>`标签
  - ``<resultMap id="empResultMap" type="com.company.pojo.Emp"></resultMap>` 
  - id就是引用resultMap中的，type就是封装的实体类全类名
  - ![image-20260604195051294](Images/image-20260604195051294.png)

- 其中id就用`<id column="id" property="id"/>`标签，column属性就是要封装的数据库字段名，property就是要把【封装的字段名】封装到【实体类的对应属性】中

- 其余的普通字段就用`<result column="" property=""/>`，column和property属性同上
  - 例如：`<result column="entry_date" property="entryDate"/>`
- 封装List集合的时候就用`<collection>`标签
  - `<collection property="exprList" ofType="com.company.pojo.EmpExpr"></collection>`
  - property属性就是实体类中的属性名，ofType就是对应属性的泛型
  - ![image-20260604195345717](Images/image-20260604195345717.png)
- 内部标签则和resultMap一致，id就用id，普通就用result
- 如果对字段名起了别名，那么column中的值也必须为别名



EmpController

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import com.company.pojo.PageResult;
import com.company.pojo.Result;
import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.List;

@Slf4j
@RestController
@RequestMapping("/emps")
public class EmpController {

    @Autowired
    private EmpService empService;

    /*
    * 修改员工 --查询回显
    * */
    @GetMapping("/{id}")
    public Result select(@PathVariable Integer id){
        log.info("查询的员工ID：{}", id);
        List<Emp> empList = empService.getInfoById(id);
        return Result.success(empList);
    }
}
```



EmpServiceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpExprMapper;
import com.company.mapper.EmpMapper;
import com.company.pojo.*;
import com.company.service.EmpLogService;
import com.company.service.EmpService;
import com.github.pagehelper.Page;
import com.github.pagehelper.PageHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.function.Consumer;

@Service
public class EmpServiceImpl implements EmpService {

    @Autowired
    private EmpMapper empMapper;

    @Autowired
    private EmpExprMapper empExprMapper;

    @Autowired
    private EmpLogService empLogService;

    @Override
    public List<Emp> getInfoById(Integer id) {
        return empMapper.getInfoById(id);
    }

}
```



EmpMapper

```java
package com.company.mapper;

import com.company.pojo.Emp;
import com.company.pojo.EmpQueryParam;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Options;
import org.apache.ibatis.annotations.Select;

import java.time.LocalDate;
import java.util.List;

@Mapper
public interface EmpMapper {
    List<Emp> getInfoById(Integer id);
}
```



EmpMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.company.mapper.EmpMapper">
    <!--根据id查询员工信息-->
    <!--手动封装resultMap-->
    <resultMap id="empResultMap" type="com.company.pojo.Emp">
        <id column="id" property="id"/>
        <result column="username" property="username"/>
        <result column="password" property="password"/>
        <result column="name" property="name"/>
        <result column="gender" property="gender"/>
        <result column="phone" property="phone"/>
        <result column="job" property="job"/>
        <result column="salary" property="salary"/>
        <result column="image" property="image"/>
        <result column="entry_date" property="entryDate"/>
        <result column="dept_id" property="deptId"/>
        <result column="create_time" property="createTime"/>
        <result column="update_time" property="updateTime"/>
        <!--封装List集合-->
        <collection property="exprList" ofType="com.company.pojo.EmpExpr">
            <id column="expr_id" property="id"/>
            <result column="expr_empId" property="empId"/>
            <result column="expr_begin" property="begin"/>
            <result column="expr_end" property="end"/>
            <result column="expr_company" property="company"/>
            <result column="expr_job" property="job"/>
        </collection>
    </resultMap>
    <select id="getInfoById" resultMap="empResultMap">
        SELECT e.id,
               e.username,
               e.password,
               e.name,
               e.gender,
               e.phone,
               e.job,
               e.salary,
               e.image,
               e.entry_date,
               e.dept_id,
               e.create_time,
               e.update_time,
               expr.id      expr_id,
               expr.emp_id  expr_empId,
               expr.begin   expr_begin,
               expr.end     expr_end,
               expr.company expr_company,
               expr.job     expr_job
        FROM emp e
                 left join emp_expr expr
                           ON e.id = expr.emp_id
        <where>
            e.id = #{id}
        </where>
    </select>
</mapper>
```



小结

![image-20260604200400413](Images/image-20260604200400413.png)









#### 修改数据

这里值得注意是关于员工经历信息的修改

![image-20260605133207257](Images/image-20260605133207257.png)

但仅仅是这样的话还不够

sql语句写死了，复用性和扩展性差

如果只想更新部分信息，而其他不变，此时这条SQL语句是没有默认值（null），还需要对程序进行优化

![image-20260605172702732](Images/image-20260605172702732.png)

此时需要用if标签将其包裹起来

还可以把set也用set标签修改

`<set>`标签的作用

1. 自动生成SET关键字
2. 自动删除更新字段后多余的逗号



示例代码

EmpController

```java
    /*
    * 修改员工 --查询回显
    * */
    @GetMapping("/{id}")
    public Result select(@PathVariable Integer id){
        log.info("查询的员工ID：{}", id);
        Emp emp = empService.getInfoById(id);
        return Result.success(emp);
    }

    /*
    * 修改员工 --修改数据
    * */
    @PutMapping
    public Result update(@RequestBody Emp emp){
        log.info("修改的员工信息为：{}", emp);
        empService.update(emp);
        return Result.success();
    }
```



EmpService

```java
    Emp getInfoById(Integer id);

    void update(Emp emp);
```



EmpServiceImpl

```java
    @Override
    public Emp getInfoById(Integer id) {
        return empMapper.getInfoById(id);
    }

    @Transactional(rollbackFor = Exception.class)
    @Override
    public void update(Emp emp) {
        // 2、根据id修改员工基本信息
        emp.setUpdateTime(LocalDateTime.now());
        empMapper.updateById(emp);
        // 3、根据id先删除员工经历
        empExprMapper.deleteByEmpIds(Collections.singletonList(emp.getId()));
        // 4、根据id再添加员工经历
        List<EmpExpr> exprList = emp.getExprList();
        if (!CollectionUtils.isEmpty(exprList)){
            // 如果工作经历不为空，那就可以进行添加
            // 但在添加前需要先获取员工empId
            exprList.forEach(empExpr -> empExpr.setEmpId(emp.getId()));
            empExprMapper.insertBatch(exprList);
        }
    }
```



EmpMapper

```java
    Emp getInfoById(Integer id);

    void updateById(Emp emp);
```



EmpMapper.xml

```xml
    <!--根据id修改员工基本信息-->
    <update id="updateById">
        UPDATE emp
        <set>
            <if test="username != null and username != ''">
                username = #{username},
            </if>
            <if test="password != null and password != ''">
                password = #{password},
            </if>
            <if test="name != null and name != ''">
                name = #{name},
            </if>
            <if test="gender != null">
                gender = #{gender},
            </if>
            <if test="phone != null and phone != ''">
                phone = #{phone},
            </if>
            <if test="job != null">
                job = #{job},
            </if>
            <if test="salary != null">
                salary = #{salary},
            </if>
            <if test="image != null and image != ''">
                image = #{image},
            </if>
            <if test="entryDate != null">
                entry_date = #{entryDate},
            </if>
            <if test="deptId != null">
                dept_id = #{deptId},
            </if>
            <if test="updateTime != null">
                update_time = #{updateTime}
            </if>
        </set>
        <where>
            id = #{id}
        </where>
    </update>
```



### 员工信息统计（MySQL的case函数+ECharts）

基于EChats实现

官网网址：`https://echarts.org.cn/en/index.html`

![image-20260605193316701](Images/image-20260605193316701.png)

****

基于EChats生成的，最核心的是数据

![image-20260605194512129](Images/image-20260605194512129.png)

分析之后得知，后端是需要返回给前端两段数据

![image-20260605194621452](Images/image-20260605194621452.png)

****

编写SQL语句

```sql
SELECT job, COUNT(*) FROM employee GROUP BY job;
```

但此时查出来的job是以数字出现的，给前端响应的数据应当是数字对应的职位名字

此时可以借助MySQL提供的一个函数：case函数

语法：（推荐第二种）

```sql
-- 第一种写法
case 字段名 
when val1 then result1 
when val2 then result2 ... 
else val result end
-- =============================================
-- 第二种写法（推荐）
case 
when 字段名-val1 then result1
when 字段名-val2 then result2
else val result end
```

针对talis员工信息的例子

```sql
-- 第一种写法
-- 柱状图sql
SELECT
    (CASE job
    WHEN 1 THEN '班主任'
    WHEN 2 THEN '讲师'
    WHEN 3 THEN '学工主管'
    WHEN 4 THEN '教研主管'
    WHEN 5 THEN '咨询师'
    ELSE '其他' END) pos ,
    COUNT(*) num
FROM emp
GROUP BY job
ORDER BY num;
```

****

SQL语句编写完毕后，继续对三层架构各职责分析

![image-20260605200616048](Images/image-20260605200616048.png)

JobOption

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.List;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class JobOption {
    private List jobList;
    private List dataList;
}
```



mapper

```java
List<Map<String, Object>> countEmpJobData();
```



mapper.xml

```xml
    <select id="countEmpJobData" resultType="java.util.Map">
        SELECT
            (CASE
                 WHEN job=1 THEN '班主任'
                 WHEN job=2 THEN '讲师'
                 WHEN job=3 THEN '学工主管'
                 WHEN job=4 THEN '教研主管'
                 WHEN job=5 THEN '咨询师'
                 ELSE '其他' END) pos ,
            COUNT(*) num
        FROM emp
        GROUP BY job
        ORDER BY num;
    </select>
```





service

```java
package com.company.service;

import com.company.pojo.JobOption;

public interface ReportService {

    JobOption getEmpJobData();

}
```



serviceImpl

```java
package com.company.service.impl;

import com.company.mapper.EmpMapper;
import com.company.pojo.JobOption;
import com.company.service.ReportService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;

@Service
public class ReportServiceImpl implements ReportService {

    @Autowired
    private EmpMapper empMapper;

    @Override
    public JobOption getEmpJobData() {
        //1、调用mapper接口，获取统计数据
        List<Map<String, Object>> list = empMapper.countEmpJobData();
        //2、 组装结果，并返回
        // 获取职位名字
        List<Object> jobList = list.stream().map(empData -> empData.get("pos")).toList();
        // 获取职位数据
        List<Object> numList = list.stream().map(empData -> empData.get("num")).toList();

        return new JobOption(jobList, numList);
    }
}
```



controller

```java
package com.company.controller;

import com.company.pojo.JobOption;
import com.company.pojo.Result;
import com.company.service.ReportService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
@RequestMapping("/report")
public class ReportController {

    @Autowired
    private ReportService reportService;

    @GetMapping("/empJobData")
    public Result getEmpJobData(){
        log.info("统计各个职位的员工人数");
        JobOption jobOption = reportService.getEmpJobData();
        return Result.success(jobOption);
    }
}
```





### 员工性别统计（MySQL的if函数）

从示例图中分析可得返回List集合给前端即可

![image-20260606163128394](Images/image-20260606163128394.png)

- if函数语法
  - if(条件, 条件为true取值, 条件为false取值)
- ifnull函数语法
  - ifnull(expr, val1
  - 如果expr不为null，取自身，否则取val1



mapper

```java
List<Map<String, Object>> countEmpGenderData();
```



mapper.xml

```xml
    <!--统计员工性别人数-->
    <select id="countEmpGenderData" resultType="java.util.Map">
        SELECT
            (IF(gender = 1, '男性员工', '女性员工')) AS name,
            COUNT(*) AS value
        FROM emp
        GROUP BY gender
    </select>
```



service

```java
List<Map<String, Object>> getEmpGenderData();
```



serviceImpl

```java
    @Override
    public List<Map<String, Object>> getEmpGenderData() {
        return empMapper.countEmpGenderData();
    }
```



controller

```java
    @GetMapping("/empGenderData")
    public Result getEmpGenderData(){
        log.info("统计员工性别人数");
        List<Map<String, Object>> genderList = reportService.getEmpGenderData();
        return Result.success(genderList);
    }
```








## 三、全局异常处理

当前代码只处理了正常情况，正常情况下前端能够接收解析，但异常情况没办法解析

![image-20260605182148076](Images/image-20260605182148076.png)



定义一个exception.GlobalExceptionHandler 作为全局异常处理器

两个注解：<span style="color:red;">@RestControllerAdvice、@ExceptionHandler</span>。

示例代码

```java
package com.company.exception;

import com.company.pojo.Result;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DuplicateKeyException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler
    public Result handleException(Exception ex) {
        log.error("全局异常处理器，拦截到异常", ex);
        return Result.error("");
    }

    /*
    * 也是通用的异常处理方式之一
    * 只要数据库中有唯一标识字段重复了，都会报这个错
    * */
    @ExceptionHandler
    public Result handleDuplicateKeyException(DuplicateKeyException e){
        log.error("程序出错了", e);
        String message = e.getMessage();
        int i = message.indexOf("Duplicate entry");
        String errMsg = message.substring(i);
        return Result.error(errMsg.split(" ")[2] + "已存在");
    }
}
```





## 四、登录认证

### 登录功能

要想实现登录功能

怎么样才算登录成功了呢？

​	用户名和密码都输入正确，<span style="color:green;">登录成功</span>

​	否则，<span style="color:red;">登录失败</span>

登录功能的本质是什么？

​	查询

​	本质就是：根据我们输入的用户名和密码去查询符合条件的员工信息

​	如果根据用户名和密码查询到员工信息，那就说明登录成功

****

根据接口文档可知

请求参数是json格式的：用户名和密码

![image-20260610195409368](Images/image-20260610195409368.png)

需要给前端响应的数也是一个json格式

![image-20260610195435161](Images/image-20260610195435161.png)



这样可以看到，接收请求参数可以用Emp实体表，有username和password

但是响应数据的时候没有一个合适的实体类，有两种方案：第一种是在Emp实体表中再增加一个token字段

第二种方案则是新建一个实体类，包含id、username、name、token四个属性

此时查看Emp实体表已经有很多属性了，再添加就过于臃肿，那么此时可以选择第二种方案

****

明确三层架构各职责

![image-20260610200023131](Images/image-20260610200023131.png)



LoginInfo

```java
package com.company.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class LoginInfo {
    private Integer id;
    private String username;
    private String name;
    private String token;
}

```



LoginController

```java
package com.company.controller;

import com.company.pojo.Emp;
import com.company.pojo.LoginInfo;
import com.company.pojo.Result;

import com.company.service.EmpService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
public class LoginController {

    @Autowired
    private EmpService empService;

    /*
    * 登录功能
    * */
    @PostMapping("/login")
    public Result login(@RequestBody Emp emp){
        log.info("登录用户的信息：{}", emp);
        LoginInfo loginInfo = empService.login(emp);
        // 还需要判断是否成功
        if (loginInfo == null){
            return Result.error("用户名或密码错误");
        }
        return Result.success(loginInfo);
    }

}
```



EmpServiceImpl

```java
    /*
    * 登录功能
    * */
    @Override
    public LoginInfo login(Emp emp) {
        // 1、调用mapper接口查询员工信息
        Emp e = empMapper.selectByUsernameAndPassword(emp);
        // 2、判断：如果存在这个员工，那就返回成功的信息
        if (e != null){
            return new LoginInfo(e.getId(), e.getUsername(), e.getName(),"");
        }
        // 3、不存在则返回null
        return null;
    }
```



EmpMapper

```java
    /*
    * 登录
    * */
    @Select("SELECT id, username, name FROM emp WHERE username = #{username} AND password = #{password}")
    Emp selectByUsernameAndPassword(Emp emp);
```





### 登录校验

在前后端联调测试的时候，发现依然可以不登录进行操作

因为没有作登录校验

​	登录校验：<span style="color:red;">指的是在登录成功之后，在后续的每一次请求当中，都需要来校验这个员工是否登录</span>。

如果登录，那就能访问接口，否则就不能。

#### 实现思路

前端和服务器进行交互的时候，是HTTP协议，而HTTP协议是基于请求响应模型，是无状态（后一次请求不会携带前一次的请求数据）的协议。

但由于是无状态协议，后续的每一次请求都需要获取到第一次登录请求的结果，该如何实现？

第一步：

在员工访问登录接口的时候，如果员工登录成功，我们就可以存储一个<span style="color:red;">登录标记</span>，这个登录标记就标识了员工成功登录。

在后续的请求当中，如果要想知道员工是否登录，只需要获取到这个登录标记就可以了，有登录标记就证明员工已经登录成功

如果没有登录标记，那就代表员工没有登录，给前端响应一个错误的结果，让他跳转到登录页面去登录就可以了

第二步：

因为每个接口请求必须校验，那么可以借助于<span style="color:red;">统一拦截到技术</span>。

通过该技术可以拦截前端所发起来过来的全部请求，拦截到之后请求之后，就作校验。

有登录标记，就代表登录过了，可以放行，让其去访问对应的功能接口

![image-20260611101916565](Images/image-20260611101916565.png)

那么设计到的就是登录标记以及统一拦截两个

#### 会话技术

会话：用户打开浏览器，访问Web服务器的资源，会话建立，直到有一方断开链接，会话结束。

​	在一次会话中可以包含多次请求和响应

会话跟踪：一种维护浏览器状态的方法，服务器需要识别多次请求是否来自于同一浏览器，以便在<span style="color:red;">同一次会话的多次请求间共享数据</span>。

​	如下图：在登录的时候，需要先调用服务端的验证码生成接口，登录的时候还需要校验验证码和用户名密码接口

![image-20260611103021763](Images/image-20260611103021763.png)

会话跟踪方案：

客户端会话跟踪技术：Cookie

服务端会话跟踪技术：Session

令牌技术



##### Cookie --客户端会话跟踪技术

基本流程：

cookie 是客户端会话跟踪技术，它是存储在客户端浏览器的，我们使用 cookie 来跟踪会话，我们就可以在浏览器第一次发起请求来请求服务器的时候，我们在服务器端来设置一个cookie。

比如第一次请求了登录接口，登录接口执行完成之后，我们就可以设置一个cookie，在 cookie 当中我们就可以来存储用户相关的一些数据信息。比如我可以在 cookie 当中来存储当前登录用户的用户名，用户的ID。

服务器端在给客户端在响应数据的时候，会**自动**的将 cookie 响应给浏览器，浏览器接收到响应回来的 cookie 之后，会**自动**的将 cookie 的值存储在浏览器本地。接下来在后续的每一次请求当中，都会将浏览器本地所存储的 cookie **自动**地携带到服务端。

接下来在服务端我们就可以获取到 cookie 的值。我们可以去判断一下这个 cookie 的值是否存在，如果不存在这个cookie，就说明客户端之前是没有访问登录接口的；如果存在 cookie 的值，就说明客户端之前已经登录完成了。这样我们就可以基于 cookie 在同一次会话的不同请求之间来共享数据。

****

在介绍流程的时候，用了 3 个自动：

- 服务器会 **自动** 的将 cookie 响应给浏览器。
- 浏览器接收到响应回来的数据之后，会 **自动** 的将 cookie 存储在浏览器本地。
- 在后续的请求当中，浏览器会 **自动** 的将 cookie 携带到服务器端。

**为什么这一切都是自动化进行的？**

是因为 cookie 它是 HTTP协议当中所支持的技术，而各大浏览器厂商都支持了这一标准。在 HTTP 协议官方给我们提供了一个响应头和请求头：

- 响应头 Set-Cookie ：设置Cookie数据的
- 请求头 Cookie：携带Cookie数据的

![image-20260611104856943](Images/image-20260611104856943.png)

跨域：

​	跨域区分三个维度：<span style="color:red;">协议、IP/域名、端口</span>

​	只要这三个维度有任何一个维度不同，那就涉及到跨域

跨域概要：

现在的项目，大部分都是前后端分离的，前后端最终也会分开部署，前端部署在服务器 192.168.150.200 上，端口 80，后端部署在 192.168.150.100上，端口 8080

我们打开浏览器直接访问前端工程，访问url：http://192.168.150.200/login.html

然后在该页面发起请求到服务端，而服务端所在地址不再是localhost，而是服务器的IP地址192.168.150.100，假设访问接口地址为：http://192.168.150.100:8080/login

那此时就存在跨域操作了，因为我们是在 http://192.168.150.200/login.html 这个页面上访问了http://192.168.150.100:8080/login 接口

此时如果服务器设置了一个Cookie，这个Cookie是不能使用的，因为Cookie无法跨域

![image-20260611105421675](Images/image-20260611105421675.png)



代码基本实现

```java
package com.company.controller;

import com.company.pojo.Result;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
public class SessionController {

    //设置Cookie
    @GetMapping("/c1")
    public Result cookie1(HttpServletResponse response){
        response.addCookie(new Cookie("login_username","itheima")); //设置Cookie/响应Cookie
        return Result.success();
    }

    //获取Cookie
    @GetMapping("/c2")
    public Result cookie2(HttpServletRequest request){
        Cookie[] cookies = request.getCookies();
        for (Cookie cookie : cookies) {
            if(cookie.getName().equals("login_username")){
                System.out.println("login_username: "+cookie.getValue()); //输出name为login_username的cookie
            }
        }
        return Result.success();
    }
}
```



小结

![image-20260611105806161](Images/image-20260611105806161.png)



##### Session --服务端会话跟踪技术

Session，它是服务器端会话跟踪技术，所以它是存储在服务器端的。而 Session 的底层其实就是基于 Cookie 来实现的。

获取Session

如果我们现在要基于 Session 来进行会话跟踪，浏览器在第一次请求服务器的时候，我们就可以直接在服务器当中来获取到会话对象Session。如果是第一次请求Session ，会话对象是不存在的，这个时候服务器会自动的创建一个会话对象Session 。而每一个会话对象Session ，它都有一个ID（示意图中Session后面括号中的1，就表示ID），我们称之为 Session 的ID。

响应Cookie(JSESSIONID)

接下来，服务器端在给浏览器响应数据的时候，它会将 Session 的 ID 通过 Cookie 响应给浏览器。其实在响应头当中增加了一个 Set-Cookie 响应头。这个 Set-Cookie 响应头对应的值是不是cookie？ cookie 的名字是固定的 JSESSIONID 代表的服务器端会话对象 Session 的 ID。浏览器会自动识别这个响应头，然后自动将Cookie存储在浏览器本地。

查找Session

接下来，在后续的每一次请求当中，都会将 Cookie 的数据获取出来，并且携带到服务端。接下来服务器拿到JSESSIONID这个 Cookie 的值，也就是 Session 的ID。拿到 ID 之后，就会从众多的 Session 当中来找到当前请求对应的会话对象Session。

![image-20260611111617021](Images/image-20260611111617021.png)

**服务器集群环境为何无法使用Session？**

![img](https://heuqqdmbyk.feishu.cn/space/api/box/stream/download/asynccode/?code=N2E1ZGQ3ZTg0MTIyNjZiNWRlMTgxZjYwNDc2YjA4MGNfSXVFNldmM0E3dGZ5Rk5qcHJtd3gydjVVdHU4Z3U4QmNfVG9rZW46R3hMSGJhSDZBb2F3WER4bTlHbGNMSDIwbklmXzE3ODExNDgwMzU6MTc4MTE1MTYzNV9WNA&add_watermark=true&scene_type=CCM)

- 首先第一点，我们现在所开发的项目，一般都不会只部署在一台服务器上，因为一台服务器会存在一个很大的问题，就是单点故障。所谓单点故障，指的就是一旦这台服务器挂了，整个应用都没法访问了。

![img](https://heuqqdmbyk.feishu.cn/space/api/box/stream/download/asynccode/?code=MDU4MjVjNzM2OTdhMzUxNjkzMDM4NjJjM2M1MDA0NzRfZzBMMHVuUGlPd0dnc1ozSFNsdE8wc3gwa2pBODlYVlRfVG9rZW46Q05HMWIzbUVob3ZuY254UU84SGMwa2kxblV0XzE3ODExNDgwMzU6MTc4MTE1MTYzNV9WNA&add_watermark=true&scene_type=CCM)

- 所以在现在的企业项目开发当中，最终部署的时候都是以集群的形式来进行部署，也就是同一个项目它会部署多份。比如这个项目我们现在就部署了 3 份。
- 而用户在访问的时候，到底访问这三台其中的哪一台？其实用户在访问的时候，他会访问一台前置的服务器，我们叫负载均衡服务器，我们在后面项目当中会详细讲解。目前大家先有一个印象负载均衡服务器，它的作用就是将前端发起的请求均匀的分发给后面的这三台服务器。

![img](https://heuqqdmbyk.feishu.cn/space/api/box/stream/download/asynccode/?code=MjVkNjE2OGFkZDAxZDY1MjNhNjhlOGJmMDVkMWQ0MjRfMFFUVFdEeVZocFhhWkZRYjFoa0RGSDJBenR2Y0E3SXNfVG9rZW46U0dGVWJhS1h2bzQ1VTl4UklDbGM1OVA4blFoXzE3ODExNDgwMzU6MTc4MTE1MTYzNV9WNA&add_watermark=true&scene_type=CCM)

- 此时假如我们通过 session 来进行会话跟踪，可能就会存在这样一个问题。用户打开浏览器要进行登录操作，此时会发起登录请求。登录请求到达负载均衡服务器，将这个请求转给了第一台 Tomcat 服务器。

Tomcat 服务器接收到请求之后，要获取到会话对象session。获取到会话对象 session 之后，要给浏览器响应数据，最终在给浏览器响应数据的时候，就会携带这么一个 cookie 的名字，就是 JSESSIONID ，下一次再请求的时候，是不是又会将 Cookie 携带到服务端？

好。此时假如又执行了一次查询操作，要查询部门的数据。这次请求到达负载均衡服务器之后，负载均衡服务器将这次请求转给了第二台 Tomcat 服务器，此时他就要到第二台 Tomcat 服务器当中。根据JSESSIONID 也就是对应的 session 的 ID 值，要找对应的 session 会话对象。

我想请问在第二台服务器当中有没有这个ID的会话对象 Session， 是没有的。此时是不是就出现问题了？我同一个浏览器发起了 2 次请求，结果获取到的不是同一个会话对象，这就是Session这种会话跟踪方案它的缺点，在服务器集群环境下无法直接使用Session。



代码基本实现

```java
package com.company.controller;

import com.company.pojo.Result;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
public class SessionController {
    // 存值
    @GetMapping("/s1")
    public Result session1(HttpSession session){
        log.info("HttpSession-s1: {}", session.hashCode());

        session.setAttribute("loginUser", "tom"); //往session中存储数据
        return Result.success();
    }

    // 取值
    @GetMapping("/s2")
    public Result session2(HttpSession session){
        log.info("HttpSession-s2: {}", session.hashCode());

        Object loginUser = session.getAttribute("loginUser"); //从session中获取数据
        log.info("loginUser: {}", loginUser);
        return Result.success(loginUser);
    }
}
```



小结

![image-20260611112824538](Images/image-20260611112824538.png)



#### JWT令牌--会话技术的解决方案

如果通过令牌技术来跟踪会话，我们就可以在浏览器发起请求。在请求登录接口的时候，如果登录成功，我就可以生成一个令牌，令牌就是用户的合法身份凭证。接下来我在响应数据的时候，我就可以直接将令牌响应给前端。

接下来我们在前端程序当中接收到令牌之后，就需要将这个令牌存储起来。这个存储可以存储在 cookie 当中，也可以存储在其他的存储空间(比如：localStorage)当中。

接下来，在后续的每一次请求当中，都需要将令牌携带到服务端。携带到服务端之后，接下来我们就需要来校验令牌的有效性。如果令牌是有效的，就说明用户已经执行了登录操作，如果令牌是无效的，就说明用户之前并未执行登录操作。

此时，如果是在同一次会话的多次请求之间，我们想共享数据，我们就可以将共享的数据存储在令牌当中就可以了。

![image-20260611150311461](Images/image-20260611150311461.png)

缺点是需要程序员自己实现：

​	令牌的生成

​	令牌怎么样响应给客户端浏览器

​	响应给客户端浏览器之后，前端如何将令牌存储，以及后续的每一次请求当中，如何将令牌携带到服务器端

​	携带到服务器端后如何对令牌进行校验



JWT令牌最典型的应用场景就是登录认证：

1. 在浏览器发起请求来执行登录操作，此时会访问登录的接口，如果登录成功之后，我们需要生成一个jwt令牌，将生成的 jwt令牌返回给前端。
2. 前端拿到jwt令牌之后，会将jwt令牌存储起来。在后续的每一次请求中都会将jwt令牌携带到服务端。
3. 服务端统一拦截请求之后，先来判断一下这次请求有没有把令牌带过来，如果没有带过来，直接拒绝访问，如果带过来了，还要校验一下令牌是否是有效。如果有效，就直接放行进行请求的处理。

在JWT登录认证的场景中我们发现，整个流程当中涉及到两步操作：

1. 在登录成功之后，要生成令牌。
2. 每一次请求当中，要接收令牌并对令牌进行校验。



##### 概要

- JWT全称 JSON Web Token （官网：https://jwt.io/），定义了一种简洁的、自包含的格式，用于在通信双方以json数据格式安全的传输信息。由于数字签名的存在，这些信息是可靠的。
  - 简洁：是指jwt就是一个简单的字符串。可以在请求参数或者是请求头当中直接传递。
  - 自包含：指的是jwt令牌，看似是一个随机的字符串，但是我们是可以根据自身的需求在jwt令牌中存储自定义的数据内容。如：可以直接在jwt令牌中存储用户的相关信息。
  - 简单来讲，jwt就是将原始的json数据格式进行了安全的封装，这样就可以直接基于jwt在通信双方安全的进行信息传输了。
- Jwt的组成：（JWT令牌由三个部分组成，三个部分之间使用英文的点来分割）
  - 签名的目的就是为了防jwt令牌被篡改，而正是因为jwt令牌最后一个部分数字签名的存在，所以整个jwt 令牌是非常安全可靠的。一旦jwt令牌当中任何一个部分、任何一个字符被篡改了，整个令牌在校验的时候都会失败，所以它是非常安全可靠的。

![image-20260611155749331](Images/image-20260611155749331.png)

JWT是如何将原始的JSON格式数据，转变为字符串的呢？

- 其实在生成JWT令牌时，会对JSON格式的数据进行一次编码：进行base64编码
- Base64：是一种基于64个可打印的字符来表示二进制数据的编码方式。既然能编码，那也就意味着也能解码。所使用的64个字符分别是A到Z、a到z、 0- 9，一个加号，一个斜杠，加起来就是64个字符。任何数据经过base64编码之后，最终就会通过这64个字符来表示。当然还有一个符号，那就是等号。等号它是一个补位的符号
- 需要注意的是Base64是编码方式，而不是加密方式。



##### Jwt令牌-生成/解析

1、Java中需要引入jjwt的依赖

```xml
<properties>
    <jjwt.version>0.12.6</jjwt.version>
</properties>

<dependencies>
    <!-- JJWT API（编译期可见） -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>${jjwt.version}</version>
    </dependency>

    <!-- JJWT 实现（仅运行时需要） -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>${jjwt.version}</version>
        <scope>runtime</scope>
    </dependency>

    <!-- JSON 序列化适配器：Jackson（仅运行时） -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>${jjwt.version}</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>

<!-- JJWT 0.12.6（与 Spring Boot 3.5.14 + JDK 21 完全兼容） -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```



2、调用官方提供的工具类Jwts来生成或解析jwt令牌

JwtDemo From AI

```java
package com.company.utils;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import lombok.extern.slf4j.Slf4j;

import javax.crypto.SecretKey;
import java.util.Date;
import java.util.Map;

/**
 * JWT 工具类
 * 用于生成、解析和验证 JWT 令牌
 *
 * @author zy
 */
@Slf4j
public class JwtUtils {

    /**
     * JWT 签名密钥（使用 HS256 算法，自动生成 256 位安全密钥）
     * 该密钥在应用启动时生成，整个应用生命周期内保持不变
     */
    private static final SecretKey SECRET_KEY = Keys.secretKeyFor(io.jsonwebtoken.SignatureAlgorithm.HS256);

    /**
     * 默认令牌过期时间：1 小时（单位：毫秒）
     */
    private static final long DEFAULT_EXPIRATION = 3600 * 1000;

    /**
     * 生成 JWT 令牌
     *
     * @param claims     自定义声明数据（如用户ID、用户名等）
     * @param expiration 令牌过期时间（单位：毫秒），如果为 null 则使用默认过期时间
     * @return 生成的 JWT 令牌字符串
     */
    public static String generateToken(Map<String, Object> claims, Long expiration) {
        return Jwts.builder()
                // 设置自定义声明（载荷部分）
                .claims(claims)
                // 设置过期时间
                .expiration(new Date(System.currentTimeMillis() + (expiration != null ? expiration : DEFAULT_EXPIRATION)))
                // 使用密钥进行签名
                .signWith(SECRET_KEY)
                // 生成并压缩令牌
                .compact();
    }

    /**
     * 生成 JWT 令牌（使用默认过期时间 1 小时）
     *
     * @param claims 自定义声明数据（如用户ID、用户名等）
     * @return 生成的 JWT 令牌字符串
     */
    public static String generateToken(Map<String, Object> claims) {
        return generateToken(claims, DEFAULT_EXPIRATION);
    }

    /**
     * 解析 JWT 令牌
     *
     * @param token JWT 令牌字符串
     * @return Claims 对象，包含令牌中的所有声明信息
     * @throws RuntimeException 当令牌无效、过期或签名不匹配时抛出异常
     */
    public static Claims parseToken(String token) {
        try {
            return Jwts.parser()
                    // 设置验证密钥（必须与生成时使用的密钥相同）
                    .verifyWith(SECRET_KEY)
                    // 构建解析器
                    .build()
                    // 解析并验证签名后的令牌
                    .parseSignedClaims(token)
                    // 获取载荷部分（Claims）
                    .getPayload();
        } catch (Exception e) {
            log.error("JWT令牌解析失败: {}", e.getMessage());
            throw new RuntimeException("无效的JWT令牌", e);
        }
    }

    /**
     * 从 JWT 令牌中获取指定字段的值
     *
     * @param token JWT 令牌字符串
     * @param key   字段名称（如 "id"、"username" 等）
     * @param type  字段类型的 Class 对象（如 Integer.class、String.class）
     * @param <T>   泛型类型
     * @return 指定字段的值
     */
    public static <T> T getClaim(String token, String key, Class<T> type) {
        Claims claims = parseToken(token);
        return claims.get(key, type);
    }

    /**
     * 检查 JWT 令牌是否已过期
     *
     * @param token JWT 令牌字符串
     * @return true-令牌已过期或无效；false-令牌有效
     */
    public static boolean isTokenExpired(String token) {
        try {
            Claims claims = parseToken(token);
            // 比较过期时间与当前时间
            return claims.getExpiration().before(new Date());
        } catch (Exception e) {
            // 解析失败也视为过期/无效
            return true;
        }
    }
}
```

****

常用方法

- `<K extends Key> JwtBuilder signWith(K key, SecureDigestAlgorithm<? super K, ?> alg) throws InvalidKeyException;`
  - 主要用于非对称加密算法（如RSA、ECDSA）
  - 在非对称加密中，算法（如 RS256）是由密钥的类型（私钥）决定的，通常不需要手动指定。但在某些复杂场景下，你可能需要显式覆盖默认算法
  - 参数一：K
    - 泛型。代表具体的密钥对象（如 `PrivateKey`或 `SecretKey`）
  - 参数二：SecureDigestAlgorithm
    - 代表要使用的特定签名算法实例
      - 如：Jwts.SIG.RS512
  - JJWT 会检查你传入的**密钥类型 `K`** 是否与**算法**兼容。如果兼容则签名成功，否则编译报错或运行报错。这利用了 Java 泛型的类型安全检查。
- `JwtBuilder signWith(Key key) throws InvalidKeyException;`
  - 推荐且常用的通用签名方法
  - 如HMAC对称加密（如HS256）
  - 参数：key
    - 标准的 Java 顶层接口（`java.security.Key`）。
    - 在 HMAC 场景中，实际传入的是 `javax.crypto.SecretKey`对象。
  - 当只传入一个 `Key`对象时，JJWT 会自动根据**密钥的长度（Strength）**来为匹配最合适的、最强的安全算法。
    - 如果你的 `SecretKey`是 256 位（32字节），JJWT 会自动使用 `HS256`。
    - 如果是 384 位（48字节），自动使用 `HS384`。
    - 如果是 512 位（64字节），自动使用 `HS512`。
    - **优势**：不仅代码最简洁，而且避免了手动写错算法字符串的风险。同时，它也会拒绝使用不符合 RFC 安全最低要求的弱密钥



示例代码

```java
package com.company;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import org.junit.jupiter.api.Test;

import java.util.Date;
import java.util.HashMap;
import java.util.Map;

public class JwtTest {

    /*
     * 生成Jwt令牌
     * */
    @Test
    public void jwtTest() {
        Map<String, Object> dataMap = new HashMap<>();
        dataMap.put("id", 1);
        dataMap.put("username", "admin");
        String jwt = Jwts.builder()
                // 签发者
                .issuer("zy")
                // 添加自定义信息
                .claims(dataMap)
                // 令牌过期时间
                .expiration(new Date(System.currentTimeMillis() + 3600 * 1000))
                // 自动根据密钥的长度
                .signWith(Keys.hmacShaKeyFor("your-base64-encoded-secret-key-here".getBytes()))
                // 生成令牌
                .compact();
        System.out.println(jwt);
    }

    /*
     * 解析令牌
     * eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ6eSIsImlkIjoxLCJ1c2VybmFtZSI6ImFkbWluIiwiZXhwIjoxNzgxMTcyOTM4fQ.n1bUcSprqUo5r286pQIbBtMbXu6vXZ-cNymmF1610CA
     * */
    @Test
    public void testParseJwt() {
        String token = "eyJhbGciOiJIUzI1NiJ8.eyJpc3MiOiJ6eSIsImlkIjoxLCJ1c2VybmFtZSI6ImFkbWluIiwiZXhwIjoxNzgxMTcyOTM4fQ.n1bUcSprqUo5r286pQIbBtMbXu6vXZ-cNymmF1610CA";

        // 创建解析器
        Claims claims = Jwts.parser()
                // 设置密钥（必须与生成时使用的密钥相同）
                .verifyWith(Keys.hmacShaKeyFor("your-base64-encoded-secret-key-here".getBytes()))
                // 必须先根据密钥构造解析器，才能解析令牌
                .build()
                // 解析令牌
                .parseSignedClaims(token)
                // 获取载荷部分
                .getPayload();

        // 获取签发者
        String issuer = claims.getIssuer();
        System.out.println("签发者: " + issuer);

        // 获取自定义字段
        Integer id = claims.get("id", Integer.class);
        String username = claims.get("username", String.class);
        System.out.println("ID: " + id);
        System.out.println("用户名: " + username);

        // 获取过期时间
        Date expiration = claims.getExpiration();
        System.out.println("过期时间: " + expiration);

        // 获取所有声明
        System.out.println("所有声明: " + claims);
    }
}
```

- JWT校验时使用的签名秘钥，必须和生成JWT令牌时使用的秘钥是配套的。
- 如果JWT令牌解析校验时报错，则说明 JWT令牌被篡改 或 失效了，令牌非法。 

小结

![image-20260611185548272](Images/image-20260611185548272.png)



##### 服务器端生成令牌后给前端下发令牌

服务器端生成令牌之后，还需要将令牌下发给客户端浏览器。客户端就会将这个令牌存储起来，然后在后续的每一次请求当中，都需要将这个令牌携带到服务器端。

服务器端拦截到前端发起的请求之后，就需要校验请求当中所携带的令牌的有效性。令牌有效则放行，无效则响应错误的结果



示例代码

EmpServiceImpl

```java
    /*
    * 登录功能
    * */
    @Override
    public LoginInfo login(Emp emp) {
        // 1、调用mapper接口查询员工信息
        Emp e = empMapper.selectByUsernameAndPassword(emp);
        // 2、判断：如果存在这个员工，那就返回成功的信息
        if (e != null){
            // 3、生成jwt令牌
            Map<String, Object> claims = new HashMap<>();
            claims.put("id", e.getId());
            claims.put("username", e.getUsername());
            String jwt = JwtUtils.generateToken(claims);
            return new LoginInfo(e.getId(), e.getUsername(), e.getName(),jwt);
        }
        // 3、不存在则返回null
        return null;
    }
```





#### 过滤器Filter --校验解决方案一

##### 概要

什么是Filter？

- Filter表示过滤器，是 JavaWeb三大组件(Servlet、Filter、Listener)之一。
- 过滤器可以把对资源的请求拦截下来，从而实现一些特殊的功能
  - 使用了过滤器之后，要想访问web服务器上的资源，必须先经过滤器，过滤器处理完毕之后，才可以访问对应的资源。
- 过滤器一般完成一些通用的操作，比如：登录校验、统一编码处理、敏感字符处理等。

![image-20260612104550939](Images/image-20260612104550939.png)

##### 快速入门

![image-20260612105135526](Images/image-20260612105135526.png)

实例代码

DemoFilter

新增@WebFilter注解，以及其属性urlPatterns

```java
package com.company.filter;

import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

@Slf4j
@WebFilter(urlPatterns = "/*") // 拦截所有请求
public class DemoFilter implements Filter {

    //初始化方法, web服务器启动, 创建Filter实例时调用, 只调用一次
  	//通常是做一些环境的准备工作
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        log.info("init 初始化方法...");
    }

    //拦截到请求时,调用该方法,可以执行多次
    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        log.info("拦截到了请求...");
        // 放行
        filterChain.doFilter(servletRequest, servletResponse);
    }

    //销毁方法, web服务器关闭时调用, 只调用一次
  	//通常是做一些资源的释放、环境的清理
    @Override
    public void destroy() {
        log.info("destroy 销毁方法...");
    }
}
```

- init方法：过滤器的初始化方法。在web服务器启动的时候会自动的创建Filter过滤器对象，在创建过滤器对象的时候会自动调用init初始化方法，这个方法只会被调用一次。
- doFilter方法：这个方法是在每一次拦截到请求之后都会被调用，所以这个方法是会被调用多次的，每拦截到一次请求就会调用一次doFilter()方法。
- destroy方法： 是销毁的方法。当我们关闭服务器的时候，它会自动的调用销毁方法destroy，而这个销毁方法也只会被调用一次。





SpringBootApplication

新增了@ServletComponentScan注解：表示开启了SpringBoot对Servlet的组件支持

```java
package com.company;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;

@ServletComponentScan // 开启了SpringBoot对Servlet的组件支持
@SpringBootApplication
public class TliasWebManagementApplication {

    public static void main(String[] args) {
        SpringApplication.run(TliasWebManagementApplication.class, args);
    }

}
```



小结

![image-20260612111308783](Images/image-20260612111308783.png)



##### 登录校验

利用Filter过滤器对请求进行拦截校验

先思考

1. 所有的请求拦截到之后，都需要校验令牌吗？
   1. 一般注册、登录这种是不需要的
2. 拦截到请求后，什么情况下才可以放行，执行业务操作？
   1. 有令牌，且令牌校验通过（合法）；否则都返回未登录错误结果（在tlias中需要响应401状态码）

****

令牌校验Filter-流程

![image-20260612163137559](Images/image-20260612163137559.png)

示例代码

```java
package com.company.filter;

import com.company.utils.JwtUtils;
import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

@Slf4j
@WebFilter(urlPatterns = "/*")
public class TokenFilter implements Filter {
    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) servletRequest;
        HttpServletResponse response = (HttpServletResponse) servletResponse;
        // 1、获取请求路径
        // 从request中获取
        // 通过此方法获取的是uri资源的访问路径/emps/login，url是完整的路径
        String requestURI = request.getRequestURI();

        // 2、判断是否是登录（注册这类）请求，如果路径中包含/login，说明是登录操作，放行
        if (requestURI.contains("/login")){
            log.info("登录请求，放行");
            filterChain.doFilter(servletRequest, servletResponse);
            return;
        }

        // 3、获取请求头中的token
        String token = request.getHeader("token");

        // 4、判断token是否存在，如果不存在说明用户未登录，返回401状态码
        if (token == null || token.isEmpty()){
            log.info("令牌为空，响应401");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 5、如果token存在，校验令牌，校验失败返回401状态码
        try {
            JwtUtils.parseToken(token);
        } catch (Exception e) {
            log.info("令牌非法，响应401");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 6、校验通过则放行
        log.info("令牌合法，放行");
        filterChain.doFilter(servletRequest, servletResponse);
    }
}
```



##### 详解（执行流程、拦截路径、过滤器链）

###### 执行流程

![image-20260612180810157](Images/image-20260612180810157.png)

过滤器当中我们拦截到了请求之后，如果希望继续访问后面的web资源，就要执行放行操作，放行就是调用 FilterChain对象当中的doFilter()方法，在调用doFilter()这个方法之前所编写的代码属于放行之前的逻辑。

在放行后访问完 web 资源之后还会回到过滤器当中，回到过滤器之后如有需求还可以执行放行之后的逻辑，放行之后的逻辑我们写在doFilter()这行代码之后。

![image-20260612181159474](Images/image-20260612181159474.png)

###### 拦截路径

Filter可以根据需求，配置不同的拦截资源路径

@WebFilter(urlPatterns = "路径")

![image-20260612185424416](Images/image-20260612185424416.png)



###### 过滤器链

介绍：一个Web应用中，可以配置多个过滤器，这多个过滤器就形成了一个<span style="color:red;">过滤器链</span>。

顺序：注解配置的Filter，优先级是按照过滤器类名（字符串）的自然排序

![image-20260612190436202](Images/image-20260612190436202.png)

在我们web服务器当中，定义了两个过滤器，这两个过滤器就形成了一个过滤器链。

而这个链上的过滤器在执行的时候会一个一个的执行，会先执行第一个Filter，放行之后再来执行第二个Filter，如果执行到了最后一个过滤器放行之后，才会访问对应的web资源。

访问完web资源之后，按照我们刚才所介绍的过滤器的执行流程，还会回到过滤器当中来执行过滤器放行后的逻辑，而在执行放行后的逻辑的时候，顺序是反着的。

先要执行过滤器2放行之后的逻辑，再来执行过滤器1放行之后的逻辑，最后在给浏览器响应数据。 

其中：过滤器链中的过滤器越多，执行性能越低



###### 小结

![image-20260612191423676](Images/image-20260612191423676.png)











#### 拦截器Interceptor --校验解决方案二

##### 概要

什么是拦截器？

- 是一种动态拦截方法调用的机制，类似于过滤器。
- 拦截器是Spring框架中提供的，用来动态拦截控制器方法的执行。
- 拦截器的作用：拦截请求，在指定方法调用前后，根据业务需要执行预先设定的代码。

![image-20260612193527519](Images/image-20260612193527519.png)

在拦截器当中，我们通常也是做一些通用性的操作，比如：我们可以通过拦截器来拦截前端发起的请求，将登录校验的逻辑全部编写在拦截器当中。在校验的过程当中，如发现用户登录了(携带JWT令牌且是合法令牌)，就可以直接放行，去访问spring当中的资源。如果校验时发现并没有登录或是非法令牌，就可以直接给前端响应未登录的错误信息。

##### 快速入门



![image-20260612194043053](Images/image-20260612194043053.png)



示例代码

DemoInterceptor

实现HandlerInterceptor接口

```java
package com.company.interceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.jetbrains.annotations.Nullable;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.ModelAndView;

@Slf4j
@Component // Spring提供，需要交给IOC容器管理
public class DemoInterceptor implements HandlerInterceptor {
    // 在目标资源方法运行之前运行
    // 返回值true：放行；false 不放行
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        log.info("preHandle ..");
        return true;
    }

    // 在目标资源方法运行之后运行
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable ModelAndView modelAndView) throws Exception {
        log.info("postHandle ..");
    }

    // 在视图渲染完毕之后运行
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, @Nullable Exception ex) throws Exception {
        log.info("afterCompletion ..");
    }
}
```



WebConfig

新增注解@Configuration

实现WebMvcConfigurer接口

```java
package com.company.config;

import com.company.interceptor.DemoInterceptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Autowired
    private DemoInterceptor demoInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // /**表示拦截所有请求
        registry.addInterceptor(demoInterceptor).addPathPatterns("/**");
    }
}
```



小结

![image-20260612195943860](Images/image-20260612195943860.png)





##### 登录校验

思路和过滤器一致

![image-20260613115445792](Images/image-20260613115445792.png)

代码实现也几乎没有差异。

区别在于，拦截器放行只需要通过返回值控制

TokenInterceptor

```java
package com.company.interceptor;

import com.company.utils.JwtUtils;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

@Slf4j
@Component
public class TokenInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // 1、获取请求路径
        // 从request中获取
        // 通过此方法获取的是uri资源的访问路径/emps/login，url是完整的路径
        String requestURI = request.getRequestURI();

        // 2、判断是否是登录（注册这类）请求，如果路径中包含/login，说明是登录操作，放行
        if (requestURI.contains("/login")){
            log.info("登录请求，放行");
            return true;
        }

        // 3、获取请求头中的token
        String token = request.getHeader("token");

        // 4、判断token是否存在，如果不存在说明用户未登录，返回401状态码
        if (token == null || token.isEmpty()){
            log.info("令牌为空，响应401");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false;
        }

        // 5、如果token存在，校验令牌，校验失败返回401状态码
        try {
            JwtUtils.parseToken(token);
        } catch (Exception e) {
            log.info("令牌非法，响应401");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false;
        }

        // 6、校验通过则放行
        log.info("令牌合法，放行");
        return true;
    }
}
```



WebConfig

```java
package com.company.config;

import com.company.interceptor.DemoInterceptor;
import com.company.interceptor.TokenInterceptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    /*@Autowired
    private DemoInterceptor demoInterceptor;*/

    @Autowired
    private TokenInterceptor tokenInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // /**表示拦截所有请求
        registry.addInterceptor(tokenInterceptor).addPathPatterns("/**");
    }
}
```





##### 详解（拦截路径、执行流程）

###### 拦截路径

拦截器可以根据需求，配置不同的拦截路径

![image-20260613143148059](Images/image-20260613143148059.png)

```java
package com.company.config;

import com.company.interceptor.TokenInterceptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Autowired
    private TokenInterceptor tokenInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // /**表示拦截所有请求
        registry.addInterceptor(tokenInterceptor)
                .addPathPatterns("/**")
                // 表示/login路径不拦截
                .excludePathPatterns("/login");
    }
}
```

常见拦截路径的设置

![image-20260613143207917](Images/image-20260613143207917.png)



###### 执行流程

如果过滤器和拦截器同时存在，他们之间又是如何工作的？

![image-20260613145847299](Images/image-20260613145847299.png)

- 当我们打开浏览器来访问部署在web服务器当中的web应用时，此时我们所定义的过滤器会拦截到这次请求。拦截到这次请求之后，它会先执行放行前的逻辑，然后再执行放行操作。而由于我们当前是基于springboot开发的，所以放行之后是进入到了spring的环境当中，也就是要来访问我们所定义的controller当中的接口方法。
- Tomcat并不识别所编写的Controller程序，但是它识别Servlet程序，所以在Spring的Web环境中提供了一个非常核心的Servlet：DispatcherServlet（前端控制器），所有请求都会先进行到DispatcherServlet，再将请求转给Controller。
- 当我们定义了拦截器后，会在执行Controller的方法之前，请求被拦截器拦截住。执行`preHandle()`方法，这个方法执行完成后需要返回一个布尔类型的值，如果返回true，就表示放行本次操作，才会继续访问controller中的方法；如果返回false，则不会放行（controller中的方法也不会执行）。
- 在controller当中的方法执行完毕之后，再回过来执行`postHandle()`这个方法以及`afterCompletion()` 方法，然后再返回给DispatcherServlet，最终再来执行过滤器当中放行后的这一部分逻辑的逻辑。执行完毕之后，最终给浏览器响应数据。



以上就是拦截器的执行流程。通过执行流程分析，已经清楚了过滤器和拦截器之间的区别，其实它们之间的区别主要是两点：

- **接口规范不同：过滤器需要实现Filter接口，而拦截器需要实现HandlerInterceptor接口**。
- **拦截范围不同：过滤器Filter会拦截所有的资源，而Interceptor只会拦截Spring环境中的资源**。



###### 小结

![image-20260613150107228](Images/image-20260613150107228.png)












# AOP思想

AOP是Spring第二大核心

## 1.概要

AOP：Aspect Oriented Programming（<span style="color:red;">面向切面编程、面向方面编程</span>），简单理解：面向切面编程就是<span style="color:red;">面向特定方法编程</span>

场景：Tlias案例中部分业务方法运行较慢，定位执行耗时较长的方法，此时需要统计每一个业务方法的执行耗时

原始方法：在每一个业务方法运行之前，记录这个方法运行的开始时间。在这个方法运行完毕之后，再来记录这个方法运行的结束时间。拿结束时间减去开始时间，不就是这个方法的执行耗时吗？

针对某一个或者某几个方法进行编程这一类的场景，就可以借助于AOP来简化这一块的，如下图所示

![image-20260615102344233](Images/image-20260615102344233.png)

优势：

​	1、减少重复代码

​		不需要在业务方法中定义大量的重复性的代码，只需要将重复性的代码抽取到AOP程序中即可。

​	2、代码无侵入

​		在基于AOP实现这些业务功能时，对原有的业务代码是没有任何侵入的，不需要修改任何的业务代码。

​	3、提高开发效率

​	4、维护方便



<span style="color:red;">AOP是一种思想，而在Spring框架中，对这种思想进行了实现，那我们要学习的就是Spring AOP</span>。



## 2.AOP基础

### 快速入门

需求：统计所有业务层方法的执行耗时

步骤：

![image-20260615105155886](Images/image-20260615105155886.png)



1、导入AOP依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

2、编写AOP程序

```java
@Component
@Aspect //当前类为切面类
@Slf4j
public class RecordTimeAspect {

    @Around("execution(* com.company.service.impl.DeptServiceImpl.*(..))")
    public Object recordTime(ProceedingJoinPoint pjp) throws Throwable {
        //记录方法执行开始时间
        long begin = System.currentTimeMillis();

        //执行原始方法
        Object result = pjp.proceed();

        //记录方法执行结束时间
        long end = System.currentTimeMillis();

        //计算方法执行耗时
      	//pjp.getSignature()获取的是方法的签名（简单理解就是方法名字，这样能更具体看到方法的耗时）
        log.info("方法 {} 执行耗时: {}毫秒", pjp.getSignature(), end-begin);
        return result;
    }
}
```



AOP的功能远不止记录业务方法耗时，常见的应用场景如下：

- 记录系统的操作日志
- 权限控制
- 事务管理
  - Spring事务管理，底层其实也是通过AOP来实现的，只要添加@Transactional注解之后，AOP程序自动会在原始方法运行前先来开启事务，在原始方法运行完毕之后提交或回滚事务



### AOP核心概念

- 连接点（JoinPoint）
  - 可以被AOP控制的方法（暗含方法执行时的相关信息）
  - ![image-20260615173252289](Images/image-20260615173252289.png)
    - 但实际上不止service层的方法，controller层和mapper层的方法同样能被AOP控制，这些也是连接点
  - 在SpringAOP提供的JoinPoint当中，封装了连接点方法在执行时的相关信息
- 通知（Advice）
  - 指那些重复的逻辑，也就是共性功能（最终体现为一个方法）
  - 也称为：通知方法
  - ![image-20260615173641599](Images/image-20260615173641599.png)
    - 以统计业务方法耗时为例：有了AOP之后，只需要将这部分重复的代码逻辑（共性的功能、共性的逻辑）统一的抽取到AOP程序当中，最终就形成了通知(方法)
- 切入点（PointCut）
  - 匹配连接点的条件，通知仅会在切入点方法执行时被应用
  - 简单理解就是：<span style="color:red;">实际</span>被AOP控制的方法就叫作切入点
  - 在通知中，我们所定义的共性功能到底要应用在哪些方法上？此时就涉及到了切入点pointcut的概念
    - ![image-20260615175356307](Images/image-20260615175356307.png)
    - 在aop的开发当中，我们通常会通过一个切入点表达式来描述切入点
  - 切入点一定是连接点，但是连接点不一定是切入点
    - 切入点的范围更小，连接点的范围更大
    - <span style="color:red;">切入点是实际被AOP控制的；连接点是可以被AOP控制的</span>。
      - 比如serviceImpl中的方法都可以作为连接点，但切入点表达式：`execution(* com.itheima.service.impl.DeptServiceImpl.list())`的时候，就表示AOP实际控制的只有list这个方法，只有这个方法可以称作切入点。
- 切面（Aspect）
  - 描述通知与切入点的对应关系（通知+切入点）
  - ![image-20260615182156826](Images/image-20260615182156826.png)
- 目标对象（Target）
  - 通知所应用对象
  - 根据切入点表达式：`execution(* com.itheima.service.impl.DeptServiceImpl.*(..))`可知，表示DeptServiceImpl这个类所产生的对象就是目标对象
  - ![image-20260615182906574](Images/image-20260615182906574.png)



### 执行流程

分析一下我们所定义的《通知》是如何与《目标对象》结合在一起，对目标对象当中的方法进行《功能增强》的

简单说就是：分析一下在入门程序中所定的这个通知方法recordTime()如何在指定的切入点方法运行的时候来执行这部分共性的功能，从而统计出每一个业务方法的执行耗时

****

首先需要知道的是：SpringAOP底层是基于动态代理技术来实现的

在代理对象中方法执行的逻辑就和AOP程序中的逻辑是一致的，代理对象中再将原始业务方法运行的这个结果直接返回

有了这个代理对象之后，会将这个代理对象交给Spring的IOC容器管理，在controller层中注入的service时（注入的就是这个代理对象）

那么在controller中调用的list方法就是这个代理对象的list()方法（因为这个list方法已经基于AOP对原业务方法list进行了功能增强，可以统计出业务方法的执行耗时了）

![image-20260615184623656](Images/image-20260615184623656.png)

SpringAOP旨在管理bean对象的过程中，主要通过底层的动态代理机制，对特定的方法进行编程。

## 3.AOP进阶

### 通知类型

常见有五类

- @Around（重点）
  - 环绕通知，此注解标注的通知方法在目标方法前、后都被执行
  - 该注解比较特殊，有如下注意事项
    - @Around环绕通知需要自己调用`ProceedingJoinPoint.proceed()`来让原始方法执行，其他通知不需要考虑目标方法执行
    - @Around环绕通知方法的返回值，必须指定为Object，来接收原始方法的返回值
- @Before
  - 前置通知，此注解标注的通知方法在目标方法前被执行
- @After
  - 后置通知，此注解标注的通知方法在目标方法后被执行，无论是否有异常都会执行
- @AfterReturning
  - 返回后通知，此注解标注的通知方法在目标方法后被执行，有异常则不会执行
- @AfterThrowing
  - 异常后通知，此注解标注的通知方法发生异常后执行（但只有在出现异常后才会运行这种通知类型）



实例代码

```java
package com.company.aop;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.*;
import org.springframework.stereotype.Component;

@Slf4j
@Aspect
@Component
public class MyAspect1 {

    // 前置通知
    @Before("execution(* com.company.service.impl.DeptServiceImpl.findAll())")
    public void before(){
        log.info("before ..");
    }

    // 环绕通知
    @Around("execution(* com.company.service.impl.DeptServiceImpl.findAll())")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        log.info("around before ..");
        Object result = pjp.proceed();
        log.info("around after ..");
        return result;
    }

    // 后置通知
    @After("execution(* com.company.service.impl.DeptServiceImpl.findAll())")
    public void after(){
        log.info("after ..");
    }

    // 返回后通知
    @AfterReturning("execution(* com.company.service.impl.DeptServiceImpl.findAll())")
    public void afterReturning(){
        log.info("afterReturning ..");
    }

    // 异常后通知
    @AfterThrowing("execution(* com.company.service.impl.DeptServiceImpl.findAll())")
    public void afterThrowing(){
        log.info("afterThrowing ..");
    }
}
```

运行结果

无异常

```txt
2026-06-15 19:43:53.881 [http-nio-8080-exec-5] [INFO ] c.c.interceptor.TokenInterceptor : 令牌合法，放行
2026-06-15 19:43:53.882 [http-nio-8080-exec-5] [INFO ] com.company.aop.MyAspect1 : around before ..
2026-06-15 19:43:53.882 [http-nio-8080-exec-5] [INFO ] com.company.aop.MyAspect1 : before ..
Creating a new SqlSession
SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@57953b9c] was not registered for synchronization because synchronization is not active
JDBC Connection [HikariProxyConnection@1498603294 wrapping com.mysql.cj.jdbc.ConnectionImpl@61d2f9b8] will not be managed by Spring
==>  Preparing: select id, name, create_time, update_time from dept order by update_time desc
==> Parameters: 
<==    Columns: id, name, create_time, update_time
<==        Row: 8, 财务部, 2026-05-23 19:15:46, 2026-05-26 14:29:10
<==        Row: 2, 教研部, 2026-05-23 19:14:15, 2026-05-23 19:14:15
<==        Row: 3, 咨询部, 2024-09-25 09:47:40, 2024-09-30 21:26:24
<==        Row: 1, 学工部, 2024-09-25 09:47:40, 2024-09-25 09:47:40
<==        Row: 4, 就业部, 2024-09-25 09:47:40, 2024-09-25 09:47:40
<==        Row: 5, 人事部, 2024-09-25 09:47:40, 2024-09-25 09:47:40
<==      Total: 6
Closing non transactional SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@57953b9c]
2026-06-15 19:43:53.894 [http-nio-8080-exec-5] [INFO ] com.company.aop.MyAspect1 : afterReturning ..
2026-06-15 19:43:53.895 [http-nio-8080-exec-5] [INFO ] com.company.aop.MyAspect1 : after ..
2026-06-15 19:43:53.895 [http-nio-8080-exec-5] [INFO ] com.company.aop.MyAspect1 : around after ..
```

有异常

- @AfterReturning标识的通知方法不会执行，@AfterThrowing标识的通知方法执行了
- @Around环绕通知中原始方法调用时有异常，通知中的环绕后的代码逻辑也不会在执行了 （因为原始方法调用已经出异常了）

```txt
2026-06-15 19:48:46.568 [http-nio-8080-exec-3] [INFO ] c.c.interceptor.TokenInterceptor : 令牌合法，放行
2026-06-15 19:48:46.571 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : around before ..
2026-06-15 19:48:46.571 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : before ..
2026-06-15 19:48:46.571 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : afterThrowing ..
2026-06-15 19:48:46.571 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : after ..
2026-06-15 19:48:46.573 [http-nio-8080-exec-3] [ERROR] c.c.exception.GlobalExceptionHandler : 全局异常处理器，拦截到异常
java.lang.ArithmeticException: / by zero
```



通过示例代码可知，切入点表达式需要写5次，此时可以用注解@Pointcut，将公共的切点表达式抽取出来，需要用到时引用该切点表达式

#### @Pointcut

该注解到作用是将公共的切点表达式抽取出来，需要用到时引用该切点表达式即可

![image-20260615195520404](Images/image-20260615195520404.png)



#### 小结

![image-20260615200023365](Images/image-20260615200023365.png)



### 通知顺序

当在项目开发当中，我们定义了多个切面类，而多个切面类中多个切入点都匹配到了同一个目标方法。此时当目标方法在运行的时候，这多个切面类当中的这些通知方法都会运行。

此时我们就有一个疑问，这多个通知方法到底哪个先运行，哪个后运行？ 

通知顺序就是研究同一个类型的多个通知方法在执行的时候它的先后顺序问题



执行顺序

- 不同切面类中，默认按照切面类的<span style="color:red;">类名字母排序</span>：
  - 目标方法<span style="color:red;">前</span>的通知方法
    - 字母排名靠前的<span style="color:red;">先</span>执行
    - ![image-20260615200846738](Images/image-20260615200846738.png)
  - 目标方法<span style="color:red;">后</span>的通知方法
    - 字母排名靠前的<span style="color:red;">后</span>执行
    - ![image-20260615200918278](Images/image-20260615200918278.png)



执行顺序确实是和类名有关系，但是这个切面类的类名一般都是和业务挂钩（比如统计耗时RecordTimeAspect）

此时通过类名控制顺序不是特别的方便

此时就可以通过注解@Order(数字)加在切面类上来控制顺序

- @Order(数字)
  - 目标方法<span style="color:red;">前</span>的通知方法
    - 数字小的<span style="color:red;">先</span>执行
  - 目标方法<span style="color:red;">后</span>的通知方法
    - 数字小的<span style="color:red;">后</span>执行



示例代码

```java
@Slf4j
@Component
@Aspect
@Order(2)  //切面类的执行顺序（前置通知：数字越小先执行; 后置通知：数字越小越后执行）
public class MyAspect2 {
    //前置通知
    @Before("execution(* com.itheima.service.*.*(..))")
    public void before(){
        log.info("MyAspect2 -> before ...");
    }

    //后置通知 
    @After("execution(* com.itheima.service.*.*(..))")
    public void after(){
        log.info("MyAspect2 -> after ...");
    }
}
```

```java
@Slf4j
@Component
@Aspect
@Order(3)  //切面类的执行顺序（前置通知：数字越小先执行; 后置通知：数字越小越后执行）
public class MyAspect3 {
    //前置通知
    @Before("execution(* com.itheima.service.*.*(..))")
    public void before(){
        log.info("MyAspect3 -> before ...");
    }

    //后置通知
    @After("execution(* com.itheima.service.*.*(..))")
    public void after(){
        log.info("MyAspect3 ->  after ...");
    }
}
```

```java
@Slf4j
@Component
@Aspect
@Order(1) //切面类的执行顺序（前置通知：数字越小先执行; 后置通知：数字越小越后执行）
public class MyAspect4 {
    //前置通知
    @Before("execution(* com.itheima.service.*.*(..))")
    public void before(){
        log.info("MyAspect4 -> before ...");
    }

    //后置通知
    @After("execution(* com.itheima.service.*.*(..))")
    public void after(){
        log.info("MyAspect4 -> after ...");
    }
}
```

运行结果

![image-20260615201726426](Images/image-20260615201726426.png)

**通知的执行顺序主要关注两点即可**：

1. **不同的切面类当中，默认情况下通知的执行顺序是与切面类的类名字母排序是有关系的**
2. **可以在切面类上面加上@Order注解，来控制不同的切面类通知的执行顺序**



### 切入点表达式

- 介绍
  - 描述切入点方法的一种表达式
- 作用
  - 用来决定项目中的哪些方法需要加入通知
- 常见形式
  - `execution(..)`
    - 根据方法的签名来匹配
    - 也是最常用的
  - `@annotation(..)`
    - 根据注解匹配



#### execution

- execution主要根据方法的返回值、包名、类名、方法名、方法参数等信息来匹配。语法如下：

- ![image-20260616110121482](Images/image-20260616110121482.png)

  - `execution(访问修饰符? 返回值 包名.类名.?方法名(方法参数) throws 异常?)`

    - 方法参数，如果是包装类型，需要写全类名
      - 比如：`execution(public void com.company.service.impl.DeptServiceImpl.deleteById(java.lang.Integer))`

  - 其中带`?`的表示可以省略的部分

    - 访问修饰符：可省略（比如：public protected）
    - 包名.类名：可省略（但<span style="color:red;">不推荐省略</span>）
    - throws异常：可省略（注意是方法上声明抛出的异常，不是实际抛出的异常）

  - 可以使用通配符描述切入点

    - `*`
      - 单个独立的任意符号，可以通配任意返回值、包名、类名、方法名、任意类型的一个参数，也可以通配包、类、方法名的一部份
      - ![image-20260616105855410](Images/image-20260616105855410.png)
    - `..`
      - 多个连续的任意符号，可以通配任意层级的包，或任意类型、任意个数的参数
      - ![image-20260616105915379](Images/image-20260616105915379.png)

  - 定义切入点表达式的时候，根据业务需要是可以加入逻辑运算符的（`且&&`和`或||`，还有`非!`）

    - ```java
      @Before("execution(* com.company.service.impl.DeptServiceImpl.findAll(..)) ||" +
              "execution(* com.company.service.impl.DeptServiceImpl.deleteById(..))")
      public void before(){
          log.info("before ..");
      }
      ```

    - 





小结

![image-20260616114035297](Images/image-20260616114035297.png)

3、书写建议

- 所有业务<span style="color:red;">方法名</span>在<span style="color:red;">命名</span>时尽量<span style="color:red;">规范</span>，方便切入点表达式快速匹配。
  - 如：查询方法就用：findXxx, selectXxx, queryXxx
  - 更新方法：updateXxx
- 描述切入点方法通常<span style="color:red;">基于接口描述</span>，而不是直接描述实现类，<span style="color:red;">增强拓展性</span>。
- 在满足业务需要的前提下，<span style="color:red;">尽量缩小切入点的匹配范围</span>。（因为匹配范围越大，性能越低）
  - 如：包名尽量不使用..，使用*匹配单个包



#### @annotation

切入点表达式，用于匹配表示有特定注解的方法

- @annotation(注解的全类名)
- ![image-20260616121320701](Images/image-20260616121320701.png)





### 连接点

连接点可以简单理解为可以被AOP控制的方法。

我们目标对象当中所有的方法是不是都是可以被AOP控制的方法。而在SpringAOP当中，连接点又特指方法的执行。

在Spring中用JoinPoint抽象了连接点，用它可以获得方法执行时的相关信息，如目标类名、方法名、方法参数等。

- 对于@Around环绕通知，获取连接点信息只能用使用 ProceedingJoinPoint

- ![image-20260616141819381](Images/image-20260616141819381.png)

- 对于其他四种通知，获取连接点信息只能使用JoinPoint，它是ProceedingJoinPoint的父类型

- ![image-20260616141935689](Images/image-20260616141935689.png)

- 示例代码

- ```java
  @Before("pt()")
  public void before(JoinPoint joinPoint){
      log.info("before ..");
      // 1、获取目标对象
      Object target = joinPoint.getTarget();
      log.info("获取目标对象: {}", target);
  
      // 2、获取目标类名
      String className = joinPoint.getTarget().getClass().getName();
      log.info("获取目标类名: {}", className);
  
      // 3、获取目标方法签名
      Signature signature = joinPoint.getSignature();
      log.info("获取目标方法签名: {}", signature);
  
      // 4、获取目标方法名
      String methodName = joinPoint.getSignature().getName();
      log.info("获取目标方法名: {}", methodName);
  
      // 5、获取目标方法运行参数
      Object[] args = joinPoint.getArgs();
      log.info("获取目标方法运行参数: {}", Arrays.toString(args));
  }
  ```

- 运行结果

- ```txt
  2026-06-16 14:40:40.935 [http-nio-8080-exec-2] [INFO ] o.a.c.c.C.[Tomcat].[localhost].[/] : Initializing Spring DispatcherServlet 'dispatcherServlet'
  2026-06-16 14:40:40.935 [http-nio-8080-exec-2] [INFO ] o.s.web.servlet.DispatcherServlet : Initializing Servlet 'dispatcherServlet'
  2026-06-16 14:40:40.936 [http-nio-8080-exec-2] [INFO ] o.s.web.servlet.DispatcherServlet : Completed initialization in 1 ms
  2026-06-16 14:40:40.988 [http-nio-8080-exec-2] [INFO ] c.company.controller.LoginController : 登录用户的信息：Emp(id=null, username=songjiang, password=123456, name=null, gender=null, phone=null, job=null, salary=null, image=null, entryDate=null, deptId=null, createTime=null, updateTime=null, deptName=null, exprList=null)
  Creating a new SqlSession
  SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@67686da5] was not registered for synchronization because synchronization is not active
  2026-06-16 14:40:41.000 [http-nio-8080-exec-2] [INFO ] com.zaxxer.hikari.HikariDataSource : HikariPool-1 - Starting...
  2026-06-16 14:40:41.088 [http-nio-8080-exec-2] [INFO ] com.zaxxer.hikari.pool.HikariPool : HikariPool-1 - Added connection com.mysql.cj.jdbc.ConnectionImpl@20aa5e7a
  2026-06-16 14:40:41.089 [http-nio-8080-exec-2] [INFO ] com.zaxxer.hikari.HikariDataSource : HikariPool-1 - Start completed.
  JDBC Connection [HikariProxyConnection@1428693417 wrapping com.mysql.cj.jdbc.ConnectionImpl@20aa5e7a] will not be managed by Spring
  ==>  Preparing: SELECT id, username, name FROM emp WHERE username = ? AND password = ?
  ==> Parameters: songjiang(String), 123456(String)
  <==    Columns: id, username, name
  <==        Row: 2, songjiang, 宋江
  <==      Total: 1
  Closing non transactional SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@67686da5]
  2026-06-16 14:41:18.341 [http-nio-8080-exec-3] [INFO ] c.c.interceptor.TokenInterceptor : 令牌合法，放行
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : around before ..
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : before ..
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : 获取目标对象: com.company.service.impl.DeptServiceImpl@1adc8b4c
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : 获取目标类名: com.company.service.impl.DeptServiceImpl
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : 获取目标方法签名: List com.company.service.impl.DeptServiceImpl.findAll()
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : 获取目标方法名: findAll
  2026-06-16 14:41:18.345 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : 获取目标方法运行参数: []
  Creating a new SqlSession
  SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@687b760d] was not registered for synchronization because synchronization is not active
  JDBC Connection [HikariProxyConnection@205460433 wrapping com.mysql.cj.jdbc.ConnectionImpl@20aa5e7a] will not be managed by Spring
  ==>  Preparing: select id, name, create_time, update_time from dept order by update_time desc
  ==> Parameters: 
  <==    Columns: id, name, create_time, update_time
  <==        Row: 8, 财务部, 2026-05-23 19:15:46, 2026-05-26 14:29:10
  <==        Row: 2, 教研部, 2026-05-23 19:14:15, 2026-05-23 19:14:15
  <==        Row: 3, 咨询部, 2024-09-25 09:47:40, 2024-09-30 21:26:24
  <==        Row: 1, 学工部, 2024-09-25 09:47:40, 2024-09-25 09:47:40
  <==        Row: 4, 就业部, 2024-09-25 09:47:40, 2024-09-25 09:47:40
  <==        Row: 5, 人事部, 2024-09-25 09:47:40, 2024-09-25 09:47:40
  <==      Total: 6
  Closing non transactional SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@687b760d]
  2026-06-16 14:41:18.352 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : afterReturning ..
  2026-06-16 14:41:18.353 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : after ..
  2026-06-16 14:41:18.353 [http-nio-8080-exec-3] [INFO ] com.company.aop.MyAspect1 : around after ..
  ```

- 



## 4.AOP案例

需求：将案例中增删改相关接口的操作日志记录到数据库表中

操作日志信息包含：操作人、操作时间、执行方法的全类名、执行方法名、方法运行时参数、返回值、方法执行时长

​	所记录的日志信息包括当前接口的操作人是谁操作的，什么时间点操作的，以及访问的是哪个类当中的哪个方法，在访问这个方法的时候传入进来的参数是什么，访问这个方法最终拿到的返回值是什么，以及整个接口方法的运行时长是多长时间。



明确如下问题

​	采用环绕通知。因为需要记录方法执行时长

​	采用注解形式的切入点表达式（增删改方法命名可能不规范，注解比较稳妥）



### ThreadLocal--解决获取当前登录员工Id方案

ThreadLocal并不是一个Thread（线程），而是Thread的局部变量。

ThreadLocal为每个线程提供一份单独的存储空间，具有线程隔离的效果，不同的线程之间不会相互干扰

![image-20260616162802450](Images/image-20260616162802450.png)

#### 常用方法

- `public void set(T value)`
  - 设置当前线程的线程局部变量的值
- `public T get()`
  - 返回当前线程所对应的线程局部变量的值
- `public void remove()`
  - 移除当前线程的线程局部变量



****

知道解决方案后

再分析一下当前请求的执行流程

每一个请求都会有独立的线程来处理这次请求（也就是前端发起的请求，在服务器端都会有个独立的线程去处理该请求）

那既然都是同一个线程，此时就可以把在Filter过滤器中获取的当前登录员工Id给放到当前线程的本地存储空间(ThreadLocal)中

![image-20260616164856131](Images/image-20260616164856131.png)



具体的操作步骤：

1、定义ThreadLocal操作的工具类，用于操作当前登录员工ID

2、在TokenFilter中，解析完当前登录员工的ID，将其存入ThreadLocal（用完之后需将其删除，释放内存）

3、在AOP程序中，从ThreadLocal中获取当前登录员工的ID



#### 实现代码

Log 标记接口

```java
package com.company.annotation;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Log {
}
```



切面类

```java
package com.company.aop;

import com.company.mapper.OperateLogMapper;
import com.company.pojo.OperateLog;
import com.company.utils.CurrentHolder;
import com.company.utils.JwtUtils;
import io.jsonwebtoken.Claims;
import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import org.springframework.web.context.request.RequestContextHolder;

import java.time.LocalDateTime;
import java.util.Arrays;

@Slf4j
@Aspect
@Component
public class LogAspect {

    @Autowired
    private OperateLogMapper operateLogMapper;

    /**
     * 环绕通知 - 记录操作日志
     * 拦截所有标注了 @Log 注解的方法
     */
    @Around("@annotation(com.company.annotation.Log)")
    public Object recordLog(ProceedingJoinPoint joinPoint) throws Throwable {
        // 1. 记录开始时间
        long beginTime = System.currentTimeMillis();

        // 2. 执行目标方法，获取返回值
        Object result = joinPoint.proceed();

        // 3. 计算耗时
        long costTime = System.currentTimeMillis() - beginTime;

        try {
            // 4. 构建操作日志对象
            OperateLog operateLog = new OperateLog();

            // 5. 获取操作人ID（从Jwt令牌解析后获取）
            Integer operateEmpId = getCurrentEmpId();
            operateLog.setOperateEmpId(operateEmpId);

            // 6. 设置操作时间
            operateLog.setOperateTime(LocalDateTime.now());

            // 7. 获取并设置类名
            String className = joinPoint.getTarget().getClass().getName();
            operateLog.setClassName(className);

            // 8. 获取并设置方法名
            String methodName = joinPoint.getSignature().getName();
            operateLog.setMethodName(methodName);

            // 9. 获取并设置方法参数
            Object[] args = joinPoint.getArgs();
            String methodParams = Arrays.toString(args);
            operateLog.setMethodParams(methodParams);

            // 10. 设置返回值
            String returnValue = result != null ? result.toString() : "void";
            operateLog.setReturnValue(returnValue);

            // 11. 设置耗时
            operateLog.setCostTime(costTime);

            // 12. 保存日志到数据库
            log.info("操作日志记录成功: 类={}, 方法={}, 耗时={}ms", className, methodName, costTime);

            operateLogMapper.insert(operateLog);
        } catch (Exception e) {
            log.error("操作日志记录失败", e);
        }

        // 13. 返回结果
        return result;
    }

    /**
     * 从Jwt令牌解析后获取
     */
    private Integer getCurrentEmpId() {
        try {
            return CurrentHolder.getCurrentId();
        } catch (Exception e) {
            log.warn("获取操作人ID失败", e);
        }
        return null;
    }
}
```





OperateLog

```java
package com.company.pojo;

import lombok.Data;

import java.time.LocalDateTime;

@Data
public class OperateLog {
    private Integer id; //ID
    private Integer operateEmpId; //操作人ID
    private LocalDateTime operateTime; //操作时间
    private String className; //操作类名
    private String methodName; //操作方法名
    private String methodParams; //操作方法参数
    private String returnValue; //操作方法返回值
    private Long costTime; //操作耗时
}
```



OperateLogMapper

```java
package com.company.mapper;

import com.company.pojo.OperateLog;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;

@Mapper
public interface OperateLogMapper {

    //插入日志数据
    @Insert("INSERT INTO operate_log (operate_emp_id, operate_time, class_name, method_name, method_params, return_value, cost_time) " +
            "VALUES (#{operateEmpId}, #{operateTime}, #{className}, #{methodName}, #{methodParams}, #{returnValue}, #{costTime});")
    public void insert(OperateLog log);

}
```



过滤器

TokenFilter

```java
package com.company.filter;

import com.company.utils.CurrentHolder;
import com.company.utils.JwtUtils;
import io.jsonwebtoken.Claims;
import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

@Slf4j
@WebFilter(urlPatterns = "/*")
public class TokenFilter implements Filter {
    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) servletRequest;
        HttpServletResponse response = (HttpServletResponse) servletResponse;
        // 1、获取请求路径
        // 从request中获取
        // 通过此方法获取的是uri资源的访问路径/emps/login，url是完整的路径
        String requestURI = request.getRequestURI();

        // 2、判断是否是登录（注册这类）请求，如果路径中包含/login，说明是登录操作，放行
        if (requestURI.contains("/login")) {
            log.info("登录请求，放行");
            filterChain.doFilter(servletRequest, servletResponse);
            return;
        }

        // 3、获取请求头中的token
        String token = request.getHeader("token");

        // 4、判断token是否存在，如果不存在说明用户未登录，返回401状态码
        if (token == null || token.isEmpty()) {
            log.info("令牌为空，响应401");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 5、如果token存在，校验令牌，校验失败返回401状态码
        try {
            Claims claims = JwtUtils.parseToken(token);
            Integer empId = Integer.valueOf(claims.get("id").toString());
            CurrentHolder.setCurrentId(empId);
        } catch (Exception e) {
            log.info("令牌非法，响应401");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 6、校验通过则放行
        log.info("令牌合法，放行");
        filterChain.doFilter(servletRequest, servletResponse);


        // 获取到empId后，记得释放内存
        CurrentHolder.remove();
    }
}
```





#### 小结

![image-20260616171903774](Images/image-20260616171903774.png)





# SpringBoot原理

我们学习的都是web开发的技术使用，都是面向应用层面的，我们学会了怎么样去用。而我们今天所要学习的是web后端开发的最后一个篇章springboot原理篇，主要偏向于底层原理。

## 1.配置优先级

在SpringBoot项目中，支持三类配置文件：properties、yml、yaml

在SpringBoot项目当中，我们要想配置一个属性，可以通过这三种方式当中的任意一种来配置都可以，那么如果项目中同时存在这三种配置文件，且都配置了同一个属性，如：Tomcat端口号，到底哪一份配置文件生效呢？

![image-20260616194359485](Images/image-20260616194359485.png)

properties、yaml、yml三种配置文件，优先级最高的是properties

![image-20260616194501059](Images/image-20260616194501059.png)

yaml、yml 两种配置文件，优先级最高的是yml。

**配置文件优先级排名（从高到低）：**

1. properties配置文件
2. yml配置文件
3. yaml配置文件



**注意事项：**虽然springboot支持多种格式配置文件，但是在项目开发时，推荐统一使用一种格式的配置。（<span style="color:red;">yml是主流</span>）

****

SpringBoot除了支持配置文件属性配置，还支持<span style="color:red;">Java系统属性</span>和<span style="color:red;">命令行参数</span>的方式进行属性配置

1. Java系统属性配置 （格式： -Dkey=value）

```YAML
-Dserver.port=9000
```

1. 命令行参数 （格式：--key=value）

```YAML
--server.port=10010
```

![image-20260616195338540](Images/image-20260616195338540.png)

如果同时配置，那么就能知道它们的优先级如下：

<span style="color:red;">命令行参数 > Java系统属性 > properties > yml > yaml</span>.

****

### SpringBoot项目打包以及命令行运行

- 打包所需插件

  - Springboot项目进行打包时，需要引入插件 `spring-boot-maven-plugin` (基于官网骨架创建项目，会自动添加该插件)

- 命令行运行的命令

  - ```bash
    java -D~ -jar xxxxx.jar --~
    
    # 例如：
    java -Dserver.port=9000 -jar XXXXX.jar --server.port=10010
    ```



### 小结

![image-20260616200844465](Images/image-20260616200844465.png)





## 2.Bean管理

### Bean的作用域

在前面我们提到的IOC容器当中，默认bean对象是单例的 (只有一个实例对象)。

在Spring中支持五种作用域，后三种在web环境才生效

![image-20260617102026093](Images/image-20260617102026093.png)

如何设置一个Bean的作用域？

可以借助于Spring中的@Scope注解来配置作用域

![image-20260617102235784](Images/image-20260617102235784.png)

#### 单例

在Spring中如果想要获取一个IOC容器，如下

```java
@Autowired
private ApplicationContext applicationContext; // IOC容器
```

通过测试类

```java
@SpringBootTest
class SpringbootWebConfig2ApplicationTests {

    @Autowired
    private ApplicationContext applicationContext; //IOC容器对象

    //bean的作用域
    @Test
    public void testScope(){
        for (int i = 0; i < 10; i++) {
            DeptController deptController = applicationContext.getBean(DeptController.class);
            System.out.println(deptController);
        }
    }
}
```

可以知道，默认的Bean作用域为单例（singleton)

​	以DeptController为例，我们代码中没有指定任何构造函数，那么就只有一个默认的无参构造。

​	<span style="color:red;">默认单例的Bean，在SpringBoot项目启动的时候创建的，创建完毕后，会将该Bean存入IOC容器中</span>。

在Spring当中提供了一种延迟创建的方式，使用@Lazy注解

​	@Lazy注解表示：延迟初始化。

​		延迟到第一次使用的时候，再来创建这个Bean，并存到IOC容器中



#### 多例

测试类代码

```java
@Scope("prototype") //bean作用域为非单例
@RestController
@RequestMapping("/depts")
public class DeptController {

    @Autowired
    private DeptService deptService;

    public DeptController(){
        System.out.println("DeptController constructor ....");
    }

    //省略其他代码...
}
```

可以知道，多例的Bean中

​	<span style="color:red;">每一次使用该bean的时候都会创建一个新的实例</span>。



****

不同的作用域有着不同的应用场景

在实际上项目开发当中，需要选择合适的Bean的作用域，才能保证业务逻辑以及数据的正确性



**无状态的Bean就用单例**

​	无状态：**判定一个对象有没有状态，只需要判定这个对象里面，它有没有保存数据**

​		**如果这个对象保存数据，那它就是有状态的bean；反之则无状态**

设置为单例的Bean也就意味着在项目中只会有这么一个Bean对象。

​	**那么项目在访问的过程当中，可能会有多个线程同时来访问这一个Bean对象，由于它里面是没有额外保存其他数据的，所以也就不存在多线程共享数据的问题，这个时候也就不存在所谓的线程安全问题，所以可以将其作用域设置为单例的**。

​	单例的Bean，更加节约资源，而且访问性能也更高

​	因为能减少对象的创建以及销毁的次数，比如数据库的连接池以及线程池这些特别好肥资源的对象



![image-20260617111028365](Images/image-20260617111028365.png)



有状态的Bean就需要用到多例

​	针对图中的数据处理类，如果设置为单例的，那么无论有多少个请求，无论操作多少次，都一直在操作的是同一个对象当中的这个属性errCount，那么errCount记录的就不是本次数据错误的条数，而是所有错误数据的条数，这个时候就有问题了

​	dataList和errCount应当记录的是与本次操作相关的数据以及错误数据的条数

****

<span style="color:red;">实际开发当中，绝大部分的bean是单例的，也就是说绝大部分bean不需要配置scope属性</span>。

​	原因是：在项目开发当中所声明的Bean，绝大部分情况下声明的都是无状态的Bean，这些Bean并不会保存数据，所以设置为单例的

​	同时也能节约资源、提升性能



#### 小结

![image-20260617111504642](Images/image-20260617111504642.png)





### 第三方Bean

之前我们所配置的bean，像controller、service，dao（mapper）三层体系下编写的类，这些类都是我们在项目当中自己定义的类(自定义类)。当我们要声明这些bean，也非常简单，我们只需要在类上加上`@Component`以及它的这三个衍生注解（`@Controller`、`@Service`、`@Repository`），就可以来声明这个bean对象了。

但是在我们项目开发当中，还有一种情况就是这个类它不是我们自己编写的，而是我们引入的第三方依赖当中提供的，那么此时我们是无法使用 `@Component` 及其衍生注解来声明bean的，此时就需要使用<span style="color:red;">@Bean</span>注解来声明bean了。

****

第一种方式：可以在启动类中之间声明这个Bean

![image-20260617124132024](Images/image-20260617124132024.png)

需要注意两点

1. 如果第三方Bean需要依赖其它Bean对象，直接在bean定义方法中设置形参即可，容器会根据类型自定装配。
2. 通过@Bean注解的name或value属性可以声明bean的名称，如果不指定，默认的bean的名称是<span style="color:red;">方法名</span>。

但直接将第三方Bean定义在启动类中的这种方式并不推荐，启动类就只做启动的事情

****

第二种方式：

若要管理第三方Bean，推荐将其定义在一个配置类中进行集中分类配置，可以通过@Configuration注解声明一个配置类

![image-20260617124303586](Images/image-20260617124303586.png)

示例代码

```java
package com.company.config;

import com.company.utils.AliyunOSSOperator;
import com.company.utils.AliyunOSSProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class CommonConfig {
    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties ossProperties) {
        return new AliyunOSSOperator(ossProperties);
    }
}
```



#### 小结

![image-20260617124628428](Images/image-20260617124628428.png)



## 3.SpringBoot原理

### SpringBoot核心

Spring是目前世界上最流行的Java框架，它可以帮助我们更加快速、更加容易的来构建Java项目。而在Spring家族当中提供了很多优秀的框架，而所有的框架都是基于一个基础框架的SpringFramework(也就是Spring框架)。而前面我们也提到，如果我们直接基于Spring框架进行项目的开发，会比较繁琐。

这个繁琐主要体现在两个地方：

1. 在pom.xml中依赖配置比较繁琐，在项目开发时，需要自己去找到对应的依赖，还需要找到依赖它所配套的依赖以及对应版本，否则就会出现版本冲突问题。
2. 在使用Spring框架进行项目开发时，需要在Spring的配置文件中做大量的配置，这就造成Spring框架入门难度较大，学习成本较高。

![image-20260617151538966](Images/image-20260617151538966.png)

- 基于Spring存在的问题，官方在Spring框架4.0版本之后，又推出了一个全新的框架：SpringBoot。
- 通过SpringBoot来简化Spring框架的开发(是简化不是替代)。我们直接基于SpringBoot来构建Java项目，会让我们的项目开发更加简单，更加快捷。



SpringBoot框架之所以使用起来更简单更快捷，是因为SpringBoot框架底层提供了两个非常重要的功能：一个是起步依赖，一个是自动配置。

![image-20260617151704132](Images/image-20260617151704132.png)

- 通过SpringBoot所提供的起步依赖，就可以大大的简化pom文件当中依赖的配置，从而解决了Spring框架当中依赖配置繁琐的问题。
- 通过自动配置的功能就可以大大的简化框架在使用时bean的声明以及bean的配置。我们只需要引入程序开发时所需要的起步依赖，项目开发时所用到常见的配置都已经有了，我们直接使用就可以了。



### 起步依赖

假如我们没有使用SpringBoot，用的是Spring框架进行web程序的开发，此时我们就需要引入web程序开发所需要的一些依赖。但如果使用了SpringBoot

<span style="color:red;">SpringBoot中的起步依赖的原理其实就是Maven中的依赖传递</span>

如下图所示：

当我们引入了 spring-boot-starter-web 之后，maven会通过**依赖传递**特性，将web开发所需的常见依赖都传递下来

![image-20260617154253442](Images/image-20260617154253442.png)





### 自动配置（面试重点）

面试中，如果问SpringBoot的核心，基本上都是在问自动配置的原理

#### 概要

SpringBoot的自动配置就是当Spring项目启动后，一些配置类、bean对象就自动存入到了IOC容器中，不需要我们手动去声明，从而简化了开发，省去了繁琐的配置操作

比如要使用Gson（把数据转化为Json格式），引入其依赖后，此时就可以基于@Autowired依赖注入（但我们并没有声明这个Bean）后能直接使用



那么在研究自动配置原理的时候，就是来研究：

​	<span style="color:red;">当我们在项目中引入一个依赖后，将这个依赖引入到项目，它是如何完成自动配置的？</span>

![image-20260617155945983](Images/image-20260617155945983.png)



#### 实现方案

所谓自动配置指的就是：引入某项依赖之后，这些Bean就可以直接生效了。然后在项目中使用注解@Autowired注入Bean对象就可以直接使用了

##### @ComponentScan --自动配置实现方案一

@ComponentScan+@Component为自动配置实现方案一

可以思考：引入依赖之后，对应Bean可以直接注入进来就可以使用了，那就说明Bean是不是引入进来之后就已经声明好了，这个时候就可以借助于声明Bean的注解（@Component）直接在第三方工具包中，就将这个Bean声明好

![image-20260617171755566](Images/image-20260617171755566.png)

可以看到，此时IOC容器中Bean没有这个TokenParser这个Bean对象

那为什么已经加上了@Component注解，还是没有生效？

因为这里还涉及到组件扫描的问题

注解@SpringBootApplication（@ComponentScan）具备扫描功能，但是仅扫描启动类所在包及其子包。所以扫描不到另外项目中的com.example下的工具类

那么此时就需要我们手动进行扫描，使用@ComponentScan来指定我们包扫描的范围

![image-20260617172810927](Images/image-20260617172810927.png)

通过basePackage属性就可以指定组件扫描的范围

一旦显式声明了@ComponentScan注解，那么@SpringBootApplication里的它默认扫描的这个范围就不生效了，所以还需要手动把原来的扫描包手动加上

![image-20260617173229809](Images/image-20260617173229809.png)



再运行测试类之后，就可以发现，此时已经能够成功运行了

![image-20260617173522080](Images/image-20260617173522080.png)

**缺点**：

但自动配置方案一：

​	使用繁琐，需要我们显式的指定我们具体要扫描哪些包

​	性能较低，原因：因为扫描的包越多，扫描的范围越大，那么性能也就越低

![image-20260617174047921](Images/image-20260617174047921.png)



##### @Import--自动配置实现方案二

@Import导入。@Import导入的类会被Spring加载到IOC容器中，导入形式主要有一下几种

1. 导入 普通类
2. 导入 配置类
3. 导入 ImportSelector接口实现类
4. @EnableXxx注解，封装@Import注解
   1. 第四种方式底层封装的就是@Import注解

![image-20260617193621719](Images/image-20260617193621719.png)

****

导入普通类的时候

![image-20260617190626304](Images/image-20260617190626304.png)

****

导入配置类的时候

![image-20260617191003118](Images/image-20260617191003118.png)

PS：该配置类下的所有Bean都会注入到IOC容器中

****

导入 ImportSelector接口实现类

![image-20260617191659194](Images/image-20260617191659194.png)

![image-20260617192103541](Images/image-20260617192103541.png)

简单理解selectImports就是：我们在《MyImportSelector》中实现了《ImportSelector接口》中的《selectImports方法》，这个方法的返回值是一个数组，

数组当中所封装的类，都会一次性的导入到IOC容器中

![image-20260617192357450](Images/image-20260617192357450.png)

****

如果基于以上方式完成自动配置，当要引入一个第三方依赖时，是不是还要知道第三方依赖中有哪些配置类和哪些Bean对象？

- 答案：是的。 （对程序员来讲，很不友好，而且比较繁琐）

思考：当我们要使用第三方依赖，依赖中到底有哪些bean和配置类，谁最清楚？

- 答案：第三方依赖自身（第三方依赖的提供者）最清楚。

也就是**@Import注解的第四种方式**：

基于此，第三方依赖当中通常会将@Import注解帮我们封装起来，封装到一个注解当中。

该注解通常是由enable开头的注解

![image-20260617192845677](Images/image-20260617192845677.png)

然后我们只需要在启动类中，加上enable开头的这个注解就可以了

![image-20260617193410058](Images/image-20260617193410058.png)

运行测试类可以发现，该Bean也注入成功了



##### 小结

![image-20260617194822029](Images/image-20260617194822029.png)



#### 源码跟踪

根据源码查看SpringBoot底层到底是如何完成自动配置的

**源码跟踪技巧：**

在跟踪框架源码的时候，一定要抓住关键点，找到核心流程。一定不要从头到尾一行代码去看，一个方法的去研究，一定要找到关键流程，抓住关键点，先在宏观上对整个流程或者整个原理有一个认识，有精力再去研究其中的细节。

****

那么自动配置的源码该从哪找？

思考：

​	对于一个SpringBoot项目来说，如何启动该项目：启动类

​	而且启动类都有一个固定的注解：@SpringBootApplication

那么，自动配置的源码入口也就是启动类

从@SpringBootApplication注解进入源码，可以看到四个元注解和三个注解

![image-20260618104456374](Images/image-20260618104456374.png)

****

先看**@SpringBootConfiguration**：

看到该注解里有个熟悉的注解@Configuration，说明是**启动类的同时，也是一个配置类**（那么也就能在启动类中声明第三方Bean）

![image-20260618105331898](Images/image-20260618105331898.png)

****

再看**@ComponentScan**注解，其作用是进行组件扫描的

![image-20260618110722460](Images/image-20260618110722460.png)

****

第三个注解**@EnableAutoConfiguration**，enable+AutoConfiguation可以理解为就是开启了自动配置的开关

前边讲解@Import注解的时候，第四种导入方式就是以enable开头的注解（底层会封装有@Import），这里也是如此

![image-20260618111312186](Images/image-20260618111312186.png)

能够看到@Import中有《AutoConfigurationImportSelector这个实现类》，进入这个类的源码再查看，可以看到其实现了DeferredImportSelector接口

而DeferredImportSelector接口又实现了ImportSelector接口

只要实现了ImportSelector接口，就能做到批量导入

![image-20260618111638344](Images/image-20260618111638344.png)

那么关键的就是，需要看到《AutoConfigurationImportSelector实现类》是如何实现《ImportSelector接口》中的《selectImports方法》，这就是SpringBoot自动配置的源码关键

![image-20260618112506451](Images/image-20260618112506451.png)

可以到这里实现了selectImports方法，其返回值数组里封装的就是需要导入IOC容器的类的全类名

可以看到返回值是一个List数组

![image-20260618112800061](Images/image-20260618112800061.png)

再去查看getAutoConfigurationEntry()方法，看到其new了个AutoConfigurationEntry对象

![image-20260618112941905](Images/image-20260618112941905.png)

进入AutoConfigurationEntry类中，可以看到其本身就有两个变量

configuation：表示需要自动配置的哪些类

exclusions：则表示最终哪些类需要排除出去

那么回到getAutoConfigurationEntry()方法中，只需要查看configuation这个值是怎么来的

![image-20260618113239702](Images/image-20260618113239702.png)

可以看到是调用了getCandidateConfigurations()方法

文档注释：Return the auto-configuration class names that should be considered.

可以知道：返回值就是需要自动配置的类的类名，最终就会封装到`List<String>`这个集合中

![image-20260618113419153](Images/image-20260618113419153.png)

从断言中可以知道，如果configurations是空的，那么就需要确保`META-INF/spring/"+ this.autoConfigurationAnnotation.getName() + ".imports.`这个路径下是否有需要自动配置的类

![image-20260618113721564](Images/image-20260618113721564.png)

那么接下来就可以去查看这个文件

![image-20260618114021588](Images/image-20260618114021588.png)

从这份文件就可以知道，每次SpringBoot项目在启动的时候，就会加载这个配置文件（很多类的全类名）

然后将这份配置文件当中所配置的所有的类的这些字符串全部加载到项目并封装到`List<String>`集合中

![image-20260618114052008](Images/image-20260618114052008.png)

最后通过@Import注解导入到IOC容器当中，在项目中就可以基于@Autowired就可以依赖注入了

以GsonAutoConfiguration为例，进入到其类中

查看到注解@AutoConfiguration

![image-20260618114547496](Images/image-20260618114547496.png)

再进入@@AutoConfiguration注解，查看源码

其底层封装了@Configuration注解，可以知道其本质就是一个配置类，然后在GsonAutoConfiguration类中，就声明了一个又一个的Bean对象

![image-20260618114640951](Images/image-20260618114640951.png)

以上，就是SpringBoot自动配置的原理

<span style="color:red;">原理就是在配置类中定义一个`@Bean`标识的方法，而Spring会自动调用配置类中使用`@Bean`标识的方法，并把方法的返回值注册到IOC容器中</span>。



##### 源码小结

![image-20260618143905190](Images/image-20260618143905190.png)

@EnableAutoConfiguration是实现自动化配置的核心注解

低版本的SpringBoot中，还没有AutoConfiguration.imports这个配置文件，而是定义在spring.factories文件中

![image-20260618144254005](Images/image-20260618144254005.png)

自动配置原理源码入口就是 `@SpringBootApplication` 注解，在这个注解中封装了3个注解，分别是：

- @SpringBootConfiguration
  - 声明当前类是一个配置类
- @ComponentScan
  - 进行组件扫描（SpringBoot中默认扫描的是启动类所在的当前包及其子包）
- @EnableAutoConfiguration
  - 封装了@Import注解（Import注解中指定了一个ImportSelector接口的实现类）
  -  在实现类重写的selectImports()方法，读取当前项目下所有依赖jar包中`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`两个文件里面定义的配置类（配置类中定义了@Bean注解标识的方法）。



当SpringBoot程序启动时，就会加载配置文件当中所定义的配置类，并将这些配置类信息(类的全限定名)封装到String类型的数组中，最终通过@Import注解将这些配置类全部加载到Spring的IOC容器中，交给IOC容器管理。

​	还有一个问题：在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件中定义的配置类非常多，而且每个配置类中又可以定义很多的bean，那这些bean都会注册到Spring的IOC容器中吗？

​	答案：并不是。 在声明bean对象时，上面有加一个以 `@Conditional` 开头的注解，这种注解的作用就是<span style="color:red;">按照条件进行装配</span>，只有满足条件之后，才会将bean注册到Spring的IOC容器中



##### @Conditional

作用：按照一定的条件进行判断，在满足给定条件后才会注册对应的bean对象到SpringIOC容器中

位置：方法、类

@Conditional本身是一个父注解，派生出大量的子注解。常见的有三个，如下

- @ConditionalOnClass
  - 判断环境中是否有对应字节码文件，才注册bean到IOC容器
- @ConditionalOnMissingBean
  - 判断环境中没有对应的bean（类型 或 名称），才注册bean到IOC容器
- @ConditionalOnProperty
  - 判断配置文件中有对应属性和值，才注册bean到IOC容器



PS：当类和方法上都有@Conditional～注解的时候：

​	有明确的先后层级，逻辑是「与」的关系

​	类上的条件注解是**第一层总开关**，先判断；类条件满足之后，才会逐个判断方法上的条件。

​	只有「类条件 + 方法条件」都满足，对应的 Bean 才会被注册到 IOC 容器中。

![image-20260618153013974](Images/image-20260618153013974.png)



自动配置的核心就在@SpringBootApplication注解上，SpringBootApplication这个注解底层包含了3个注解，分别是：

- @SpringBootConfiguration
- @ComponentScan
- @EnableAutoConfiguration

<span style="color:red;">@EnableAutoConfiguration</span>这个注解才是自动配置的核心。

- 它封装了一个@Import注解，Import注解里面指定了一个ImportSelector接口的实现类。
- 在这个实现类中，重写了ImportSelector接口中的selectImports()方法。
- 而selectImports()方法中会去读取两份配置文件，并将配置文件中定义的配置类做为selectImports()方法的返回值返回，返回值代表的就是需要将哪些类交给Spring的IOC容器进行管理。
- 那么所有自动配置类的中声明的bean都会加载到Spring的IOC容器中吗? 其实并不会，因为这些配置类中在声明bean时，通常都会添加@Conditional开头的注解，这个注解就是进行条件装配。而Spring会根据Conditional注解有选择性的进行bean的创建。
- @Enable 开头的注解底层，它就封装了一个注解 import 注解，它里面指定了一个类，是 ImportSelector 接口的实现类。在实现类当中，我们需要去实现 ImportSelector 接口当中的一个方法 selectImports 这个方法。这个方法的返回值代表的就是我需要将哪些类交给 spring 的 IOC容器进行管理。
- 此时它会去读取两份配置文件，一份儿是 spring.factories，另外一份儿是 autoConfiguration.imports。而在 autoConfiguration.imports 这份儿文件当中，它就会去配置大量的自动配置的类。
- 而前面我们也提到过这些所有的自动配置类当中，所有的 bean都会加载到 spring 的 IOC 容器当中吗？其实并不会，因为这些配置类当中，在声明 bean 的时候，通常会加上这么一类@Conditional 开头的注解。这个注解就是进行条件装配。所以SpringBoot非常的智能，它会根据 @Conditional 注解来进行条件装配。只有条件成立，它才会声明这个bean，才会将这个 bean 交给 IOC 容器管理。



##### 小结

![image-20260618153525305](Images/image-20260618153525305.png)



#### 自定义starter

场景：在实际开发中，经常会定义一些公共组件，提供各个项目团队使用。

而在SpringBoot的项目中，一般会将这些公共组件封装为SpringBoot的starter（包含了起步依赖和自动配置的功能）

![image-20260618160431685](Images/image-20260618160431685.png)

**SpringBoot官方starter命名：** spring-boot-starter-xxxx

**第三组织提供的starter命名：** xxxx-spring-boot-starter

****

而自动配置模块的核心，就是编写自动配置的核心代码，然后将自动配置的核心类，

配置在核心的配置文件 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中。

****

需求：

​	自定义aliyun-oss-spring-boot-starter，完成阿里云OSS操作工具类AliyunOSSOperator的自动配置

目标：

​	引入起步依赖之后，要想使用阿里云OSS，注入AliyunOSSOperator直接使用即可

![image-20260618161836480](Images/image-20260618161836480.png)

##### 实现

**在自定义一个起步依赖starter的时候，按照规范需要定义两个模块：**

1. starter模块（进行依赖管理[把程序开发所需要的依赖都定义在starter起步依赖中]）
2. autoconfigure模块（自动配置）

> 将来在项目当中进行相关功能开发时，只需要引入一个起步依赖就可以了，因为它会将autoconfigure自动配置的依赖给传递下来。

需求明确了，接下来我们再来分析一下具体的实现步骤：

- 第1步：创建自定义starter模块 `aliyun-oss-spring-boot-starter`（进行依赖管理）
  - 把阿里云OSS所有的依赖统一管理起来
- 第2步：创建autoconfigure模块 `aliyun-oss-spring-boot-autoconfigure`
  - 在starter中引入autoconfigure （我们使用时只需要引入starter起步依赖即可）
- 第3步：在autoconfigure模块`aliyun-oss-spring-boot-autoconfigure`中完成自动配置
  - 定义一个自动配置类，在自动配置类中将所要配置的bean都提前配置好
  - 定义配置文件，把自动配置类的全类名定义在配置文件(`META-INF/spring/xxxx.imports`)中

****

1、创建aliyun-oss-spring-boot-starter

![image-20260618162725694](Images/image-20260618162725694.png)

2、选择SpringBoot版本，不需要勾选任何的依赖

![image-20260618162845150](Images/image-20260618162845150.png)

3、将多余的文件删除，只留下pom文件（因为starter作用就是进行依赖管理，本身没有代码）

![image-20260618163037759](Images/image-20260618163037759.png)

4、修改pom文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-oss-spring-boot-starter</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>aliyun-oss-spring-boot-starter</name>
    <description>aliyun-oss-spring-boot-starter</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
    </dependencies>

</project>
```

spring-boot的版本尽量和项目保持一致

****

1、创建alien-oss-spring-boot-autoconfigure模块

![image-20260618163504199](Images/image-20260618163504199.png)

2、选择SpringBoot版本，任何依赖也不需要选

![image-20260618163530344](Images/image-20260618163530344.png)

3、删除多余的文件

![image-20260618163800746](Images/image-20260618163800746.png)

4、修改pom文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-oss-spring-boot-autoconfigure</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>aliyun-oss-spring-boot-autoconfigure</name>
    <description>aliyun-oss-spring-boot-autoconfigure</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
    </dependencies>

</project>
```

****

下一步，就需要在starter中引入autoconfigure模块

starter的pom文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-oss-spring-boot-starter</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>aliyun-oss-spring-boot-starter</name>
    <description>aliyun-oss-spring-boot-starter</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>

        <dependency>
            <groupId>com.aliyun.oss</groupId>
            <artifactId>aliyun-oss-spring-boot-autoconfigure</artifactId>
            <version>0.0.1-SNAPSHOT</version>
        </dependency>
    </dependencies>

</project>
```

****

前两步已经完成了，接下来是最关键的就是第三步：在`aliyun-oss-spring-boot-autoconfigure`模块当中来完成自动配置操作。

我们将之前案例中所使用的阿里云OSS的工具类代码直接拷贝到autoconfigure模块下，然后进行改造就行了。

那么要用到阿里云OSS，就需要引入对应的依赖，在autoconfigure的pom文件中引入

```XML
<!--阿里云OSS-V2-Java-->
<!-- Source: https://mvnrepository.com/artifact/com.aliyun/alibabacloud-oss-v2 -->
<dependency>
    <groupId>com.aliyun</groupId>
    <artifactId>alibabacloud-oss-v2</artifactId>
    <version>0.4.0</version>
    <scope>compile</scope>
</dependency>
<!-- Source: https://mvnrepository.com/artifact/com.aliyun/credentials-java -->
<dependency>
    <groupId>com.aliyun</groupId>
    <artifactId>credentials-java</artifactId>
    <version>1.0.3</version>
    <scope>compile</scope>
</dependency>
```

再将AliyunOSSProperties和AliyunOSSOperator两个类放到autoconfigure的com.aliyun.oss包下

未完善的AliyunOSSProperties和AliyunOSSOperator两个类：

AliyunOSSProperties

这里原本用了lombok，但是在制作自定义starter的时候就尽量减少其他依赖，那么这里就手动提供getter和setter方法，以及重写toString方法

且代码原本中的@Component注解也没有用了，因为不在启动类的扫描包下

```java
package com.aliyun.oss;

import org.springframework.boot.context.properties.ConfigurationProperties;


@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSProperties {
    private String endpoint;
    private String bucketName;
    private String region;

    public String getEndpoint() {
        return endpoint;
    }

    public void setEndpoint(String endpoint) {
        this.endpoint = endpoint;
    }

    public String getBucketName() {
        return bucketName;
    }

    public void setBucketName(String bucketName) {
        this.bucketName = bucketName;
    }

    public String getRegion() {
        return region;
    }

    public void setRegion(String region) {
        this.region = region;
    }

    @Override
    public String toString() {
        return "AliyunOSSProperties{" +
                "endpoint='" + endpoint + '\'' +
                ", bucketName='" + bucketName + '\'' +
                ", region='" + region + '\'' +
                '}';
    }
}
```

AliyunOSSOperator

原本的注解@Component也没用了

这里新增了一个一个有参构造，原因是：需要将 AliyunOSSProperties 对象传递给工具类

```java
package com.aliyun.oss;

import com.aliyun.credentials.Client;
import com.aliyun.credentials.models.CredentialModel;
import com.aliyun.sdk.service.oss2.OSSClient;
import com.aliyun.sdk.service.oss2.credentials.Credentials;
import com.aliyun.sdk.service.oss2.credentials.CredentialsProvider;
import com.aliyun.sdk.service.oss2.exceptions.ServiceException;
import com.aliyun.sdk.service.oss2.models.PutObjectRequest;
import com.aliyun.sdk.service.oss2.transport.BinaryData;


import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.UUID;

public class AliyunOSSOperator {


    private AliyunOSSProperties aliyunOSSProperties;
		// 将 AliyunOSSProperties 对象传递给工具类
    public AliyunOSSOperator(AliyunOSSProperties aliyunOSSProperties) {
        this.aliyunOSSProperties = aliyunOSSProperties;
    }

    public String upload(byte[] content, String originalFilename) {
        String region = aliyunOSSProperties.getRegion();
        String endpoint = aliyunOSSProperties.getEndpoint();
        String bucketName = aliyunOSSProperties.getBucketName();

        // 从环境变量中获取访问凭证。运行本代码示例之前，请确保已设置环境变量OSS_ACCESS_KEY_ID和OSS_ACCESS_KEY_SECRET。
//        CredentialsProvider credentialsProvider = new EnvironmentVariableCredentialsProvider();

        // 如果是通过aliyun-cli配置的access，则如下
        // 创建 credentials-java 的默认客户端（自动走凭据链）
        Client credentialClient = new Client();

        // 包装为 OSS SDK V2 所需的 CredentialsProvider
        CredentialsProvider credentialsProvider = () -> {
            try {
                CredentialModel cred = credentialClient.getCredential();
                return new Credentials(
                        cred.getAccessKeyId(),
                        cred.getAccessKeySecret(),
                        cred.getSecurityToken() // 可为 null（长期 AK）
                );
            } catch (Exception e) {
                throw new RuntimeException("Failed to load credentials from aliyun-cli config", e);
            }
        };


        // 填写Object完整路径，例如202406/1.png。Object完整路径中不能包含Bucket名称。
        //获取当前系统日期的字符串,格式为 yyyy/MM
        String dir = LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy/MM"));
        //生成一个新的不重复的文件名
        String newFileName = UUID.randomUUID() + originalFilename.substring(originalFilename.lastIndexOf("."));
        String objectName = dir + "/" + newFileName;


        // v2 官方创建oss实例
        try (OSSClient ossClient = OSSClient.newBuilder()
                .credentialsProvider(credentialsProvider)
                .region(region)
                .build()) {
            // v2 将所有传统构造器模式的请求创建替换为 Builder 模式
            ossClient.putObject(
                    PutObjectRequest.newBuilder()
                            .bucket(bucketName)
                            .key(objectName)
                            .body(BinaryData.fromBytes(content))
                            .build());
        } catch (Exception e) {
            ServiceException se = ServiceException.asCause(e);
            /*if (se != null) {
                // 服务端错误
//                log.error("服务端错误：requestId={}, errorCode={}, message={}", se.requestId(), se.errorCode(), se.getMessage());
            } else {
                // 客户端错误
//                log.error("客户端错误：{}", e.getMessage());
            }*/
        }

        return endpoint.split("//")[0] + "//" + bucketName + "." + endpoint.split("//")[1] + "/" + objectName;
    }

}
```

自此，两个文件初步改造完成

既然不能用 `@Component` 注解声明bean，那就需要按照 starter 的定义规范，定义一个自动配置类，在自动配置类中声明bean

AliyunOSSAutoConfiguration

```java
package com.aliyun.oss;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/*
* 阿里云OSS的自动配置类
* */
@Configuration
public class AliyunOSSAutoConfiguration {

    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties aliyunOSSProperties) {
        return new AliyunOSSOperator(aliyunOSSProperties);
    }
}
```

但这里会提示报错信息

![image-20260618174657910](Images/image-20260618174657910.png)



因为在AliyunOSSProperties中一句没有@Component了，目前是无法完成依赖注入的

那么就要回到AliyunOSSProperties中解决这个问题。通过报错信息可知：

​	没有通过@EnableConfigurationProperties注册，标记为Spring组件，或通过@ConfigurationPropertiesScan扫描

![image-20260618175459169](Images/image-20260618175459169.png)

意思就是可以通过@EnableConfigurationProperties注解（enable开头的底层封装了Import注解）将AliyunOSSProperties这个类直接导入到IOC容器中，声明为IOC容器的bean对象

那么接下来就可以直接在我们的《AliyunOSSAutoConfiguration这个自动配置类》上面加上《@EnableConfigurationProperties》注解，将《AliyunOSSProperties类》导入到IOC容器中

然后再加上@Conditional派生注解

```java
package com.aliyun.oss;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/*
* 阿里云OSS的自动配置类
* */
@Configuration
@EnableConfigurationProperties(AliyunOSSProperties.class)
public class AliyunOSSAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties aliyunOSSProperties) {
        return new AliyunOSSOperator(aliyunOSSProperties);
    }
}
```



但此时还是仍未能完成自动配置，因为注解Import最终还需要从配置文件（org.springframework.boot.autoconfigure.AutoConfiguration.imports）中读取

并且参考三方的目录配置，可以知道该文件应当在META-INF/spring下

![image-20260618191452450](Images/image-20260618191452450.png)

![image-20260618191750062](Images/image-20260618191750062.png)

org.springframework.boot.autoconfigure.AutoConfiguration.imports

```imports
com.aliyun.oss.AliyunOSSAutoConfiguration
```



到此，我们自定义的OSS-starter自动配置才算完成



##### 测试

以另一个SpringBoot项目为测试

pom

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
<!--    父工程-->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.company</groupId>
    <artifactId>springboot-web-quickstart</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>springboot-web-quickstart</name>
    <description>springboot-web-quickstart</description>
    
    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

      	<!-- 这里导入的就是我们自定义的阿里云starter -->
        <dependency>
            <groupId>com.aliyun.oss</groupId>
            <artifactId>aliyun-oss-spring-boot-starter</artifactId>
            <version>0.0.1-SNAPSHOT</version>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```



导入starter依赖后查看Maven面板，就能看到阿里云OSSV2的相关依赖都导入进来了

![image-20260618192930040](Images/image-20260618192930040.png)

yml

```yaml
# 阿里云OSS配置
aliyun:
  oss:
    endpoint: https://oss-cn-shanghai.aliyuncs.com  # OSS访问域名，根据地域修改
    bucketName: java-study-from-sh-a       # 替换为您的Bucket名称
    region: cn-shanghai                     # OSS地域，根据实际修改
```

uploadController

```java
package com.company.controller;

import com.aliyun.oss.AliyunOSSOperator;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

@RestController
public class UploadController {

    @Autowired
    private AliyunOSSOperator aliyunOSSOperator;

    @PostMapping("/upload")
    public String upload(MultipartFile image) throws Exception {
        //上传文件到阿里云 OSS
        String url = aliyunOSSOperator.upload(image.getBytes(), image.getOriginalFilename());
        System.out.println(url);
        return null;
    }

}
```

测试运行之后，可以发现，文件上传成功



![image-20260618193947871](Images/image-20260618193947871.png)

查看阿里云OSS，也能发现已经上传生成

![image-20260618195835008](Images/image-20260618195835008.png)











# Maven高级

## 1.分模块设计与开发

### 概要

为什么需要分模块？

![image-20260619124756117](Images/image-20260619124756117.png)

**总结起来，主要两点问题：不方便项目的维护和管理、项目中的通用组件难以复用**。



所以分模块设计可以将一个大的Java项目拆分成若干个模块

![image-20260619125326762](Images/image-20260619125326762.png)

如果需要用到通用组件这个模块，只需要在对应的这个模块当中引入通用组件这个模块的依赖坐标。其他模块同理

这样就可以方便功能模块的复用，可以提高我们的复用性

<span style="color:red;">分模块设计：将项目按照功能/结构拆分成若干个子模块，方便项目的管理维护、拓展，也方便模块键的相互调用、资源共享</span>。

<span style="color:red;">分模块开发：需要先针对模块功能进行设计，再进行编码。不会先将工程开发完毕，才进行拆分</span>。



### 拆分策略

1. 策略一：按照<span style="color:red;">功能模块</span>拆分，比如：公共组件、商品模块、搜索模块、购物车模块、订单模块等
2. 策略二：按<span style="color:red;">层</span>拆分，比如：公共组件、实体类、控制层、业务层、数据访问层
3. 策略三：按照<span style="color:red;">功能模块+层</span>拆分

![image-20260619133317563](Images/image-20260619133317563.png)

三种拆分的方式在实际中都有涉及，具体看项目组要求



#### 拆分案例

以tlias管理系统为例

![image-20260619133701490](Images/image-20260619133701490.png)

****

分别创建pojo和utils的Maven模块

pojo模块

1、不需要创建SpringBoot工程，选个Java工程，

包名和tlias保持一致为com.company，Parent保持默认为none即可

![image-20260619140301425](Images/image-20260619140301425.png)

2、保持和原项目目录一致：com.company.pojo

![image-20260619142117936](Images/image-20260619142117936.png)

3、解决代码报错问题

原tlias项目中的pojo引入了lombok，那么java工程这里也需要引入且需要指定版本（因为不是SpringBoot项目）

版本号与原pojo保持一致

![image-20260619141115441](Images/image-20260619141115441.png)

utils模块操作相同



### 小结

![image-20260619143301920](Images/image-20260619143301920.png)



## 2.继承与聚合

### 继承

#### 继承关系

##### 引入

在分模块设计开发后，我们会看到 `tlias-pojo`、`tlias-utils`、`tlias-web-management` 中都引入了一个依赖 `lombok` 的依赖。我们在三个模块中分别配置了一次。

针对这个lombok依赖，我们三个模块中每一个模块都单独引入了一次。如果后续需要升级版本，那么就需要分别找到对应的模块，然后去更改这个version版本号

![image-20260619153341001](Images/image-20260619153341001.png)

如果是做一个大型的项目，这三个模块当中重复的依赖可能会很多很多。如果每一个 Maven 模块里面，我们都来单独的配置一次，功能虽然能实现，但是配置是比较 **繁琐** 的

那么使用继承就可以解决这个问题

##### 概要

- 概念

  - 继承描述的是两个工程间的关系，与Java中的继承想死，子工程可以继承父工程中的配置信息，常见于<span style="color:red;">依赖关系(jar)的继承</span>

- 作用

  - 简化依赖配置、统一管理依赖

- 实现

  - ```xml
    <parent>
        <groupId>...</groupId>
        <artifactId>...</artifactId>
        <version>...</version>
        <relativePath>....</relativePath>
    </parent>
    ```

  - 

##### 实现

那么基于Maven的继承是如何解决引入中的问题的？

如下图所示

![image-20260619154046289](Images/image-20260619154046289.png)

****

Maven的打包方式

- jar（常见）
  - 普通模块打包，SpringBoot项目基本都是jar包（内嵌tomcat运行）
- war（不常见）
  - 普通web程序打包，无法独立运行，需要部署在外部的tomcat服务器中运行
- pom
  - 父工程或聚合工程，该模块不写代码，仅进行依赖管理

****

具体实现

1、创建Maven模块tlias-parent，该工程为父工程，<span style="color:red;">设置打包方式pom(默认jar)</span>。

但是此时有个问题：<span style="color:red;">Maven中的继承无法多继承</span>（和Java中的继承一样，不支持多继承），一个工程只能继承一个父工程。

tlias-web-management已经有SpringBoot官方的父工程了

![image-20260619160639726](Images/image-20260619160639726.png)

可以用Maven的多重继承解决，让tlias-parent继承SpringBoot官方这个父工程，

然后tlias-web-management再继承tlias-parent就可以了

![image-20260619160840788](Images/image-20260619160840788.png)



2、在子工程的pom文件中，配置继承关系

3、在父工程中配置各个工程共有的依赖（子工程会自动继承父工程的依赖）



**注意：**

- 在子工程中，配置了继承关系之后，坐标中的groupId是可以省略的，因为会自动继承父工程的 。
- relativePath指定父工程的pom文件的相对位置（如果不指定，将从本地仓库/远程仓库查找该工程）。
  - ../ 代表的上一级目录



实例代码

parent

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <!--父工程的pom.xml的相对路径-->
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <groupId>com.company</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <dependencies>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.46</version>
            <optional>true</optional>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
            <version>3.5.14</version>
            <scope>compile</scope>
        </dependency>

    </dependencies>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>
```



tlias

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!--父工程-->
    <parent>
        <groupId>com.company</groupId>
        <artifactId>tlias-parent</artifactId>
        <version>1.0-SNAPSHOT</version>
        <relativePath>../tlias-parent/pom.xml</relativePath> <!-- lookup parent from repository -->
    </parent>

    <artifactId>tlias-web-management</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>tlias-web-management</name>
    <description>tlias-web-management</description>

    <url/>
    <licenses>
        <license/>
    </licenses>
    <developers>
        <developer/>
    </developers>
    <scm>
        <connection/>
        <developerConnection/>
        <tag/>
        <url/>
    </scm>

    <properties>
        <java.version>21</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>3.0.5</version>
        </dependency>

        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter-test</artifactId>
            <version>3.0.5</version>
            <scope>test</scope>
        </dependency>

        <!-- Source: https://mvnrepository.com/artifact/com.github.pagehelper/pagehelper-spring-boot-starter -->
        <dependency>
            <groupId>com.github.pagehelper</groupId>
            <artifactId>pagehelper-spring-boot-starter</artifactId>
            <version>2.1.1</version>
            <scope>compile</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>

        <!--pojo模块-->
        <dependency>
            <groupId>com.company</groupId>
            <artifactId>tlias-pojo</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>

        <!--utils模块-->
        <dependency>
            <groupId>com.company</groupId>
            <artifactId>tlias-utils</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <executions>
                    <execution>
                        <id>default-compile</id>
                        <phase>compile</phase>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                        <configuration>
                            <annotationProcessorPaths>
                                <path>
                                    <groupId>org.projectlombok</groupId>
                                    <artifactId>lombok</artifactId>
                                </path>
                            </annotationProcessorPaths>
                        </configuration>
                    </execution>
                    <execution>
                        <id>default-testCompile</id>
                        <phase>test-compile</phase>
                        <goals>
                            <goal>testCompile</goal>
                        </goals>
                        <configuration>
                            <annotationProcessorPaths>
                                <path>
                                    <groupId>org.projectlombok</groupId>
                                    <artifactId>lombok</artifactId>
                                </path>
                            </annotationProcessorPaths>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

</project>
```



utils

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!--父工程-->
    <parent>
        <groupId>com.company</groupId>
        <artifactId>tlias-parent</artifactId>
        <version>1.0-SNAPSHOT</version>
        <relativePath>../tlias-parent/pom.xml</relativePath> <!-- lookup parent from repository -->
    </parent>

    <artifactId>tlias-utils</artifactId>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>

        <!-- Source: https://mvnrepository.com/artifact/com.aliyun/alibabacloud-oss-v2 -->
        <dependency>
            <groupId>com.aliyun</groupId>
            <artifactId>alibabacloud-oss-v2</artifactId>
            <version>0.4.0</version>
            <scope>compile</scope>
        </dependency>
        <!-- Source: https://mvnrepository.com/artifact/com.aliyun/credentials-java -->
        <dependency>
            <groupId>com.aliyun</groupId>
            <artifactId>credentials-java</artifactId>
            <version>1.0.3</version>
            <scope>compile</scope>
        </dependency>

        <!-- JJWT 0.12.6（与 Spring Boot 3.5.14 + JDK 21 完全兼容） -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>0.12.6</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>0.12.6</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>0.12.6</version>
            <scope>runtime</scope>
        </dependency>


    </dependencies>

</project>
```



pojo

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!--父工程-->
    <parent>
        <groupId>com.company</groupId>
        <artifactId>tlias-parent</artifactId>
        <version>1.0-SNAPSHOT</version>
        <relativePath>../tlias-parent/pom.xml</relativePath> <!-- lookup parent from repository -->
    </parent>

    <artifactId>tlias-pojo</artifactId>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>


</project>
```



##### 小结

![image-20260619164511822](Images/image-20260619164511822.png)

再提一下项目结构层级的问题

父工程和子工程平级了

![image-20260619164553581](Images/image-20260619164553581.png)

在企业开发中，应当是先建立父工程，再建立子工程。层级如下图所示

![image-20260619164639314](Images/image-20260619164639314.png)

**上面两种工程结构，都是可以正常使用的，没有一点问题。 只不过，第二种结构，看起来，父子工程结构更加清晰、更加直观**。



#### 版本锁定

##### 实现

指的是：可以在父工程当中统一管理所有依赖的版本

****

如果项目中各个模块中都公共的这部分依赖，我们可以直接定义在父工程中，从而简化子工程的配置。 然而在项目开发中，还有一部分依赖，并不是各个模块都共有的，可能只是其中的一小部分模块中使用到了这个依赖。

比如：在tlias-web-management、tlias-web-system、tlias-web-report这三个子工程中，都使用到了jwt的依赖。 但是 tlias-pojo、tlias-utils中并不需要这个依赖，那此时，这个依赖，我们不会直接配置在父工程 tlias-parent中，而是哪个模块需要，就在哪个模块中配置。

而由于是一个项目中的多个模块，那多个模块中，我们要使用的同一个依赖的版本要一致，这样便于项目依赖的统一管理。比如：这个jwt依赖，我们都使用的是 0.9.1 这个版本。

![image-20260619165611974](Images/image-20260619165611974.png)

那如果此时需要升级版本，那么就得挨个的去修改模块，这是不便于进行管理的。

****

那么如何统一管理各个依赖的版本？

在Maven当中，实现了继承关系后，<span style="color:red;">可以在父工程的pom文件中通过 `<dependencyManagement>` 来统一管理依赖版本</span>。

将依赖的版本统一定义在父工程当中

![image-20260619165944063](Images/image-20260619165944063.png)

这里《dependencyManagement标签》和《dependencies标签》不同，但是是平级的。

- dependencyManagement标签：统一管理依赖的版本
- dependencies标签：直接引入对应的依赖

- 在父工程中所配置的 `<dependencyManagement>` <span style="color:red;">只能统一管理依赖版本</span>，并不会将这个依赖直接引入进来。 这点和 `<dependencies>` 是不同的
- 子工程要使用这个依赖，还是需要引入的，只是此时就无需指定 `<version>` 版本号了，父工程统一管理。变更依赖版本，只需在父工程中统一变更

子工程使用父工程中统一管理的版本，这也就是Maven的版本锁定



代码实现

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <!--父工程的pom.xml的相对路径-->
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <groupId>com.company</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    
    <!--直接引入对应的依赖-->
    <dependencies>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.46</version>
            <optional>true</optional>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
            <version>3.5.14</version>
            <scope>compile</scope>
        </dependency>

    </dependencies>

    <!--统一管理依赖的版本-->
    <dependencyManagement>
        <dependencies>
            <!-- Source: https://mvnrepository.com/artifact/com.aliyun/alibabacloud-oss-v2 -->
            <dependency>
                <groupId>com.aliyun</groupId>
                <artifactId>alibabacloud-oss-v2</artifactId>
                <version>0.4.0</version>
                <scope>compile</scope>
            </dependency>
            <!-- Source: https://mvnrepository.com/artifact/com.aliyun/credentials-java -->
            <dependency>
                <groupId>com.aliyun</groupId>
                <artifactId>credentials-java</artifactId>
                <version>1.0.3</version>
                <scope>compile</scope>
            </dependency>

            <!-- JJWT 0.12.6（与 Spring Boot 3.5.14 + JDK 21 完全兼容） -->
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-api</artifactId>
                <version>0.12.6</version>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-impl</artifactId>
                <version>0.12.6</version>
                <scope>runtime</scope>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-jackson</artifactId>
                <version>0.12.6</version>
                <scope>runtime</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>


</project>
```





##### 自定义属性/引用属性

我们也可以通过自定义属性及属性引用的形式，在父工程中将依赖的版本号进行集中管理维护。

具体语法为：

自定义属性

`<工具.version>版本号</工具.version>`

```xml
<properties>
    <lombok.version>1.18.34</lombok.version>
</properties>
```

引用属性

`<version>${工具.version}</version>`

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>${lombok.version}</version>
</dependency>
```



![image-20260619171202957](Images/image-20260619171202957.png)

示例代码

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <!--父工程的pom.xml的相对路径-->
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <groupId>com.company</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

        <!--自定义属性-->
        <lombok.version>1.18.46</lombok.version>
        <spring-boot-starter.version>3.5.14</spring-boot-starter.version>
        <alibabacloud-oss-v2.version>0.4.0</alibabacloud-oss-v2.version>
        <credentials-java.version>1.0.3</credentials-java.version>
        <jjwt-api.version>0.12.6</jjwt-api.version>
        <jjwt-impl.version>0.12.6</jjwt-impl.version>

    </properties>


    <!--直接引入对应的依赖-->
    <dependencies>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <optional>true</optional>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
            <version>${spring-boot-starter.version}</version>
            <scope>compile</scope>
        </dependency>

    </dependencies>

    <!--统一管理依赖的版本-->
    <dependencyManagement>
        <dependencies>
            <!-- Source: https://mvnrepository.com/artifact/com.aliyun/alibabacloud-oss-v2 -->
            <dependency>
                <groupId>com.aliyun</groupId>
                <artifactId>alibabacloud-oss-v2</artifactId>
                <version>${alibabacloud-oss-v2.version}</version>
                <scope>compile</scope>
            </dependency>
            <!-- Source: https://mvnrepository.com/artifact/com.aliyun/credentials-java -->
            <dependency>
                <groupId>com.aliyun</groupId>
                <artifactId>credentials-java</artifactId>
                <version>${credentials-java.version}</version>
                <scope>compile</scope>
            </dependency>

            <!-- JJWT 0.12.6（与 Spring Boot 3.5.14 + JDK 21 完全兼容） -->
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-api</artifactId>
                <version>${jjwt-api.version}</version>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-impl</artifactId>
                <version>${jjwt-impl.version}</version>
                <scope>runtime</scope>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-jackson</artifactId>
                <version>${jjwt-api.version}</version>
                <scope>runtime</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

</project>
```



##### 注意事项

**`<dependencyManagement>`** **与** **`<dependencies>`** **的区别是什么?**

- `<dependencies>` 是直接依赖，在父工程配置了依赖，子工程会直接继承下来。 
- `<dependencyManagement>` 是统一管理依赖版本，不会直接依赖，还需要在子工程中引入所需依赖(无需指定版本)



### 聚合

开发一个大型项目，拆分的模块很多，模块之间的依赖关系错综复杂，那此时要进行项目的打包、安装操作，是非常繁琐的。 而我们接下来，要讲解的maven的聚合就是来解决这个问题的，通过maven的聚合就可以轻松实现项目的一键构建（清理、编译、测试、打包、安装等）。

#### 引入

在分模块设计与开发后，现在需要对tlias-web-management这个项目进行打包（核心代码都在这）

就可以发现报错了，因为本地仓库中没有其他模块（还没有对其他模块进行install，本地也就不会有该依赖）

![image-20260619193121605](Images/image-20260619193121605.png)

此时可以选择对本地仓库缺失的三个依赖进行逐个install，然后再进行tlias-web-management进行打包

现在仅针对tlias这个项目来说，目前仅有三个依赖，但实际开发中分模块开发可能会有更多，此时则不可能一个一个去install

所以此时就需要用到Maven中的聚合来解决这个问题



#### 概要

- 聚合
  - 指的是可以将同一个项目当中拆分出来的若干个模块组织成一个整体，同时对项目进行构建
- 聚合工程
  - 一个不具有业务功能的“空”工程（有且仅有一个pom文件）
    - 一般来说，继承关系中的父工程与聚合关系中的聚合工程是同一个
- 作用
  - 快速构建项目（无需根据依赖关系手动构建，直接在聚合工程上构建即可）

![image-20260619194318783](Images/image-20260619194318783.png)

聚合工程中所包含的模块，在构建时，会<span style="color:red;">自动根据模块间的依赖关系设置构建顺序</span>，与聚合工程中模块的配置书写位置无关。

#### 实现

```xml
<!--聚合的模块-->
<modules>
    <module>../tlias-utils</module>
    <module>../tlias-web-management</module>
    <module>../tlias-pojo</module>
</modules>
```

此时查看Maven面板就能发现父工程下包含了子工程

![image-20260619195153775](Images/image-20260619195153775.png)



聚合后可直接对整个项目进行操作

以clean为例，可以发现clean的时候同时对四个都进行了clean

![image-20260619195413901](Images/image-20260619195413901.png)

然后再测试package，发现可以一键打包了

![image-20260619202914058](Images/image-20260619202914058.png)



### 继承与聚合对比

- **继承与聚合是相互独立的**
  - 只继承or只聚合都是可以的
- **作用**
  - 聚合用于快速构建项目
  - 继承用于简化依赖配置、统一管理依赖
- **相同点（联系）：**
  - 聚合与继承的pom.xml文件打包方式均为pom，通常将两种关系制作到同一个pom文件中
  - 聚合与继承均属于设计型模块，并无实际的模块内容
- **不同点：**
  - 聚合是在聚合工程中配置关系，聚合可以感知到参与聚合的模块有哪些
  - 继承是在子模块中配置关系，父模块无法感知哪些子模块继承了自己



## 3.私服

### 概要

在进行多模块开发时，我们所拆分的模块是可以在同一个公司各个项目组之间进行资源共享的。这个模块的资源共享，就需要通过<span style="color:red;">Maven的私服</span>来实现。

私服是一种特殊的远程仓库，它是架设在局域网内的仓库服务，用来代理位于外部的中央仓库，用于解决团队内部的资源共享与资源同步问题

![image-20260619233803527](Images/image-20260619233803527.png)

- **依赖查找顺序：**
  - 本地仓库
  - 私服仓库
  - 中央仓库
- **注意事项：**私服在企业项目开发中，一个项目/公司，只需要一台即可。
  - 无需自行搭建，需要会配置，会使用，会连接上私服进行资源的上传以及下载即可

![image-20260619234551672](Images/image-20260619234551672.png)



### 资源的上传与下载

私服中一般有三个仓库

- RELEASE：存储自己开发的RELEASE发布版本的资源。
  - 发布版本。功能趋于稳定、当前更新停止，可以用于发行的版本，存储在私服中的RELEASE仓库中
- SNAPSHOT：存储自己开发的SNAPSHOT发布版本的资源。
  - 快照版本。功能不稳定、尚处于开发中的版本，即快照版本，存储在私服的SNAPSHOT仓库中。
- Central：存储的是从中央仓库下载下来的依赖。

![image-20260620000428994](Images/image-20260620000428994.png)

分析图片可知

1、设置私服的访问用户名/密码（settings.xml中的servers中配置）

![image-20260620001342497](Images/image-20260620001342497.png)

2、idea的Maven工程的pom文件中配置上传（发布）地址

![image-20260620001713657](Images/image-20260620001713657.png)

3、设置私服依赖下载的仓库组地址（settings.xml中的mirrors, profiles中配置）

配置profiles的原因是因为私服默认不允许访问快照版本的仓库，因为不稳定

![image-20260620001835534](Images/image-20260620001835534.png)

![image-20260620001852295](Images/image-20260620001852295.png)

配置好了上述三步之后，要上传资源到私服仓库，在父工程中执行maven生命周期：`deploy`。



#### 具体操作

1、首先准备好私服，我这里使用sonatype/nexus3:3.81.0镜像和黑马提供的数据自行打了个私服容器

![image-20260626102316078](Images/image-20260626102316078.png)

2、私服准备好后

**设置私服的访问用户名及密码（在自己maven安装目录下的`conf/settings.xml`中的servers中配置）**

```xml
<server>
    <id>maven-releases</id>
    <username>admin</username>
    <password>admin</password>
</server>
    
<server>
    <id>maven-snapshots</id>
    <username>admin</username>
    <password>admin</password>
</server>
```



**设置私服依赖下载的仓库组地址（在自己maven安装目录下的`conf/settings.xml`中的mirrors中配置）**

```xml
<mirror>
    <id>maven-public</id>
    <mirrorOf>*</mirrorOf>
    <url>http://192.168.79.128:8081/repository/maven-public/</url>
</mirror>
```



**设置私服依赖下载的仓库组地址（在自己maven安装目录下的`conf/settings.xml`中的profiles中配置）**

`<id>allow-snapshots</id>`

及`<snapshots><enabled>true</enabled></snapshots>`这一段是开启下载快照版本依赖的，不开启就只能下release的

```xml
<profile>
    <id>allow-snapshots</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <repositories>
        <repository>
            <id>maven-public</id>
            <url>http://192.168.79.128:8081/repository/maven-public/</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
</profile>
```



**IDEA的maven工程的pom文件中配置上传（发布）地址(直接在`tlias-parent(父工程)`中配置发布地址)**

```xml
<distributionManagement>
    <!-- release版本的发布地址 -->
    <repository>
        <id>maven-releases</id>
        <url>http://192.168.79.128:8081/repository/maven-releases/</url>
    </repository>
    <!-- snapshot版本的发布地址 -->
    <snapshotRepository>
        <id>maven-snapshots</id>
        <url>http://192.168.79.128:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

配置好了上述三步之后，要上传资源到私服仓库，在父工程中执行maven生命周期：`deploy`。



****

如果要进行资源的下载，配置好上述信息后，直接在pom文件中引入其坐标即可



# MybatisPlus

对Mybatis的增强，与其关系是合作，而非替代

## 1.快速入门(BaseMapper接口)

### 入门案例

利用黑马提供的Demo项目

1、引入mp坐标（demo项目为sprinboot2）

其本身含有mybatis，可替代mybatis依赖

```xml
<!-- spingboot2 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.15</version>
</dependency>

<!-- spingboot3 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.15</version>
</dependency>
```



2、定义Mapper

自定义的Mapper即成MybatisPlus提供的BaseMapper接口

继承的时候，接口的泛型需要写对应的实体类

![image-20260627152612438](Images/image-20260627152612438.png)

继承BaseMapper接口后，方法都见名知意

mp可以自动生成SQL实现单表的增删改查



### 常见注解

MyBatisPlus通过扫描实体类，并基于反射获取实体类信息作为数据库表信息

<span style="color:red;">约定大于配置</span>

MybatisPlus就是根据PO实体的信息来推断出表的信息，从而生成SQL的。默认情况下：

​	PO 全称是 Persistent Object（持久化对象），中文叫 持久层对象。

​	定义：PO 就是与数据库中某张表 一一对应 的 Java 对象。它的每个属性（字段）一般对应数据库表中的一列。

- MybatisPlus会把PO实体的类名驼峰转下划线作为表名
- MybatisPlus会把PO实体的所有变量名驼峰转下划线作为表的字段名，并根据变量类型推断字段类型
- MybatisPlus会把名为id的字段作为主键



![image-20260627155617848](Images/image-20260627155617848.png)

但很多情况下，默认的实现与实际场景不符，因此MybatisPlus提供了一些注解便于我们声明表信息。

****

MybatisPlus中比较常见的注解如下

- `@TableName`
  - 用来指定表名
  - 表名注解，表示实体类对应的表
- `@TableId`
  - 用来指定表中的主键字段信息
  - 主键注解，表示实体类中的主键字段
- `@TableField`
  - 用来指定表中的普通字段信息



下图是关于这三个注解常见的用法

![image-20260627161005867](Images/image-20260627161005867.png)

#### @TableName

![image-20260627162655588](Images/image-20260627162655588.png)



#### @TableId

![image-20260627163820513](Images/image-20260627163820513.png)

常见的有三种：

- `AUTO`：利用数据库的id自增长
- `INPUT`：手动生成id
- `ASSIGN_ID`：雪花算法生成`Long`类型的全局唯一id
  - MyBatis-Plus 3.4.0 之后，全局默认主键策略是 **`IdType.ASSIGN_ID`（雪花算法）**
  - 注解默认策略是NONE
  - 都配置的情况下：<span style="color:red;">注解优先级大于全局</span>。

****

以Demo项目中的主键id为例

实体类中的属性名和数据库字段名一致，但是数据库设置了自增，那么在实体表中也需要设置上它的类型（自增），否则会与mp默认主键配置冲突。

​	MP 执行插入时，会**自动生成一个雪花算法的 Long 型 ID**，拼到 INSERT SQL 里

​	因为 SQL 里明确带了 id 值，MySQL 就不会触发自增机制，直接用 MP 生成的雪花 ID 插入

​	数据库的 `auto increment` 完全失效，自增值也不会推进

![image-20260627164213497](Images/image-20260627164213497.png)



#### @TableField

一般情况下我们并不需要给字段添加`@TableField`注解，一些特殊情况除外：

- 成员变量名与数据库字段名不一致
- 成员变量是以`isXXX`命名，按照`JavaBean`的规范，`MybatisPlus`识别字段时会把`is`去除，这就导致与数据库不符。
- 成员变量名与数据库一致，但是与数据库的关键字冲突。使用`@TableField`注解给字段名添加转义字符：````

![image-20260627164006586](Images/image-20260627164006586.png)



小结

![image-20260627165600834](Images/image-20260627165600834.png)



### 常见配置

MP提供了丰富的配置选项，官网文档：`https://www.baomidou.com/reference/`。

MP的配置项继承了MyBatis原生配置和一些自己特有的配置。如下图所示

![image-20260627170335588](Images/image-20260627170335588.png)

大多数的配置都有默认值，因此我们都无需配置。但还有一些是没有默认值的，例如:

- 实体类的别名扫描包
- 全局id类型





### 小结

![image-20260627171641254](Images/image-20260627171641254.png)





## 2.核心功能

快速入门中的案例都是以id为条件的简单CRUD，一些复杂条件的SQL语句就要用到一些更高级的功能了。

### 条件构造器

除了新增以外，修改、删除、查询的SQL语句都需要指定where条件。因此BaseMapper中提供的相关方法除了以`id`作为`where`条件以外，还支持更加复杂的`where`条件。

![image-20260627173603485](Images/image-20260627173603485.png)

这里的Wrapper是顶级的父类

![image-20260627173641911](Images/image-20260627173641911.png)

比如AbstractWrapper、QueryWrapper、UpdateWrapper类下的方法

![image-20260627173954229](Images/image-20260627173954229.png)



****

#### QueryWrapper

案例：基于QueryWrapper的查询

**查询**：查询出名字中带`o`的，存款大于等于1000元的人

**更新**：更新用户名为jack的用户的余额为2000

![image-20260627192743845](Images/image-20260627192743845.png)

利用mp的条件构造器完成

示例代码

```java
  @Test
  void testSelectWrapper() {
      // 1、构建条件
      QueryWrapper<User> wrapper = new QueryWrapper<User>()
              .select("id", "username", "info", "balance")
              .like("username", "o")
              .ge("balance", 1000);
      // 2、查询
      List<User> users = userMapper.selectList(wrapper);
      users.forEach(System.out::println);
  }

  @Test
  void testUpdateWrapper(){
      // 1、构建要更新的数据
      User user = new User();
      user.setBalance(2000);
      // 2、构造条件
      QueryWrapper<User> wrapper = new QueryWrapper<User>()
              .eq("username", "jack");
      // 3、更新
      userMapper.update(user, wrapper);
  }
```

****

#### UpdateWrapper

案例：更新id为1，2，4的用户余额，扣200

![image-20260627195858714](Images/image-20260627195858714.png)

```java
  @Test
  void testUpdateWrapper(){
      List<Long> ids = List.of(1L, 2L, 4L);
      UpdateWrapper<User> wrapper = new UpdateWrapper<User>()
              .setSql("balance = balance - 200")
                      .in("id", ids);

      // 2、更新
      userMapper.update(null, wrapper);
  }
```



****

#### LambdaQueryWrapper（规范写法）--重难点

但以上的写法都属于硬编码：字段名写死了，在企业开发中应当使用Lambda表达式来写

​	解决办法是基于变量的`gettter`方法结合反射技术。因此我们只要将条件对应的字段的`getter`方法传递给MybatisPlus，它就能计算出对应的变量名了。而传递方法可以使用JDK8中的`方法引用`和`Lambda`表达式。 因此MybatisPlus又提供了一套基于Lambda的Wrapper，包含两个：

- LambdaQueryWrapper
- LambdaUpdateWrapper

分别对应QueryWrapper和UpdateWrapper



以第一个案例为例改写：

```java
@Test
void testLambdaQueryWrapper() {
    // 1、构建条件
    LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<User>()
            .select(User::getId, User::getUsername, User::getInfo, User::getBalance)
            .like(User::getUsername, "o")
            .ge(User::getBalance, 1000);
    // 2、查询
    List<User> users = userMapper.selectList(wrapper);
    users.forEach(System.out::println);
}
```

再举个delete的例子

案例：删除所有余额小于 1000 的用户

```java
@Test
void testDeleteByCondition() {
  	// 不使用new的方式，而是通过mp官方推荐的方式，通过静态方法点出来
		LambdaQueryWrapper<User> wrapper = Wrappers.<User>lambdaQuery()
            .lt(User::getBalance, 1000); // 条件：balance < 1000
    userMapper.delete(wrapper);
}
```



​	这里`User""getUsername`：

​	可以把 `User::getUsername` 直接理解成<span style="color:red;"> **「字段 username 的安全写法」**</span>，它和之前写的字符串 `"username"` 最终效果完全一样 —— 都是告诉 MyBatis-Plus：这次条件针对的是 `username` 这个数据库字段。



它是怎么从 get 方法找到数据库字段的？

这是 MyBatis-Plus 利用 **JavaBean 命名规范 + 可序列化 Lambda 反射** 实现的，整个过程自动完成：

1. **JavaBean 固定命名规则**

   实体类的 getter 方法有统一约定：

   - 字段 `username` → 对应 `getUsername()`
   - 字段`createTime`→ 对应`getCreateTime()`
     - 规律：get+ 字段名首字母大写
     
   
2. MP 拿到 `User::getUsername` 这个方法引用后，会通过反射解析出方法名 `getUsername`

3. 去掉前缀 `get`，首字母小写 → 得到 Java 属性名 `username`

4. 再根据 MP 默认的「驼峰转下划线」规则，映射成最终的数据库字段名

   - 如果是 `User::getCreateTime` → 会自动转成数据库字段 `create_time`

这里暂时不需要关心底层解析，只要记住：**`类名::getXxx` 就对应表中的 xxx 字段**。

注意区分：

- `user.getUsername()`：这是**执行方法**，拿到具体的返回值（比如字符串 "jack"）
- `User::getUsername`：这是**方法引用**，传进去的是「方法本身」，MP 拿到它是为了解析出字段名，不会真的执行这个 get 方法拿值

这也是为什么它能作为条件的「字段参数」，而不是作为值参数。



#### 用法概括

- `QueryWrapper` 和`LambdaQueryWrapper`
  - 这两个通常用来<span style="color:red;">构建select、update、delete的where条件部分</span>
- `UpdateWrapper`和`LambdaUpdateWrapper`
  - 通常只有在<span style="color:red;">set语句</span>比较特殊才使用
- 尽量使用**LambdaQueryWrapper和LambdaUpdateWrapper**，避免硬编码问题



### 自定义SQL

#### 概要

在演示UpdateWrapper的案例中，在代码中写了更新的SQL语句

`.setSql("balance = balance - 200")`

这种写法在某些企业也是不允许的，因为SQL语句最好都维护在**持久层**，而不是业务层。

就当前案例来说，由于条件是in语句，只能将SQL写在Mapper.xml文件，利用foreach来生成动态SQL。

这种写法过于麻烦，MP为此提供了自定义SQL功能，可以<span style="color:red;">利用Wrapper生成查询条件，再结合Mapper.xml编写SQL</span>。

通俗来说就是：可以<span style="color:red;">利用MP的Wrapper构建复杂的where条件，然后自定义SQL语句中剩下的部分</span>，

自定义SQL：以前利用MP的Wrapper来生成所有的SQL，而现在则只有Where用MP生成

![image-20260629115704713](Images/image-20260629115704713.png)

#### 实现步骤

核心：<span style="color:red;">利用MP的Wrapper来生成Where部分的SQL</span>。

1、基于Wrapper构建where条件

![image-20260629120226683](Images/image-20260629120226683.png)

2、在mapper方法参数中用@Param注解声明wrapper变量名称，<span style="color:red;">必须是ew</span>。

![image-20260629120346727](Images/image-20260629120346727.png)

3、自定义SQL，并使用Wrapper条件

![image-20260629120746893](Images/image-20260629120746893.png)



#### 单表

案例：改写如下代码符合规范

![image-20260627195858714](Images/image-20260627195858714.png)

```java
@Test
void testUpdateWrapper() {
    List<Long> ids = List.of(1L, 2L, 4L);
    UpdateWrapper<User> wrapper = new UpdateWrapper<User>()
            .setSql("balance = balance - 200")
            .in("id", ids);
    // 2、更新
    userMapper.update(null, wrapper);
}
```



改写的代码如下

test

```java
@Test
void testCustomSqlUpdate() {
    // 1、构建更新条件
    List<Long> ids = List.of(1L, 2L, 4L);
    int amount = 200;
    // 2、定义条件
    LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<User>()
            .in(User::getId, ids);
    // 3、自定义SQL方法
    userMapper.updateBalanceByIds(wrapper, amount);
}
```



userMapper

这里的别名`ew`是固定写法，如果不记得则使用枚举

![image-20260629150147884](Images/image-20260629150147884.png)

```java
void updateBalanceByIds(@Param("ew") LambdaQueryWrapper<User> wrapper, @Param("amount") int amount);
```



UserMapper.xml

where部分条件使用**拼接符号**：`${ew.customSqlSegment}`，目前来看应该是固定写法

```xml
<update id="updateBalanceByIds">
    UPDATE user SET balance = balance - #{amount} ${ew.customSqlSegment}
</update>
```



#### 多表

理论上来讲MyBatisPlus是不支持多表查询的，不过我们可以利用Wrapper中自定义条件结合自定义SQL来实现多表查询的效果。

案例：查询所有收货地址在北京并且用户id在1、2、4之中的用户

Mybatis的SQL

```xml
<select id="queryUserByIdAndAddr" resultType="com.itheima.mp.domain.po.User">
    SELECT *
    FROM user u
    INNER JOIN address a ON u.id = a.user_id
    WHERE u.id
    <foreach collection="ids" separator="," item="id" open="IN (" close=")">
        #{id}
    </foreach>
    AND a.city = #{city}
</select>
```



基于自定义SQL结合Wrapper的玩法，我们就可以利用Wrapper来构建查询条件，然后手写SELECT及FROM部分，实现多表查询。

test

```java
/*
* 查询所有收货地址在北京并且用户id在1、2、4之中的用户
* */
@Test
void testQuery() {
    // 1、构建更新条件
    List<Long> ids = List.of(1L, 2L, 4L);
    String address = "北京";

    // 2、使用QueryWrapper定义条件（LambdaQueryWrapper不支持跨表）
    QueryWrapper<User> wrapper = new QueryWrapper<User>()
            .in("u.id", ids)
            .eq("addr.city", address);

    // 3、自定义SQL方法
    List<User> users = userMapper.queryUserByIdAndAddr(wrapper);
}
```



UserMapper.xml

```xml
<select id="queryUserByIdAndAddr" resultType="com.itheima.mp.domain.po.User">
    SELECT u.*
    FROM user AS u
             INNER JOIN address AS addr ON u.id = addr.user_id
    ${ew.customSqlSegment}
</select>
```



但我问了AI，有更简单的方法（能直接使用mp内置的方法实现）

```java
@Test
void testQuery() {
    // 1、构建更新条件
    List<Long> ids = List.of(1L, 2L, 4L);
    String address = "北京";

    // 2、使用QueryWrapper进行跨表查询
    QueryWrapper<User> wrapper = new QueryWrapper<User>()
            .select("u.*")
            .from("user u")
            .innerJoin("address addr ON u.id = addr.user_id")
            .in("u.id", ids)
            .eq("addr.city", address);

    // 3、执行查询
    List<User> users = userMapper.selectList(wrapper);
    users.forEach(System.out::println);
}
```







### IService接口

#### 概要

MybatisPlus不仅提供了BaseMapper，还提供了通用的Service接口及默认实现，封装了一些常用的service模板方法。 通用接口为`IService`，默认实现为`ServiceImpl`，其中封装的方法可以分为以下几类：

- `save`：新增
- `remove`：删除
- `update`：更新
- `get`：查询单个结果
- `list`：查询集合结果
- `count`：计数
- `page`：分页查询

****

![image-20260629145815752](Images/image-20260629145815752.png)

新增：

- `save`是新增单个元素
- `saveBatch`是批量新增
- `saveOrUpdate`是根据id判断，如果数据存在就更新，不存在则新增
- `saveOrUpdateBatch`是批量的新增或修改

删除：

- `removeById`：根据id删除
- `removeByIds`：根据id批量删除
- `removeByMap`：根据Map中的键值对为条件删除
- `remove(Wrapper<T>)`：根据Wrapper条件删除
- `removeBatchByIds`：批量删除（jdbc批量提交）

修改：

- `updateById`：根据id修改
- `update(Wrapper<T>)`：根据`UpdateWrapper`修改，`Wrapper`中包含`set`和`where`部分
- `update(T，Wrapper<T>)`：按照`T`内的数据修改与`Wrapper`匹配到的数据
- `updateBatchById`：根据id批量修改

查询

Get

- `getById`：根据id查询1条数据
- `getOne(Wrapper<T>)`：根据`Wrapper`查询1条数据
- `getBaseMapper`：获取`Service`内的`BaseMapper`实现，某些时候需要直接调用`Mapper`内的自定义`SQL`时可以用这个方法获取到`Mapper`

List

- `listByIds`：根据id批量查询
- `list(Wrapper<T>)`：根据Wrapper条件查询多条数据
- `list()`：查询所有

Count

- `count()`：统计所有数量
- `count(Wrapper<T>)`：统计符合`Wrapper`条件的数据数量



#### 基本实现

如何使用？

自定义的UserService接口继承IService接口

我们的实现类UserServiceImpl继承Iservice的实现类ServiceImpl

![image-20260629160209640](Images/image-20260629160209640.png)

1、创建service接口，并继承IService<>接口

```java
package com.itheima.mp.service;

import com.baomidou.mybatisplus.extension.service.IService;
import com.itheima.mp.domain.po.User;

public interface IUserService extends IService<User> {
}
```

2、《IUserService的实现类》继承《Iservice的实现类ServiceImpl》，并实现IUserService接口

```java
package com.itheima.mp.service.impl;

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.itheima.mp.domain.po.User;
import com.itheima.mp.service.IUserService;
import com.itheima.mp.mapper.UserMapper;
import org.springframework.stereotype.Service;

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
}
```

下图中包路径错了，应该是`~mp.service～`。

![image-20260629161818143](Images/image-20260629161818143.png)



****

小结

![image-20260629163153847](Images/image-20260629163153847.png)



#### 基础业务接口

补充一下关于pojo的信息

![image-20260629171439024](Images/image-20260629171439024.png)

需求：基于Restful风格实现下列接口

![image-20260629170115617](Images/image-20260629170115617.png)

这里用到了Swagger，理解为是**嵌在项目里的「自动文档 + 轻量版 Postman」**。

新增注解：

- lombok
  - @RequiredArgsConstructor
    - 必备的构造函数。只会对需要在一开始初始化的变量去作构造（比如用final关键字修饰的）
- Swagger/Knife4j
  - @Api
  - @ApiOperation
  - @ApiParam



前置准备工作

```xml
<!--swagger-->
<dependency>
    <groupId>com.github.xiaoymin</groupId>
    <artifactId>knife4j-openapi2-spring-boot-starter</artifactId>
    <version>4.1.0</version>
</dependency>
<!--web-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

yaml

```yaml
knife4j:
  enable: true
  openapi:
    title: 用户管理接口文档
    description: "用户管理接口文档"
    email: zhanghuyi@itcast.cn
    concat: 虎哥
    url: https://www.itcast.cn
    version: v1.0.0
    group:
      default:
        group-name: default
        api-rule: package
        api-rule-resources:
          - com.itheima.mp.controller
```

****

前四个接口属于简单业务接口，有了mp后不需要写service层代码

controller

```java
package com.itheima.mp.controller;

import cn.hutool.core.bean.BeanUtil;
import com.itheima.mp.domain.dto.UserFormDTO;
import com.itheima.mp.domain.po.User;
import com.itheima.mp.domain.vo.UserVO;
import com.itheima.mp.service.IUserService;
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;
import io.swagger.annotations.ApiParam;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/users")
@RequiredArgsConstructor
@Api(tags = "用户管理接口") // swagger
public class UserController {

    private final IUserService userService;

    @ApiOperation("新增用户接口")
    @PostMapping
    public void saveUser(@RequestBody UserFormDTO userFormDTO){
        // 1、把DTO拷贝到PO
        User user = BeanUtil.copyProperties(userFormDTO, User.class);
        // 2、新增
        userService.save(user);
    }

    @ApiOperation("删除用户接口")
    @DeleteMapping("{id}")
    public void deleteUserById(@ApiParam("用户id") @PathVariable Long id){
        // 删除
        userService.removeById(id);
    }

    @ApiOperation("根据id查询用户接口")
    @GetMapping("{id}")
    public UserVO queryUserById(@ApiParam("用户id") @PathVariable Long id){
        // 1、查询用户PO
        User user = userService.getById(id);
        // 2、把PO拷贝到VO
        return BeanUtil.copyProperties(user, UserVO.class);
    }

    @ApiOperation("根据id批量查询用户接口")
    @GetMapping
    public List<UserVO> queryUserById(@ApiParam("用户id集合") @RequestParam("ids") List<Long> ids){
        // 1、查询用户PO
        List<User> userList = userService.listByIds(ids);
        // 2、把PO拷贝到VO
        return BeanUtil.copyToList(userList, UserVO.class);
    }
}
```





#### 复杂业务接口

第五个，根据id扣除金额属于复杂业务接口，此时就需要编写service代码了

controller

```java
@ApiOperation("根据id扣减用户余额接口")
@PutMapping("{id}/deduction/{money}")
public void deductBalance(
        @ApiParam("用户id") @PathVariable("id") Long id,
        @ApiParam("扣除的金额") @PathVariable("money") Integer money) {
    userService.deductBalance(id, money);
}
```

impl

```java
package com.itheima.mp.service.impl;

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.itheima.mp.domain.po.User;
import com.itheima.mp.service.IUserService;
import com.itheima.mp.mapper.UserMapper;
import org.springframework.stereotype.Service;

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    public void deductBalance(Long id, Integer money) {
        // 1、获取该用户
        User user = getById(id);
        // 2、判断用户状态
        if (user == null || user.getStatus() == 2){
            throw new RuntimeException("用户状态异常");
        }
        // 3、判断用户余额
        if (user.getBalance() < money){
            throw new RuntimeException("用户余额不足");
        }
        // 4、扣减金额
        baseMapper.deductBalance(id, money);
    }
}
```

UserMapper

```java
package com.itheima.mp.mapper;

import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.core.conditions.query.QueryWrapper;
import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import com.baomidou.mybatisplus.core.toolkit.Constants;
import com.itheima.mp.domain.po.User;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.Update;

import java.util.List;

public interface UserMapper extends BaseMapper<User> {
    @Update("UPDATE user SET balance = balance - #{money} WHERE id = #{id}")
    void deductBalance(@Param("id") Long id,@Param("money") Integer money);
}
```



#### Lambda方法

IService中还提供了Lambda功能来简化我们的复杂查询及更新功能



##### lambdaQuery()

实现一个根据复杂条件查询用户的接口，查询条件如下：

- name：用户名关键字，可以为空
- status：用户状态，可以为空
- minBalance：最小余额，可以为空
- maxBalance：最大余额，可以为空

可以理解成一个用户的后台管理界面，管理员可以自己选择条件来筛选用户，因此上述条件不一定存在，需要做判断。

MyBatis中实现如下图所示

![image-20260629192148062](Images/image-20260629192148062.png)

controller

```java
@ApiOperation("实现根据复杂条件查询用户的接口")
@GetMapping("/list")
public List<User> queryUsers(UserQuery query){
    return userService.queryUsers(query);
}
```

impl

```java
@Override
public List<User> queryUsers(UserQuery query) {
    return lambdaQuery()
            .like(query.getName() != null, User::getUsername, query.getName())
            .eq(query.getStatus() != null, User::getStatus, query.getStatus())
            .ge(query.getMinBalance() != null, User::getBalance, query.getMinBalance())
            .le(query.getMaxBalance() != null, User::getBalance, query.getMaxBalance())
            .list();
}
```

可以发现lambdaQuery方法中除了可以构建条件，还需要在链式编程的最后添加一个`list()`，这是在告诉MP我们的调用结果需要是一个list集合。这里不仅可以用`list()`，可选的方法有：

- `.one()`：最多1个结果
- `.list()`：返回集合结果
- `.count()`：返回计数结果

MybatisPlus会根据链式编程的最后一个方法来判断最终的返回结果。



##### lambdaUpdate()

改造根据id修改用户余额的接口

要求：如果扣减后余额为0，则将用户status修改为冻结状态（2）

service

```java
package com.itheima.mp.service.impl;

import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.itheima.mp.domain.po.User;
import com.itheima.mp.domain.query.UserQuery;
import com.itheima.mp.service.IUserService;
import com.itheima.mp.mapper.UserMapper;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
    @Override
    @Transactional
    public void deductBalance(Long id, Integer money) {
        // 1、获取该用户
        User user = getById(id);
        // 2、判断用户状态
        if (user == null || user.getStatus() == 2){
            throw new RuntimeException("用户状态异常");
        }
        // 3、判断用户余额
        if (user.getBalance() < money){
            throw new RuntimeException("用户余额不足");
        }
        // 4、扣减金额
//        baseMapper.deductBalance(id, money);
        // 新增需求：如果扣减后余额为0，则将用户status修改为冻结状态（2）
        int remainBalance = user.getBalance() - money;
        lambdaUpdate()
                .set(User::getBalance, remainBalance)                     // 更新余额
                .set(remainBalance == 0, User::getStatus, 2) // 动态判断，是否更新status
                .eq(User::getId, id)
                .eq(User::getBalance, user.getBalance())                  // 乐观锁
                .update();
    }
}
```





#### 批量处理分析

`MybatisPlus`的批处理是基于jdbc底层`PrepareStatement`的预编译模式

以批量更新为例：

在mysql中批量提交，最终在数据库执行时还是会有多条insert语句，逐条插入数据，比如此时更新1000条数据，那么就是1000条SQL。

![image-20260629202534489](Images/image-20260629202534489.png)

但这种方式还不是最佳的，最佳的应当是更新1000条数据，只用一个SQL语句，`VALUES()～·`能拼接很多条

![image-20260629202549847](Images/image-20260629202549847.png)

传统的时候就在xml中使用foreach标签拼接SQL

​	MP是能够帮我们实现的，但是这里需要更改MySQL中的一个参数：<span style="color:red;">rewriteBatchedStatements</span>。

顾名思义，就是重写批处理的`statement`语句。官方链接：`https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-performance-extensions.html`。

这个参数默认值是false，需要我们更改为true。

url中加上：`&rewriteBatchedStatements=true`

```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/mp?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true&serverTimezone=Asia/Shanghai&rewriteBatchedStatements=true
    driver-class-name: com.mysql.cj.jdbc.Driver
```



![image-20260629202416562](Images/image-20260629202416562.png)



## 3.扩展功能

MyBatisPlus插件

![d5fa004472f9ef5e6fca5c90c273a6db](Images/d5fa004472f9ef5e6fca5c90c273a6db.png)

### 代码生成（插件提供）

新版idea在Tools标签下

![image-20260630103130471](Images/image-20260630103130471.png)

窗口中有很多信息需要填，示例信息如下：

![image-20260630103151821](Images/image-20260630103151821.png)

以生成Address为例，信息填好好，点击代码生成即可

![image-20260630110218870](Images/image-20260630110218870.png)

### 静态工具

![image-20260630110909776](Images/image-20260630110909776.png)

可以看到MybatisPlus提供静态工具类Db和IService接口中方法几乎完全一致

除了一点：由于是静态方法，不能有泛型，需要我们主动传字节码文件过去，让它通过反射获取表信息。

而新增和修改传的都是整个对象，此时也就不需要字节码文件了

那么为什么需要两套相似的方法？

****

通过下面的案例引入：

需求：

1、改造根据id查询用户的接口，查询用户的同时，查询出用户对应的所有地址

2、改造根据id批量查询用户的接口，查询用户的同时，查询出用户对应的所有地址

3、实现根据用户id查询收货地址功能，需要验证用户状态，冻结用户抛出异常（练习）



问题1 2:在userService中要注入addressService;

问题3:在addressService中要注入userService

这里就能看出问题了：<span style="color:red;">两个Service相互注入，就会出现循环依赖</span>。

​	循环依赖就是指互相注入，spring不能初始化bean对象



那么此时就可以利用mp提供的Db静态工具类来完成

代码1

```java
@ApiOperation("根据id查询用户接口")
@GetMapping("{id}")
public UserVO queryUserById(@ApiParam("用户id") @PathVariable Long id) {
    // 修改需求：查询用户的同时，返回用户的地址
    return userService.queryUserAndAddressById(id);
}
```

```java
@Override
public UserVO queryUserAndAddressById(Long id) {
    // 1、查询用户
    User user = getById(id);
    if (user == null || user.getStatus() == 2){
        throw new RuntimeException("用户状态异常");
    }
    // 2、查询地址
    List<Address> addresses = Db.lambdaQuery(Address.class).eq(Address::getUserId, id).list();
    // 3、封装VO
    // 把UserPO转成VO
    UserVO userVO = BeanUtil.copyProperties(user, UserVO.class);
    // 转地址VO
    if (CollUtil.isNotEmpty(addresses)){
        // 地址不为空，再赋值
        userVO.setAddresses(BeanUtil.copyToList(addresses, AddressVO.class));
    }
    return userVO;
}
```





代码2

```java
@ApiOperation("根据id批量查询用户接口")
@GetMapping
public List<UserVO> queryUserById(@ApiParam("用户id集合") @RequestParam("ids") List<Long> ids) {
    // 修改需求：查询用户的同时，返回用户的地址
    return userService.queryUserAndAddressByIds(ids);
}
```

```java
@Override
public List<UserVO> queryUserAndAddressByIds(List<Long> ids) {
    // 1、查询用户
    List<User> userList = listByIds(ids);
    if (CollUtil.isEmpty(userList)) {
        // 返回一个空集合
        return Collections.emptyList();
    }
    // 2、查询地址
    // 先获取用户id集合
    List<Long> userIdList = userList.stream().map(User::getId).collect(Collectors.toList());
    /*List<Long> userIds = userList.stream().map(new Function<User, Long>() {
        @Override
        public Long apply(User user) {
            return user.getId();
        }
    }).collect(Collectors.toList());*/
    // 再通过id获取地址
    List<Address> addresses = Db.lambdaQuery(Address.class).in(Address::getUserId, userIdList).list();
    // 4、处理地址集合
    // 用户地址集合分组处理，相同用户的放入一个集合（组）中
    // 利用stream流：分组的方法
    List<AddressVO> addressVOS = BeanUtil.copyToList(addresses, AddressVO.class);
    Map<Long, List<AddressVO>> addressVOMap = new HashMap<>();
    if (CollUtil.isNotEmpty(addressVOS)) {
        addressVOMap = addressVOS.stream().collect(Collectors.groupingBy(AddressVO::getUserId));
    }
    // 3、转换VO
    List<UserVO> list = new ArrayList<>(userList.size());
    for (User user : userList) {
        // userPO转成VO
        UserVO userVO = BeanUtil.copyProperties(user, UserVO.class);
        // 拿到user对应的address
        // 在这里发现上述得到的地址集合是所有用户的地址集合，此时需要拿到当前用户的地址
        // 5、在上述得到根据用户id分组后的地址，再进行赋值
        userVO.setAddresses(addressVOMap.get(user.getId()));
        list.add(userVO);
    }
    return list;
}
```





### 逻辑删除

对于一些比较重要的数据，我们往往会采用逻辑删除的方案，即：

- 在表中添加一个字段标记数据是否被删除
- 当删除数据时把标记置为true/1
- 查询时过滤掉标记为true/1的数据

一旦采用了逻辑删除，所有的查询和删除逻辑都要跟着变化，非常麻烦。

​	为了解决这个问题，MybatisPlus就添加了对逻辑删除的支持。

**注意**：只有MybatisPlus生成的SQL语句才支持自动的逻辑删除，自定义SQL需要自己手动处理逻辑删除。



MybatisPlus提供了逻辑删除的功能，无需改变方法调用的方式，而是在底层帮我们自动修改CRUD的语句。我们要做的就是<span style="color:red;">在yaml文件中配置逻辑删除的字段名称和值</span>即可：

```yaml
mybatis-plus:
  global-config:
    db-config:
      logic-delete-field: deleted # 全局逻辑删除的实体字段名(since 3.3.0,配置后可以忽略不配置步骤2)
      logic-delete-value: 1 # 逻辑已删除值(默认为 1)
      logic-not-delete-value: 0 # 逻辑未删除值(默认为 0)
```

![image-20260630151335926](Images/image-20260630151335926.png)



但逻辑删除本身也有自己的问题，比如：

- 会导致数据库表垃圾数据越来越多，从而影响查询效率
- SQL中全都需要对逻辑删除字段做判断，影响查询效率

因此，不太推荐采用逻辑删除功能，如果数据不能删除，可以采用把数据迁移到其它表的办法。



### 枚举处理器

#### 概要

![image-20260630160750626](Images/image-20260630160750626.png)

![image-20260630161005523](Images/image-20260630161005523.png)

像这种字段我们一般会定义一个枚举，做业务判断的时候就可以直接基于枚举做比较。但是我们数据库采用的是`int`类型，对应的PO也是`Integer`。因此业务操作时必须手动把`枚举`与`Integer`转换，非常麻烦。

****

在Mybatis中，其自带有类型转换（Java类型转换～数据库类型）

![image-20260630161130723](Images/image-20260630161130723.png)

能够看到Mybatis中也有一个`EnumOrdinalTypeHandler`枚举处理器，但是mybatis中这个不够好（原因未知）

所以，mp中对mybatis作了增强，多提供了枚举和json的处理器

![image-20260630161406564](Images/image-20260630161406564.png)

MybatisPlus提供了一个处理枚举的类型转换器，可以帮我们**把枚举类型与数据库类型自动转换**。

****

使用mp中的枚举处理器分两步：(在已有枚举类的基础下)

1、加注解`@EnumValue`

​	注解来标记枚举属性：标记枚举属性完成与数据库的映射

2、在yaml配置文件中配置全局枚举处理器，让其生效

![image-20260630161724241](Images/image-20260630161724241.png)

```yaml
mybatis-plus:
  configuration:
    default-enum-type-handler: com.baomidou.mybatisplus.core.handlers.MybatisEnumTypeHandler
```



#### 基本实现

Enum

```java
package com.itheima.mp.enums;

import com.baomidou.mybatisplus.annotation.EnumValue;
import lombok.Getter;

@Getter
public enum UserStatus {
    NORMAL(1, "正常"),
    FROZEN(2, "冻结")
    ;

    @EnumValue // 标记数据库存的值是value
    private final int value;
  	@JsonValue // 设置此枚举类型序列化后展示的字段，标记在desc上，返回就是正常/冻结。value上返回就是1/2
    private final String desc;

    UserStatus(int value, String desc) {
        this.value = value;
        this.desc = desc;
    }
}
```



### Json处理器

mp中对mybatis作了增强，多提供了枚举和json的处理器

![image-20260630165003204](Images/image-20260630165003204.png)

这三者的区别就在于：底层使用的技术不同

****

使用有两个步骤：

1、加注解`@TableField(typeHandler = JacksonTypeHandler.class)`

2、加注解`@TableName(autoResultMap = true)`

![image-20260630170055896](Images/image-20260630170055896.png)

****

基本实现

```java
package com.itheima.mp.domain.po;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor(staticName = "of") // 多提供个静态方法，能直接通过.of创建对象
public class UserInfo {
    private Integer age;
    private String intro;
    private String gender;
}
```

PO

```java
@TableName(value = "user", autoResultMap = true)
public class User {
    /**
     * 详细信息
     */
    @TableField(typeHandler = JacksonTypeHandler.class)
    private UserInfo info;
}
```

VO也记得改就行



## 4.插件功能

MybatisPlus提供了很多的插件功能，进一步拓展其功能。目前已有的插件有：

- `PaginationInnerInterceptor`：自动分页
- `TenantLineInnerInterceptor`：多租户
- `DynamicTableNameInnerInterceptor`：动态表名
- `OptimisticLockerInnerInterceptor`：乐观锁
- `IllegalSQLInnerInterceptor`：SQL性能规范插件，检测并拦截垃圾SQL
- `BlockAttackInnerInterceptor`：防止全表更新与删除



使用多个分页插件的时候需要注意插件定义顺序，建议使用顺序如下：

- 多租户,动态表名
- 分页,乐观锁
- sql 性能规范,防止全表更新与删除



其中分页插件最为常用

### 分页插件

#### 使用

1、首先，要在配置类中注册MyBatisPlus的核心插件，同时添加分页插件

拦截器中其实是空的，需要手动添加插件

![image-20260630183430807](Images/image-20260630183430807.png)

2、使用分页api

![image-20260630183956429](Images/image-20260630183956429.png)

![image-20260630184356649](Images/image-20260630184356649.png)



#### 基本实现

1、定义mp拦截器

```java
package com.itheima.mp.config;

import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyBatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor(){
        // 1、创建核心（拦截器）
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        // 2、往核心拦截器中添加分页插件
        // PaginationInnerInterceptor() 参数可以指定数据库的类型，比如这里是MySQL
        PaginationInnerInterceptor paginationInnerInterceptor = new PaginationInnerInterceptor(DbType.MYSQL);
        // 可以对分页插件作额外配置
        paginationInnerInterceptor.setMaxLimit(1000L);
        // 3、添加分页插件
        interceptor.addInnerInterceptor(paginationInnerInterceptor);
        // 最终返回拦截器
        return interceptor;
    }
}
```



2、实现demo

```java
@Test
void testPage(){
    // 1、设置分页参数
    int startPage = 1;
    int pageSize = 2;
    // 2、设置分页条件
    Page<User> page = Page.of(startPage, pageSize);
    // 3、设置分页后排序条件
    OrderItem orderItem = new OrderItem();
    page.addOrder(orderItem.setColumn("balance"), orderItem.setAsc(true));
    Page<User> p = userService.page(page);
    System.out.println("当前页数据："+ p.getTotal());
    List<User> pageData = p.getRecords();
    pageData.forEach(System.out::println);
}
```



#### 通用分页实体

案例：实现一个用户分页查询接口。

![image-20260630191414716](Images/image-20260630191414716.png)

controller

```java
@ApiOperation("实现根据条件分页查询用户的接口")
@GetMapping("/page")
public Page<UserVO> queryUsersPage(UserQuery query){
    return userService.queryUsersPage(query);
}
```

impl

```java
@Override
public Page<UserVO> queryUsersPage(UserQuery query) {
    // 1、设置分页参数
    // 2、设置分页条件
    Page<User> userPage = Page.of(query.getPageNo(), query.getPageSize());
    // 排序条件
    if (StrUtil.isNotBlank(query.getSortBy())) {
        // 如果不为空，则按照排序字段排序
        OrderItem orderItem = new OrderItem();
        userPage.addOrder(orderItem.setColumn(query.getSortBy()), orderItem.setAsc(query.getIsAsc()));
    } else {
        // 排序字段为空，默认按照更新时间排序
        OrderItem orderItem = new OrderItem();
        userPage.addOrder(orderItem.setColumn("update_time"), orderItem.setAsc(false));
    }
    // 3、分页查询
    // 可以使用lambdaQuery进行查询
    Page<User> page = lambdaQuery()
            .like(query.getName() != null, User::getUsername, query.getName())
            .eq(query.getStatus() != null, User::getStatus, query.getStatus())
            .page(userPage);
    // 4、封装vo结果
    Page<UserVO> p = new Page<>();
    // 总条数
    p.setTotal(page.getTotal());
    // 总页数
    p.setPages(page.getPages());
    // 当前页数据
    List<User> records = page.getRecords();
    if (CollUtil.isEmpty(records)) {
        // 如果当前页数据为空，则直接给空集合
        p.setRecords(Collections.emptyList());
    }
    // 当前页数据不为空，则添加
    List<UserVO> userVOS = BeanUtil.copyToList(records, UserVO.class);
    p.setRecords(userVOS);
    // 5、返回
    return p;
}
```

****

从案例来看，其实分页还是很麻烦的，且很多地方是和业务没什么关系的

那么此时就可以封装起来

1、在PageQuery中定义方法，将PageQuery对象转为MyBatisPlus中的Page对象

需改造的代码：

```java
// 1、设置分页参数
// 2、设置分页条件
Page<User> userPage = Page.of(query.getPageNo(), query.getPageSize());
// 排序条件
if (StrUtil.isNotBlank(query.getSortBy())) {
    // 如果不为空，则按照排序字段排序
    OrderItem orderItem = new OrderItem();
    userPage.addOrder(orderItem.setColumn(query.getSortBy()), orderItem.setAsc(query.getIsAsc()));
} else {
    // 排序字段为空，默认按照更新时间排序
    OrderItem orderItem = new OrderItem();
    userPage.addOrder(orderItem.setColumn("update_time"), orderItem.setAsc(false));
}
```

2、在PageDTO中定义方法，将MyBatisPlus中的Page结果转为PageDTO结果

需改造的代码

```java
// 3、分页查询
// 可以使用lambdaQuery进行查询
Page<User> page = lambdaQuery()
        .like(query.getName() != null, User::getUsername, query.getName())
        .eq(query.getStatus() != null, User::getStatus, query.getStatus())
        .page(userPage);
// 4、封装vo结果
Page<UserVO> p = new Page<>();
// 总条数
p.setTotal(page.getTotal());
// 总页数
p.setPages(page.getPages());
// 当前页数据
List<User> records = page.getRecords();
if (CollUtil.isEmpty(records)) {
    // 如果当前页数据为空，则直接给空集合
    p.setRecords(Collections.emptyList());
}
// 当前页数据不为空，则添加
List<UserVO> userVOS = BeanUtil.copyToList(records, UserVO.class);
p.setRecords(userVOS);
```



改造后的代码

PageQuery

```java
package com.itheima.mp.domain.query;

import com.baomidou.mybatisplus.core.metadata.OrderItem;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import io.swagger.annotations.ApiModel;
import io.swagger.annotations.ApiModelProperty;
import lombok.Data;

@Data
@ApiModel(description = "分页查询实体")
public class PageQuery {
    @ApiModelProperty("页码")
    private Integer pageNo = 1;
    @ApiModelProperty("一页展示的数据条数")
    private Integer pageSize = 5;
    @ApiModelProperty("排序字段")
    private String sortBy;
    @ApiModelProperty("是否升序")
    private Boolean isAsc = true;

    public <T>  Page<T> toMpPage(OrderItem ... orders){
        // 1.分页条件
        Page<T> p = Page.of(pageNo, pageSize);
        // 2.排序条件
        // 2.1.先看前端有没有传排序字段
        if (sortBy != null) {
            OrderItem orderItem = new OrderItem();
            p.addOrder(orderItem.setColumn(sortBy), orderItem.setAsc(isAsc));
            return p;
        }
        // 2.2.再看有没有手动指定排序字段
        if(orders != null){
            p.addOrder(orders);
        }
        return p;
    }

    public <T> Page<T> toMpPage(String defaultSortBy, boolean isAsc){
        OrderItem orderItem = new OrderItem();
        orderItem.setColumn(defaultSortBy);
        orderItem.setAsc(isAsc);
        return this.toMpPage(orderItem);
    }

    public <T> Page<T> toMpPageDefaultSortByCreateTimeDesc() {
        return toMpPage("create_time", false);
    }

    public <T> Page<T> toMpPageDefaultSortByUpdateTimeDesc() {
        return toMpPage("update_time", false);
    }
}
```



PageDTO

```java
package com.itheima.mp.domain.dto;

import cn.hutool.core.bean.BeanUtil;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import io.swagger.annotations.ApiModel;
import io.swagger.annotations.ApiModelProperty;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.Collections;
import java.util.List;
import java.util.function.Function;
import java.util.stream.Collectors;

@Data
@NoArgsConstructor
@AllArgsConstructor
@ApiModel(description = "分页结果")
public class PageDTO<V> {
    @ApiModelProperty("总条数")
    private Long total;
    @ApiModelProperty("总页数")
    private Long pages;
    @ApiModelProperty("集合")
    private List<V> list;

    /**
     * 返回空分页结果
     * @param p MybatisPlus的分页结果
     * @param <V> 目标VO类型
     * @param <P> 原始PO类型
     * @return VO的分页对象
     */
    public static <V, P> PageDTO<V> empty(Page<P> p){
        return new PageDTO<>(p.getTotal(), p.getPages(), Collections.emptyList());
    }

    /**
     * 将MybatisPlus分页结果转为 VO分页结果
     * @param p MybatisPlus的分页结果
     * @param voClass 目标VO类型的字节码
     * @param <V> 目标VO类型
     * @param <P> 原始PO类型
     * @return VO的分页对象
     */
    public static <V, P> PageDTO<V> of(Page<P> p, Class<V> voClass) {
        // 1.非空校验
        List<P> records = p.getRecords();
        if (records == null || records.size() <= 0) {
            // 无数据，返回空结果
            return empty(p);
        }
        // 2.数据转换
        List<V> vos = BeanUtil.copyToList(records, voClass);
        // 3.封装返回
        return new PageDTO<>(p.getTotal(), p.getPages(), vos);
    }

    /**
     * 将MybatisPlus分页结果转为 VO分页结果，允许用户自定义PO到VO的转换方式
     * @param p MybatisPlus的分页结果
     * @param convertor PO到VO的转换函数
     * @param <V> 目标VO类型
     * @param <P> 原始PO类型
     * @return VO的分页对象
     */
    public static <V, P> PageDTO<V> of(Page<P> p, Function<P, V> convertor) {
        // 1.非空校验
        List<P> records = p.getRecords();
        if (records == null || records.size() <= 0) {
            // 无数据，返回空结果
            return empty(p);
        }
        // 2.数据转换
        List<V> vos = records.stream().map(convertor).collect(Collectors.toList());
        // 3.封装返回
        return new PageDTO<>(p.getTotal(), p.getPages(), vos);
    }
}
```



最终实现的代码

impl

```java
@Override
public PageDTO<UserVO> queryUsersPage(UserQuery query) {
    // 1、构建分页条件
    Page<User> userPage = query.toMpPageDefaultSortByUpdateTimeDesc();
    // 2、分页查询
    Page<User> page = lambdaQuery()
            .like(query.getName() != null, User::getUsername, query.getName())
            .eq(query.getStatus() != null, User::getStatus, query.getStatus())
            .page(userPage);
    // 3、封装VO结果
    return PageDTO.of(page, UserVO.class);
}
```



这种改造方式的前提是：User和UserVO里的属性名需是一致的





# 个人目前所用注解总结

- lombok
  - @Data
    - 提供get和set方法
  - @NoArgsConstructor
    - 提供无参构造
  - @AllArgsConstructor
    - 提供有参构造
  - `@RequiredArgsConstructor`
    - 必备的构造函数。只会对需要在一开始初始化的变量去作构造（比如用final关键字修饰的）
- SpringBoot
  - @RestController
  - `@Component`
    - 声明bean的基础注解
    - 不属于以下三类时，用此注解
      - 比如一些工具类，就不属于三层架构
  - `@Controller`
    - @Component的衍生注解
    - 标注在控制层类上，用来声明controller层的bean
    - 在SpringBoot集成Web开发中，此注解只能用来声明controller层，其他层都不允许
  - `@Service`
    - @Component的衍生注解
    - 标注在业务层类上，用来声明service层的bean
  - `@Respository`
    - @Component的衍生注解
    - 标注在数据访问层类上（由于与mybatis整合，用的少），用来声明dao层的bean
  - @ComponentScan
    - 组件扫描，需要被该注解扫描才能生效。
    - 原因：加上@Component及其衍生注解也还不能保证一定能够把bean对象声明并交给IOC容器管理
    - 通过basePackages属性就可以指定组件扫描的范围
    - 一旦显式声明了@ComponentScan注解，那么@SpringBootApplication里的它默认扫描的这个范围就不生效了，所以还需要手动把原来的扫描包手动加上
      - 例如：`@ComponentScan(basePackages = {"com.example", "com.company"})`
  - @SpringBootApplication
    - 具备组件扫描功能（但仅扫描的是启动类所在包及其子包）
  - @Autowired
    - 从IOC容器中找到该类型的bean，并完成依赖注入
    - 默认按类型注入，如果当多个相同类型的bean对象，需要用以下三个注解
    - @Primary
      - 优先注入bean对象
    - @Qualifier
      - 须搭配@Autowired注解使用
      - 在其value属性中，指定注入的bean名字
    - @Resource(JavaEE规范提供，非Spring框架提供)
      - 在其name属性中，指定注入的bean名字
      - 与@Autowired注解区别
        - @Resource是按照名称注入
  - `@SpringBootTest`
    - SpringBoot单元测试的注解 - 当前测试类中测试方法运行时，会启动SpringBoot项目。
    - 而一旦启动了SpringBoot项目，那么IOC容器就会创建好，此时要测试IOC容器当中的哪个bean直接注入该bean就可以了
  - @RequestParam
    - 接收简单参数（查询参数）
    - 当【前端传递的请求参数名】与【服务端方法形参名】变量名相同，此注解可省略（推荐）
    - `@RequestParam`，使用defaultValue属性可以设置参数的默认值
    - 当是复杂类型如集合时不可省略
  - @RequestBody
    - 接收json格式数据
    - Json数据的键名与方法形参对象的属性名相同，并需要使用@RequestBody注解标识
  - @PathVariable
    - 接收路径参数
  - @Transactional
    - Spring的事务管理注解
    - rollbackFor属性
      - rollbackFor属性的值是一个数组，可以指定多个异常
      - 用它的原因是：默认情况下只有运行时异常才会回滚
    - propagation属性
      - 事务传播行为：指的是当一个事务方法被另一个事务方法调用时，这个事务方法应该如何进行事务控制
      - propagation的取值
        - REQUIRED(常用)
          - 属性的默认值
          - 需要事务，有则加入，无则创建新事务
        - REQUIRES_NEW（常用）
          - 需要新事务，无论有无，总是创建新事务
        - SUPPORTS
          - 支持事务，有则加入，无则在无事务状态中运行
        - NOT_SUPPORTS
          - 不支持事务，在无事务状态下运行，如果当前存在已有事务，则挂起当前事务
        - MANDATORY
          - 必须有事务，否则抛异常
        - NEVER
          - 必须没事务，否则抛异常
  - 事务的四大特性（ACID）
    - 原子性（Atomicity）
      - 事务是不可分割的最小单元，要么全部成功，要么全部失败
      - 在一个事务当中所涉及到的多项操作，要么同时成功，要么同时失败，是最小的操作单元，不可再分
    - 一致性（Consistency）
      - 事务完成时，必须使所有的数据都保持一致状态
      - 比如银行转账，a转给B1000元，那么a的账户上就少1000，b的账户上多1000，在转账的前后a和b的总金额是不会变的
    - 隔离性（Isolation）
      - 数据库系统提供的隔离机制，保证事务在不受外部并发操作影响的独立环境下运行
    - 持久性（Durability）
      - 事务一旦提交或回滚，它对数据库中的数据的改变就是永久的
- MyBatis
  - `@Mapper`
    - 表示是mybatis中的Mapper接口
    - 程序运行时，框架会自动生成接口的实现类对象(代理对象)，并交给Spring的IOC容器管理
  - `@Select`
    - 代表的就是select查询，用于书写select查询语句
    - 同样的，也会有增加、修改、删除的注解，分别是@Insert,@Update,@Delete
  - `#{..}`：占位符
    - 执行时，会讲#{..}替换为?，生成预编译SQL
    - 使用场景
      - 参数值传递
    - 安全、性能高（推荐）
  - `${..}：拼接符`
  - @Results及@Result
    - 当数据库字段名和实体类属性名不一致时：通过@Results及@Result 两个注解进行手动结果映射。（仅了解）
    - 推荐的解决方案：开启MyBatis驼峰命名
  - @Options
    - 通过@Options注解可以获取生成的主键，称为主键返回
    - useGeneratedKeys属性设置为true表明：需要使用数据库生成的主键
    - keyProperty属性则是：指定当前获取的主键要往emp对象中哪个属性封装（id）
    - `@Options(useGeneratedKeys = true, keyProperty = "id")`
  - 动态SQL
    - `<where>`
    - `<if>`
    - `<foreach>`
    - `<set>`
    - MySQL
      - case函数
      - if函数
  - 使用MyBatis自动封装(<span style="color:red;">resultType</span>)的时候：<span style="color:red;">一个对象，只能封装一条数据</span>
  - 此时就得手动封装(<span style="color:red;">resultMap</span>)，一个属性一个属性的进行封装
- yaml/yml作为SpringBoot的配置文件
- Rest软件架构风格
  - 基于Rest风格所开发的功能接口也称之为Restful风格的接口
  - @RequestMapping
    - 一个完整的请求路径应该是：<span style="color:red;">类上的@RequestMapping的value属性 + 方法上的@RequestMapping的value属性</span>。
  - Restful风格中，以请求方式来判断是什么操作
  - GET
    - 查询
  - POST
    - 新增
  - PUT
    - 修改
  - DELETE
    - 删除
- Nginx
  - 反向代理是<span style="color:red;">一种网络架构，通过代理服务器为后端的服务器做代理，客户端的请求直接请求代理服务器，然后转发给后端的服务器</span>。（安全、灵活、负载均衡）
- 异常处理
  - @RestControllerAdvice
  - @ExceptionHandler

- 校验解决方案
  - @WebFilter
  - @ServletComponentScan
  - @Configuration
- AOP
  - @Aspect
  - @Around
    - 环绕通知，此注解标注的通知方法在目标方法前、后都被执行
    - 该注解比较特殊，有如下注意事项
      - @Around环绕通知需要自己调用`ProceedingJoinPoint.proceed()`来让原始方法执行，其他通知不需要考虑目标方法执行
      - @Around环绕通知方法的返回值，必须指定为Object，来接收原始方法的返回值
  - @Before
    - 前置通知，此注解标注的通知方法在目标方法前被执行
  - @After
    - 后置通知，此注解标注的通知方法在目标方法后被执行，无论是否有异常都会执行
  - @AfterReturning
    - 返回后通知，此注解标注的通知方法在目标方法后被执行，有异常则不会执行
  - @AfterThrowing
    - 异常后通知，此注解标注的通知方法发生异常后执行（但只有在出现异常后才会运行这种通知类型）
  - @Pointcut
    - 该注解到作用是将公共的切点表达式抽取出来，需要用到时引用该切点表达式即可

- Bean
  - @Scope
  - @Lazy
  - @Bean

- Spring
  - @Import
  - @EnableXxx
  - @SpringBootConfiguration
  - @EnableAutoConfiguration
  - @ConditionalOnXxx
- Swagger/Knife4j(Swagger 的国产增强版)
  - @Api
  - @ApiOperation
- MybatisPlus
  - @EnumValue







# Web后端阶段总结图

![image-20260626110213259](Images/image-20260626110213259.png)



![image-20260626110417958](Images/image-20260626110417958.png)



