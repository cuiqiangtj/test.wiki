# 一.安装准备工作
## (一).必须禁用SELinux才能使Ambari设置正常运行
必须禁用SELinux才能使Ambari设置正常运行
````
setenforce 0
````
永久禁用方法:
设置 /etc/selinux/下 SELINUX=disabled 
修改后重启电脑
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
## (四).其他需准备的依赖包
postgresql.x86_64 0:9.2.24-4.el7_8                 postgresql-libs.x86_64 0:9.2.24-4.el7_8                 postgresql-server.x86_64 0:9.2.24-4.el7_8

# 二.配置ambari