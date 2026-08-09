# Linux

**对于Linux的常用指令的学习，最好的学习方法就是：**<span style="color:red;">多敲</span>。

## 1.概要

Linux是一套免费使用和自由传播的操作系统

其他操作系统如下图所示

![image-20260620102050805](Images/image-20260620102050805.png)

Linux系统的版本分为两种，分别是： 内核版 和 发行版。

**1). 内核版**

- 由Linus Torvalds及其团队开发、维护
- 免费、开源
- 负责控制硬件

**2). 发行版**

- 基于Linux内核版进行扩展
- 由各个Linux厂商开发、维护
- 有收费版本和免费版本

我们使用Linux操作系统，实际上选择的是Linux的发行版本。在linux系统中，有各种各样的发行版本，具体如下：

![image-20260620111600378](Images/image-20260620111600378.png)



### 系统安装

Linux系统的安装方式有两种

1、物理机安装：直接将操作系统安装到服务器硬件上

2、虚拟机安装：通过虚拟机软件安装

![image-20260620113932443](Images/image-20260620113932443.png)

**虚拟机**（Virtual Machine）指通过软件模拟的具有完整硬件系统功能、运行在完全隔离环境中的完整计算机系统。常用虚拟机软件： 

- VMWare 
- VirtualBox
- VMLite WorkStation
- Qemu
- HopeddotVOS



这里采用VMware Fusion 26H1 + Ubuntu-22.04.5-live-server-arm64(默认无界面版)

个人建议断网安装（否则可能出现兼容性问题）

具体断网操作：

![image-20260620175820705](Images/image-20260620175820705.png)

选择private to my mac即可

![image-20260620175833930](Images/image-20260620175833930.png)

提示login便是成功了

![image-20260620175933552](Images/image-20260620175933552.png)

### 远程连接

用VSCode/Tabby

更换国内源

```bash
# 备份原源文件
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
# 替换为阿里云或者清华ARM架构专用源
sudo sed -i 's|http://ports.ubuntu.com/ubuntu-ports|http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports|g' /etc/apt/sources.list
sudo sed -i 's|http://ports.ubuntu.com/ubuntu-ports|http://mirrors.aliyun.com/ubuntu-ports|g' /etc/apt/sources.list
```

时区同步

```bash
# 交互式选择时区，依次选择 Asia → Shanghai
sudo dpkg-reconfigure tzdata
```



其他没什么大问题，略



### 目录介绍

简单介绍，略

![image-20260620200115782](Images/image-20260620200115782.png)



注意事项：

![image-20260620200337182](Images/image-20260620200337182.png)



## 2.常用命令

- Linux 命令格式：`command [-options] [parameter]`
- 说明：
  - command：命令名
  - [-options]：选项，可用来对命令进行控制，也可以省略 （可选）
  - [parameter]：参数，可以是零个、一个或多个（可选）



**使用技巧：**

- Tab键自动补全
- 连续两次Tab键，给出操作提示
- 使用上下箭头快速调出曾经使用过的命令
- 使用clear命令或Ctrl+l快捷键实现清屏

### 目录操作命令

#### ls+pwd

- 作用：显示指定目录下的内容
- 语法：`ls [-al] [dir]`
- 说明
  - `-a`
    - 显示所有文件及目录（.开头的隐藏文件也会列出）
  - `-l`
    - 除文件名称外，同时将文件类型（d表示目录，-表示文件）、全县、拥有者、文件大小等信息详细列出
- 注意
  - 由于我们使用ls命令时经常需要加入-l选项，所以Linux为 `ls -l` 命令提供了一种简写方式，即 `ll`
- 常见用法
  - `ls -al` 查看当前目录的所有文件及目录详细信息
  - `ls -al /etc` 查看/etc目录下所有文件及目录详细信息
  - `ll` 查看当前目录文件及目录的详细信息 



- pwd
  - 查看当前所处的绝对路径

![image-20260622110533771](Images/image-20260622110533771.png)



#### cd

- 作用: 用于切换当前工作目录，即进入指定目录
- 语法: `cd [dirName]`

- 特殊说明:
  - ~ 表示用户的home目录
  - . 表示目前所在的目录
  - .. 表示目前目录位置的上级目录
- 备注
  - 用户的home目录不同
  - root用户为：/root
  - 其他用户为：/home/xxx
- 举例
  - `cd ..`
    - 切换到当前目录的上级目录
  - `cd ~`
    - 切换到用户的home目录
  - `cd /usr/local`
    - 切换到/usr/local目录
  - `cd -`
    - 切换到上一次所在目录



#### mkdir

- 作用: 创建目录
- 语法: `mkdir [-p] dirName`
- 说明:
  - `-p`:
    - 确保目录名称存在，不存在的就创建一个。通过此选项，可以实现多层目录同时创建

- 举例
  - `mkdir itcast`
    - 在当前目录下，建立一个名为itcast的子目录
  - `mkdir -p itcast/test`
    - 在工作目录下的itcast目录中建立一个名为test的子目录，若itcast目录不存在，则建立一个



#### rm

- 作用: 删除文件或者目录
- 语法: `rm [-rf] name`
- 说明:
  - `-r`
    - 将目录及目录中所有文件（目录）逐一删除，即递归删除
  - `-f`
    - 无需确认，直接删除 

- 举例:

  - `rm -r itcast/` 
    - 删除名为itcast的目录和目录中所有文件，删除前需确认

  - `rm -rf itcast/` 
    - 无需确认，直接删除名为itcast的目录和目录中所有文件

  - `rm -f hello.txt` 
    - 无需确认，直接删除hello.txt文件

- 注意

  - <span style="color:red;">对于 `rm -rf xxx` 这样的指令，在执行的时候，一定要慎重，确认无误后再进行删除，避免误删</span>。



### 文件操作命令

#### cat

- 作用: 用于显示文件内容，主要看小文件
- 语法: `cat [-n] fileName`
- 说明:
  - `-n`
    - 由1开始对所有输出的行数编号

- 举例:
  - `cat /etc/profile`
    - 查看/etc目录下的profile文件内容



#### more

- 作用: 以分页的形式显示文件内容
- 语法: `more fileName`
- 操作说明:
  - `回车键`      ： 向下滚动一行
  - `空格键`      ： 向下滚动一屏
  - `b`          ： 返回上一屏
  - `q或者Ctrl+C` ： 退出more 
- 举例：
  - `more /etc/profile`
    - 以分页方式显示/etc目录下的profile文件内容



#### head

- 作用：查看文件开头的内容（默认显示10行）
- 语法：`head [-n] fileName`
- 说明:
  - `-n`
    - 输出文件开头的n行内容
- 举例：
  - `head 1.log`
    - 默认显示1.log文件开头的10行内容
  - `head -20 1.log`
    - 显示1.log文件开头的20行内容



#### tail

- 作用: 查看文件末尾的内容（默认显示10行）
- 语法: `tail [-nf] fileName`
- 说明:
  - `-n`
    - 输出文件末尾的n行内容
  - `-f`
    - 动态读取文件末尾内容并显示，通常用于日志文件的内容输出 

- 举例: 
  - `tail /etc/profile`
    - 显示/etc目录下的profile文件末尾10行的内容
  - `tail -20 /etc/profile`
    - 显示/etc目录下的profile文件末尾20行的内容
  - `tail -f /itcast/my.log`
    - 动态读取/itcast目录下的my.log文件末尾内容并显示
