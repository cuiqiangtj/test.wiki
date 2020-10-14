# 一.安装准备工作
## (一).系统配置
### 1.必须禁用SELinux才能使Ambari设置正常运行
必须禁用SELinux才能使Ambari设置正常运行
````
setenforce 0
````
永久禁用方法:
设置 /etc/selinux/下 SELINUX=disabled  
修改后重启电脑
### 2.UMASK配置
修改当前用户（不是特指root）的默认文件权限  
Ambari，HDP和HDF支持umask值022（0022在功能上等效），027（0027在功能上等效）。  
这些值必须在所有主机上设置。  
永久设置方法  
编辑文件  /etc/profile
添加
````
umask 0022
````
## (二).免密ssh(不用root)
配置免密并非是必须的，若是配置免密则可以自动安装agent节点，未配置的情况也可以手动安装agent后再连接
### 1.创建用户配置sudo权限
````shell
#创建用户
[root@ntimes4th ~]# useradd datan
#设置密码
[root@ntimes4th ~]# passwd datan
#输入密码
Changing password for user datan.
New password: 
Retype new password: 
passwd: all authentication tokens updated successfully.
#设置sudo权限
#添加sudo文件的写权限
[root@ntimes4th ~]# chmod u+w /etc/sudoers
[root@ntimes4th ~]# vi /etc/sudoers
````
````shell
找到这行 root ALL=(ALL) ALL,在他下面添加xxx ALL=(ALL) ALL (注：这里的xxx是你的用户名)
你可以根据实际需要在sudoers文件中按照下面四行格式中任意一条进行添加：
youuser            ALL=(ALL)                ALL
%youuser           ALL=(ALL)                ALL
youuser            ALL=(ALL)                NOPASSWD: ALL
%youuser           ALL=(ALL)                NOPASSWD: ALL
第一行：允许用户youuser执行sudo命令(需要输入密码)。
第二行：允许用户组youuser里面的用户执行sudo命令(需要输入密码)。
第三行：允许用户youuser执行sudo命令,并且在执行的时候不输入密码。
第四行：允许用户组youuser里面的用户执行sudo命令,并且在执行的时候不输入密码。 
````

````shell
#撤销sudoers文件写权限:
chmod u-w /etc/sudoers
````
### 2.配置ssh免密登录
````shell
#生成公钥
[datan@ntimes4th /]$ ssh-keygen 
Generating public/private rsa key pair.
Enter file in which to save the key (/home/datan/.ssh/id_rsa): 
Created directory '/home/datan/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/datan/.ssh/id_rsa.
Your public key has been saved in /home/datan/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:C3ZYJHl0sNcwUO5q6aI9cGgB9axCvgVuiMWvYnTgc58 datan@ntimes4th.work98.local
The key's randomart image is:
+---[RSA 2048]----+
|   .. .o=+=      |
| ..  o.o.+ +     |
| .=.  o.o o .    |
|o*.o.. o o       |
|o+=o+o+ S .      |
|..+==.oo +       |
|..o. E  =        |
|..   .oo         |
|    ...o.        |
+----[SHA256]-----+
[datan@ntimes4th /]$ 
````
### 3.拷贝公钥
````shell
[datan@ntimes4th ~]$ ssh-copy-id -i .ssh/id_rsa.pub  datan@192.168.100.99
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: ".ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
datan@192.168.100.99's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'datan@192.168.100.99'"
and check to make sure that only the key(s) you wanted were added.
[datan@ntimes4th ~]$ ssh 192.168.100.99
Last failed login: Tue Oct 13 10:04:55 CST 2020 from 192.168.100.98 on ssh:notty
There was 1 failed login attempt since the last successful login.
Last login: Tue Oct 13 09:51:02 2020

````

## (三).httpd安装
安装方法参见服务安装
````shell
#关闭防火墙
[root@ntimes4th ~]# systemctl stop firewalld
````
 上传文件到/var/www/html目录后解压发布
## (四).ntp服务
````
[root@ntimes4th ~]# yum install -y ntp
[root@ntimes4th ~]# chkconfig ntpd on

````
## (五).数据库准备
## (四).其他需准备的依赖包
postgresql.x86_64 0:9.2.24-4.el7_8                 postgresql-libs.x86_64 0:9.2.24-4.el7_8                 postgresql-server.x86_64 0:9.2.24-4.el7_8

# 二.设置本地yum资源存储库
## (一).互联网环境
## (二).无网环境

