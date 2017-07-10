# 一、Ubuntu安装mysql，apt-get #
## ①查看该机器上是否安装了MySQL ##
	> rpm -q mysql   #查询发现mysql是否安装，#如果出现出现 package mysql is not installed，用rpm -qa| grep mysql看下
	> sudo netstat -tap |grep mysql   #查看MySQL是否安装，这是查看MySQL监听端口
	> mysql –V   #查看MySQL版本号（注意V要大写）
 
## ②安装mysql-client-core-5.6 ##
	> sudo apt-get install mysql-client-core-5.6  #要使用root权限
## ③安装mysql-server-5.6 ##
	> sudo apt-get install mysql-server-5.6
## ④检出mysql是否启动 ##
	> ps –ef |grep mysql   #查看mysql进程是否运行
	> netstat –tap |grep mysql  #查看mysql监听端口
## ⑤mysql服务的启动、停止、重启 ##
	> sudo service mysql start  #启动
	> sudo service mysql stop   #停止
	> sudo service mysql restart #重启
**问题1：**安装MySQL Server提示mysql-server : Depends:mysql-server-5.1

*解决方法：*看http://www.th7.cn/system/lin/201510/139146.shtml  的方法一

**注意：**安装vim出错 提示Depends：vim-common

*解决办法：*

	a.先执行$ sudo apt-get remove vim-common 卸载vim-common
	b. 再进行安装vim，执行$ sudo apt-get install vim


# 二、在Ubuntu安装MySQL，编译源码#
## ①源码下载（从官网下载，看如下指示） ##
https://downloads.mysql.com/archives/community/
在这个页面 选择Operating System：*Source Code*  版本和安装环境自己按需

**注意：**这里可以将服务器的源地址修改，方便更新软件。
配置安装源

	> vi /etc/apt/sources.list  #覆盖（以下是源，华为）
		deb http://rnd-mirrors.huawei.com/ubuntu/ trusty main multiverse restricted universe
		deb http://rnd-mirrors.huawei.com/ubuntu/ trusty-backports main multiverse restricted universe
		deb http://rnd-mirrors.huawei.com/ubuntu/ trusty-proposed main multiverse restricted universe
		deb http://rnd-mirrors.huawei.com/ubuntu/ trusty-security main multiverse restricted universe
		deb http://rnd-mirrors.huawei.com/ubuntu/ trusty-updates main multiverse restricted universe
		deb-src http://rnd-mirrors.huawei.com/ubuntu/ trusty main multiverse restricted universe
		deb-src http://rnd-mirrors.huawei.com/ubuntu/ trusty-backports main multiverse restricted universe
		deb-src http://rnd-mirrors.huawei.com/ubuntu/ trusty-proposed main multiverse restricted universe
		deb-src http://rnd-mirrors.huawei.com/ubuntu/ trusty-security main multiverse restricted universe
		deb-src http://rnd-mirrors.huawei.com/ubuntu/ trusty-updates main multiverse restricted universe
	> apt-get update   #更新


## ②编译MySQL ##
**问题：**

/fch/mysql-5.6.10/mysys/stacktrace.c:89:3: note: in expansion of macro ‘compile_time_assert’
   compile_time_assert(sizeof(off_t) >= sizeof(intptr));
   ^
cc1: all warnings being treated as errors
make[2]: *** [mysys/CMakeFiles/mysys.dir/stacktrace.c.o] Error 1
make[1]: *** [mysys/CMakeFiles/mysys.dir/all] Error 2
make: *** [all] Error 2

*分析：*这里应该是宏定义出错，请教朱云生师兄，初步认为是cmake配置可能和MySQL版本不匹配，这里查了很多资料（https://bugs.mysql.com/bug.php?id=69407）相关问题，不过好像没解决。

*解决方案：*

这里找了个mysql-5.6.26的cmake配置，所以重新下载了源码，进行编译，编译通过。
步骤如下：

（1）安装编译源码需要的包

	> sudo apt-get install make cmake gcc g++ bison libncurses5-dev

（2）下载并解压缩

	> mysql-5.6.26.tar.gz
	> tar -zxvf mysql-5.6.26.tar.gz
	> cd mysql-5.6.26

