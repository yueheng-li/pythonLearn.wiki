``` python
Win7下Python2.7环境安装paramiko模块，经过安装并测试成功，整理文档如下：
1.下载安装Windows版本的Python2.7，我默认装在C:\Python27
　　我的python已经安装，这里不做python2.7的安装步骤的详解
2.下载PyCrypto2.6 for Python 2.7 64bit
　　地址为: http://www.voidspace.org.uk/python/modules.shtml#pycrypto　
　　以管理员权限执行安装程序，一路Next即可　
3.下载安装ecdsa-0.10.tar.gz
　　地址: https://pypi.python.org/packages/source/e/ecdsa/ecdsa-0.10.tar.gz  并解压缩
　　进入安装目录，执行 python setup.py install 
　 （我的ecdsa是解压到桌面的，进入dos命令执行 如下命令即可）
C:\Users\xxxx>cd Desktop\ecdsa-0.10\
C:\Users\xxxx\Desktop\ecdsa-0.10>python setup.py install
4.下载paramiko压缩包
地址为：https://pypi.python.org/packages/source/p/paramiko/paramiko-1.13.0.tar.gz
解压缩后从cmd进入解压缩目录，执行命令
C:\Users\xxx>cd Desktop\paramiko-1.13.0
C:\Users\xxxx\Desktop\paramiko-1.13.0>python setup.py install
5.确认安装成功
在cmd中执行C:\Python27\python进入python环境，输入import paramiko无错误提示则表示安装成功!
```