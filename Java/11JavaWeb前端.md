# Web

## 1.介绍

**Web**：全球广域网，也称为万维网(www / World Wide Web)，说白了，Web指的就是能够通过浏览器访问的网站。

常见的Web网站比如：淘宝、京东、小米商城等

如果想要开发这样一个Web网址，那么就需要先知道Web网站的基本结构

## 2.Web网站结构

 一个Web网站的核心，是由三个部分组成的，分别是：前端程序、后端程序、数据库。 具体的职责为：

- 前端程序：负责将数据以好看的样式呈现出来。
- 后端程序：负责具体的业务逻辑的处理。
- 数据库：负责数据的存储和管理。



具体的请求访问流程为：

![image-20260724122114261](./Images/image-20260724122114261.png)

- 当我们在浏览器地址栏，输入url地址之后，一敲回车，此时首先访问到的是服务器中部署的前端程序，而前端程序仅仅负责将数据以好看的样式呈现出来，这个数据并不是在前端页面中写死的。
- 所以，此时需要在前端程序中，发送请求来请求服务端程序，服务端程序在查询数据库，然后将数据库查询的数据返回给前端。
- 最终，前端程序再将数据渲染展示在页面中。 而前端程序，浏览器是可以直接解析的，那浏览器解析了前端程序之后，最终就会呈现出一个精美的网页。

## 3.Web前端

先思考三个问题，对于一个Web页面：

1). 网页由哪些部分组成 ?

- 文字、图片、音频、视频、超链接、表格等等。

2). 我们看到的网页，背后的本质是什么 ?

- 前端程序员写的前端代码 (备注：在前后端分离的开发模式中)

3). 前端的代码是如何转换成用户眼中的网页的 ?

- 通过浏览器转化（解析和渲染）成用户看到的网页
- 浏览器中对代码进行解析和渲染的部分，称为 **浏览器内核**
- 其中不同的浏览器，内核不同
  - 对于相同的前端代码解析的效果可能会存在差异



## 4.Web标准

那么不同的浏览器，内核不同，对于相同的前端代码解析的效果也会存在差异。这个就会有问题，

按理说应当是同一段前端代码，最终展示出来的效果都是相同的。

那么就需要一个Web标准来让各大浏览器统一实现

**Web标准**也称为**网页标准**，由一系列的标准组成，大部分由W3C（ World Wide Web Consortium，万维网联盟）负责制定。由三个组成部分：

- <span style="color:red;">HTML</span>：负责网页的<span style="color:red;">结构</span>（页面元素和内容）。
- <span style="color:red;">CSS</span>：负责网页的<span style="color:red;">表现</span>（页面元素的外观、位置等页面样式，如：颜色、大小等）。
- <span style="color:red;">JavaScript</span>：负责网页的<span style="color:red;">行为</span>（交互效果）。



![image-20260724134910964](./Images/image-20260724134910964.png)

其中，

​	Vue是基于JavaScript封装而来的高级框架

​	ElementPlus基于Vue的桌面端组件库

​	Ajax、Axios是前后端异步交互的技术

官方文档：`https://developer.mozilla.org/zh-CN/`

后续开发网页的时候可以参考官方的话

```
Before you start writing the code for your website, you should plan it first. What information are you showcasing? What fonts and colors are you using? Here we'll outline a simple method that you can follow to plan out your site's content and design.

在你开始为你的网站写代码之前，你应该先计划一下。需要展示什么信息？使用什么字体和颜色？我们概述了一个简单的方法，你可以按照这个方法来规划网站的内容和设计。
```





# HTML&CSS

## 1.概要

什么是HTML？

**HTML**: **H**yper**T**ext **M**arkup **L**anguage，超文本标记语言。

- 超文本：超越了文本的限制，比普通文本更强大。除了文字信息，还可以定义图片、音频、视频等内容。
- 标记语言：由标签 "<标签名>" 构成的语言
  - HTML标签都是预定义好的 。例如：使用 `<h1>` 标签展示标题，使用`<a>`展示超链接，使用`<img>`展示图片，`<video>`展示视频。
  - HTML代码直接在浏览器中运行，HTML标签由浏览器解析 。

![image-20260724141806993](./Images/image-20260724141806993.png)

****

什么是CSS？

- **CSS:** Cascading Style Sheet，层叠样式表，用于控制页面的样式（表现）。

![image-20260724141936940](./Images/image-20260724141936940.png)

学习的时候可以查看官方文档：`https://developer.mozilla.org/zh-CN/docs/Web/HTML`

里面有关于HTML的所有标签说明

## 2.HTML快速入门

![image-20260724144654525](./Images/image-20260724144654525.png)

1、新建文本文件，后缀名改为.html

![image-20260724152753389](./Images/image-20260724152753389.png)

2、编写HTML的基本骨架，定义标题

html中的基本骨架会有三个标签`<html>,<head>,<body>`

```html
<html>
    <head>
        <title> </title>
    </head>
    <body>
       
    </body>
</html>
```

其中`<html>`是根标签，`<head>`和`<body>`是子标签。

- `<head>` : 定义网页的头部，用来存放给浏览器看的信息，如：CSS样式、网页的标题。 
- `<body>` : 定义网页的主体部分，存放给用户看的信息，也是网页的主体内容，如：文字、图片、视频、音频、表格等。

3、在`<body>`中填写内容

```html
<html>
	<head>
		<title>HTML快速入门</title>
	</head>
	<body>
		<h1>Hello HTML</h1>
		<img src="../images/1.png">
	</body>
</html>
```

这里的 `<h1>` 标签是一个一级标题的标签。 `<img>` 标签是一个图片标签，用来展示图片，而其中的 src 属性是用来指定要展示的图片

效果如下图所示：

![image-20260724153101811](./Images/image-20260724153101811.png)



### 小结

**1). HTML页面的基础结构标签**

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

- `<title>`中定义标题显示在浏览器的标题位置，`<body>`中定义的内容会呈现在浏览器的内容区域
- `<meta>`：它的含义就在于：它是网页的“身份证”和“说明书”。
  - 自闭合标签，元数据（Metadata），通俗点说就是”描述数据的数据“（比如Java注解中的元注解）
  - `<meta charset="UTF-8">`：这里设定了网页的字符编码格式为utf-8
  - `<meta name="viewport" content="width=device-width, initial-scale=1.0">`：适配移动端
    - `viewport`：浏览器用来现实网页的窗口大小
    - `width=device-width`
      - **含义**：网页宽度 = 设备屏幕的实际宽度。
      - **作用**：告诉浏览器“不要伪装成电脑宽屏了，我的手机屏幕有多宽，你就按多宽来渲染网页”。这样网页就会根据手机尺寸自动排版。
    - `initial-scale=1.0`
      - **含义**：初始缩放比例为 1.0（即 100%，不放大也不缩小）。
      - **作用**：保证网页以原始比例显示在屏幕上。

  - 除了以上的作用，还有其他作用，如：**搜索引擎优化（SEO）**、**社交分享卡片（Open Graph 协议）**、**控制浏览器行为（模拟 HTTP 响应头）**、**移动端与 Web App 特殊配置**




**2). HTML中的标签特点**

- HTML标签不区分大小写，<span style="color:red;">建议小写</span>
- HTML标签的属性值，采用单引号、双引号都可以，一般写<span style="color:red;">双引号</span>
- HTML语法相对比较松散 (建议大家编写HTML标签的时候<span style="color:red;">规范书写</span>)



## 3.常见标签和样式

Web网页是浏览器解析并渲染前端代码而呈现出来的。

​	在浏览器中渲染的时候，是<span style="color:red;">从上往下逐行解析</span>展示的。

那么编写html网页的时候，也要根据页面的布局，从上往下编写

接下来仿照央视新闻，学习常见的标签和样式

原始页面网址：`https://news.cctv.com/2024/05/15/ARTIflTnFvNMx9nUVc4PA7T2240515.shtml`

### 标题排版-HTML

在html中代码换行，显示不受影响

- `<h1-h6>`
  - 标题标签，共有六级
- `<a>`
  - 超链接标签
  - 常用属性值两个
  - `<href>`
    - 链接地址，即url地址
  - `<target>`
    - 常见有两个选项
    - `_blank`：新窗口打开
    - `_self`：本窗口打开



代码实现

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</title>
</head>
<body>
  <h1>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>
  <!-- 
    a ： 超链接标签
    其属性值：
      href：链接地址 - url地址
      target：打开方式
        常见有两个选项
        _blank：新窗口打开
        _self：本窗口打开
   -->
  <a href="https://www.cctv.com">央视网</a> 2024年05月15日 20:07
</body>
</html>
```



### 标题样式-CSS

之前排版写的时候可以发现，原始网页的时间是灰色的，但是我们的是黑色的

那么此时就需要用CSS样式来控制了

要想使用CSS样式，那么就需要将其引入

#### CSS的三种引入方式

引入的方式有三种：

| 名称     | 语法描述                                       | 示例                                          |
| -------- | ---------------------------------------------- | --------------------------------------------- |
| 行内样式 | 在标签内使用style属性，属性值是css属性键值对。 | `<h1 style="xxx:xxx;">中国新闻网</h1>`        |
| 内部样式 | 定义<style>标签，在标签内部定义css样式。       | `<style> h1 {...} </style>`                   |
| 外部样式 | 定义<link>标签，通过href属性引入外部css文件    | `<link rel="stylesheet" href="css/news.css">` |

对于上述3种引入方式，企业开发的使用情况如下：

- **行内样式：**会出现大量的代码冗余，不方便后期的维护，所以不常用（<span style="color:red;">常配合JS使用</span>）。

![image-20260724185535351](./Images/image-20260724185535351.png)

- **内部样式：**通过定义css选择器，让样式作用于当前页面的指定的标签上。（可以写在页面任何位置，但通常<span style="color:red;">约定写在head标签中</span>）

![image-20260724185547674](./Images/image-20260724185547674.png)

- **外部样式：**html和css实现了完全的分离，<span style="color:red;">企业开发常用方式</span>。

![image-20260724185558178](./Images/image-20260724185558178.png)



#### 颜色表示形式

在引入CSS之后，发现颜色可以变成灰色了。但是与原始网址中的灰色还是有差距

原始网址的是淡灰色，而我们的是灰色。这是因为颜色表示的形式不同

在前端程序开发中，颜色的表示方式常见的有如下四种：

| 表示方式                                           | 属性值           | 说明                                                         | 取值                                        |
| -------------------------------------------------- | ---------------- | ------------------------------------------------------------ | ------------------------------------------- |
| **关键字**                                         | 颜色英文单词     | red、green、blue                                             | red、green、blue...                         |
| **rgb表示法**                                      | rgb(r, g, b)     | 红绿蓝三原色，每项取值范围：0-255                            | rgb(0,0,0)、rgb(255,255,255)、rgb(255,0,0)  |
| <span style="color:red;">**rgba表示法**</span>     | rgba(r, g, b, a) | 红绿蓝三原色，a表示透明度，取值：0-1                         | rgb(0,0,0,0.3)、rgb(255,255,255,0.5)        |
| <span style="color:red;">**十六进制表示法**</span> | #rrggbb          | #开头，将数字转换成十六进制表示<br />16*16=256，也就是对rgb表示法进行了一个简化 | #000000、#ff0000、#cccccc，简写：#000、#ccc |

如果想要获取某个像素点的颜色，可以使用三分的截图工具，我使用的是Longshot，选对位置之后按C键就能复制颜色值了



实现代码

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</title>

  <!-- CSS引入方式二：内部样式 -->
  <style>
    span{
      /* 颜色表示方式：关键字 */
      /* color: gray; */
      /* rgb表示法 */
      /* color: rgb(240, 140, 120); */
      /* rgba表示法 */
      /* color: rgb(240, 140, 120, 0.7); */
      /* 十六进制表示法 */
      color: #B2B2B2;
    }
  </style>
  <!-- <link rel="stylesheet" href="css/news.css"> -->
</head>
<body>
  <h1>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>
  <!-- 
    a ： 超链接标签
    其属性值：
      href：链接地址 - url地址
      target：打开方式
        常见有两个选项
        _blank：新窗口打开
        _self：本窗口打开
   -->
  <a href="https://www.cctv.com">央视网</a> 
  <!-- CSS引入方式一：行内样式 -->
  <!-- <span style="color: gray;"> 2024年05月15日 20:07 </span> -->
  <!-- CSS引入方式二：内部样式 -->
  <span> 2024年05月15日 20:07 </span>
  <!-- <span> 0000000000 </span> -->
</body>
</html>
```



小结

![image-20260724194737496](./Images/image-20260724194737496.png)



#### CSS选择器

顾名思义：选择器是选取需设置样式的元素（标签），但是我们根据业务场景不同，选择的标签的需求也是多种多样的，所以选择器有很多种。

**选择器通用语法如下**：

```CSS
选择器名   {
    css样式名：css样式值;
    css样式名：css样式值;
}
```

而我们是做后台开发的，所以对于css选择器，我们只学习常见的这几种：

| 选择器                                     | 写法                        | 示例                     | 示例说明                              |
| ------------------------------------------ | --------------------------- | ------------------------ | ------------------------------------- |
| <span style="color:red;">元素选择器</span> | 元素名称 {...}              | h1 {...}                 | 选择页面上所有的<h1>标签              |
| <span style="color:red;">类选择器</span>   | .class属性值 {...}          | .cls {...}               | 选择页面上所有class属性为cls的标签    |
| <span style="color:red;">id选择器</span>   | #id属性值 {...}             | #hid {...}               | 选择页面上id属性为hid的标签           |
| 分组选择器                                 | 选择器1,选择器2{...}        | h1,h2 {...}              | 选择页面上所有的<h1>和<h2>标签        |
| 属性选择器                                 | 元素名称[属性] {...}        | input[type] {...}        | 选择页面上有type属性的<input>标签     |
|                                            | 元素名称[属性名="值"] {...} | input[type="text"] {...} | 选择页面上type属性为text的<input>标签 |
| 后代选择器                                 | 元素1元素2{...}             | form input {...}         | 选择<form>标签内的所有<input>标签     |

当三种选择器都选中的时候，他们的<span style="color:red;">优先级：ID选择器>类>元素</span>（重点关注前三种）

那接下来，需要将页面上所有的超链接中，及其默认的下划线效果去除掉。具体的代码实现如下

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章。</title>
  <style>
    /* 元素选择器 */
    span {
      color: #B2B2B2;
    }

    /* 类选择器 */
    .cls {
      color: #0011ff;
    }

    /* ID选择器 */
    #time {
      color: #f178a6;
    }

    a {
      /* 去除超链接下方的下划线 */
      text-decoration: none;
    }
  </style>
</head>

<body>
  <h1>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>
  <a href="https://www.cctv.com">央视网</a>
  <span class="cls" id="time"> 2024年05月15日 20:07 </span>
  <span class="cls"> 你好，Zy </span>
</body>

</html>
```



小结

![image-20260724200941856](./Images/image-20260724200941856.png)



### 正文排版

在原始的央视新闻页面中，我们可以看到有视频，有文字，有图片，内容还是非常丰富的。

- 资源路径写法
  - 绝对路径
    - 绝对磁盘路径：如`/home/xxx/a.png`，但是这种方式不推荐
    - 绝对网络路径：如阿里云OSS上的图片路径`https://java-study-from-sh-a.oss-cn-shanghai.aliyuncs.com/2026/06/xxxxxx.JPG`
  - 相对路径（相对于img标签所在的这个文件来说）
    - 当前目录：`./`：./可以省略
    - 上一级目录：`../`

- `<video>`：引入视频的标签
  - src：视频地址
  - controls：显示播放控件
  - autoplay：自动播放
  - width：视频宽度
  - height：视频高度
    - 宽度和高度推荐只设置一个，另一个会等比例缩放
    - 高度和宽度的单位
      - px：像素
      - %：百分比（相对于父元素的百分比）
        - 父元素就是video的标签的上一级元素
        - 如代码中的video父元素就是body（而body指的是网页的主体区，如果我们没有单独设置，那就是整个网页的宽度）
- `<audio>`：引入音频的标签
  - 属性值和video一样
- `<br>`：换一行。写两个就换两行，以此类推
- `<p>`：段落标签。两个段落标签之间会自动换行
- `<img>`：引入动态图片或者图片
  - src：图片的访问地址
  - width：图片宽度
  - height：图片高度
    - 这两者也是二选一设置一个即可，另一个会等比例缩放



实现代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章。</title>
  <style>
    /* 元素选择器 */
    /* span {
      color: #f178a6;
    } */

    /* 类选择器 */
    /* .cls {
      color: #0011ff;
    } */

    /* ID选择器 */
    #time {
      color: #B2B2B2;
    }

    a {
      /* 去除超链接下方的下划线 */
      text-decoration: none;
    }
  </style>
</head>

<body>
  <!-- =========新闻标题========= -->
  <h1>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>
  <a href="https://www.cctv.com">央视网</a>
  <span class="cls" id="time"> 2024年05月15日 20:07 </span>
  <br><br>
  <!-- =========新闻正文========= -->
  <!-- 
    <video>：引入视频的标签
      - src：视频地址
      - controls：显示播放控件
      - autoplay：自动播放
      - width：视频宽度
      - height：视频高度
        - 宽度和高度推荐只设置一个，另一个会等比例缩放
        - 高度和宽度的单位
          - px：像素
          - %：百分比（相对于父元素的百分比）
            - 父元素就是video的标签的上一级元素
            - 如代码中的video父元素就是body
            而body指的是网页的主体区，如果我们没有单独设置，那就是整个网页的宽度
  -->
  <video src="video/news.mp4" controls width="80%"></video>

  <p>
    央视网消息（新闻联播）：作为共抓长江大保护的标志性工程，长江十年禁渔今年进入第四年。习近平总书记指出，长江禁渔是为全局计、为子孙谋的重要决策。牢记总书记嘱托，沿江省市持续推进长江水生生物多样性恢复，努力保障退捕渔民就业生活。这段时间，记者深入长江两岸，记录下禁渔工作取得的重要阶段性成效和广大干部群众坚定不移推进长江十年禁渔的扎实行动。
  </p>

  <p>
    行走在长江沿线，科研人员发现很多可喜现象。
  </p>

  <!-- 动态图/图片 -->
  <!--

  -->
  <img src="./img/1.gif" width="80%">


  <p>
    在长江南源，一处小头裸裂尻鱼新的栖息地被发现，鱼的数量大约超3万尾，为水生态保护提供了珍贵数据。
  </p>

  <p>
    在长江中游，追踪显示，人工增殖放流的中华鲟成功入海率已经从45%左右提升至60%以上；鄱阳湖鱼类小型化、低龄化趋势得到遏制，栖息地生存环境得以改善。
  </p>

  <p>
    在长江下游，今年3月起，南京秦淮河入江口首次出现野生中华绒螯蟹大规模洄游现象，种群数量明显增加。
  </p>

  <img src="./img/2.jpg" width="80%"></img>

  <p>
    水生生物资源恢复向好，见证了长江十年禁渔三年多来的阶段性成果。
  </p>

  <p>
    实施长江十年禁渔，是以习近平同志为核心的党中央从中华民族长远利益出发作出的重要决策。党的十八大以来，总书记多次深入长江沿线考察调研，详细了解长江十年禁渔的实施情况，他指出，要坚定推进长江十年禁渔，巩固好已经取得的成果。
  </p>

  <img src="./img/3.jpg" width="80%"></img>

  <p>
    按照部署，自2021年1月1日起，在长江干流、大型通江湖泊、重要支流和长江口部分海域实行为期十年的禁渔，常年禁止天然渔业资源的生产性捕捞。禁渔三年多来，相关评估显示，长江干流和鄱阳湖、洞庭湖水生生物完整性指数由禁渔前最差的“无鱼”提升了两个等级。2022年，长江江豚数量达到1249头，实现历史性止跌回升。长江干流水质连续4年全线保持Ⅱ类。
  </p>

  <p>
    实施长江十年禁渔，解决好渔民上岸后的生产生活问题，禁渔才有稳定扎实的社会基础。
  </p>

  <img src="./img/4.jpg" width="80%"></img>

  <p>
    安徽退捕转产的3万多名渔民，在政府的引导下接受就业培训。在当涂县，免费学习养殖技术，养殖生态螃蟹成了退捕渔民的新选择。
  </p>

  <p>
    在拥有洞庭湖超六成水域的湖南岳阳，政府帮扶上岸渔民建起养殖场，发展风干鱼产业，还带领他们学习直播带货，拓宽销路。
  </p>

  <p>
    在渔民退捕上岸的鄱阳湖棠荫岛，当地在继续保护好生态的前提下，正探索规划利用独特的自然资源发展旅游产业。禁渔三年多来，有关部门对23.1万退捕渔民逐一建档立卡，多渠道提升就业、社保水平。
  </p>

  <img src="./img/5.jpg" width="80%"></img>

  <p>
    长江十年禁渔实施以来，沿江省市合力攻坚、久久为功，长江大保护不断向纵深推进，持续巩固禁渔成果。下一步，沿江省市还将加强水生生物重要栖息地修复，建立退捕渔民动态精准帮扶服务，完善跨区域、跨部门执法合作机制，确保一江清水绵延后世、惠泽人民。
  </p>

</body>

</html>
```



### 正文样式

在原始页面中可以看到，央视网消息是加粗显示，还有每段首行缩紧两个字符，实现这些效果的标签如下

- `<b>/<strong>`
  - 这两个标签都能对字体进行加粗显示，推荐使用strong

- CSS可以控制段落的行高
  - `p{ line-height: 2}`
  - 可以设置为2倍行高，也能设置为像素值
- 空格实体字符
  - `&nbbsp`，写一个就表示一个空格。
- CSS也能控制首行缩进
  - `text-indent:2em`：首行缩进2字符



实现代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章。</title>
  <style>
    /* ID选择器 */
    #time {
      color: #B2B2B2;
    }

    /* 超链接 */
    a {
      /* 去除超链接下方的下划线 */
      text-decoration: none;
    }

    /* 段落 */
    p {
      /* 设置段落的行高 */
      line-height: 2;
      /* 设置首行缩进2字符 */
      text-indent: 2em;
    }
  </style>
</head>

<body>
  <!-- =========新闻标题========= -->
  <h1>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>
  <a href="https://www.cctv.com">央视网</a>
  <span class="cls" id="time"> 2024年05月15日 20:07 </span>
  <br><br>
  <!-- =========新闻正文========= -->
  <video src="video/news.mp4" controls width="80%"></video>

  <p>
    <!-- <b>央视网消息</b> -->
     <strong>央视网消息</strong>
    （新闻联播）：作为共抓长江大保护的标志性工程，长江十年禁渔今年进入第四年。习近平总书记指出，长江禁渔是为全局计、为子孙谋的重要决策。牢记总书记嘱托，沿江省市持续推进长江水生生物多样性恢复，努力保障退捕渔民就业生活。这段时间，记者深入长江两岸，记录下禁渔工作取得的重要阶段性成效和广大干部群众坚定不移推进长江十年禁渔的扎实行动。
  </p>

  <p>
    行走在长江沿线，科研人员发现很多可喜现象。
  </p>

  <!-- 动态图/图片 -->
  <!--

  -->
  <img src="./img/1.gif" width="80%">


  <p>
    在长江南源，一处小头裸裂尻鱼新的栖息地被发现，鱼的数量大约超3万尾，为水生态保护提供了珍贵数据。
  </p>

  <p>
    在长江中游，追踪显示，人工增殖放流的中华鲟成功入海率已经从45%左右提升至60%以上；鄱阳湖鱼类小型化、低龄化趋势得到遏制，栖息地生存环境得以改善。
  </p>

  <p>
    在长江下游，今年3月起，南京秦淮河入江口首次出现野生中华绒螯蟹大规模洄游现象，种群数量明显增加。
  </p>

  <img src="./img/2.jpg" width="80%"></img>

  <p>
    水生生物资源恢复向好，见证了长江十年禁渔三年多来的阶段性成果。
  </p>

  <p>
    实施长江十年禁渔，是以习近平同志为核心的党中央从中华民族长远利益出发作出的重要决策。党的十八大以来，总书记多次深入长江沿线考察调研，详细了解长江十年禁渔的实施情况，他指出，要坚定推进长江十年禁渔，巩固好已经取得的成果。
  </p>

  <img src="./img/3.jpg" width="80%"></img>

  <p>
    按照部署，自2021年1月1日起，在长江干流、大型通江湖泊、重要支流和长江口部分海域实行为期十年的禁渔，常年禁止天然渔业资源的生产性捕捞。禁渔三年多来，相关评估显示，长江干流和鄱阳湖、洞庭湖水生生物完整性指数由禁渔前最差的“无鱼”提升了两个等级。2022年，长江江豚数量达到1249头，实现历史性止跌回升。长江干流水质连续4年全线保持Ⅱ类。
  </p>

  <p>
    实施长江十年禁渔，解决好渔民上岸后的生产生活问题，禁渔才有稳定扎实的社会基础。
  </p>

  <img src="./img/4.jpg" width="80%"></img>

  <p>
    安徽退捕转产的3万多名渔民，在政府的引导下接受就业培训。在当涂县，免费学习养殖技术，养殖生态螃蟹成了退捕渔民的新选择。
  </p>

  <p>
    在拥有洞庭湖超六成水域的湖南岳阳，政府帮扶上岸渔民建起养殖场，发展风干鱼产业，还带领他们学习直播带货，拓宽销路。
  </p>

  <p>
    在渔民退捕上岸的鄱阳湖棠荫岛，当地在继续保护好生态的前提下，正探索规划利用独特的自然资源发展旅游产业。禁渔三年多来，有关部门对23.1万退捕渔民逐一建档立卡，多渠道提升就业、社保水平。
  </p>

  <img src="./img/5.jpg" width="80%"></img>

  <p>
    长江十年禁渔实施以来，沿江省市合力攻坚、久久为功，长江大保护不断向纵深推进，持续巩固禁渔成果。下一步，沿江省市还将加强水生生物重要栖息地修复，建立退捕渔民动态精准帮扶服务，完善跨区域、跨部门执法合作机制，确保一江清水绵延后世、惠泽人民。
  </p>

</body>

</html>
```



#### 当前小结

| 标签             | 作用     | 属性/说明                                                    |
| ---------------- | -------- | ------------------------------------------------------------ |
| `<video>`        | 视频标签 | src：指定视频的url（绝对路径/相对路径）                      |
|                  |          | controls：是否显示播放控件                                   |
|                  |          | width：宽度（像素/相对于父元素百分比）；备注: 一般width 和 height 我们只会指定一个，另外一个会自动的等比例缩放。 |
|                  |          | height：高度（像素/相对于父元素百分比）；备注: 一般width 和 height 我们只会指定一个，另外一个会自动的等比例缩放。 |
| `<img>`          | 图片标签 | src, width，height                                           |
| `<p>`            | 段落标签 |                                                              |
| `<br>`           | 换行标签 |                                                              |
| `<b> / <strong>` | 加粗     | `<strong>` 具有强调语义，推荐使用                            |
| `<u> / <ins>`    | 下划线   | `<ins>` 具有强调语义，推荐使用                               |
| `<i> / <em>`     | 倾斜     | `<em>` 具有强调语义，推荐使用                                |
| `<s> / <del>`    | 删除线   | `<del>` 具有强调语义，推荐使用                               |



