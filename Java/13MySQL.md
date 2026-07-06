# 基本概念

## 1.概要

数据库：DataBase(DB)，是存储和管理数据的仓库

数据库管理系统：DataBase Management System(DBMS)，操纵和管理数据库的大型软件

SQL：Structured Query Language，操作关系型数据库的编程语言，定义了一套操作关系型数据库统一标准

![image-20260516144648030](Images/image-20260516144648030.png)



### 1.1 MySQL的安装与配置

1、使用MySQL-8.0.43版本

2、macOS环境变量配置：`echo 'export PATH="/usr/local/mysql/bin:$PATH"' >> ~/.zshrc`

​	刷新配置：`source ~/.zshrc`

3、初始化mysql：`sudo mysqld --initialize-insecure`

4、注册MySQL服务：`mysqld -install`

5、启动MySQL服务：`net start mysql`

6、修改默认账户(root)密码：`mysqladmin -u root password ?`，问号替换成实际密码

7、登录MySQL服务：`mysql -uroot -p`

8、退出MySQL：`exit`



卸载MySQL

1、`net stop mysql`

2、`mysql -remove mysql`

3、删除相关文件





### 1.2 连接MySQL

`mysql -u用户名 -p密码 [-h数据库服务器IP地址 -P端口号]`

[]是指可选参数，可不写。不写则默认连接本地的mysql数据库，且端口号为3306



### 1.3 MySQL-企业开发使用方式

企业中的数据库一般不存放在公司，公司环境一般不符合存放数据库的条件

所以一般情况下是：公司多位开发人员等同时访问远程数据库



## 2.数据模型

MySQL数据库当中是如何对数据进行存储和管理数据？



- 关系型数据库
  - 建立在关系模型基础上，由多张相互连接的二维表组成的数据库
  - 基于二维表进行数据存储的
- 二维表
  - 类似Excel中的表格
  - 有两个特点
    - 使用表存储数据，格式统一，便于维护
    - 使用SQL语言操作，标准统一，使用方便，可用于复杂查询



![image-20260516162734030](Images/image-20260516162734030.png)

- 通过MySQL客户端连接数据库管理系统DBMS，然后通过DBMS操作数据库。
- 使用MySQL客户端，向数据库管理系统发送一条SQL语句，由数据库管理系统根据SQL语句指令去操作数据库中的表结构及数据。
- 一个数据库服务器中可以创建多个数据库，一个数据库中也可以包含多张表，而一张表中又可以包含多行记录。

****

在Mysql数据库服务器当中存储数据，需要：

1. 先去创建数据库（可以创建多个数据库，之间是相互独立的）
2. 在数据库下再去创建数据表（一个数据库下可以创建多张表）
3. 再将数据存放在数据表中（一张表可以存储多行数据）





# SQL

## 1.概要

SQL：一门操作关系型数据库的编程语言，定义操作所有关系型数据库的统一标准 

SQL分为四类（前三个需重点学习）

- DDL(Data Definition Language)
  - 数据定义语言
  - 用来定义数据库对象（数据库，表，字段）
- DML(Data Manipulation Language)
  - 数据操作语言
  - 用来对数据库表中的数据进行<span style="color:red">增删改</span>
- DQL(Data Query Language)
  - 数据查询语言
  - 用来查询数据库中表的记录
- DCL(Data Control Language)
  - 数据控制语言
  - 用来创建数据库用户、控制数据库的访问权限
  - 扩展：一般企业中是由DBA（数据库管理员）定义

![image-20260518103833279](Images/image-20260518103833279.png)



## 2.DDL

### 2.1 数据库

我们在进行数据库设计，需要使用到刚才所介绍SQL分类中的DDL语句。

DDL英文全称是Data Definition Language(数据定义语言)，用来定义数据库对象(数据库、表)。

DDL中数据库的常见操作：<span style="color:red;">查询、创建、使用、删除</span>。



#### 操作语法

- `show databases;`
  - 查询所有数据库
- `select database();`
  - 查询当前数据库
- `use 数据库名;`
  - 使用/切换数据库
- `create database [if not exists] 数据库名 [default charset utf8mb4];`
  - 创建数据库
- `drop database [if exists] 数据库名;`
  - 删除数据库



在MySQL8.0中，可以把上述语法中的**database**替换成->**schema**（databases -> schemas 也可以）。

​	如：create schema db01;

在MySQL8.0中，默认字符集为utf8mb4.

扩展知识：

1、	utf8mb4字符集是MySQL独有的叫法，因为早年中mysql自己弄了个utf8字符集【但与我们实际上的utf8字符集不是一个东西，是残缺版（只支持最多3个字节，存不了4个字节的emoji、生僻字）】

​	而其他数据库中，则UTF-8字符集就是UTF-8字符集

2、MySQL中排序规则一般使用：utf8mb4_unicode_ci

小结

![image-20260518141945816](Images/image-20260518141945816.png)



### 2.2 表

#### 创建

- 创建表的语法

```sql
create table  表名(
        字段1  字段1类型 [约束]  [comment  字段1注释 ],
        字段2  字段2类型 [约束]  [comment  字段2注释 ],
        ......
        字段n  字段n类型 [约束]  [comment  字段n注释 ] 
) [ comment  表注释 ] ;
```

- 字符串推荐使用单引号：`''`。
- 注意： [ ] 中的内容为可选参数； 最后一个字段后面没有逗号



#### 约束

约束是作用于表中字段上的，可以在创建表/修改表的时候添加约束。

- 约束是作用于表中字段上的规则，用于限制存储在表中的数据
- 目的
  - 保证数据库中数据的正确、有效性和完整性



常见的约束