- 测试动态读取使用的命令
  - `echo 111111 >> my.log`
  - `>>`：追加重定向
    - 往my.log文件尾部追加内容111111



#### 小结

![image-20260622123938538](Images/image-20260622123938538.png)



### 拷贝移动命令

#### cp

- 作用: 用于复制文件或目录
- 语法: `cp [-r] source dest`
- 说明:
  - -r: 如果复制的是目录需要使用此选项，此时将复制该目录下所有的子目录和文件

- 举例:

  - `cp hello.txt itcast/`
    - 将hello.txt复制到itcast目录中

  - `cp hello.txt ./hi.txt`
    - 将hello.txt复制到当前目录，并改名为hi.txt

  - `cp -r itcast/ ./it/`
    - 将itcast目录和目录下所有文件复制到it目录下

  - `cp -r itcast/* ./it/`
    - 将itcast目录下所有文件复制到it目录下



#### mv

- 作用: 为文件或目录<span style="color:red;">重命名</span>、或将文件或目录<span style="color:red;">移动</span>到其它位置
- 语法: `mv source dest`
  - 重命名还是移动，需看第二个参数。<span style="color:red;">如果第二个参数目录是已存在的目录，那么就会执行移动操作</span>；否则就是重命名
- 举例:
  - `mv hello.txt hi.txt`
    - 将hello.txt改名为hi.txt
  - `mv hi.txt it/`
    - 将文件hi.txt移动到it目录中
  - `mv hi.txt it/hello.txt`
    - 将hi.txt移动到it目录中，并改名为hello.txt
  - `mv itcast/ it/`
    - 如果it目录不存在，将itcast目录改名为it
  - `mv itcast/ it/`
    - 如果it目录存在，将itcast目录移动到it目录中



#### 小结

![image-20260622152125543](Images/image-20260622152125543.png)





### 打包压缩命令

#### tar

- 作用: 对文件进行打包、解包、压缩、解压

- 语法: `tar [-zcxvf] fileName [files]`

  - <span style="color:red;">压缩：`tar -czvf`</span>
  - <span style="color:red;">解压：`tar -xzvf `</span>
  - <span style="color:red;">解压到指定目录：`tar -xzvf a.tar.gz -C /xxx `</span>
  - 包文件后缀为.tar表示只是完成了打包，并没有压缩

  - 包文件后缀为.tar.gz表示打包的同时还进行了压缩

- 说明:
  - `-z`
    - z代表的是gzip，通过gzip命令处理文件，gzip可以对文件压缩或者解压
  - `-c`
    - c代表的是create，即创建新的包文件
  - `-x`
    - x代表的是extract，实现从包文件中还原文件
  - `-v`
    - v代表的是verbose，显示命令的执行过程
  - `-f`
    - f代表的是file，用于指定包文件的名称
- 举例：
  - 打包
    - `tar -cvf hello.tar ./*`
      - 将当前目录下所有文件打包，打包后的文件名为hello.tar
    - `tar -zcvf hello.tar.gz ./*`
      - 将当前目录下所有文件打包并压缩，打包后的文件名为hello.tar.gz
  - 解包
    - `tar -xvf hello.tar`
      - 将hello.tar文件进行解包，并将解包后的文件放在当前目录
    - `tar -zxvf hello.tar.gz`
      - 将hello.tar.gz文件进行解压，并将解压后的文件放在当前目录
    - `tar -zxvf hello.tar.gz -C /usr/local`
      - 将hello.tar.gz文件进行解压，并将解压后的文件放在/usr/local目录



### 文件编辑命令

#### vi/vim

文本编辑的命令，主要包含两个: `vi` 和 `vim`

- 作用：`vi`命令是Linux系统提供的一个文本编辑工具，可以对文件内容进行编辑，类似于Windows中的记事本
- 语法：`vi/vim fileName`
- 说明
  - `vim`是从`vi`发展来的一个功能更加强大的文本编辑工具，编辑文件时可以对文本内容进行着色，方便我们对文件进行编辑处理，所以实际工作中vim更加常用
  - 要使用vim命令，需要我们自己完成安装。
    - centOS:`yum install -y vim`
    - unbuntu:`apt install -y vim`



![image-20260622163214730](Images/image-20260622163214730.png)



三种模式

##### 命令模式

- A. 命令模式下可以查看文件内容、移动光标（上下左右箭头、gg、G)
- B. 通过vim命令打开文件后，默认进入命令模式
- C. 另外两种模式需要首先进入命令模式，才能进入彼此

![image-20260622163358884](Images/image-20260622163358884.png)





##### 插入模式

- A. 插入模式下可以对文件内容进行编辑
- B. 在命令模式下按下[i,a,o]任意一个，可以进入插入模式。进入插入模式后，下方会出现【insert】字样
- C. 在插入模式下按下ESC键，回到命令模式



##### 底行模式

- A. 底行模式下可以通过命令对文件内容进行查找、显示行号、退出等操作
- B. 在命令模式下按下[:,/]任意一个，可以进入底行模式
- C. 通过/方式进入底行模式后，可以对文件内容进行查找
- D. 通过:方式进入底行模式后，可以输入wq（保存并退出）、q!（不保存退出）、set nu（显示行号）

![image-20260622163425490](Images/image-20260622163425490.png)



##### 使用

直接输入`vi/vim`，能进入，进入到之后默认是命令模式。

也可以在命令后加文件名（当前目录下不存在则创建），就可以打开并编辑这个文件。

插入模式的虽然只有三个键（iao）但是大小写的含义是不一样的

- `I`
  - 在<span style="color:red;">当前行的行首</span>插入内容
- `i`
  - 在<span style="color:red;">当前光标位置的前面</span>插入内容
- `A`
  - 在<span style="color:red;">当前行的行尾</span>插入内容
- `a`
  - 在<span style="color:red;">当前光标位置的后面</span>插入内容
- `O`
  - 在<span style="color:red;">当前行的上一行</span>插入内容，上一行有内容则会在当前行和上一行新开一行
- `o`
  - 在<span style="color:red;">当前行的下一行</span>插入内容，下一行有内容则会在当前行和下一行新开一行

****

命令模式下移动光标的键是：H,J,K,L（左下上右），或者直接使用方向键即可

![image-20260721184719805](./Images/image-20260721184719805.png)

****

`^`和`$`分别代表行首、行尾

![image-20260721185022699](./Images/image-20260721185022699.png)

****

复制、粘贴、删除

- 复制
  - `yy`：命令复制一行内容
- 粘贴
  - `p`：将复制的内容粘贴到光标的下一行
- 删除（剪切）
  - `dd`：删除当前行的内容
- 如果在这三个快捷键前加上一个数字，就可以表示复制/粘贴的次数

![image-20260721185744678](./Images/image-20260721185744678.png)

****

尾行模式：通过冒号`:`进入

- 查看行号
  - `set number/set nu`：输入之后就可以查看行号了
- 关闭行号
  - `set nonu`：输入之后就可以关闭行号了

****

在命令模式下，可以快速翻页

- 向前翻页
  - `Ctrl + f`
- 向后翻页
  - `Ctrl + b`
- 向上翻半页
  - `Ctrl + u`
- 向下翻半页
  - `Ctrl + d`

![image-20260721190406022](./Images/image-20260721190406022.png)

- 跳转到文件的最后一行
  - `G`
- 跳转到文件的第一行
  - `gg`
- 跳转到文件中指定的某一行
  - 命令模式：`行号 G`
  - 尾行模式：`:行号`

****

查找和替换（内容区分大小写）

