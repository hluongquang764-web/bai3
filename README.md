# Hệ thống Quản lý Sinh viên - Lương Quang Hà

Ứng dụng web quản lý sinh viên được xây dựng bằng Django, triển khai hoàn toàn bằng Docker trên Ubuntu Server, truy cập công khai qua Cloudflare Tunnel.
# Họ và Tên: Lương Quang Hà
# Mssv: K225480106010
# Lớp: K58.KTP

**Live demo:** https://luongquangha.io.vn

---

## Mô tả

Hệ thống cho phép quản lý thông tin sinh viên bao gồm: họ tên, MSSV, lớp, email, ngày sinh. Người dùng có thể thêm, sửa, xóa và tìm kiếm sinh viên thông qua giao diện web trực quan. Toàn bộ hệ thống được đóng gói trong Docker và có thể triển khai chỉ với một lệnh.

---

## Công nghệ sử dụng

| Công nghệ | Phiên bản | Vai trò |
|-----------|-----------|---------|
| Python | 3.11 | Ngôn ngữ lập trình |
| Django | 4.2 | Web framework chính |
| MariaDB | 10.11 | Cơ sở dữ liệu quan hệ |
| phpMyAdmin | latest | Quản lý database qua giao diện web |
| Nginx | latest | Reverse proxy, điều hướng traffic |
| Cloudflare Tunnel | latest | Expose server ra internet qua domain |
| Docker & Docker Compose | - | Đóng gói và quản lý container |
| Ubuntu Server | 24.04 | Hệ điều hành máy chủ |

---

## Tính năng

- Xem danh sách sinh viên với đầy đủ thông tin
- Thêm sinh viên mới
- Sửa thông tin sinh viên
- Xóa sinh viên
- Tìm kiếm theo tên, MSSV, lớp
- Giao diện web trực quan, dễ sử dụng
- Truy cập công khai qua domain HTTPS

---

## Kiến trúc hệ thống

```
Internet
    |
    v
Cloudflare Tunnel (luongquangha.io.vn)
    |
    v
Nginx (port 80)  <-- reverse proxy -->  Django (port 8000)
                                              |
                                              v
                                        MariaDB (port 3306)
                                              |
                                              v
                                        phpMyAdmin (port 8081)
```

---

## Quá trình triển khai từng bước

### Bước 1: SSH vào server Ubuntu

```bash
ssh luongha@172.21.209.143
```

> Đăng nhập vào Ubuntu Server 24.04 qua SSH từ máy Windows.

<img width="1233" height="724" alt="image" src="https://github.com/user-attachments/assets/a9ca9257-83e9-41a0-a524-f7a0184e53da" />


---

### Bước 2: Tạo cấu trúc thư mục dự án

```bash
mkdir -p ~/myapp/django/app
mkdir -p ~/myapp/mariadb/data
mkdir -p ~/myapp/nginx
cd ~/myapp
```

> Tạo cấu trúc thư mục chuẩn cho project Django + Docker.

<img width="1237" height="726" alt="image" src="https://github.com/user-attachments/assets/31296c00-ea50-4335-ac04-cc4f5d8181ee" />

---

### Bước 3: Khởi động MariaDB và phpMyAdmin

```bash
cd ~/myapp && docker-compose up -d mariadb phpmyadmin
docker ps
```

> Khởi động database MariaDB và giao diện quản lý phpMyAdmin.

<img width="1239" height="725" alt="image" src="https://github.com/user-attachments/assets/3864569f-a078-404f-9004-edca569b387a" />


---

### Bước 4: Tạo các file Django

Tạo `requirements.txt`:
```
Django==4.2
mysqlclient==2.2.0
```

Tạo `Dockerfile`:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN apt-get update && apt-get install -y \
    default-libmysqlclient-dev gcc pkg-config \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --timeout=120 -r requirements.txt
COPY app/ .
EXPOSE 8000
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

<img width="1236" height="726" alt="image" src="https://github.com/user-attachments/assets/0c808c35-65f9-49b0-a62c-0b799cf79c25" />


---

### Bước 5: Build và khởi động Django container

```bash
docker-compose build django
docker-compose up -d django
docker ps
```

> Build image Django từ Dockerfile và khởi động container.

<img width="1231" height="811" alt="image" src="https://github.com/user-attachments/assets/1b77723a-71f4-40b9-a6d6-5ed66f477ebc" />
<img width="1235" height="806" alt="image" src="https://github.com/user-attachments/assets/f44d8d5b-c9c0-4152-8893-4b0e111ddc71" />
<img width="1241" height="810" alt="image" src="https://github.com/user-attachments/assets/4f6ff0b5-a51f-4bed-8785-ee082bf3225c" />

---

### Bước 6: Chạy database migration

```bash
docker exec django python manage.py makemigrations
docker exec django python manage.py migrate
```

> Tạo bảng trong database theo models Django đã định nghĩa.

<img width="1234" height="708" alt="image" src="https://github.com/user-attachments/assets/990cc3c8-12ad-4d04-84b1-c043ad6d69e5" />


---

### Bước 7: Kiểm tra app chạy lần đầu

Mở trình duyệt vào: `http://172.21.209.143:8000`

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d74825e0-3f81-4fd2-bea0-ca7074686ac1" />


---

### Bước 8: Thêm sinh viên và test chức năng

Thêm sinh viên, kiểm tra chức năng Sửa, Xóa, Tìm kiếm.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/21e711ab-0d56-4b27-950c-d5fc8662f381" />


---

### Bước 9: Kiểm tra database trên phpMyAdmin

Mở trình duyệt vào: `http://172.21.209.143:8081`