在HTML页面中，我们在代码中录入空格、<、> 这些符号的时候，是没有对应的效果的，因为浏览器并不能准确的识别，此时，我们就需要通过字符实体来表示空格，<, > 。常见符号的字符实体如下：

| 字符实体 | 属性/说明 |
| -------- | --------- |
| `&nbsp;` | 空格      |
| `&lt;`   | <         |
| `&gt;`   | >         |



### 页面布局

目前页面是左对齐的，我们查看原始页面可知是居中对齐，且整个页面内容为页面的60%-70%

那么要实现这样的布局需要引入新的标签

- `<div id="xxx">`

- CSS选择器

  - ```css
    /* 页面整体布局 */
    #xxx{
      width: 70%;
      margin-left: auto;
      margin-right: auto;
    }
    ```



最终代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章。</title>
  <style>
    /* 元素选择器 */
    /* span {
      color: #f178a6;
    } */

    /* 类选择器 */
    /* .cls {
      color: #0011ff;
    } */

    /* ID选择器 */
    #time {
      color: #B2B2B2;
    }

    /* 超链接 */
    a {
      /* 去除超链接下方的下划线 */
      text-decoration: none;
    }

    /* 段落 */
    p {
      /* 设置段落的行高 */
      line-height: 2;
      /* 设置首行缩进2字符 */
      text-indent: 2em;
    }

    /* 页面整体布局 */
    #news-content{
      width: 70%;
      margin-left: auto;
      margin-right: auto;
    }
  </style>
</head>

<body>
  <div id="news-content">
    <!-- =========新闻标题========= -->
    <h1>【新思想引领新征程】推进长江十年禁渔 谱写长江大保护新篇章</h1>
    <a href="https://www.cctv.com">央视网</a>
    <span class="cls" id="time"> 2024年05月15日 20:07 </span>
    <br><br>
    <!-- =========新闻正文========= -->
    <!-- 
      <video>：引入视频的标签
        - src：视频地址
        - controls：显示播放控件
        - autoplay：自动播放
        - width：视频宽度
        - height：视频高度
          - 宽度和高度推荐只设置一个，另一个会等比例缩放
          - 高度和宽度的单位
            - px：像素
            - %：百分比（相对于父元素的百分比）
              - 父元素就是video的标签的上一级元素
              - 如代码中的video父元素就是body
              而body指的是网页的主体区，如果我们没有单独设置，那就是整个网页的宽度
    -->
    <video src="video/news.mp4" controls width="100%"></video>

    <p>
      <!-- <b>央视网消息</b> -->
      <strong>央视网消息</strong>
      （新闻联播）：作为共抓长江大保护的标志性工程，长江十年禁渔今年进入第四年。习近平总书记指出，长江禁渔是为全局计、为子孙谋的重要决策。牢记总书记嘱托，沿江省市持续推进长江水生生物多样性恢复，努力保障退捕渔民就业生活。这段时间，记者深入长江两岸，记录下禁渔工作取得的重要阶段性成效和广大干部群众坚定不移推进长江十年禁渔的扎实行动。
    </p>

    <p>
      行走在长江沿线，科研人员发现很多可喜现象。
    </p>

    <!-- 动态图/图片 -->
    <!--

    -->
    <img src="./img/1.gif" width="100%">


    <p>
      在长江南源，一处小头裸裂尻鱼新的栖息地被发现，鱼的数量大约超3万尾，为水生态保护提供了珍贵数据。
    </p>

    <p>
      在长江中游，追踪显示，人工增殖放流的中华鲟成功入海率已经从45%左右提升至60%以上；鄱阳湖鱼类小型化、低龄化趋势得到遏制，栖息地生存环境得以改善。
    </p>

    <p>
      在长江下游，今年3月起，南京秦淮河入江口首次出现野生中华绒螯蟹大规模洄游现象，种群数量明显增加。
    </p>

    <img src="./img/2.jpg" width="100%"></img>

    <p>
      水生生物资源恢复向好，见证了长江十年禁渔三年多来的阶段性成果。
    </p>

    <p>
      实施长江十年禁渔，是以习近平同志为核心的党中央从中华民族长远利益出发作出的重要决策。党的十八大以来，总书记多次深入长江沿线考察调研，详细了解长江十年禁渔的实施情况，他指出，要坚定推进长江十年禁渔，巩固好已经取得的成果。
    </p>

    <img src="./img/3.jpg" width="100%"></img>

    <p>
      按照部署，自2021年1月1日起，在长江干流、大型通江湖泊、重要支流和长江口部分海域实行为期十年的禁渔，常年禁止天然渔业资源的生产性捕捞。禁渔三年多来，相关评估显示，长江干流和鄱阳湖、洞庭湖水生生物完整性指数由禁渔前最差的“无鱼”提升了两个等级。2022年，长江江豚数量达到1249头，实现历史性止跌回升。长江干流水质连续4年全线保持Ⅱ类。
    </p>

    <p>
      实施长江十年禁渔，解决好渔民上岸后的生产生活问题，禁渔才有稳定扎实的社会基础。
    </p>

    <img src="./img/4.jpg" width="100%"></img>

    <p>
      安徽退捕转产的3万多名渔民，在政府的引导下接受就业培训。在当涂县，免费学习养殖技术，养殖生态螃蟹成了退捕渔民的新选择。
    </p>

    <p>
      在拥有洞庭湖超六成水域的湖南岳阳，政府帮扶上岸渔民建起养殖场，发展风干鱼产业，还带领他们学习直播带货，拓宽销路。
    </p>

    <p>
      在渔民退捕上岸的鄱阳湖棠荫岛，当地在继续保护好生态的前提下，正探索规划利用独特的自然资源发展旅游产业。禁渔三年多来，有关部门对23.1万退捕渔民逐一建档立卡，多渠道提升就业、社保水平。
    </p>

    <img src="./img/5.jpg" width="100%"></img>

    <p>
      长江十年禁渔实施以来，沿江省市合力攻坚、久久为功，长江大保护不断向纵深推进，持续巩固禁渔成果。下一步，沿江省市还将加强水生生物重要栖息地修复，建立退捕渔民动态精准帮扶服务，完善跨区域、跨部门执法合作机制，确保一江清水绵延后世、惠泽人民。
    </p>
  </div>
</body>

</html>
```



## 4.盒子模型

### 概要

- 盒子：页面中所有的元素（标签），都可以看做是一个<span style="color:red;">盒子</span>，由盒子将页面中的元素包含在一个矩形区域内，通过盒子的视角更方便的进行页面布局。
- 盒子模型组成：<span style="color:red;">内容区域（content）、内边距区域（padding）、边框区域（border）、外边距区域（margin）</span>。

![image-20260725164318942](./Images/image-20260725164318942.png)

CSS盒子模型，其实和日常生活中的包装盒是非常类似的，就比如：

![](./Images/image6549816.png)

而盒子的大小，其实就包括<span style="color:red;">三个部分： border、padding、content</span>，而margin外边距是不包括在盒子之内的。



### 布局标签

- 布局标签：实际开发网页中，会大量频繁的使用 div 和 span 这两个没有语义的布局标签。
- 标签：`<div>` `<span>`
- 特点：
- `<div>`标签：基于CSS的盒子模型进行页面布局时，一般用这个
  - 一行只显示一个（独占一行）
  - 宽度默认是父元素的宽度，高度默认由内容撑开
  - 可以设置宽高（width、height）
- `<span>`标签：
  - 一行可以显示多个
  - 宽度和高度默认由内容撑开
  - 不可以设置宽高（width、height）



而CSS的盒子模型中常用的CSS样式如下

div中的

​	width和height默认设置的是content内容展示区域的宽度和高度

​	padding是内边距，可以写4个值、2个值、1个值

​	border是边框，参数分别为：边框线的宽度，边框线线条的类型，边框线的颜色

​	margin是外边距，可以写4个值、2个值、1个值

​		当margin的左右设置为auto时，可以自动居中显示

padding和margin四个值的顺序是：顺时针（上、右、下、左）；两个值是：上下、左右

![image-20260725183235588](./Images/image-20260725183235588.png)



案例代码

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>盒子模型</title>

  <style>
    #div1 {
      /* 宽高度默认是设置content内容展示区域的 */
      width: 400px;
      height: 300px;
      background-color: #faf191;
      padding: 30px;
      box-sizing: border-box;
      border: 20px solid #faae00;
       margin: 20px auto; /* auto可以让整个盒子居中显示  */
    }
  </style>

</head>
<body>
  <div id="div1">
    A A A A A A A A A A A A A A A A A A A A A A A A A A A A A A A A A A
  </div>  
</body>
</html>
```



小结：

![image-20260725192506143](./Images/image-20260725192506143.png)



## 5.tlias案例

### 需求

参照页面原型，完成员工管理页面制作

![longshot20260725192852](./Images/longshot20260725192852.png)

页面原型：指在应用程序开发初期，由产品经理制作的一个早期项目模型，它用于展示页面的基本布局、功能和交互设计。通常用来帮助设计师、开发者等更好的理解和讨论最终产品的外观和行为。

****

分析：

tlias智能学习辅助系统和退出登录按钮，处于整个网页的顶部，就叫做顶部的导航栏

下方是可以操作的搜索区域：搜索表单区域

表格是数据展示区

底部是版权区域

![image-20260725193501809](./Images/image-20260725193501809.png)



### 顶部导航栏-flex布局

实现代码

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>tlias智能学习辅助系统</title>
    <style>
        /* 导航栏样式 */
        .navbar {
            background-color: #b5b3b3; /* 灰色背景 */
            
            display: flex; /* flex弹性布局 */
            justify-content: space-between; /* 左右对齐 */

            padding: 10px; /* 内边距 */
            align-items: center; /* 垂直居中 */
        }
        /* 
          后代选择器
            只针对navbar的h1标签起作用
         */
        .navbar h1 {
            margin: 0; /* 移除默认的上下外边距 */
            font-weight: bold; /* 加粗 */
            color: white;
            /* 设置字体为楷体 */
            font-family: "楷体";
        }
        .navbar a {
            color: white; /* 链接颜色为白色 */
            text-decoration: none; /* 移除下划线 */
        }
    </style>
</head>
<body>
    <!-- 顶部导航栏 -->
    <div class="navbar">
        <h1>tlias智能学习辅助系统</h1>
        <a href="#">退出登录</a>
    </div>
</body>
</html>
```

通过AI生成的代码可以看到，CSS选择器中使用了flex弹性布局

- flex是flexible Box的缩写，意为"弹性布局"，是一种一维的布局模型。
  - flex布局可以为元素之间提供强大的空间分布和对齐能力
  - 采用flex布局的元素，称为Flex容器（container），它的所有子元素自动成为容器成员，称为Flex项目（item）。
- 通过给父容器添加flex属性,来控制子元素的位置和排列方式。

![image-20260727134511477](./Images/image-20260727134511477.png)

flex布局相关的CSS样式

| 属性            | 说明                     | 取值          | 含义                              |
| --------------- | ------------------------ | ------------- | --------------------------------- |
| display         | 模式                     | flex          | 使用flex布局                      |
| flex-direction  | 设置主轴                 | row           | 主轴方向为x轴，水平向右。（默认） |
|                 |                          | column        | 主轴方向为y轴，垂直向下。         |
| justify-content | 子元素在主轴上的对齐方式 | flex-start    | 从头开始排列                      |
|                 |                          | flex-end      | 从尾部开始排列                    |
|                 |                          | center        | 在主轴居中对齐                    |
|                 |                          | space-around  | 平分剩余空间                      |
|                 |                          | space-between | 先两边贴边，再平分剩余空间        |









### 搜索表单区域-表单标签&表单项标签

- 表单标签
  - 在网页中主要负责数据采集功能，如：注册、登录等数据采集
  - 标签：`<form>`
  - 属性：
    - action
      - 规定当提交表单时向何处发送表单数据，表单提交的URL
    - method
      - 规定用于发送表单数据的方式，如GET（默认）、POST
      - GET：表单数据是拼接在url后面的， 如： xxxxxxxxxxx?username=Tom&age=12
        - 不安全，且url中能携带的表单数据大小是有限制的。
      - POST：表单数据是在请求体（消息体）中携带的
        - 相对get安全，且请求大小没有限制。
- 表单项标签
  - 不同类型的input元素、下拉列表、文本域等
  - `<input>`
    - 定义表单项，通过type属性控制输入形式（text/password/...）
  - `<select>`
    - 定义下拉列表，`<option>`定义列表项
  - `<textarea>`
    - 定义文本域
  - name属性
    - 表单项要想能够采集数据，必须得设置name属性，表示当前表单项的名字



表单项中input标签的type属性取值如下：

| type取值                 | 描述                                 |
| ------------------------ | ------------------------------------ |
| text                     | 默认值，定义单行的输入字段           |
| password                 | 定义密码字段                         |
| radio                    | 定义单选按钮                         |
| checkbox                 | 定义复选框                           |
| file                     | 定义文件上传按钮                     |
| date/time/datetime-local | 定义日期/时间/日期时间               |
| number                   | 定义数字输入框                       |
| email                    | 定义邮件输入框                       |
| hidden                   | 定义隐藏域                           |
| submit / reset / button  | 定义提交按钮 / 重置按钮 / 可点击按钮 |

![image-20260727145258345](./Images/image-20260727145258345.png)



案例代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML-表单项标签</title>
</head>

<body>

  <!-- value: 表单项提交的值 -->
  <form action="/save" method="post">
    姓名: <input type="text" name="name"> <br><br>

    密码: <input type="password" name="password"> <br><br>

    <!-- value是最终提交的值，比如这里是1或2，展示为男或女 -->
    性别: <input type="radio" name="gender" value="1"> 男
    <label><input type="radio" name="gender" value="2"> 女 </label> <br><br>

    爱好: <label><input type="checkbox" name="hobby" value="java"> java </label>
    <label><input type="checkbox" name="hobby" value="game"> game </label>
    <label><input type="checkbox" name="hobby" value="sing"> sing </label> <br><br>

    图像: <input type="file" name="image"> <br><br>

    生日: <input type="date" name="birthday"> <br><br>

    时间: <input type="time" name="time"> <br><br>

    日期时间: <input type="datetime-local" name="datetime"> <br><br>

    学历: <select name="degree">
      <option value="">----------- 请选择 -----------</option>
      <option value="1">大专</option>
      <option value="2">本科</option>
      <option value="3">硕士</option>
      <option value="4">博士</option>
    </select> <br><br>

    <!-- cols指的是一行能输入多少个字符，rows指的是一共有多少行 -->
    描述: <textarea name="description" cols="30" rows="10"></textarea> <br><br>

    <input type="hidden" name="id" value="1">

    <!-- 表单常见按钮 -->
    <input type="button" value="按钮">
    <input type="reset" value="重置">
    <input type="submit" value="提交">
    <br>
  </form>

</body>

</html>
```

这里有个新的标签

- `<label>`
  - 是优化用户体验的标签
  - 加了label的话，点击选项也能选中。如果不加label，只有点击那个圆形才能选中。所以是起到一个方便用户操作的效果



