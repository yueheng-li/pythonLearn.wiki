``` python
>>>cd path
>>>django-admin.py startproject HelloWorld
>>>python manage.py runserver 0.0.0.0:8000
django.utils.encoding.DjangoUnicodeDecodeError: 'utf8' codec can't decode byte 0x83 in position 0: invalid start byte. You passed in 

'\x83A\x83N\x83Z\x83X\x8b\x96\x89\xc2\x82\xc5\x8b\xd6\x82\xb6\x82\xe7\x82\xea\x82\xbd\x95\xfb\x96@\x82\xc5\x83\\\x83P\x83b\x83g\x82\xc9\x83A\x83N\x83Z\x83X\x82\xb5\x82\xe6\x82\xa4\x82\xc6\x82\xb5\x82\xdc\x82\xb5\x82\xbd\x81B' (<type 'str'>)
```

## 原因：
* 端口占用，换个端口试一下
* 编码问题，C:\Python271\Lib\site-packages下建立sitecustomize.py，
``` python
>>>python
>>>import sys
>>>sys.getdefaultencoding()
ascii
# sitecustomize.py
import sys
sys.setdefaultencoding('utf-8')
确认方法：
>>>python
>>>import sys
>>>sys.getdefaultencoding()
utf-8
```

## 启动
python manage.py runserver 0.0.0.0:8087
```
You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
July 10, 2017 - 09:17:55
Django version 1.11.3, using settings 'myDjangoProject.settings'
Starting development server at http://0.0.0.0:8087/
Quit the server with CTRL-BREAK.
```

http://localhost:8087/
