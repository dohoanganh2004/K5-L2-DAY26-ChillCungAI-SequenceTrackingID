# Phân công công việc — nhóm 4 người

Mỗi người chỉ cần xem mục của mình và làm lần lượt từ trên xuống. Xong việc nào thì đổi `[ ]` thành `[x]`.
Cách làm chi tiết xem [HUONG_DAN.md](HUONG_DAN.md), chuẩn gán nhãn xem [GUIDELINE.md](GUIDELINE.md).

| TV (STT) | Họ tên | Vai trò | Khúc frame |
|---|---|---|---|
| TV1 | Nguyễn Hoài Nam (`2A202603186`) | Trưởng nhóm | 0–4 |
| TV2 | Đỗ Hoàng Anh (`2A202603187`) | Giữ guideline | 4–9 |
| TV3 | Nguyễn Quốc Thắng (`2A202603158`) | Giữ sổ ID | 9–15 |
| TV4 | Nguyễn Quang Thức (`2A202603116`) | QC, báo cáo nhóm, kiểm hướng và kích thước | 15–24 |

## TV1 — Trưởng nhóm, frame 0–4

**Phút 0–40: chuẩn bị**
- [x] Mời collaborator, điền bảng trong `TEAM.md`, chép 3 sổ từ `mau/` ra thư mục gốc, push
- [ ] Bật CVAT 2.81.0, tạo task `P1`, đọc guideline
- [ ] Tự gán frame 0 và 12, so kết quả với nhóm

**Phút 40–130: Phase 1**
- [ ] Gán cuboid frame 0–4, nộp `nop_bai/p1/1.json` và `nop_bai/p1/goc/1.json`
- [ ] So frame 4 với TV2, kiểm chéo khúc của TV2 và gửi lỗi cho TV4 ghi sổ
- [ ] Sửa lỗi trong khúc của mình, cập nhật `nop_bai/p1/1.json`
- [ ] Ghép bằng `tools/ghep.py`, giao từng dòng lệch cho người liên quan, tạo `nop_bai/p1/nhom.json`
- [ ] Chạy `tools/kiem_tra.py --phase 1 --so-nguoi 4`, push commit `Phase 1` **trước phút 130**

**Phút 140–225: Phase 2**
- [ ] `git pull`, chạy lại lệnh ghép Phase 1, tạo task `P2` từ `nhom_p1.zip`
- [ ] Gộp track frame 0–4, cấp `gid` đầu tiên (từ 1), báo TV2 các `gid` ở frame 4 và báo TV3 ghi sổ
- [ ] Nộp `nop_bai/p2/1.json` và `nop_bai/p2/goc/1.json`
- [ ] Ghép Phase 2 với `--track`, giao lỗi cho người liên quan, ghép lại, tạo `nop_bai/p2/nhom.json`

**Phút 225–240: nộp bài**
- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` và phần của mình trong `TEAM.md`
- [ ] Chạy `tools/kiem_tra.py --phase 2 --so-nguoi 4`, push, mở thử repo ở cửa sổ ẩn danh
- [ ] **Tự nộp link repo trên LMS**

## TV2 — Giữ guideline, frame 4–9

**Phút 0–40: chuẩn bị**
- [ ] Bật CVAT 2.81.0, tạo task `P1`, đọc guideline
- [ ] Tự gán frame 0 và 12
- [ ] Điều hành phần so kết quả frame 0 và 12, ghi các điểm đã chốt vào `QUYET_DINH.md`

**Phút 40–130: Phase 1**
- [ ] Gán cuboid frame 4–9, nộp `nop_bai/p1/2.json` và `nop_bai/p1/goc/2.json`
- [ ] So frame 4 với TV1 và frame 9 với TV3, kiểm chéo khúc của TV3 và gửi lỗi cho TV4 ghi sổ
- [ ] Khi có bất đồng: tra guideline, cho nhóm biểu quyết, chốt và ghi vào `QUYET_DINH.md`
- [ ] Sửa lỗi trong khúc của mình, cập nhật `nop_bai/p1/2.json` để TV1 ghép

**Phút 140–225: Phase 2**
- [ ] `git pull`, chạy lại lệnh ghép Phase 1, tạo task `P2` từ `nhom_p1.zip`
- [ ] Gộp track frame 4–9, nhận `gid` ở frame 4 từ TV1, cấp số mới cho vật mới
- [ ] Báo TV3 các `gid` ở frame 9 và các số mới để ghi sổ
- [ ] Nộp `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json`, sửa lỗi sau khi TV1 ghép
- [ ] Gửi TV4 các ca khó để viết báo cáo nhóm

**Phút 225–240: nộp bài**
- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` và phần của mình trong `TEAM.md`
- [ ] **Tự nộp link repo trên LMS**