搜索表单区域代码实现：

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>tlias智能学习辅助系统</title>
    <style>
        /* 导航栏样式 */
        .navbar {
            background-color: #b5b3b3;
            /* 灰色背景 */

            display: flex;
            /* flex弹性布局 */
            justify-content: space-between;
            /* 左右对齐 */

            padding: 10px;
            /* 内边距 */
            align-items: center;
            /* 垂直居中 */
        }

        /* 
          后代选择器
            只针对navbar的h1标签起作用
         */
        .navbar h1 {
            margin: 0;
            /* 移除默认的上下外边距 */
            font-weight: bold;
            /* 加粗 */
            color: white;
            /* 设置字体为楷体 */
            font-family: "楷体";
        }

        .navbar a {
            color: white;
            /* 链接颜色为白色 */
            text-decoration: none;
            /* 移除下划线 */
        }

        /* 搜索表单区域 */
        .search-form {
            display: flex;
            flex-wrap: nowrap; /* 控件不换行 */
            align-items: center; /* 垂直居中 */
            gap: 10px; /* 控件之间的间距 */
            margin: 20px 0;
            padding: 20px;
            background-color: #f9f9f9;
        }

        /* 表单控件样式 */
        .search-form input[type="text"],
        .search-form select {
            margin-right: 10px;
            padding: 5px 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            width: 200px;
        }

        /* 按钮样式 */
        .search-form button {
            padding: 5px 15px;
            margin-left: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

        /* 清空按钮样式 */
        .search-form button.clear {
            background-color: #6c757d;
        }
    </style>
</head>

<body>
    <!-- 顶部导航栏 -->
    <div class="navbar">
        <h1>tlias智能学习辅助系统</h1>
        <a href="#">退出登录</a>
    </div>

    <!-- 搜索表单区域 -->
    <form class="search-form" action="/search" method="post">
        <label for="name">姓名：</label>
        <input type="text" id="name" name="name" placeholder="请输入姓名">

        <label for="gender">性别：</label>
        <select id="gender" name="gender">
            <option value=""></option>
            <option value="1">男</option>
            <option value="2">女</option>
        </select>

        <label for="position">职位：</label>
        <select id="position" name="position">
            <option value=""></option>
            <option value="1">班主任</option>
            <option value="2">讲师</option>
            <option value="3">学工主管</option>
            <option value="4">教研主管</option>
            <option value="5">咨询师</option>
        </select>

        <button type="submit">查询</button>
        <button type="reset">清空</button>
    </form>
</body>

</html>
```





### 表格数据展示区域-表格标签

- `<table>`
  - 定义表格整体
- `<thead>`
  - 定义表头
- `<tbody>`
  - 定义表格的主体部分
- `<tr>`
  - 表格的行，可以包裹多个`<td>`
- `<td>`
  - 表格单元格（普通），可以包裹内容
  - 如果是表头单元格，可以替换为`<th>`
- `<th>`：表头单元格

![image-20260727164937482](./Images/image-20260727164937482.png)



表格数据展示区域代码实现

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>tlias智能学习辅助系统</title>
    <style>
        /* 导航栏样式 */
        .navbar {
            background-color: #b5b3b3;
            /* 灰色背景 */

            display: flex;
            /* flex弹性布局 */
            justify-content: space-between;
            /* 左右对齐 */

            padding: 10px;
            /* 内边距 */
            align-items: center;
            /* 垂直居中 */
        }

        /* 
          后代选择器
            只针对navbar的h1标签起作用
         */
        .navbar h1 {
            margin: 0;
            /* 移除默认的上下外边距 */
            font-weight: bold;
            /* 加粗 */
            color: white;
            /* 设置字体为楷体 */
            font-family: "楷体";
        }

        .navbar a {
            color: white;
            /* 链接颜色为白色 */
            text-decoration: none;
            /* 移除下划线 */
        }

        /* 搜索表单区域 */
        .search-form {
            display: flex;
            flex-wrap: nowrap;
            /* 控件不换行 */
            align-items: center;
            /* 垂直居中 */
            gap: 10px;
            /* 控件之间的间距 */
            margin: 20px 0;
            padding: 20px;
            background-color: #f9f9f9;
        }

        /* 表单控件样式 */
        .search-form input[type="text"],
        .search-form select {
            margin-right: 10px;
            padding: 5px 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            width: 200px;
        }

        /* 按钮样式 */
        .search-form button {
            padding: 5px 15px;
            margin-left: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

        /* 清空按钮样式 */
        .search-form button.clear {
            background-color: #6c757d;
        }

        /* 表格样式 */
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            border: 1px solid #ddd; /* 边框 */
            padding: 8px; /* 单元格内边距 */
            text-align: center; /* 左对齐 */
        }

        th {
            background-color: #f2f2f2;
            font-weight: bold;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        .avatar {
            width: 50px;
            height: 50px;
        }
    </style>
</head>

<body>
    <!-- 顶部导航栏 -->
    <div class="navbar">
        <h1>tlias智能学习辅助系统</h1>
        <a href="#">退出登录</a>
    </div>

    <!-- 搜索表单区域 -->
    <form class="search-form" action="/search" method="post">
        <label for="name">姓名：</label>
        <input type="text" id="name" name="name" placeholder="请输入姓名">

        <label for="gender">性别：</label>
        <select id="gender" name="gender">
            <option value=""></option>
            <option value="1">男</option>
            <option value="2">女</option>
        </select>

        <label for="position">职位：</label>
        <select id="position" name="position">
            <option value=""></option>
            <option value="1">班主任</option>
            <option value="2">讲师</option>
            <option value="3">学工主管</option>
            <option value="4">教研主管</option>
            <option value="5">咨询师</option>
        </select>

        <button type="submit">查询</button>
        <button type="reset">清空</button>
    </form>

    <!-- 表格数据展示区域 -->
    <table>
        <!-- 表头 -->
        <thead>
            <!-- 一个tr标签就是一行，两个tr就是两行 -->
            <tr>
                <th>姓名</th>
                <th>性别</th>
                <th>头像</th>
                <th>职位</th>
                <th>入职日期</th>
                <th>最后操作时间</th>
                <th>操作</th>
            </tr>
        </thead>

        <!-- 表格主体内容 -->
        <tbody>
            <tr>
                <td>令狐冲</td>
                <td>男</td>
                <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg" alt="令狐冲">
                </td>
                <td>讲师</td>
                <td>2021-06-15</td>
                <td>2024-09-16 15:30</td>
                <td class="action-buttons">
                    <button type="button">编辑</button>
                    <button type="button">删除</button>
                </td>
            </tr>
            <tr>
                <td>任盈盈</td>
                <td>女</td>
                <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg" alt="任盈盈">
                </td>
                <td>咨询师</td>
                <td>2021-07-20</td>
                <td>2024-09-17 09:00</td>
                <td class="action-buttons">
                    <button type="button">编辑</button>
                    <button type="button">删除</button>
                </td>
            </tr>
            <tr>
                <td>向问天</td>
                <td>男</td>
                <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg" alt="向问天">
                </td>
                <td>教研主管</td>
                <td>2021-05-01</td>
                <td>2024-09-15 17:45</td>
                <td class="action-buttons">
                    <button type="button">编辑</button>
                    <button type="button">删除</button>
                </td>
            </tr>
            <tr>
                <td>任我行</td>
                <td>男</td>
                <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg" alt="任我行">
                </td>
                <td>教研主管</td>
                <td>2021-05-01</td>
                <td>2024-09-15 17:45</td>
                <td class="action-buttons">
                    <button type="button">编辑</button>
                    <button type="button">删除</button>
                </td>
            </tr>
        </tbody>
    </table>

</body>

</html>
```



### 底部版权区域-底部信息标签/页脚标签

- `<footer>`

  - **场景 1：全局页脚（整个网页的底部）**

    这是最常见的用法，通常放在 `<body>` 的最下方，作为整个网站的“底座”。

    - 通常包含的内容：

      - 版权声明（Copyright © 2026...）
      - ICP 备案号（国内网站必备）
      - 友情链接、网站地图
      - 公司地址、联系电话、邮箱
      - 社交媒体图标（微信、微博、GitHub 等）
      - 隐私政策、服务条款链接
  
  - **场景 2：局部页脚（某个特定区块/文章的底部）**

  - `<footer>` 也可以嵌套在 `<article>`（文章）、`<section>`（区块）或 `<aside>`（侧边栏）内部，作为该局部内容的补充信息。

    - 通常包含的内容：

      - **文章底部**：作者信息、发布时间、文章标签（Tags）、“阅读原文”链接、点赞/评论数。
      - **卡片底部**：比如一个商品卡片的底部，放置“加入购物车”按钮和价格。
      - **引用块底部**：`<blockquote>` 的底部，放置引用来源和出处。

这里则作为全局页脚使用，在body标签下面

案例完整实现代码：

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>tlias智能学习辅助系统</title>
    <style>
        /* 导航栏样式 */
        .navbar {
            background-color: #b5b3b3;
            /* 灰色背景 */

            display: flex;/* flex弹性布局 */
            justify-content: space-between;/* 左右对齐 */

            padding: 10px;/* 内边距 */
            align-items: center;/* 垂直居中 */
        }

        /* 
          后代选择器
            只针对navbar的h1标签起作用
         */
        .navbar h1 {
            margin: 0;
            /* 移除默认的上下外边距 */
            font-weight: bold;
            /* 加粗 */
            color: white;
            /* 设置字体为楷体 */
            font-family: "楷体";
        }

        .navbar a {
            color: white;/* 链接颜色为白色 */
            text-decoration: none;/* 移除下划线 */
        }

        /* 搜索表单区域 */
        .search-form {
            display: flex;
            flex-wrap: nowrap;
            /* 控件不换行 */
            align-items: center;
            /* 垂直居中 */
            gap: 10px;
            /* 控件之间的间距 */
            margin: 20px 0;
            padding: 20px;
            background-color: #f9f9f9;
        }

        /* 表单控件样式 */
        .search-form input[type="text"],
        .search-form select {
            margin-right: 10px;
            padding: 5px 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            width: 200px;
        }

        /* 按钮样式 */
        .search-form button {
            padding: 5px 15px;
            margin-left: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

        /* 清空按钮样式 */
        .search-form button.clear {
            background-color: #6c757d;
        }

        /* 表格样式 */
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            border: 1px solid #ddd;
            /* 边框 */
            padding: 8px;
            /* 单元格内边距 */
            text-align: center;
            /* 左对齐 */
        }

        th {
            background-color: #f2f2f2;
            font-weight: bold;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        .avatar {
            width: 50px;
            height: 50px;
        }

        /* 页脚样式 */
        .footer {
            background-color: #b5b3b3;/* 灰色背景 */
            color: white;/* 白色文字 */
            text-align: center;/* 居中文本 */
            padding: 10px 0;/* 上下内边距 */
            margin-top: 30px;
        }

        #container {/* 宽度为80% */
            margin: 0 auto;/* 水平居中 */
        }
    </style>
</head>

<body>
    <div id="container">
        <!-- 顶部导航栏 -->
        <div class="navbar">
            <h1>tlias智能学习辅助系统</h1>
            <a href="#">退出登录</a>
        </div>

        <!-- 搜索表单区域 -->
        <form class="search-form" action="/search" method="post">
            <label for="name">姓名：</label>
            <input type="text" id="name" name="name" placeholder="请输入姓名">

            <label for="gender">性别：</label>
            <select id="gender" name="gender">
                <option value=""></option>
                <option value="1">男</option>
                <option value="2">女</option>
            </select>

            <label for="position">职位：</label>
            <select id="position" name="position">
                <option value=""></option>
                <option value="1">班主任</option>
                <option value="2">讲师</option>
                <option value="3">学工主管</option>
                <option value="4">教研主管</option>
                <option value="5">咨询师</option>
            </select>

            <button type="submit">查询</button>
            <button type="reset">清空</button>
        </form>

        <!-- 表格数据展示区域 -->
        <table>
            <!-- 表头 -->
            <thead>
                <!-- 一个tr标签就是一行，两个tr就是两行 -->
                <tr>
                    <th>姓名</th>
                    <th>性别</th>
                    <th>头像</th>
                    <th>职位</th>
                    <th>入职日期</th>
                    <th>最后操作时间</th>
                    <th>操作</th>
                </tr>
            </thead>

            <!-- 表格主体内容 -->
            <tbody>
                <tr>
                    <td>令狐冲</td>
                    <td>男</td>
                    <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg"
                            alt="令狐冲">
                    </td>
                    <td>讲师</td>
                    <td>2021-06-15</td>
                    <td>2024-09-16 15:30</td>
                    <td class="action-buttons">
                        <button type="button">编辑</button>
                        <button type="button">删除</button>
                    </td>
                </tr>
                <tr>
                    <td>任盈盈</td>
                    <td>女</td>
                    <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg"
                            alt="任盈盈">
                    </td>
                    <td>咨询师</td>
                    <td>2021-07-20</td>
                    <td>2024-09-17 09:00</td>
                    <td class="action-buttons">
                        <button type="button">编辑</button>
                        <button type="button">删除</button>
                    </td>
                </tr>
                <tr>
                    <td>向问天</td>
                    <td>男</td>
                    <td><img class="avatar" src="https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg"
                            alt="向问天">
                    </td>
                    <td>教研主管</td>
                    <td>2021-05-01</td>
                    <td>2024-09-15 17:45</td>
                    <td class="action-buttons">
                        <button type="button">编辑</button>
                        <button type="button">删除</button>
                    </td>
                </tr>
            </tbody>
        </table>

        <!-- 页脚版权区域 -->
        <footer class="footer">
            <p>Zy</p>
            <p>版权所有 Copyright 2006-2024 All Rights Reserved</p>
        </footer>
    </div>
</body>

</html>
```



## 6.HTML&CSS总结

HTML常见标签

![image-20260727173052566](./Images/image-20260727173052566.png)

CSS样式

![image-20260727173327431](./Images/image-20260727173327431.png)



HTML标签和CSS属性都是固定的，所以前端页面制作可以基于AI辅助开发，也可以参照官方文档



# JavaScript

通过前边知道了HTML负责网页的结构，而CSS负责的是网页的表现。 而要想让网页具备一定的交互效果，具有一定的动作行为，还得通过JavaScript来实现。

## 1.概要

**那什么是JavaScript呢 ?**

**JavaScript**（简称：**JS**） 是一门跨平台、面向对象的脚本语言（不用编译的就可以运行的），是用来控制网页行为的，实现人机交互效果。

JavaScript 和 Java 是完全不同的语言，不论是概念还是设计。但是基础语法类似。

- 组成：
  - ECMAScript: 规定了JS基础语法核心知识，包括变量、数据类型、流程控制、函数、对象等。
  - BOM：浏览器对象模型，用于操作浏览器本身，如：页面弹窗、地址栏操作、关闭窗口等。
  - DOM：文档对象模型，用于操作HTML文档，如：改变标签内的内容、改变标签内字体样式等。

备注：ECMA国际（前身为欧洲计算机制造商协会），制定了标准化的脚本程序设计语言 ECMAScript，这种语言得到广泛应用。而JavaScript是遵守ECMAScript的标准的（ES2024是最新版本）。



## 2.JS核心语法

### 引入方式

js代码也是书写在html中的，那么html中如何引入js代码呢？主要通过下面的2种引入方式：

- 第一种方式：内部脚本，将JS代码定义在HTML页面中
  - JavaScript代码必须位于`<script></script>`标签之间
  - 在HTML文档中，可以在任意地方，放置任意数量的`<script></script>`
  - 一般会把脚本置于`<body>元素`的底部，可改善显示速度

![image-20260727203125047](./Images/image-20260727203125047.png)

- 第二种方式：外部脚本， 将JS代码定义在外部 JS文件中，然后引入到 HTML页面中
  - 外部JS文件中，只包含JS代码，不包含`<script>标签`
  - 引入外部js的`<script>标签`，必须是**双标签**。

![image-20260727203203946](./Images/image-20260727203203946.png)

- 注意1：demo.js中只有js代码，没有`<script>标签`
- 注意2：通过`<script></script>标签`引入外部JS文件时，标签<span style="color:red;">不能自闭合</span>，如：`<script src="js/demo.js" /> 错误的书写方式` 



JS书写规范

​	结束符：每行结尾以分号结尾，结尾可有可无。（一个项目中统一有或者没有即可）

​	注释：单行注释，多行注解的写法， 与java中一致。

### 基础语法

#### 输出语句

在JS中有3种输出语句，分别是：

| api                 | 描述             |
| ------------------- | ---------------- |
| window.alert(...)   | 警告框           |
| document.write(...) | 在HTML 输出内容  |
| console.log(...)    | 写入浏览器控制台 |



#### 变量、常量

变量

- JS中主要通过 `let` 关键字来声明变量的。
- JS是一门弱类型语言，变量是可以存放不同类型的值的。
- 变量名需要遵循如下规则：
  - 组成字符可以是任何字母、数字、下划线（_）或美元符号（$），且数字不能开头
  - 变量名严格区分大小写，如：name和Name是不同的变量
  - 不能使用关键字作为变量名，如：let、if、for等

![image-20260728102146409](./Images/image-20260728102146409.png)

- 在早期的JS中，声明变量还可以使用var，但是并不严谨（不推荐）
  - 通过var声明的变量，所有的变量都是全局作用域

常量

- JS用`const`关键字来声明常量
- 一旦声明，常量的值就不能改变（不可以重新赋值）

![image-20260728102157094](./Images/image-20260728102157094.png)



示例代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS-基础语法</title>
</head>

<body>


  <script>
    //方式一: 写入浏览器的body区域（不常用）
    document.write("Hello JS (document.write)");

    //方式二: 弹出框
    window.alert("Hello JS (window.alert)");

    //方式三: 控制台
    console.log("Hello JS (console.log)")
  </script>
  <script>
    // 1、常量
    const PI = 3.14;
    // 输出到控制台
    console.log(PI);
    // 2、变量
    let a = 20;
    a = "Hello";
    // 弹出框
    alert(a);
  </script>

</body>

</html>
```





小结

![image-20260728104013938](./Images/image-20260728104013938.png)



#### 数据类型

虽然JS是弱数据类型的语言，但是JS中也存在数据类型，JS中的数据类型分为 ：<span style="color:red;">原始数据类型</span> 和 <span style="color:red;">引用数据类型（对象）</span>。

原始数据类型（基本数据类型）

原始类型的特点是：**值是不可变的，存储在栈内存中，按值访问**。

| 数据类型  | 描述                                                         |
| --------- | ------------------------------------------------------------ |
| number    | 数字（整数、小数、NaN(Not a Number)）                        |
| string    | 字符串，单双引('...')、双引号("...")、反引号(`...`)皆可，正常使用推荐<span style="color:red;">单引号</span> |
| boolean   | 布尔。true，false                                            |
| null      | 对象为空（这里应该有对象，但现在没有）。 JavaScript 是大小写敏感的，因此 null、Null、NULL是完全不同的<br />*历史遗留 Bug*：`typeof null` 会返回 `"object"`，但这只是 JS 早期的一个 Bug，`null` 本质上依然是原始类型。 |
| undefined | 当声明的变量未初始化时，该变量的默认值是 undefined           |
| Symbol    | 符号（ES6新增）。表示**独一无二**的值，常用于创建对象的唯一属性名，防止属性名冲突。 |
| BigInt    | 大整数（ES2020新增）。用于表示**超过 `Number` 安全范围**（$2^{53} - 1$）的超大整数。数字后面要加 `n`。 |



其中关于对于字符串类型的数据，除了可以使用双引号（"..."）、单引号（'...'）以外，还可以使用反引号 （``）。 而使用反引号引起来的字符串，也称为 **模板字符串**。

- 模板字符串的使用场景：拼接字符串和变量。
- 模板字符串的语法：
  - `...` ：反引号 （英文输入模式下键盘 tab 键上方波浪线 ~ 那个键）
  - 内容拼接时，使用 ${ } 来引用变量

模版字符串示例代码

```html
<script>
  let name = 'Tom';
  let age = 18;
  console.log('大家好, 我是新入职的' + name + ', 今年' + age + '岁了, 请多多关照'); //原始方式 , 手动拼接字符串
  console.log(`大家好, 我是新入职的${name}, 今年${age}岁了, 请多多关照`); //使用模板字符串方式拼接字符串
</script>
```





引用数据类型

引用类型的特点是：**值是可变的数据结构，存储在堆内存中，按引用（内存地址）访问。**

Object（对象）

- Object 不是一种单一的类型，而是一个“大家族”。图片中提到的**数组（Array）**、**函数（Function）**、**日期（Date）**、**正则表达式（RegExp）**，甚至 `null`（表现上），**统统都属于 Object 这个大类**。
- *例子*：`{name: "张三"}`, `[1, 2, 3]`, `function() {}`





- 可以使用`typeof`运算符可以获取数据类型

![image-20260728104442919](./Images/image-20260728104442919.png)

使用typeof运算符验证

| 类型      | `typeof` 检测结果 | 备注                             |
| --------- | ----------------- | -------------------------------- |
| Number    | `"number"`        |                                  |
| String    | `"string"`        |                                  |
| Boolean   | `"boolean"`       |                                  |
| Undefined | `"undefined"`     |                                  |
| Null      | `"object"` ⚠️      | 历史 Bug，但 `null` 仍是原始类型 |
| Symbol    | `"symbol"`        | ES6 新增                         |
| BigInt    | `"bigint"`        | ES2020 新增                      |
| Object    | `"object"`        |                                  |
| Function  | `"function"`      | 函数虽是对象，但 typeof 特殊对待 |
| Array     | `"object"`        | 要判断数组需用 `Array.isArray()` |





#### 函数

**函数（function）**是被设计用来执行特定任务的代码块，方便程序的封装复用。 那我们学习函数，主要就是学习JS中函数的定义及调用的语法。（类似Java中的方法）

定义：JavaScript中的函数通过<span style="color:red;">function</span>关键字进行定义



**具名函数**

因为JavaScript是弱数据类型的语言，所以有如下几点需要注意：

- 形参不需要声明类型，并且JS中不管什么类型都是let去声明，加上也没有意义。
- 返回值也不需要声明类型，直接return即可

![image-20260728113114009](./Images/image-20260728113114009.png)



调用：函数名称（实际参数列表）

![image-20260728113214620](./Images/image-20260728113214620.png)

PS：**由于JS是弱类型语言，形参、返回值都不需要指定类型。在调用函数时，实参个数与形参个数可以不一致，但是建议一致。** 



**匿名函数**

刚才我们定义函数，是为函数指定了一个名字。 那我们也可以不为函数指定名字，那这一类的函数，我们称之为**匿名函数**。

是指一种没有名称的函数，由于它们没有名称，因此无法直接通过函数名来调用，而是通过变量或表达式来调用。

匿名函数定义可以通过两种方式：函数表达式 和 箭头函数。

![image-20260728133536122](./Images/image-20260728133536122.png)

匿名函数定义后，可以通过**变量名**直接调用

![image-20260728133632817](./Images/image-20260728133632817.png)



示例代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS-函数</title>
</head>

<body>


  <script>
    // 具名函数
    /* function add(a, b) {
      return a + b;
    } */

    // 匿名函数
    // 1、函数表达式
    let add = function (a, b) {
      return a + b;
    }

    let result = add(1, 2);
    console.log(result);

    // 2、箭头函数
    let sub = (n1, n2) => {
      return n1 - n2;
    }

    let result2 = sub(100,7);
    console.log(result2);

  </script>
</body>

</html>
```





#### 自定义对象

在 JavaScript 中自定义对象特别简单，其语法格式如下：

```JavaScript
let 对象名 = {
    属性名1: 属性值1,
    属性名2: 属性值2,
    属性名3: 属性值3,
    方法名称: function(形参列表){}
};
```

我们可以通过如下语法调用属性：

```JavaScript
对象名.属性名
```

通过如下语法调用函数：

```JavaScript
对象名.方法名()
```



示例

如定义格式：

![image-20260728160116301](./Images/image-20260728160116301.png)

调用方式

![image-20260728160211085](./Images/image-20260728160211085.png)

示例代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS-自定义对象</title>
</head>

<body>
  <script>
    // 自定义对象
    let user = {
      name: "Tom",
      age: 20,
      gender: '男',
      /* sing: function(){
        alert(this.name + "唱歌")
      } */
      // 自定义对象中可以把方法的冒号和函数function去掉
      sing() {
        alert(this.name + "唱歌")
      }
    };

    // 调用
    console.log(user.name);
    user.sing();

    // 在自定义对象中使用箭头函数
    let user2 = {
      name: "Jerry",
      age: 20,
      gender: '男',
      // 箭头函数，this并不指向当前对象（user2），而是指向当前对象的父级(在这不推荐使用箭头函数)
      sing: () => {
        alert(this.name + "唱歌")
      }
    };

    console.log(user2.name);
    user2.sing();


  </script>
</body>

</html>
```



小结

![image-20260728164522194](./Images/image-20260728164522194.png)



### json

JSON对象：**J**ava**S**cript **O**bject **N**otation，JavaScript对象标记法。

JSON是通过JavaScript标记法书写的文本。

其格式如下：

```JavaScript
{
    "key":value,
    "key":value,
    "key":value
}
```

其中，**key必须使用引号并且是双引号标记，value可以是任意数据类型。**

这里可以看出来JS对象和JSON类似，如下图所示：

![image-20260728165113697](./Images/image-20260728165113697.png)

但他们两本质是完全不一样的东西，JS对象是对象，JSON是字符串。

而由于语法简单，层级结构鲜明，现多用于作为数据载体，在网络中进行数据传输。

****

其中JS对象和JSON字符串可以互相转换

- `JSON.stringify(...)`：作用就是将js对象，转换为json格式的字符串。

- `JSON.parse(...)`：作用就是将json格式的字符串，转为js对象。

![image-20260728171134723](./Images/image-20260728171134723.png)



示例代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS-自定义对象</title>
</head>

<body>
  <!-- JSON JS对象 -->
  <script>
    // JS 对象
    let user = {
      name: "zhangsan",
      age: 23
    };
    
    // JS对象 -> JSON字符串
    alert(JSON.stringify(user));

    // JSON字符串
    let userJson = '{"name": "lisi", "age": 24}';
    alert(JSON.parse(userJson).name);
  </script>
</body>

</html>
```



小结

![image-20260728171906418](./Images/image-20260728171906418.png)





### DOM

#### 概要

DOM：Document Object Model 文档对象模型。也就是 JavaScript 将 HTML 文档的各个组成部分封装为对象。

DOM 其实我们并不陌生，之前在学习 XML 就接触过，只不过 XML 文档中的标签需要我们写代码解析，而 HTML 文档是浏览器解析。封装的对象分为

- Document：整个文档对象
- Element：元素对象
- Attribute：属性对象
- Text：文本对象
- Comment：注释对象

如下图所示：HTML文档内容，封装成一个DOM树

![image-20260728191427033](./Images/image-20260728191427033.png)

JavaScript通过DOM，能够对HTML进行操作：

- 改变 HTML 元素的内容
- 改变 HTML 元素的样式（CSS）
- 对 HTML DOM 事件作出反应
- 添加和删除 HTML 元素



#### 操作

- DOM的核心思想：将网页的内容当做对象来处理，标签的所有属性在该对象上都可以找到，并且修改这个对象的属性，就会自动映射到标签身上。（面向对象）
- document对象
  - 网页中所有内容都封装在document对象中
  - 它提供的属性和方法都是用来访问和操作网页内容的，如：document.write(…)
- DOM操作步骤:
  - 获取DOM元素对象
  - 操作DOM对象的属性或方法 (查阅文档)

- 可以通过如下两种方式来获取DOM元素。
  - 根据CSS选择器来获取DOM元素，获取到匹配到的第一个元素：`document.querySelector(``'``CSS选择器``'``);`
  - 根据CSS选择器来获取DOM元素，获取匹配到的所有元素：`document.querySelectorAll('CSS选择器');`
    - 获取到的所有元素，会封装到一个**NodeList节点集合**中，是一个伪数组（有长度、有索引的数组，但没有如push、pop等数组操作的相关方法）

PS：在早期的JS中，我们也可以通过如下方法获取DOM元素（了解）。

- document.getElementById(...)：根据id属性值获取，返回单个Element对象。
- document.getElementsByTagName(...)：根据标签名称获取，返回Element对象数组。
- document.getElementsByName()：根据name属性值获取，返回Element对象数组。
- document.getElementsByClassName()：根据class属性值获取，返回Element对象数组。

可以通过一个网站来查询：`https://www.w3school.com.cn/`

DOM相关的方法：`https://www.w3school.com.cn/js/js_htmldom_methods.asp`

示例代码

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS-DOM</title> 
</head>
<body>

  <h1 id="title1">11111</h1>
  <h1>22222</h1>
  <h1>33333</h1>

  <script>
    // 通过JS来操作dom对象
    // 1、获取DOM对象，querySelector获取到的是匹配到的第一个元素
    let h1 = document.querySelector("#title1");
    // 2、调用DOM对象中属性或方法
    h1.innerHTML = '修改后的文本内容';

    // 另一种获取DOM对象，querySelectorAll获取到的是匹配到的所有的元素
    // 返回值是一个伪数组
    let hs = document.querySelectorAll("h1");
    // 2、调用DOM对象中属性或者方法
    hs[2].innerHTML = '修改的文本';
  </script>
</body>
</html>
```



小结

![image-20260728194901450](./Images/image-20260728194901450.png)





## 3.JS事件监听

### 事件概要

什么是事件呢？HTML事件是发生在HTML元素上的 “事情”，例如：

- 按钮被点击
- 鼠标移到元素上
- 输入框失去焦点
- 按下键盘按键

而我们可以给这些事件绑定函数，当事件触发时，可以自动的完成对应的功能，这就是事件监听。

****

例如：对于我们所说的百度注册页面，我们给用户名输入框的失去焦点事件绑定函数，当我们用户输入完内容，在标签外点击了鼠标，对于用户名输入框来说，失去焦点，然后执行绑定的函数，函数进行用户名内容的校验等操作。

![](./Images/image651651651.png)

****

JS事件是JS非常重要的一部分，我们需要知道有哪些常用事件，然后我们得学会如何给事件绑定函数。

所以主要围绕2点来学习：①. 事件监听、②. 常用事件

****

事件监听：JavaScript可以再事件触发时，就立即调用一个函数做出响应，也称为<span style="color:red;">事件绑定</span>或<span style="color:red;">注册事件</span>。

​	事件绑定：是 将三部分关联起来 的行为 —— 让 “事件源” 在触发 “事件类型” 时，执行 “要执行的函数“。



### 事件监听语法

JS事件监听的语法: 

```JavaScript
事件源.addEventListener('事件类型', 要执行的函数);
```

在上述的语法中包含了<span style="color:red;">事件监听的三个要素</span>: 

- 事件源: 哪个dom元素触发了事件, 要获取dom元素
- 事件类型: 用什么方式触发, 比如: 鼠标单击 click, 鼠标经过 mouseover
- 要执行的函数: 要做什么事

![image-20260729195757227](./Images/image-20260729195757227.png)

addEventListener相比早期版本的优点：

- 可以给同一个事件源叠加无数的同一事件，它们会按照顺序同时执行，互不干扰
- 随时可以解绑事件：配合`removeEventListener`把事件移除掉
- 拥有更多的特性

早期版本的语法：（了解）

基于属性值来完成事件绑定

```javascript
事件缘.on事件 = function() {...}
```

缺点：使用onclick绑定了两次同一事件，后面会覆盖前面



示例代码

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS事件</title>
</head>
<body>
  
  <input type="button" id="btn1" value="点我一下试试1">
  <input type="button" id="btn2" value="点我一下试试2">

  <script>
    // 给按钮增加点击事件
    // 1、先获取到按钮这个dom元素
    let button1 = document.querySelector("#btn1");
    // 2、再给按钮dom元素添加点击事件
    button1.addEventListener('click', () => {
      console.log("点击了按钮1")
    });

    // 早期版本的添加事件写法：
    let button2 = document.querySelector("#btn2");
    button2.onclick = function() {
      alert('点击了按钮2');
    };
  </script>
</body>
</html>
```



小结

![image-20260729201540804](./Images/image-20260729201540804.png)



### 常见事件

![image-20260729233810223](./Images/image-20260729233810223.png)

上图中四个常用程度从左到右。



示例代码

这里有个新的知识点：模块化JS，与引入普通的JS文件方式有点不同

html

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JS-事件-常见事件</title>
</head>

<body>
    <form action="" style="text-align: center;">
        <input type="text" name="username" id="username">
        <input type="text" name="age" id="age">
        <input id="b1" type="submit" value="提交">
        <input id="b2" type="button" value="单击事件">
    </form>

    <br><br><br>

    <table width="800px" border="1" cellspacing="0" align="center">
        <tr>
            <th>学号</th>
            <th>姓名</th>
            <th>分数</th>
            <th>评语</th>
        </tr>
        <tr align="center">
            <td>001</td>
            <td>张三</td>
            <td>90</td>
            <td>很优秀</td>
        </tr>
        <tr align="center" id="last">
            <td>002</td>
            <td>李四</td>
            <td>92</td>
            <td>优秀</td>
        </tr>
    </table>
    
    <!-- 这里如果在js中使用到了import、export这种模块化JS当中的关键字，那么在引入的时候必须显式声明其类型为module -->
    <script src="./js/eventDemo.js" type="module"></script>
</body>

</html>
```

js

```javascript
// JS中引入另一个JS，类似Java中的导包
import { printLog } from "./utils.js";

//click: 鼠标点击事件
document.querySelector('#b2').addEventListener('click', () => {
  printLog("我被点击了...");
})

//mouseenter: 鼠标移入
document.querySelector('#last').addEventListener('mouseenter', () => {
  printLog("鼠标移入了...");
})

//mouseleave: 鼠标移出
document.querySelector('#last').addEventListener('mouseleave', () => {
  printLog("鼠标移出了...");
})

//keydown: 某个键盘的键被按下
document.querySelector('#username').addEventListener('keydown', () => {
  printLog("键盘被按下了...");
})

//keyup: 某个键盘的键被抬起
document.querySelector('#username').addEventListener('keyup', () => {
  printLog("键盘被抬起了...");
})

//blur: 失去焦点事件
document.querySelector('#age').addEventListener('blur', () => {
  printLog("失去焦点...");
})

//focus: 元素获得焦点
document.querySelector('#age').addEventListener('focus', () => {
  printLog("获得焦点...");
})

//input: 用户输入时触发
document.querySelector('#age').addEventListener('input', () => {
  printLog("用户输入时触发...");
})

//submit: 提交表单事件
document.querySelector('form').addEventListener('submit', () => {
  alert("表单被提交了...");
})
```

js

```javascript
// 如果想要别人使用这个函数，就需要使用export导出这个函数
export function printLog(msg){
  console.log(msg);
};
```



小结

![image-20260730000546174](./Images/image-20260730000546174.png)





# Vue核心包

## 1.概要

Vue（读音 /vjuː /, 类似于 view），是一款用于<span style="color:red;">**构建用户界面**</span>的<span style="color:red;">**渐进式**</span>的JavaScript<span style="color:red;">**框架**</span>（官方网站：`https://cn.vuejs.org`）。

### 构建用户界面

构建用户界面指的是：

​	在Web程序的开发当中，前端程序主要负责将数据以好看的样式呈现，数据是存储和管理在数据库服务器中。

​	前端请求服务器端获取数据，得到JSON格式的数据，这个数据还不能直接展示，用户并不知道这些数据的含义。此时就需要通过前端技术将这些数据渲染展示出来。

​	而Vue就可以将这些原始的数据渲染展示在网页中，转化成用户可以看懂的页面

​	上述在Vue中也称为基于数据渲染出用户看到的界面

****

例如：将下面的JSON数据展示出来

```json
userList: [
    {"id": 1, "name": "谢逊", "image": "1.jpg", "gender": 1, "job": "班主任"},
    {"id": 2, "name": "韦一笑", "image": "2.jpg", "gender": 1, "job": "班主任"}
]
```

而上面的这些原始数据，用户是看不懂的。 而我们开发人员呢，可以使用Vue中提供的操作，将原始数据遍历、解析出来，从而渲染呈现出用户所能看懂的界面，如下所示：

![](./Images/image815315431.png)

这个过程呢，就是基于数据渲染出用户看到的界面，也就是所谓的 构建用户界面。



### 渐进式

渐进式中的渐进呢，字面意思就是 "循序渐进"。

Vue生态中的语法呢是非常多的，比如声明式渲染、组件系统、客户端路由（VueRouter）、状态管理（Vuex、Pinia）、构建工具（Webpack、Vite）等等。(可以按需逐步采用Vue的功能，而不必一次性引入整个技术栈)

![image-20260730102516234](./Images/image-20260730102516234.png)

所谓渐进，指的是我们使用Vue框架呢，我们不需要把所有的组件、语法全部学习完毕才可以使用Vue。 而是，我们学习一点就可以使用一点了，比如：

- 我们学习了声明式渲染，我们就可以使用Vue来构建用户界面了。 
- 我们再学习了组件系统，我们就可以使用Vue中的组件，从而来复用了。
- 我们再学习了路由VueRouter，就可以使用Vue中的中的路由功能了。

也就是说，并不需要全部学习完毕就可以直接使用Vue进行开发，简化操作、提高效率了。 Vue是一个框架，但其实也是一个生态。

那由此呢，也就引出了Vue中两种常见的开发模式：

- 基于Vue提供的<span style="color:red;">核心包(声明式渲染+组件系统)</span>，完成项目局部模块的改造了。
- 基于Vue提供的核心包、插件进行工程化开发，也就是做整站开发。

那上面的这两种Vue的使用形式，我们都会学习，今天我们先来学习第一种方式，就是使用Vue来完成局部模块改造。



### 框架

- Vue是一款用于构建用户界面的渐进式的JavaScript框架。
- 框架：就是一套完整的项目解决方案，用于快速构建项目 。
- 优点：大大提升前端项目的开发效率（简化原生的DOM操作）。
- 缺点：需要理解记忆框架的使用规则。（参照官网）



## 2.快速入门

Vue本质就是基于数据渲染出用户看到的页面（数据驱动视图）

需求：

![image-20260730103417748](./Images/image-20260730103417748.png)

1、准备工作：

- 准备一个html文件，并在其中引入Vue模块 （参考官方文档，复制过来即可）【注意：模块化的js，引入时，需要设置 `type="module"`】
- 创建Vue程序的应用实例，控制视图的元素：`createApp().mount()`
- 准备元素（div），交给Vue控制

这是三步准备工作，是我们使用Vue时，都需要做的，是固定步骤。 这样我们就搭建好了一个基本的Vue的结构了。

![image-20260730104219929](./Images/image-20260730104219929.png)



2、数据驱动视图

- 准备数据。 在创建Vue应用实例的时候，传入了一个js对象，在这个js对象中，我们要定义一个data方法，这个data方法的返回值就是Vue中的数据。
- 通过插值表达式渲染页面。 插值表达式的写法：`{{...}}`

![image-20260730104721497](./Images/image-20260730104721497.png)

示例代码

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vue-快速入门</title>
</head>
<body>
  <!-- 3、准备div元素 -->
  <div id="app">
    <!-- 5、插值表达式渲染页面 -->
    <h1>{{message}}</h1>
  </div>

  <script type="module">
    // 1、引入Vue模块
    import { createApp, ref } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';
    // 2、创建Vue的应用实例
    createApp({
      data() {
        return {
          message : 'Hello Vue!'
        }
      }
      // 4、控制div
    }).mount('#app');
  </script>

</body>
</html>
```



上述入门程序编写时，需要注意这么几点：

- Vue中定义数据，必须通过data方法来定义，data方法返回值是一个对象，在这个对象中定义数据。
- 插值表达式中编写的变量，一定是Vue中定义的数据，如果插值表达式中编写了一个变量，但是在Vue中未定义，将会报错 。
- Vue应用实例接管的区域是 '#app'，超出这个范围，就不受Vue控制了，所以vue的插值表达式，一定写在 `<div id="app">...</div>` 的里面。



小结

![image-20260730111305901](./Images/image-20260730111305901.png)



## 3.常用指令

### Vue指令概述

**指令：**指的是HTML 标签上带有 v- 前缀的特殊属性，不同指令具有不同含义，可以实现不同的功能 。例如：v-if，v-for…

**形式：**

```HTML
<p v-xxx="....">.....</p>
```

**常见指令：**

| 指令                  | 作用                                                |
| --------------------- | --------------------------------------------------- |
| v-for                 | 列表渲染，遍历容器的元素或者对象的属性              |
| v-bind                | 为HTML标签绑定属性值，如设置 href , css样式等       |
| v-if/v-else-if/v-else | 条件性的渲染某元素，判定为true时渲染,否则不渲染     |
| v-show                | 根据条件展示某元素，区别在于切换的是display属性的值 |
| v-model               | 在表单元素上创建双向数据绑定                        |
| v-on                  | 为HTML标签绑定事件                                  |



基于案例学习常用指令

基于如下数据进行Vue渲染展示

```html
data() {
  return {
    empList: [
      { "id": 1,
        "name": "谢逊",
        "image": "https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/4.jpg",
        "gender": 1,
        "job": "1",
        "entrydate": "2023-06-09",
        "updatetime": "2024-09-30T14:59:38"
      },
      {
        "id": 2,
        "name": "韦一笑",
        "image": "https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg",
        "gender": 1,
        "job": "1",
        "entrydate": "2020-05-09",
        "updatetime": "2024-09-01T00:00:00"
      },
      {
        "id": 3,
        "name": "黛绮丝",
        "image": "https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/2.jpg",
        "gender": 2,
        "job": "2",
        "entrydate": "2021-06-01",
        "updatetime": "2024-09-01T00:00:00"
      }
    ]
  }
}
```



### v-for

**作用：**列表渲染，遍历容器的元素或者对象的属性

**语法：**`<tr v-for="(item,index) in items" :key="item.id">{{item}}</tr>`

**参数：**

- items 为遍历的数组
- item 为遍历出来的元素
- index 为索引/下标，从0开始 ；可以省略，省略index语法： `v-for = "item in items"`

**key：**

- 作用：给元素添加的唯一标识，便于vue进行列表项的正确排序复用，提升渲染性能
- 推荐使用id作为key（唯一），不推荐使用index作为key（会变化，不对应）

**注意：遍历的数组，必须在data中定义； 要想让哪个标签循环展示多次，就在哪个标签上使用 v-for 指令。**



### v-bind

作用：动态为HTML标签绑定属性值，如设置href，src，style样式等。

语法：`v-bind:属性名="属性值"` `<img v-bind:src="item.image" width="30px">`

简化：`:属性名="属性值"` `<img :src="item.image" width="30px">`

**注意：v-bind 所绑定的数据，必须在data中定义/或基于data中定义的数据而来。**



### v-if/v-show

解决job展示的问题

![image-20260730142538554](./Images/image-20260730142538554.png)

**作用：**这两类指令，都是用来控制元素的显示与隐藏的

**v-if：**

- 语法：v-if="表达式"，表达式值为 true，显示；false，隐藏
- 原理：<span style="color:red;">基于条件判断，来控制创建或移除元素节点（条件渲染）</span>
  - true才会创建这个元素，否则就不会创建
- 场景：要么显示，要么不显示，不频繁切换的场景
- 其它：可以配合 v-else-if / v-else 进行链式调用条件判断

**注意：v-else-if必须出现在v-if之后，可以出现多个； v-else 必须出现在v-if/v-else-if之后 。** 



**v-show：**

- 语法：v-show="表达式"，表达式值为 true，显示；false，隐藏
- 原理：<span style="color:red;">基于CSS样式display来控制显示与隐藏</span>
  - 无论true/false都会创建这个元素，通过CSS样式来控制显示或隐藏
- 场景：频繁切换显示隐藏的场景



![image-20260730150537881](./Images/image-20260730150537881.png)



小结

![image-20260730150630958](./Images/image-20260730150630958.png)



### v-model

- 作用：在表单元素上使用，**双向数据绑定**。可以方便的 **获取** 或 **设置** 表单项数据 
- 语法：`v-module="变量名"`
- 这里的双向数据绑定，是指 Vue中的数据变化，会影响视图中的数据展示 。 视图中的输入的数据变化，也会影响Vue的数据模型 。

**注意：v-model 中绑定的变量，必须在data中定义。**

****

如果要采集表单的数据

那么首先需要先去定义对应的数据模型(对象)（在创建Vue实例的时候就定义），如下图左

![image-20260730151703348](./Images/image-20260730151703348.png)

### v-on

作用：为html标签绑定事件（添加事件监听）

语法：

- `v-on:事件名="方法名"` 
- 简写为 `@事件名="…"` 
- `<input type="button" value="点我一下试试" v-on:click="handle">`
- `<input type="button" value="点我一下试试" @click="handle">`

这里的handle函数，就需要在Vue应用实例创建的时候创建出来，在methods定义。

![](./Images/image65165186516.png)

小结

![image-20260730160157108](./Images/image-20260730160157108.png)



### 案例实现代码

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <title>Tlias智能学习辅助系统</title>
    <style>
        /* 导航栏样式 */
        .navbar {
            background-color: #b5b3b3;
            /* 灰色背景 */

            display: flex;
            /* flex弹性布局 */
            justify-content: space-between;
            /* 左右对齐 */

            padding: 10px;
            /* 内边距 */
            align-items: center;
            /* 垂直居中 */
        }

        .navbar h1 {
            margin: 0;
            /* 移除默认的上下外边距 */
            font-weight: bold;
            /* 加粗 */
            color: white;
            /* 设置字体为楷体 */
            font-family: "楷体";
        }

        .navbar a {
            color: white;
            /* 链接颜色为白色 */
            text-decoration: none;
            /* 移除下划线 */
        }

        /* 搜索表单样式 */
        .search-form {
            display: flex;
            flex-wrap: nowrap;
            align-items: center;
            gap: 10px;
            /* 控件之间的间距 */
            margin: 20px 0;
        }

        .search-form input[type="text"],
        .search-form select {
            padding: 5px;
            /* 输入框内边距 */
            width: 260px;
            /* 宽度 */
        }

        .search-form button {
            padding: 5px 15px;
            /* 按钮内边距 */
        }

        /* 表格样式 */
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            border: 1px solid #ddd;
            /* 边框 */
            padding: 8px;
            /* 单元格内边距 */
            text-align: center;
            /* 左对齐 */
        }

        th {
            background-color: #f2f2f2;
            font-weight: bold;
        }

        .avatar {
            width: 30px;
            height: 30px;
        }

        /* 页脚样式 */
        .footer {
            background-color: #b5b3b3;
            /* 灰色背景 */
            color: white;
            /* 白色文字 */
            text-align: center;
            /* 居中文本 */
            padding: 10px 0;
            /* 上下内边距 */
            margin-top: 30px;
        }

        #container {
            width: 80%;
            /* 宽度为80% */
            margin: 0 auto;
            /* 水平居中 */
        }
    </style>
</head>

<body>
    <div id="container">
        <!-- 顶部导航栏 -->
        <div class="navbar">
            <h1>Tlias智能学习辅助系统</h1>
            <a href="#">退出登录</a>
        </div>

        <!-- 可以直接在这里展示数据模型，便于查看是否真的获取到表单数据 -->
        {{searchForm}}
        <!-- 搜索表单区域 -->
        <form class="search-form" action="/search" method="post">
            <label for="name">姓名：</label>
            <!-- 这里的name="name"是通过属性绑定，此时已经通过v-model来写了，就可以去掉了，这里保留也不影响 -->
            <input type="text" id="name" name="name" v-model="searchForm.name" placeholder="请输入姓名">

            <label for="gender">性别：</label>
            <select id="gender" name="gender" v-model="searchForm.gender">
                <option value=""></option>
                <option value="1">男</option>
                <option value="2">女</option>
            </select>

            <label for="position">职位：</label>
            <select id="position" name="position" v-model="searchForm.job">
                <option value=""></option>
                <option value="1">班主任</option>
                <option value="2">讲师</option>
                <option value="3">学工主管</option>
                <option value="4">教研主管</option>
                <option value="5">咨询师</option>
            </select>
            <!-- 绑定v-on之后，还需要把type属性改为button -->
            <button type="button" v-on:click="search">查询</button>
            <button type="button" @click="clear">清空</button>
        </form>

        <!-- 表格展示区 -->
        <table>
            <!-- 表头 -->
            <thead>
                <tr>
                    <th>序号</th>
                    <th>姓名</th>
                    <th>性别</th>
                    <th>头像</th>
                    <th>职位</th>
                    <th>入职日期</th>
                    <th>最后操作时间</th>
                    <th>操作</th>
                </tr>
            </thead>

            <!-- 表格主体内容 -->
            <tbody>
                <tr v-for="(e, index) in empList" :key="e.id">
                    <td>{{index+1}}</td>
                    <td>{{e.name}}</td>
                    <!-- 这里如果直接写e.gender，那么就只会展示1和2
                    插值表达式中可以使用三元运算符 -->
                    <td>{{e.gender == 1 ? '男' : '女'}}</td>
                    <!-- 插值表达式不能出现在标签内部，这里就需要用v-bind了 -->
                    <td><img class="avatar" v-bind:src="e.image" v-bind:alt="e.name"></td>
                    <!-- 方式一：通过v-if来展示对应的职位 -->
                    <td>
                        <span v-if="e.job == 1">班主任</span>
                        <span v-else-if="e.job == 2">讲师</span>
                        <span v-else-if="e.job == 3">学工主管</span>
                        <span v-else-if="e.job == 4">教研主管</span>
                        <span v-else-if="e.job == 5">咨询师</span>
                        <span v-else>其他</span>
                    </td>
                    <!-- 方式二：通过v-show来展示对应的职位 -->
                    <!-- <td>
                        <span v-show="e.job == 1">班主任</span>
                        <span v-show="e.job == 2">讲师</span>
                        <span v-show="e.job == 3">学工主管</span>
                        <span v-show="e.job == 4">教研主管</span>
                        <span v-show="e.job == 5">咨询师</span>
                    </td> -->
                    <td>{{e.entrydate}}</td>
                    <td>{{e.updatetime}}</td>
                    <td class="action-buttons">
                        <button type="button">编辑</button>
                        <button type="button">删除</button>
                    </td>
                </tr>
            </tbody>
        </table>

        <!-- 页脚版权区域 -->
        <footer class="footer">
            <p>JavaWeb+AI</p>
            <p>版权所有 Copyright 2006-2024 All Rights Reserved</p>
        </footer>
    </div>


    <script type="module">
        import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js'

        createApp({
            data() {
                return {
                    // searchForm用于封装用户输入的查询条件
                    searchForm: {
                        name: '',
                        gender: '',
                        job: ''
                    },
                    empList: [
                        {
                            "id": 1,
                            "name": "谢逊",
                            "image": "https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/4.jpg",
                            "gender": 1,
                            "job": "1",
                            "entrydate": "2023-06-09",
                            "updatetime": "2024-09-30T14:59:38"
                        },
                        {
                            "id": 2,
                            "name": "韦一笑",
                            "image": "https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/1.jpg",
                            "gender": 1,
                            "job": "1",
                            "entrydate": "2020-05-09",
                            "updatetime": "2024-09-01T00:00:00"
                        },
                        {
                            "id": 3,
                            "name": "黛绮丝",
                            "image": "https://web-framework.oss-cn-hangzhou.aliyuncs.com/2023/2.jpg",
                            "gender": 2,
                            "job": "2",
                            "entrydate": "2021-06-01",
                            "updatetime": "2024-09-01T00:00:00"
                        }
                    ]
                }
            },
            methods: {
                search(){
                    console.log(this.searchForm);
                },
                clear(){
                    // 清空表单项数据
                    // 思路：数据模型和表单通过v-module进行双向数据绑定了，那么此时把searchForm的属性清空就可以了
                    this.searchForm = {name: '', gender: '', job: ''};
                }
            },
        }).mount('#container')
    </script>

</body>

</html>
```





## 4.Vue生命周期

vue的生命周期：指的是vue对象从创建到销毁的过程。

vue的生命周期包含8个阶段：每触发一个生命周期事件，会<span style="color:red;">自动执行</span>一个生命周期方法（这些生命周期方法也被称为钩子方法）。

其完整的生命周期如下图所示：

| 状态          | 阶段周期 |
| ------------- | -------- |
| beforeCreate  | 创建前   |
| created       | 创建后   |
| beforeMount   | 挂载前   |
| mounted       | 挂载完成 |
| beforeUpdate  | 更新前   |
| updated       | 更新后   |
| beforeDestroy | 销毁前   |
| destroyed     | 销毁后   |

下图是 Vue 官网提供的从创建 Vue 到销毁 Vue 对象的整个过程及各个阶段对应的钩子函数：

![](./Images/image654651561.png)

中文版

![](./Images/image61351893213.png)

其中我们需要重点关注的是mounted，其他的我们了解即可。

<span style="color:red;">mounted</span>：挂载完成，Vue初始化成功，HTML页面渲染成功。

<span style="color:red;">**以后我们一般用于页面初始化自动的ajax请求后台数据**</span>。

案例代码（接async,await优化axios请求案例）

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <title>Tlias智能学习辅助系统</title>
    <style>
        /* 导航栏样式 */
        .navbar {
            background-color: #b5b3b3;
            /* 灰色背景 */

            display: flex;
            /* flex弹性布局 */
            justify-content: space-between;
            /* 左右对齐 */

            padding: 10px;
            /* 内边距 */
            align-items: center;
            /* 垂直居中 */
        }

        .navbar h1 {
            margin: 0;
            /* 移除默认的上下外边距 */
            font-weight: bold;
            /* 加粗 */
            color: white;
            /* 设置字体为楷体 */
            font-family: "楷体";
        }

        .navbar a {
            color: white;
            /* 链接颜色为白色 */
            text-decoration: none;
            /* 移除下划线 */
        }

        /* 搜索表单样式 */
        .search-form {
            display: flex;
            flex-wrap: nowrap;
            align-items: center;
            gap: 10px;
            /* 控件之间的间距 */
            margin: 20px 0;
        }

        .search-form input[type="text"],
        .search-form select {
            padding: 5px;
            /* 输入框内边距 */
            width: 260px;
            /* 宽度 */
        }

        .search-form button {
            padding: 5px 15px;
            /* 按钮内边距 */
        }

        /* 表格样式 */
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            border: 1px solid #ddd;
            /* 边框 */
            padding: 8px;
            /* 单元格内边距 */
            text-align: center;
            /* 左对齐 */
        }

        th {
            background-color: #f2f2f2;
            font-weight: bold;
        }

        .avatar {
            width: 30px;
            height: 30px;
        }

        /* 页脚样式 */
        .footer {
            background-color: #b5b3b3;
            /* 灰色背景 */
            color: white;
            /* 白色文字 */
            text-align: center;
            /* 居中文本 */
            padding: 10px 0;
            /* 上下内边距 */
            margin-top: 30px;
        }

        #container {
            width: 80%;
            /* 宽度为80% */
            margin: 0 auto;
            /* 水平居中 */
        }
    </style>
