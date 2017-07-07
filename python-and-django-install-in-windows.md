# python download
[Windows X86-64 MSI Installer (2.7.1) [1] (sig)](https://www.python.org/download/releases/2.7.1/)下载

# python install 和环境变量设定


# setuptools 36.0.1 download
* [setuptools-36.0.1.zip (md5)](https://pypi.python.org/pypi/setuptools)下载
* 解压缩并进入
``` python
cd C:\Python271\setuptools-36.0.1
easy_install.py django
安装完成后
C:\Python271\Scripts>python
Python 2.7.1 (r271:86832, Nov 27 2010, 17:19:03) [MSC v.1500 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> import django
>>> print(django.get_version())
1.11.3
>>>
# 做成django工程
cd C:\Python271\Lib\site-packages\django-1.11.3-py2.7.egg\django\bin
django-admin.py startproject myDjangoProject
```
## 注意
如果发生这个错误ImportError: No module named pytz，请使用easy_install.py pytz 安装


