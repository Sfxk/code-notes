# 初识Redis

Redis是一种键值型的NoSql数据库，这里有两个关键字：

- 键值型

- NoSql

其中**键值型**，是指Redis中存储的数据都是以key、value对的形式存储，而value的形式多种多样，可以是字符串、数值、甚至json：

![6U1Rhxo](Images/6U1Rhxo.png)

而NoSql则是相对于传统关系型数据库而言，有很大差异的一种数据库。

## 1.NoSQL概要以及差异

**NoSql**可以翻译做Not Only Sql（不仅仅是SQL），或者是No Sql（非Sql的）数据库。是相对于传统关系型数据库而言，有很大差异的一种特殊的数据库，因此也称之为**非关系型数据库**。

### 结构化与非结构化

对于关系型数据库算结构化数据，每一张表都有严格的约束信息：字段名、字段数据类型、字段约束等等信息，插入的数据必须遵守这些约束

而且关系型数据库几乎在设计之初就得确定结构，后续绝大数情况都不会再变更

![image-20260702101456267](Images/image-20260702101456267.png)

****

而NoSql则对数据库格式没有严格约束，往往形式松散，自由。

可以是键值对型、文档型、图格式等

![image-20260702101817396](Images/image-20260702101817396.png)

### 关联与非关联

传统数据库（关系型数据库）的表与表直接往往存在关联，例如外键

![image-20260702102342098](Images/image-20260702102342098.png)

而非关系型数据库不存在关联关系，要维护关联关系要么靠代码中的业务逻辑，要么靠数据之间的耦合

![image-20260702102527147](Images/image-20260702102527147.png)

此处要维护“张三”的订单与商品“荣耀”和“小米11”的关系，不得不冗余的将这两个商品保存在张三的订单文档中，不够优雅。还是建议用业务来维护关联关系。

### 查询方式

传统关系型数据库会基于Sql语句做查询，语法有统一标准；

而不同的非关系数据库查询语法差异极大，五花八门各种各样。

![image-20260702102850493](Images/image-20260702102850493.png)

### 事务

关系型数据库能满足事务ACID的原则

但非关系型数据库往往**不支持事务**，或者不能严格保证ACID的特性，只能实现基本的一致性。（BASE理论）



### 小结

![image-20260702103936581](Images/image-20260702103936581.png)

- 存储方式
  - 关系型数据库基于磁盘进行存储，会有大量的磁盘IO，对性能有一定影响
  - 非关系型数据库，他们的操作更多的是依赖于内存来操作，内存的读写速度会非常快，性能自然会好一些

* 扩展性
  * 关系型数据库集群模式一般是主从，主从数据一致，起到数据备份的作用，称为垂直扩展。
  * 非关系型数据库可以将数据拆分，存储在不同机器上，可以保存海量数据，解决内存大小有限的问题。称为水平扩展。
  * 关系型数据库因为表之间存在关联关系，如果做水平扩展会给数据查询带来很多麻烦



## 2.Redis概要

Redis诞生于2009年全称是**Re**mote  **D**ictionary **S**erver 远程词典服务器，是一个基于内存的键值型NoSQL数据库。

**特征**：

- 键值（key-value）型，value支持多种不同数据结构，功能丰富
- 单线程，每个命令具备原子性
- 低延迟，速度快（基于内存、IO多路复用、良好的编码）。
- 支持数据持久化
- 支持主从集群、分片集群
- 支持多语言客户端

Redis的官方网站地址：`https://redis.io/`

## 3.安装Reids

官方安装Redis7完整版本的教程：`https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-stack/`

官方安装Redis7开源版本的教程：`https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/`



注意：我这里安装的是**完整的 Redis Stack 增强版**，不是原生OSS标准版。安装方式和配置文件信息有较大差异。

<span style="color:red;">**个人建议还是安装原生OSS标准版，增强版我踩的坑挺多的**</span>。

### macOS(完整版)

这里选用Reids7.2.0-v11。因为目前macOS的Redis7.2版本最新就是v11

官方安装教程：

```html
https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-stack/mac-os/
```

准备工作，建议先检查系统中是否已经存在Redis，有就先卸载

```bash
brew uninstall redis-stack redis-stack-server redis-stack-redisinsight 2>/dev/null
brew cleanup -s
rm -rf "$(brew --cache)/Cask/redis-stack-server"*
rm -rf "$(brew --cache)/Cask/redis-stack-redisinsight"*
```

将Redis资源库加到homebrew中

```bash
# homebrew添加redis资源库
brew tap redis-stack/redis-stack
# 然后信任该资源库
brew trust --cask redis-stack/redis-stack
```

可以寻找目前仓库里比较新的Redis版本

```bash
# 切换到homebrew-cask仓库目录
cd "$(brew --repo homebrew/cask)"
# 寻找目前仓库里最近20个版本
git log --oneline Casks/redis-stack-server.rb | head -20
```

选择你要下的版本，我选的是v11。如果不想选择版本，直接**`brew install redis-stack`**最新版本

```bash
# 切换到7.2.0-v11分支中（使用上述命令会显示hash值，切换就会用到他）
git checkout 5d250f8
# 然后回到本地安装
cd ~
brew install redis-stack
```

如果mac首次安装，需要检查PATH变量包含Reidis Stack安装的位置

```bash
echo $PATH
```

确认输出是否包含 `/opt/homebrew/bin`（Apple 芯片 Mac）或 `/usr/local/bin`（Intel Mac）。
我这边就属于正常

![image-20260701190306717](Images/image-20260701190306717.png)

把homebrew切换主分支，不切回会影响brew使用