</head>

<body>
    <div id="container">
        <!-- 顶部导航栏 -->
        <div class="navbar">
            <h1>Tlias智能学习辅助系统</h1>
            <a href="#">退出登录</a>
        </div>

        <!-- 可以直接在这里展示数据模型，便于查看是否真的获取到表单数据 -->
        {{searchForm}}
        <!-- 搜索表单区域 -->
        <form class="search-form" action="/search" method="post">
            <label for="name">姓名：</label>
            <!-- 这里的name="name"是通过属性绑定，此时已经通过v-model来写了，就可以去掉了，这里保留也不影响 -->
            <input type="text" id="name" name="name" v-model="searchForm.name" placeholder="请输入姓名">

            <label for="gender">性别：</label>
            <select id="gender" name="gender" v-model="searchForm.gender">
                <option value=""></option>
                <option value="1">男</option>
                <option value="2">女</option>
            </select>

            <label for="position">职位：</label>
            <select id="position" name="position" v-model="searchForm.job">
                <option value=""></option>
                <option value="1">班主任</option>
                <option value="2">讲师</option>
                <option value="3">学工主管</option>
                <option value="4">教研主管</option>
                <option value="5">咨询师</option>
            </select>
            <!-- 绑定v-on之后，还需要把type属性改为button -->
            <button type="button" v-on:click="search">查询</button>
            <button type="button" @click="clear">清空</button>
        </form>

        <!-- 表格展示区 -->
        <table>
            <!-- 表头 -->
            <thead>
                <tr>
                    <th>序号</th>
                    <th>姓名</th>
                    <th>性别</th>
                    <th>头像</th>
                    <th>职位</th>
                    <th>入职日期</th>
                    <th>最后操作时间</th>
                    <th>操作</th>
                </tr>
            </thead>

            <!-- 表格主体内容 -->
            <tbody>
                <tr v-for="(e, index) in empList" :key="e.id">
                    <td>{{index+1}}</td>
                    <td>{{e.name}}</td>
                    <!-- 这里如果直接写e.gender，那么就只会展示1和2
                    插值表达式中可以使用三元运算符 -->
                    <td>{{e.gender == 1 ? '男' : '女'}}</td>
                    <!-- 插值表达式不能出现在标签内部，这里就需要用v-bind了 -->
                    <td><img class="avatar" v-bind:src="e.image" v-bind:alt="e.name"></td>
                    <!-- 方式一：通过v-if来展示对应的职位 -->
                    <td>
                        <span v-if="e.job == 1">班主任</span>
                        <span v-else-if="e.job == 2">讲师</span>
                        <span v-else-if="e.job == 3">学工主管</span>
                        <span v-else-if="e.job == 4">教研主管</span>
                        <span v-else-if="e.job == 5">咨询师</span>
                        <span v-else>其他</span>
                    </td>
                    <!-- 方式二：通过v-show来展示对应的职位 -->
                    <!-- <td>
                        <span v-show="e.job == 1">班主任</span>
                        <span v-show="e.job == 2">讲师</span>
                        <span v-show="e.job == 3">学工主管</span>
                        <span v-show="e.job == 4">教研主管</span>
                        <span v-show="e.job == 5">咨询师</span>
                    </td> -->
                    <td>{{e.entrydate}}</td>
                    <td>{{e.updatetime}}</td>
                    <td class="action-buttons">
                        <button type="button">编辑</button>
                        <button type="button">删除</button>
                    </td>
                </tr>
            </tbody>
        </table>

        <!-- 页脚版权区域 -->
        <footer class="footer">
            <p>JavaWeb+AI</p>
            <p>版权所有 Copyright 2006-2024 All Rights Reserved</p>
        </footer>
    </div>

    <!-- 
        https://web-server.itheima.net/emps/list
	    https://web-server.itheima.net/emps/list?name=xxx&gender=xxx&job=xxx
    -->
    <!-- 导入axios -->
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script type="module">
        import { createApp } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js'

        createApp({
            data() {
                return {
                    // searchForm用于封装用户输入的查询条件
                    searchForm: {
                        name: '',
                        gender: '',
                        job: ''
                    },
                    empList: []
                }
            },
            methods: {
                async search() {
                    // 通过发起axios请求，异步获取数据
                    // 使用async和await关键字来优化axios请求
                    let result = await axios.get(`https://web-server.itheima.net/emps/list?name=${this.searchForm.name}&gender=${this.searchForm.gender}&job=${this.searchForm.job}`)
                    this.empList = result.data.data;
                },
                clear() {
                    // 清空表单项数据
                    // 思路：数据模型和表单通过v-module进行双向数据绑定了，那么此时把searchForm的属性清空就可以了
                    this.searchForm = { name: '', gender: '', job: '' };
                    this.search();
                }
            }, 
            // 钩子函数：mounted
            mounted() {
                // 页面加载完成后，就向服务器端请求数据
                this.search();
            },
        }).mount('#container')
    </script>

</body>
</html>
```



小结

![image-20260730222852505](./Images/image-20260730222852505.png)



# Ajax

## 1.概要

目前案例中的前端数据都是前端写死的，但正常情况下，这些数据应当是从服务器端请求获取的

那么前端如何从后端获取数据？使用Ajax技术

### Ajax介绍

**Ajax:** 全称Asynchronous JavaScript And XML，异步的JavaScript和XML。

其作用有如下2点：

- 与服务器进行数据交换：通过Ajax可以给服务器发送请求，并获取服务器响应的数据。
- 异步交互：可以在**不重新加载整个页面**的情况下，与服务器交换数据并**更新部分网页**的技术，如：搜索联想、用户名是否可用的校验等等。

解释：

- 与服务器进行数据交互

如下图所示前端资源被浏览器解析，但是前端页面上缺少数据，前端可以通过Ajax技术，向后台服务器发起请求，后台服务器接受到前端的请求，从数据库中获取前端需要的资源，然后响应给前端，前端在通过我们学习的vue技术，可以将数据展示到页面上，这样用户就能看到完整的页面了。此处可以对比JavaSE中的网络编程技术来理解。

![](./Images/image6516518.png)

- 异步交互：可以在**不重新加载整个页面**的情况下，与服务器交换数据并**更新部分网页**的技术。

如下图所示，当我们在百度搜索java时，下面的联想数据是通过Ajax请求从后台服务器得到的，在整个过程中，我们的Ajax请求不会导致整个百度页面的重新加载，并且只针对搜索栏这局部模块的数据进行了数据的更新，不会对整个页面的其他地方进行数据的更新，这样就大大提升了页面的加载速度，用户体验高。

![image-20260730162115885](./Images/image-20260730162115885.png)

以加入购物车为例：

🛒 加入购物车

不用 Ajax：

- 点“加入购物车”
- 整页跳转到购物车页面

用 Ajax：

- 点“加入购物车”
- 页面不跳转
- 右上角购物车数量从 2 变成 3
- 弹出一个小提示：「已加入购物车」

****

XML：（英语：E**x**tensible **M**arkup **L**anguage）可扩展标记语言，本质是一种数据格式，可以用来存储复杂的数据结构。



### 同步&异步

针对于上述Ajax的局部刷新功能是因为Ajax请求是异步的，与之对应的有同步请求。

那么异步请求和同步请求的区别是什么？

同步请求：

浏览器页面在发送请求给服务器，在服务器处理请求的过程中，浏览器页面不能做其他的操作。只能等到服务器响应结束后才能，浏览器页面才能继续做其他的操作。 

![image-20260730162532118](./Images/image-20260730162532118.png)

异步请求：

![image-20260730162541469](./Images/image-20260730162541469.png)

浏览器页面发送请求给服务器，在服务器处理请求的过程中，浏览器页面还可以做其他的操作。 





## 2.Axios

使用原生的Ajax请求的代码编写起来还是比较繁琐的，而且可能会存在浏览器兼容性的问题，所以接下来我们学习一门更加简单的发送Ajax请求的技术`Axios`。

- Axios是对原生的AJAX进行封装，简化书写。
- Axios官网是：`https://www.axios-http.cn`



### Axios快速入门

1、引入Axios的js文件

通过JS方式引入

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

官网还有其他方式，可查阅官网

2、使用Axios发送请求，并获取响应结果

![image-20260730165222886](./Images/image-20260730165222886.png)

在使用axios时，在axios之后，输入 thenc 会自动生成成功及失败回调函数结构 。

****

基本使用

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ajax-Axios</title>
</head>

<body>

    <input type="button" value="获取数据GET" id="btnGet">
    <input type="button" value="操作数据POST" id="btnPost">

    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>

        //发送GET请求,https://mock.apifox.cn/m1/3083103-0-default/emps/list
        document.querySelector('#btnGet').addEventListener('click', () => {
            axios({
                url: 'https://mock.apifox.cn/m1/3083103-0-default/emps/list',
                method: 'GET'
            }).then((result) => {
                console.log('resulet.data')
            }).catch((err) => {
                console.log('err')
            });
        })

        //发送POST请求,https://mock.apifox.cn/m1/3083103-0-default/emps/update
        document.querySelector('#btnPost').addEventListener('click', () => {
            axios({
                url: 'https://mock.apifox.cn/m1/3083103-0-default/emps/update',
                method: 'POST'
                // data: 'id=1' // POST请求方式 请求体
            }).then((result) => {
                console.log('resulet.data')
            }).catch((err) => {
                console.log('err')
            });
        })
    </script>
</body>

</html>
```



### 请求方法别名

Axios还针对不同的请求，提供了别名方式的api，

具体格式：`axios.请求方式(url [, data [, config]])`

具体如下：

| 方法                               | 描述           |
| ---------------------------------- | -------------- |
| axios.get(url [, config])          | 发送get请求    |
| axios.delete(url [, config])       | 发送delete请求 |
| axios.post(url [, data[, config]]) | 发送post请求   |
| axios.put(url [, data[, config]])  | 发送put请求    |

****

在入门案例中，就可以进行响应的更改，这种方式也是项目中推荐的使用方式。

get和post请求

![image-20260730171300146](./Images/image-20260730171300146.png)

所以在上述的入门案例中，我们可以将代码修改如下

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ajax-Axios</title>
</head>

<body>

    <input type="button" value="获取数据GET" id="btnGet">
    <input type="button" value="操作数据POST" id="btnPost">

    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
        //发送GET请求,https://mock.apifox.cn/m1/3083103-0-default/emps/list
        document.querySelector('#btnGet').addEventListener('click', () => {
            axios.get('https://mock.apifox.cn/m1/3083103-0-default/emps/list').then((result) => {
                console.log('result.data')
            }).catch((err) => {
                console.log('err')
            });
            console.log('异步消息～～～～～～～')
        })

        //发送POST请求,https://mock.apifox.cn/m1/3083103-0-default/emps/update
        document.querySelector('#btnPost').addEventListener('click', () => {
            axios.post('https://mock.apifox.cn/m1/3083103-0-default/emps/update').then((result) => {
                console.log('result.data')
            }).catch((err) => {
                console.log('err')
            });
        })
    </script>
</body>

</html>
```



