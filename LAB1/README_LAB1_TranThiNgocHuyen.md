# Lab 1: Bắt gói tin Telnet - SSH

**Sinh viên tham khảo / thực hành:** Trần Thị Ngọc Huyền |
**Mã số sinh viên** : 1150080138 | 
**Lớp** : 11CNPM2 |
**Môn học** :  An toàn Bảo mật Hệ thống Thông tin |

> Tài liệu hướng dẫn được điều chỉnh từ README của Vũ Bá Lực (1150080104). Các lệnh dưới đây dùng để tự thực hành; không xác nhận kết quả bắt gói tin của Trần Thị Ngọc Huyền.

## Tên bài Lab

**Lab 1: Examining SSH & Telnet in Wireshark**  
(Bắt gói tin Telnet - SSH)

## Mục tiêu

- Giả lập mạng Telnet – SSH Client/Server.
- Tìm hiểu cơ chế bắt gói tin bằng Wireshark.
- So sánh sự khác biệt về bảo mật giữa Telnet và SSH.

## Hướng dẫn thực hành

### Phần 1: Cài đặt môi trường

#### Trên Kali Linux

```bash
# Cài Telnet Server + Client + SSH Client
sudo apt update
sudo apt install -y xinetd telnetd inetutils-telnet openssh-client

# Tạo file cấu hình xinetd cho Telnet
sudo tee /etc/xinetd.d/telnet > /dev/null <<'EOF'
service telnet
{
    flags           = REUSE
    socket_type     = stream
    wait            = no
    user            = root
    server          = /usr/sbin/telnetd
    log_on_failure  += USERID
    disable         = no
}
EOF

# Khởi động xinetd
sudo systemctl restart xinetd

# Kiểm tra port 23
ss -ltn | grep ':23'

# Tạo tài khoản 
sudo adduser ngochuyen-lab1
# Password: đặt mật khẩu thử nghiệm riêng
```

#### Trên Window 11
```bash
# Cài OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Khởi động
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

# Mở firewall
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22

# Tạo tài khoản 
net user uitlab * /add
```
### Phần 2: Bắt gói tin
#### 2.1 Telnet 
```
Mở Wireshark trên Kali và chọn interface Loopback: lo
Display Filter: tcp.port == 23

Mở Terminal khác, chạy:
telnet 127.0.0.1
Đăng nhập: ngochuyen-lab1 / mật khẩu thử nghiệm đã đặt

Dừng Wireshark, tìm gói TELNET → Follow → TCP Stream
Lưu file: telnet_capture.pcapng
```

#### 2.2 SSH
```
Mở Wireshark trên Kali chọn interface eth0
Display Filter: tcp.port == 22

Mở Terminal khác, chạy:
ssh uitlab@<IP-may-chu-Windows>
Gõ yes khi yêu cầu để chấp nhận host key

Nhập mật khẩu của tài khoản SSH đã tạo

Gõ vài lệnh:

Dừng Wireshark → chuột phải gói SSH → Follow → TCP Stream
Lưu file: ssh_capture.pcapng
```

## Kết quả thực hiện

Chưa xác minh kết quả thực hành cá nhân. Cần bổ sung tệp bắt gói tin Telnet và SSH do sinh viên tự thực hiện.

## Lưu ý

Kiểm tra IP thực tế, cài đặt công cụ và đối chiếu cú pháp theo hệ điều hành. Hai tệp capture được cung cấp cùng tài liệu nguồn chỉ dùng làm tài liệu tham khảo; không sửa dữ liệu gốc.
