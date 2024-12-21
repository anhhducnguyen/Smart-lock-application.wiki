
## Send Email

**Step 1 .** Create `authentication`

```bash
python manage.py startapp authentication
```
**Step 2 .** Make sure `setting.py` is added

```python
INSTALLED_APPS = [
'authentication',
]
```
**Step 3 .** Make sure `project/info.py` is added

```python
EMAIL_USE_TLS=True
EMAIL_HOST=your_email_host
EMAIL_HOST_USER=your_email_user
EMAIL_HOST_PASSWORD=your_email_password
EMAIL_PORT=587
```
**Step 3 .** Make sure `project/urls.py` is added

```python
from django.urls import path, include. include

urlpatterns = [
 path('admin/', admin.site.urls),
 path('', include('authentication.urls'))
]
```

**Step 4 .** Make sure to add `project/wsgi.py`

```python
app = application
```

**Step 4 .** Make sure to add `authentication/token.py`

```python
from django.contrib.auth.tokens import PasswordResetTokenGenerator

from six import text_type

class TokenGenerator(PasswordResetTokenGenerator):
 def _make_hash_value(self,user,timestamp):
 return (
 text_type(user.pk) + text_type(timestamp)
 # text_type(user.profile.signup_confirmation)
 )

generate_token = TokenGenerator()
```

**Step 5 .** Create `authentication/urls.py`

```python
from django.contrib import admin
from django.urls import path, include
from . import views

urlpatterns = [
path('', views.home, name='home'),
path('signup', views.signup, name='signup'),
path('activate/<uidb64>/<token>', views.activate, name='activate'),
path('signin', views.signin, name='signin'),
path('signout', views.signout, name='signout'),
]
```

**Step 5 .** Install the library

```bash
pip install six
```

**Step 6 .** Make sure this is there so it finds the templates folder `project/settings.py`

```python
TEMPLATES = [
{
'DIRS': ["templates"],
},
]
```
**Step 7 .** Configure gmail in `project/settings.py`

```python
from . info import *

EMAIL_USE_TLS = EMAIL_USE_TLS
EMAIL_HOST = EMAIL_HOST
EMAIL_HOST_USER = EMAIL_HOST_USER
EMAIL_HOST_PASSWORD = EMAIL_HOST_PASSWORD
EMAIL_PORT = EMAIL_PORT
```
