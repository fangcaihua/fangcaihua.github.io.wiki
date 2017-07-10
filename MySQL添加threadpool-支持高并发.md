# 1、在MySQL添加插件 threadpool #
官网：https://dev.mysql.com/doc/refman/5.6/en/thread-pool-installation.html

**（1）说明这里加研数据库添加的插件threadpool而不是thread_poll，这个.so文件的查看方式**

	mysql> select @@plugin_dir;
	--------------
	select @@plugin_dir
	--------------
	
	+---------------------------------------------------------+
	| @@plugin_dir                                            |
	+---------------------------------------------------------+
	| /home/wmyue/nvmedisk0/temp/install/huronsql/lib/plugin/ |
	+---------------------------------------------------------+
	1 row in set (0.00 sec)


**（2）进入MySQL查看相关插件（我这里装了，没有的话就是没有）**

	mysql> SELECT PLUGIN_NAME, PLUGIN_STATUS
	       FROM INFORMATION_SCHEMA.PLUGINS
	       WHERE PLUGIN_NAME LIKE 'thread%' OR PLUGIN_NAME LIKE 'tp%';
	+-----------------------+---------------+
	| PLUGIN_NAME           | PLUGIN_STATUS |
	+-----------------------+---------------+
	| thread_pool           | ACTIVE        |
	| TP_THREAD_STATE       | ACTIVE        |
	| TP_THREAD_GROUP_STATE | ACTIVE        |
	| TP_THREAD_GROUP_STATS | ACTIVE        |
	+-----------------------+---------------+


	mysql>INSTALL PLUGIN threadpool SONAME 'threadpool.so'; #安装语句（可以不执行，在下面修改MySQL配置项，重启就可以自动装载）

**（3）修改mysql配置项 vi ../mysql/etc/my.cnf**

	添加如下内容
	[mysqld]
	plugin-load-add=threadpool=threadpool.so
	#plugin-load-add=tp_thread_state=thread_pool.so
	#plugin-load-add=tp_thread_group_state=thread_pool.so
	#plugin-load-add=tp_thread_group_stats=thread_pool.so






**（4）成功**

	>vi ../mysql/etc/my.cnf
		[mysqld]
		plugin-load-add=threadpool=threadpool.so

	>./mysqlstart --with-plugin=threadpool
	
		mysql> SELECT PLUGIN_NAME, PLUGIN_STATUS  FROM INFORMATION_SCHEMA.PLUGINS  WHERE PLUGIN_NAME LIKE 'thread%' OR PLUGIN_NAME LIKE 'tp%';
			--------------
			SELECT PLUGIN_NAME, PLUGIN_STATUS        FROM INFORMATION_SCHEMA.PLUGINS        WHERE PLUGIN_NAME LIKE 'thread%' OR PLUGIN_NAME LIKE 'tp%'
			--------------
			
			+-------------+---------------+
			| PLUGIN_NAME | PLUGIN_STATUS |
			+-------------+---------------+
			| threadpool  | ACTIVE        |
			+-------------+---------------+
			1 row in set (0.00 sec)


		查看threadpool的相关信息
		
		mysql> show global variables like '%threadpool%';
			--------------
			show global variables like '%threadpool%'
			--------------
			
			+------------------------------+------------+
			| Variable_name                | Value      |
			+------------------------------+------------+
			| threadpool_high_prio_tickets | 4294967295 |
			| threadpool_idle_timeout      | 60         |
			| threadpool_max_threads       | 100000     |
			| threadpool_oversubscribe     | 3          |
			| threadpool_prio_kickup_timer | 1000       |
			| threadpool_size              | 48         |
			| threadpool_stall_limit       | 500        |
			+------------------------------+------------+
			7 rows in set (0.00 sec)

说明：

	> thread_pool_high_prio_mode 
	有三个取值：transactions / statements / none 
	transactions(default): 使用优先队列和普通队列，对于事务已经开启的statement，放到优先队列中，否则放到普通队列中 
	statements：只使用优先队列 
	none: 只是用普通队列，本质上和statements相同，都是只是用一个队列
	> thread_pool_high_prio_tickets 
	取值0~4294967295，当开启了优先队列模式后（thread_pool_high_prio_mode=transactions），每个连接最多允许thread_pool_high_prio_tickets次被放到优先队列中，之后放到普通队列中，默认为4294967295
	> thread_pool_idle_timeout 
	worker线程最大空闲时间，单位为秒，超过限制后会退出，默认60
	> thread_pool_max_threads 
	threadpool中最大线程数目，所有group中worker线程总数超过该限制后不能继续创建更多线程，默认100000
	> thread_pool_oversubscribe 
	一个group中线程数过载限制，当一个group中线程数超过次限制后，继续创建worker线程会被延迟，默认3
	> thread_pool_size 
	threadpool中group数量，默认为cpu核心数，server启动时自动计算
	> thread_pool_stall_limit 
	timer线程检测间隔，单位为毫秒，默认500

	参考文档：http://blog.csdn.net/stubborn_cow/article/details/50239311