- 忽略大小写
  - 在斜线或者问号后面加上一个：反斜线c`\c`
    - 例如：`/hello\c`
  - 修改一下全局的忽略大小写设置（但是仅对当前Vim会话有效）
    - 在尾行模式下输入命令：`set ic(ignore case)`

- 查找
  - `/或者? 查找的内容`
  - `/`是从光标所在位置开始向下查找
  - `?`是从光标所在位置开始向上查找
    - 例如向下查找一个Hello：`/Hello`
    - 向上查找一个Hello：`?Hello`
  - 输入`n(next)`就可以开始查找下一个，方向根据你输入`/?`来说
  - 输入`N`从反方向开始查找下一个（也就是查找上一个）
- 替换
  - `:n1,n2s/old/new/g`
    - `n1,n2`两个数字表示要替换的范围（也就是从第几行到第几行）；如果是当前行则省略这两个数字
    - `s`表示查找和替换的意思
    - `/old/new`：old是需要替换(查找)的内容，new为替换的内容
    - 可选的`/g`：表示全局的意思
      - 全局是有范围的
        - 如果仅是操作当前行那么范围就是当前行
        - 否则就是n1n2的范围
        - 想要整个文件，那么就是：`1,$`，就是操作整个文件
      - 如果不加g，只会替换每一行的第一个匹配到的内容
      - 加g，则会替换每一行的所有匹配到的内容

****

撤销

- `u(undo)`
  - 相当于Windows上的`Ctrl + z`

****

vi/vim的配置信息

- `~/.vimrc`
  - 用户主动创建的配置文件
  - 用来保存vi/vim配置信息
  - 设置之后每次打开vi/vim就会自动加载这些配置

比如常用的配置如下

```vim
" 开启行号
set nu
" 搜索忽略大小写
set ignorecase
" 搜索词含大写时强制区分
set smartcase
" 启用语法高亮
syntax on
" 设置配色方案
colorscheme desert
```



- `~/.viminfo`
  - vim自动生成的会话记录文件



### 查找命令

#### find

- 作用: 在指定目录下查找文件
- 语法: `find dirName -option fileName`
- 举例:
  - `find . –name "*.java"`
    - 在当前目录及其子目录下查找.java结尾文件
  - `find /itcast -name "*.java"`
    - 在/itcast目录及其子目录下查找.java结尾的文件



#### grep

- 作用: 从指定文件中查找指定的文本内容
- 语法: `grep [-inAB] word fileName`
- 选项：
  - `-i`
    - 检索的关键字忽略(ignore)大小写
  - `-n`
    - 显示关键字所在的这一行的行号
  - `-A`
    - 输出关键字所在行及之后(After)的几行记录 (如:-A5 表示输出关键字所在行之后的5行记录)
  - `-B`
    - 输出关键字所在行及之前(Before)的几行记录 (如:-B5 表示输出关键字所在行之前的5行记录)
- 举例:
  - `grep Hello HelloWorld.java`
    - 查找HelloWorld.java文件中出现的Hello字符串的位置
  - `grep hello *.java`
    - 查找当前目录中所有.java结尾的文件中包含hello字符串的位置
  - `grep -in -A5 -B5 'exception' my.log`
    - 查找异常出现的前后五行



#### 小结

![image-20260622183056185](Images/image-20260622183056185.png)



## 3.安装与配置

### 软件安装方式

- 二进制发布包安装
  - 软件已经针对具体平台编译打包发布，只要解压，修改配置即可
- 源码编译安装
  - 软件以源码工程的形式发布，需要自己编译打包
- yum/apt
  - 在线软件安装方式。（能自动解决库依赖问题）
- rpm/dkpg
  - 本地软件安装方式。（不能自行解决库依赖问题）



### 安装JDK

1、由于我是macOS下的Ubuntu，仅能用arm包（但官方没提供，用压缩包）

下载链接：`wget https://download.oracle.com/java/21/latest/jdk-21_linux-aarch64_bin.tar.gz `

2、解压到`/usr/lib/jvm`目录下

解压前可以先看看有没有这个目录：`ls /usr/lib/jvm`，没有就创建`sudo mkdir -p /usr/lib/jvm`

`sudo tar -xzvf jdk-21_linux-aarch64_bin.tar.gz -C /usr/lib/jvm`

3、注册到系统版本管理器（可选，AI推荐）

通过 `update-alternatives` 把 Oracle JDK 注册到系统 Java 管理器，方便后续版本切换，同时让系统全局识别：

```bash
# 请替换成你实际解压后的JDK目录路径
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk-21.0.11/bin/java 100
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk-21.0.11/bin/javac 100
```

末尾的 `100` 是优先级数值，数值越高默认优先级越高，会自动成为系统默认 Java 版本。

4、配置环境变量

```bash
sudo vim /etc/profile
export JAVA_HOME=/usr/lib/jvm/jdk-21.0.11
export PATH=$JAVA_HOME/bin:$PATH
# 如果已经注册到系统版本管理器，那就只需要如下配置
export JAVA_HOME=/usr/lib/jvm/jdk-21.0.11
```

5、刷新配置

`source /etc/profile`

6、验证

`java -version`



### 安装MySQL

1、先检查Linux系统是否自带有`mysql/mariadb`，如果有直接安装MySQL会失败

```bash
dpkg -l | grep -E 'mysql|mariadb'

# 检查 MySQL 服务
sudo systemctl status mysql --no-pager
# 检查 MariaDB 服务
sudo systemctl status mariadb --no-pager

sudo ss -tulpn | grep 3306
```

第一条没输出就是没有，否则就是有

![image-20260622200911533](Images/image-20260622200911533.png)

如果有，就需要如下命令卸载

```bash
# 先停止所有相关服务
sudo systemctl stop mysql mariadb 2>/dev/null
# 彻底卸载所有相关包（同时删除配置文件）
sudo apt purge mysql-* mariadb-* -y
# 清理残留依赖和安装缓存
sudo apt autoremove -y
sudo apt autoclean
# 删除残留的数据目录和配置目录（避免旧数据干扰新安装）
sudo rm -rf /etc/mysql /var/lib/mysql
```



2、下载mysql8.0安装包

这里我是Ubuntu22.04，官方源能直接下载，环境变量自动配置

不过如果和我一样是macOS+arm版Ubuntu，则建议和我一样锁定内核包（防止apt instsall的时候升级了内核，导致出现兼容性问题）

锁定内核包

```bash
# 锁定内核包
sudo apt-mark hold linux-generic linux-image-generic linux-headers-generi
# 后续如需解锁升级
sudo apt-mark unhold linux-generic linux-image-generic linux-headers-generic
```

![image-20260622223617895](Images/image-20260622223617895.png)

下载安装mysql

```bash
sudo apt update

sudo apt insatll mysql-server -y

# 验证
mysql --version
# 查看服务运行状态
sudo systemctl status mysql
```



3、验证

```bash
sudo systemctl status mysql --no-pager
```



4、服务管理

```bash
# 启动/停止/重启
sudo systemctl start/stop/restart mysql
# 设置/取消开机自启
sudo systemctl enable/disable mysql
```



5、登录与安全初始化

标准操作流程：

1. 提示输入当前 root 密码，直接按回车即可（默认无密码）
2. 提示是否启用密码验证组件，按需选择（建议输入 `y` 启用）
3. 设置 root 用户密码（仅对密码登录生效，本地依然支持 sudo 免密）
4. 后续依次输入 `y` 确认：移除匿名用户、禁止 root 远程登录、删除 test 库、刷新权限

