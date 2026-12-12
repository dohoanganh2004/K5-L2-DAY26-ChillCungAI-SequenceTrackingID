# Báo cáo cá nhân — NguyenHoaiNam-2A202603186

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hoài Nam
- MSSV: 2A202603186
- Email: hoainguyennam10@gmail.com
- STT trong nhóm (khớp `1.json`): 1 (`1.json`)
- Khúc phụ trách (frame): 0–4 (gối frame 4 với TV2)
- Vai trò trong nhóm: Trưởng nhóm — thiết lập repo & quy trình, gán cuboid/track khúc 0–4, kiểm chéo khúc TV2 (4–9), ghép bài nhóm Phase 1 & Phase 2, kiểm tra và chốt nộp bài.

## 2. Phần việc phụ trách

- **Chuẩn bị (phút 0–40):** thiết lập repo nhóm `K5-L2-DAY26-ChillCungAI-SequenceTrackingID`, mời collaborator, điền bảng thông tin 4 thành viên trong `TEAM.md` và `PHAN_CONG.md`, chép 3 sổ mẫu (`QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`) từ `mau/` ra thư mục gốc và push khung làm việc chung; tham gia hiệu chỉnh độc lập frame 0 và frame 12 theo `GUIDELINE.md`.
- **Phase 1 (cuboid 3D):** gán nhãn cuboid chế độ `Shape` cho toàn bộ vật hợp lệ trên khúc frame `0–4`, nộp bản gốc `nop_bai/p1/goc/1.json` và bản sau sửa `nop_bai/p1/1.json`; điều phối ghép bài nhóm bằng `tools/ghep.py`, tạo `nop_bai/p1/nhom.json`, tự kiểm bằng `tools/kiem_tra.py --phase 1 --so-nguoi 4` và push commit `Phase 1`.
- **Kiểm chéo Phase 1:** so biên frame 4 với TV2 và kiểm chéo toàn bộ khúc `4–9` của TV2 (`nop_bai/p1/2.json`), lập biên bản lỗi gửi TV2 sửa và gửi TV4 tổng hợp vào `KIEM_CHEO.md`; đồng thời tiếp nhận kiểm chéo từ TV4 để hoàn thiện `nop_bai/p1/1.json`.
- **Phase 2 (tracking & `gid`):** gộp cuboid thành Track và cấp dải `gid` đầu tiên (`1–18`) cho khúc `0–4` (`nop_bai/p2/goc/1.json`, `nop_bai/p2/1.json`), bàn giao danh sách `gid` ở frame 4 cho TV2 và TV3 ghi `SO_ID.csv`; ghép Phase 2 bằng `tools/ghep.py --track`, rà lỗi và chốt `nop_bai/p2/nhom.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Hoàn thành gán độc lập frame 0 và 12, đóng góp kích thước chuẩn 3D cho các vật chính (`Truck` `10.50×2.46×2.98`, `Car` `3.84×1.78×1.60` / `4.05×1.78×1.34` / `3.80×1.72×1.42`, `Van` `4.68×1.92×1.95`, nhóm `Pedestrian` ~`0.60×0.56×1.75–1.82`) và xác nhận chốt bỏ ghi chú bản nháp trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):**
  - Hoàn thành bản gốc `nop_bai/p1/goc/1.json` gồm 88 cuboid trên 5 frame `0–4` (đối chiếu từ dữ liệu AI thô `nop_bai/ai_raw/p1_tv1_raw.json`).
  - Thực hiện ghép Phase 1 lần 1 (`391` khối, `43` dòng bất đồng trong `khac_biet_p1.csv`), phân giao từng nhóm lỗi biên frame 4, 9, 15 cho thành viên xử lý và gửi số liệu lần ghép đầu cho TV4 ghi `KIEM_CHEO.md`.
  - Ghép Phase 1 lần 2 sau khi nhóm sửa: giảm từ `43` xuống `15` dòng (biên TV1–TV2 frame 4 và TV2–TV3 frame 9 đều đạt **0 lỗi**), xuất `nop_bai/p1/nhom.json` (`350` khối), vượt qua `tools/kiem_tra.py --phase 1 --so-nguoi 4` (`0 lỗi, 0 cảnh báo`) và push commit `Phase 1`.
- **Kiểm chéo & sửa lỗi:**
  - Tiếp nhận 2 góp ý từ TV4 và sửa xong trong `nop_bai/p1/1.json` (giữ nguyên `nop_bai/p1/goc/1.json`, giảm từ `88` xuống `87` khối): đặt `uncertain = có` cho xe buýt `Truck` ở cả 5 frame `0–4` (`QUYET_DINH #2`), xóa `Van` xanh ở frame `0` (tâm cách xe ghi hình `41.54 m > 40 m`) và giữ từ frame `1` (cách xe ghi hình `39.73 m <= 40 m`, đúng `QUYET_DINH #10`).
  - Kiểm chéo toàn bộ khúc `4–9` của TV2 (`nop_bai/p1/2.json`), phát hiện và lập biên bản 7 nhóm lỗi (kích thước `Truck`, `Cyclist`, nhóm `Pedestrian` dài `0.80–0.98 m` hoặc quá hẹp `0.46–0.54 m`, thuộc tính `occlusion` để mặc định `0`, và đối chiếu `Pedestrian (45.2; 8.7)` tại frame 9) gửi TV2 sửa và TV4 ghi `KIEM_CHEO.md`. Sau khi TV2 sửa, biên frame 4 đạt **0 lỗi**.
- **Phase 2 (tracking & `gid`):**
  - Gộp toàn bộ 87 cuboid khúc `0–4` thành **18 `CUBOID TRACK`** mang `gid = 1..18` đồng bộ 100% với `SO_ID.csv` tại `nop_bai/p2/1.json` và `nop_bai/p2/goc/1.json` (xử lý keyframe `occluded=true` tại frame 2 cho `gid=4`, đặt `outside=true` tại frame 4 cho `gid=12` khi dưới 10 điểm và tại frame 5 cho các Track còn lại để không tràn sang khúc TV2).
  - Bàn giao 17 `gid` hiện diện tại frame 4 (`1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 15, 16, 17, 18`) cho TV2 và TV3 (khớp hoàn toàn với `SO_ID.csv` và `nop_bai/p2/3.json`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`
- Đầu ra AI thô đối chiếu: `nop_bai/ai_raw/p1_tv1_raw.json`
- Ghi nhận khác: `TEAM.md`, `PHAN_CONG.md`, `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- **Về phối hợp nhóm & kiểm soát biên:** Việc chạy `tools/ghep.py` sớm ngay khi đủ 4 tệp giúp định lượng rõ `43` điểm bất đồng ở lần ghép đầu và khoanh vùng nhanh nguyên nhân (chủ yếu do chưa đồng bộ kích thước chuẩn và hướng `yaw` tại các frame gối). Nhờ quy ước không sửa `goc/` và chuẩn hóa `QUYET_DINH.md`, biên TV1–TV2 và TV2–TV3 đều về `0` lỗi ngay sau 1 vòng sửa.
- **Về kỹ thuật gán nhãn 3D & Tracking:** Cần kiểm tra khoảng cách 40 m tính từ **vị trí xe ghi hình tại đúng frame đó** thay vì gốc tọa độ cố định (như trường hợp `Van` xanh ở frame 0 là `41.54 m` nhưng frame 1 đã vào `39.73 m`), đồng thời luôn đặt `outside=true` ở frame kế tiếp sau khung hình cuối của khúc mình để tránh nội suy tràn khi ghép `--track`.