- 非空约束
  - `not null`
  - 限制该字段值不能为null
- 唯一约束
  - `unique`
  - 保证字段的所有数据都是唯一、不重复的
- 主键约束
  - `primary key`
  - 主键是一行数据的唯一标识，要求非空且唯一
  - 一张表最多只能有一个主键
- 默认约束
  - `default`
  - 保证数据时，如果未指定该字段值，则采用默认值
- 外键约束
  - `foreign key`
  - 让两张表的数据建立连接，保证数据的一致性和完整性



一般来说主键是唯一的，所以每添加一次数据就需要手动+1，所以MySQL提供了一个关键字方便自增

**主键自增：auto_increment**

- 每次插入新的行记录时，数据库自动生成id字段(主键)下的值
- 具有auto_increment的数据列是一个正数序列开始增长(从1开始自增)
- 如果你中间手动指定了一次主键（非连续，比如之前是123，第四次是10），那么你下一个不指定主键让其自增的话，第五次就是11（而不会从4开始）
  - 如果使用主键自增，比如现在是（1,2,3,4,5），当删除了(4,5)之后，再新增一条数据，id是从6开始的。虽然在业务中是删除了，但主键不会复用






#### 数据类型

MySQL中的数据类型有很多，主要分为三类：数值类型、字符串类型、日期时间类型

MySQL中数据类型默认为有符号

signed   有符号：指的是范围：负数～正数

unsigned 无符号：指的是范围：0～正数



##### 数值类型

![image-20260519102845079](Images/image-20260519102845079.png)

数值类型的选取原则：<span style="color:red;">在满足业务需求的前提下，尽可能选择占用磁盘空间小的数据类型</span>。

比如年龄：就不要用int了，可以选择用无符号的 tinyint。



##### 字符串类型

![image-20260519103625271](Images/image-20260519103625271.png)

定长字符串：char(10)，表示<span style="color:red;">固定</span>占用10个字符空间。只要存储的空间不超过10个，都是固定10，超出则报错。

​	优势：性能略高

​	劣势：浪费磁盘空间

变长字符串：varchar(10)，表示<span style="color:red;">最多</span>占用10个字符空间。存一个就占用一个，存3个就占用3个，超过指定的比如10就报错

​	优势：节约磁盘空间

​	劣势：性能略低

char和varchar的选择原则：<span style="color:red;">如果存储的这个字段的值是固定长度，推荐使用char；长度不固定则使用varchar</span>。

****

图片、音频、视频等这些资源文件，这些二进制的资源文件一般不放在数据库，而是采用专门的文件系统来存，方便资源的管理和获取。

所以~blob的字符串类型平时就用得很少

****

～text的字符串类型则是存储长文本的。一段描述信息or小说这些



##### 日期时间类型

![image-20260519105147713](Images/image-20260519105147713.png)

日期时间类型选择原则：<span style="color:red;">存储的是年or年月日or包含时分秒</span>。timestamp一般不用，因为快到时间了



##### 小结

![image-20260519110014682](Images/image-20260519110014682.png)



#### 设计表案例

1、阅读并分析页面原型及需求

2、基于页面原则和需求文档，确定原型字段(类型、长度限制、约束)

3、再增加表设计所需要的业务基础字段(id、create_time、update_time)

​	create_time：记录的是当前这条数据插入的时间。 

​	update_time：记录当前这条数据最后更新的时间。

4、创建表结构



具体需求查看本地文档

```sql
-- 案例：设计员工表
-- 除了需求文档中的定义的字段，一般还需要三个基础字段：id 主键； create_time 创建时间；update_time 修改时间
create table employee(
    id int unsigned primary key auto_increment comment '主键',
    create_time datetime comment '创建时间',
    update_time datetime comment '修改时间',
    username varchar(20) unique not null comment '用户名',
    password varchar(32) default '123456' comment '密码', -- 实际开发中，密码是需要加密的，而最常见的加密算法MD5，加密后的字符串长度就是32位
    name varchar(10) not null comment '姓名',
    gender tinyint unsigned not null comment '性别。1 男 ； 2 女', -- 性别这种前端展示有可能是男女，有可能是男士女士，不固定，可以用数字指代性别
    phone char(11) unique not null comment '手机号',
    position tinyint unsigned comment '职位。 1 班主任；2 讲师；3 学工主管；4 教研主管；5 咨询师',
    salary int unsigned comment '薪资',
    image varchar(255) comment '头像', -- 图片一般不存储在数据库，在数据库存储的一般是存放图片的访问路径
    entry_date date comment '入职日期'
) comment '员工表';
```



#### 查询、修改、删除

查询

```sql
-- 查询当前数据库的所有表
show tables;

-- 查看指定的表结构
desc 表名 ;   -- 可以查看指定表的字段、字段的类型、是否可以为NULL、是否存在默认值等信息

-- 查询指定表的建表语句
show create table 表名 ;
```



修改

```sql
---------------------------------添加字段---------------------------------
-- 添加字段
alter table 表名 add  字段名  类型(长度)  [comment 注释]  [约束];

-- 比如： 为tb_emp表添加字段qq，字段类型为 varchar(11)
alter table tb_emp add  qq  varchar(11) comment 'QQ号码';

---------------------------------修改字段---------------------------------
-- 修改字段类型
alter table 表名 modify  字段名  新数据类型(长度);

-- 比如： 修改qq字段的字段类型，将其长度由11修改为13
alter table tb_emp modify qq varchar(13) comment 'QQ号码';

-- 修改字段名，字段类型
alter table 表名 change  旧字段名  新字段名  类型(长度)  [comment 注释]  [约束];

-- 比如： 修改qq字段名为 qq_num，字段类型varchar(13)
alter table tb_emp change qq qq_num varchar(13) comment 'QQ号码';

---------------------------------删除字段---------------------------------
-- 删除字段
alter table 表名 drop 字段名;

-- 比如： 删除tb_emp表中的qq_num字段
alter table tb_emp drop qq_num;

---------------------------------修改表名---------------------------------

-- 修改表名
rename table 表名 to  新表名;

alter table 表名 rename to 新表名;

-- 比如: 将当前的emp表的表名修改为tb_emp
rename table emp to tb_emp;

alter table emp rename to tb_emp;
```