```bash
# Ubuntu 默认 root 用户采用 auth_socket 认证，本地通过 sudo 即可免密直接登录，无初始临时密码
sudo mysql

# 执行安全配置脚本
sudo mysql_secure_installation
```



6、配置

```ini
[mysqld]
# 字符集设置
character-set-server = utf8mb4
collation-server = utf8mb4_general_ci
# 开放远程访问
bind-address = 0.0.0.0
mysqlx-bind-address = 0.0.0.0
# 最大连接数
max_connections = 200
```

修改后重启服务生效：`sudo systemctl restart mysql`

<span style="color:red;">到这一步为止，仅限Linux内部访问，无法通过远程访问，因为还没有创建远程访问的账户并分配权限</span>。



7、配置远程访问

修改配置文件放开 `bind-address`，重启服务

登录MySQL，创建远程用户

```sql
-- 创建允许任意主机访问的用户（%可替换为指定IP）
CREATE USER 'ulnx'@'%' IDENTIFIED BY '密码';
-- 授予权限（按需缩小范围，生产不建议用ALL）
GRANT ALL PRIVILEGES ON *.* TO 'ulnx'@'%' WITH GRANT OPTION;

FLUSH PRIVILEGES;
```



8、防火墙操作

```bash
# 开放3306端口
sudo ufw allow 3306/tcp

# 验证规则
sudo ufw status
```







****

如果是centOS

1、卸载Linux系统中自带的mysql/mariadb安装包

```bash
# 查询当前系统中安装的名称带mysql的软件
rpm -qa | grep mysql
# 查询当前系统中安装的名称带mariadb的软件
rpm -qa | grep mariadb 
rpm -qa | grep -E 'mariadb|mysql'
# 卸载
sudo yum remove -y mariadb* mysql*
# 清理残留配置与数据（如有重要数据请先备份）
sudo rm -rf /etc/my.cnf /var/lib/mysql /var/log/mysqld.log
```



2、下载mysql8.0安装包

3、解压到`/usr/local`目录下

这两步同上



4、配置环境变量

```bash
sudo vim /etc/profile

export MYSQL_HOME=/usr/local/mysql
export PATH=$MYSQL_HOME/bin:$PATH

source /etc/profile
```



5、注册MySQL为系统服务

```bash
cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql
chkconfig --add mysql
```



6、初始化数据库

MySQL 8.0 首次启动会自动生成 root 用户的临时密码，记录在错误日志中：

```bash
#创建一个用户组, 组名就叫mysql
groupadd mysql
#创建一个系统用户 mysql, 并归属于用户组 mysql
useradd -r- g mysql -s
# 初始化mysql
mysql --initialize --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data
# 初始化完毕后，日志中会输出mysql的root用户的临时密码，需要复制保存

# 或者如下
# 提取临时密码
sudo grep 'temporary password' /var/log/mysqld.log
```



7、启动服务并设置开机自启、登录

```bash
# 启动服务
sudo systemctl start mysqld

# 设置开机自启
sudo systemctl enable mysqld

# 验证运行状态
sudo systemctl status mysqld

# 得到临时密码后，使用临时密码登录
mysql -u root -p
# 回车后输入上面的临时密码
```



8、执行安全初始化配置

标准操作流程（可选，本地而已）

输入当前 root 临时密码 提示是否修改 root 密码，输入 y，设置符合强度要求的密码（默认策略要求大小写 + 数字 + 特殊字符，长度≥8） 

后续依次输入 y 确认：移除匿名用户、禁止 root 远程登录、删除 test 测试库、刷新权限表

```bash
# 执行安全初始化配置
sudo mysql_secure_installation
```

修改密码

```sql
# 修改root用户密码
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
```

<span style="color:red;">到这一步为止，仅限Linux内部访问，无法通过远程访问，因为还没有创建远程访问的账户并分配权限</span>。



9、创建远程访问用户

```sql
-- 创建允许任意主机访问的用户（%可替换为指定IP）
CREATE USER 'root'@'%' IDENTIFIED BY '1234';
-- 授予权限（按需缩小范围，生产不建议用ALL）
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%';

FLUSH PRIVILEGES;
```



10、防火墙操作

![image-20260623155155878](Images/image-20260623155155878.png)

那么只需要对mysql的3306端口开放即可

```bash
#开发防火墙的3306端口号
firewall-cmd --zone=public --add-port=3306/tcp --permanent

#重新加载
firewall-cmd --reload

#查看开放的端口号
firewall-cmd --zone=public --list-ports
```





****

最后通过DataGrip或者Navicat能连上mysql即可



### 安装Nginx

Ubuntu

1、通过apt安装Nginx即可

```bash
sudo apt update

sudo apt install nginx -y

# 验证
nginx -v
# 输出 active (running) 即为正常运行
sudo systemctl status nginx
# 能返回 Nginx 默认欢迎页的 HTML 内容就说明服务正常
curl localhost
```



2、放行防火墙端口

```bash
# 放行HTTP 80端口
sudo ufw allow 80/tcp
# 放行HTTPS 443端口
sudo ufw allow 443/tcp
# 验证规则
sudo ufw status
```







****

CentOS

1、通过EPEL源

```bash
sudo yum install -y epel-release
sudo yum install -y nginx
```



1、通过源码安装

![image-20260623165830260](Images/image-20260623165830260.png)



2、开放端口

```bash
#开发防火墙的80端口号
firewall-cmd --zone=public --add-port=80/tcp --permanent

#重新加载
firewall-cmd --reload

#查看开放的端口号
firewall-cmd --zone=public --list-ports
```



****

附常用Nginx命令

```bash
# 启动服务
sudo systemctl start nginx
# 停止服务
sudo systemctl stop nginx
# 重启服务
sudo systemctl restart nginx
# 平滑重载配置（改配置推荐用这个，不中断服务）
sudo systemctl reload nginx
# 测试配置语法是否正确
sudo nginx -t
# 设置开机自启
sudo systemctl enable nginx
# 取消开机自启
sudo systemctl disable nginx
```





## 4.项目部署

部署之前开发好的tlias系统

### 前端部署

1、将资料上传到nginx的html目录中

2、配置nginx的配置文件，在`conf/nginx.conf`中配置反向代理服务器及路径重写规则

3、重新加载配置文件

如下图则成功

![image-20260623174855319](Images/image-20260623174855319.png)



### 后端部署

1、环境准备：连接上服务器数据库，先测试通过

这里本人本机Mac遇到的坑：询问AI后得到解决

```txt
sudo能连通、普通用户不行，几乎可以确定是 macOS 的应用层安全机制拦截了 IDEA/Java 进程的局域网访问，和端口特权无关（3306 远大于 1024 特权端口阈值，出站连接本身不需要 root 权限）。

root 身份的进程会绕过 macOS 的用户级防火墙与隐私权限校验，而普通用户启动的 Java 进程会被严格校验，所以出现权限差异。下面按优先级从高到低给出修复方案，按顺序操作即可。

授予 IDEA 「本地网络」访问权限（最常见原因）

macOS 15（Sequoia）对局域网访问有独立的隐私权限控制，App 必须手动授权才能发现和连接局域网内的设备（你的虚拟机就属于本地网络设备），这是最常见的拦截原因。

操作步骤：

1. 打开屏幕左上角苹果菜单 → 系统设置
2. 左侧边栏下拉找到 隐私与安全性
3. 继续下拉找到 本地网络 选项并进入
4. 在应用列表中找到 IntelliJ IDEA，打开右侧的开关
5. 完全退出 IDEA（Cmd+Q），重新启动后再测试连接

如果列表里没有 IDEA，就先运行一次你的 Java 程序，触发连接请求后系统会自动把它加入列表，再回来授权即可。
```

