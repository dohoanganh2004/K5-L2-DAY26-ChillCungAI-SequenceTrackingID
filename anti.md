# Nhật ký dự án (`anti.md`) — K5 · L2 · Day 26 (Nhóm ChillCungAI)

Tài liệu này ghi lại toàn bộ quá trình phát triển, các thay đổi quan trọng, quyết định kỹ thuật và trạng thái hiện tại của repo **`K5-L2-DAY26-ChillCungAI-SequenceTrackingID`** để bất kỳ thành viên hoặc người đọc nào mới vào đều nắm bắt ngay bối cảnh.

---

## 1. Tổng quan bài lab & phân công nhóm

- **Bài toán:** Gán nhãn **cuboid 3D** (Phase 1) và **tracking gắn `gid` thống nhất** (Phase 2) cho chuỗi **25 frame (`0–24`)** point cloud LiDAR + ảnh camera (`1224×370`, trích từ KITTI Tracking, đã chuyển sang hệ tọa độ cố định) trên **CVAT 2.81.0**.
- **5 lớp nhãn:** `Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist` (vật thấy trong ảnh camera, khoảng cách tâm đến xe ghi hình ≤ 40 m, có ≥ 10 điểm LiDAR).
- **Thành viên & khúc frame (gối 1 frame ở biên `4`, `9`, `15`):**

| STT | Họ tên | MSSV | Khúc frame | Vai trò |
|---:|---|---|---:|---|
| 1 | Nguyễn Hoài Nam | `2A202603186` | `0–4` | Trưởng nhóm (`TEAM.md`, ghép `ghep.py`, nộp mốc) |
| 2 | Đỗ Hoàng Anh | `2A202603187` | `4–9` | Giữ guideline (`QUYET_DINH.md`), kiểm chéo TV3 |
| 3 | Nguyễn Quốc Thắng | `2A202603158` | `9–15` | Giữ sổ ID (`SO_ID.csv`), kiểm chéo TV4 |
| 4 | Nguyễn Quang Thức | `2A202603116` | `15–24` | QC (`KIEM_CHEO.md`), báo cáo nhóm (`group_report.md`), kiểm chéo TV1 |

---

## 2. Dòng thời gian phát triển dự án

### Giai đoạn 0 — Khung đề gốc & chuẩn hóa (2026-12-10 → 2026-12-11)
- **`8b39f18` → `3a106cd`:** Khởi tạo bài lab Day 26, chuẩn hóa thành bài nhóm 2 phase trên dữ liệu `cvat/d26_nhom_backup.zip`, bổ sung công cụ ghép `tools/ghep.py` và công cụ tự kiểm `tools/kiem_tra.py`.