（3）编译安装
编译配置：

	> cmake . -DCMAKE_INSTALL_PREFIX=/usr/local/mysql -DMYSQL_DATADIR=/usr/local/mysql/data -DSYSCONFDIR=/etc -DWITH_INNOBASE_STORAGE_ENGINE=1 -DWITH_ARCHIVE_STORAGE_ENGINE=1 -DWITH_BLACKHOLE_STORAGE_ENGINE=1 -DWITH_PARTITION_STORAGE_ENGINE=1 -DWITH_PERFSCHEMA_STORAGE_ENGINE=1 -DWITHOUT_EXAMPLE_STORAGE_ENGINE=1 -DWITHOUT_FEDERATED_STORAGE_ENGINE=1 -DDEFAULT_CHARSET=utf8 -DDEFAULT_COLLATION=utf8_general_ci -DWITH_EXTRA_CHARSETS=all -DENABLED_LOCAL_INFILE=1 -DWITH_READLINE=1 -DMYSQL_UNIX_ADDR=/usr/local/mysql/mysql.sock -DMYSQL_TCP_PORT=3306 -DMYSQL_USER=mysql -DCOMPILATION_COMMENT="lq-edition"-DENABLE_DTRACE=1 -DOPTIMIZER_TRACE=1 -DWITH_DEBUG=1
编译：

	> make
安装：

	> sudo make install

配置MySQL

	（1）新建运行Mysql的用户和组
		> sudo groupadd mysql
		> sudo useradd -g mysql mysql

	（2）设置Mysql安装目录的权限
		> cd /usr/local/mysql
		> sudo chown -R mysql:mysql ./

	（3）建立配置文件
		> cp support-files/my-default.cnf /etc/my.cnf
		> sudo chown mysql:mysql /etc/my.cnf
		修改配置文件：
		> sudo vi /etc/my.cnf
			[client]
			port = 3306
			socket = /usr/local/mysql/data/mysql.sock
			[mysqld]
			port = 3306
			socket = /usr/local/mysql/data/mysql.sock
			basedir = /usr/local/mysql
			datadir  = /usr/local/mysql/data

	（4）初始化数据库
		> cd /usr/local/mysql
		> sudo scripts/mysql_install_db --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data/

	（5）启动mysql服务
		方法1：
			直接启动
			> bin/mysqld_safe &
			检查MySQL服务是否启动：
			> ps -ef |grep mysql
		方法2：
			通过服务启动
			添加服务，复制启动脚本到/etc/init.d目录：
			> cd /usr/local/mysql/
			> cp support-files/mysql.server /etc/init.d/mysql
			设置文本的权限：
			> sudo chmod 755 /etc/init.d/mysql
			启动：
			> sudo /etc/init.d/mysql start
			(关闭mysql服务：sudo /etc/init.d/mysql stop)
			或者
			> sudo service mysql start
			(关闭mysql服务：sudo service mysql stop)
			检查MySQL服务是否启动：
			> ps -ef |grep mysql

	（6）配置环境变量
		为了直接调用mysql，需要将mysql的bin目录加入PATH环境变量。
		编辑/etc/profile文件：
		> sudo vim /etc/profile
		在文件最后 添加如下两行：
			PATH=$PATH:/usr/local/mysql/bin
			export PATH
		关闭文件，运行下面的命令，让配置立即生效：
		> source /etc/profile

	（7）修改root密码（因为默认密码为空）
		> mysql -h127.0.0.1 -uroot -p
		mysql> update mysql.user set password=password("mysqldba") where user='root';
		mysql> flush privileges;

		测试一下：
		select now(),user(),version();
		show databases;

	参考资料：http://www.linuxdiyf.com/linux/14453.html
	
# 三、使用sysbeach对MySQL进行测试 #
sysbench的安装和做性能测试 ：http://imysql.cn/node/312

linux中sysbench安装依赖包及出现的解决方法：http://www.111cn.net/sys/linux/79525.htm

Sysbeach测试有问题 ： http://www.iyunv.com/thread-104311-1-1.html

## ①安装sysbeach ##
首先，在 http://sourceforge.net/projects/sysbench 下载源码包。

这里我们使用的是加研提供的sysbeach0.5版本

接下来，按照以下步骤安装：

	> tar -zxvf sysbench-0.5.tar.gz
	> cd sysbench-0.5
	> ./autogen.sh (这个运行了会生成configure，这里报错请看下面的注意部分，一般由于依赖缺失)
	> ./configure && make && make install （这里要适配mysql安装的目录，如果不是默认）
	# 如果 make 没有报错，就会在 sysbench 目录下生成二进制命令行工具 sysbench
	> strip /usr/local/bin/sysbench