删除-表结构

删除表时，表中的全部数据也会被删除

```sql
-- 删除表
drop  table [ if exists ]  表名;

-- 比如：如果tb_emp表存在，则删除tb_emp表
drop table if exists tb_emp;  -- 在删除表时，表中的全部数据也会被删除。
```





值得注意：**关于表结构的查看、修改、删除操作，工作中一般都是直接基于图形化界面操作。**





## 3.DML

对数据库中表的<span style="color:red;">数据记录</span>进行<span style="color:red;">增删改</span>操作。

- 添加数据
  - insert
- 修改数据
  - update
- 删除数据
  - delete



### 添加

- 向指定字段添加数据（指定字段）
- 插入数据时，指定的字段顺序需要与值的顺序是一一对应的

```SQL
insert into 表名 (字段名1, 字段名2) values (值1, 值2);
```

- 全部字段添加数据（全部字段）

```SQL
insert into 表名 values (值1, 值2, ...);
```

- 批量添加数据（指定字段）

```SQL
insert into 表名 (字段名1, 字段名2) values (值1, 值2), (值1, 值2);
```

- 批量添加数据（全部字段）

```SQL
insert into 表名 values (值1, 值2, ...), (值1, 值2, ...);
```



**insert操作的注意事项：**

1. 插入数据时，指定的字段顺序需要与值的顺序是一一对应的。
2. 字符串和日期型数据应该包含在引号中（单引号、双引号都可以，但推荐使用单引号）。
3. 插入的数据大小，应该在字段的规定范围内。
4. 插入数据时，一般也会把创建时间以及更新时间都写上，使用`now()`函数获取当前系统时间。



### 修改

```sql
update 表名 set 字段名1 = 值1 , 字段名2 = 值2 , .... [where 条件] ;
```



**update操作的注意事项:**

1. 修改语句的条件可以有，也可以没有，如果没有条件，则会修改整张表的所有数据。
   1. 如果不带条件，就是危险操作，会同时修改表中所有的字段下的数据
2. 在修改数据时，一般需要同时修改公共字段update_time，将其修改为当前操作时间。
   1. 在MySQL中获取当前系统时间的函数：`now()`。



### 删除

```sql
delete from 表名  [where  条件] ;
```



**delete操作的注意事项:**

- DELETE 语句的条件可以有，也可以没有，如果没有条件，则会删除整张表的所有数据。
- DELETE 语句不能删除某一个字段的值(可以使用UPDATE，将该字段值置为NULL即可)。
- 当进行删除全部数据操作时，会提示询问是否确认删除所有数据，直接点击Execute即可。 







## 4.DQL

查询关键字：**SELECT**

查询操作是所有SQL语句当中最为常见，也是最为重要的操作。在一个正常的业务系统中，查询操作的使用频次是要远高于增删改操作的。当我们打开某个网站或APP所看到的展示信息，都是通过从数据库中查询得到的，而在这个查询过程中，还会涉及到条件、排序、分页等操作。

![image-20260519163316554](Images/image-20260519163316554.png)



DQL查询语法的语法结构如下

```sql
SELECT
        字段列表
FROM
        表名列表
WHERE
        条件列表
GROUP  BY
        分组字段列表
HAVING
        分组后条件列表
ORDER BY
        排序字段列表
LIMIT
        分页参数
```



### 基本查询

- 查询多个字段

```SQL
select 字段1, 字段2, 字段3 from  表名;
```

- 查询所有字段（通配符）

```SQL
-- 通配符方式：在开发中不推荐
select * from  表名;

-- 不使用通配符
-- 在开发中推荐此种写法，需要什么字段就写什么字段，性能更好
select 所有字段 from 表名;
```

- 设置别名
- 当别名中间没有空格的时候，可以不带引号
- 如果别名中间有空格，则必须要带引号
- as 关键字可以省略不写

```SQL
select 字段1 [ as 别名1 ] , 字段2 [ as 别名2 ]  from  表名;
```

- 去除重复记录

```SQL
select distinct 字段列表 from  表名;
```



注意：<span style="color:red;">*号表示查询所有字段，在实际开发中进来少用（不直观、影响效率）</span>。

### 条件查询--where

```SQL
select  字段列表  from   表名   where   条件列表 ; -- 条件列表：意味着可以有多个条件
```



学习条件查询就是学习条件的构建方式，而在SQL语句当中构造条件的运算符分为两类：

比较运算符

![image-20260519181115701](Images/image-20260519181115701.png)

逻辑运算符

![image-20260519181127001](Images/image-20260519181127001.png)



小结

![image-20260519184334035](Images/image-20260519184334035.png)



### 分组查询--group by..having

<span style="color:red;">通常分组查询会伴随着聚合操作</span>。

#### 聚合函数

聚合函数：将一列数据作为一个整体，进行纵向计算

![image-20260519192041067](Images/image-20260519192041067.png)

注意：<span style="color:red;">聚合函数会忽略空值，对null值不作为统计</span>.