2、项目打包

3、将项目上传至Linux服务器中，如果是企业中看要求放哪（一般在`/opt/项目`），个人可以直接放在`/home/xxx/`下

4、执行命令，运行jar包



此时发现上传图片有问题，因为阿里云OSS当时只配置了ID和Secret在Mac本地，还没有在Linux中配置

OSS Java V2

```bash
# 下载 aliyun-cli for ARM64
wget https://github.com/aliyun/aliyun-cli/releases/latest/download/aliyun-cli-linux-arm64.tgz

# 解压
tar -xzf aliyun-cli-linux-arm64.tgz

# 移动到系统路径
sudo mv aliyun /usr/local/bin/

# 添加执行权限
sudo chmod +x /usr/local/bin/aliyun

# 验证安装
aliyun version

aliyun configure
```



5、后台运行

```bash
nohup java -jar xxx.jar &> tlias.log &

# 查看进程
ps -ef | grep xxx
```

**nohup命令说明:**

- **nohup命令：**英文全称 no hang up（不挂起），用于不挂断地运行指定命令，退出终端不会影响程序的运行
- **语法格式：** `nohup command [ args … ] [&]`
- **参数说明：**
  - command：要执行的命令
  - args：一些参数，可以指定输出文件
  - &：让命令在后台运行
- **举例：**
  - `nohup java -jar boot工程.jar &> hello.log &`

上述指令的含义为： 后台运行 java -jar 命令，并将日志输出到hello.log文件

![image-20260624112145676](Images/image-20260624112145676.png)



小结

![image-20260624112744741](Images/image-20260624112744741.png)



# Docker

**由于每台服务器的运行环境不同，写好的安装流程、部署脚本并不一定在每个服务器都能正常运行**，经常会出错。这就给系统的部署运维带来了很多困难 。

那么，有没有一种技术能够避免部署对服务器环境的依赖，减少复杂的部署流程呢？

答案：**Docker**技术。有了Docker以后项目的部署如丝般顺滑，大大减少了运维工作量。

## 1.概要

Docker就是一款快速构建、运行、管理应用的工具

****

Ubuntu22.04直接通过apt安装

```bash
# 1卸载系统可能自带的旧版本
sudo apt remove -y docker.io docker-doc docker-compose podman-docker containerd runc


# 2更新源并安装基础依赖
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# 创建密钥存放目录
sudo install -m 0755 -d /etc/apt/keyrings

# 导入Docker官方GPG密钥
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3添加 Docker 官方软件源
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 更新源缓存
sudo apt update


# 4安装 Docker 完整组件
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin


# 5验证安装
# 查看版本
docker --version

# 运行测试容器验证
sudo docker run hello-world
```





## 2.镜像和容器

### 快速入门

在docker中安装mysql8

```bash
docker run -d \
  --name mysql \
  -p 3307:3306 \
  -e TZ=Asia/Shanghai \
  -e MYSQL_ROOT_PASSWORD=123 \
  mysql:8
```



- `docker run -d` ：创建并运行一个容器，`-d`则是让容器以后台进程运行

- `--name mysql `: 给容器起个名字叫`mysql`，你可以叫别的，但不能重复，<span style="color:red;">名字是唯一的</span>。

- `-p 3307:3306` : 设置端口映射。
  - **容器是隔离环境**，外界不可访问。但是可以**将宿主机端口映射容器内到端口**，当访问宿主机指定端口时，就是在访问容器内的端口了。
  - 容器内端口往往是由容器内的进程决定，例如MySQL进程默认端口是3306，因此容器内端口一定是3306；而宿主机端口则可以任意指定，一般与容器内保持一致。
  - 格式： `-p 宿主机端口:容器内端口`，示例中就是将宿主机的3307映射到容器内的3306端口
  - 
- `-e TZ=Asia/Shanghai` : 配置容器内进程运行时的一些参数
  - 格式：`-e KEY=VALUE`，KEY和VALUE都由容器内进程决定
  - 案例中，`TZ=Asia/Shanghai`是设置时区；`MYSQL_ROOT_PASSWORD=123`是设置MySQL默认密码
  - 
- `mysql:8` : 设置**镜像**名称，Docker会根据这个名字搜索并下载镜像
  - 规范格式：`REPOSITORY:TAG`
    - 例如`mysql:8.0`，其中`REPOSITORY`可以理解为镜像名，`TAG`是版本号
  - 在未指定`TAG`的情况下，默认是最新版本，也就是`mysql:latest`



镜像的名称不是随意的，而是要到DockerRegistry中寻找，镜像运行时的配置也不是随意的，要参考镜像的帮助文档，这些在DockerHub网站或者软件的官方网站中都能找到。

如果我们要安装其它软件，也可以到DockerRegistry中寻找对应的镜像名称和版本，阅读相关配置即可。



### 介绍

当我们利用Docker安装应用时，Docker会自动搜索并下载应用<span style="color:red;">镜像(image)</span>。

镜像不仅包含应用本身，还包含应用运行所需要的环境、配置、系统函数库。

Docker会在运行镜像时创建一个隔离环境，称为<span style="color:red;">容器(container)</span>。

<span style="color:red;">镜像仓库</span>：存储和管理镜像的平台，Docker官方维护了一个公共仓库：`https://hub.docker.com`。

![image-20260624153416671](Images/image-20260624153416671.png)

​	总结：Docker本身包含一个后台服务，我们可以利用Docker命令告诉Docker服务，帮助我们快速部署指定的应用。Docker服务部署应用时，首先要去搜索并下载应用对应的镜像，然后根据镜像创建并允许容器，应用就部署完成了。



小结

![image-20260624153744407](Images/image-20260624153744407.png)

## 3.Docker核心

### 常见命令