### 案例-async,await优化axios请求

需求：从服务器端动态获取数据渲染展示列表

核心代码实现

```html
createApp({
      data() {
          return {
              // searchForm用于封装用户输入的查询条件
              searchForm: {
                  name: '',
                  gender: '',
                  job: ''
              },
              empList: []
          }
      },
      methods: {
          search() {
              // 通过发起axios请求，异步获取数据
              axios.get(`https://web-server.itheima.net/emps/list?name=${this.searchForm.name}&gender=${this.searchForm.gender}&job=${this.searchForm.job}`).then((result) => {
                  this.empList = result.data.data;
              }).catch((err) => {
                  console.log('未查询到数据')
              });
          },
          clear() {
              // 清空表单项数据
              // 思路：数据模型和表单通过v-module进行双向数据绑定了，那么此时把searchForm的属性清空就可以了
              this.searchForm = { name: '', gender: '', job: '' };
              this.search();
          }
      },
  }).mount('#container')
```

从上述代码可以看出：如果使用axios中提供的.then(function(){....}).catch(function(){....})，这种回调函数的写法，会使得代码的可读性和维护性变差。 

而为了解决这个问题，我们可以使用两个关键字，分别是：**async、await**。 

- `async`&`await`
- 可以通过**async、await**可以让异步变为同步操作
- async就是来声明一个<span style="color:red;">异步方法</span>
- await是用来等待<span style="color:red;">异步任务</span>执行
  - await关键字只在async函数内有效，await关键字取代then函数，等待获取到请求成功的结果值

最终代码在《Vue生命周期》章节。





# Vue工程化

## 1.引入

之前学习基础的时候写的案例代码是：

- **不规范**：每次开发都是从零开始，比较麻烦
- **难复用**：多个页面中的组件共用性不好
- **难维护**：js、图片等资源没有规范化的存储目录，没有统一的标准，不方便维护

所以现在企业开发中更加讲究前端工程化方式的开发，主要包括如下4个特点:

![image-20260730225456562](./Images/image-20260730225456562.png)

- 模块化：将js和css等，做成一个个可复用模块
- 组件化：我们将UI组件，css样式，js行为封装成一个个的组件，便于管理
- 规范化：我们提供一套标准的规范的目录接口和编码规范，所有开发人员遵循这套规范
- 自动化：项目的构建，测试，部署全部都是自动完成

这四个点结合在一起也就是Vue的工程化

![image-20260730225601131](./Images/image-20260730225601131.png)

所以对于**前端工程化，说白了，就是在企业级的前端项目开发中，把前端开发所需要的工具、技术、流程、经验进行规范化和标准化**。

从而统一开发规范、提升开发效率，降低开发难度、提高复用等等。



## 2.安装Vue

- 介绍：create-vue是Vue官方提供的最新的脚手架工具，用于快速生成一个工程化的Vue项目。
- create-vue提供了如下功能：
  - 统一的目录结构
  - 本地调试
  - 热部署
  - 单元测试
  - 集成打包上线
- 而要想使用create-vue来创建vue项目，则必须安装依赖环境：NodeJS 

### Node.js

macOS官网安装教程：`https://nodejs.org/zh-cn/download`

建议通过nvm/fnm安装，不要通过pkg安装（会有很多问题，比如权限问题）

参考官网教程即可

```bash
# 下载并安装 nvm：
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# 代替重启 shell
\. "$HOME/.nvm/nvm.sh"

# 下载并安装 Node.js：
nvm install 24

# 验证 Node.js 版本：
node -v # Should print "v24.18.1".

# 验证 npm 版本：
npm -v # Should print "11.16.0".

# 换国内源，加速下载
npm config set registry https://registry.npmmirror.com
```

我的版本

```bash
zy@Mac SoftwareTemp % node -v
v24.18.0
zy@Mac SoftwareTemp % nvm -v
0.40.5
zy@Mac SoftwareTemp % npm -v
11.16.0
zy@Mac SoftwareTemp % 
```



### npm

- **npm：**Node Package Manager，是NodeJS的软件包管理器。

![](./Images/image15195191984.png)

在开发前端项目的过程中，我们需要相关的依赖，就可以直接通过 `npm install xxx` 命令，直接从远程仓库中将依赖直接下载到本地了。

类似Maven



## 3.Vue项目简介

### 项目结构

前置命令

```bash
zy@Mac vue-quickstart % npm create vue@latest
Need to install the following packages:
create-vue@3.23.0
Ok to proceed? (y) y


> npx
> create-vue

┌  Vue.js - The Progressive JavaScript Framework
│
◇  Project name (target directory):
│  vue-project1
│
◇  Use TypeScript?
│  No
│
◇  Select features to include in your project: (↑/↓ to navigate, space to select, a to toggle all, enter to confirm)
│  none
│
◇  Select experimental features to include in your project: (↑/↓ to navigate, space to select, a to toggle all, enter to confirm)
│  none
│
◇  Skip all example code and start with a blank Vue project?
│  No

Scaffolding project in /Users/zy/FrontProject/mine-study-all/vue-quickstart/vue-project1...
│
└  Done. Now run:

   cd vue-project1
   npm install
   npm run dev

| Optional: Initialize Git in your project directory with:

   git init && git add -A && git commit -m "initial commit"

zy@Mac vue-quickstart % cd vue-project1 
zy@Mac vue-project1 % ls
index.html      jsconfig.json   package.json    public          README.md       src             vite.config.js
zy@Mac vue-project1 % npm install

added 127 packages in 39s

35 packages are looking for funding
  run `npm fund` for details
zy@Mac vue-project1 % 
```

得到如下的目录结构

![image-20260731154322365](./Images/image-20260731154322365.png)

![image-20260731154559285](./Images/image-20260731154559285.png)

其中package.json就类似于Maven中的pom文件



### 启动项目

在项目根目录中

- 命令行启动：`npm run dev`

- VSCode启动

![image-20260731160401114](./Images/image-20260731160401114.png)



小结

![image-20260731160430275](./Images/image-20260731160430275.png)







## 4.Vue项目开发流程

通过查看首页index.html可以知道，vue的文件中如下关系：

![](./Images/image64654808.png)

​	我们所创建出的Vue项目，只会有一个HTML文件，该HTML文件就是Vue项目的默认首页，script里面引入了一个js，是src目录下的main.js文件，也是Vue项目中的入口文件。在入口文件中通过import关键字引入了一个函数createApp，用来创建Vue应用实例，创建完应用实例后调用mount方法指定将该应用实例挂载到ID选择器为app的区域中。

该区域此时没有任何内容，欢迎页面中的文字等从哪里来（即最终要在div中呈现什么内容）：创建Vue应用实例时传入了参数App，这个是创建Vue应用实例的时候需要传入的组件，称为根组件，这个App就是import导入的App.vue这个根组件，所有的相关数据都是定义在根组件中。

前面没有根组件时使用自己定义的内嵌组件，在里面按照组件的结构去定义对应的数据模型，方法，钩子函数等，这个称之为内嵌组件。

在Vue项目中，Vue已经自己创建好了一个根组件App.vue，只需要将该根组件引入进来即可。最终在页面中所呈现出来的数据最终都是在App.vue这个根组件中定义的。在main.js中，引入了一个CSS文件，main.css，是一个全局的CSS文件，放在assets目录下，这个CSS文件中就定义了当前页面内容的对齐方式等信息，如果不需要该CSS样式，直接注释掉即可。

****

其中`*.vue`是Vue项目中的组件文件，在Vue项目中也称为单文件组件（[SFC](https://cn.vuejs.org/guide/scaling-up/sfc.html)，Single-File Components）。Vue 的单文件组件会将一个组件的逻辑 (JS)，模板 (HTML) 和样式 (CSS) 封装在同一个文件里（`*.vue`） 。如下图中的App.vue。

![](./Images/image65189153.png)

如果其他地方想使用这个组件，直接通过import导入即可，提高组件的复用性及可维护性

****



案例：修改App.vue文件

```html
<!-- 定义JS，控制模版部分的数据和行为(JS) -->
<script setup>
  // 在vue项目中定义对应的数据模型
  // 1、通过import关键字引入vue的ref函数，该ref函数就是用来定义vue当中的响应式数据的
  import { ref } from "vue";
  // 2、声明一个响应式数据 message
  const message = ref('Hello Vue3');
</script>

<!-- 模版部分，控制的是页面的结构(HTML) -->
<template>
  <h1>{{ message }}</h1>
</template>

<!-- 当前组件的CSS样式 -->
<style scoped>

</style>
```



## 5.API风格(组合式&选项式)

### 组合式&选项式

- Vue的组件有两种不同的风格：**组合式API** 和 **选项式API**

- **组合式API**：是Vue3提供的一种基于函数的组件编写方式，通过使用函数来组织和复用组件的逻辑。它提供了一种更灵活、更可组合的方式来编写组件。代码形式如下：

  - ```html
    <script setup>
    import { ref, onMounted } from 'vue';
    const count = ref(0); //声明响应式变量
    
    function increment(){ //声明函数
       count.value++;
    }
    
    onMounted(() => { //声明钩子函数
      console.log('Vue Mounted....'); 
    })
    </script>
    
    <template>
       <input type="button" @click="increment"> Api Demo1 Count : {{ count }}
    </template>
    
    <style scoped>
       
    </style>
    ```

  - ![image-20260801192247146](./Images/image-20260801192247146.png)

- **选项式API：**可以用包含多个选项的对象来描述组件的逻辑，如：`data`，`methods`，`mounted`等。选项定义的属性都会暴露在函数内部的`this`上，它会指向当前的组件实例。

  - ```html
    <script>
    export default{
       data() {
          return {
             count: 0
          }
       },
       methods: {
          increment: function(){
             this.count++
          }
       },
       mounted() {
          console.log('vue mounted.....');
       }
    }
    </script>
    
    <template>
      <input type="button" @click="increment">Api Demo1 Count :  {{ count }}
    </template>
    
    <style scoped>
    
    </style>
    ```

  - ![image-20260801192046315](./Images/image-20260801192046315.png)



组合式API案例代码 --重难点，需理解

自定义的vue文件

```html
<!-- 一个vue文件最多只有一个setup。
 加了setup则对其有预处理操作，然后就可以直接使用组合式API了 -->
<script setup>
  // 1、引入ref函数
  import {ref, onMounted} from 'vue';
  // 2、声明响应式数据
  const count = ref(0);
  /* 从这里的ref提示可知：它只有一个属性，这个属性是value，value就是这个响应式对象所封装的值
  (alias) ref<number>(value: number): Ref<number, number> (+1 overload)
  import ref

  Takes an inner value and returns a reactive and mutable ref object, which has a single property .value that points to the inner value.

  @param value — The object to wrap in the ref.

  @see — https://vuejs.org/api/reactivity-core.html#ref
  */
  // 3、声明count自增函数
  function increment(){
    // 在组合式API风格中，不能用this，这里的this是undefined
    // 选项式API风格中，则可以使用this
    // 4、由ref提示可知，这里应该用count.value来表示“count”
    count.value++;
  };

  // 5、声明钩子函数：组合式API中需要引入才能使用
  // 选项式API中我们使用的是mounted，组合式API中则均为on开头，那么就是onMounted
  onMounted(() =>{
    console.log('Vue mounted...');
  });
</script>

<template>
  <!-- 模版中如何想要使用某个具体的变量，不需要像JS中.value
    可以直接用变量名即可 
  -->
  <!-- 定义一个按钮，并绑定声明的自增函数 -->
  <button v-on:click="increment">count : {{ count }}</button>
</template>

<!-- 加了scoped就表示仅对当前组件的元素生效 -->
<style scoped>

</style>
```

App.vue，个人理解类似与SpringBoot的启动类

要想使用自定义vue，则就在App.vue中引入即可

```html
<!-- 定义JS，控制模版部分的数据和行为(JS) -->
<script setup>
  // 需要使用ApiDemo.vue，就需要引入
  import ApiDemo from './views/ApiDemo.vue';
</script>

<!-- 模版部分，控制的是页面的结构(HTML) -->
<template>
  <!-- 这里的标签名必须和import上后的名字一致 -->
  <ApiDemo></ApiDemo>
</template>

<!-- 当前组件的CSS样式 -->
<style scoped>

</style>
```



### 如何选择Api风格

官方推荐如下：

如果只是想在某个场景使用vue，那么就选选项式API。

如果计划用Vue构建完整的单页应用，那么就采用组合式API+单文件组件。



### 小结

![image-20260801234632855](./Images/image-20260801234632855.png)



## 6.案例

在Vue项目中，基于组合式API完成用户列表数据渲染。 

要求：在页面加载完毕之后，发送异步请求，加载数据，渲染表格。

最终实现效果：

![image-20260801234833087](./Images/image-20260801234833087.png)



实现代码

在App.vue中引入下面vue文件即可

```html
<script setup>
  // 1、引入ref函数
  import { ref, onMounted } from "vue";
  import axios from "axios";
  // 2、声明响应式数据
  const name = ref('');
  const gender = ref('');
  const job = ref('');
  const userList = ref([]);
  // 3、声明函数
  const search = async () => {
    // 基于axios发送异步请求加载数据
    const result = await axios.get(`https://web-server.itheima.net/emps/list?name=${name.value}&gender=${gender.value}&job=${job.value}`);
    userList.value = result.data.data;
  };
  // 4、优化体验，加载页面即做一次查询，免得列表空数据
  onMounted(() => {
    search();
  });
</script>

<template>
  <div id="center">
    姓名: <input type="text" name="name" v-model="name">

    性别:
    <select name="gender" v-model="gender">
      <option value="1">男</option>
      <option value="2">女</option>
    </select>

    职位:
    <select name="job" v-model="job">
      <option value="1">班主任</option>
      <option value="2">讲师</option>
      <option value="3">其他</option>
    </select>

    <input class="btn" type="button" value="查询" @click="search">
  </div>
  
  <table>
    <tr>
      <th>序号</th>
      <th>姓名</th>
      <th>头像</th>
      <th>性别</th>
      <th>职位</th>
      <th>入职时间</th>
      <th>更新时间</th>
    </tr>

    <!-- v-for 用于列表循环渲染元素 -->
    <tr v-for="(user, index) in userList" :key="user.id">
      <td>{{index + 1}}</td>
      <td>{{user.name}}</td>
      <td> <img :src="user.image"> </td>
      <td>
        <span v-if="user.gender == 1">男</span>
        <span v-else-if="user.gender == 2">女</span>
        <span v-else>其他</span>
      </td>
      <td>
        <span v-if="user.job == 1">班主任</span>
        <span v-else-if="user.job == 2">讲师</span>
        <span v-else-if="user.job == 3">学工主管</span>
        <span v-else-if="user.job == 4">教研主管</span>
        <span v-else-if="user.job == 5">咨询师</span>
        <span v-else>其他</span>
      </td>
      <td>{{user.entrydate}}</td>
      <td>{{user.updatetime}}</td>
    </tr>
  </table>
</template>

<style scoped>
  table,th,td {
    border: 1px solid #000;
    border-collapse: collapse;
    line-height: 50px;
    text-align: center;
  }

  #center,table {
    width: 60%;
    margin: auto;
  }

  #center {
    margin-bottom: 20px;
  }

  img {
    width: 50px;
  }

  input,select {
    width: 17%;
    padding: 10px;
    margin-right: 30px;
    border: 1px solid #ccc;
    border-radius: 4px;
  }

  .btn {
    background-color: #ccc;
  }
</style>
```



小结

![image-20260802002710997](./Images/image-20260802002710997.png)



# ElementPlus组件库

## 1.介绍

Element：是饿了么公司前端开发团队提供的一套基于 Vue3 的网站组件库，用于快速构建网页。

Element 提供了很多组件（组成网页的部件）供我们使用。例如 超链接、按钮、图片、表格等等。

官方网站：`https://element-plus.org/zh-CN/#/zh-CN`

****

使用ElementPlus组件库的原因：

​	ElementUI提供了各式各样好看的按钮，如下图右侧：

![image-20260802103028760](./Images/image-20260802103028760.png)

学习了ElementPlus就可以不用写很多的CSS代码，也能制作出精美的网页了。

****

ElementPlus的学习方式和之前的学习方式不太一样，对于ElementPlus，我们作为一个后台开发者，只需要<span style="color:green;">**学会如何从 ElementPlus 的官网拷贝组件到我们自己的页面中，并且做一些修改即可**</span>。



## 2.快速入门

一：准备工作

1、创建vue项目

`npm create vue@latest`

2、参照官方文档，安装ElementPlus组件库

​	在当前工程的目录下：`npm install element-plus --save`

​	--save表示当前所安装的依赖库会保持在package.json中

```json
{
  "name": "vue-project2",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "element-plus": "^2.14.3",
    "vue": "^3.5.40"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^6.0.8",
    "vite": "^8.1.5",
    "vite-plugin-vue-devtools": "^8.1.5"
  },
  "engines": {
    "node": "^22.18.0 || >=24.12.0"
  }
}
```

可以看到element-plus的版本为2.14.3

3、main.js中引入Element Plus组件库（参照官方文档）

```js
// import './assets/main.css'

import { createApp } from 'vue'
// 1、引入Element Plus组件库
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

import App from './App.vue'

// 2、引入之后，还需要use Element Plus组件库
createApp(App).use(ElementPlus).mount('#app')
```



这是三步准备工作，使用ElementPlus时，都需要做的，是固定步骤。 （一个项目只需要操作一次）



快速入门需求：

​	基于Element官方文档，制作组件（复制组件代码，调整）

并需要引入App.vue

```html
<script setup>

</script>

<template>
  
  <div class="button-row">
    <!-- el-button标签是通过type属性值，来控制按钮的颜色 -->
    <el-button>Default</el-button>
    <el-button type="primary">Primary</el-button>
    <el-button type="success">Success</el-button>
    <el-button type="info">Info</el-button>
    <el-button type="warning">Warning</el-button>
    <el-button type="danger">Danger</el-button>
  </div>

  <div class="button-row">
    <!-- 相比上方的按钮，加了Plain，能比上方的按钮颜色稍微淡一些 -->
    <el-button plain>Plain</el-button>
    <el-button type="primary" plain>Primary</el-button>
    <el-button type="success" plain>Success</el-button>
    <el-button type="info" plain>Info</el-button>
    <el-button type="warning" plain>Warning</el-button>
    <el-button type="danger" plain>Danger</el-button>
  </div>
  
</template>

<style scoped>
  
  .button-row {
    margin-bottom: 10px;
  }

</style>
```





## 3.常见组件

### 表格组件

用于展示多条结构类似的数据， 可对数据进行排序、筛选、对比或其他自定义操作。

基础的表格展示用法：

​	当 `el-table` 元素中注入 `data` 对象数组后，在 `el-table-column` 中用 `prop` 属性来对应对象中的键名即可填入数据，用 `label` 属性来定义表格的列名。 可以使用 `width` 属性来定义列宽。

默认情况下，Table 组件是不具有竖直方向的边框的， 如果需要，可以使用 `border` 属性，把该属性设置为 `true` 即可启用。

```html
<!-- 表格组件 -->
<div class="ep">
  <el-table :data="tableData" border style="width: 100%">
    <!-- 每个el-table-column就是一列 -->
    <!-- prop就是property，这里指定就是当前这一列要展示的是哪个字段值 -->
    <!-- label：就是表头显示的文字 -->
    <el-table-column prop="date" label="Date" width="180" align="center"/>
    <el-table-column prop="name" label="Name" width="180" />
    <el-table-column prop="address" label="Address" />
  </el-table>
</div>
```

> 这里提一嘴：案例是写死的宽度，正常情况下肯定不能全部写死。而是部份固定，其余弹性（使用min-width属性）
>
> ​	数字序号、按钮操作 → 固定 width；文字名称、时间文本 → 弹性 min-width；至少留一列弹性列去"吃"剩余空间。

具体表格组件的属性值，官方也有介绍，链接：`https://element-plus.org/zh-CN/component/table#table-api`



小结

![image-20260802114842899](./Images/image-20260802114842899.png)



### 分页条组件

基础分页组件：

​	设置`layout`，表示需要显示的内容，用逗号分隔，布局元素会依次显示。 分页元素包括：`prev`（跳转到上一页的按钮）、`next`（跳转到下一页的按钮）、`pager`（页码列表）、`jumper`（跳转输入框）、`total`（总条目数）、`sizes`（用于设置每页条数的选择器）以及 `->`（该符号之后的所有元素将被靠右对齐）。

扩展：使用了 `size-change` 和 `current-change` 事件来处理页码大小和当前页变动时候触发的事件。 `page-sizes`接受一个整数类型的数组，数组元素为展示的选择每页显示个数的选项，`[100, 200, 300, 400]` 表示四个选项，每页显示 100 个，200 个，300 个或者 400 个。

```html
<script setup>
  // 分页
  import { ref } from 'vue'
  // 当前页面
  const currentPage4 = ref(1)
  // 每页的记录数
  const pageSize4 = ref(100)
  // 总记录数
  const total = ref(400)
  const size = ref('default')
  // 是否有背景色
  const background = ref(true)
  const disabled = ref(false)
  // 每页展示数目变化时触发该函数
  const handleSizeChange = (val) => {
    console.log(`每页展示：${val}条`)
  }
  // 当前页面变化时触发该函数
  const handleCurrentChange = (val) => {
    console.log(`当前页码：${val}`)
  }
</script>

<template>
	<!-- 分页条 -->
  <div class="ep">
    <el-pagination
      v-model:current-page="currentPage4"
      v-model:page-size="pageSize4"
      :page-sizes="[10, 20, 30, 40]"
      :size="size"
      :disabled="disabled"
      :background="background"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total"
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
    />
  </div>
</template>
```





### 对话框组件

在保留当前页面状态的情况下，告知用户并承载相关操作。

基础用法：Dialog 弹出一个对话框，适合需要定制性更大的场景。

​	需要设置 `model-value / v-model` 属性，它接收 `Boolean`，当为 `true` 时显示 Dialog。 Dialog 分为两个部分：`body` 和 `footer`，`footer` 需要具名为 `footer` 的 `slot`。 `title` 属性用于定义标题，它是可选的，默认值为空。 最后，本例还展示了 `before-close` 的用法。

自定义内容：

​	对话框的内容可以是任何东西，甚至是一个表格或表单。 此示例显示如何在 Dialog 中使用 Element Plus 的表格和表单。

```html
<script>
  // 对话框
  const dialogTableVisible = ref(false)
</script>

<template>
  <!-- 提示框 -->
  <div class="ep">
    <el-button plain @click="dialogTableVisible = true">
      打开dialog对话框
    </el-button>

    <el-dialog v-model="dialogTableVisible" title="对话框的标题" width="800">
    <el-table :data="tableData">
      <el-table-column property="date" label="Date" width="150" />
      <el-table-column property="name" label="Name" width="200" />
      <el-table-column property="address" label="Address" />
    </el-table>
  </el-dialog>
  </div>
</template>
```



小结

![image-20260802142533191](./Images/image-20260802142533191.png)



### 表单组件

​	表单包含 `input`、`radio`、`select`、`checkbox` 等需要用户输入的组件。 使用表单可以收集、验证和提交数据。

行内表单：

​	当垂直方向空间受限且表单较简单时，可以在一行内放置表单。

​	通过设置 `inline` 属性为 `true` 可以让表单域变为行内的表单域。

```html
<script>
  // 行内表单
  const user = reactive({
    name: '',
    gender: '',
    birthday: '',
  })

  const onSubmit = () => {
    // 如果用ref函数，那么就需要user.vlue
    // 但是用reactive则直接使用user即可
    console.log(user)
  }
</script>

<template>
  <!-- 行内表单 -->
  <div class="ep">
    <el-form :inline="true" :model="user" class="demo-form-inline">
      <!-- label控制的就是表单项的名字 -->
      <el-form-item label="姓名">
        <el-input v-model="user.name" placeholder="请输入姓名" clearable />
      </el-form-item>

      <el-form-item label="性别">
        <el-select
          v-model="user.gender"
          placeholder="请选择"
          clearable
        >
          <!-- label是在前端显示的值，value是与后端交互时的数据 -->
          <el-option label="男" value="1" />
          <el-option label="女" value="2" />
        </el-select>
      </el-form-item>

      <el-form-item label="生日">
        <el-date-picker
          v-model="user.birthday"
          type="date"
          placeholder="请选择"
          clearable
          value-format="YYYY-MM-DD"
        />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="onSubmit">Query</el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<style scoped>
  
  .ep {
    margin-bottom: 10px;
  }

  .demo-form-inline .el-input {
    --el-input-width: 220px;
  }

  .demo-form-inline .el-select {
    --el-select-width: 220px;
  }

</style>
```



小结

![image-20260802145109724](./Images/image-20260802145109724.png)



### 布局组件

用于布局的容器组件，方便快速搭建页面的基本结构：

`<el-container>`：外层容器。 当子元素中包含 `<el-header>` 或 `<el-footer>` 时，全部子元素会垂直上下排列， 否则会水平左右排列。

`<el-header>`：顶栏容器。

`<el-aside>`：侧边栏容器。

`<el-main>`：主要区域容器。

`<el-footer>`：底栏容器。



以上组件采用了 flex 布局，使用前请确定目标浏览器是否兼容。 此外， `<el-container>`的直接子元素必须是后四个组件中的一个或多个。 后四个组件的父元素必须是一个 `<el-container>`。

```html
<!-- 布局容器 -->
<div class="common-layout">
  <el-container>
    <el-header>Header</el-header>
    <el-container>
      <el-aside width="200px">Aside</el-aside>
      <el-container>
        <el-main>Main</el-main>
        <el-footer>Footer</el-footer>
      </el-container>
    </el-container>
  </el-container>
</div>
```





### Layout布局

​	通过基础的 24 分栏，迅速简便地创建布局。

组件默认使用 Flex 布局，不需要手动设置 `type="flex"`。

​	请注意父容器避免使用 `inline` 相关样式，会导致组件宽度不能撑满。

​	列的基本单位为1，最多24个，最少0个。

解读：

1、将一行分为24等份，通过span属性设置。如设置span=24，那就是一行一个组件；span=12，那就是一行两个组件

2、el-row就是表示一行

3、el-col就是表示一行当中的一列