```bash
cd "$(brew --repo homebrew/cask)"
# 切回主分支
git checkout master
# 验证 ：输出* master就切回了
git branch
```

锁定版本（可选）

```bash
brew pin --cask redis-stack
# 验证：输出里能看到 redis-stack，就说明已经锁定
brew list --pinned
# 解锁
brew unpin --cask redis-stack
```

![image-20260701185749527](Images/image-20260701185749527.png)

安装成功的界面

验证版本

```bash
# 查看服务端版本
redis-server --version

# 查看客户端版本
redis-cli --version
```

启动和关闭Redis

```bash
# 前台启动 Redis 服务（窗口关闭服务就停止，方便看日志）
redis-stack-server
# 后台启动，输出日志位置可自选
nohup redis-stack-server > /Users/zy/SoftwareTemp/redis-stack.log 2>&1 &

# 停止服务 :自动保存数据再退出，不会丢数据
redis-cli shutdown
# 强制停止
pkill redis-stack-server
```

记录一下通过此种方式安装的Redis各相关路径

| 类别           | 路径                                                         | 说明                                                         |
| :------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| 主配置文件     | `/etc/redis-stack.conf`                                      | 默认使用内置配置，文件不存在时可手动创建，启动时会自动加载   |
| 数据持久化目录 | 以 `redis-cli CONFIG GET dir`输出为准<br />本机mac目录：`/opt/homebrew/var/db/redis-stack` | 默认通常为 `/usr/local/var/db/redis-stack/`，存放 RDB/AOF 持久化文件 |
| 可执行命令目录 | `/opt/homebrew/bin/`                                         | 已加入系统 PATH，可直接执行 `redis-cli`、`redis-stack-server` 等命令 |
| 扩展模块目录   | `/opt/homebrew/opt/redis-stack/lib/`                         | 存放 ReJSON、全文搜索、布隆过滤器等 Stack 专属模块文件       |
| 运行日志文件   | 以`redis-cli CONFIG GET logfile`输出为准<br />               | 服务运行日志、报错信息等                                     |

#### 远程连接

Redis默认只能本地连接。需要开启远程连接：**先设密码 → 再放开 bind → 关闭保护模式**。





### Ubuntu(完整版)

目前最新是v20，但我为了和本机mac保持一致，选择了同样的Reids7.2.0-v11

官方安装教程：

```html
https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-stack/linux/
```

准备工作：我建议先检查系统中是否已经存在Redis，有就先卸载

```bash
# 1、停止服务
sudo systemctl stop redis-stack-server
sudo systemctl disable redis-stack-server
# 2、卸载包
sudo apt-get purge redis-stack-server
sudo apt-get purge redis-stack-\*
# 3、purge只清包管理里的文件，数据目录 /var/lib/redis-stack和日志默认不动，要的话自己删：
sudo rm -rf /var/lib/redis-stack
sudo rm -rf /etc/redis-stack      # 配置文件，purge 其实已清，保险再看一眼
sudo rm -rf /var/log/redis-stack  # 日志
# 4、清理相关依赖
sudo apt-get autoremove
```



将Redis的存储库添加到apt索引中

```bash
# 安装依赖
sudo apt-get install lsb-release curl gpg
# 导入GPG密钥
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
# 设置权限
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
# 添加软件源
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
# 更新apt
sudo apt-get update
```

然后可以寻找目前仓库里所有的Redis版本

```bash
apt-cache policy redis-stack-server
```

选择你要下的版本，我选的是v11。如果不想选择版本，直接**`sudo apt-get install redis-stack-server`**最新版本

```bash
sudo apt-get install redis-stack-server=7.2.0-v11
```

如果和我一样下载的是非最新7.4版本，就需要锁住版本

```bash
# 装完记得 hold，防止 upgrade 被拉到 7.4
sudo apt-mark hold redis-stack-server
# 解锁
sudo apt-mark unhold redis-stack-server
```

启动并验证

```bash
sudo systemctl start redis-stack-server
sudo systemctl status redis-stack-server
redis-cli ping
```

![image-20260701163601398](Images/image-20260701163601398.png)

最后可以设置开机自启

```bash
# 开启开机自启
sudo systemctl enable redis-stack-server
# 关闭开机自启
sudo systemctl disable redis-stack-server
```

最后记录一下通过此种方式安装的Redis各相关路径

| 类别             | 路径                                             | 说明                                       |
| :--------------- | :----------------------------------------------- | :----------------------------------------- |
| 主配置文件       | `/etc/redis-stack.conf`                          | 所有核心参数在此修改，修改后需重启服务生效 |
| 数据持久化目录   | `/var/lib/redis-stack/`                          | RDB、AOF 持久化文件的默认存放位置          |
| 运行日志文件     | `/var/log/redis-stack/redis-stack-server.log`    | 服务运行日志、报错信息都在这里             |
| 可执行命令目录   | `/opt/redis-stack/bin/`                          | 已加入系统 PATH，可直接执行命令            |
| 扩展模块目录     | `/opt/redis-stack/lib/`                          | 存放所有 Stack 专属扩展模块的 `.so` 文件   |
| 系统服务配置文件 | `/etc/systemd/system/redis-stack-server.service` | systemd 服务的定义文件                     |



#### 远程连接

Redis默认只能本地连接。需要开启远程连接：**先设密码 → 再放开 bind → 关闭保护模式**。

```bash
# 编辑redis-stack的配置文件
# 如果 /etc/redis-stack.conf 不存在，就新建一个；如果已经存在，直接编辑即可：
sudo vim /etc/redis-stack.conf
```