- count
  - 按照列去统计有多少行数据
  - 一般有三种用法
  - count(字段)
  - count(*) --常用
  - count(常量)
    - 此方式只要不写null，都能统计出来
    - 原理：执行count(常量，比如1)的时候，会去扫描这张表当中一共有多少条数据：如果这一行有数据，那么在这一行就标记一个1。最后记录一下一共有多少个1就可以了。
  - 在实际开发中，推荐使用`count(*)`，因为MySQL底层对此作了优化，性能是最高的。其次是count(常量)，实际上性能和`count(*)`差别不大 。最后才是`count(字段)`。
- max
  - 计算指定列的最大值
- min
  - 计算指定列的最小值
- avg
  - 计算指定列的平均值
- sum
  - 计算指定列的数值和，如果不是数值类型，那么计算结果为0



#### 分组查询

- 分组： 按照某一列或者某几列，把相同的数据进行合并输出。
  - 分组其实就是按列进行分类(指定列下相同的数据归为一类)，然后可以对分类完的数据进行合并计算。
  - 分组查询通常会使用聚合函数进行计算。

```sql
select  字段列表  from  表名  [where 条件]  group by 分组字段名  [having 分组后过滤条件];
```



where与having的区别

- 执行时机不同
  - where是分组之前进行过滤，不满足where条件，不参与分组；而having是分组之后对结果进行过滤
- 判断条件不同
  - where不能对聚合函数进行判断，而having可以



分组查询注意事项：

​	1、分组之后，select后的字段列表不能随意书写，能写的一般是分组字段 + 聚合函数，查询其他字段无任何意义

​	2、执行顺序： where > 聚合函数 > having





### 排序查询--order by

排序在日常开发中是非常常见的一个操作，有升序排序，也有降序排序。

排序方式：

​	ASC：升序（默认值）

​	DESC：降序

```sql
select  字段列表  
from   表名   
[where  条件列表] 
[group by  分组字段 ] 
order  by  字段1  排序方式1 , 字段2  排序方式2 … ;
```

注意：如果是多字段排序，当第一个字段值想同时，才会根据第二个字段进行排序



### 分页查询--limit

分页操作在业务系统开发时，也是非常常见的一个功能，日常我们在网站中看到的各种各样的分页条，后台也都需要借助于数据库的分页操作。

```sql
select  字段列表  
from   表名   
[where  条件列表] 
[group by  分组字段 ] 
[order  by  字段1  排序方式1 , 字段2  排序方式2 … ]
limit 起始索引, 查询记录数;
```



1. 起始索引从0开始。 计算公式 ：起始索引 = （查询页码 - 1）* 每页显示记录数
2. 分页查询是数据库的方言，不同的数据库有不同的实现，MySQL中是LIMIT
3. 如果其实索引为0，起始索引可以省略，直接简写为 limit 条数。比如`limit 0, 10` -> `limit 10`。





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



```yaml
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





# 多表

## 多表关系

项目开发中，在进行数据库表结构设计时，会根据业务需求及业务模块之间的关系，分析并设计表结构，由于业务之间相互关联，所以各个表结构之间也存在着各种联系。

而表与表之间的关系分为三种：

- 一对多（多对一）
- 一对一
- 多对多



### 一对多（多对一）

#### 如何实现

重点关注在<span style="color:red;">数据库表结构层面</span>，如何体现两张表是一对多的关系

****

场景：部门与员工的关系（一个部门下有多个员工）

一个部门下有多个员工，但是一个员工只能归属于一个部门

一的一方也称：父表

多的一方也称：子表

![image-20260526232331438](Images/image-20260526232331438.png)

那么这种一对多的关系如何实现？

只需要在员工表增加一个“关联的部门id”字段即可

即<span style="color:red;">在数据库表中多（子表）的一方添加字段，来关联一（父表）的一方的主键</span>。

![image-20260526231902678](Images/image-20260526231902678.png)

****

但仅仅在子表中的一方添加字段，在<span style="color:red;">数据库层面并未建立关联</span>，只是逻辑上有了关联，目前是无法保证数据的一致性和完整性的。

```sql
CREATE TABLE dept (
  id int unsigned PRIMARY KEY AUTO_INCREMENT COMMENT 'ID, 主键',
  name varchar(10) NOT NULL UNIQUE COMMENT '部门名称',
  create_time datetime DEFAULT NULL COMMENT '创建时间',
  update_time datetime DEFAULT NULL COMMENT '修改时间'
) COMMENT '部门表';