| **命令**       | **说明**                       | **文档地址**                                                 |
| :------------- | :----------------------------- | :----------------------------------------------------------- |
| docker pull    | 拉取镜像                       | [docker pull](https://docs.docker.com/engine/reference/commandline/pull/) |
| docker push    | 推送镜像到DockerRegistry       | [docker push](https://docs.docker.com/engine/reference/commandline/push/) |
| docker images  | 查看本地镜像                   | [docker images](https://docs.docker.com/engine/reference/commandline/images/) |
| docker rmi     | 删除本地镜像                   | [docker rmi](https://docs.docker.com/engine/reference/commandline/rmi/) |
| docker run     | 创建并运行容器（不能重复创建） | [docker run](https://docs.docker.com/engine/reference/commandline/run/) |
| docker stop    | 停止指定容器                   | [docker stop](https://docs.docker.com/engine/reference/commandline/stop/) |
| docker start   | 启动指定容器                   | [docker start](https://docs.docker.com/engine/reference/commandline/start/) |
| docker restart | 重新启动容器                   | [docker restart](https://docs.docker.com/engine/reference/commandline/restart/) |
| docker rm      | 删除指定容器                   | [docs.docker.com](https://docs.docker.com/engine/reference/commandline/rm/) |
| docker ps      | 查看容器                       | [docker ps](https://docs.docker.com/engine/reference/commandline/ps/) |
| docker logs    | 查看容器运行日志               | [docker logs](https://docs.docker.com/engine/reference/commandline/logs/) |
| docker exec    | 进入容器                       | [docker exec](https://docs.docker.com/engine/reference/commandline/exec/) |
| docker save    | 保存镜像到本地压缩文件         | [docker save](https://docs.docker.com/engine/reference/commandline/save/) |
| docker load    | 加载本地压缩文件到镜像         | [docker load](https://docs.docker.com/engine/reference/commandline/load/) |
| docker inspect | 查看容器详细信息               | [docker inspect](https://docs.docker.com/engine/reference/commandline/inspect/) |

![image-20260624162044380](Images/image-20260624162044380.png)



默认情况下，每次重启虚拟机都需要手动启动Docker和Docker中的容器。

可以通过命令实现开机自启

```powershell
# Docker开机自启
systemctl enable docker

# Docker容器开机自启
docker update --restart=always [容器名/容器id]
```



示例命令

以Nginx为例

```bash
# 第1步，去DockerHub查看nginx镜像仓库及相关信息

# 第2步，拉取Nginx镜像 (比较耗时)
docker pull nginx:1.20.2

# 第3步，查看镜像
docker images

# 第4步，创建并允许Nginx容器
docker run -d --name nginx -p 80:80 nginx

# 第5步，查看运行中容器
docker ps

# 也可以加格式化方式访问，格式会更加清爽
docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}\t{{.Names}}"

# 第6步，访问网页，地址：http://虚拟机地址

# 第7步，停止容器
docker stop nginx

# 第8步，查看所有容器
docker ps -a --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}\t{{.Names}}"

# 第9步，再次启动nginx容器
docker start nginx

# 第10步，再次查看容器
docker ps --format "table {{.ID}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}\t{{.Names}}"

# 第11步，查看容器详细信息
docker inspect nginx

# 第12步，进入容器,查看容器内目录
docker exec -it nginx bash

# 或者，可以进入MySQL
docker exec -it mysql mysql -uroot -p

# 第13步，删除容器
docker rm nginx

# 发现无法删除，因为容器运行中，强制删除容器
docker rm -f nginx
```



### 数据卷

#### 命令和基本用法

容器是隔离环境，容器内程序的文件、配置、运行时产生的数据都在容器内部，如果要读写容器内的文件不方便。

所以：<span style="color:red;">容器提供程序的运行环境，但是程序运行产生的数据、程序运行依赖的配置都应该与容器解耦</span>。

****

**相关命令**

与数据卷的命令都是以：`docker volume`开头的

| **命令**              | **说明**             | **文档地址**                                                 |
| :-------------------- | :------------------- | :----------------------------------------------------------- |
| docker volume create  | 创建数据卷           | [docker volume create](https://docs.docker.com/engine/reference/commandline/volume_create/) |
| docker volume ls      | 查看所有数据卷       | [docs.docker.com](https://docs.docker.com/engine/reference/commandline/volume_ls/) |
| docker volume rm      | 删除指定数据卷       | [docs.docker.com](https://docs.docker.com/engine/reference/commandline/volume_prune/) |
| docker volume inspect | 查看某个数据卷的详情 | [docs.docker.com](https://docs.docker.com/engine/reference/commandline/volume_inspect/) |
| docker volume prune   | 清除数据卷           | [docker volume prune](https://docs.docker.com/engine/reference/commandline/volume_prune/) |

****

#### 数据卷挂载

**数据卷（volume）**是一个虚拟目录，是**容器内目录**与**宿主机目录**之间映射的桥梁。

![image-20260624192616102](Images/image-20260624192616102.png)

以Nginx为例，我们知道Nginx中有两个关键的目录：

- `html`：放置一些静态资源
- `conf`：放置配置文件

如果我们要让Nginx代理我们的静态资源，最好是放到`html`目录；如果我们要修改Nginx的配置，最好是找到`conf`下的`nginx.conf`文件。

但遗憾的是，容器运行的Nginx所有的文件都在容器内部。所以我们必须利用数据卷将两个目录与宿主机目录关联，方便我们操作。

注意

- <span style="color:red;">容器与数据卷的挂载要在创建容器时配置，对于创建好的容器，是不能设置数据卷的。而且**创建容器的过程中，数据卷会自动创建**</span>。

- 在执行`docker run`命令时，使用`-v 数据卷 : 容器内目录`：可以完成数据卷挂在（数据卷不存在，会自动创建）



而`/var/lib/docker/volumes`这个目录就是默认的存放所有容器数据卷的目录，其下再根据数据卷名称创建新目录，格式为`/数据卷名/_data`。

**为什么不让容器目录直接指向宿主机目录呢**？

- 因为直接指向宿主机目录就与宿主机强耦合了，如果切换了环境，宿主机目录就可能发生改变了。由于容器一旦创建，目录挂载就无法修改，这样容器就无法正常工作了。
- 但是容器指向数据卷，一个逻辑名称，而数据卷再指向宿主机目录，就不存在强耦合。如果宿主机目录发生改变，只要改变数据卷与宿主机目录之间的映射关系即可。

不过，我们通过由于数据卷目录比较深，不好寻找，通常我们也**允许让容器直接与宿主机目录挂载而不使用数据卷**，参考《挂载本地目录或文件》

****

案例：利用Nginx容器部署静态资源

![image-20260624191738319](Images/image-20260624191738319.png)

1、创建Nginx容器的时候就指定数据卷

```bash
docker run -d --name nginx -p 80:80 -v html:/usr/share/nginx/html nginx:1.18.0
```

2、查看指定数据卷的详细信息

```bash
docker volume ls

docker volume inspect html

# =========================结果
[
    {
        "CreatedAt": "2026-06-24T19:08:35+08:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/html/_data",
        "Name": "html",
        "Options": null,
        "Scope": "local"
    }
]
可以看到在宿主机上，这个数据卷的位置：/var/lib/docker/volumes/html/_data
其他属性介绍
Name：数据卷名称。（如果定义容器时未设置容器名，这里的就是匿名卷自动生成的名字，一串hash值）
Source：宿主机目录
Destination : 容器内的目录
```

3、找到位置之后，就将静态资源上传到这个目录下即可

PS：每一个不同的镜像，将来创建容器后内部有哪些目录可以挂载，可以参考DockerHub对应的页面。

![image-20260624192131520](Images/image-20260624192131520.png)

4、访问：`ip:80`查看即可



****

小结

![image-20260624192328416](Images/image-20260624192328416.png)



#### 挂载本地目录或文件

可以发现，数据卷的目录结构较深，如果我们去操作数据卷目录会不太方便。在很多情况下，我们会直接将容器目录与宿主机指定目录挂载。挂载语法与数据卷类似

命令：

```bash
docker run -d --name 容器名 -p 宿主机端口:容器端口 -v 宿主机目录或文件:容器内目录或文件 镜像名
```

宿主机目录或文件可以自定义

PS：

- <span style="color:red;">本地目录或文件必须以 `/` 或 `./`开头，如果直接以名字开头，会被识别为数据卷名而非本地目录名</span>。
- 例如：
  - `-v mysql:/var/lib/mysql`
    - 会被识别为一个数据卷叫mysql，运行时会自动创建这个数据卷
  - `-v ./mysql:/var/lib/mysql`
    - 会被识别为当前目录下的mysql目录，运行时如果不存在会创建目录



案例

创建MySQL容器，并基于本地目录挂载实现MySQL容器数据目录、配置文件、初始化脚本的目录挂载。

以本机Ubuntu为例

```bash
docker run -d \
--name mysql \
-p 3307:3306 \
-e MYSQL_ROOT_PASSWORD=123 \
-e TZ=Asia/Shanghai \
-v /home/ulnx/docker_data_test/mysql/data:/var/lib/mysql \
-v /home/ulnx/docker_data_test/mysql/init:/docker-entrypoint-initdb.d \
-v /home/ulnx/docker_data_test/mysql/conf:/etc/mysql/conf.d \
mysql:8.0.43
```



#### 小结

![image-20260625114233505](Images/image-20260625114233505.png)



### 自定义镜像

#### 镜像结构

镜像之所以能让我们快速跨操作系统部署应用而忽略其运行环境、配置，就是因为镜像中包含了程序运行需要的系统函数库、环境、配置、依赖。

因此，自定义镜像本质就是依次准备好程序运行的基础环境、依赖、应用本身、运行配置等文件，并且打包而成。



打包镜像也是分成这么几步：

- 准备Linux运行环境（java项目并不需要完整的操作系统，仅仅是基础运行环境即可）
- 安装并配置JDK
- 拷贝jar包
- 配置启动脚本

上述步骤中的每一次操作其实都是在生产一些文件（系统运行环境、函数库、配置最终都是磁盘文件），所以**镜像就是一堆文件的集合**。



Docker在构建镜像的过程时，并不会一次性将上述所涉及到的所有文件打到一个包中，而是进行了分步操作（也就是分层），每一步都有独立的包，多个包就构成了一个完整的Docker镜像。

但需要注意的是，镜像文件不是随意堆放的，而是按照操作的步骤分层叠加而成，每一层形成的文件都会单独打包并标记一个唯一id，称为**Layer**（**层**）。这样，如果我们构建时用到的某些层其他人已经制作过，就可以直接拷贝使用这些层，而不用重复制作（分层的好处就是：便于复用）。

![image-20260625120525815](Images/image-20260625120525815.png)

那么该如何入手呢？

对于镜像的构建，只需要去描述这个镜像的基本结构，然后可以直接通过一条指令，将该镜像构建出来

如何描述镜像的基本结构？Dockerfile

#### Dockerfile

​	Dockerfile就是一个文本文件，其中包含一个个的指令（Instruction），用指令来说明要执行什么操作来构建镜像。将来Docker可以根据Dockerfile帮我们构建镜像。

由于制作镜像的过程中，需要逐层处理和打包，比较复杂，所以Docker就提供了自动打包镜像的功能。我们只需要将打包的过程，每一层要做的事情用固定的语法写下来，交给Docker去执行即可。而这种记录镜像结构的文件就称为**Dockerfile**。

****

常见的指令：

| **指令**       | **说明**                                     | **示例**                     |
| :------------- | :------------------------------------------- | :--------------------------- |
| **FROM**       | 指定基础镜像                                 | `FROM centos:7`              |
| **ENV**        | 设置环境变量，可在后面指令使用               | `ENV key value`              |
| **COPY**       | 拷贝(宿主机)本地文件到镜像的指定目录         | `COPY ./xx.jar /tmp/app.jar` |
| **RUN**        | 执行Linux的shell命令，一般是安装过程的命令   | `RUN yum install gcc`        |
| **EXPOSE**     | 指定容器运行时监听的端口，是给镜像使用者看的 | EXPOSE 8080                  |
| **ENTRYPOINT** | 镜像中应用的启动命令，容器运行时调用         | ENTRYPOINT java -jar xx.jar  |



#### 基本实现

基于Ubuntu22.04基础镜像，利用Dockerfile描述镜像结构(仅测试用，一般情况不会用ubuntu22.04镜像)

```powershell
# 基础镜像：Ubuntu 22.04 官方镜像，自动匹配arm64架构
FROM ubuntu:22.04

# 设置时区，避免Java程序时区异常
ENV TZ=Asia/Shanghai

# 安装基础依赖、配置时区、清理apt缓存减小镜像体积
RUN apt update && \
    apt install -y tzdata tar && \
    ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && \
    echo $TZ > /etc/timezone && \
    rm -rf /var/lib/apt/lists/*

# 创建JDK安装目录
RUN mkdir -p /opt/jdk

# 复制本地JDK压缩包，解压后统一重命名，删除压缩包减少镜像层数
COPY jdk-21_linux-aarch64_bin.tar.gz /opt/jdk/
RUN tar -zxf /opt/jdk/jdk-21_linux-aarch64_bin.tar.gz -C /opt/jdk/ && \
    mv /opt/jdk/jdk-* /opt/jdk/jdk-21 && \
    rm /opt/jdk/jdk-21_linux-aarch64_bin.tar.gz

# 配置Java环境变量
ENV JAVA_HOME=/opt/jdk/jdk-21
ENV PATH=$JAVA_HOME/bin:$PATH

# 创建应用工作目录
RUN mkdir -p /app

# 复制业务jar包到镜像内
COPY app.jar /app/app.jar

# 设置容器默认工作目录
WORKDIR /app

# 暴露服务端口，根据你的项目实际端口修改，SpringBoot默认8080
EXPOSE 8080

# 容器启动命令，执行jar包
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Dockerfile文件编写好了之后，就可以使用如下命令来构建镜像了。

```PowerShell
docker build -t 镜像名 .
```

- `-t` ：是给镜像起名，格式依然是repository:tag的格式，不指定tag时，默认为latest
- `. ` ：是指定Dockerfile所在目录，如果就在当前目录，则指定为"."



小结

![image-20260625143419115](Images/image-20260625143419115.png)

### 网络

默认情况下，所有容器都是以桥接(bridge)方式连接到Docker到一个虚拟网桥上

![image-20260625145934145](Images/image-20260625145934145.png)



但是，容器的网络IP是一个虚拟的IP，它的值并不固定且与某一个容器绑定，可能把容器重启之后，其IP就变了。

​	那么这个时候就需要自定义网络（自行创建的虚拟网卡）。

在创建容器的时候就连接到自定义网络，当多个容器都连接到自定义网络后，容器之间进行通信就可以直接通过<span style="color:red;">容器的名字</span>进行。

****

常见命令

docker network 开头

| **命令**                  | **说明**                 |
| :------------------------ | :----------------------- |
| docker network create     | 创建一个网络             |
| docker network ls         | 查看所有网络             |
| docker network rm         | 删除指定网络             |
| docker network prune      | 清除未使用的网络         |
| docker network connect    | 使指定容器连接加入某网络 |
| docker network disconnect | 使指定容器连接离开某网络 |
| docker network inspect    | 查看网络详细信息         |



****

案例(参考heima教案)

```powershell
# 1.首先通过命令创建一个网络
docker network create tlias-net

# 2.然后查看网络
docker network ls

# 结果：
NETWORK ID     NAME      DRIVER    SCOPE
639bc44d0a87   bridge    bridge    local
403f16ec62a2   tlias-net     bridge    local
0dc0f72a0fbb   host      host      local
cd8d3e8df47b   none      null      local
# 其中，除了tlias-net以外，其它都是默认的网络


# 3.让 myapp 和 mysql 都加入该网络
# 3.1.mysql容器，加入 tlias-net 网络
docker network connect tlias-net mysql

# 3.2.myapp容器，也就是我们的java项目, 加入 itheima 网络
docker network connect tlias-net myapp


# 4.进入dd容器，尝试利用别名访问db
# 4.1.进入容器
docker exec -it myapp bash

# 4.2.用容器名访问，能通就行
ping mysql
```





## 4.项目部署

### 服务端部署

部署tlias项目

1、创建自定义网络

```bash
docker network create tlias-network
```

2、准备MySQL容器，并创建tlias数据库及表结构。（已完成，参考《挂载本地目录或文件》）

```bash
# 将已有的mysql容器加入自定义网络
docker network connect tlias-network mysql
```

3、准备tlias项目镜像，部署在Docker容器，运行测试

​	a、修改tlias项目的配置文件，修改数据库服务地址及logback日志文件存放地址，打jar包

​	b、编写Dockerfile文件(阿里云accessKey别忘了)

​	c、构建Docker镜像

​	d、部署Docker容器



Dockerfile

```dockerfile
# 基础镜像：Eclipse Temurin JDK21（官方维护，轻量且合规）
FROM eclipse-temurin:21-alpine

# 设置环境变量
ENV ALIYUN_OSS_ACCESS_KEY_ID=xxx
ENV ALIYUN_OSS_ACCESS_KEY_SECRET=xxx

#统一编码
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

# 创建应用目录
RUN mkdir -p /tlias
WORKDIR /tlias

# 复制应用 JAR 文件到容器
COPY  tlias.jar  tlias.jar

# 暴露端口
EXPOSE 8080

# 运行命令
ENTRYPOINT ["java","-jar","/tlias/tlias.jar"]
```

构建镜像

```bash
# 构建镜像，命名为tlias:1.0（可自定义标签）
docker build -t tlias:1.0 .
```

创建容器

```bash
docker run -d \
  --name tlias-server \
  --network tlias-network \  
  -p 8080:8080 \  
  tlias:1.0
```



如果此时想查看该容器的运行日志

```bash
docker logs -f tlias-server
```



### 前端部署

部署tlias前端项目

创建一个新的Nginx容器（挂载本地目录静态资源）

```bash
docker run -d \
  --name tlias-nginx \
  --network tlias-network \
  -p 80:80 \
  -v /home/ulnx/tlias-docker-nginx/html:/usr/share/nginx/html \
  -v /home/ulnx/tlias-docker-nginx/conf/nginx.conf:/etc/nginx/nginx.conf \
  --restart=always \
  nginx:1.18.0
```



前后端项目都部署完毕，也能正常访问查看数据且能上传图片至阿里云OSS

```bash
ulnx@ubuntu-22-04:~/tlias-docker-nginx/html$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                                                    NAMES
43e735092959   nginx:1.18.0   "/docker-entrypoint.…"   5 minutes ago    Up 5 minutes    0.0.0.0:80->80/tcp, [::]:80->80/tcp                      tlias-nginx
3908fd713483   tlias:1.0      "java -jar /tlias/tl…"   59 minutes ago   Up 59 minutes   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp              tlias-server
15337375b510   mysql:8.0.43   "docker-entrypoint.s…"   6 hours ago      Up 6 hours      33060/tcp, 0.0.0.0:3307->3306/tcp, [::]:3307->3306/tcp   mysql
ulnx@ubuntu-22-04:~/tlias-docker-nginx/html$
```



### DockerCompose

#### 概要

部署一个简单的java项目，其中包含3个容器：

- MySQL
- Nginx
- Java项目

稍微复杂的项目，其中还会有各种各样的其它中间件，需要部署的东西远不止3个。如果还像之前那样手动的逐一部署，就太麻烦了。

之前的方式缺点有两个：繁琐+不便于统一管理

而Docker Compose就可以帮助我们实现**多个相互关联的Docker容器的快速部署**。它允许用户通过一个单独的 docker-compose.yml 模板文件（YAML 格式）来定义一组相关联的应用容器。

![image-20260625184150706](Images/image-20260625184150706.png)

上图以nginx为例。

基于DockerCompose.yml配置文件在配置容器信息的时候，其实就是将我们之前所执行的命令，挪到了yml这份配置文件中

如图可知，参数之间的对比如下表格所示；

| **docker run 参数** | **docker compose 指令** | **说明**   |
| :------------------ | :---------------------- | :--------- |
| --name              | container_name          | 容器名称   |
| -p                  | ports                   | 端口映射   |
| -e                  | environment             | 环境变量   |
| -v                  | volumes                 | 数据卷配置 |
| --network           | networks                | 网络       |



#### 常用命令

语法：`docker compose [OPTIONS] [COMMAND]`

其中，OPTIONS和COMMAND都是可选参数，比较常见的有：

| **类型** | **参数或指令** | **说明**                                                     |
| :------- | :------------- | :----------------------------------------------------------- |
| Options  | -f             | 指定compose文件的路径和名称                                  |
|          | -p             | 指定project名称。project就是当前compose文件中设置的多个service的集合，是逻辑概念 |
| Commands | up             | 创建并启动所有service容器                                    |
|          | down           | 停止并移除所有容器、网络                                     |
|          | ps             | 列出所有启动的容器                                           |
|          | logs           | 查看指定容器的日志                                           |
|          | stop           | 停止容器                                                     |
|          | start          | 启动容器                                                     |
|          | restart        | 重启容器                                                     |
|          | top            | 查看运行的进程                                               |
|          | exec           | 在指定的运行中容器中执行命令                                 |







#### 改造项目

那么了解基本的实现之后，就把我们的项目改造成用docker-compose.yml配置

涉及到的服务：MySQL数据库，服务端、前端nginx

步骤：

1、准备资源（tlias.sql、jdk21、jar包、Dockerfile、前端静态资源、nginx.conf）

2、准备docker-compose.yml配置文件

3、基于DockerCompse快速构建项目



准备工作：把之前已经部署好的容器以及网络删除掉

![image-20260625201217796](Images/image-20260625201217796.png)



1、将文件上传好

![image-20260625200726004](Images/image-20260625200726004.png)

2、yaml配置文件写好

```yaml
services:
  mysql:
    image: mysql:8.0.43
    container_name: mysql
    ports:
      - "3307:3306"
    environment:
      TZ: Asia/Shanghai
      MYSQL_ROOT_PASSWORD: 123
    volumes:
      - "/home/ulnx/tlias-docker/tlias-docker-mysql/conf:/etc/mysql/conf.d"
      - "/home/ulnx/tlias-docker/tlias-docker-mysql/data:/var/lib/mysql"
      - "/home/ulnx/tlias-docker/tlias-docker-mysql/init:/docker-entrypoint-initdb.d"
    networks:
      - tlias-net
  tlias:
    build: 
      context: ./tlias-docker-app
      dockerfile: Dockerfile
    container_name: tlias-server
    ports:
      - "8080:8080"
    networks:
      - tlias-net
    depends_on:
      - mysql
    environment:
      - ALIYUN_OSS_ACCESS_KEY_ID=
      - ALIYUN_OSS_ACCESS_KEY_SECRET=
  nginx:
    image: nginx:1.18.0
    container_name: nginx-tlias
    ports:
      - "80:80"
    volumes:
      - "/home/ulnx/tlias-docker/tlias-docker-nginx/conf/nginx.conf:/etc/nginx/nginx.conf"
      - "/home/ulnx/tlias-docker/tlias-docker-nginx/html:/usr/share/nginx/html"
    depends_on:
      - tlias
    networks:
      - tlias-net
networks:
  tlias-net:
    name: tlias-network
```

3、开始构建

后台构建加个 -d即可

```bash
docker compose up -d
```

![image-20260625201349057](Images/image-20260625201349057.png)

![image-20260625201430526](Images/image-20260625201430526.png)



想停止该项目则使用：`docker compose down`

![image-20260625201945364](Images/image-20260625201945364.png)



