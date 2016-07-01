# 基于NSIS的自动打包项目
nsis是一个自动打包软件，一般用于window系统下软件打包。但是可以在POSIX系统上编译，当前由于特定exe文件无法重新编译，所以在windows下部署使用。

基于rabbitmq队列系统分发处理打包任务，使用flask提供任务推送的API接口，一个典型的打包任务处理流程为：

> HTTP请求API接口-》推送任务到队列-》后台woker获取队列任务数据并调用nsis命令和脚本打包-》记录日志

**注意：以下安装均在windows下**

## 仓库
所有相关文件都在git仓库，地址为：git@git.20hn.cn:developer/nsis_package.git。当前部署账号为jfcms部署账号。结合实际情况部署。

当前仓库文件结构如下：

```
├── include
│   ├── config.tmp
│   ├── helper.py
│   ├── __init__.py
│   └── queue.py
├── log
├── nsis.zip
├── producer.py
├── wfastcgi.py
└── worker.py
```

**worker.py**是打包处理文件，开机启动即可

**producer.py**是任务推送API接口，开机启动并在防火墙屏蔽相关端口

**wfastcgi.py**fastcgi模式接口，用于IIS服务

**nsis.zip**是nsis执行文件和脚本，以及其他相关资源，放在相应目录即可

**log**是日志文件目录

**include**包含了需要的队列处理模块和函数

**config.tmp**配置文件模板，部署后复制一份并更名为config.py即可

## python安装

