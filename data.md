\# Hướng dẫn kết nối Domain + HTTPS cho VPS



\## BƯỚC 1: CẤU HÌNH DNS TẠI TENTEN.VN



\### 1.1. Đăng nhập vào https://id.tenten.vn/

\### 1.2. Vào mục "Quản lý Domain" → Chọn domain `traffic058.io.vn`

\### 1.3. Tìm mục "Quản lý DNS" hoặc "DNS Records"

\### 1.4. Thêm 2 bản ghi DNS sau:



```

Loại: A

Tên: @

Giá trị: 130.94.7.8

TTL: 3600



Loại: A

Tên: www

Giá trị: 130.94.7.8

TTL: 3600

```



\*\*Giải thích:\*\*

\- Bản ghi `@` → trỏ `traffic058.io.vn` về IP VPS

\- Bản ghi `www` → trỏ `www.traffic058.io.vn` về IP VPS

\- TTL 3600 = 1 giờ (thời gian cache DNS)



\### 1.5. Lưu lại và đợi 5-30 phút để DNS cập nhật



\### 1.6. Kiểm tra DNS đã trỏ đúng chưa:

```powershell

\# Trên Windows PowerShell

nslookup traffic058.io.vn

```



Kết quả phải hiện:

```

Name:    traffic058.io.vn

Address: 130.94.7.8

```



---



\## BƯỚC 2: CÀI ĐẶT HTTPS TRÊN VPS (Windows Server 2022)



\### Phương án A: Dùng Caddy (Đơn giản nhất - Khuyên dùng)



\#### 2.1. Download Caddy

```powershell

\# Download từ: https://caddyserver.com/download

\# Chọn Platform: Windows amd64

\# Tải file: caddy\_windows\_amd64.zip

```



\#### 2.2. Giải nén và chạy

```powershell

\# Giải nén caddy.exe vào C:\\caddy\\

cd C:\\caddy

```



\#### 2.3. Tạo file Caddyfile

Tạo file `C:\\caddy\\Caddyfile` (không có đuôi .txt):

```

traffic058.io.vn {

&nbsp;   reverse\_proxy localhost:8080

}



www.traffic058.io.vn {

&nbsp;   redir https://traffic058.io.vn{uri}

}

```



\#### 2.4. Mở port firewall

```powershell

\# Port 80 cho HTTP (bắt buộc để lấy SSL)

New-NetFirewallRule -DisplayName "Caddy HTTP" -Direction Inbound -LocalPort 80 -Protocol TCP -Action Allow



\# Port 443 cho HTTPS

New-NetFirewallRule -DisplayName "Caddy HTTPS" -Direction Inbound -LocalPort 443 -Protocol TCP -Action Allow

```



\#### 2.5. Chạy Caddy

```powershell

cd C:\\caddy

.\\caddy.exe run

```



\*\*Caddy sẽ tự động:\*\*

\- Lấy SSL certificate từ Let's Encrypt

\- Tự động gia hạn mỗi 60 ngày

\- Redirect HTTP → HTTPS



\#### 2.6. Chạy Go server (cửa sổ terminal khác)

```powershell

cd webrtc-stream

go run main.go

```



\#### 2.7. Truy cập

```

https://traffic058.io.vn

```



---



\### Phương án B: Dùng Nginx + Certbot (Phức tạp hơn)



\#### 2.1. Cài đặt Nginx cho Windows

Download từ: http://nginx.org/en/download.html



```powershell

\# Giải nén vào C:\\nginx

cd C:\\nginx

```



\#### 2.2. Sửa file `C:\\nginx\\conf\\nginx.conf`

```nginx

http {

&nbsp;   server {

&nbsp;       listen 80;

&nbsp;       server\_name traffic058.io.vn www.traffic058.io.vn;

&nbsp;       

&nbsp;       location / {

&nbsp;           proxy\_pass http://localhost:8080;

&nbsp;           proxy\_http\_version 1.1;

&nbsp;           proxy\_set\_header Upgrade $http\_upgrade;

&nbsp;           proxy\_set\_header Connection "upgrade";

&nbsp;           proxy\_set\_header Host $host;

&nbsp;       }

&nbsp;   }

}

```



\#### 2.3. Chạy Nginx

```powershell

cd C:\\nginx

start nginx.exe

```



\#### 2.4. Cài SSL bằng win-acme

```powershell

\# Download từ: https://www.win-acme.com/

\# Chạy wacs.exe

\# Chọn: N → Create certificate

\# Chọn: 2 → Manual input

\# Nhập: traffic058.io.vn,www.traffic058.io.vn

\# Chọn cài đặt cho Nginx

```



---