*以上方法适用于 MySQL 安装在标准默认目录下的情况，如果 MySQL 并不是安装在标准目录下的话，那么就需要自己指定 MySQL 的路径了。比如我的 MySQL 喜欢自己安装在 /usr/local/mysql 下，则按照以下方法编译：*

	./configure --with-mysql-includes=/usr/local/mysql/include --with-mysql-libs=/usr/local/mysql/lib && make && make install
*当然了，用上面的参数编译的话，就要确保你的 MySQL lib目录下有对应的 so 文件，如果没有，可以自己下载 devel 或者 share 包来安装。
另外，如果想要让 sysbench 支持 pgsql/oracle 的话，就需要在编译的时候加上参数
--with-pgsql
或者
--with-oracle
这2个参数默认是关闭的，只有 MySQL 是默认支持的。*

**注意：**一个是源码安装系统环境要求：
需要安装m4  autoconf  automake libtool 这几个包，通过
	
	> apt-get install m4  autoconf  automake libtool可进行安装
否则会报如下错误：
	
	automake1.10.x(aclocal) wasn't found,exiting

## ②测试一下（sysbench的使用）： ##
**cpu性能测试**

	> sysbench --test=cpu --cpu-max-prime=20000 run
报错：sysbench测试无法找到指定libmysqlclient.so.18
解决：
查看一下/usr/local/mysql/lib/ 目录下这个存在，文件存在的，使用软链接连接

	fch/sysbench-0.5# ln -s /usr/local/mysql/lib/libmysqlclient.so.18 /usr/lib/
此时测试是否可以，如果不可以进行第二步。(一般这样就可以啦)
第二步:

	> vi  /etc/ld.so.conf
		在末尾加上：
		export LD_LIBRARY_PATH=/usr/local/mysql/lib #（mysql的安装目录）
	> ldconfig 
	> sysbench –v  #（测试下应该可以）

## ③测试scripts的脚本 (加研提供的测试脚本，使用sysbench测试MySQL)##
**Q1:**
创建数据库用户，问题出现error：ERROR 1290 (HY000): The MySQL server is running with the --skip-grant-tables option so it cannot execute this statement
**解决：**
进去mysql命令行，运行mysql>flush privileges；

**Q2：**
执行prepare_mysql_tables.sh时（就是执行sysbench测试命令）出现问题：出现 FATAL: error 2002: Can't connect to local MySQL server through socket '/usr/local/mysql/mysql.sock' (2)

**解决：**
1、查看MySQL服务的socket文件位置：
mysql socket文件的位置是在/etc/my.cnf中设置的，cat /etc/my.cnf内容如下：

	# For advice on how to change settings please see
	# http://dev.mysql.com/doc/refman/5.6/en/server-configuration-defaults.html
	# *** DO NOT EDIT THIS FILE. It's a template which will be copied to the
	# *** default location during install, and will be replaced if you
	# *** upgrade to a newer version of MySQL.
	[client]
	port = 3306
	socket = /usr/local/mysql/data/mysql.sock
	
	[mysqld]
	port = 3306
	socket = /usr/local/mysql/data/mysql.sock
	basedir = /usr/local/mysql
	datadir  = /usr/local/mysql/data
2、修改my.cnf文件：
在/etc/my.cnf文件中添加如下内容，并重启mysqls服务，即可解决mysql,mysqldump,mysqladmin的“Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'”问题；添加内容：如下

	[mysql]
	socket = /usr/local/mysql/data/mysql.sock
	[mysqldump]
	socket = /usr/local/mysql/data/mysql.sock
	[mysqladmin]
	socket = /usr/local/mysql/data/mysql.sock

**注意：**这里可能还是报错，没法连接，这里可以直接在sysbench命令中添加以下来指定连接，就可以啦。

	--mysql-socket=/usr/local/mysql/data/mysql.sock    


**正式开始测试：**先建立测试数据库sbtest，http://www.cnblogs.com/chenmh/p/5866058.html

	> ****mysqladmin create sbtest;