在编辑配置文件前记得确保下面提到的目录都存在，不存在则手动创建，否则会启动报错

```bash
# 以创建日志目录为例
sudo mkdir -p /var/log/redis-stack
# 授权：你的服务默认用 nobody 用户运行，给对应权限
# 这个用户的由来：保持和数据目录的用户 / 用户组一致。
# 可以执行 ls -ld /var/lib/redis-stack 查看数据目录的所有者
ls -ld /var/lib/redis-stack

sudo chown nobody:nogroup /var/log/redis-stack
```

编辑配置文件(新增追加，如有重复则保留一个)

```conf
# 1. 监听所有网卡，允许远程连接（默认 127.0.0.1 仅本地访问）
bind 0.0.0.0

# 2. 关闭保护模式（开启远程必须配合密码使用）
protected-mode no

# 3. 设置连接密码（必须配置，否则暴露网络会被快速扫描入侵）
requirepass 密码

# 4. 数据持久化存储目录（保持 Redis Stack 默认路径）
dir /var/lib/redis-stack

# 5. 日志文件路径（方便后续排查问题）
logfile /var/log/redis-stack/redis-stack-server.log

# 6. 服务端口（默认 6379，无特殊需求无需修改）
#port 6379
```

修改 systemd 服务的启动命令，让 Redis 每次启动时自动加载上面的配置文件。

```bash
sudo vim /etc/systemd/system/redis-stack-server.service

# 找到 ExecStart= 开头的那一行，原本格式大致为：
ExecStart=/opt/redis-stack/bin/redis-server
# 在行尾加上配置文件路径，修改为：
ExecStart=/opt/redis-stack/bin/redis-server /etc/redis-stack.conf
# 如果原行还有其他启动参数，不要删除，只在末尾加空格 + 配置文件路径即可。
```

重载系统配置并重启服务

```bash
# 重载 systemd 服务配置
sudo systemctl daemon-reload

# 启动 Redis Stack 服务
sudo systemctl start redis-stack-server
```

验证

```bash
# 验证配置文件已被加载
redis-cli CONFIG GET config_file
```



防火墙开放Redis端口

```bash
sudo ufw allow 6379/tcp
sudo ufw reload
```





### Ubuntu(开源版)

准备工作：我建议先检查系统中是否已经存在Redis，有就先卸载

```bash
# 停止 Redis 服务
sudo systemctl stop redis-server
# 禁用开机自启
sudo systemctl disable redis-server
# 一次性卸载所有 Redis 相关包（元包、服务端、客户端工具）
sudo apt purge -y redis redis-server redis-tools
# 自动清理不再需要的依赖包
sudo apt autoremove -y
# 清理 apt 本地缓存
sudo apt clean
# 1. 删除原生 Redis 配置、数据、日志目录
sudo rm -rf /etc/redis
sudo rm -rf /var/lib/redis
sudo rm -rf /var/log/redis

# 2. 清除 Redis Stack 历史遗留文件（之前安装过的残留）
sudo rm -rf /etc/redis-stack.conf
sudo rm -rf /var/lib/redis-stack
sudo rm -rf /var/log/redis-stack
sudo rm -rf /opt/redis-stack

# 3. 删除可能存在的自定义 systemd 服务文件
sudo rm -f /etc/systemd/system/redis-server.service
sudo rm -f /etc/systemd/system/redis-stack-server.service

# 4. 删除日志轮转配置
sudo rm -f /etc/logrotate.d/redis-server
sudo rm -f /etc/logrotate.d/redis-stack-server
# 4、清理相关依赖
sudo apt-get autoremove

# 移除 6379 端口放行规则
sudo ufw delete allow 6379

# 确认规则已删除
sudo ufw status

# ===============验证
# 重载 systemd 配置，清除服务注册缓存
sudo systemctl daemon-reload

# 验证1：确认已无 Redis 相关安装包
dpkg -l | grep -i redis
# 正常结果：无任何输出

# 验证2：确认 Redis 命令已不存在
which redis-server
which redis-cli
# 正常结果：提示 not found 或无输出

# 验证3：确认服务已不存在
systemctl status redis-server
# 正常结果：提示 Unit redis-server.service could not be found.
```

添加官方源和密钥

```bash
sudo apt-get install lsb-release curl gpg
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
```

到这里如果不是和我一样需要Redis7.2版本可以直接运行命令安装最新Redis7:`sudo apt-get install redis`

需要Redis7.2则继续

```bash
# 查询可用的7.2具体版本（下面命令二选一）
apt-cache madison redis
apt-cache policy redis
```

安装命令（AI）

```bash
# 指定了相关依赖版本
sudo apt-get install \
  redis=6:7.2.14-1rl1~jammy1 \
  redis-server=6:7.2.14-1rl1~jammy1 \
  redis-tools=6:7.2.14-1rl1~jammy1

# 仅指定Redis版本
sudo apt-get install redis=6:7.2.14-1rl1~jammy1
```

锁定版本

```bash
sudo apt-mark hold redis redis-server redis-tools
```

验证

```bash
sudo apt-mark hold redis redis-server redis-tools
```

启动和自启

```bash
sudo systemctl enable redis-server
sudo systemctl start redis-server
```



#### 远程连接

修改配置文件：

修改监听地址+设置密码

```bash
sudo nano /etc/redis/redis.conf
```

```bash
# 监听地址修改
bind 0.0.0.0
# 设置密码
requirepass 密码
```



防火墙开放Redis端口

```bash
sudo ufw allow 6379/tcp
sudo ufw reload
```