### Giai đoạn 1 — Dựng khung nhóm & gán nhãn Phase 1 (2026-12-12 · 09:37–12:13)
- **`45b5711`, `265b031` (TV2):** Tạo bảng phân công chi tiết cho nhóm 4 người trong `PHAN_CONG.md`.
- **`441322f` (TV1):** Điền thông tin thành viên vào `TEAM.md`, chép 3 bộ sổ (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`) từ `mau/` ra thư mục gốc.
- **`9838906` (TV4):** Nộp bản đầu tiên khúc `15–24` (`nop_bai/p1/4.json`, `goc/4.json`).
- **`3d66deb` (TV3 — commit `TV3`):** Hoàn thành gán cuboid 3D bằng quy trình AI hỗ trợ cho **TV1** (`0–4`, 88 khối) và **TV3** (`9–15`, 96 khối), xuất `nop_bai/p1/1.json`, `3.json`, bản gốc `goc/1.json`, `goc/3.json`, và lưu đầu ra AI thô đối chiếu tại `nop_bai/ai_raw/p1_tv1_raw.json` (92 khối) và `p1_tv3_raw.json` (111 khối).
- **`7877950` (TV2):** Lập bản nháp `QUYET_DINH.md` gồm **14 mục** chuẩn hóa từ kết quả hiệu chỉnh frame 0 và frame 12.
- **`7131f31` (TV4):** Cập nhật lại `nop_bai/p1/4.json` và `goc/4.json` lần 1 theo `QUYET_DINH.md`.
- **`f2009e6` (TV2):** Nộp khúc `4–9` (`nop_bai/p1/2.json`, `goc/2.json`).
- **`da408c4` (TV1):** Cập nhật `nop_bai/p1/1.json` theo `QUYET_DINH.md` (bỏ Van xanh ở F00 > 40 m, bổ sung `uncertain=có` cho xe buýt) và bổ sung email TV4 trong `TEAM.md`.

### Giai đoạn 2 — Kiểm chéo & đồng thuận Phase 1 (2026-12-12 · 12:33–13:27)
- **Lần ghép thử đầu tiên (`tools/ghep.py`):** phát hiện **43 dòng bất đồng** trong `khac_biet_p1.csv` (biên F04: 10 dòng, biên F09: 8 dòng, biên F15: 25 dòng).
- **`63ef7a5` (TV2):** Sửa `nop_bai/p1/2.json` theo góp ý kiểm chéo của TV1 → **biên TV1–TV2 (F04) về 0 lỗi**.
- **`4106a24` (TV4):** Tổng hợp biên bản kiểm chéo cả 4 người vào `KIEM_CHEO.md`.
- **`23b7d8e` (TV4):** Sửa `nop_bai/p1/4.json` đợt 1 theo biên bản kiểm chéo của TV3 (từ 25 dòng ở F15 giảm xuống còn 15 dòng).
- **`646e6e7` (TV3):** Sửa dứt điểm 4 góp ý kiểm chéo của TV2 trong `nop_bai/p1/3.json` (dời tâm xe đỗ xa `C4` ở F09–F10 từ `x=39.1` → `40.0` cho khớp đuôi xe tại `x=38.13`; cập nhật `occlusion` của `Ped_RI3` F09=`2`/F10=`1`, `Ped_L1` F10–F11=`1`; đặt `uncertain=có` cho xe buýt F09–F15; giữ nguyên `goc/3.json`) và cập nhật checklist TV3 trong `PHAN_CONG.md` → **biên TV2–TV3 (F09) về 0 lỗi**.
- **`4abcb6b` (TV1):** Chốt chính thức `QUYET_DINH.md` (gỡ dòng ghi chú *BẢN NHÁP*).

### Giai đoạn 3 — Hoàn thiện Phase 2, Sổ ID & Báo cáo cá nhân TV3 (2026-12-12 · 13:50–14:50)
- **Lập sổ định danh cả nhóm (`SO_ID.csv`):** TV3 tổng hợp toàn bộ chuỗi 25 frame thành **22 `gid` chuẩn liên tiếp (`1–22`)**, không trùng số, phân rõ người cấp (TV1: `1–18`, TV2: `19`, TV3: `20–22`).
- **Hoàn thành Phase 2 cho TV3 (`nop_bai/p2/3.json` & `nop_bai/p2/goc/3.json`):** Gộp 96 cuboid của khúc `9–15` thành **16 `CUBOID TRACK`** (có keyframe đóng `outside=true` ở frame kế tiếp để không tràn ngoài khúc) + **3 `CUBOID SHAPE` 1-frame** (`gid=8` tại F09; `gid=21, 22` tại F15). Đã kiểm thử bằng `tools/ghep.py --track`: **0 lỗi `gid`**, khôi phục đúng 96/96 khối trong F09–F15 và 0 khối tràn biên.
- **Hoàn thành báo cáo cá nhân TV3:** Tạo `report/team/2A202603158_NguyenQuocThang.md` đúng chuẩn `<MSSV>_<HoTen>.md`, không còn placeholder `...`, đầy đủ số liệu Phase 1, Phase 2, kiểm chéo và bài học AI.
- **Cập nhật `PHAN_CONG.md`:** Đánh dấu hoàn thành các đầu mục Phase 2 và báo cáo cá nhân của TV3.

---

## 3. Điểm kỹ thuật quan trọng đã phát hiện trong dữ liệu

1. **Hệ tọa độ cố định nhưng có dịch cao độ `z` và trôi nhẹ `x`:**
   - Mặt đường gần như phẳng ngang trong từng frame, nhưng cao độ tổng thể nhảy mạnh ở nửa sau chuỗi: `F00–F13` quanh `z ≈ -1.74..-1.85 m`, `F14` lên `-1.72 m`, **`F15` nhảy lên `-1.04 m`**, và tiếp tục tăng đến `+0.52 m` ở `F24`. Mọi cuboid bắt buộc đo cao độ đáy theo từng frame để không bị lơ lửng hoặc chìm xuống đất.
   - Hệ tọa độ có độ trôi nhẹ theo trục `X` (~`-0.85 m` từ F09 đến F24), do đó các xe đỗ tĩnh như `C4` phải căn trực tiếp theo đám điểm của chính frame đó (vd. đuôi `C4` ở F09–F10 nằm tại `x ≈ 38.13` → tâm `x = 40.0`).
2. **Quy trình AI-assisted labeling (đã áp dụng cho TV1 & TV3):**
   - Dùng **YOLO11m** phát hiện 2D trên ảnh `rgb.jpg`, chiếu điểm LiDAR 3D lên ảnh camera để lọc đối tượng trong tầm nhìn, gom cụm **DBSCAN 3D** tạo đầu ra thô (`nop_bai/ai_raw/`).
   - Tinh chỉnh bán tự động + kiểm chứng bằng **3 hình chiếu Top/Side/Front** và chiếu khung dây 3D lên ảnh camera để loại vật nhiễu (xe đạp dựng, cột đèn), giữ kích thước thật cho vật bị khuất (xe buýt, `C3`, `C4`, `Van`), chuẩn hóa hướng `yaw` (`0°` cho chiều `+X`, `180°` cho chiều `-X`) và gán thuộc tính `occlusion`/`truncated`/`uncertain`.

---

## 4. Tóm tắt chuẩn chung & sổ ID hiện hành

### Kích thước chuẩn đã chốt (`QUYET_DINH.md`)
- Xe buýt (`Truck`): `10.50 × 2.46 × 2.98 m`, `uncertain = có`, neo cố định đuôi xe.
- Xe van xanh (`Van`): `4.68 × 1.92 × 1.95 m`, `yaw = 180°`.
- Xe đen đỗ `C2` (`Car`): `3.84 × 1.78 × 1.60 m`, `yaw = 180°`.
- Xe đen bị che `C3` (`Car`): `4.05 × 1.78 × 1.34 m`, `yaw = 180°`.
- Xe đỗ xa `C4` (`Car`): `3.80 × 1.72 × 1.42 m`, `uncertain = có`.
- Người đi bộ (`Pedestrian`): bám sát thân quanh mốc `0.6 × 0.6 × 1.75 m` (không dùng khối dài gần `1 m`).
- Giới hạn 40 m đo từ **xe ghi hình ở chính frame đó đến tâm khối**; dưới 10 điểm LiDAR (như `Ped_R6` ở F04 & F09) hoặc đã ra khỏi ảnh camera thì **không gán**.

### Bàn giao `gid` tại 2 biên của TV3 (`SO_ID.csv`)
- **Biên frame 9 (TV2 ↔ TV3):** `1, 2, 3, 4, 5, 6, 7, 8, 13, 14, 15, 16, 17, 18, 19` (15 vật).
- **Biên frame 15 (TV3 ↔ TV4):** `2, 3, 5, 12, 13, 14, 15, 16, 17, 18, 21, 22` (12 vật).

---

## 5. Trạng thái hiện tại & các việc còn lại của cả nhóm

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| `TEAM.md`, `QUYET_DINH.md` | **Hoàn tất** | Đã điền đủ 4 người và gỡ dòng bản nháp |
| Phase 1 — TV1 (`1.json`), TV2 (`2.json`), TV3 (`3.json`) | **Hoàn tất (0 lỗi biên F04 & F09)** | Đã sửa theo kiểm chéo, giữ nguyên `goc/` |
| Phase 1 — TV4 (`4.json`) & `KIEM_CHEO.md` | **Đang hoàn thiện** | Còn 15 dòng lệch ở biên F15 (4 người ngoài ảnh, thiếu 4 người, 6 hướng `yaw`, 1 kích thước `Ped_R6`) |
| Phase 1 — Ghép `nop_bai/p1/nhom.json` & push mốc `Phase 1` | **Chờ TV4 & TV1** | TV1 ghép sau khi TV4 sửa xong F15 |
| Phase 2 — TV3 (`p2/3.json`, `goc/3.json`), `SO_ID.csv` | **Hoàn tất** | Đạt 0 lỗi `gid` trên `tools/ghep.py --track` |
| Phase 2 — TV1, TV2, TV4 (`p2/1,2,4.json`) & `p2/nhom.json` | **Chưa nộp** | Dùng chung bảng `SO_ID.csv` (`1–22`) để ghép khớp ngay lần đầu |
| Báo cáo cá nhân TV3 (`2A202603158_NguyenQuocThang.md`) | **Hoàn tất** | Đạt chuẩn `tools/kiem_tra.py` |
| Báo cáo cá nhân TV1, TV2, TV4 & `group_report.md` | **Chưa nộp** | Chờ hoàn thiện trước khi chạy `kiem_tra.py --phase 2 --so-nguoi 4` |
| Nộp link repo public lên LMS | **Chưa nộp** | Mỗi thành viên tự nộp bằng tài khoản cá nhân trước deadline |

---

## 6. Lưu ý hygiene Git (các tệp chỉ để local, không commit)
- Không commit thư mục `exports/` (chứa file `.zip` backup xem trước CVAT và file COCO 1.0 xuất phục vụ kiểm tra cục bộ).
- Không commit các tệp ghi chú nháp cục bộ (`KiemCheo-TV3.md`, `Review-TV4.md`) và không tự ý ghi đè `RUBRIC.md`, `RULES.md` khi chưa có thống nhất của nhóm.
- Tuyệt đối không chỉnh sửa các tệp đã lưu trong `nop_bai/p1/goc/` và `nop_bai/p2/goc/`.
