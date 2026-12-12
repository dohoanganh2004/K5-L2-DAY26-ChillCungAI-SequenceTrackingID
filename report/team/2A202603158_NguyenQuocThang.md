# Báo cáo cá nhân — NguyenQuocThang-2A202603158

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quốc Thắng
- MSSV: 2A202603158
- Email: quocthang9112@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3 (`3.json`)
- Khúc phụ trách (frame): 9–15 (gối frame 9 với TV2, gối frame 15 với TV4)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`), gán cuboid/track khúc 9–15, kiểm chéo khúc TV4 (15–24)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh đồng thuận trên frame 0 và frame 12 theo `GUIDELINE.md` để chốt `QUYET_DINH.md`.
- **Phase 1 (cuboid 3D):** gán nhãn cuboid chế độ `Shape` cho toàn bộ vật hợp lệ (thấy trong ảnh camera, ≤ 40 m từ tâm khối đến xe ghi hình, ≥ 10 điểm LiDAR) trên khúc frame `9–15`, nộp bản gốc `nop_bai/p1/goc/3.json` và bản hoàn thiện `nop_bai/p1/3.json`.
- **Kiểm chéo Phase 1:** đối chiếu frame gối 9 với TV2, frame gối 15 với TV4 và kiểm chéo toàn bộ khúc `15–24` của TV4 (`nop_bai/p1/4.json`); tiếp nhận biên bản kiểm chéo từ TV2 để hoàn thiện `nop_bai/p1/3.json`.
- **Phase 2 (tracking & `SO_ID.csv`):** gộp cuboid thành Track và gán `gid` thống nhất cho khúc `9–15` (`nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`), quản lý sổ `SO_ID.csv` cho cả nhóm và đối chiếu khớp với `nop_bai/p2/nhom.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đóng góp bộ đo kích thước chuẩn 3D và quy tắc lọc trên frame 0 & 12 được nhóm chốt trong `QUYET_DINH.md`: xe buýt (`Truck` `10.50×2.46×2.98`, `uncertain=có`), xe đen đỗ `C2` (`3.84×1.78×1.60`), xe bị che `C3` (`4.05×1.78×1.34`), xe đỗ xa `C4` (`3.80×1.72×1.42`), van xanh (`4.68×1.92×1.95`), quy tắc bỏ vật ngoài ảnh camera, bỏ frame dưới 10 điểm LiDAR (như `Ped_R6` ở frame 4 & 9), và bổ sung 2 người đi bộ xa bên trái khi vào ≤ 40 m từ frame 9–13.
- **Phase 1 (cuboid):** Hoàn thành 96 khối cuboid trên 7 frame `9–15` (21 `Car`, 7 `Van`, 7 `Truck`, 5 `Cyclist`, 56 `Pedestrian`), lưu đầu ra AI thô đối chiếu tại `nop_bai/ai_raw/p1_tv3_raw.json` (111 khối thô từ YOLO11m + DBSCAN 3D) trước khi tinh chỉnh loại bỏ khối nhiễu, chuẩn hóa kích thước thật cho vật bị khuất, chỉnh hướng `yaw` và bám đúng cao độ mặt đường/vỉa hè (đặc biệt xử lý bước nhảy cao độ `z` từ `-1.85 m` ở F13 lên `-1.04 m` ở F15).
- **Kiểm chéo & sửa lỗi:**
  - Tiếp nhận 4 góp ý từ TV2 trong `KIEM_CHEO.md` và sửa dứt điểm trong `nop_bai/p1/3.json` (giữ nguyên `goc/3.json`): dời tâm xe đỗ xa `C4` ở F09–F10 từ `x=39.1` về `x=40.0` cho ôm khít đuôi xe ở `x=38.13`; cập nhật `occlusion` cho người áo kẻ ca-rô `Ped_RI3` ở F09 (`2`) và F10 (`1`), người áo đen `Ped_L1` ở F10–F11 (`1`); đặt `uncertain=có` cho xe buýt ở F09–F15. Biên TV2–TV3 tại frame 9 đạt **0 lỗi**.
  - Kiểm chéo chi tiết khúc `15–24` của TV4 (`nop_bai/p1/4.json`) và lập báo cáo lỗi gửi TV4 & nhóm (phát hiện đổi nhầm lớp/kích thước giữa `Van` xanh và xe buýt `Truck`, mất xe buýt ở F16–F24, gán thừa 7–12 vật ngoài ảnh/frame, ngược hướng `yaw=0°`, bỏ sót `C4` và người đi bộ xa, kích thước người đi bộ quá lớn `0.97 m`).
- **Phase 2 (tracking & `gid`):**
  - Hoàn thiện gộp Track và gán `gid` trên khúc `9–15` tại `nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`: **16 `CUBOID TRACK`** (đặt keyframe `outside=true` ở frame kế tiếp sau frame xuất hiện cuối để không tràn ra ngoài khúc) và **3 `CUBOID SHAPE` 1-frame** (`gid=8` tại F09; `gid=21`, `gid=22` tại F15), tổng cộng **19 thực thể / 96 khối** (0 lỗi `thiếu gid`, `trùng gid`, `nhiều lớp` khi chạy `tools/ghep.py --track`).
  - Lập sổ định danh `SO_ID.csv` chuẩn gồm **22 `gid` liên tiếp (`1–22`)** phủ toàn bộ chuỗi 25 frame (TV1 cấp `1–18`, TV2 cấp `19`, TV3 cấp `20–22`) để cả nhóm dùng thống nhất tại các frame nối `4`, `9`, `15` (cụ thể frame 9 mang `gid`: `1, 2, 3, 4, 5, 6, 7, 8, 13, 14, 15, 16, 17, 18, 19`; frame 15 bàn giao TV4 mang `gid`: `2, 3, 5, 12, 13, 14, 15, 16, 17, 18, 21, 22`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Đầu ra AI thô đối chiếu: `nop_bai/ai_raw/p1_tv3_raw.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`, `PHAN_CONG.md`

## 5. Tự đánh giá và bài học rút ra

- **Ứng dụng AI & điểm mạnh:** Dùng YOLO11m kết hợp chiếu 3D-2D và gom cụm DBSCAN giúp phát hiện nhanh toàn bộ vật thể trong ảnh camera, không bỏ sót người đi bộ ở vùng rìa 35–40 m và tự động kiểm tra ngưỡng 10 điểm LiDAR / khoảng cách 40 m.
- **Những chỗ bắt buộc con người kiểm tra và sửa tay:** Đầu ra AI thô thường gán nhầm xe đạp dựng không người, cột đèn, không xác định được hướng `yaw` của xe đang đỗ hoặc bị che, và dễ co ngắn kích thước với vật chỉ thấy một mặt (như xe buýt, `C3`, `C4`). Việc kiểm tra bằng 3 hình chiếu Top/Side/Front và kiểm chéo giữa các thành viên (như TV2 phát hiện độ trôi tọa độ `x` của xe `C4` và `occlusion` bị thân cây che) giúp chất lượng nhãn đạt độ chính xác cao và đồng nhất toàn chuỗi.