INSERT INTO dept VALUES (1,'学工部','2023-09-25 09:47:40','2023-09-25 09:47:40'),
						  (2,'教研部','2023-09-25 09:47:40','2023-10-09 15:17:04'),
						  (3,'咨询部2','2023-09-25 09:47:40','2023-11-30 21:26:24'),
						  (4,'就业部','2023-09-25 09:47:40','2023-09-25 09:47:40'),
						  (5,'人事部','2023-09-25 09:47:40','2023-09-25 09:47:40'),
						  (15,'行政部','2023-11-30 20:56:37','2023-11-30 20:56:37');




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
(1,'shinaian','123456','施耐庵',1,'13309090001',4,15000,'5.png','2000-01-01',2,'2023-10-20 16:35:33','2023-11-16 16:11:26'),
(2,'songjiang','123456','宋江',1,'13309090002',2,8600,'01.png','2015-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:37'),
(3,'lujunyi','123456','卢俊义',1,'13309090003',2,8900,'01.png','2008-05-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:39'),
(4,'wuyong','123456','吴用',1,'13309090004',2,9200,'01.png','2007-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:41'),
(5,'gongsunsheng','123456','公孙胜',1,'13309090005',2,9500,'01.png','2012-12-05',2,'2023-10-20 16:35:33','2023-10-20 16:35:43'),
(6,'huosanniang','123456','扈三娘',2,'13309090006',3,6500,'01.png','2013-09-05',1,'2023-10-20 16:35:33','2023-10-20 16:35:45'),
(7,'chaijin','123456','柴进',1,'13309090007',1,4700,'01.png','2005-08-01',1,'2023-10-20 16:35:33','2023-10-20 16:35:47'),
(8,'likui','123456','李逵',1,'13309090008',1,4800,'01.png','2014-11-09',1,'2023-10-20 16:35:33','2023-10-20 16:35:49'),
(9,'wusong','123456','武松',1,'13309090009',1,4900,'01.png','2011-03-11',1,'2023-10-20 16:35:33','2023-10-20 16:35:51'),
(10,'linchong','123456','林冲',1,'13309090010',1,5000,'01.png','2013-09-05',1,'2023-10-20 16:35:33','2023-10-20 16:35:53'),
(11,'huyanzhuo','123456','呼延灼',1,'13309090011',2,9700,'01.png','2007-02-01',2,'2023-10-20 16:35:33','2023-10-20 16:35:55'),
(12,'xiaoliguang','123456','小李广',1,'13309090012',2,10000,'01.png','2008-08-18',2,'2023-10-20 16:35:33','2023-10-20 16:35:57'),
(13,'yangzhi','123456','杨志',1,'13309090013',1,5300,'01.png','2012-11-01',1,'2023-10-20 16:35:33','2023-10-20 16:35:59'),
(14,'shijin','123456','史进',1,'13309090014',2,10600,'01.png','2002-08-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:01'),
(15,'sunerniang','123456','孙二娘',2,'13309090015',2,10900,'01.png','2011-05-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:03'),
(16,'luzhishen','123456','鲁智深',1,'13309090016',2,9600,'01.png','2010-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:05'),
(17,'liying','12345678','李应',1,'13309090017',1,5800,'01.png','2015-03-21',1,'2023-10-20 16:35:33','2023-10-20 16:36:07'),
(18,'shiqian','123456','时迁',1,'13309090018',2,10200,'01.png','2015-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:09'),
(19,'gudasao','123456','顾大嫂',2,'13309090019',2,10500,'01.png','2008-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:11'),
(20,'ruanxiaoer','123456','阮小二',1,'13309090020',2,10800,'01.png','2018-01-01',2,'2023-10-20 16:35:33','2023-10-20 16:36:13'),
(21,'ruanxiaowu','123456','阮小五',1,'13309090021',5,5200,'01.png','2015-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:15'),
(22,'ruanxiaoqi','123456','阮小七',1,'13309090022',5,5500,'01.png','2016-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:17'),
(23,'ruanji','123456','阮籍',1,'13309090023',5,5800,'01.png','2012-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:19'),
(24,'tongwei','123456','童威',1,'13309090024',5,5000,'01.png','2006-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:21'),
(25,'tongmeng','123456','童猛',1,'13309090025',5,4800,'01.png','2002-01-01',3,'2023-10-20 16:35:33','2023-10-20 16:36:23'),
(26,'yanshun','123456','燕顺',1,'13309090026',5,5400,'01.png','2011-01-01',3,'2023-10-20 16:35:33','2023-11-08 22:12:46'),
(27,'lijun','123456','李俊',1,'13309090027',2,6600,'8.png','2004-01-01',2,'2023-10-20 16:35:33','2023-11-16 17:56:59'),
(28,'lizhong','123456','李忠',1,'13309090028',5,5000,'6.png','2007-01-01',3,'2023-10-20 16:35:33','2023-11-17 16:34:22'),
(30,'liyun','123456','李云',1,'13309090030',NULL,NULL,'01.png','2020-03-01',NULL,'2023-10-20 16:35:33','2023-10-20 16:36:31'),
(36,'linghuchong','123456','令狐冲',1,'18809091212',2,6800,'1.png','2023-10-19',2,'2023-10-20 20:44:54','2023-11-09 09:41:04');

```





还需要添加外键约束

#### 物理外键约束（foreign key）

外键约束：让两张表的数据建立连接，保证数据的一致性和完整性

外键约束可以在<span style="color:red;">创建表时</span>或者<span style="color:red;">表结构创建完成后</span>，为字段添加外键约束

- 创建表时

  - ```sql
    -- 创建表时指定
    create table 表名(
            字段名    数据类型,
            ...
            [constraint]   [外键名称]  foreign  key (外键字段名)   references   主表 (主表列名)        
    );
    ```

  - 以dept及emp举例：

    - ```sql
      create table emp(
              id int unsigned  primary key auto_increment comment 'ID',
              ...
              constraint  fk_emp_dept_dept_id  foreign  key (dept_id)   references   dept (id)        
      );
      ```

    - 

- 创建表后

  - ```sql
     -- 建完表后，添加外键
    alter table  表名  add constraint  外键名称  foreign key(外键字段名) references 主表(主表列名);
    ```

  - 外键名称规范：<span style="color:red;">`fk_子表名_父表名_外键字段名`</span>。简化版：`fk_子表名_父表名[_业务含义]`

  - 以dept及emp举例：`alter table emp add constraint fk_emp_dept_dept_id foreign key (dept_id) references dept (id);`

****

删除外键约束

```sql
alter table 表名 drop foreign key 外键名称;
```

举例：`alter table emp drop foreign key fk_emp_dept_dept_id;`

****

物理外键：

​	使用foreign key定义外键关联另一张表

但是目前项目开发中，有很多已经明确禁止使用物理外键

原因（缺点）：

1. 影响增、删、改的效率（需要检查外键关系）
2. 仅用于单节点数据库，不适用于分布式、集群场景
3. 容易引发数据库的死锁问题，消耗性能

![image-20260527101641451](Images/image-20260527101641451.png)

#### 逻辑外键约束

概念：在业务层逻辑中，解决外键关联

通过逻辑外键，就可以很方便的解决上述问题



### 一对一

案例：用户与身份证信息的关系

关系：一对一关系，<span style="color:red;">多用于单表拆分</span>，将一张表的基础字段放在一张表中，其他字段放在另一张表中，以提升操作效率

实现：<span style="color:red;">在任意一方加入外键，关联另外一方的主键，并且设置外键为唯一(UNIQUE)</span>。

![image-20260527110549752](Images/image-20260527110549752.png)

```sql
create table tb_user(
    id int unsigned  primary key auto_increment comment 'ID',
    name varchar(10) not null comment '姓名',
    gender tinyint unsigned not null comment '性别, 1 男  2 女',
    phone char(11) comment '手机号',
    degree varchar(10) comment '学历'
) comment '用户信息表';

