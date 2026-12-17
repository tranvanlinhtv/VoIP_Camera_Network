# Checklist Triển khai & Kiểm thử Dự án 2 (Cisco Packet Tracer)

## Giai đoạn 1: Dựng sơ đồ & Đấu dây
- [x] Kéo đủ 7 thiết bị (`R-OFFICE 2811`, `SW-OFFICE 2960`, `Phone-1`, `Phone-2`, `Camera-NVR`, `PC-Admin`, `ISP 1941`, `PC-Outside`).
- [x] Cắm nguồn Power Adapter cho `Phone-1` và `Phone-2`.
- [x] Đấu nối đúng 7 sợi cáp (Straight-Through và Cross-Over).

## Giai đoạn 2: Cấu hình IP trên thiết bị đầu cuối
- [x] `Camera-NVR` (Static): IP `192.168.10.10`, Subnet `255.255.255.0`, Gateway `192.168.10.1`.
- [x] `PC-Outside` (Static): IP `100.100.100.10`, Subnet `255.255.255.0`, Gateway `100.100.100.1`.
- [x] `PC-Admin`: Chuyển sang chế độ `DHCP`.

## Giai đoạn 3: Nạp cấu hình CLI
- [x] Mở file `configs/SW-OFFICE.txt` → Copy toàn bộ → Paste vào tab **CLI** của `SW-OFFICE` → bấm **Enter**.
- [x] Mở file `configs/R-OFFICE.txt` → Copy toàn bộ → Paste vào tab **CLI** của `R-OFFICE` (nếu hỏi `[yes/no]` thì gõ `no` trước) → bấm **Enter**.
- [x] Mở file `configs/ISP.txt` → Copy toàn bộ → Paste vào tab **CLI** của `ISP` (gõ `no` nếu hỏi `[yes/no]`) → bấm **Enter**.
- [x] Bấm nút **Fast Forward Time (`>>`)** 3–4 lần để toàn bộ đèn chuyển xanh.

## Giai đoạn 4: Kiểm thử (Verify) & Lưu minh chứng
- [x] **Test 1 (VoIP):** `Phone-1` và `Phone-2` gọi nội bộ (`1002` ↔ `1001`), nhấc máy hiện **`Connected`**.
- [x] **Test 2 (Camera từ xa):** Trên `PC-Outside` → mở Web Browser → truy cập `http://203.162.10.1:8080` → hiện giao diện web **`HE THONG CAMERA GIAM SAT - OFFICE`**.
- [x] **Test 3 (DHCP & Internet):** `PC-Admin` nhận IP `192.168.10.21` và `ping 100.100.100.10` thành công (`0% loss`).
- [ ] **Lưu file Packet Tracer:** Lưu file `.pkt` vào thư mục `Project2_VoIP_Camera_Network/` (ví dụ `Project2_VoIP_Camera.pkt`).
- [x] **Chụp ảnh màn hình kết quả:** Đã lưu đủ 4 ảnh minh chứng vào thư mục `screenshots/` và nhúng vào `README.md`.