> Đăng nhập phpMyAdmin, kiểm tra database `studentdb` và bảng `students_student`.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c78cf9d7-52ab-4241-b09c-c57d620cd841" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2d1450b5-75d7-4b01-b94b-a309e6404465" />


---

### Bước 10: Cấu hình Nginx làm reverse proxy

```bash
cat > ~/myapp/nginx/nginx.conf << 'EOF'
events {}
http {
  server {
    listen 80;
    server_name luongquangha.io.vn _;
    location / {
      proxy_pass http://django:8000;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
    }
  }
}
EOF

docker cp ~/myapp/nginx/nginx.conf mynginx:/etc/nginx/nginx.conf
docker restart mynginx
```

> Cấu hình Nginx để điều hướng traffic từ port 80 vào Django port 8000.

<!-- Chèn ảnh: Chụp màn hình nginx restart thành công, lưu tên 10_nginx.png -->
![Bước 10 - Cấu hình Nginx](images/10_nginx.png)

---

### Bước 11: Cấu hình Cloudflare Tunnel

1. Đăng nhập vào [Cloudflare Zero Trust](https://dash.cloudflare.com)
2. Vào **Networks > Tunnels**
3. Tạo tunnel mới hoặc dùng tunnel sẵn có
4. Vào tab **Hostname routes** > **Add hostname route**
5. Điền thông tin:
   - **Hostname:** `luongquangha.io.vn`
   - **Service URL:** `http://172.21.209.143:8000`
6. Click **Save**

<!-- Chèn ảnh: Chụp màn hình tunnel HEALTHY trên Cloudflare dashboard, lưu tên 11_tunnel.png -->
![Bước 11 - Cloudflare Tunnel HEALTHY](images/11_tunnel.png)

<!-- Chèn ảnh: Chụp màn hình hostname route đã tạo thành công, lưu tên 12_route.png -->
![Bước 11 - Hostname Route](images/12_route.png)

---

### Bước 12: Truy cập qua domain công khai

Mở trình duyệt vào: `https://luongquangha.io.vn`

<!-- Chèn ảnh: Chụp màn hình app chạy trên domain luongquangha.io.vn, lưu tên 13_live.png -->
![Bước 12 - Live Demo trên domain](images/13_live.png)

---

## Cấu trúc thư mục

```
myapp/
├── docker-compose.yml
├── django/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── manage.py
│       ├── mysite/
│       │   ├── settings.py
│       │   └── urls.py
│       ├── students/
│       │   ├── models.py
│       │   ├── views.py
│       │   ├── urls.py
│       │   └── migrations/
│       └── templates/
│           ├── base.html
│           └── students/
│               ├── danh_sach.html
│               └── form.html
├── nginx/
│   └── nginx.conf
└── mariadb/
    └── data/
```

---

## Xử lý sự cố (Troubleshooting)

### 1. Lỗi timeout khi pip install

**Nguyên nhân:** Mạng server chậm, pip bị timeout khi tải Django.

**Lỗi:**
```
TimeoutError: The read operation timed out
pip._vendor.urllib3.exceptions.ReadTimeoutError
```

**Giải pháp:** Thêm flag `--timeout` vào lệnh pip trong Dockerfile:
```bash
sed -i 's/pip install -r requirements.txt/pip install --timeout=120 -r requirements.txt/' ~/myapp/django/Dockerfile
docker-compose build django
```

---

### 2. Lỗi TemplateSyntaxError - Unclosed block tag

**Nguyên nhân:** File `danh_sach.html` thiếu thẻ `{% endblock %}` ở cuối.

**Lỗi:**
```
TemplateSyntaxError: Unclosed tag on line 2: 'block'. 
Looking for one of: endblock.
```

**Giải pháp:** Thêm `{% endblock %}` vào cuối file template:
```bash
docker exec django sh -c "echo '{% endblock %}' >> /app/templates/students/danh_sach.html"
```

---

### 3. Lỗi SSH mất kết nối

**Nguyên nhân:** IP server thay đổi sau khi restart.

**Lỗi:**
```
client_loop: send disconnect: Connection reset
Connection to 172.21.212.93 closed.
```

**Giải pháp:** Kiểm tra IP mới và SSH lại:
```bash
ssh luongha@<IP_MOI>
```

---

### 4. Nginx vẫn hiện app cũ sau khi sửa config

**Nguyên nhân:** Nginx dùng file `nginx.conf` chính được mount từ docker-compose, không phải `conf.d/default.conf`.

**Giải pháp:** Sửa đúng file `nginx.conf` và restart container:
```bash
docker cp ~/myapp/nginx/nginx.conf mynginx:/etc/nginx/nginx.conf
docker restart mynginx
```

---

### 5. Lỗi device or resource busy khi copy file vào container

**Nguyên nhân:** File được mount trực tiếp từ host vào container qua volume trong docker-compose.

**Lỗi:**
```
Error response from daemon: unlinkat /etc/nginx/nginx.conf: device or resource busy
```

**Giải pháp:** Không cần copy file, chỉ cần sửa file trên host rồi restart container:
```bash
# Sua file tren host
vi ~/myapp/nginx/nginx.conf
# Restart de ap dung thay doi
docker restart mynginx
```

---

## Địa chỉ truy cập

| Dịch vụ | Địa chỉ | Ghi chú |
|---------|---------|---------|
| Web App (public) | https://luongquangha.io.vn | Truy cập toàn cầu |
| Web App (local) | http://172.21.209.143:8000 | Truy cập nội bộ |
| phpMyAdmin | http://172.21.209.143:8081 | Quản lý database |

---