insert into tb_user values (1,'白眉鹰王',1,'18812340001','初中'),
                        (2,'青翼蝠王',1,'18812340002','大专'),
                        (3,'金毛狮王',1,'18812340003','初中'),
                        (4,'紫衫龙王',2,'18812340004','硕士');


create table tb_user_card(
    id int unsigned  primary key auto_increment comment 'ID',
    nationality varchar(10) not null comment '民族',
    birthday date not null comment '生日',
    idcard char(18) not null comment '身份证号',
    issued varchar(20) not null comment '签发机关',
    expire_begin date not null comment '有效期限-开始',
    expire_end date comment '有效期限-结束',
    user_id int unsigned not null unique comment '用户ID',
    constraint fk_user_id foreign key (user_id) references tb_user(id)
) comment '用户信息表';

alter table tb_user_card add constraint fk_tb_user_card_user_id_id foreign key (user_id) references tb_user (id);

insert into tb_user_card values (1,'汉','1960-11-06','100000100000100001','朝阳区公安局','2000-06-10',null,1),
        (2,'汉','1971-11-06','100000100000100002','静安区公安局','2005-06-10','2025-06-10',2),
        (3,'汉','1963-11-06','100000100000100003','昌平区公安局','2006-06-10',null,3),
        (4,'回','1980-11-06','100000100000100004','海淀区公安局','2008-06-10','2028-06-10',4);
```



****

数据库中如何体现一对一的表关系？

​	一对一，其实是一种特殊的一对多。在任意一方添加外键（若要保证绝对的一对一关系，还需要加unique约束），关联另一方的主键

​	**在任意一方加入外键，关联另外一方的主键，并且设置外键为唯一的(UNIQUE)**。



### 多对多

案例：学生与课程的关系

关系：一个学生可以选修多门课程，一门课程也可以供多个学生选择

实现：<span style="color:red;">建立第三张中间表，中间表至少包含两个外键，分别关联两方主键</span>。

![image-20260527111125740](Images/image-20260527111125740.png)

```sql
create table tb_student(
    id int auto_increment primary key comment '主键ID',
    name varchar(10) comment '姓名',
    no varchar(10) comment '学号'
) comment '学生表';
insert into tb_student(name, no) values ('黛绮丝', '2000100101'),('谢逊', '2000100102'),('殷天正', '2000100103'),('韦一笑', '2000100104');


create table tb_course(
   id int auto_increment primary key comment '主键ID',
   name varchar(10) comment '课程名称'
) comment '课程表';
insert into tb_course (name) values ('Java'), ('PHP'), ('MySQL') , ('Hadoop');


create table tb_student_course(
   id int auto_increment comment '主键' primary key,
   student_id int not null comment '学生ID',
   course_id  int not null comment '课程ID',
   constraint fk_courseid foreign key (course_id) references tb_course (id),
   constraint fk_studentid foreign key (student_id) references tb_student (id)
)comment '学生课程中间表';

insert into tb_student_course(student_id, course_id) values (1,1),(1,2),(1,3),(2,2),(2,3),(3,4);
```

****

数据库中如何体现多对多的表关系？

​	需要建立一张中间表，中间表中有两个外键字段，分别关联两方的主键



### 案例

需求：根据页面原型及需求稳定分析并设计表结构

步骤：

1、阅读页面原型及需求文档，分析各个模块涉及到的表结构，及表结构之间的关系

2、根据页面原型及需求文档，分析各个表结构中具体的字段及约束



部门表

由图可知：id、name、update_time，外加create_time（补全基础字段）

![image-20260527134912642](Images/image-20260527134912642.png)

员工表

由图可知：username、name、gender、phone、

还有工作经历：一个员工可以有多个经历，一对多的关系。

![image-20260527135021152](Images/image-20260527135021152.png)



```sql
-- 部门表 dept 1 ～ 员工表 emp n
create table dept(
    id int unsigned primary key auto_increment comment '主键，id',
    name varchar(10) unique not null comment '部门名称',
    create_time datetime comment '创建时间',
    update_time datetime comment '最后更新时间'
) comment '部门信息表';

create table emp(
    id int unsigned primary key auto_increment comment '主键，id',
    username varchar(20) not null unique comment '用户名',
    password varchar(32) default '123456' comment '密码',
    name varchar(10) not null comment '姓名',
    gender tinyint unsigned not null comment '性别。1:男，2:女',
    phone char(11) not null unique comment '手机号',
    job tinyint unsigned comment '1:班主任，2:讲师，3:学工主管，4:教研主管，5:咨询师',
    salary int unsigned comment '薪资',
    image varchar(255) comment '头像',
    entry_date date comment '入职日期',
    dept_id int unsigned comment '部门id',
    create_time datetime  comment '创建时间',
    update_time datetime comment '最后修改时间' 
) comment '员工表';