# 三.安装ambari
## (一).安装ambari
````
[datan@ntimes4th ~]$yum install ambari-server
````
## (二).设置Ambari服务器
### 1.创建ambari数据库
创建数据库脚本在目录/var/lib/ambari-server/resources  
下载脚本文件Ambari-DDL-MySQL-CREATE.sql在mysql中执行即可
### 2.提前准备资源文件
需提前上传文件mysql-connector-java.jar到/usr/share/java目录，这样才可以找到jdbc  
若机器未安装jdk，可提前上传jdk到/var/lib/ambari-server/resources目录，setup时选择1  
LZO需联网下载，可提前上传jce_policy-8.zip到/var/lib/ambari-server/resources目录，否则安装时选择y  
### 3.执行设置命令
大部分提示选择y即可，具体后面有解释
````
[datan@ntimes4th ~]$ sudo ambari-server setup
Using python  /usr/bin/python
Setup ambari-server
Checking SELinux...
SELinux status is 'disabled'
Customize user account for ambari-server daemon [y/n] (n)? y
Enter user account for ambari-server daemon (root):datan
Adjusting ambari-server permissions and ownership...
Checking firewall status...
Checking JDK...
[1] Oracle JDK 1.8 + Java Cryptography Extension (JCE) Policy Files 8
[2] Custom JDK
==============================================================================
Enter choice (1): 2
WARNING: JDK must be installed on all hosts and JAVA_HOME must be valid on all hosts.
WARNING: JCE Policy files are required for configuring Kerberos security. If you plan to use Kerberos,please make sure JCE Unlimited Strength Jurisdiction Policy Files are valid on all hosts.
Path to JAVA_HOME: /usr/local/jdk1.8.0_221
Validating JDK on Ambari Server...done.
Check JDK version for Ambari Server...
JDK version found: 8
Minimum JDK version is 8 for Ambari. Skipping to setup different JDK for Ambari Server.
Checking GPL software agreement...
GPL License for LZO: https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html
Enable Ambari Server to download and install GPL Licensed LZO packages [y/n] (n)? y
Completing setup...
Configuring database...
Enter advanced database configuration [y/n] (n)? y
Configuring database...
==============================================================================
Choose one of the following options:
[1] - PostgreSQL (Embedded)
[2] - Oracle
[3] - MySQL / MariaDB
[4] - PostgreSQL
[5] - Microsoft SQL Server (Tech Preview)
[6] - SQL Anywhere
[7] - BDB
==============================================================================
Enter choice (1): 3
Hostname (localhost): 192.168.100.20
Port (3306): 
Database name (ambari): ambari_98
Username (ambari): root
Enter Database Password (bigdata): 
Re-enter password: 
Configuring ambari database...
Enter full path to custom jdbc driver: /var/lib/ambari-server/resources/mysql-connector-java.jar
Copying /var/lib/ambari-server/resources/mysql-connector-java.jar to /usr/share/java
Configuring remote database connection properties...
WARNING: Before starting Ambari Server, you must run the following DDL against the database to create the schema: /var/lib/ambari-server/resources/Ambari-DDL-MySQL-CREATE.sql
Proceed with configuring remote database connection properties [y/n] (y)? y
Extracting system views...
ambari-admin-2.7.0.0.897.jar
....
Ambari repo file contains latest json url http://public-repo-1.hortonworks.com/HDP/hdp_urlinfo.json, updating stacks repoinfos with it...
Adjusting ambari-server permissions and ownership...
Ambari Server 'setup' completed successfully.

````
### 3.执行设置时可能出现的提示
* 若未禁用SELinux，则可能收到警告，选择y接受即可
* 提示是否自定义ambari-server守护程序的用户帐户，选择y则输入帐户，选择n则会使用root
* 若未禁用防火墙iptables，则可能收到警告，选择y继续即可
* 选择要使用的jdk版本，根据提示一般输入2选择手动安装的JDK
* 是否启用LZO，选择y不使用
* 是否设置数据库，mysql选择3，选择对应mysql库，根据提示设置mysql参数


## (三).启动/停止ambari-server服务
若用非root用户注意文件权限，如log目录权限/var/log/ambari-server/
启动
````
[datan@ntimes4th ~]$ ambari-server start
Using python  /usr/bin/python
Starting ambari-server
Ambari Server running with administrator privileges.
Organizing resource files at /var/lib/ambari-server/resources...
Ambari database consistency check started...
Server PID at: /var/run/ambari-server/ambari-server.pid
Server out at: /var/log/ambari-server/ambari-server.out
Server log at: /var/log/ambari-server/ambari-server.log
Waiting for server start.......................................
Server started listening on 8080

