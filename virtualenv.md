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
````pip install virtualenv````
测试安装:
`virtualenv --version`
## **1.搭建私服**
   Nexus:可参考官网搭建PyPI方法,https://help.sonatype.com/repomanager3
   中文文章:https://www.jianshu.com/p/9e1cd697fa6a
   2.使用pip命令安装网上例子很多,pip安装本身依赖网络,此处考虑无网状态下问题

  