-- 员工表 emp 1 ～ 工作经历表 n
create table emp_exp(
    id int unsigned primary key auto_increment comment '主键,id',
    begin date comment '开始时间',
    end date comment '结束时间',
    company varchar(50) comment '公司',
    job varchar(50) comment '职位',
    emp_id int unsigned comment '关联的员工id'
#     create_time datetime comment '创建时间', 但实际业务中，工作经历是与员工基本信息一起提交的，所以不需要这两个时间基础字段了
#     update_time datetime comment '最后更新时间'
) comment '员工工作经历表';
```





## 多表查询

多表查询：指从多张表中查询数据

单表查询的SQL语句：`select 字段列表 from 表名;`

那么要执行多表查询，只需要使用逗号分隔多张表即可，如： `select 字段列表 from 表1, 表2;`

****

### 笛卡尔积

当通过sql：`select * from emp, dept;`查询得到的数据

![image-20260527183207667](Images/image-20260527183207667.png)

此时，我们看到查询结果中包含了大量的结果集，总共`180`条记录，而这其实就是员工表所有的记录(30行)与部门表所有记录(6行)的所有组合情况，这种现象称之为<span style="color:red;">笛卡尔积</span>。



笛卡尔积：笛卡尔乘积是指在数学中，两个集合(A集合和B集合)的所有组合情况。

![image-20260527191529366](Images/image-20260527191529366.png)

<span style="color:red;">在多表查询时，需要消除无效的笛卡尔积，只保留表关联部分的数据</span>。

![image-20260527191554057](Images/image-20260527191554057.png)

****

在SQL语句中，如何去除无效的笛卡尔积呢？

只需要给多表查询加上连接查询的条件即可：`select * from emp, dept where emp.dept_id = dept.id;`

这样，我们就查询出来了所有的员工，及其这个员工所属的部门信息。 而由于id为29、30的员工，没有dept_id字段值，所以在多表查询时，根据连接查询的条件并没有查询到。

![image-20260527191726231](Images/image-20260527191726231.png)





### 分类

- 连接查询
  - 连接查询分为内连接和外连接
  - 内连接
    - 相当于查询<span style="color:red;">A、B交集</span>部分数据
    - 内连接从语法上可以分为
      - 隐式内连接
      - 显式内连接
  - 外连接：
    - 左外连接
      - 查询<span style="color:red;">左表</span>所有数据（包括两张表交集部分数据）
    - 右外连接
      - 查询<span style="color:red;">右表</span>所有数据（包括两张表交集部分数据）
- 子查询
  - 也叫嵌套查询
  - 指的是一条SQL语句当中嵌套了另外一个Select查询语句



![image-20260527215811481](Images/image-20260527215811481.png)

### 内连接

查询的就是A、B交集的部分

#### 隐式内连接

```sql
select  字段列表   from   表1 , 表2   where  连接条件 ... ;
```



#### 显式内连接(推荐)

```sql
select  字段列表   from   表1  [ inner ]  join 表2  on  连接条件 ... ;
```



#### 给表起别名(as)

多表查询的时候，可以给表起别名，来简化书写

```sql
select  字段列表 from 表1 [as] 别名1 , 表2 [as]  别名2  where  条件 ... ;

select  字段列表 from 表1 别名1 , 表2  别名2  where  条件 ... ;  -- as 可以省略
```

**注意事项:** 一旦为表起了别名，就不能再使用表名来指定对应的字段了，此时只能够使用别名来指定字段



案例

```sql
-- ============================= 内连接 ==========================
-- A. 查询所有员工的ID, 姓名 , 及所属的部门名称 (隐式、显式内连接实现)
-- 隐式内连接  DataGrip有Bug，不起别名无法识别
select emp.id, emp.name, dept.name from emp emp, dept dept where emp.dept_id = dept.id;
-- 显式内连接
select e.id, e.name, d.name from emp e inner join dept d on e.dept_id = d.id;
-- inner可以省略
select e.id, e.name, d.name from emp e join dept d on e.dept_id = d.id;

-- B. 查询 性别为男, 且工资 高于8000 的员工的ID, 姓名, 及所属的部门名称 (隐式、显式内连接实现)
-- 隐式内连接
select emp.id, emp.name, dept.name, emp.salary from emp emp, dept dept where emp.gender = 1 and emp.salary > 8000 and emp.dept_id = dept.id;
-- 显式内连接
select emp.id, emp.name, dept.name, emp.salary
from emp emp inner join dept dept
on emp.job = dept.id where emp.gender = 1 and emp.salary > 8000;
```





### 外连接

- 左外连接

  - ```sql
    select  字段列表   from   表1  left  [ outer ]  join 表2  on  连接条件 ... ;
    ```

  - 左外连接相当于查询表1(左表)的所有数据，当然也包含表1和表2交集部分的数据。

  - 如图：查询出来的也就是A表(表1)全部数据以及A、B交集数据

- 右外连接

  - ```sql
    select  字段列表   from   表1  right  [ outer ]  join 表2  on  连接条件 ... ;
    ```

  - 右外连接相当于查询表2(右表)的所有数据，当然也包含表1和表2交集部分的数据。

  - 如图：查询出来的也就是B表(表2)全部数据以及A、B交集数据

左外连接和右外连接是可以相互替换的，只需要调整连接查询时SQL语句中表的先后顺序就可以了。而我们在日常开发使用时，更偏向于左外连接。



案例

```sql
-- =============================== 外连接 ============================
-- A. 查询员工表 所有 员工的姓名, 和对应的部门名称 (左外连接)
select e.name, d.name from emp e left join dept d on e.dept_id = d.id;