sysbench测试：（事务测试，测试12个线程执行1万条请求，10个表，每个表大小100W，要prepare  run   cleanup）

	./sysbench --num-threads=12 --max-requests=100000  --test=oltp --mysql-user=root --mysql-password=123  --mysql-socket=/usr/local/mysql/data/mysql.sock --oltp-test-mode=complex --mysql-db=sbtest --oltp-table-size=1000000 --oltp-num-tables=10 prepare
	./sysbench --num-threads=12 --max-requests=100000  --test=oltp --mysql-user=root --mysql-password=123  --mysql-socket=/usr/local/mysql/data/mysql.sock --oltp-test-mode=complex --mysql-db=sbtest --oltp-table-size=1000000 --oltp-num-tables=10 run
	./sysbench --num-threads=12 --max-requests=100000  --test=oltp --mysql-user=root --mysql-password=123  --mysql-socket=/usr/local/mysql/data/mysql.sock --oltp-test-mode=complex --mysql-db=sbtest --oltp-table-size=1000000 --oltp-num-tables=10 cleanup


## ④加研scripts测试脚本使用： ##
1、	先用脚本setupmysql-56.sh建立数据库，比较简单，可以看下脚本的建立过程；

2、	再用sb_tests.sh脚本进行测试；这里分为本地测试，主从，主从加对比测试；本人会在脚本中添加明了的注释，方便后面需要的阅读。（后面如果需要会上传添加注释的脚本）


**注意：这里指定存储引擎为Memory时**

**Q1：**ALERT: mysql_drv_query() returned error 1114 (The table 'sbtest1' is full) for query 'INSERT INTO sbtest1(k, c, pad)
 
**A1：**
MySQL出现"the table is full"的问题,一般有两个原因:

一 .You are using the MEMORY (HEAP) storage engine; in this case you need to increase the value of the max_heap_table_size system variable. See Section 5.1.3, “Server System Variables”.
ERROR 1114 (HY000) at line 1720: The table 'XXXX' is full
于是就 修改mysql的配置文件my.cnf，（一般为etc/my.cnf）在[mysqld]下添加/修改两行：

	tmp_table_size = 256M
	max_heap_table_size = 256M
系统默认是16M，修改完后重启mysql
 
二.硬盘空间满了,清理硬盘即可.
不要被mysql的安装目录所欺骗， 最好亲自去看看数据存放目录是哪
在my.ini  搜索 datadir
看其指向的目录 就是数据存放目录。

**Q2：**MySQL server PI MySQL server PID file could not be found!D file could not be found!
Mysql服务停止不了，也启动不了。

**A2：**
参见http://blog.csdn.net/u010098331/article/details/50752667
不行的话，看一下、/usr/local/mysql/data  该目录挂载点是否还有空间，没有的话，可能就启动不了，删除一个数据库，rm –r 。


**（王明月导师）问题及修复：**

**Q1、** myclean="mysql --host $my_l_host -u root  --execute 'PURGE BINARY LOGS BEFORE now();'"
mysql --host 102.20.20.105 -u root --execute 'PURGE BINARY LOGS BEFORE now();'
ERROR 1045 (28000): Access denied for user 'root'@'102.20.20.105' (using password: NO)

**A1:**

1)
root账号没有远程执行语句
 在主上执行：

	> GRANT ALL PRIVILEGES ON *.* TO'root'@'%' IDENTIFIED BY 'root' WITH GRANT OPTION;
	参看：　 > show grants for 'root'@'%';
2)修改登录参数并带上-p的密码

	> myclean="mysql --host $my_l_host -u root -proot --execute 'PURGE BINARY LOGS BEFORE now();'"

**Q2、**
ssh $my_l_host "/usr/local/mysql/bin/mysql -uroot --execute 'PURGE BINARY LOGS BEFORE now();'"
[Debug] cleaning binlog in 102.20.20.105
The authenticity of host '102.20.20.105 (102.20.20.105)' can't be established.
ECDSA key fingerprint is 2b:3f:07:1a:6a:f4:40:9c:35:67:3e:af:be:a4:4e:de.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '102.20.20.105' (ECDSA) to the list of known hosts.
root@102.20.20.105's password: 

**A2：**
1）主备配置互信

	参看http://blog.csdn.net/wangwenwen/article/details/8824371
2）修改登录参数并带上-p的密码(脚本sb_tests_lib_v1.0.sh中)

	ssh $my_l_host "/usr/local/mysql/bin/mysql -uroot -proot --execute 'PURGE BINARY LOGS BEFORE now();'"