```html
<template>
  <el-row>
    <el-col :span="24">
      <div class="grid-content ep-bg-purple-dark" />
    </el-col>
  </el-row>
  <el-row>
    <el-col :span="12">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="12">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
  </el-row>
  <el-row>
    <el-col :span="8">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="8">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
    <el-col :span="8">
      <div class="grid-content ep-bg-purple" />
    </el-col>
  </el-row>
  <el-row>
    <el-col :span="6">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="6">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
    <el-col :span="6">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="6">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
  </el-row>
  <el-row>
    <el-col :span="4">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="4">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
    <el-col :span="4">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="4">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
    <el-col :span="4">
      <div class="grid-content ep-bg-purple" />
    </el-col>
    <el-col :span="4">
      <div class="grid-content ep-bg-purple-light" />
    </el-col>
  </el-row>
</template>

<style>
.el-row {
  margin-bottom: 20px;
}

.el-row:last-child {
  margin-bottom: 0;
}

.el-col {
  border-radius: 4px;
}

.grid-content {
  border-radius: 4px;
  min-height: 36px;
}
</style>
```





## 4.案例

需求：基于ElementPlus组件库制作如下页面，并异步获取数据，完成页面展示。

![image-20260802145913542](./Images/image-20260802145913542.png)



实现代码

```html
<script setup>
  import { ref, onMounted } from 'vue';
  import axios from 'axios';
  // 行内表单
  const emp = ref({
    name: '',
    gender: '',
    job: ''
  })

  const onSearch = async () => {
    // 使用 params 传参，Axios 会自动处理 undefined，并且自动拼接 ? 和 &
    const result = await axios.get('https://web-server.itheima.net/emps/list', {
      params: {
        name: emp.value.name,
        gender: emp.value.gender,
        job: emp.value.job
      }
    });
    tableData.value = result.data.data;
  }

  const onClear = () => {
    emp.value = {
    name: '',
    gender: '',
    job: '',
  }
  onSearch()
  }

  // 表格数据
  const tableData = ref([])

  onMounted(() => {
    onSearch();
  })

</script>

<template>
  
  <div id="container">
    <!-- 行内表单 -->
    <el-form :inline="true" :model="emp" class="demo-form-inline">
      <!-- label控制的就是表单项的名字 -->
      <el-form-item label="姓名">
        <el-input v-model="emp.name" placeholder="请输入姓名" clearable />
      </el-form-item>

      <el-form-item label="性别">
        <el-select
          v-model="emp.gender"
          placeholder="请选择"
          clearable
        >
          <!-- label是在前端显示的值，value是与后端交互时的数据 -->
          <el-option label="男" value="1" />
          <el-option label="女" value="2" />
        </el-select>
      </el-form-item>

      <el-form-item label="职位">
        <el-select
          v-model="emp.job"
          placeholder="请选择"
          clearable
        >
          <!-- label是在前端显示的值，value是与后端交互时的数据 -->
          <el-option label="班主任" value="1" />
          <el-option label="讲师" value="2" />
          <el-option label="学工主管" value="3" />
          <el-option label="教研主管" value="4" />
          <el-option label="咨询师" value="5" />
        </el-select>
      </el-form-item>

      <el-form-item>
        <el-button type="primary" @click="onSearch">查询</el-button>
        <el-button type="info" @click="onClear">清空</el-button>
      </el-form-item>

    </el-form>


    <!-- 表格组件 -->
    <el-table :data="tableData" border style="width: 100%">
      <el-table-column prop="id" label="ID" width="180" align="center"/>
      <el-table-column prop="name" label="姓名" width="180" align="center"/>
      <el-table-column prop="image" label="头像" width="180" align="center">
        <template #default="scope">
          <img v-bind:src="scope.row.image" height="40px">
        </template>
      </el-table-column>
      <el-table-column prop="gender" label="性别" width="180" align="center">
        <template #default="scope">
          {{ scope.row.gender == 1 ? '男' : '女' }}
        </template>
      </el-table-column>
      <el-table-column prop="job" label="职位" width="180" align="center">
        <template #default="scope">
          <span v-if="scope.row.job == 1">班主任</span>
          <span v-else-if="scope.row.job == 2">讲师</span>
          <span v-else-if="scope.row.job == 3">学工主管</span>
          <span v-else-if="scope.row.job == 4">教研主管</span>
          <span v-else-if="scope.row.job == 5">咨询师</span>
          <span v-else>其他</span>
        </template>
      </el-table-column>
      <el-table-column prop="entrydate" label="入职日期" width="180" align="center"/>
      <el-table-column prop="updatetime" label="更新时间" align="center"/>
    </el-table>
  </div>
</template>

<style scoped>
  #container{
    width: 90%;
    margin-left: 5%;
    margin-right: 5%;
  }

  .demo-form-inline .el-input {
    --el-input-width: 220px;
  }

  .demo-form-inline .el-select {
    --el-select-width: 220px;
  }
</style>
```









# Tlias前端



## 1.动态菜单-Vue Router

### 概要

- Vue Router：Vue的官方路由。 为Vue提供富有表现力、可配置的、方便的路由。
  - 官方网站：`https://router.vuejs.org/zh/guide/`
- Vue中的路由，主要定义的是路径与组件之间的对应关系。

****

VueRouter主要由以下三个部份组成：

![image-20260803114829309](./Images/image-20260803114829309.png)

- `VueRouter`：路由器类，根据路由请求在路由视图中动态渲染选中的组件
- `<router-link>`：请求链接组件，浏览器会解析成<a>
- `<router-view>`：动态视图组件，用来渲染展示与路由路径对应的组件



### 安装与配置

安装很简单，只需要在创建vue项目的时候，选择需要Router就可以了。

![image-20260803114945840](./Images/image-20260803114945840.png)

****

配置：

一：**在`views/layout/index.vue`中，调整代码，具体调整位置如下：** 

- 在左侧菜单栏的 `<el-menu>` 标签上添加 `router` 属性，这会让 Element Plus 的 `<el-menu>` 组件自动根据路由来激活对应的菜单项。
- 使用 `<router-view>` 组件来渲染根据路由动态变化的内容。
- 确保每个 `<el-menu-item>` 的 `index` 属性值与你想要导航到的路径相匹配。

用`router-link标签`将首页标签包裹起来就可以了。

```html
<!-- 首页菜单 -->
<router-link to="/index">
  <el-menu-item index="/index">
    <el-icon><Promotion /></el-icon> 首页
  </el-menu-item>
</router-link>
```



二、那么后续给所有的标签都套上router-link标签就可以了，但实际上不需要那么复杂。

使用了ElementPlus组件库的`<el-menu>`标签，还需要实现路由链接的效果，不需要那么繁琐。

通过查看Menu菜单-菜单API的官方文档可知：

![image-20260803124102244](./Images/image-20260803124102244.png)



只需要在菜单标签中，设置router属性为true就可以了。

而`<el-menu router="true">`可以简写为`<el-menu router>`

这样就能激活，以index的属性值作为路径进行路由跳转

```html
<!-- 左侧菜单栏 -->
<el-menu router>
  <!-- 首页菜单 -->
  <el-menu-item index="/index">
    <el-icon><Promotion /></el-icon> 首页
  </el-menu-item>


  <!-- 班级管理菜单 -->
  <el-sub-menu index="/manage">
    <template #title>
      <el-icon><Menu /></el-icon> 班级学员管理
    </template>
    <el-menu-item index="/clazz">
      <el-icon><HomeFilled /></el-icon>班级管理
    </el-menu-item>
    <el-menu-item index="/stu">
      <el-icon><UserFilled /></el-icon>学员管理
    </el-menu-item>
  </el-sub-menu>

  ...

</el-menu>

<!-- 右侧核心展示区域：路由展示组件<router-view></router-view> -->
<el-main>
  <router-view></router-view>
</el-main>
```



第二步：继续配置路径与组件之间的对应关系

找到`router/index.js`文件，在其重配置请求路径与组件之间的关系

```js
import { createRouter, createWebHistory } from 'vue-router'

import IndexView from '@/views/index/index.vue'
import ClazzView from '@/views/clazz/index.vue'
import DeptView from '@/views/dept/index.vue'
import EmpView from '@/views/emp/index.vue'
import LogView from '@/views/log/index.vue'
import StuView from '@/views/stu/index.vue'
import EmpReportView from '@/views/report/emp/index.vue'
import StuReportView from '@/views/report/stu/index.vue'
import LayoutView from '@/views/layout/index.vue'
import LoginView from '@/views/login/index.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
      {path: 'index', name: 'index', component: IndexView},
      {path: 'clazz', name: 'clazz', component: ClazzView},
      {path: 'stu', name: 'stu', component: StuView},
      {path: 'dept', name: 'dept', component: DeptView},
      {path: 'emp', name: 'emp', component: EmpView},
      {path: 'log', name: 'log', component: LogView},
      {path: 'empReport', name: 'empReport', component: EmpReportView},
      {path: 'stuReport', name: 'stuReport', component: StuReportView},
    	{path: '/login', name: 'login', component: LoginView}
  ]
})

export default router
```



小结

![image-20260803153250771](./Images/image-20260803153250771.png)





### 嵌套路由

上述代码，还存在一些问题。登录页面在App.vue使用了动态视图组件后能够正常访问

但是会导致其他页面跳过layout组件，直接访问页面

官方文档：

![image-20260803155412206](./Images/image-20260803155412206.png)

这就符合当前tlias项目，需要先访问到layout组件，再访问页面组件的效果



```js
import { createRouter, createWebHistory } from 'vue-router'

import IndexView from '@/views/index/index.vue'
import ClazzView from '@/views/clazz/index.vue'
import DeptView from '@/views/dept/index.vue'
import EmpView from '@/views/emp/index.vue'
import LogView from '@/views/log/index.vue'
import StuView from '@/views/stu/index.vue'
import EmpReportView from '@/views/report/emp/index.vue'
import StuReportView from '@/views/report/stu/index.vue'
import LayoutView from '@/views/layout/index.vue'
import LoginView from '@/views/login/index.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
     path: '/', 
     name: '',
     component: LayoutView,
     redirect: '/index', //重定向：如果访问的就是根路径，那么就会重定向到这个路径（IndexView也就是首页）
     children: [
      {path: 'index', name: 'index', component: IndexView},
      {path: 'clazz', name: 'clazz', component: ClazzView},
      {path: 'stu', name: 'stu', component: StuView},
      {path: 'dept', name: 'dept', component: DeptView},
      {path: 'emp', name: 'emp', component: EmpView},
      {path: 'log', name: 'log', component: LogView},
      {path: 'empReport', name: 'empReport', component: EmpReportView},
      {path: 'stuReport', name: 'stuReport', component: StuReportView},
     ]
    },
    {path: '/login', name: 'login', component: LoginView}
  ]
})

export default router
```



### 小结

具体的访问执行流程如下：以访问员工管理为例

![image-20260803160132006](./Images/image-20260803160132006.png)

1. 当点击左侧菜单栏的员工管理菜单时，最终地址栏会访问路径 `/emp `。
2. 此时VueRouter，会自动的到所配置的路由表（`router/index.js`）中，查找与该路径对应的组件，并展示在路由展示组件`<router-view>` 对应的位置中。





## 2.部门管理

### 列表查询-加载数据

使用el-table以及el-table-column标签

```html
<script>
  import { ref, onMounted } from 'vue';
  import { queryAllApi, addApi, queryByIdApi, updateApi, deleteByIdApi } from '@/api/dept';
  import { ElMessage, ElMessageBox } from 'element-plus';

  //钩子函数
  onMounted(() => {
    search();
  })

  //查询
  const deptList = ref([])
  const search = async () => {
    const result = await queryAllApi();
    if (result.code) {
      deptList.value = result.data;
    }
  }
  
</script>
<template>
  <h1>部门管理</h1>
  <div class="container">
    <el-button type="primary" @click="addDept"> + 新增部门</el-button>
  </div>

  <!-- 表格 -->
  <div class="container">
    <el-table :data="deptList" border style="width: 100%">
      <!-- 序号：内容就是几位数字，固定且窄 -->
      <el-table-column type="index" label="序号" width="70" align="center" />
      <!-- 部门名称：弹性列，用 min-width，宽屏时自动撑大 -->
      <el-table-column prop="name" label="部门名称" min-width="150" align="center" />
      <!-- 最后操作时间：弹性列，用 min-width -->
      <el-table-column prop="updateTime" label="最后操作时间" min-width="180" align="center" />
      <!-- 操作：按钮数量固定，固定宽度，不再让它吞掉剩余空间 -->
      <el-table-column label="操作" width="180" align="center">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)">
            <el-icon><EditPen /></el-icon> 编辑
          </el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)">
            <el-icon><Delete /></el-icon> 删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
  
</template>
```

但目前前端数据是写死的，正常来说应当是请求后端获取数据

- 在前后端分离开发模式中，前后端是并行开发，前端如何进行接口请求测试？
  - Mock.js来生成测试的假数据
  - 基于Apifox提供的Mock服务进行测试

![image-20260803173059501](./Images/image-20260803173059501.png)

****

#### 优化axios请求

还需要对程序进行优化

1). 为了解决上述问题，我们在前端项目开发时，通常会定义一个请求处理的工具类  - `src/utils/request.js` 。 

在这个工具类中，对axios进行了封装。

```js
import axios from 'axios'

//创建axios实例对象
const request = axios.create({
  // baseURL: '/api',
  baseURL: 'https://apifoxmock.com/m1/3128855-1224313-default',
  timeout: 600000
})

//axios的响应 response 拦截器
request.interceptors.response.use(
  (response) => { //成功回调
    return response.data
  },
  (error) => { //失败回调
    return Promise.reject(error)
  } 
)

export default request
```

2). 而与服务端进行异步交互的逻辑，通常会按模块封装在一个单独的API中，如：`src/api/dept.js`

​	api文件下就是前后端交互的桥梁

```js
import request from "@/utils/request";

//查询全部部门数据
export const queryAllApi = () =>  request.get('/depts');

//新增
export const addApi = (dept) =>  request.post('/depts', dept);

//根据ID查询
export const queryByIdApi = (id) =>  request.get(`/depts/${id}`);

//修改
export const updateApi = (dept) =>  request.put('/depts', dept);

//删除
export const deleteByIdApi = (id) =>  request.delete(`/depts?id=${id}`);
```

3). 最后再引入api这个js文件即可

```vue
<script setup>
  import { ref, onMounted } from 'vue';
  import { queryAllApi, addApi, queryByIdApi, updateApi, deleteByIdApi } from '@/api/dept';
  
  //钩子函数
  onMounted(() => {
    search();
  })

  //查询
  const deptList = ref([])
  const search = async () => {
    const result = await queryAllApi();
    // const result = await axios.get(`http://127.0.0.1:4523/m1/8667929-8450613-default/depts`);
    /* 
      if需要一个布尔值
      JS隐式类型转换：在js中，其他类型是可以转换为布尔值的
        数字类型：0会转化为false，其他数字则为true
        字符串类型： ''会转化为false，其他都是true
        null、undefined都是false
    */
    if (result.code) {
      deptList.value = result.data;
    }
  }
</script>
```



##### 扩展知识点：JS隐式转换

**JS 的** `if` **里可以放“任何值”（真值 / 假值）**

在 Java 里，`if` 的括号里**必须是 boolean**，写 `if (list)` 直接编译报错。
但在 JS 里，`if` 里可以放任何类型的值，JS 会自动把它当成布尔值来看。规则很简单：

**整个 JS 世界只有下面这几个值是“假值（falsy）”：**

| 假值        | 说明     |
| :---------- | :------- |
| `false`     | 布尔假   |
| `0`         | 数字零   |
| `''`        | 空字符串 |
| `null`      | 空对象   |
| `undefined` | 未定义   |
| `NaN`       | 非数字   |

**除了上面这几个，其余所有值全是“真值（truthy）”** —— 包括 `true`、`1`、`'abc'`，以及两个反直觉的家伙：

- `[]` **空数组是真值！** ⚠️
- `{}` 空对象也是真值！⚠️

> 这一点和 Python 不同（Python 里空列表是假值），Java 里则根本没有这个概念。请务必记住：**JS 里空数组 `[]` 是“真”的**。





#### 优化axios的请求地址

程序优化完后，可以发现baseURL的地址是写死的。在进行vue项目打包的时候，src是源文件，会参与打包，那么地址写死了就不便于项目的维护。

这里还需要再优化一下

先分析请求的路径可以知道

1、需要更换baseURL地址

2、需要配置反向代理服务器的配置信息（nginx）

![image-20260803192740658](./Images/image-20260803192740658.png)



vite.config.js

```js
import { fileURLToPath, URL } from 'node:url'

import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  },
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',  // 如果是api开头，那么就需要交给这个地址服务处理
        secure: false,
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''), // 在交给服务处理之前，还需要先进行路径重写，把/api替换成空字符串
      }
    }
  }
})
```





### 新增部门-表单校验

表单校验

Form 组件允许你验证用户的输入是否符合规范，来帮助你找到和纠正错误。

`Form` 组件提供了表单验证的功能，只需为 `rules` 属性传入约定的验证规则，并将 `form-Item` 的 `prop` 属性设置为需要验证的特殊键值即可。 校验规则参见 [async-validator](https://github.com/yiminghe/async-validator)

****

操作步骤：

- 通过ref属性注册元素的引用。
- 定义表单校验规则，通过rules属性与表单绑定，并通过prop属性绑定对应的表单项。
- 表单提交时，校验表单，校验通过，则允许提交表单。

```vue
<script setup>
  //Dialog对话框
  const dialogFormVisible = ref(false);
  const formTitle = ref('');
  const dept = ref({ name: '' });

  //新增部门
  const addDept = () => {
    dialogFormVisible.value = true;
    formTitle.value = '新增部门';
    // 每次新增部门的时候，不需要上一次对话框的信息，在这里直接赋值空字符串即可
    dept.value = { name: '' };

    //重置表单的校验规则-提示信息
    if (deptFormRef.value) {
      deptFormRef.value.resetFields();
    }

  }

  //保存部门
  const save = async () => {
    //表单校验
    if (!deptFormRef.value) return;
    deptFormRef.value.validate(async (valid) => { //valid 表示是否校验通过: true 通过 / false  不通过
      if (valid) { //通过

        let result;
        if (dept.value.id) { //修改
          result = await updateApi(dept.value);
        } else { //新增
          result = await addApi(dept.value);
        }

        if (result.code) { //成功
          //提示信息
          ElMessage.success('操作成功');
          //关闭对话框
          dialogFormVisible.value = false;
          //查询
          search();
        } else { //失败
          // 提示服务端返回的错误信息：result.msg
          ElMessage.error(result.msg);
        }
      } else { //不通过
        ElMessage.error('表单校验不通过');
      }
    })
  }


  //表单校验
  const rules = ref({
    name: [
      { required: true, message: '部门名称是必填项', trigger: 'blur' },
      { min: 2, max: 10, message: '部门名称的长度应该在2-10位', trigger: 'blur' }
    ]
  })
  const deptFormRef = ref();
</script>
<template>
	...
  <!-- Dialog对话框 -->
  <el-dialog v-model="dialogFormVisible" :title="formTitle" width="500">
    <el-form :model="dept" :rules="rules" ref="deptFormRef">
      <!-- prop为name就绑定了表单校验里的name规则 -->
      <el-form-item label="部门名称" label-width="80px" prop="name">
        <el-input v-model="dept.name" />
      </el-form-item>
    </el-form>
    <template #footer>
      <div class="dialog-footer">
        <el-button @click="dialogFormVisible = false">取消</el-button>
        <el-button type="primary" @click="save">确定</el-button>
      </div>
    </template>
  </el-dialog>
	...
</template>
```



![image-20260804102859491](./Images/image-20260804102859491.png)





### 修改部门

![image-20260804103038356](./Images/image-20260804103038356.png)

交互逻辑：

1. 点击 编辑 按钮，根据ID进行查询，弹出对话框，完成页面回显展示。（查询回显）
2. 点击 确定 按钮，保存修改后的数据，完成数据更新操作。（保存修改）

#### 查询回显&修改

```vue
<script setup>
  //编辑--查询回显
  const edit = async (id) => {
    formTitle.value = '修改部门';
    //重置表单的校验规则-提示信息
    if (deptFormRef.value) {
      deptFormRef.value.resetFields();
    }

    const result = await queryByIdApi(id);
    if (result.code) {
      dialogFormVisible.value = true;
      dept.value = result.data;
    }
  }
  
  //保存部门 --新增/修改
  const save = async () => {
    //表单校验
    if (!deptFormRef.value) return;
    deptFormRef.value.validate(async (valid) => { //valid 表示是否校验通过: true 通过 / false  不通过
      if (valid) { //通过

        let result;
        // 如果是修改的查询回显的话，dept中会携带id值，可以在template中直接通过插值表达式dept校验
        // 那么此时就可以根据是否有id值为判断条件即可
        if (dept.value.id) { //修改
          result = await updateApi(dept.value);
        } else { //新增
          result = await addApi(dept.value);
        }

        if (result.code) { //成功
          //提示信息
          ElMessage.success('操作成功');
          //关闭对话框
          dialogFormVisible.value = false;
          //查询
          search();
        } else { //失败
          // 提示服务端返回的错误信息：result.msg
          ElMessage.error(result.msg);
        }
      } else { //不通过
        ElMessage.error('表单校验不通过');
      }
    })
  }
</script>
<template>
  <!-- 表格 -->
  <div class="container">
    <el-table :data="deptList" border style="width: 100%">
      <el-table-column type="index" label="序号" width="100" align="center" />
      <el-table-column prop="name" label="部门名称" width="300" align="center" />
      <el-table-column prop="updateTime" label="最后操作时间" width="350" align="center" />
      <el-table-column label="操作" align="center">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)"><el-icon>
              <EditPen />
            </el-icon> 编辑</el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)"><el-icon>
              <Delete />
            </el-icon> 删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>
```





### 删除部门

![image-20260804132810371](./Images/image-20260804132810371.png)

- 点击删除按钮，需要删除当前这条数据，删除完成之后，刷新页面，展示出最新的数据。
- 由于删除是一个比较危险的操作，为避免误操作，通常会在点击删除之后，弹出确认框进行确认。
- Element 组件：ElMessageBox消息弹出框组件



```vue
<script setup>
  //删除
  const delById = async (id) => {
    //弹出确认框
    ElMessageBox.confirm('您确认删除该部门吗?', '提示',
      { confirmButtonText: '确认', cancelButtonText: '取消', type: 'warning' }
    ).then(async () => { // 点击确认进行的操作
      const result = await deleteByIdApi(id);
      if (result.code) {
        ElMessage.success('删除成功');
        search();
      } else {
        ElMessage.error(result.msg);
      }
    }).catch(() => { // 点击取消进行的操作
      ElMessage.info('您已取消删除');
    })
  }

</script>
<template>
  <!-- 表格 -->
  <div class="container">
    <el-table :data="deptList" border style="width: 100%">
      <el-table-column type="index" label="序号" width="100" align="center" />
      <el-table-column prop="name" label="部门名称" width="300" align="center" />
      <el-table-column prop="updateTime" label="最后操作时间" width="350" align="center" />
      <el-table-column label="操作" align="center">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)"><el-icon>
              <EditPen />
            </el-icon> 编辑</el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)"><el-icon>
              <Delete />
            </el-icon> 删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>
```





## 3.员工管理

查看员工管理页面原型可知

![image-20260804142520805](./Images/image-20260804142520805.png)

那接下来，我们在制作这个页面时，将先完成基本的页面布局，再完成数据的动态加载。 而页面布局，又分为4个部分，分别为：

- 搜索栏
- 按钮
- 数据展示表格
- 分页条

### 条件分页查询

#### 页面布局（搜索栏）

在`src/views/emp/index.vue`中

```vue
<script setup>
  import { ref } from "vue";

  // 搜索表单对象
  const searchEmp = ref({
    name: '', gender: '', date:[]
  });

  // 查询员工列表
  const search = () => {
    console.log(searchEmp);
  };

  // 清空查询表单
  const clear = () => {
    searchEmp.value = {name: '', gender: '', date:[]};
    search();
  };

</script>

<template>
  <h1>员工管理</h1>
  <div class="container">
    <el-form :inline="true" :model="searchEmp" class="demo-form-inline">
      <el-form-item label="姓名">
        <el-input v-model="searchEmp.name" placeholder="请输入员工姓名"/>
      </el-form-item>
      <el-form-item label="性别">
        <el-select v-model="searchEmp.gender" placeholder="请选择" clearable
        >
          <el-option label="男" value="1" />
          <el-option label="女" value="2" />
        </el-select>
      </el-form-item>
      <el-form-item label="入职时间">
        <el-date-picker
          v-model="searchEmp.date"
          type="daterange"
          range-separator="到"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          value-format="YYYY-MM-DD"
        />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="search">查询</el-button>
        <el-button type="info" @click="clear">清空</el-button>
      </el-form-item>
    </el-form>

  </div>
</template>

<style scoped>
  .container{
    margin: 15px 0px;
  }

  .demo-form-inline .el-input {
    --el-input-width: 220px;
  }

  .demo-form-inline .el-select {
    --el-select-width: 220px;
  }
</style>
```



##### watch侦听--处理时间重点

不过目前代码还有些问题，接口文档的时间是有begin和end时间，我们这里直接用数组了

有两种解决方案

1:通过数组索引获取，0为开始时间，1为结束时间

2:在搜索表单serachEmp中新增begin和end属性

![image-20260804153734394](./Images/image-20260804153734394.png)

第二种方案需要基于watch()侦听，当date的值一发生变化就赋值给bgein和end。

****

watch侦听（三种用法）

- 作用：侦听一个或多个响应式数据源，并在数据源变化（每一次变化）时调用所给的回调函数。
- 用法：
  - 导入watch函数
  - 执行watch函数，传入要侦听的响应式数据源（ref对象）和回调函数

![image-20260804154051954](./Images/image-20260804154051954.png)

- 侦听基本用法

```vue
<script setup>
  // watch侦听
  const a = ref('');
  watch(a, (newValue, oldValue)=>{console.log(`变化前的值${oldValue}，变化后的值${newValue}`)});
</script>
```

![image-20260804155441634](./Images/image-20260804155441634.png)

- 侦听对象的全部属性（<span style="color:red;">深度侦听</span>）
- 第三个可选参数，常见两个选项：
  - deep（boolean）：是否深度侦听，默认浅层侦听。
    - 如果不开启这个，侦听为对象的情况下，对象的属性值只有一部份变化，那么就不会侦听到
  - immediate（boolean）：是否在侦听创建时立即触发回调函数。

```vue
<script setup>
  // 侦听对象的全部属性
  const user = ref({name: '', age: 20});
  watch(user, (newValue, oldValue)=>{
    console.log(`变化前的值${oldValue}，变化后的值${newValue}`);
  }, {deep:true});// 表示开启深度侦听