### windows安装
[下载python2.7](https://www.python.org/downloads/release/python-2711/)，64位系统请[下载](https://www.python.org/ftp/python/2.7.11/python-2.7.11.amd64.msi)

然后直接安装，最后不要忘记将\python.exe和\Scripts\目录加入环境变量。不要忘记将Scripts加入环境变量，不然pip命令就不会加入。

安装完之后，进入cmd，执行以下命令安装pika和flask：

```
$ pip install pika
$ pip install flask
```

### centos7安装
centos7本身自带2.7

## rabbitmq安装
当前如果是一台widnows服务器，直接在windows上安装一个rabbitmq即可，但是建议将rabbitmq安装到独立的linux服务器上。

### windows安装

先安装erlang，[下载地址](http://www.erlang.org/downloads)，双击即可

然后安装rabbitmq，下载相关windows版本，地址见[参考文档](https://www.rabbitmq.com/install-windows.html)。

然后使用开始菜单的RabbitMQ Service - start启动，不过这样可能看不到报错信息，推荐使用cmd启动，所有批处理文件都在安装目录的sbin下面：

```
$ rabbitmqc-service.bat start
```

如果出现以下错误：

 > F:\erl7.3\erts-7.3\bin\erlsrv: Failed to start service RabbitMQ.

则将service移出并重新安装即可：

```
$ rabbitmq-service.bat remove
$ rabbitmq-service.bat install
```

查看端口会发现5672端口已经存在，如果你没修改的话：

```
$ NETSTAT.EXE -anob| grep 5672
  TCP    0.0.0.0:5672           0.0.0.0:0              LISTENING       7976
  TCP    0.0.0.0:25672          0.0.0.0:0              LISTENING       7976
```




### centos7安装
首先安装epel，然后直接:

```
$ yum install erlang
$ wget https://github.com/rabbitmq/rabbitmq-server/releases/download/rabbitmq_v3_6_2/rabbitmq-server-3.6.2-1.noarch.rpm
$ yum install rabbitmq-server-3.6.2-1.noarch.rpm
$ systemctl start rabbitmq-server
```

## NSIS安装

当前由于脚本包中有个mod.exe在linux下无法重新编译，所以只能在windows下部署使用。

### windows安装
直接使用当前nsis.zip中的makensis.exe文件。


### centos7上安装（当前不使用）
[2版本安装编译方式](http://blog.csdn.net/yincusme/article/details/49465345)

以下是最新的3.0rc1版本编译安装：

#### 流程
1. 预安装
	安装编译工具scons和gcc

	```
	$ yum install scons
	$ yum install gcc-c++ gcc
	```

	检查python安装和版本，当前使用2.7

	```
	$ python --version
	Python 2.7.5
	```


2. 下载文件并解压
[nsis-3.0rc1.zip](https://sourceforge.net/projects/nsis/files/NSIS%203%20Pre-release/3.0rc1/nsis-3.0rc1.zip/download)
[nsis-3.0rc1-src.tar.bz2](https://sourceforge.net/projects/nsis/files/NSIS%203%20Pre-release/3.0rc1/nsis-3.0rc1-src.tar.bz2/download)

3. 编译
	进入到nsis-3.0rc1-src.tar.bz2的解压目录，然后运行：
	
	```
	$ scons SKIPSTUBS=all SKIPPLUGINS=all SKIPUTILS=all SKIPMISC=all NSIS_CONFIG_CONST_DATA_PATH=no PREFIX=/path install-compiler
	```
	
	path是你的nsis-3.0rc1.zip解压的目录，编译后的执行文件会放入这个目录下。

4. 测试并加入bin目录

	```
	$ ln -s /usr/local/nsis/nsis-3.0rc1/makensis /usr/local/bin/makensis
	$ makensis
	# 正常情况应当如下所示
	Usage:
	  makensis [ option | script.nsi | - ] [...]
	
	Options:
	  -CMDHELP [item] prints out help for 'item', or lists all commands
	  -HDRINFO prints information about what options makensis was compiled with
	  -LICENSE prints the makensis software license
	  -VERSION prints the makensis version and exits
	  -Vx verbosity where x is 4=all,3=no script,2=no info,1=no warnings,0=none
	  -WX treat warnings as errors
	  -Ofile specifies a text file to log compiler output (default is stdout)
	  -PAUSE pauses after execution
	  -NOCONFIG disables inclusion of <path to makensis.exe>/nsisconf.nsh
	  -NOCD disables the current directory change to that of the .nsi file
	  -INPUTCHARSET <ACP|OEM|CP#|UTF8|UTF16<LE|BE>>
	  -[SAFE]PPO preprocess to stdout/file
	  -Ddefine[=value] defines the symbol "define" for the script [to value]
	  -Xscriptcmd executes scriptcmd in script (i.e. "-XOutFile inst.exe")
	    parameters are processed by order (-Ddef ins.nsi != ins.nsi -Ddef)
	```


#### 问题
如果遇到类似以下问题

```
Error: opening stub "/usr/local/nsis/Stubs/zlib-x86-ansi"
Error initalizing CEXEBuild: error setting default stub
```

是由于路径错误，请使用软连接保证路径正确，如：

```
$ ln -s nsis-3.0rc1/Stubs/ Stubs
```

#### 参考资料
[下载地址](https://sourceforge.net/projects/nsis/files/)

[参考文档](http://blog.alejandrocelaya.com/2014/02/01/compile-nsis-scripts-in-linux/)


## 启动

### NSIS解压
从仓库获取nsis.zip之后解压到目录，这里解压到D:\nsis\nsis为例。

打包命令在根目录下makensis.exe，nsi脚本在nsi下，因为不同站点的脚本是不同的，所以用不同站点的目录名区别，当前只有pc6的。

主要文件：
- `template.nsi` 这是程序调用的nsi脚本模板
- `pc6.ico` 这是最后生成的打包程序的图表，用站点名命名
-  `pc6.bmp` 安装界面的图，用站点名命名，当前没用到，但是一定要存在，并且规格不超过64*64

解压放置即可。

### 创建并修改文件配置
从git仓库部署之后，需要复制include下的config.tmp文件为config.py，并修改相关配置，配置文件中有相应描述，请自行查看。

### 启动rabbitmq
启动服务见上面rabbitmq安装一节。

能正常启动服务之后，还需要重新配置一下：

```
# 打开web管理插件，可以通过http://host:15672/访问rabbitmq管理页面,用下面自己添加的用户登录即可
$ rabbitmq-plugins enable rabbitmq_management

# 删除添加用户,设置vhost和权限
$ rabbitmqctl delete_user guest
$ rabbitmqctl add_user user_nsis npass234! # 这里用户名密码请自行设置，和config.py里面的一致即可
$ rabbitmqctl set_user_tags user_nsis management
$ rabbitmqctl add_vhost /nsis # vhost也请自行设置，和config.py里面的一致即可。注意nsis前面的斜杠
$ rabbitmqctl set_permissions -p /nsis  user_nsis '.*' '.*' '.*'
```

然后最好重启下


### 启动API
正式生产部署请使用IIS启动http服务（直接用命令启动app非常不稳定，基本只能测试）。默认IIS已经安装并安装了CGI模块。

1.  新建一个站点之后，点击站点设置下的**处理映射程序**->**添加模块映射**，然后设置：
	```
	请求路径：*
	模块：FastCgiModule
	可执行文件：F:\Python27\python.exe|E:\www\nsis\wfastcgi.py
	名称：FlaskHanler
	```
	**可执行文件**请修改为自己实际地址。

2.  点击IIS设置下的**FASTCG设置**，就可以看到刚才在站点设置添加的模块映射。双击，修改环境变量为：
	- PYTHONPATH
	```
	Name    PYTHONPATH
	Value   E:\www\nsis   #网站根目录
	```
	- WSGI_HANDLER
	```
	Name    WSGI_HANDLER
	Value   producer.app
	```

然后重启，测试。有其他疑问请[参考文档](http://netdot.co/2015/03/09/flask-on-iis/)。

### 启动worker(待完善)
启动一个即可，因为需要调用makensis脚本处理，启动多个没有意义并且可能出错（makensis并发调用可能出错）。可以通过consummer_error.log错误日志查询错误，并且可以通过后台查看没确认的消息

打开cmd，然后直接使用python启动即可，注意不要关闭cmd窗口：

```
$ python worker.py
```

**注意：这里会写成一个服务。当前测试没问题**