常见Redis配置

```ini
# 直接禁用清空全库命令
rename-command FLUSHALL ""
# 直接禁用清空当前库命令
rename-command FLUSHDB ""
# 开启AOF持久化
appendonly yes
# AOF 刷盘策略
appendfsync everysec
# 设置最大内存上限
maxmemory 512mb
# 设置内存淘汰策略
maxmemory-policy allkeys-lru
# 慢日志配置
# 超过 10000 微秒（10毫秒）的命令计入慢日志
slowlog-log-slower-than 10000
# 最多保留 128 条慢日志
slowlog-max-len 128
# 数据库数量，设置为1，代表只使用1个库，默认有16个库，编号0~15
databases 1
```





## 4.Redis桌面客户端

### 命令行客户端

redis有三个命令：这里先记下作区分

- redis-cli：是redis提供的命令行客户端
- redis-server：是redis的服务端启动脚本
- redis-sentinel：是redis的哨兵启动脚本

****

Redis安装完成后就自带了命令行客户端：redis-cli，使用方式如下：

```sh
redis-cli [options] [commonds]
```

其中常见的options有：

- `-h 127.0.0.1`：指定要连接的redis节点的IP地址，默认是127.0.0.1
- `-p 6379`：指定要连接的redis节点的端口，默认是6379
- `-a 123321`：指定redis的访问密码 

其中的commonds就是Redis的操作命令，例如：

- `ping`：与redis服务端做心跳测试，服务端正常会返回`pong`

不指定commond时，会进入`redis-cli`的交互控制台:

![image-20260702173127920](Images/image-20260702173127920.png)



### 图形化桌面客户端

我这里用DataGrip

# Redis常见命令

## 1.5种常见数据结构

Redis是典型的key-value数据库，key一般是字符串，而value包含很多不同的数据类型：

![image-20260702175208569](Images/image-20260702175208569.png)

<span style="color:red;">不同的数据类型，操作的命令也不同</span>。

官方命令文档：`https://redis.io/docs/latest/commands/redis-7-2-commands/`。

基本类型：也就是五种常见的数据结构（String,Hash,List,Set,SortedSet）

可以通过<span style="color:red;">help [command]</span>查看一个命令的具体用法

## 2.通用命令

官方的概要

![image-20260702183247739](Images/image-20260702183247739.png)

通用命令适用于所有数据类型。常见的如下：

- KEYS key(键值对的键)..(可以填多个key的意思)
  - `KEYS *`：查看所有key
  - 查看符合模板的所有key
  - 不建议在生产环境设备上使用：数据量大的话会造成阻塞，无法执行其他命令
- DEL key..
  - 删除一个指定的key
  - 可以删一个，也可以删多个。不存在不报错
  - 返回值是删除的个数
- EXISTS key..
  - 判断key是否存在
- EXPIRE key seconds
  - 给一个key设置有效期，有效期到期时该key会被自动删除
  - 使用场景：比如登录验证码，有效期只有5分钟，那么就可以设置5分钟后自动删除
- TTL key
  - 查看一个KEY的剩余有效期（返回值是秒）
  - 一般与EXPIRE搭配使用
  - 返回值是`-1`的时候就表示是永久的
  - 返回值是`-2`表示：key已经被删除，或者过期失效，或者没被创建过
- PTTL key
  - 查看一个KEY的剩余有效期（返回值是毫秒）



## 3.Key的层级格式

​	Redis没有类似MySQL中的Table的概念，我们该如何区分不同类型的key呢？

例如，需要存储用户、商品信息到redis，有一个用户id是1，有一个商品id恰好也是1，此时如果使用id作为key，那就会冲突了，该怎么办？

​	我们可以通过给key添加前缀加以区分，不过这个前缀不是随便加的，有一定的规范：

​	<span style="color:red;">Redis的key允许有多个单词形成层级结构，多个单词之间用':'隔开</span>，格式如下：

```
	项目名:业务名:类型:id
```

这个格式并非固定，也可以根据自己的需求来删除或添加词条。这样以来，我们就可以把不同类型的数据区分开了。从而避免了key的冲突问题。

例如我们的项目名称叫 tlias，有user和product两种不同类型的数据，我们可以这样定义key：

- user相关的key：**tlias:user:1**

- product相关的key：**tlias:product:1**



如果Value是一个Java对象，例如一个User对象，则可以将对象序列化为JSON字符串后存储：

| **KEY**         | **VALUE**                                  |
| --------------- | ------------------------------------------ |
| tlias:user:1    | {"id":1,  "name": "Jack", "age": 21}       |
| tlias:product:1 | {"id":1,  "name": "小米11", "price": 4999} |

往Redis添加四个数据

```bash
127.0.0.1:6379> SET tlias:user:1 '{"id":1, "name":"Jack", "age": 21}'
OK
127.0.0.1:6379> SET tlias:user:2 '{"id":2, "name":"Rose", "age": 18}'
OK
127.0.0.1:6379> SET tlias:product:1 '{"id":1, "name":"小米11", "price": 4999}'
OK
127.0.0.1:6379> SET tlias:product:2 '{"id":2, "name":"荣耀6", "price": 2999}'
OK
127.0.0.1:6379> 
```

在桌面客户端查看，就能看出层级结构了

![image-20260702200656149](Images/image-20260702200656149.png)

datagrip需先在下图中设置分隔符

![image-20260702200626314](Images/image-20260702200626314.png)





## 4.不同数据结构的操作命令

### String类型

String类型，也就是<span style="color:red;">字符串类型</span>，是Redis中最简单的存储类型。