# 2、sysbench测试，提高线程数的问题--num-threads=1000 #
## 错误1： ##
线程数太多
sysbench FATAL: error 1040: Too many connections

## 解决1： ##

原来 max connections 是151

	mysql> show variables like '%max_connection%';
	--------------
	show variables like '%max_connection%'
	--------------
	
	+-----------------+-------+
	| Variable_name   | Value |
	+-----------------+-------+
	| max_connections | 151   |
	+-----------------+-------+
	1 row in set (0.00 sec)
修改../etc/my.cnf

	添加
	[mysqld]

	plugin-load-add=threadpool=threadpool.so
	#plugin-load-add=tp_thread_state=threadpool.so
	#plugin-load-add=tp_thread_group_state=threadpool.so
	#plugin-load-add=tp_thread_group_stats=threadpool.so
	
	max_connections=10000
	
	open_files_limit=30000
	innodb_open_files=10000


	参考网址http://www.jb51.net/article/31365.htm

修改后是10000

	mysql> show variables like '%max_connection%';
	--------------
	show variables like '%max_connection%'
	--------------
	
	+-----------------+-------+
	| Variable_name   | Value |
	+-----------------+-------+
	| max_connections | 10000 |
	+-----------------+-------+
	1 row in set (0.00 sec)

## 错误2： ##
FATAL: error 2004: Can't create TCP/IP socket (24)

## 解决2： ##


linux修改最大文件链接数open files/ulimit -n 
           
	> ulimit -a     #可以查看当前系统的所有限制值
	> ulimit -n     #可以查看当前的最大打开文件数。

 
新装的linux默认只有1024，当作负载较大的服务器时，很容易遇到error: too many open files。因此，需要将其改大。
	
	> ulimit -n 65535    #可即时修改，但重启后就无效了。（注ulimit -SHn 65535 等效 ulimit -n 65535，-S指soft，-H指hard)

	有如下三种修改方式：
	1.在/etc/rc.local 中增加一行 ulimit -SHn 65535
	2.在/etc/profile 中增加一行 ulimit -SHn 65535
	3.在/etc/security/limits.conf最后增加如下两行记录
	* soft nofile 65535
	* hard nofile 65535
	具体使用哪种，试试哪种有效吧，我在 CentOS中使用第1种方式无效果，使用第3种方式有效果，而在Debian中使用第2种有效果
	生效修改完重新登录就可以见到.
	注意这里最好是重启系统，我就是重启MySQL没有用还是报错，但是重启了系统之后就可以了。

	> ulimit -a
		core file size          (blocks, -c) 0
		data seg size           (kbytes, -d) unlimited
		scheduling priority             (-e) 0
		file size               (blocks, -f) unlimited
		pending signals                 (-i) 17513
		max locked memory       (kbytes, -l) 32
		max memory size         (kbytes, -m) unlimited
		open files                      (-n) 65535
		pipe size            (512 bytes, -p) 8
		POSIX message queues     (bytes, -q) 819200
		real-time priority              (-r) 0
		stack size              (kbytes, -s) 10240
		cpu time               (seconds, -t) unlimited
		max user processes              (-u) 17513
		virtual memory          (kbytes, -v) unlimited
		file locks                      (-x) unlimite

	参考网址http://www.2cto.com/os/201310/248403.html 




## 数据库中查看最大连接数和文件的相关命令 ##
	mysql> show variables like '%open_files_limit%';
	--------------
	show variables like '%open_files_limit%'
	--------------
	
	+------------------+-------+
	| Variable_name    | Value |
	+------------------+-------+
	| open_files_limit | 15000 |
	+------------------+-------+
	1 row in set (0.00 sec)
	
	mysql>  show variables like '%innodb_open_files%';
	--------------
	show variables like '%innodb_open_files%'
	--------------
	
	+-------------------+-------+
	| Variable_name     | Value |
	+-------------------+-------+
	| innodb_open_files | 2000  |
	+-------------------+-------+
	1 row in set (0.00 sec)
	
	mysql> show variables like '%max_connection%';
	--------------
	show variables like '%max_connection%'
	--------------
	
	+-----------------+-------+
	| Variable_name   | Value |
	+-----------------+-------+
	| max_connections | 3000  |
	+-----------------+-------+
	1 row in set (0.00 sec)
	
	mysql> 
