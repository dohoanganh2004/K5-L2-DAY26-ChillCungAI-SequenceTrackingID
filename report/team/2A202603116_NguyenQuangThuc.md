# Báo cáo cá nhân — Nguyễn Quang Thức - 2A202603116

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quang Thức
- MSSV: 2A202603116
- STT trong nhóm: 4
- Khúc phụ trách: frame 15–24
- Vai trò: QC, kiểm hướng/kích thước và viết báo cáo nhóm

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho khúc frame 15–24, lưu `nop_bai/p1/4.json` và `goc/4.json`.
- Đối chiếu frame 15 với TV3 và kiểm chéo khúc của TV1.
- Cập nhật `KIEM_CHEO.md` và sửa các lỗi trong khúc của mình.
- Tạo task P2, nối Track frame 15–24 và ánh xạ `gid` theo `SO_ID.csv`.
- Rà `khac_biet_p1.csv` và `khac_biet_p2.csv`; viết `group_report.md`.

## 3. Kết quả Phase 1

Các lỗi chính đã xử lý gồm đổi đúng lớp giữa van xanh và xe buýt, chuẩn hóa kích thước/yaw,
xóa vật gán thừa và rà các pedestrian ở mép ảnh. Lần ghép Phase 1 sau sửa còn 0 dòng
bất đồng trong `khac_biet_p1.csv` và kiểm tra cấu trúc đạt 0 lỗi.

## 4. Kết quả Phase 2

Đã tạo task P2 từ CVAT backup, nối Track cho chuỗi 25 frame và ánh xạ `gid` theo
`SO_ID.csv`. Xe buýt ở frame 15 ra khỏi phạm vi từ frame 16 nên giữ Shape cuối với
`gid=5`, không kéo Track sang frame 16. Van xanh dùng `gid=18`; hai pedestrian biên
frame 15 được đối chiếu và đổi `gid=16/17` theo TV3.

Sau khi sửa, `khac_biet_p2.csv` còn 0 dòng bất đồng. Bản ghép nằm tại
`nop_bai/p2/nhom.json`.

## 5. Tệp và biên bản liên quan

- `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`
- `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`
- `KIEM_CHEO.md`, `khac_biet_p1.csv`, `khac_biet_p2.csv`
- `report/team/group_report.md`