String结构是将对象序列化为JSON字符串后存储

其value是字符串，不过根据字符串的格式不同，又可以分为3类：

- string：普通字符串
- int：整数类型，可以做自增、自减操作
- float：浮点类型，可以做自增、自减操作

不管是哪种格式，底层都是字节数组形式存储，只不过是编码方式不同。字符串类型的最大空间不能超过512m.

![image-20260702191333493](Images/image-20260702191333493.png)

****

常见命令

String的常见命令有：

- SET key value（键值对）
  - 添加或者修改已经存在的一个String类型的键值对
- GET key
  - 根据key获取String类型的value
- MSET key value..
  - 批量添加多个String类型的键值对
- MGET key..
  - 根据多个key获取多个String类型的value
- INCR key
  - 让一个整型的key的值自增1，不存在则用0作为初始值
- INCRBY
  - 让一个整型的key的值自增（自减）并指定步长，不存在则用0作为初始值
    - 例如：incrby num 2：让num值自增2
    - 例如：incrby num -1：让num值自减1
- DECR key
  - 让一个整型的key的值自减1，不存在则用0作为初始值
- INCRBYFLOAT key 步长
  - 让一个浮点类型的数字自增并指定步长
- SETNX key value
  - 另一种写法：`SET key value NX`
  - 添加一个String类型的键值对，前提是这个key不存在，否则不执行
  - 似乎与分布式锁有关，后续再了解
- SETEX key seconds value
  - 另一种写法：`SET key value EX seconds`
  - 添加一个String类型的键值对，并且指定有效期





### Hash类型

Hash类型，也叫散列，其value是一个无序字典，类似于Java中的HashMap结构（也就是<span style="color:red;">哈希表</span>）。

String结构是将对象序列化为JSON字符串后存储，当需要修改对象某个字段时很不方便：

![image-20260703151054739](Images/image-20260703151054739.png)

Hash结构可以将对象中的每个字段独立存储，可以针对单个字段做CRUD：

![image-20260703151125326](Images/image-20260703151125326.png)

Hash的常见命令有：（和String对比，大部份就是前面多了H）

- HSET key field value
  - 添加或者修改hash类型key的field的值

- HGET key field
  - 获取一个hash类型key的field的值

- HMSET key field value..
  - 批量添加多个hash类型key的field的值

- HMGET key field..
  - 批量获取多个hash类型key的field的值

- HGETALL key
  - 获取一个hash类型的key中的所有的field和value
- HKEYS key
  - 获取一个hash类型的key中的所有的field
- HVALS key
  - 获取一个hash类型的key中所有的field的值
- HINCRBY key 步长
  - 让一个hash类型key的字段值自增并指定步长（步长为负数就是自减）
- HSETNX key field
  - 添加一个hash类型的key的field值，前提是这个field不存在，否则不执行



### List类型

Redis中的List类型与Java中的<span style="color:red;">LinkedList类似</span>，可以看做是一个<span style="color:red;">双向链表结构</span>（实际上要比这复杂）。既可以支持正向检索和也可以支持反向检索。

特征也与LinkedList类似：

- 有序
- 元素可以重复
- 插入和删除快
- 查询速度一般



使用场景：常用来存储一个有序数据，例如：朋友圈点赞列表，评论列表等。



List的常见命令有：（L左侧，R右侧）

- LPUSH key element.. 
  - 向列表左侧插入一个或多个元素
- LPOP key [count]
  - 移除并返回列表左侧的第一个元素，没有则返回nil
- RPUSH key element.. 
  - 向列表右侧插入一个或多个元素
- RPOP key [count]
  - 移除并返回列表右侧的第一个元素
- LRANGE key startIndex endIndex
  - 返回一段角标范围内的所有元素
- BLPOP和BRPOP
  - `BLPOP key [key..] timeout`
  - B是阻塞block的意思， timeout时间是秒
  - 与LPOP和RPOP类似，只不过在没有元素时等待指定时间，而不是直接返回nil



思考题

![image-20260703163642000](Images/image-20260703163642000.png)



### Set类型

Redis的Set结构与Java中的<span style="color:red;">HashSet类似</span>，可以看做是<span style="color:red;">一个value为null的HashMap</span>，因为也是一个hash表，因此具备与HashSet类似的特征：

- 无序

- 元素不可重复

- 查找快

- 支持交集、并集、差集等功能



Set的常见命令有：

- SADD key member.. 
  - 向set中添加一个或多个元素
- SREM key member.. 
  - 移除set中的指定元素
- SCARD key
  - 返回set中元素的个数
- SISMEMBER key member
  - 判断一个元素是否存在于set中
- SMEMBERS key
  - 获取set中的所有元素
- 上面是单个集合的操作，下面是多个集合间的操作
- SINTER key1 key2.. 
  - 求key1与key2的交集
- SDIFF key1 key2..
  - 求key1与key2的差集
- SUNION key1 key2..
  - 求key1和key2的并集

![L9vTv2X](Images/L9vTv2X.png)



小案例

![image-20260703170558229](Images/image-20260703170558229.png)



### SortedSet类型

Redis的SortedSet是一个可排序的set集合，与Java中的<span style="color:red;">TreeSet的功能有些类似</span>，但底层数据结构却差别很大（TreeSet底层是红黑树）

SortedSet中的每一个元素都带有一个score属性，可以基于score属性对元素排序，底层的实现是一个跳表（SkipList）加 hash表。

SortedSet具备下列特性：

- 可排序
- 元素不重复
- 查询速度快

因为SortedSet的可排序特性，经常被用来实现排行榜这样的功能。



