# 一.安装准备工作
## 1.必须禁用SELinux才能使Ambari设置正常运行
必须禁用SELinux才能使Ambari设置正常运行
````
setenforce 0
````
永久禁用方法:
设置 /etc/selinux/下 SELINUX=disabled 
修改后重启电脑
## 2.免密ssh(不用root)
创建用户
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
#创建用户组

````
## 3.httpd
安装方法参见服务安装
````shell
#关闭防火墙
[root@ntimes4th ~]# systemctl stop firewalld
````
 上传文件到/var/www/html目录后解压发布
## 4.依赖包
postgresql.x86_64 0:9.2.24-4.el7_8                 postgresql-libs.x86_64 0:9.2.24-4.el7_8                 postgresql-server.x86_64 0:9.2.24-4.el7_8

# 二.配置ambari