## TV3 — Giữ sổ ID, frame 9–15

**Phút 0–40: chuẩn bị**
- [x] Bật CVAT 2.81.0, tạo task `P1`, đọc guideline
- [x] Tự gán frame 0 và 12, so kết quả với nhóm

**Phút 40–130: Phase 1**
- [x] Gán cuboid frame 9–15, nộp `nop_bai/p1/3.json` và `nop_bai/p1/goc/3.json`
- [x] So frame 9 với TV2 và frame 15 với TV4, kiểm chéo khúc của TV4 và gửi lỗi cho TV4 ghi sổ
- [x] Sửa lỗi trong khúc của mình, cập nhật `nop_bai/p1/3.json` để TV1 ghép

**Phút 140–225: Phase 2**
- [x] `git pull`, chạy lại lệnh ghép Phase 1, tạo task `P2` từ `nhom_p1.zip`
- [x] Gộp track frame 9–15, nhận `gid` ở frame 9 từ TV2, cấp số mới cho vật mới
- [x] Báo TV4 các `gid` ở frame 15
- [x] Nộp `nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`, sửa lỗi sau khi TV1 ghép
- [x] Ghi `SO_ID.csv` cho cả nhóm: mỗi `gid` một dòng, không trùng số
- [ ] Đối chiếu `SO_ID.csv` với các `gid` trong `nop_bai/p2/nhom.json`

**Phút 225–240: nộp bài**
- [x] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` và phần của mình trong `TEAM.md`
- [ ] **Tự nộp link repo trên LMS**

## TV4 — QC và báo cáo nhóm, frame 15–24

**Phút 0–40: chuẩn bị**
- [ ] Bật CVAT 2.81.0, tạo task `P1`, đọc guideline
- [ ] Tự gán frame 0 và 12, so kết quả với nhóm

**Phút 40–130: Phase 1**
- [ ] Gán cuboid frame 15–24, nộp `nop_bai/p1/4.json` và `nop_bai/p1/goc/4.json`
- [ ] So frame 15 với TV3, kiểm chéo khúc của TV1
- [ ] Ghi `KIEM_CHEO.md` cho cả nhóm: frame, vật, vấn đề, trạng thái sửa
- [ ] Sửa lỗi trong khúc của mình, cập nhật `nop_bai/p1/4.json` để TV1 ghép
- [ ] Rà lỗi hướng và kích thước trong `khac_biet_p1.csv`, lưu số dòng ở **lần ghép đầu** và sau khi sửa

**Phút 140–225: Phase 2**
- [ ] `git pull`, chạy lại lệnh ghép Phase 1, tạo task `P2` từ `nhom_p1.zip`
- [ ] Gộp track frame 15–24, nhận `gid` ở frame 15 từ TV3, cấp số mới cho vật mới và báo TV3 ghi sổ
- [ ] Nộp `nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json`, sửa lỗi sau khi TV1 ghép
- [ ] Rà `khac_biet_p2.csv`, lưu số dòng ở **lần ghép đầu** và sau khi sửa
- [ ] Tua bản ghép đủ 25 frame, chú ý chỗ nối 4→5, 9→10, 15→16

**Phút 225–240: nộp bài**
- [ ] Viết `report/team/group_report.md`
- [ ] Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md` và phần của mình trong `TEAM.md`
- [ ] **Tự nộp link repo trên LMS**

## Quy ước khi dùng Git

- Luôn `git pull` trước khi sửa và trước khi push.
- Mỗi sổ chỉ người giữ sổ sửa; người khác nhắn nội dung cho người đó.
- Không sửa tệp trong `goc/` sau khi đã nộp; không sửa `nop_bai/p1/` sau commit `Phase 1`.
- Không commit `.zip` tạo thêm hoặc dữ liệu giải nén từ CVAT.