SortedSet的常见命令有：

- ZADD key score member
  - 添加一个或多个元素到sorted set ，如果已经存在则更新其score值

- ZREM key member
  - 删除sorted set中的一个指定元素

- ZSCORE key member
  - 获取sorted set中的指定元素的score值

- ZRANK key member
  - 获取sorted set 中的指定元素的排名

- ZCARD key
  - 获取sorted set中的元素个数

- ZCOUNT key minScore maxScore（包含两端值）
  - 统计score值在给定范围内的所有元素的个数

- ZINCRBY key increment member
  - 让sorted set中的指定元素自增，步长为指定的increment值

- ZRANGE key minIndex maxIndex
  - 按照score排序后，获取指定排名范围内的元素

- ZRANGEBYSCORE key minScore maxScore
  - 按照score排序后，获取指定score范围内的元素

- ZDIFF、ZINTER、ZUNION
  - 求差集、交集、并集


注意：所有的排名默认都是<span style="color:red;">升序</span>，如果要降序则在命令的Z后面添加REV(reversal反转)即可，例如：

- **升序**获取sorted set 中的指定元素的排名：ZRANK key member

- **降序**获取sorted set 中的指定元素的排名：ZREVRANK key memeber



插入数据后可以看到，默认按升序排序

![image-20260703173044717](Images/image-20260703173044717.png)

小案例

![image-20260703175050810](Images/image-20260703175050810.png)



# Redis的Java客户端

官方客户端推荐链接：`https://redis.io/docs/latest/operate/rs/references/client_references/`

Redis客户端可以理解成 **Redis 版本的「JDBC 驱动」**。

Redis 本身是一个独立运行的服务端进程，通过 TCP 网络、基于 RESP 协议对外提供服务。

我们没法直接用 Java/Python 等代码去操作 Redis 内存里的数据，必须通过对应的客户端库来完成「网络连接、协议封装、命令发送、结果解析」这一整套流程。

简单说：

- 没有客户端：需要自己写 Socket 连接、手动拼 Redis 命令、手动解析返回结果，极其繁琐。
- 有了客户端：只需要调用 Java 方法（比如 `set("key","value")`），客户端会自动帮助完成所有底层网络通信和协议转换，和用 JDBC 操作 MySQL 的逻辑完全一致。

****

官网中推荐有两个客户端：分别用于同步和异步