</script>
```

![image-20260804161124408](./Images/image-20260804161124408.png)

- 侦听对象的单个属性

```VUE
<script setup>
  // 侦听对象的单个属性
  const user = ref({name: '', age: 20});
  // 获取对象的属性值：需要声明函数，将其作为返回值来获取
  watch(()=>user.value.name, (newValue, oldValue)=>{
    console.log(`变化前的值${oldValue}，变化后的值${newValue}`);
  });
</script>
```

![image-20260804161502971](./Images/image-20260804161502971.png)



****

熟悉watch侦听后，就用它来解决日期的问题

```vue
<script setup>
  // 搜索表单对象
  const searchEmp = ref({
    name: '', gender: '', date:[], begin: '', end: ''
  });
  // 利用watch侦听date属性
  watch(()=>searchEmp.value.date, (newValue, oldValue)=>{
    // 需要判断newValue不为空字符串、不为null：当 newValue 是 null 时 → 假，走 else；当 newValue 是数组（不管空不空）时 → 真，继续往下判断。
    // 判断date的数组长度是否为2
    if (newValue && newValue.length === 2) {
      searchEmp.value.begin = newValue[0];
      searchEmp.value.end = newValue[1];
    }else{
      searchEmp.value.begin = '';
      searchEmp.value.end = '';
    }
  });
</script>
```



##### 小结

![image-20260804162805415](./Images/image-20260804162805415.png)



#### 页面布局（表格）

个人参考优化表格思路：数字序号、按钮操作 → 固定 width；文字名称、时间文本 → 弹性 min-width；至少留一列弹性列去"吃"剩余空间。

优化完表格，还需要优化表格数据，比如性别是1/2，职位是1/2/3/4/5，还需要友好显示为对应的中文

```vue
<template>
  <!-- 表格展示区域：员工列表数据 -->
  <div class="container">
    <el-table :data="empList" border style="width: 100%" :header-cell-style="{ textAlign: 'center' }" :cell-style="{ textAlign: 'center' }">
      <!-- 复选框：固定，因为就是一个小方框 -->
      <el-table-column type="selection" width="55" />
      <!-- 姓名：内容短，给个最小宽度，可被撑大 -->
      <el-table-column prop="name" label="姓名" min-width="80" />
      <!-- 性别：只有"男/女"，给个小的最小宽度即可 -->
      <el-table-column prop="gender" label="性别" min-width="60" >
        <template #default="scope">
          {{ scope.row.gender == 1 ? '男': '女' }}
        </template>
      </el-table-column>
      <!-- 头像：固定，因为图片尺寸是固定的 -->
      <el-table-column prop="image" label="头像" width="80">
        <template #default="scope">
          <img :src="scope.row.image">
        </template>
      </el-table-column>
      <!-- 部门：弹性内容，给最小宽度 -->
      <el-table-column prop="deptName" label="所属部门" min-width="100"/>
      <!-- 职位：弹性内容 -->
      <el-table-column prop="job" label="职位" min-width="80">
        <template #default="scope">
          <span v-if="scope.row.job == 1">班主任</span>
          <span v-else-if="scope.row.job == 2">讲师</span>
          <span v-else-if="scope.row.job == 3">学工主管</span>
          <span v-else-if="scope.row.job == 4">教研主管</span>
          <span v-else-if="scope.row.job == 5">咨询师</span>
          <span v-else>其他</span>
        </template>
      </el-table-column>
      <!-- 入职时间：格式固定 yyyy-MM-dd，但给点余量 -->
      <el-table-column prop="entryDate" label="入职时间" min-width="120" />
      <!-- 最后操作时间：yyyy-MM-dd HH:mm:ss 比较长，最小宽度大一些 -->
      <el-table-column prop="updateTime" label="最后操作时间" min-width="170" />
      <!-- 操作列：固定，因为按钮数量是确定的 -->
      <el-table-column label="操作" width="180"  fixed="right">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)">
            <el-icon><EditPen /></el-icon> 编辑
          </el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)">
            <el-icon><Delete /></el-icon> 删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>
```



分页组件

```VUE
<script setup>
  // 分页条
  // 页码
  const currentPage = ref(1);
  // 每页展示数据条数
  const pageSize = ref(100);
  // 背景色
  const background = ref(true);
  // 总记录数
  const total = ref(100);

  const handleSizeChange = (val) => {
    console.log(`每页展示 ${val} 条记录`)
  }
  const handleCurrentChange = (val) => {
    console.log(`当前页码: ${val}`)
  }
</script>

<template>
  <!-- 分页条 -->
  <div class="container">
    <el-pagination
      v-model:current-page="currentPage"
      v-model:page-size="pageSize"
      :page-sizes="[5,10, 20, 50, 100]"
      :background="background"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total"
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
    />
  </div>
</template>
```



#### 页面交互

基本的页面布局完成之后，接下来，我们再来完成页面的交互效果，具体效果有如下三项：

- 页面加载完毕后，查询员工信息列表。
- 点击查询按钮，查询员工信息列表。
- 当页码、每页展示记录数发生变化时，查询员工信息列表。

那么要想实现上述的效果，我们就需要在Vue的钩子函数 onMounted 中，调用查询方法 search，然后在 search方法中发起异步请求，请求服务端。

当页码、每页展示的记录数发生变化时，会触发 handleSizeChange、handleCurrentChange 方法，然后在这两个方法中再调用 search方法，发起异步请求，请求服务端即可。

```vue
<script setup>
  import { ref, watch, onMounted } from "vue";
  import { queryPageApi } from "@/api/emp.js";

  // 搜索表单对象
  const searchEmp = ref({
    name: '', gender: '', date:[], begin: '', end: ''
  });
  // 利用watch侦听date属性
  watch(()=>searchEmp.value.date, (newValue, oldValue)=>{
    // 需要判断newValue不为空字符串、不为null：当 newValue 是 null 时 → 假，走 else；当 newValue 是数组（不管空不空）时 → 真，继续往下判断。
    // 判断date的数组长度是否为2
    if (newValue && newValue.length === 2) {
      searchEmp.value.begin = newValue[0];
      searchEmp.value.end = newValue[1];
    }else{
      searchEmp.value.begin = '';
      searchEmp.value.end = '';
    }
  });
  
  onMounted(() => {
    search();
  });

  // 查询员工列表
  const search = async () => {
    const result = await queryPageApi(
      searchEmp.value.name,
      searchEmp.value.gender,
      searchEmp.value.begin,
      searchEmp.value.end,
      currentPage.value,
      pageSize.value
    );
    // 后端返回的数据是code, msg, data
    if(result.code){
      // 有数据那么再给empList赋值即可
      empList.value = result.data.rows;
      total.value = result.data.total;
    }
  };

  // 清空查询表单
  const clear = () => {
    searchEmp.value = {name: '', gender: '', date:[], begin: '', end: ''};
    search();
  };

  // 员工列表数据
  const empList = ref([]);

  // 分页条
  // 页码
  const currentPage = ref(1);
  // 每页展示数据条数
  const pageSize = ref(10);
  // 背景色
  const background = ref(true);
  // 总记录数
  const total = ref(100);

  const handleSizeChange = (val) => {
    search();
  }
  const handleCurrentChange = (val) => {
    search();
  }
</script>
```



### 新增员工

![image-20260808113136019](./Images/image-20260808113136019.png)

从页面原型中，我们可以看到，新增员工信息的表单包含两个部分，分别为：

- 员工的基本信息
- 员工的工作经历信息

#### 页面布局

其中：表单中的数据动态展示 。比如：所属部门、职位、性别，这些源数据我们可以定义在js代码中，在页面中基于v-for指令，遍历展示出来，便于项目的统一维护处理。

![image-20260808130753545](./Images/image-20260808130753545.png)

****

头像上传时，所用的组件为：`<el-upload>`。

​	在 `before-upload` 钩子中限制用户上传文件的格式和大小。

![image-20260808134528180](./Images/image-20260808134528180.png)

****

再对员工的工作经历信息进行优化

![image-20260808141146551](./Images/image-20260808141146551.png)





#### 页面交互-表单校验

但目前实现的代码还有问题，对所有信息没有进行校验

比如：

- 用户名：必填，长度2-20
- 姓名：必填，长度2-10
- 性别：必填
- 手机号：必填，符合手机号规则





最终代码：

```vue
<script setup>
  import { ref, watch, onMounted } from "vue";
  import { queryPageApi, addApi } from "@/api/emp.js";
  import { queryAllApi as queryAllDeptApi } from "@/api/dept.js";
  import { ElMessage } from 'element-plus'

  // 元数据
  //职位列表数据
  const jobs = ref([{ name: '班主任', value: 1 },{ name: '讲师', value: 2 },{ name: '学工主管', value: 3 },{ name: '教研主管', value: 4 },{ name: '咨询师', value: 5 },{ name: '其他', value: 6 }]);
  //性别列表数据
  const genders = ref([{ name: '男', value: 1 }, { name: '女', value: 2 }]);
  // 部门列表数据
  const depts = ref([]);

  // 搜索表单对象
  const searchEmp = ref({
    name: '', gender: '', date:[], begin: '', end: ''
  });
  // 利用watch侦听date属性
  watch(()=>searchEmp.value.date, (newValue, oldValue)=>{
    // 需要判断newValue不为空字符串、不为null：当 newValue 是 null 时 → 假，走 else；当 newValue 是数组（不管空不空）时 → 真，继续往下判断。
    // 判断date的数组长度是否为2
    if (newValue && newValue.length === 2) {
      searchEmp.value.begin = newValue[0];
      searchEmp.value.end = newValue[1];
    }else{
      searchEmp.value.begin = '';
      searchEmp.value.end = '';
    }
  });
  
  // 钩子函数
  onMounted(() => {
    // 查询员工列表数据
    search();
    // 查询所有部门列表数据
    queryAllDepts();
  });

  // 查询所有部门数据
  const queryAllDepts = async () => {
    const result = await queryAllDeptApi();
    if(result.code){
      depts.value = result.data;
    }
  };

  // 查询员工列表
  const search = async () => {
    const result = await queryPageApi(
      searchEmp.value.name,
      searchEmp.value.gender,
      searchEmp.value.begin,
      searchEmp.value.end,
      currentPage.value,
      pageSize.value
    );
    // 后端返回的数据是code, msg, data
    if(result.code){
      // 有数据那么再给empList赋值即可
      empList.value = result.data.rows;
      total.value = result.data.total;
    }
  };

  // 清空查询表单
  const clear = () => {
    searchEmp.value = {name: '', gender: '', date:[], begin: '', end: ''};
    search();
  };

  // 员工列表数据
  const empList = ref([]);

  // 分页条
  // 页码
  const currentPage = ref(1);
  // 每页展示数据条数
  const pageSize = ref(10);
  // 背景色
  const background = ref(true);
  // 总记录数
  const total = ref(100);

  const handleSizeChange = (val) => {
    search();
  };
  const handleCurrentChange = (val) => {
    search();
  };

  // 新增员工
  const addEmp = ()=>{
    dialogVisible.value = true;
    dialogTitle = '新增员工';
    employee.value = {
    username: '',
    name: '',
    gender: '',
    phone: '',
    job: '',
    salary: '',
    deptId: '',
    entryDate: '',
    image: '',
    exprList: []
  }

  //重置表单的校验规则-提示信息
  if (empFormRef.value) {
    empFormRef.value.resetFields();
  }
  };

  //新增/修改表单
  const employee = ref({
    username: '',
    name: '',
    gender: '',
    phone: '',
    job: '',
    salary: '',
    deptId: '',
    entryDate: '',
    image: '',
    exprList: []
  });

  // 控制弹窗
  const dialogVisible = ref(false);
  const dialogTitle = ref('新增员工');

  //文件上传
  // 图片上传成功后触发
  const handleAvatarSuccess = (response) => {
    // 上传成功之后，employee.image有值，就可以把图片展示出来
    employee.value.image = response.data;
  };
  // 文件上传之前触发
  const beforeAvatarUpload = (rawFile) => {
    if (rawFile.type !== 'image/jpeg' && rawFile.type !== 'image/png') {
      ElMessage.error('只支持上传图片')
      return false
    } else if (rawFile.size / 1024 / 1024 > 10) {
      ElMessage.error('只能上传10M以内图片')
      return false
    }
    return true
  };

  // 添加工作经历信息
  const addExprItem = ()=>{
    employee.value.exprList.push({
      company: '',
      job: '',
      begin: '',
      end: '',
      exprDate: []
    });
  };

  // 删除工作经历信息
  const delExprItem = (index)=>{
    employee.value.exprList.splice(index, 1);
  };
  // 利用watch侦听exprDate
  watch(()=> employee.value.exprList, (newValue, oldValue)=>{
    // 判断exprList是否有值，没有值就不用侦听
    if (employee.value.exprList && employee.value.exprList.length > 0) {
      employee.value.exprList.forEach((expr)=>{
        expr.begin = expr.exprDate[0];
        expr.end = expr.exprDate[1];
      })
    }
  }, {deep: true});

  // 保存员工信息（含员工列表）
  const save = async () => {
    // 表单校验通过，才能保存
    // 表单校验
    if (!empFormRef.value) return;
    empFormRef.value.validate(async (valid) => { //valid 表示是否校验通过: true 通过 / false  不通过
      if (valid) { //通过
        const result = await addApi(employee.value);
        if (result.code) {
          ElMessage.success('保存成功');
          dialogVisible.value = false;
          search();
        }else{
          ElMessage.error(result.msg);
        }
      } else { //不通过
        ElMessage.error('表单校验不通过');
      }
    })
  };

  // 表单饮用
  const empFormRef = ref();

  //表单校验规则
  const rules = ref({
    username: [
      { required: true, message: '请输入用户名', trigger: 'blur' },
      { min: 2, max: 20, message: '用户名长度应在2到20个字符之间', trigger: 'blur' }
    ],
    name: [
      { required: true, message: '请输入姓名', trigger: 'blur' },
      { min: 2, max: 10, message: '姓名长度应在2到10个字符之间', trigger: 'blur' }
    ],
    gender: [
      { required: true, message: '请选择性别', trigger: 'change' }
    ],
    phone: [
      { required: true, message: '请输入手机号', trigger: 'blur' },
      { pattern: /^1[3-9]\d{9}$/, message: '请输入有效的手机号', trigger: 'blur' }
    ]
  });


  // watch侦听： 基本用法
  /* const a = ref('');
  watch(a, (newValue, oldValue)=>{console.log(`变化前的值${oldValue}，变化后的值${newValue}`)}); */
  // 侦听对象的全部属性
  /* const user = ref({name: '', age: 20});
  watch(user, (newValue, oldValue)=>{
    console.log(`变化前的值${oldValue}，变化后的值${newValue}`);
  }, {deep:true});// 表示开启深度侦听 */
  // 侦听对象的单个属性
  /* const user = ref({name: '', age: 20});
  // 获取对象的属性值：需要声明函数，将其作为返回值来获取
  watch(()=>user.value.name, (newValue, oldValue)=>{
    console.log(`变化前的值${oldValue}，变化后的值${newValue}`);
  }); */

</script>

<template>

  <h1>员工管理</h1>
  <!-- 搜索栏 -->
  <div class="container">
    <el-form :inline="true" :model="searchEmp" class="demo-form-inline">
      <el-form-item label="姓名">
        <el-input v-model="searchEmp.name" placeholder="请输入员工姓名"/>
      </el-form-item>
      <el-form-item label="性别">
        <el-select v-model="searchEmp.gender" placeholder="请选择" clearable
        >
          <el-option label="男" value="1" />
          <el-option label="女" value="2" />
        </el-select>
      </el-form-item>
      <el-form-item label="入职时间">
        <el-date-picker
          v-model="searchEmp.date"
          type="daterange"
          range-separator="到"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          value-format="YYYY-MM-DD"
        />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="search">查询</el-button>
        <el-button type="info" @click="clear">清空</el-button>
      </el-form-item>
    </el-form>

  </div>

  <!-- 功能按钮：新增员工和批量删除 -->
  <div class="container">
    <el-button type="primary" @click="addEmp">+ 新增员工</el-button>
    <el-button type="danger" @click="">- 批量删除</el-button>
  </div>

  <!-- 表格展示区域：员工列表数据 -->
  <div class="container">
    <el-table :data="empList" border style="width: 100%" :header-cell-style="{ textAlign: 'center' }" :cell-style="{ textAlign: 'center' }">
      <!-- 复选框：固定，因为就是一个小方框 -->
      <el-table-column type="selection" width="55" />
      <!-- 姓名：内容短，给个最小宽度，可被撑大 -->
      <el-table-column prop="name" label="姓名" min-width="80" />
      <!-- 性别：只有"男/女"，给个小的最小宽度即可 -->
      <el-table-column prop="gender" label="性别" min-width="60" >
        <template #default="scope">
          {{ scope.row.gender == 1 ? '男': '女' }}
        </template>
      </el-table-column>
      <!-- 头像：固定，因为图片尺寸是固定的 -->
      <el-table-column prop="image" label="头像" min-width="80">
        <template #default="scope">
          <img :src="scope.row.image">
        </template>
      </el-table-column>
      <!-- 部门：弹性内容，给最小宽度 -->
      <el-table-column prop="deptName" label="部门名称" min-width="100"/>
      <!-- 职位：弹性内容 -->
      <el-table-column prop="job" label="职位" min-width="80">
        <template #default="scope">
          <span v-if="scope.row.job == 1">班主任</span>
          <span v-else-if="scope.row.job == 2">讲师</span>
          <span v-else-if="scope.row.job == 3">学工主管</span>
          <span v-else-if="scope.row.job == 4">教研主管</span>
          <span v-else-if="scope.row.job == 5">咨询师</span>
          <span v-else>其他</span>
        </template>
      </el-table-column>
      <!-- 入职时间：格式固定 yyyy-MM-dd，但给点余量 -->
      <el-table-column prop="entryDate" label="入职时间" min-width="120" />
      <!-- 最后操作时间：yyyy-MM-dd HH:mm:ss 比较长，最小宽度大一些 -->
      <el-table-column prop="updateTime" label="最后操作时间" min-width="170" />
      <!-- 操作列：固定，因为按钮数量是确定的 -->
      <el-table-column label="操作" width="180"  fixed="right">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)">
            <el-icon><EditPen /></el-icon> 编辑
          </el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)">
            <el-icon><Delete /></el-icon> 删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>

  <!-- 分页条 -->
  <div class="container">
    <el-pagination
      v-model:current-page="currentPage"
      v-model:page-size="pageSize"
      :page-sizes="[5,10, 20, 50, 100]"
      :background="background"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total"
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
    />
  </div>

  <!-- 新增员工/修改员工的对话框 -->
  <el-dialog v-model="dialogVisible" :title="dialogTitle">
    <!-- ref属性，通过此属性能够引用表单对象 -->
      <el-form :model="employee" :rules="rules" ref="empFormRef" label-width="80px">
        <!-- 基本信息 -->
        <!-- 
          这里用到了layout布局模式：将一行分为24等份，通过span属性设置。如设置span=24，那就是一行一个组件；span=12，那就是一行两个组件
            el-row就是表示一行
              gutter属性就是列间距，如果不设置，那么组件就是挨在一起的，这里设置组件之间的距离为20
            el-col就是表示一行当中的一列
        -->
        <!-- 第一行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="用户名" prop="username">
              <el-input v-model="employee.username" placeholder="请输入员工用户名，2-20个字"></el-input>
            </el-form-item>
          </el-col>
          
          <el-col :span="12">
            <el-form-item label="姓名" prop="name">
              <el-input v-model="employee.name" placeholder="请输入员工姓名，2-10个字"></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第二行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="性别" prop="gender">
              <el-select v-model="employee.gender" placeholder="请选择性别" style="width: 100%;">
                <el-option v-for="gender in genders" :key="gender.value" :label="gender.name" :value="gender.value"></el-option>
              </el-select>
            </el-form-item>
          </el-col>

          <el-col :span="12">
            <el-form-item label="手机号" prop="phone">
              <el-input v-model="employee.phone" placeholder="请输入员工手机号"></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第三行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="职位">
              <el-select v-model="employee.job" placeholder="请选择职位" style="width: 100%;">
                <el-option v-for="job in jobs" :key="job.value" :label="job.name" :value="job.value"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="薪资">
              <el-input v-model="employee.salary" placeholder="请输入员工薪资"></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第四行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="所属部门">
              <el-select v-model="employee.deptId" placeholder="请选择部门" style="width: 100%;">
                <el-option v-for="dept in depts" :key="dept.id" :label="dept.name" :value="dept.id"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="入职日期">
              <el-date-picker v-model="employee.entryDate" type="date" style="width: 100%;" placeholder="选择日期" format="YYYY-MM-DD" value-format="YYYY-MM-DD"></el-date-picker>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第五行 -->
        <el-row :gutter="20">
          <el-col :span="24">
            <el-form-item label="头像">
              <el-upload
                class="avatar-uploader"
                action="/api/upload"
                :show-file-list="false"
                :on-success="handleAvatarSuccess"
                :before-upload="beforeAvatarUpload"
                >
                <img v-if="employee.image" :src="employee.image" class="avatar" />
                <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
              </el-upload>
            </el-form-item>
          </el-col>
        </el-row>
        

        <!-- 工作经历 -->
        <!-- 第六行 -->
        <el-row :gutter="10">
          <el-col :span="24">
            <el-form-item label="工作经历">
              <el-button type="success" size="small" @click="addExprItem">+ 添加工作经历</el-button>
            </el-form-item>
          </el-col>
        </el-row>
        
        <!-- 第七行 ...  工作经历 -->
        <el-row :gutter="3" v-for="(expr, index) in employee.exprList">
          <el-col :span="10">
            <el-form-item size="small" label="时间" label-width="80px">
              <el-date-picker type="daterange" v-model="expr.exprDate" range-separator="至" start-placeholder="开始日期" end-placeholder="结束日期" format="YYYY-MM-DD" value-format="YYYY-MM-DD" ></el-date-picker>
            </el-form-item>
          </el-col>

          <el-col :span="6">
            <el-form-item size="small" label="公司" label-width="60px">
              <el-input placeholder="请输入公司名称" v-model="expr.company"></el-input>
            </el-form-item>
          </el-col>

          <el-col :span="6">
            <el-form-item size="small" label="职位" label-width="60px">
              <el-input placeholder="请输入职位" v-model="expr.job"></el-input>
            </el-form-item>
          </el-col>

          <el-col :span="2">
            <el-form-item size="small" label-width="0px">
              <el-button type="danger" @click="delExprItem(index)" >- 删除</el-button>
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      
      <!-- 底部按钮 -->
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" @click="save">保存</el-button>
        </span>
      </template>
  </el-dialog>

</template>

<style scoped>
  .container{
    margin: 15px 0px;
  }

  /* 
    : 伪类选择器（描述元素的状态/位置）
    当前页面表格的所有单元格（含表头）居中 
  */
  /* :deep(.el-table.cell) {
    text-align: center;
  } */

  .demo-form-inline .el-input {
    --el-input-width: 220px;
  }

  .demo-form-inline .el-select {
    --el-select-width: 220px;
  }

  .avatar {
    height: 40px;
  }
  .avatar-uploader .avatar {
    width: 78px;
    height: 78px;
    display: block;
  }
  .avatar-uploader .el-upload {
    border: 1px dashed var(--el-border-color);
    border-radius: 6px;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: var(--el-transition-duration-fast);
  }

  .avatar-uploader .el-upload:hover {
    border-color: var(--el-color-primary);
  }

  .el-icon.avatar-uploader-icon {
    font-size: 28px;
    color: #8c939d;
    width: 78px;
    height: 78px;
    text-align: center;
    border-radius: 10px;
    /* 添加灰色的虚线边框 */
    border: 1px dashed var(--el-border-color);
  }
