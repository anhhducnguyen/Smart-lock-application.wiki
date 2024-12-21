
## 1. **Thành phần chính trong hệ thống gửi email**

- Backend gửi email (Email Backend): Django hỗ trợ nhiều loại backend để xử lý gửi email, bao gồm:
  - **django.core.mail.backends.smtp.EmailBackend:** Sử dụng SMTP server để gửi email (phổ biến nhất).
  - **django.core.mail.backends.console.EmailBackend:** In email ra console thay vì gửi (dùng trong môi trường phát triển).
  - **django.core.mail.backends.filebased.EmailBackend:** Lưu email vào file thay vì gửi.
  - **django.core.mail.backends.locmem.EmailBackend:** Lưu email vào bộ nhớ cục bộ (RAM) thay vì gửi.

- **SMTP server:** Là máy chủ xử lý và chuyển tiếp email (ví dụ: Gmail SMTP server, Outlook SMTP server, v.v.).
- Thư viện Django Mail: Django cung cấp lớp và hàm để quản lý việc gửi email, như:
  - **send_mail:** Gửi email đơn giản.
  - **EmailMessage:** Tùy chỉnh email chi tiết hơn.
  - **send_mass_mail:** Gửi nhiều email cùng lúc.

## 2. **Quá trình gửi email**

1. **Cấu hình SMTP:**

- Django cần kết nối đến một server SMTP bằng cách cung cấp thông tin như host, port, username, password, và các thiết lập bảo mật (TLS/SSL).
- Các thông tin này được khai báo trong tệp settings.py.

2. **Tạo email:**

- Email được tạo bằng cách chỉ định các thành phần như tiêu đề, nội dung, người gửi, và danh sách người nhận.
- Có thể thêm các tệp đính kèm, định dạng HTML, hoặc CC/BCC nếu cần.

3. **Gửi email:**

- Django gửi email bằng cách sử dụng backend được cấu hình. Nếu dùng `SMTPBackend`, Django sẽ thực hiện kết nối với server SMTP, gửi dữ liệu email, và nhận phản hồi từ server.

4. **Xử lý lỗi:**

- Nếu có lỗi (ví dụ, thông tin đăng nhập không đúng, kết nối đến server thất bại), Django sẽ ném ra exception, trừ khi `fail_silently=True`.

## 3. **Các lợi ích của hệ thống gửi email trong Django**
**Tích hợp dễ dàng:** Django hỗ trợ nhiều backend, giúp linh hoạt trong việc triển khai email ở các môi trường khác nhau.
**Bảo mật tốt:** Hỗ trợ giao thức bảo mật TLS/SSL.
**Tùy chỉnh mạnh mẽ:** Có thể tùy chỉnh chi tiết email (HTML, tệp đính kèm, v.v.).

## 4. **Một số khái niệm quan trọng**
- **SMTP Server:** Là nơi xử lý và chuyển tiếp email từ ứng dụng đến người nhận.
- **TLS/SSL:** Giao thức mã hóa giúp bảo mật quá trình gửi email.
- **HTML Email:** Email có nội dung định dạng bằng HTML, cho phép hiển thị giao diện đẹp hơn so với văn bản thuần.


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
