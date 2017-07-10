```
# settings.py add
STATIC_URL = '/static/'
# Additional locations of static files
STATICFILES_DIRS = (
    # Put strings here, like "/home/html/static" or "C:/www/django/static".
    # Always use forward slashes, even on Windows.
    # Don't forget to use absolute paths, not relative paths.
    os.path.join(os.path.dirname(__file__), '..', 'static').replace('\\','/'),
    os.path.join('static'),
)

# urls.py modify
from django.conf import settings
from django.views.static import serve
urlpatterns = [
    url(r'^static/(?P<path>.*)$',serve,{"document_root":settings.STATICFILES_DIRS}),
] 

# test
static 文件夹追加
test.css static目录下追加，
启动python manage.py runserver 0.0.0.0:8087
http://localhost:8087/static/test.css 被表示设置成功
```