</style>
```



### 修改员工

查看页面原型：

![image-20260809112405826](./Images/image-20260809112405826.png)

对于修改功能，分为两步实现：

1. 点击 “编辑” 根据ID查询员工的信息，回显展示。
2. 点击 “保存” 按钮，修改员工的信息 。





### 删除员工

分析页面原型：

![image-20260809123201542](./Images/image-20260809123201542.png)

在删除员工信息时，有两个操作入口：

- 点击每条记录之后的“删除”按钮，删除当前这条记录；
- 选择前面的复选框，选中要删除的员工，点击“批量删除”之后，会批量删除员工信息；



1、记录所选的员工id，查看官方文档可知：

![image-20260809141216733](./Images/image-20260809141216733.png)





最终员工管理的前端代码：

```vue
<script setup>
  import { ref, watch, onMounted } from "vue";
  import { queryPageApi, addApi, queryInfoApi, updateApi, deleteApi } from "@/api/emp.js";
  import { queryAllApi as queryAllDeptApi } from "@/api/dept.js";
  import { ElMessage, ElMessageBox } from 'element-plus';

  // 元数据
  //职位列表数据
  const jobs = ref([{ name: '班主任', value: 1 },{ name: '讲师', value: 2 },{ name: '学工主管', value: 3 },{ name: '教研主管', value: 4 },{ name: '咨询师', value: 5 },{ name: '其他', value: 6 }]);
  //性别列表数据
  const genders = ref([{ name: '男', value: 1 }, { name: '女', value: 2 }]);
  // 部门列表数据
  const depts = ref([]);

  // 搜索表单对象
  const searchEmp = ref({
    name: '', gender: '', date:[], begin: '', end: ''
  });
  // 利用watch侦听date属性
  watch(()=>searchEmp.value.date, (newValue, oldValue)=>{
    // 需要判断newValue不为空字符串、不为null：当 newValue 是 null 时 → 假，走 else；当 newValue 是数组（不管空不空）时 → 真，继续往下判断。
    // 判断date的数组长度是否为2
    if (newValue && newValue.length === 2) {
      searchEmp.value.begin = newValue[0];
      searchEmp.value.end = newValue[1];
    }else{
      searchEmp.value.begin = '';
      searchEmp.value.end = '';
    }
  });
  
  // 钩子函数
  onMounted(() => {
    // 查询员工列表数据
    search();
    // 查询所有部门列表数据
    queryAllDepts();
  });

  // 查询所有部门数据
  const queryAllDepts = async () => {
    const result = await queryAllDeptApi();
    if(result.code){
      depts.value = result.data;
    }
  };

  // 查询员工列表
  const search = async () => {
    const result = await queryPageApi(
      searchEmp.value.name,
      searchEmp.value.gender,
      searchEmp.value.begin,
      searchEmp.value.end,
      currentPage.value,
      pageSize.value
    );
    // 后端返回的数据是code, msg, data
    if(result.code){
      // 有数据那么再给empList赋值即可
      empList.value = result.data.rows;
      total.value = result.data.total;
    }
  };

  // 清空查询表单
  const clear = () => {
    searchEmp.value = {name: '', gender: '', date:[], begin: '', end: ''};
    search();
  };

  // 员工列表数据
  const empList = ref([]);

  // 分页条
  // 页码
  const currentPage = ref(1);
  // 每页展示数据条数
  const pageSize = ref(10);
  // 背景色
  const background = ref(true);
  // 总记录数
  const total = ref(100);

  const handleSizeChange = (val) => {
    search();
  };
  const handleCurrentChange = (val) => {
    search();
  };

  // 新增员工
  const addEmp = ()=>{
    dialogVisible.value = true;
    dialogTitle = '新增员工';
    employee.value = {
    username: '',
    name: '',
    gender: '',
    phone: '',
    job: '',
    salary: '',
    deptId: '',
    entryDate: '',
    image: '',
    exprList: []
  }

  //重置表单的校验规则-提示信息
  if (empFormRef.value) {
    empFormRef.value.resetFields();
  }
  };

  //新增/修改表单
  const employee = ref({
    username: '',
    name: '',
    gender: '',
    phone: '',
    job: '',
    salary: '',
    deptId: '',
    entryDate: '',
    image: '',
    exprList: []
  });

  // 控制弹窗
  const dialogVisible = ref(false);
  const dialogTitle = ref('新增员工');

  //文件上传
  // 图片上传成功后触发
  const handleAvatarSuccess = (response) => {
    // 上传成功之后，employee.image有值，就可以把图片展示出来
    employee.value.image = response.data;
  };
  // 文件上传之前触发
  const beforeAvatarUpload = (rawFile) => {
    if (rawFile.type !== 'image/jpeg' && rawFile.type !== 'image/png') {
      ElMessage.error('只支持上传图片')
      return false
    } else if (rawFile.size / 1024 / 1024 > 10) {
      ElMessage.error('只能上传10M以内图片')
      return false
    }
    return true
  };

  // 添加工作经历信息
  const addExprItem = ()=>{
    employee.value.exprList.push({
      company: '',
      job: '',
      begin: '',
      end: '',
      exprDate: []
    });
  };

  // 删除工作经历信息
  const delExprItem = (index)=>{
    employee.value.exprList.splice(index, 1);
  };
  // 利用watch侦听exprDate
  watch(()=> employee.value.exprList, (newValue, oldValue)=>{
    // 判断exprList是否有值，没有值就不用侦听
    if (employee.value.exprList && employee.value.exprList.length > 0) {
      employee.value.exprList.forEach((expr)=>{
        expr.begin = expr.exprDate[0];
        expr.end = expr.exprDate[1];
      })
    }
  }, {deep: true});

  // 保存员工信息（含员工列表）
  const save = async () => {
    // 表单校验通过，才能保存
    // 表单校验
    if (!empFormRef.value) return;
    empFormRef.value.validate(async (valid) => { //valid 表示是否校验通过: true 通过 / false  不通过
      if (valid) { //通过
        let result;
        // 校验通过后，判断是有id，有id那么就是修改，没有id那就是新增
        if (employee.value.id) {
          // 修改
          result = await updateApi(employee.value);
        }else{
          // 新增
          result = await addApi(employee.value);
        }
        if (result.code) {
          ElMessage.success('保存成功');
          dialogVisible.value = false;
          search();
        }else{
          ElMessage.error(result.msg);
        }
      } else { //不通过
        ElMessage.error('表单校验不通过');
      }
    })
  };

  // 表单饮用
  const empFormRef = ref();

  //表单校验规则
  const rules = ref({
    username: [
      { required: true, message: '请输入用户名', trigger: 'blur' },
      { min: 2, max: 20, message: '用户名长度应在2到20个字符之间', trigger: 'blur' }
    ],
    name: [
      { required: true, message: '请输入姓名', trigger: 'blur' },
      { min: 2, max: 10, message: '姓名长度应在2到10个字符之间', trigger: 'blur' }
    ],
    gender: [
      { required: true, message: '请选择性别', trigger: 'change' }
    ],
    phone: [
      { required: true, message: '请输入手机号', trigger: 'blur' },
      { pattern: /^1[3-9]\d{9}$/, message: '请输入有效的手机号', trigger: 'blur' }
    ]
  });

  // 编辑
  const edit = async (id) =>{
    const result = await queryInfoApi(id);
    if (result.code) {
      // 对话框展示出来
      dialogVisible.value = true;
      // 对话框标题相应修改
      dialogTitle.value = '修改员工';
      // 将查询回来的数据赋值给employee
      employee.value = result.data;
      // 但工作经历的时间我们绑定的是exprDate,服务端返回的数据是begin end，这里查询回显就会有问题
      // 就需要对工作经历进行特殊处理
      let exprList = employee.value.exprList;
      if (exprList && exprList.length > 0) {
        exprList.forEach((expr)=>{
          expr.exprDate = [expr.begin, expr.end];
        })
      }
    }
  };

  //删除员工
  const delById = (id) => {
    //弹出确认框
    ElMessageBox.confirm('您确认删除该员工吗?','提示',
      { confirmButtonText: '确认',cancelButtonText: '取消',type: 'warning'}
    ).then(async () => { //确认
      const result = await deleteApi(id);
      if(result.code){
        ElMessage.success('删除成功');
        search();
      }else{
        ElMessage.error(result.msg);
      }
    }).catch(() => { //取消
      ElMessage.info('您已取消删除');
    })
  };

  /*
    批量删除员工
    1、记录勾选员工的id
    2、批量删除
  */
  // 记录勾选员工的id
  const selectedIds = ref([]);
  // 复选框勾选发生变化时触发
  // 通过控制台调试可以发现，selection封装的就是被勾选的员工信息（是一个数组）
  const handleSelectionChange = (selection) => {
    selectedIds.value = selection.map((emp)=>{
      return emp.id;
    })
  };
  //批量删除
  const deleteByIds = () => {
    //弹出确认框
    ElMessageBox.confirm('您确认删除该员工吗?','提示',
      { confirmButtonText: '确认',cancelButtonText: '取消',type: 'warning'}
    ).then(async () => { //确认
      if(selectedIds.value && selectedIds.value.length > 0){
        const result = await deleteApi(selectedIds.value);
        if(result.code){
          ElMessage.success('删除成功');
          search();
        }else{
          ElMessage.error(result.msg);
        }
      }else {
        ElMessage.info('您没有选择任何要删除的数据');
      }
    }).catch(() => { //取消
      ElMessage.info('您已取消删除');
    })
  };


  // watch侦听： 基本用法
  /* const a = ref('');
  watch(a, (newValue, oldValue)=>{console.log(`变化前的值${oldValue}，变化后的值${newValue}`)}); */
  // 侦听对象的全部属性
  /* const user = ref({name: '', age: 20});
  watch(user, (newValue, oldValue)=>{
    console.log(`变化前的值${oldValue}，变化后的值${newValue}`);
  }, {deep:true});// 表示开启深度侦听 */
  // 侦听对象的单个属性
  /* const user = ref({name: '', age: 20});
  // 获取对象的属性值：需要声明函数，将其作为返回值来获取
  watch(()=>user.value.name, (newValue, oldValue)=>{
    console.log(`变化前的值${oldValue}，变化后的值${newValue}`);
  }); */

</script>

<template>

  <h1>员工管理</h1>
  <!-- 搜索栏 -->
  <div class="container">
    <el-form :inline="true" :model="searchEmp" class="demo-form-inline">
      <el-form-item label="姓名">
        <el-input v-model="searchEmp.name" placeholder="请输入员工姓名"/>
      </el-form-item>
      <el-form-item label="性别">
        <el-select v-model="searchEmp.gender" placeholder="请选择" clearable
        >
          <el-option label="男" value="1" />
          <el-option label="女" value="2" />
        </el-select>
      </el-form-item>
      <el-form-item label="入职时间">
        <el-date-picker
          v-model="searchEmp.date"
          type="daterange"
          range-separator="到"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          value-format="YYYY-MM-DD"
        />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="search">查询</el-button>
        <el-button type="info" @click="clear">清空</el-button>
      </el-form-item>
    </el-form>

  </div>

  <!-- 功能按钮：新增员工和批量删除 -->
  <div class="container">
    <el-button type="primary" @click="addEmp">+ 新增员工</el-button>
    <el-button type="danger" @click="deleteByIds">- 批量删除</el-button>
  </div>

  <!-- 表格展示区域：员工列表数据 -->
  <div class="container">
    <el-table :data="empList" border style="width: 100%" 
        :header-cell-style="{ textAlign: 'center' }" 
        :cell-style="{ textAlign: 'center' }"
        @selection-change="handleSelectionChange"
        >
      <!-- 复选框：固定，因为就是一个小方框 -->
      <el-table-column type="selection" width="55" />
      <!-- 姓名：内容短，给个最小宽度，可被撑大 -->
      <el-table-column prop="name" label="姓名" min-width="80" />
      <!-- 性别：只有"男/女"，给个小的最小宽度即可 -->
      <el-table-column prop="gender" label="性别" min-width="60" >
        <template #default="scope">
          {{ scope.row.gender == 1 ? '男': '女' }}
        </template>
      </el-table-column>
      <!-- 头像：固定，因为图片尺寸是固定的 -->
      <el-table-column prop="image" label="头像" min-width="80">
        <template #default="scope">
          <img :src="scope.row.image">
        </template>
      </el-table-column>
      <!-- 部门：弹性内容，给最小宽度 -->
      <el-table-column prop="deptName" label="部门名称" min-width="100"/>
      <!-- 职位：弹性内容 -->
      <el-table-column prop="job" label="职位" min-width="80">
        <template #default="scope">
          <span v-if="scope.row.job == 1">班主任</span>
          <span v-else-if="scope.row.job == 2">讲师</span>
          <span v-else-if="scope.row.job == 3">学工主管</span>
          <span v-else-if="scope.row.job == 4">教研主管</span>
          <span v-else-if="scope.row.job == 5">咨询师</span>
          <span v-else>其他</span>
        </template>
      </el-table-column>
      <!-- 入职时间：格式固定 yyyy-MM-dd，但给点余量 -->
      <el-table-column prop="entryDate" label="入职时间" min-width="120" />
      <!-- 最后操作时间：yyyy-MM-dd HH:mm:ss 比较长，最小宽度大一些 -->
      <el-table-column prop="updateTime" label="最后操作时间" min-width="170" />
      <!-- 操作列：固定，因为按钮数量是确定的 -->
      <el-table-column label="操作" width="180"  fixed="right">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)">
            <el-icon><EditPen /></el-icon> 编辑
          </el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)">
            <el-icon><Delete /></el-icon> 删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>

  <!-- 分页条 -->
  <div class="container">
    <el-pagination
      v-model:current-page="currentPage"
      v-model:page-size="pageSize"
      :page-sizes="[5,10, 20, 50, 100]"
      :background="background"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total"
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
    />
  </div>

  <!-- 新增员工/修改员工的对话框 -->
  <el-dialog v-model="dialogVisible" :title="dialogTitle">
    <!-- ref属性，通过此属性能够引用表单对象 -->
      <el-form :model="employee" :rules="rules" ref="empFormRef" label-width="80px">
        <!-- 基本信息 -->
        <!-- 
          这里用到了layout布局模式：将一行分为24等份，通过span属性设置。如设置span=24，那就是一行一个组件；span=12，那就是一行两个组件
            el-row就是表示一行
              gutter属性就是列间距，如果不设置，那么组件就是挨在一起的，这里设置组件之间的距离为20
            el-col就是表示一行当中的一列
        -->
        <!-- 第一行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="用户名" prop="username">
              <el-input v-model="employee.username" placeholder="请输入员工用户名，2-20个字"></el-input>
            </el-form-item>
          </el-col>
          
          <el-col :span="12">
            <el-form-item label="姓名" prop="name">
              <el-input v-model="employee.name" placeholder="请输入员工姓名，2-10个字"></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第二行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="性别" prop="gender">
              <el-select v-model="employee.gender" placeholder="请选择性别" style="width: 100%;">
                <el-option v-for="gender in genders" :key="gender.value" :label="gender.name" :value="gender.value"></el-option>
              </el-select>
            </el-form-item>
          </el-col>

          <el-col :span="12">
            <el-form-item label="手机号" prop="phone">
              <el-input v-model="employee.phone" placeholder="请输入员工手机号"></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第三行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="职位">
              <el-select v-model="employee.job" placeholder="请选择职位" style="width: 100%;">
                <el-option v-for="job in jobs" :key="job.value" :label="job.name" :value="job.value"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="薪资">
              <el-input v-model="employee.salary" placeholder="请输入员工薪资"></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第四行 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="所属部门">
              <el-select v-model="employee.deptId" placeholder="请选择部门" style="width: 100%;">
                <el-option v-for="dept in depts" :key="dept.id" :label="dept.name" :value="dept.id"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="入职日期">
              <el-date-picker v-model="employee.entryDate" type="date" style="width: 100%;" placeholder="选择日期" format="YYYY-MM-DD" value-format="YYYY-MM-DD"></el-date-picker>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 第五行 -->
        <el-row :gutter="20">
          <el-col :span="24">
            <el-form-item label="头像">
              <el-upload
                class="avatar-uploader"
                action="/api/upload"
                :show-file-list="false"
                :on-success="handleAvatarSuccess"
                :before-upload="beforeAvatarUpload"
                >
                <img v-if="employee.image" :src="employee.image" class="avatar" />
                <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
              </el-upload>
            </el-form-item>
          </el-col>
        </el-row>
        

        <!-- 工作经历 -->
        <!-- 第六行 -->
        <el-row :gutter="10">
          <el-col :span="24">
            <el-form-item label="工作经历">
              <el-button type="success" size="small" @click="addExprItem">+ 添加工作经历</el-button>
            </el-form-item>
          </el-col>
        </el-row>
        
        <!-- 第七行 ...  工作经历 -->
        <el-row :gutter="3" v-for="(expr, index) in employee.exprList">
          <el-col :span="10">
            <el-form-item size="small" label="时间" label-width="80px">
              <el-date-picker type="daterange" v-model="expr.exprDate" range-separator="至" start-placeholder="开始日期" end-placeholder="结束日期" format="YYYY-MM-DD" value-format="YYYY-MM-DD" ></el-date-picker>
            </el-form-item>
          </el-col>

          <el-col :span="6">
            <el-form-item size="small" label="公司" label-width="60px">
              <el-input placeholder="请输入公司名称" v-model="expr.company"></el-input>
            </el-form-item>
          </el-col>

          <el-col :span="6">
            <el-form-item size="small" label="职位" label-width="60px">
              <el-input placeholder="请输入职位" v-model="expr.job"></el-input>
            </el-form-item>
          </el-col>

          <el-col :span="2">
            <el-form-item size="small" label-width="0px">
              <el-button type="danger" @click="delExprItem(index)" >- 删除</el-button>
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      
      <!-- 底部按钮 -->
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" @click="save">保存</el-button>
        </span>
      </template>
  </el-dialog>

</template>

<style scoped>
  .container{
    margin: 15px 0px;
  }

  /* 
    : 伪类选择器（描述元素的状态/位置）
    当前页面表格的所有单元格（含表头）居中 
  */
  /* :deep(.el-table.cell) {
    text-align: center;
  } */

  .demo-form-inline .el-input {
    --el-input-width: 220px;
  }

  .demo-form-inline .el-select {
    --el-select-width: 220px;
  }

  .avatar {
    height: 40px;
  }
  .avatar-uploader .avatar {
    width: 78px;
    height: 78px;
    display: block;
  }
  .avatar-uploader .el-upload {
    border: 1px dashed var(--el-border-color);
    border-radius: 6px;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: var(--el-transition-duration-fast);
  }

  .avatar-uploader .el-upload:hover {
    border-color: var(--el-color-primary);
  }

  .el-icon.avatar-uploader-icon {
    font-size: 28px;
    color: #8c939d;
    width: 78px;
    height: 78px;
    text-align: center;
    border-radius: 10px;
    /* 添加灰色的虚线边框 */
    border: 1px dashed var(--el-border-color);
  }
</style>
```



## 4.登录认证

### 携带令牌访问

![image-20260809143013781](./Images/image-20260809143013781.png)



- 登录按钮：
  - 绑定登录事件，点击登录按钮发送异步请求到服务端，执行登录操作
- 取消按钮：
  - 绑定取消事件，点击取消按钮，清空登录表单数据



登录成功之后需要跳转页面，而跳转页面就是让地址栏当中的路径发生变化，然后去展示对应的组件。

而路径与组件的对应关系是在<span style="color:red;">路由</span>中进行操作。

```VUE
<script setup>
  import { ref } from 'vue';
  import { loginApi } from '@/api/login';
  import { ElMessage } from 'element-plus';
  import { useRouter } from 'vue-router';

  
  let loginForm = ref({username:'', password:''});
  // 获取路由实例
  const router = useRouter();

  // 登录
  const login = async () => {
    const result = await loginApi(loginForm.value);
    if(result.code){
      // 登录成功，首先提示成功
      ElMessage.success('登录成功');
      // 跳转页面至首页
      // vue中基于路由来管理路径与组件关系
      // 那么第一步就需要先获取vue中的路由实例
      // 第二步：进行跳转
      router.push('/index');
    }else{
      ElMessage.error(result.msg);
    }
  };

  // 重置
  const clear = () => {
    loginForm.value = {username:'', password:''};
  };
  
</script>
```



但目前登录并没有保存服务端发送给前端的令牌信息，那也就导致后续每一次请求都无法正常操作

那么也就需要将这个令牌信息保存起来，并在后续每一次请求中，再将令牌取出来，携带到服务端

![image-20260809145202824](./Images/image-20260809145202824.png)

代码实现：`localStorage.setItem('loginUser', JSON.stringify(result.data));`

![image-20260809145944518](./Images/image-20260809145944518.png)

****



在后续的每一次Ajax请求中都获取 `localStorage` 中的令牌，在请求头中将令牌携带到服务端。 如果这么做，就会非常麻烦，需要在每一次ajax请求的时候获取中存储在 `localStorage` 中的令牌，并携带到服务端，是非常繁琐的。

![image-20260809150441070](./Images/image-20260809150441070.png)



目前我们项目的Ajax请求，都是基于Axios发送的，而在我们的项目中，我们是自己定义了一个axios的请求对象request。

所有的异步请求，是不都是基于request对象发起的。 所以我们可以借助于axios中提供的拦截器来进行统一处理。

![image-20260809151328250](./Images/image-20260809151328250.png)



代码实现

```js
import axios from 'axios'

//创建axios实例对象
const request = axios.create({
  baseURL: '/api',
  // baseURL: 'https://apifoxmock.com/m1/3128855-1224313-default',
  timeout: 600000
})

//axios的请求 request 拦截器
//每次请求获取localStorage中的loginUser, 从中获取到token, 在请求头token中携带到服务端
request.interceptors.request.use(
  (config) => {
    // 成功回调
    const loginUser = JSON.parse(localStorage.getItem('loginUser'));
    if(loginUser && loginUser.token){
      config.headers.token = loginUser.token;
    }
    return config
  },
  (error) => {
    // 失败回调
    return Promise.reject(error)
  }
)


//axios的响应 response 拦截器
request.interceptors.response.use(
  (response) => { //成功回调
    return response.data
  },
  (error) => { //失败回调
    return Promise.reject(error)
  }
)

export default request
```





### 优化携带令牌访问--文件上传接口

在当前来说，除了文件上传（用的是elementPlus组件，没有自定义），其他所有请求接口都可以正确携带令牌信息

查看官方文档可知：

![image-20260809152607208](./Images/image-20260809152607208.png)



```VUE
<script setup>
  // token
  const token = ref('');
  
  // 钩子函数
  onMounted(() => {
    // 查询员工列表数据
    search();
    // 查询所有部门列表数据
    queryAllDepts();
    // 获取token
    getToken();
  });

  // 获取token
  const getToken = ()=>{
    const loginUser = JSON.parse(localStorage.getItem('loginUser'));
    if(loginUser && loginUser.token){
      token.value = loginUser.token;
    }
  };
</script>
<template>
        <!-- 第五行 -->
        <el-row :gutter="20">
          <el-col :span="24">
            <el-form-item label="头像">
              <el-upload
                class="avatar-uploader"
                action="/api/upload"
                :headers="{'token': token}"
                :show-file-list="false"
                :on-success="handleAvatarSuccess"
                :before-upload="beforeAvatarUpload"
                >
                <img v-if="employee.image" :src="employee.image" class="avatar" />
                <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
              </el-upload>
            </el-form-item>
          </el-col>
        </el-row>
</template>
```





### 响应401状态码，跳转登录页面

目前，即使用户未登录的情况下访问服务器，服务器会响应401状态码，但是前端并不会跳转到登录页面。

因为，我们在前端并未做任何的拦截判断。接下来，我们就来实现此功能，我们只需要在服务端将数据响应给前端时，在axios的响应拦截器中统一判断处理即可。

![](./Images/image65165156.png)

接下来，就需要在request.js 中通过axios的响应拦截器实现此功能

```js
import axios from 'axios'
import { ElMessage } from 'element-plus'
import router from '../router'

//axios的响应 response 拦截器
request.interceptors.response.use(
  (response) => { //成功回调
    return response.data
  },
  (error) => { //失败回调
    /* 
    全等 ‘===’ ：只有类型和值完全相等才会为true。‘==’只会比较值，类型可以进行隐式类型转换，比如‘55’ == 55是true
    */
    if(error.response.status === 401){
      // 提示信息
      ElMessage.error('登录超时，请重新登录')
      // 跳转登录页面
      router.push('/login')
    }else{
      ElMessage.error('接口访问异常')
    }
    return Promise.reject(error)
  }
)

export default request
```



### 退出登录

#### 展示登录用户

```VUE
<script setup>
  import {ref, onMounted} from 'vue';
  
  // 当前登录员工信息
  const loginName = ref('');
  
  // 钩子函数
  onMounted(() => {
    // 先获取当前登录员工的对象
    const loginUser = JSON.parse(localStorage.getItem('loginUser'));
    // 获取当前登录员工名字
    if(loginUser && loginUser.name){
      loginName.value = loginUser.name;
    }
  })

</script>
<template>
					<a href="">
            <el-icon><SwitchButton /></el-icon> 退出登录 【{{ loginName }}】
          </a>
</template>
```



#### 退出

登录页面完整代码如下

```vue
<script setup>
  import {ref, onMounted} from 'vue';
  import { ElMessage, ElMessageBox } from 'element-plus';
  import {useRouter} from 'vue-router'

  let router = useRouter();
  
  // 当前登录员工信息
  const loginName = ref('');
  
  // 钩子函数
  onMounted(() => {
    // 先获取当前登录员工的对象
    const loginUser = JSON.parse(localStorage.getItem('loginUser'));
    // 获取当前登录员工名字
    if(loginUser && loginUser.name){
      loginName.value = loginUser.name;
    }
  });

  // 退出登录操作
  const logout = () => {
    //弹出确认框, 如果确认, 则退出登录, 跳转到登录页面
    ElMessageBox.confirm('确认退出登录吗?', '提示', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning'
    }).then(() => {//确认, 则清空登录信息
      ElMessage.success('退出登录成功')
      localStorage.removeItem('loginUser')
      router.push('/login')//跳转到登录页面
    }).catch(() => {
      ElMessage.info('取消登录')
    })
  };

</script>

<template>
  <div class="common-layout">
    <el-container>
      <!-- Header 区域 -->
      <el-header class="header">
        <span class="title">Tlias智能学习辅助系统</span>
        <span class="right_tool">
          <a href="">
            <el-icon><EditPen /></el-icon> 修改密码 &nbsp;&nbsp;&nbsp; |  &nbsp;&nbsp;&nbsp;
          </a>
          <!-- 这里是超链接标签，每点一次就会刷新页面并跳转。我们不需要这个效果，那么就需要将其变成一个死链接，在href属性中加入如下代码即可 -->
          <a href="javascript:void(0)" @click="logout">
            <el-icon><SwitchButton /></el-icon> 退出登录 【{{ loginName }}】
          </a>
        </span>
      </el-header>
      
      <el-container>
        <!-- 左侧菜单 -->
        <el-aside width="200px" class="aside">
          <!-- 左侧菜单栏 -->
          <el-menu router>
            <!-- 首页菜单 -->
            <el-menu-item index="/index">
              <el-icon><Promotion /></el-icon> 首页
            </el-menu-item>
            
            
            <!-- 班级管理菜单 -->
            <el-sub-menu index="/manage">
              <template #title>
                <el-icon><Menu /></el-icon> 班级学员管理
              </template>
              <el-menu-item index="/clazz">
                <el-icon><HomeFilled /></el-icon>班级管理
              </el-menu-item>
              <el-menu-item index="/stu">
                <el-icon><UserFilled /></el-icon>学员管理
              </el-menu-item>
            </el-sub-menu>
            
            <!-- 系统信息管理 -->
            <el-sub-menu index="/system">
              <template #title>
                <el-icon><Tools /></el-icon>系统信息管理
              </template>
              <el-menu-item index="/dept">
                <el-icon><HelpFilled /></el-icon>部门管理
              </el-menu-item>
              <el-menu-item index="/emp">
                <el-icon><Avatar /></el-icon>员工管理
              </el-menu-item>
            </el-sub-menu>

            <!-- 数据统计管理 -->
            <el-sub-menu index="/report">
              <template #title>
                <el-icon><Histogram /></el-icon>数据统计管理
              </template>
              <el-menu-item index="/empReport">
                <el-icon><InfoFilled /></el-icon>员工信息统计
              </el-menu-item>
              <el-menu-item index="/stuReport">
                <el-icon><Share /></el-icon>学员信息统计
              </el-menu-item>
              <el-menu-item index="/log">
                <el-icon><Document /></el-icon>日志信息统计
              </el-menu-item>
            </el-sub-menu>
            
          </el-menu>
        </el-aside>
        
        <!-- 右侧核心展示区域：路由展示组件<router-view></router-view> -->
        <el-main>
          <router-view></router-view>
        </el-main>
      </el-container>
      
    </el-container>
  </div>
</template>

<style scoped>
.header {
  background-image: linear-gradient(to right, #00547d, #007fa4, #00aaa0, #00d072, #a8eb12);
}

.title {
  color: white;
  font-size: 40px;
  font-family: 楷体;
  line-height: 60px;
  font-weight: bolder;
}

.right_tool{
  float: right;
  line-height: 60px;
}

a {
  color: white;
  text-decoration: none;
}

.aside {
  width: 220px;
  border-right: 1px solid #ccc;
  height: 730px;
}
</style>
```





## 5.前端项目打包部署

前端工程的打包部署。 前端项目最终开发完毕之后，是需要打包，然后部署在nginx服务器上运行的 。

![image-20260809160304346](./Images/image-20260809160304346.png)



vue项目在VSCode打包很简单，如下图所示：最终打包的代码在dist文件夹中

![image-20260809160413359](./Images/image-20260809160413359.png)

****



打包前：

![image-20260809160506002](./Images/image-20260809160506002.png)

打包后，且控制台没有报错

![image-20260809160544808](./Images/image-20260809160544808.png)



****



部署前端项目

由于我的电脑是macOS，且通过brew安装下载。可能与官网下载安装包的文件以及方式不同。这里就不说我本机的文件配置

借助于老师的文档图片可知：

![image-20260809161124406](./Images/image-20260809161124406.png)