-- B. 查询部门表 所有 部门的名称, 和对应的员工名称 (右外连接)
select e.name, d.name from emp e right join dept d on d.id = e.dept_id;

-- C. 查询工资 高于8000 的 所有员工的姓名, 和对应的部门名称 (左外连接)
select e.name, d.name, e.salary from emp e left join dept d on e.dept_id = d.id where e.salary > 8000;
```





### 子查询

介绍：SQL语句中嵌套select语句，称为嵌套查询，又称子查询

形式：

```sql
select 字段列表 from t1 where column1 = (select column1 from t2 ...);
```

说明：子查询外部的语句可以是insert/update/delete/select的任何一个，最常见的是select

根据子查询结果分类

1. 标量子查询：子查询返回的结果为单个值
   1. 常用的操作符
   2.  = <> > >= < <= 
2. 列子查询：子查询返回的结果为一列
   1. 常用的操作符
   2. in：在指定的集合范围之内，多选一
   3. not in：不在指定的集合范围之内
3. 行子查询：子查询返回的结果为一行
   1. 常用的操作符
   2. = 、<> 、IN 、NOT IN
4. 表子查询：子查询返回的结果为多行多列，常作为临时表

子查询的要点：<span style="color:red;">先对需求做拆分，明确具体的步骤，然后再逐步编写SQL语句</span>。



案例

```sql
-- ========================= 子查询 ================================
-- 标量子查询
-- A. 查询 最早入职 的员工信息
select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time from emp e where entry_date = (select emp.entry_date from emp order by entry_date limit 1);

select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time from emp e where entry_date = (select min(emp.entry_date) from emp);

-- B. 查询在 "阮小五" 入职之后入职的员工信息
select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time from emp e where entry_date > (select entry_date from emp where name='阮小五');

-- 列子查询
-- A. 查询 "教研部" 和 "咨询部" 的所有员工信息 2 3
select id, name from dept where name in ('教研部', '咨询部');

select e.id, e.username, e.password, e.name, e.gender, e.phone, e.job, e.salary, e.image, e.entry_date, e.dept_id, e.create_time, e.update_time from emp e where e.dept_id in (select id from dept where name in ('教研部', '咨询部'));

-- 行子查询
-- A. 查询与 "李忠" 的薪资 及 职位都相同的员工信息 ;
select e.name, e.salary, e.job from emp e where e.name='李忠';

select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time from emp e where e.salary = (select salary from emp  where name='李忠') and e.job = (select job from emp  where name='李忠');

-- 优化：子查询嵌套的语句越多，性能越低，需要优化
-- 另外一种写法
select * from emp where (salary, job) = (select e.salary, e.job from emp e where e.name='李忠');

-- 表子查询
-- A. 获取每个部门中薪资最高的员工信息  部门 1 2 3 4 5
select e.dept_id, max(e.salary) from emp e group by e.dept_id;

select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time
from emp e, (select e.dept_id, max(e.salary) max_sal from emp e group by e.dept_id) tmp
where e.salary = tmp.max_sal and e.dept_id = tmp.dept_id;
```





### 多表案例

- 1. 查询 "教研部" 性别为 男，且在 "2011-05-01" 之后入职的员工信息 。

```SQL
-- 1. 查询 "教研部" 性别为 男，且在 "2011-05-01" 之后入职的员工信息 。
select id from dept where name = '教研部';

select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time from emp e where e.gender = 1 and e.dept_id = (select dept.id from dept where name = '教研部') and e.entry_date > '2011-05-01';

select e.* from emp e inner join dept d on e.dept_id = d.id where d.name = '教研部' and e.gender = 1 and e.entry_date > '2011-05-01'; -- 第二种
```

- 2. 查询工资 低于公司平均工资的 且 性别为男 的员工信息 。

```SQL
-- 2. 查询工资 低于公司平均工资的 且 性别为男 的员工信息 。
select avg(e.salary) from emp e;

select id, username, password, name, gender, phone, job, salary, image, entry_date, e.dept_id, create_time, update_time from emp e where e.salary < (select avg(e.salary) from emp e) and e.gender = 1;
```

- 3. 查询部门人数超过 10 人的部门名称 。

```SQL
-- 3. 查询部门人数超过 10 人的部门名称 。
select d.name, count(*) from emp e inner join dept d on e.dept_id = d.id group by d.name having count(*) > 10;
```

- 4. 查询在 "2010-05-01" 后入职，且薪资高于 10000 的 "教研部" 员工信息，并根据薪资倒序排序。

```SQL
-- 4. 查询在 "2010-05-01" 后入职，且薪资高于 10000 的 "教研部" 员工信息，并根据薪资倒序排序。
select * from emp e where e.entry_date > '2010-05-01' and e.salary > 10000;

select d.id from dept d where d.name = '教研部';

select * from emp e where e.entry_date > '2010-05-01' and e.salary > 10000 and e.dept_id = (select d.id from dept d where d.name = '教研部') order by e.salary desc;

select * from emp e inner join dept d on e.dept_id = d.id where e.entry_date > '2010-05-01' and e.salary > 10000 and d.name = '教研部' order by e.salary desc; -- 第二种
```

- 5. 查询工资 低于本部门平均工资的员工信息 。【难】

```sql
-- 5. 查询工资 低于本部门平均工资的员工信息 。
select avg(e.salary) from emp e group by e.dept_id;

select * from emp e, (select e.dept_id, avg(e.salary) avg_sal from emp e group by e.dept_id) tmp where e.dept_id = tmp.dept_id and  e.salary < tmp.avg_sal;
```







# B树+树
