

# 🚀 Cài đặt môi trường cho Raspberry Pi 4

## 🛠️ 1. Cập nhật hệ thống
- `sudo apt-get update`  
- `sudo apt-get upgrade`  

## 📷 2. Cài đặt OpenCV
- `pip3 install opencv-python --break-system-packages`  

## ⚙️ 3. Cài đặt CMake
- `sudo apt install cmake`  
- `cmake --version`  

## 🧠 4. Cài đặt dlib (⚠️ Mất khoảng 1 giờ để hoàn tất)
- `pip3 install dlib --break-system-packages`  

## 🧑‍🤝‍🧑 5. Cài đặt thư viện face_recognition
- `pip3 install face_recognition --break-system-packages`  

## 📊 6. Cài đặt các thư viện xử lý Excel
- **xlwt** *(Ghi dữ liệu vào file Excel)*:  
  - `pip3 install xlwt --break-system-packages`  
- **xlrd** *(Đọc dữ liệu từ file Excel)*:  
  - `pip3 install xlrd --break-system-packages`  
- **xlutils** *(Tiện ích mở rộng cho Excel)*:  
  - `pip3 install xlutils --break-system-packages`  

---

💡 **Lưu ý:**  
- `--break-system-packages` cho phép cài đặt thư viện vào môi trường hệ thống khi dùng Python 3.12.  
- Quá trình cài đặt `dlib` có thể mất thời gian, hãy kiên nhẫn. ⏳  

- `pip3 install torch torchvision --extra-index-url https://download.pytorch.org/whl/cpu --break-system-packages`
- `sudo pip3 install firebase-admin --break-system-packages`
