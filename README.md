
## Giới thiệu
Dự án xây dựng và triển khai hệ thống mạng nội bộ cho doanh nghiệp với:
- 3 mạng con chính
- Kết nối nhiều router
- Áp dụng kỹ thuật VLSM (Variable Length Subnet Masking)
- Triển khai trên Cisco Packet Tracer
- Sử dụng định tuyến (OSPF)

---

## Yêu cầu hệ thống

| Subnet | Số thiết bị |
|--------|------------|
| Subnet 1 | 100 |
| Subnet 2 | 50 |
| Subnet 3 | 30 |

Địa chỉ mạng cấp phát:
192.168.21.0/24

---

## Phân chia VLSM

| Subnet | Network | Mask | IP usable | Broadcast |
|--------|--------|------|-----------|-----------|
| Subnet 1 | 192.168.21.0/25 | 255.255.255.128 | 192.168.21.1 - 126 | 192.168.21.127 |
| Subnet 2 | 192.168.21.128/26 | 255.255.255.192 | 192.168.21.129 - 190 | 192.168.21.191 |
| Subnet 3 | 192.168.21.192/27 | 255.255.255.224 | 192.168.21.193 - 222 | 192.168.21.223 |

### Các subnet kết nối router

| Subnet | Network | Mục đích |
|--------|--------|---------|
| Subnet 4 | 192.168.21.224/30 | Router 1 ↔ Router 2 |
| Subnet 5 | 192.168.21.228/30 | Router 1 ↔ Router 3 |
| Subnet 6 | 192.168.21.232/30 | Router 2 ↔ Router 3 |

---

## Mô hình hệ thống

### Thành phần:
- 3 Router (R1, R2, R3)
- 3 Switch
- Các PC trong từng subnet

### Kết nối:
- Router ↔ Router: Serial (/30)
- Router ↔ Switch: FastEthernet
- Switch ↔ PC: LAN

---

## Cấu hình IP

### PC (ví dụ)

| PC | IP | Subnet Mask | Gateway |
|----|----|------------|--------|
| PC0 | 192.168.21.2 | /25 | 192.168.21.1 |
| PC1 | 192.168.21.126 | /25 | 192.168.21.1 |
| PC2 | 192.168.21.130 | /26 | 192.168.21.129 |
| PC3 | 192.168.21.190 | /26 | 192.168.21.129 |
| PC4 | 192.168.21.194 | /27 | 192.168.21.193 |
| PC5 | 192.168.21.222 | /27 | 192.168.21.193 |

---

## Định tuyến

### Phương pháp sử dụng
- Static Routing (thủ công)
- OSPF (động)

### So sánh

| Tiêu chí | OSPF | RIP | Static |
|----------|------|-----|--------|
| Hội tụ | Nhanh | Chậm | Không có |
| Quy mô | Lớn | Nhỏ | Nhỏ |
| Tự động | Có | Có | Không |
| Độ phức tạp | Cao | Thấp | Thấp |

---

## Kiểm tra

- Ping giữa các PC khác subnet
- Kiểm tra bảng định tuyến:
show ip route

---

## Công cụ sử dụng

- Cisco Packet Tracer
- Kiến thức:
  - Subnetting
  - VLSM
  - Routing (OSPF, Static)

---

## 

Dự án giúp:
- Hiểu rõ cách chia subnet bằng VLSM
- Thiết kế mạng doanh nghiệp nhiều chi nhánh
- Cấu hình router và định tuyến thực tế
- Mô phỏng hệ thống mạng hoàn chỉnh

---


