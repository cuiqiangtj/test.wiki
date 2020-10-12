一.安装准备工作
1.必须禁用SELinux才能使Ambari设置正常运行
必须禁用SELinux才能使Ambari设置正常运行
setenforce 0
永久禁用方法:
设置 /etc/selinux/下 SELINUX=disabled 
修改后重启电脑
1.免密ssh(不用root)
2.创建用户
3.httpd
关闭防火墙
``
systemctl stop firewalld
``

二.配置ambari