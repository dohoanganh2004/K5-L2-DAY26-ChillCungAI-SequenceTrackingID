# Phân công công việc — nhóm 4 người

Xong việc nào thì đổi `[ ]` thành `[x]`. Thông tin thành viên chính thức nằm ở [TEAM.md](TEAM.md); cách làm xem [HUONG_DAN.md](HUONG_DAN.md).

| TV (STT) | Họ tên | Vai trò | Khúc frame | So frame trùng với | Kiểm chéo khúc của |
|---|---|---|---|---|---|
| TV1 | (chưa điền) | Trưởng nhóm | 0–4 | TV2 (frame 4) | TV2 |
| TV2 | (chưa điền) | Giữ guideline | 4–9 | TV1 (frame 4), TV3 (frame 9) | TV3 |
| TV3 | (chưa điền) | Giữ sổ ID | 9–15 | TV2 (frame 9), TV4 (frame 15) | TV4 |
| TV4 | (chưa điền) | QC, báo cáo nhóm, kiểm hướng và kích thước | 15–24 | TV3 (frame 15) | TV1 |

## Việc chung của cả 4 người

| Phút | Việc | TV1 | TV2 | TV3 | TV4 |
|---|---|---|---|---|---|
| 0–20 | Bật CVAT 2.81.0, tạo task `P1`, đọc [GUIDELINE.md](GUIDELINE.md) | [ ] | [ ] | [ ] | [ ] |
| 20–40 | Tự gán frame 0 và 12, so kết quả với nhóm | [ ] | [ ] | [ ] | [ ] |
| 40–110 | Gán cuboid khúc của mình, xuất vào `nop_bai/p1/` và `nop_bai/p1/goc/` | [ ] | [ ] | [ ] | [ ] |
| 110–130 | Kiểm chéo, sửa lỗi trong khúc của mình | [ ] | [ ] | [ ] | [ ] |
| 140–200 | Gộp track, điền `gid`, xuất vào `nop_bai/p2/` và `nop_bai/p2/goc/` | [ ] | [ ] | [ ] | [ ] |
| 225–240 | Viết báo cáo cá nhân và phần của mình trong `TEAM.md` | [ ] | [ ] | [ ] | [ ] |
| 225–240 | **Tự nộp link repo trên LMS** | [ ] | [ ] | [ ] | [ ] |

## TV1 — Trưởng nhóm, frame 0–4

- [ ] Mời collaborator, điền bảng trong `TEAM.md`, chép 3 sổ từ `mau/` ra thư mục gốc, push
- [ ] Phase 1: nộp `1.json`, kiểm chéo khúc TV2, so frame 4 với TV2
- [ ] Ghép Phase 1 bằng `tools/ghep.py`, giao từng dòng lệch cho người liên quan, tạo `nop_bai/p1/nhom.json`
- [ ] Chạy `tools/kiem_tra.py --phase 1 --so-nguoi 4`, push commit `Phase 1` **trước phút 130**
- [ ] Phase 2: cấp `gid` đầu tiên (từ 1), báo TV2 các `gid` ở frame 4
- [ ] Ghép Phase 2 với `--track`, tạo `nop_bai/p2/nhom.json`
- [ ] Chạy `tools/kiem_tra.py --phase 2 --so-nguoi 4`, push, mở thử repo ở cửa sổ ẩn danh

## TV2 — Giữ guideline, frame 4–9

- [ ] Điều hành phần so frame 0 và 12, ghi các điểm đã chốt vào `QUYET_DINH.md`
- [ ] Phase 1: nộp `2.json`, kiểm chéo khúc TV3, so frame 4 với TV1 và frame 9 với TV3
- [ ] Khi có bất đồng: tra guideline, cho nhóm biểu quyết, chốt và ghi sổ
- [ ] Phase 2: nhận `gid` ở frame 4 từ TV1, cấp số mới cho vật mới, báo TV3 các `gid` ở frame 9
- [ ] Gửi TV4 các ca khó để viết báo cáo nhóm

## TV3 — Giữ sổ ID, frame 9–15

- [ ] Phase 1: nộp `3.json`, kiểm chéo khúc TV4, so frame 9 với TV2 và frame 15 với TV4
- [ ] Phase 2: nhận `gid` ở frame 9 từ TV2, cấp số mới cho vật mới, báo TV4 các `gid` ở frame 15
- [ ] Giữ `SO_ID.csv`: mỗi `gid` một dòng, không cấp trùng số
- [ ] Sau khi ghép: đối chiếu `SO_ID.csv` với các `gid` trong `nhom_p2.json`

## TV4 — QC và báo cáo nhóm, frame 15–24

- [ ] Phase 1: nộp `4.json`, kiểm chéo khúc TV1, so frame 15 với TV3
- [ ] Giữ `KIEM_CHEO.md`: mỗi lỗi có frame, vật, vấn đề, trạng thái sửa
- [ ] Lưu số dòng của `khac_biet_p1.csv` và `khac_biet_p2.csv` ở **lần ghép đầu** và sau khi sửa
- [ ] Rà lỗi hướng và kích thước trong hai tệp trên
- [ ] Phase 2: nhận `gid` ở frame 15 từ TV3, cấp số mới cho vật mới
- [ ] Tua bản ghép đủ 25 frame, chú ý chỗ nối 4→5, 9→10, 15→16
- [ ] Viết `report/team/group_report.md`

## Quy ước tránh xung đột Git

- Luôn `git pull` trước khi sửa và trước khi push.
- Mỗi sổ chỉ người giữ sổ sửa; người khác nhắn nội dung cho người đó.
- Không sửa tệp trong `goc/` sau khi đã nộp; không sửa `nop_bai/p1/` sau commit `Phase 1`.
- Không commit `.zip` tạo thêm hoặc dữ liệu giải nén từ CVAT.