DB configs consistency check: no errors and warnings were found.
Ambari Server 'start' completed successfully.

````
停止  
````
[datan@ntimes4th ~]$ ambari-server stop
Using python  /usr/bin/python
Stopping ambari-server
Waiting for server stop...
Ambari Server stopped

````

查看状态  
````
[datan@ntimes4th ~]$ ambari-server status
Using python  /usr/bin/python
Ambari-server status
Ambari Server running
Found Ambari Server PID: 4463 at: /var/run/ambari-server/ambari-server.pid
[datan@ntimes4th ~]$ 

````
## (四).集群安装向导
默认登录地址：http://机器ip:8080  
默认登录用户密码admin/admin
### 1.为集群命名(不建议过长)
### 2.选择版本
此处我们选择HDP-3.0.0.0  
复选框选择Use LocalRepository  
移除redhat7以外的配置，修改redhat7  
修改成对应地址，如  
HDP-3.0:http://192.168.100.98/ambari/HDP/centos7/3.0.0.0-1634/
HDP-3.0-GPL:http://192.168.100.98/ambari/HDP/centos7/3.0.0.0-1634/
HDP-UTILS-1.1.0.22:http://192.168.100.98/ambari/HDP-UTILS/centos7/1.1.0.22/
### 3.选择目标主机
多个用逗号分隔，可以使用host[01-10].domain的格式
此处填写的机器名称为FQDN
使用命令hostname -f查看当前机器名称
````
[root@ntimes4th conf]# hostname -f
ntimes4th.work98.local
````
若是已经手动安装好agent则选择“Perform manual registration on hosts and do not use SSH”  
若是需要已经配置好免密可自动安装agent选择“Provide your SSH Private Key to automatically register hosts”
### 4.选择服务
选择SmartSense，Ambari Metrics，ZooKeeper，这些为默认必选，其他初次配置可不选择
### 5.分配资源
默认即可
### 6.分配从站和客户端
默认即可
### 7.配置服务
需必填的用户密码可填写默认admin
### 8.复审
检查无问题确认开始安装
### 9.安装过程
### 10.安装成功

# 四.其他
## (一).端口使用情况

|服务名|服务|默认端口|协议|描述|
|----|----|----|----|----|
|Ambari Server|Ambari Server host	|8080  |	http|	页面及rest接口|
|Ambari Server|Ambari Server host	|8440  |	https|	Ambari代理到Ambari服务器的握手端口|
|Ambari Server|Ambari Server host	|8441  |	https|	Ambari代理到Ambari服务器的注册和心跳端口 Server|
|Ambari Agent |所有在运行的Ambari Agents	|8670  |	tcp|	用于警报以检查Ambari代理运行状况的ping端口|
## (二).常见报错
###1.ssl报错
报错信息类似于
````
root@master-045 ~]# tail -f /var/log/ambari-agent/ambari-agent.log
INFO 2020-03-03 14:43:56,364 NetUtil.py:70 - Connecting to https://master-045:8440/ca
ERROR 2020-03-03 14:43:56,368 NetUtil.py:96 - EOF occurred in violation of protocol (_ssl.c:618)
ERROR 2020-03-03 14:43:56,369 NetUtil.py:97 - SSLError: Failed to connect. Please check openssl library versions. 
Refer to: https://bugzilla.redhat.com/show_bug.cgi?id=1022468 for more details.
WARNING 2020-03-03 14:43:56,369 NetUtil.py:124 - Server at https://master-045:8440 is not reachable, sleeping for 10 seconds...
INFO 2020-03-03 14:44:06,369 NetUtil.py:70 - Connecting to https://master-045:8440/ca
ERROR 2020-03-03 14:44:06,373 NetUtil.py:96 - EOF occurred in violation of protocol (_ssl.c:618)
ERROR 2020-03-03 14:44:06,374 NetUtil.py:97 - SSLError: Failed to connect. Please check openssl library versions. 
Refer to: https://bugzilla.redhat.com/show_bug.cgi?id=1022468 for more details.
WARNING 2020-03-03 14:44:06,374 NetUtil.py:124 - Server at https://master-045:8440 is not reachable, sleeping for 10 seconds...
 
````
修改ambari-agent.ini 配置文件  
在 [security] 下面增加一行代码  [force_https_protocol=PROTOCOL_TLSv1_2 ] ,重启 agent
````
vi /etc/ambari-agent/conf/ambari-agent.ini
 
 
[security] 
force_https_protocol=PROTOCOL_TLSv1_2
 
 
ambari-agent restart
````