# **一.介绍**


VirtualEnv用于在一台机器上创建多个独立的python运行环境，VirtualEnvWrapper为前者提供了一些便利的命令行上的封装。

使用 VirtualEnv 的理由：

   *  隔离项目之间的第三方包依赖，如A项目依赖django1.2.5，B项目依赖django1.3。 
   *  为部署应用提供方便，把开发环境的虚拟环境打包到生产环境即可,不需要在服务器上再折腾一翻。

在开发Python应用程序的时候，系统安装的Python3只有一个版本,如3.4。所有第三方的包都会被pip安装到Python3的site-packages目录下。

如果我们要同时开发多个应用程序，那这些应用程序都会共用一个Python，就是安装在系统的Python 3。如果应用A需要jinja 2.7，而应用B需要jinja 2.6怎么办？

这种情况下，每个应用可能需要各自拥有一套“独立”的Python运行环境。virtualenv就是用来为一个应用创建一套“隔离”的Python运行环境。


官网: https://virtualenv.pypa.io/en/latest/

github:https://pypi.org/project/virtualenv/

**相关知识:**
 pip 是一个现代的，通用的 Python 包管理工具，是easy_install的替代品，英文python  install packages ！

 Python包索引（PyPI）是Python编程语言的软件存储库。

 PyPI(Python Package Index)是python官方的第三方库的仓库，所有人都可以下载第三方库或上传自己开发的库到PyPI。PyPI推荐使用pip包管理器来下载第三方库。

  pip可正常工作在Windows、Mac OS、Unix/Linux等操作系统上，但是需要至少2.6+和3.2+的CPython或PyPy的支持。python 2.7.9 和3.4以后的版本已经内置累pip程序，所以不需要安装。

PyPA (Python Packaging Authority) 是一个管理Python 相关包方面的各项工程的工作组。


# **二.安装**
## **1.直接安装**

通过pip安装virtualenv：

 `pip install virtualenv`

测试安装:

`virtualenv --version`

搭建pipi私服
   Nexus:可参考官网,https://help.sonatype.com/repomanager3

   中文文章:https://www.jianshu.com/p/9e1cd697fa6a

## **2.无网环境安装**
   使用pip命令安装网上例子很多,pip安装本身依赖网络,此处考虑无网状态下问题

   官网下载当前python环境对应版本的免安装包https://bootstrap.pypa.io/virtualenv/

使用时直接调用即可

   `python virtualenv.pyz --help`

# **三.使用**
## **1.创建工作目录**

 `mkdir project`

 `cd project`

## **2.创建工作空间**
  早期版本默认情况下，虚拟环境会依赖系统环境中的site packages，就是说系统中已经安装好的第三方package也会安装在虚拟环境中,一般需制定参数--no-site-packages,当前版本,默认--no-site-packages无需制动,若是需要其他第三方包添加参数--system-site-packages
 ` python /root/virtualenv.pyz env`

## **3.加载虚拟环境**
 ` cd env`
 ` source bin/activate`

此时查看python位置会变为

`(env) [root@ambari-agent2 env]# which python`
`/root/project/env/bin/python`

## **4.退出虚拟环境**

`deactivate`

## **5.主要参数说明**
1. -p  指定python版本(指定一个已安装的python地址)

2. --system-site-packages：使隔离环境能访问系统环境的python安装包

3. --help 查看命令

4. --distribute：copy一个python环境的分支，默认会安装setup、pip、wheel等基础模块

5. --verbose: 输出设备上显示运行信息。

6. --q :不显示运行信息

​7. --download  从pypi上预安装软件。

8. --clear  仅保留原始的python

9​. --always-copy:通常是指向文件，而不是复制。

​10. --relocatable 重定向，为virtrualenv环境提供重定向

11. --extra-search-dir=DIR​  setuptools和pip目录

12​. prompt=PROMPT  替换前缀。