\## BƯỚC 3: SỬA CODE ĐỂ HỖ TRỢ HTTPS



\### 3.1. Không cần sửa gì nếu dùng Caddy

Caddy tự động xử lý HTTPS, WebSocket vẫn hoạt động bình thường.



\### 3.2. File index.html sẽ tự động dùng wss://

WebSocket sẽ tự động nâng cấp lên `wss://` khi truy cập qua HTTPS:



```javascript

// Dòng 51 trong index.html - Không cần sửa

const wsUrl = `ws://${window.location.host}/ws`;

// Trình duyệt tự động chuyển thành wss:// khi dùng HTTPS

```



---



\## BƯỚC 4: KIỂM TRA



\### 4.1. Kiểm tra DNS

```powershell

nslookup traffic058.io.vn

\# Phải trả về: 130.94.7.8

```



\### 4.2. Kiểm tra HTTPS

Truy cập: https://traffic058.io.vn

\- Phải thấy ổ khóa xanh/Secure trên trình duyệt

\- Không có cảnh báo certificate



\### 4.3. Kiểm tra WebSocket

Mở DevTools (F12) → Console, phải thấy:

```

WebSocket connection to 'wss://traffic058.io.vn/ws' succeeded

```



\### 4.4. Test từ điện thoại

\- Mở https://traffic058.io.vn trên điện thoại

\- Nhấn "Bắt đầu Stream"

\- Camera phải hoạt động và stream về Local PC



---



\## BƯỚC 5: TỰ ĐỘNG CHẠY KHI KHỞI ĐỘNG



\### 5.1. Tạo Task Scheduler cho Caddy

```powershell

\# Mở Task Scheduler → Create Basic Task

\# Name: Caddy Server

\# Trigger: When computer starts

\# Action: Start a program

\# Program: C:\\caddy\\caddy.exe

\# Arguments: run

\# Start in: C:\\caddy

```



\### 5.2. Tạo Task Scheduler cho Go Server

```powershell

\# Tương tự như trên

\# Name: WebRTC Server

\# Program: C:\\Go\\bin\\go.exe

\# Arguments: run main.go

\# Start in: C:\\webrtc-stream

```



---



\## TROUBLESHOOTING



\### Lỗi: DNS chưa trỏ về IP

\*\*Nguyên nhân:\*\* DNS chưa cập nhật

\*\*Giải pháp:\*\* Đợi 30 phút - 2 giờ, kiểm tra lại bằng `nslookup`



\### Lỗi: Certificate không được cấp

\*\*Nguyên nhân:\*\* Port 80 chưa mở hoặc Caddy chưa truy cập được

\*\*Giải pháp:\*\*

```powershell

\# Kiểm tra port 80 đang lắng nghe chưa

netstat -an | findstr :80



\# Tắt firewall tạm để test

Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False

```



\### Lỗi: WebSocket không kết nối qua HTTPS

\*\*Nguyên nhân:\*\* Trình duyệt block mixed content

\*\*Giải pháp:\*\* Code đã tự động dùng wss://, không cần sửa



\### Lỗi: Camera không hoạt động trên HTTPS

\*\*Nguyên nhân:\*\* Trình duyệt yêu cầu HTTPS để dùng getUserMedia

\*\*Giải pháp:\*\* Đã giải quyết bằng cách dùng HTTPS



---



\## TÓM TẮT NHANH



```powershell

\# 1. Cấu hình DNS tại tenten.vn

A Record: @ → 130.94.7.8

A Record: www → 130.94.7.8



\# 2. Cài Caddy

cd C:\\caddy

\# Tạo Caddyfile (nội dung ở trên)



\# 3. Mở firewall

New-NetFirewallRule -DisplayName "HTTP" -LocalPort 80 -Protocol TCP -Action Allow

New-NetFirewallRule -DisplayName "HTTPS" -LocalPort 443 -Protocol TCP -Action Allow



\# 4. Chạy Caddy

.\\caddy.exe run



\# 5. Chạy Go server (terminal khác)

cd C:\\webrtc-stream

go run main.go



\# 6. Truy cập

https://traffic058.io.vn

```



---



\## LƯU Ý QUAN TRỌNG



1\. \*\*Port 80 PHẢI mở\*\* để Let's Encrypt xác thực domain

2\. \*\*DNS phải trỏ đúng\*\* trước khi chạy Caddy

3\. \*\*Caddy tự động gia hạn SSL\*\* mỗi 60 ngày

4\. \*\*Camera chỉ hoạt động trên HTTPS\*\*, không hoạt động trên HTTP (Chrome/Safari yêu cầu)

5\. \*\*WebSocket tự động nâng cấp\*\* lên WSS khi dùng HTTPS

