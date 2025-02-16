# 🖥️ Khắc phục lỗi VNC Viewer bị "timeout" trên Raspberry Pi 4

Dịch vụ **VNC Server** đang ở trạng thái `inactive (dead)`. Làm theo các bước dưới đây để khắc phục:

## 🛠️ 1. Kích hoạt dịch vụ VNC  
`sudo systemctl enable vncserver-x11-serviced`  
Lệnh này đảm bảo dịch vụ tự động khởi động cùng hệ thống.  

## 🚀 2. Khởi động lại dịch vụ  
`sudo systemctl start vncserver-x11-serviced`  
Khởi động dịch vụ VNC nếu nó chưa chạy.  

## 🔍 3. Kiểm tra trạng thái dịch vụ  
`sudo systemctl status vncserver-x11-serviced`  
**Kết quả mong đợi:** `Active: active (running)`

## ⚙️ 4. Kiểm tra cài đặt giao diện VNC  
Mở công cụ cấu hình Raspberry Pi:  
`sudo raspi-config`  
- Chọn **Interface Options**  
- Chọn **VNC** → **Enable**  

## 🌐 5. Kiểm tra địa chỉ IP của Raspberry Pi  
`hostname -I`  
Sử dụng địa chỉ IP này để kết nối từ VNC Viewer.  
**Ví dụ:** `192.168.1.100:5900`

## 🔄 6. Khởi động lại Raspberry Pi (nếu cần)  
`sudo reboot`  

💡 **Lưu ý:**  
- Đảm bảo Raspberry Pi và máy tính đang dùng VNC Viewer nằm trong cùng một mạng.  
- Tường lửa phải mở cổng **5900** cho VNC.  

Chúc bạn thành công! 🚀  
