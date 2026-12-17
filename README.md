# Dự án 2: Triển khai hạ tầng mạng doanh nghiệp tích hợp VoIP & Camera giám sát từ xa

## 1. Mục tiêu dự án
Mô phỏng quá trình triển khai dịch vụ mạng doanh nghiệp (tương tự quy trình triển khai thực tế cho khách hàng SME tại các nhà mạng như FPT Telecom):
- Phân tách mạng nội bộ thành **Data/Camera VLAN (VLAN 10)** và **Voice VLAN (VLAN 20)** nhằm tối ưu chất lượng thoại và tăng tính bảo mật.
- Cấu hình **Router-on-a-Stick** định tuyến liên VLAN và cấp IP tự động bằng **DHCP** (tích hợp `Option 150` cho điện thoại IP).
- Triển khai tổng đài điện thoại nội bộ **VoIP (Cisco Call Manager Express)** cho phép các máy nhánh gọi nội bộ cho nhau (`1001` ↔ `1002`).
- Cấu hình **Port Forwarding (Static NAT)** cho đầu ghi `Camera-NVR` để khách hàng có thể giám sát từ ngoài Internet, đồng thời cấu hình **PAT (NAT Overload)** cho máy tính nội bộ truy cập Internet.

---

## 2. Sơ đồ kiến trúc mạng (Topology)

```mermaid
flowchart TB
    ISP["Router ISP (1941)<br/>G0/0: 203.162.10.2/30<br/>G0/1: 100.100.100.1/24"]
    OUT["PC-Outside (Internet)<br/>100.100.100.10/24"]
    R["R-OFFICE (2811)<br/>Fa0/1 (WAN): 203.162.10.1/30<br/>Fa0/0.10: 192.168.10.1/24<br/>Fa0/0.20: 192.168.20.1/24"]
    SW["SW-OFFICE (2960-24TT)<br/>Fa0/1: Trunk"]
    CAM["Camera-NVR (Server)<br/>VLAN 10 - Static<br/>192.168.10.10/24"]
    PC["PC-Admin<br/>VLAN 10 - DHCP<br/>192.168.10.x/24"]
    P1["Phone-1 (7960)<br/>VLAN 20 - DHCP<br/>Ext: 1001"]
    P2["Phone-2 (7960)<br/>VLAN 20 - DHCP<br/>Ext: 1002"]

    R <-->|"WAN /30"| ISP
    ISP <-->|"Internet"| OUT
    R <-->|"Trunk (802.1Q)"| SW
    SW ---|"Fa0/4 (VLAN 10)"| CAM
    SW ---|"Fa0/5 (VLAN 10)"| PC
    SW ---|"Fa0/2 (Voice VLAN 20)"| P1
    SW ---|"Fa0/3 (Voice VLAN 20)"| P2
```

---

## 3. Quy hoạch địa chỉ IP & VLAN

| Khu vực / VLAN | Thiết bị | Cổng kết nối | Địa chỉ IP / Subnet | Default Gateway | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10 (DATA_CAMERA)** | `Camera-NVR` | `SW Fa0/4` | `192.168.10.10/24` | `192.168.10.1` | IP tĩnh, mở port 8080 -> 80 |
| **VLAN 10 (DATA_CAMERA)** | `PC-Admin` | `SW Fa0/5` | DHCP (`192.168.10.21+`) | `192.168.10.1` | Ra Internet qua PAT |
| **VLAN 20 (VOICE)** | `Phone-1` | `SW Fa0/2` | DHCP (`192.168.20.11+`) | `192.168.20.1` | Số nội bộ `1001` |
| **VLAN 20 (VOICE)** | `Phone-2` | `SW Fa0/3` | DHCP (`192.168.20.11+`) | `192.168.20.1` | Số nội bộ `1002` |
| **WAN (ISP Link)** | `R-OFFICE` ↔ `ISP` | `Fa0/1` ↔ `G0/0` | `203.162.10.1/30` ↔ `.2/30` | `203.162.10.2` | IP Public giả lập |
| **Internet (Outside)** | `PC-Outside` | `ISP G0/1` | `100.100.100.10/24` | `100.100.100.1` | Truy cập `http://203.162.10.1:8080` |

---

## 4. Kết quả kiểm thử thực tế (Screenshots)

### 4.1. Sơ đồ mạng hoàn chỉnh (Toàn bộ liên kết hoạt động)
![Sơ đồ mạng hoàn chỉnh](screenshots/01_topology.png)

### 4.2. Kiểm thử gọi điện thoại nội bộ VoIP (`1002` ↔ `1001` – Connected)
![Kiểm thử gọi điện thoại nội bộ VoIP](screenshots/02_voip_connected.png)

### 4.3. Kiểm thử truy cập Camera giám sát từ ngoài Internet (Port Forwarding `203.162.10.1:8080`)
![Kiểm thử truy cập Camera qua Port Forwarding](screenshots/03_camera_port_forwarding.png)

### 4.4. Kiểm thử cấp IP động DHCP (`192.168.10.21`) & kết nối Internet (NAT/PAT – `0% loss`)
![Kiểm thử DHCP và Ping ra Internet](screenshots/04_pc_admin_dhcp_ping.png)

---

## 5. Cấu trúc thư mục dự án
- `configs/` — File cấu hình CLI đầy đủ cho `SW-OFFICE`, `R-OFFICE`, và `ISP`.
- `docs/HUONG_DAN_TRIEN_KHAI.md` — Checklist từng bước triển khai và kiểm thử trên Cisco Packet Tracer.
- `screenshots/` — Ảnh chụp màn hình kết quả kiểm thử (Topology, cuộc gọi VoIP, truy cập Camera từ xa, kết quả Ping).

---

## 6. Mô tả ngắn để đưa vào CV
> **Mô phỏng triển khai hạ tầng mạng doanh nghiệp tích hợp VoIP & Camera IP (Cisco Packet Tracer)**
> - Thiết kế và cấu hình phân tách **Data VLAN** và **Voice VLAN** trên Switch Layer 2 (`2960`), định tuyến liên VLAN (**Router-on-a-Stick**) trên Router Cisco (`2811`).
> - Triển khai dịch vụ **DHCP** (kèm `Option 150`) và tổng đài nội bộ **VoIP (Call Manager Express)** cho phép các điện thoại IP gọi nội bộ ổn định.
> - Gán IP tĩnh và cấu hình **Port Forwarding (Static NAT)** cho đầu ghi Camera giám sát, kết hợp **PAT (NAT Overload)** cho mạng văn phòng truy cập Internet.