​	[Jedis](https://redis.io/docs/latest/develop/clients/jedis/) (Synchronous) and [Lettuce](https://redis.io/docs/latest/develop/clients/lettuce/) (Asynchronous)。



官网里明确标注了两个官方推荐的**底层客户端**，再加上 Spring 生态的上层封装，一共三个是 Java 开发最常用的：

1. <span style="color:red;">Jedis</span>（老牌同步客户端）

- **定位**：Redis 最早、最经典的 Java 客户端，官网标注为「Synchronous 同步客户端」。

- 特点：

  - API 设计和 Redis 原生命令几乎一一对应，学习成本极低，看命令名就知道对应 Redis 的哪个操作。
  - 本身是**同步阻塞**模型，且实例线程不安全，生产环境（多线程下）必须配合连接池（Apache Commons Pool）使用。
  
- **适用场景**：早期 Java 项目、简单工具类项目、学习 Redis 命令时快速上手。

2. <span style="color:red;">Lettuce</span>（主流异步 / 响应式客户端）

- **定位**：现在的行业主流，官网标注为「Asynchronous 异步客户端」，Spring Boot 2.x 之后的默认 Redis 客户端。

- 特点：

  - 基于 Netty 实现，支持同步、异步、响应式（Reactive）三种编程模式。
  - 实例天然线程安全，一个连接实例可以在多线程下并发使用，不需要额外配连接池。
  - 支持高级特性：哨兵、集群、管道、发布订阅等支持都很完善。
  
- **适用场景**：现代 Spring Boot 项目、高并发场景、响应式编程。

3. <span style="color:red;">Spring Data Redis</span>（企业级上层封装）

- **定位**：它不是底层客户端，而是 Spring 生态对 Jedis / Lettuce 的**上层统一封装**，是 Java 企业开发的事实标准。

- 特点：

  - 底层可以自由切换 Jedis 或 Lettuce，业务代码完全不用改。
  - 提供了 `RedisTemplate`、`StringRedisTemplate` 工具类，封装了常见的 Redis 操作，还支持序列化、事务、流水线等高级能力。
  - 进一步提供了 `Redis Repository`，可以像操作 JPA 一样用对象化方式操作 Redis。
  
- **适用场景**：所有 Spring / Spring Boot 项目，90% 以上的 Java 企业项目都是用这套方案。



还有个Redisson

​	Redisson是在Redis基础上实现了分布式的可伸缩的java数据结构，例如Map、Queue等，而且支持跨进程的同步机制：Lock、Semaphore等待，比较适合用来实现特殊的功能需求。

![image-20260703190941818](Images/image-20260703190941818.png)



## 1.Jedis客户端

Redis官网的关于Jedis教程：`https://redis.io/docs/latest/develop/clients/jedis/`

1、引入依赖

```xml
<!-- Source: https://mvnrepository.com/artifact/redis.clients/jedis -->
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>5.2.0</version>
    <scope>compile</scope>
</dependency>
```

2、jedis使用demo

```java
package com.company.test;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import redis.clients.jedis.Jedis;

import java.util.Map;

public class JedisTest {

    Jedis jedis = null;

    @BeforeEach
    void before(){
        // 与Redis建立连接
        jedis = new Jedis("redis://192.168.79.128:6379");
        // 设置密码
        jedis.auth("密码");
        // 选择库
        jedis.select(0);
    }

    @Test
    void testString(){
        // 插入数据
        String result = jedis.set("jedis:demo:name2", "李四");
        System.out.println(result);
        // 获取数据
        String value = jedis.get("jedis:demo:name2");
        System.out.println(value);
    }

    @Test
    void testHash(){
        // 插入数据
        jedis.hset("user:1", "name", "Jack");
        jedis.hset("user:1", "age", "21");
        // 获取数据
        Map<String, String> result = jedis.hgetAll("user:1");
        System.out.println(result);
    }

    @AfterEach
    void after(){
        // 释放资源
        if (jedis != null){
            jedis.close();
        }
    }
}
```



### Jedis连接池

Jedis本身是线程不安全的，并且频繁的创建和销毁连接会有性能损耗，因此我们推荐大家使用Jedis连接池代替Jedis的直连方式。

```java
package com.company.utils;

import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import redis.clients.jedis.JedisPoolConfig;

import java.time.Duration;

public class JedisConnectionFactory {

    private static final JedisPool jedisPool;

    static {
        // 配置连接池参数
        JedisPoolConfig poolConfig = new JedisPoolConfig();
        // 设置最大连接数
        poolConfig.setMaxTotal(8);
        // 设置最大空闲连接数
        poolConfig.setMaxIdle(8);
        // 设置最小空闲连接数
        poolConfig.setMinIdle(0);
        // 获取连接的最大等待时间
        poolConfig.setMaxWait(Duration.ofMillis(1000));
        // 创建连接池
        jedisPool = new JedisPool(poolConfig, "192.168.79.128", 6379, 1000, "密码");
    }

    public static Jedis getJedis(){
        return jedisPool.getResource();
    }
}
```

测试类

在连接池中，对连接close是归还给连接池，而不是销毁

```java
package com.company.test;

import com.company.utils.JedisConnectionFactory;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import redis.clients.jedis.Jedis;

import java.util.Map;

public class JedisTest {

    Jedis jedis = null;

    @BeforeEach
    void before(){
        // 与Redis建立连接
//        jedis = new Jedis("redis://192.168.79.128:6379");
        jedis = JedisConnectionFactory.getJedis();
        // 设置密码
        jedis.auth("密码");
        // 选择库
        jedis.select(0);
    }

    @Test
    void testString(){
        // 插入数据
        String result = jedis.set("jedis:demo:name2", "李四");
        System.out.println(result);
        // 获取数据
        String value = jedis.get("jedis:demo:name2");
        System.out.println(value);
    }

    @Test
    void testHash(){
        // 插入数据
        jedis.hset("user:1", "name", "Tom");
        jedis.hset("user:1", "age", "21");
        // 获取数据
        Map<String, String> result = jedis.hgetAll("user:1");
        System.out.println(result);
    }

    @AfterEach
    void after(){
        // 释放资源
        if (jedis != null){
            jedis.close();
        }
    }
}
```







## 2.SpringDataRedis客户端

Redis官网的关于Lettuce教程：`https://redis.io/docs/latest/develop/clients/lettuce/`

Spring官网关于SpringData的链接：`https://spring.io/projects/spring-data`

### 概要

SpringData是Spring中数据操作的模块，包含对各种数据库的集成，

其中对Redis的集成模块就叫做SpringDataRedis，官网地址：`https://spring.io/projects/spring-data-redis`

- 提供了对不同Redis客户端的整合（Lettuce和Jedis）
- 提供了RedisTemplate统一API来操作Redis
- 支持Redis的发布订阅模型
- 支持Redis哨兵和Redis集群
- 支持基于Lettuce的响应式编程
- 支持基于JDK、JSON、字符串、Spring对象的数据序列化（简单理解就是变成字节数组，因为底层就是用字节数组存储）及反序列化
- 支持基于Redis的JDKCollection实现



### 快速入门

SpringDataRedis中提供了RedisTemplate工具类，其中封装了各种对Redis的操作。并且将不同数据类型的操作API封装到了不同的类型中：

![image-20260704114705975](Images/image-20260704114705975.png)

1、引入依赖

```xml
<!--redis依赖-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<!--连接池依赖-->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

2、配置文件

这里lettuce的pool一定要配置才会生效，虽然有默认值但没配置默认值也不会生效

```yaml
spring:
  redis:
    host: 192.168.79.128
    port: 6379
    password: 
    database: 0
    lettuce:
      pool:
        max-active: 8   # 最大连接
        max-idle: 8     # 最大空闲连接
        min-idle: 0     # 最小空闲连接
        max-wait: 100ms # 连接等待时间(ms)
```

3、注入RedisTemplate

```java
@Autowired
private RedisTemplate redisTemplate;
```

4、测试类

这里需要注意，`RedisTemplate` 出厂默认对 **key、value 全部使用 `JdkSerializationRedisSerializer`（JDK 序列化器）**

在桌面客户端无法直接解析JDK序列化的二进制内容，会把字节转成 `\xac\xed\x00\x05` 这种十六进制转义形式显示，看起来像乱码。

```java
package com.company;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.data.redis.core.RedisTemplate;

@SpringBootTest
class RedisDemoApplicationTests {

    @Autowired
    private RedisTemplate redisTemplate;

    @Test
    void testString() {
        // 插入String类型数据
        redisTemplate.opsForValue().set("string:demo:1", "张三");
        // 获取该数据
        Object name = redisTemplate.opsForValue().get("string:demo:1");
        System.out.println("name = " + name);
    }

}
```

![image-20260704151506625](Images/image-20260704151506625.png)



### 自定义序列化

#### SpringDataRedis的默认序列化方式

在快速入门中，可以发现`redisTemplate.opsForValue().set("string:demo:1", "张三");`该方法存入的数据，并不是字符串

![image-20260704152214622](Images/image-20260704152214622.png)

实际上是Object的类型。

SpringDataRedis可以接收任何类型的对象，然后帮我们转成redis可以处理的字节。

这里存入的"string:demo:1"和"张三"都被当成了Java对象，而redisTemplate底层的默认处理方式是JDK序列化

如下图所示，查看源码可知

![image-20260704152558536](Images/image-20260704152558536.png)

而该Jdk序列化默认使用的是ObjectOutputStream

这个流的作用就是把Java对象转成字节

![image-20260704153131937](Images/image-20260704153131937.png)



##### 缺点

RedisTemplate可以接收任意Object作为值写入Redis，只不过写入前会把Object序列化为字节形式，默认是采用JDK序列化，得到的结果是这样的：

![image-20260704153608038](Images/image-20260704153608038.png)

缺点：

​	可读性差

​	内存占用较大

所以这个时候就需要我们自定义序列化了



#### 自定义序列化实现

首先查看RedisSerializer序列化器里都有哪些实现

![image-20260704154354558](Images/image-20260704154354558.png)

如果只是字符串，那么可以直接使用`StringRedisSerializer`，这个序列化就是专门用来处理字符串的

而一般情况下，我们的（Redis中的key和value）key都是字符串，所以可以使用`StringRedisSerializer`序列化

而value不一定是字符串，有可能是对象，此时就可以使用`GenericJackson2JsonRedisSerializer`序列化



具体实现代码

```java
package com.company.redis.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory){
        // 创建RedisTemplate对象
        RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
        // 设置连接工厂
        redisTemplate.setConnectionFactory(connectionFactory);
        // 设置Key的序列化
        // key使用字符串序列化
        redisTemplate.setKeySerializer(RedisSerializer.string());
        redisTemplate.setHashKeySerializer(RedisSerializer.string());
        // 设置Value的序列化
        // value使用json序列化
        redisTemplate.setValueSerializer(RedisSerializer.json());
        redisTemplate.setHashValueSerializer(RedisSerializer.json());

        // SpringBean生命周期的标准初始化，目的是：手动调用可以在 Bean 创建的瞬间就完成校验，启动时立刻发现配置错误
        redisTemplate.afterPropertiesSet();
        // 返回
        return redisTemplate;
    }

}
```

两个静态方法本质都是new了一个string序列化器和json序列化器

只有需要定制场景（比如统一日期格式等）才需要手动new一个出来，否则直接默认即可

![image-20260704161043873](Images/image-20260704161043873.png)



![image-20260704161053766](Images/image-20260704161053766.png)



引入依赖Jackson Json序列化依赖（这里因为创建SpringBoot的时候没有选择web-starter）

通常情况下选择了web-starter就会自带这个

```xml
<!-- Jackson JSON序列化依赖 -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
</dependency>
```

****

自定义序列化后，运行测试类(存入String和User对象)查看结果

key被字符串序列化了，value也被json序列化了，符合预期

![image-20260704163057038](Images/image-20260704163057038.png)

从这里还可以看到，这里多了个`@Class`属性，它的值是`com.company.pojo.User`，这里其实对应的就是User类的字节码名称

目的是为了：查询时实现自动反序列化。



### StringRedisTemplate

在自定义序列化中，JSON序列化方式可以满足需求，但是在为了在反序列化时知道对象的类型，JSON序列化器会将类的class类型写入json结果中，存入Redis，这会带来额外的内存开销。

如果为了节省内存空间，那么就不能使用JSON序列化器来处理value

而是统一使用string序列化器，不过这就要求只能存储string类型的key和value了。

如果要存Java对象，那么就得<span style="color:red;">手动完成对象的序列化和反序列化</span>。

![image-20260704164357762](Images/image-20260704164357762.png)

在这种方式下，则直接使用`StringRedisTemplate`类即可，它的key和value的序列化方式默认就是String方式。



#### 基本实现

ObjectMapper是Spring默认使用的Jackson库，负责JSON与Java对象之间的相互转换

```java
package com.company;

import com.company.pojo.User;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.data.redis.core.StringRedisTemplate;

@SpringBootTest
public class RedisStringTests {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;


    private static final ObjectMapper objectMapper = new ObjectMapper();

    @Test
    void testString(){
        // 存
        stringRedisTemplate.opsForValue().set("string:demo:3", "赵六");
        // 取
        String s = stringRedisTemplate.opsForValue().get("string:demo:3");
        System.out.println("string:demo:3的value值："+s);
    }

    @Test
    void testUser() throws JsonProcessingException {
        // 创建一个对象
        User user = new User("田七", 27);
        // 手动序列化
        String s = objectMapper.writeValueAsString(user);
        // 手动序列化后再存入redis
        stringRedisTemplate.opsForValue().set("user:demo:2", s);
        // 读取s
        String jsonUser = stringRedisTemplate.opsForValue().get("user:demo:2");
        System.out.println("直接获取的结果："+jsonUser);
        // 手动反序列化
        User u = objectMapper.readValue(jsonUser, User.class);
        System.out.println("反序列化后的结果："+u);
    }

}
```

运行结果如下图所示

![image-20260704171857049](Images/image-20260704171857049.png)



### 序列化小结

![image-20260704172210517](Images/image-20260704172210517.png)