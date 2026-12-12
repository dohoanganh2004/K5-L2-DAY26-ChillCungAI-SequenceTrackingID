# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: ChillCungAI
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm thống nhất các quy ước trong `QUYET_DINH.md`: xe buýt dùng lớp `Truck` với kích thước
`10.5×2.46×2.98` và `uncertain=có`; van xanh dùng lớp `Van` với kích thước
`4.68×1.92×1.95`; chỉ gán vật nhìn thấy trong camera, cách xe ghi hình không quá 40 m
và có ít nhất 10 điểm LiDAR; pedestrian dùng kích thước ôm sát thân; `occlusion` và
`truncated` phải xét theo từng frame.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 43 | 0 | Nhãn, kích thước, hướng và vật gán thừa |
| Phase 2 (`khac_biet_p2.csv`) | 2 | 0 | Đảo `gid` giữa hai pedestrian ở biên frame 15 |

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. Frame 0–15, xe buýt bị khuất: nhóm chốt lớp `Truck`, kích thước chuẩn và
   `uncertain=có`; khi xe ra khỏi ảnh ở frame 15 thì giữ Shape cuối, không kéo Track tiếp.
2. Frame 15, van xanh và xe buýt: TV4 đổi đúng lớp/kích thước theo kiểm chéo TV3,
   sau đó gán van `gid=18` và xe buýt `gid=5`.
3. Frame 15, hai pedestrian ở mép phải: nhóm đối chiếu lại Track liên tục và đổi
   `gid=16/17` cho khớp TV3; lần ghép sau còn 0 dòng bất đồng.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

Nên bổ sung một bước bắt buộc: sau khi tạo Track, đối chiếu `Track ID` với `SO_ID.csv`,
điền thuộc tính `gid` trên Track trước khi export. Đồng thời kiểm tra các frame nối
`4→5`, `9→10`, `15→16`, các vật ra khỏi ảnh bằng trạng thái `Outside`, và chạy công cụ
ghép/kiểm tra trước khi commit.
