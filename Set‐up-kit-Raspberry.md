# 🛠️ Set-up Kit Raspberry Pi

---

## 1️⃣ Cài đặt hệ điều hành

🔗 **Tham khảo chi tiết**: [Set up your SD card | Raspberry Pi](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up)  

---

#### 🚀 **Bước 1: Tải và cài đặt Raspberry Pi Imager**  
1. Truy cập trang chủ: [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)  
2. Tải xuống **Raspberry Pi Imager** phù hợp với hệ điều hành máy tính của bạn.  
3. Chạy file `.exe` vừa tải về và hoàn tất các bước cài đặt cơ bản.

---

#### ⚙️ **Bước 2: Cài đặt hệ điều hành lên thẻ nhớ**  
1. Mở **Raspberry Pi Imager**.  
2. Chọn các mục sau:  
   - **CHOOSE DEVICE**: Chọn **Raspberry Pi 4** *(hoặc model bạn đang sử dụng)*.  
   - **CHOOSE OS**: Chọn **Raspberry Pi OS (64-bit)** *(khuyến nghị để tận dụng tối đa phần cứng)*.  
   - **CHOOSE STORAGE**: Chọn thẻ nhớ vừa cắm vào máy tính.  

![Raspberry Pi Imager](https://github.com/user-attachments/assets/49b93b8c-4882-4e16-818c-97abd0d32ec6)  

---

#### 📝 **Bước 3: Ghi dữ liệu vào thẻ nhớ**  
1. Sau khi chọn đầy đủ các mục, nhấn **WRITE** để bắt đầu ghi hệ điều hành vào thẻ nhớ.  
2. Chờ đến khi hiển thị thông báo **"Write Successful"** như bên dưới.  

![Write Success](https://github.com/user-attachments/assets/83800752-e229-4cd8-a3fe-a9a78303c3ee)  

---

#### ✅ **Hoàn tất**  
- Khi thấy thông báo thành công, rút thẻ nhớ ra khỏi máy tính.  
- Cắm thẻ vào **Raspberry Pi** và khởi động thiết bị. 

## 2. Kết nối SSH

## 2.1. Cài đặt và sử dụng PuTTY (Phần mềm SSH phổ biến trên Windows)

#### 🛠️ Bước 1: Tải và cài đặt PuTTY  
- Truy cập [trang web chính thức của PuTTY](https://www.putty.org).  
- Tải xuống phiên bản phù hợp với hệ điều hành của bạn (32-bit hoặc 64-bit).  
- Tiến hành cài đặt như các phần mềm thông thường.

---

#### 🌐 Bước 2: Xác định địa chỉ IP của Raspberry Pi  
Để kết nối, bạn cần biết địa chỉ IP của Raspberry Pi.  

- Mở **Terminal** (nếu đang thao tác trực tiếp trên Pi) và nhập: 
 
  ```bash
  hostname -I
  ```

## 🔗 Bước 3: Mở PuTTY và kết nối SSH  

1. Mở **PuTTY** sau khi đã cài đặt.  
2. Trong mục **Host Name (or IP address)**, nhập địa chỉ IP của **Raspberry Pi** *(ví dụ: `192.168.1.x`)*.  
3. Đảm bảo:  
   - **Port**: `22` *(mặc định cho SSH)*.  
   - **Connection type**: **SSH**.  
4. Nhấn **Open** để bắt đầu kết nối.  

![PuTTY SSH Connection](https://github.com/user-attachments/assets/3dcb4475-660d-41e6-9ef6-b5c970a9d5b1)

---

## 🔐 Bước 4: Đăng nhập vào Raspberry Pi  

Khi kết nối thành công, cửa sổ **Terminal** sẽ hiện ra yêu cầu bạn nhập thông tin:  
- **Username**: `admin` *(tên người dùng bạn đã đặt lúc cài đặt hệ điều hành vào thẻ nhớ)*.  
- **Password**: `ducanh12@#`.  

![image](https://github.com/user-attachments/assets/faf5a3ed-8fe3-46b0-9abb-5411e2551d2c)

🔔 **Lưu ý:** Khi nhập mật khẩu, màn hình sẽ không hiển thị ký tự nào *(đây là cơ chế bảo mật bình thường)*.  

---

## 🖥️ 3. Kết nối SSH sử dụng **VSCode**

---

#### 🔍 **Bước 1: Cài đặt tiện ích `Remote - SSH`**

1. Mở **VSCode**.  
2. Chọn **Extensions** *(hoặc nhấn `Ctrl + Shift + X`)*.  
3. Tìm và cài đặt **`Remote - SSH`** *(của Microsoft)*.  

![Remote SSH Extension](https://github.com/user-attachments/assets/bd4da6a4-0472-485a-8131-e79ead6f0f89)  

---

#### 🔍 **Bước 2: Thêm máy chủ SSH mới**

1. Nhấn **`F1`** *(hoặc `Ctrl + Shift + P`)* để mở **Command Palette**.  
2. Nhập:  
   ```bash
   Remote - SSH: Add New SSH Hot
   ```
3. Gõ lệnh kết nối:

   ```bash
   ssh admin@192.168.1.2
   ```
4. Nhấn **Enter** để tạo file `~/.ssh/config` với nội dung:

   ```bash
   Host 192.168.1.2
        HostName 192.168.1.2
        User admin
   ```


💡 Giải thích:

* Host: Tên hiển thị trong VSCode.
* HostName: Địa chỉ IP của Raspberry Pi.
* User: Tên người dùng trên Pi (mặc định là pi nếu không đổi).

#### 🔍 **Bước 3: Kết nối tới máy chủ SSH**

1. Nhấn **F1** mở **Command Palette**.

2. Nhập:
 
   ```bash
   Remote - SSH: Connect to Host
   ```

3. Chọn 192.168.1.2 _(hoặc tên bạn đã đặt trong file config)_.

4. Khi được yêu cầu, nhập mật khẩu SSH.

5. Nhấn Enter để hoàn tất kết nối.



```bash

Command ::              
			sudo apt-get update
			sudo apt-get upgrade
CV2 ::  		pip3 install opencv-python --break-system-packages
Cmake :: 		sudo apt install cmake
			cmake --version
			pip3 install dlib --break-system-packages (it take 1 hours to install)					 
face_recognition :: 	pip3 install face_recognition --break-system-packages
 xlwt  :: 		pip3 install xlwt --break-system-packages
xlrd :; 		pip3 install xlrd --break-system-packages
xlutils :		pip3 install xlutils --break-system-packages

```























