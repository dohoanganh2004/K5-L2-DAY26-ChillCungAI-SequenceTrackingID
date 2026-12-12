# KIEM_CHEO — Tổng hợp kiểm chéo Phase 1

## Số liệu lần ghép đầu

- `khac_biet_p1.csv`: **43 dòng bất đồng**.
- Sau khi sửa và ghép lại: **0 dòng bất đồng**; kiểm tra Phase 1 đạt **0 lỗi**.
- Biên TV1–TV2 tại frame 4: **10 dòng**.
- Biên TV2–TV3 tại frame 9: **8 dòng**.
- Các thành viên tự sửa file của mình; không sửa thư mục `goc/`.

## TV1 kiểm chéo TV2 — khúc frame 4–9

File cần TV2 sửa: `nop_bai/p1/2.json`.

| Frame | Vật/vùng | Vấn đề cần xử lý | Trạng thái |
|---|---|---|---|
| 4–9 | Xe buýt `(31.1;0.4)` → `(34.6;0.3)` | Đổi về `Truck`, `10.5×2.46×2.98`, `uncertain=có`. | Chưa sửa |
| 4–9 | Pedestrian bên phải | Khối dài `0.80–0.93 m`, cần thu gọn theo mốc nhóm. | Chưa sửa |
| 4–9 | Pedestrian áo trắng `(20.7;-9.2)` → `(22.0;-9.2)` | Kích thước quá lớn; bỏ frame dưới 10 điểm. | Chưa sửa |
| 4–9 | Pedestrian phía xa/sau xe đỗ | Một số khối quá hẹp `0.46–0.54 m`; chỉnh sát mốc `0.6 m`. | Chưa sửa |
| 4–9 | Cyclist `(25.7;4.2)` → `(20.4;4.0)` | Chỉnh quanh `1.96×0.68×1.66`. | Chưa sửa |
| 4–9 | Car, Van xanh, Pedestrian xa | Rà `occlusion=1/2`, không để mặc định `0`. | Chưa sửa |
| 9 | Pedestrian `(45.2;8.7)` | Đối chiếu TV3 về điều kiện ≤40 m và ≥10 điểm. | Chưa sửa |

## TV2 kiểm chéo TV3 — khúc frame 9–15

File cần TV3 sửa: `nop_bai/p1/3.json`.

| Frame | Vật | Vấn đề cần xử lý | Trạng thái |
|---|---|---|---|
| 9–10 | Xe đỗ xa `(39.1;6.1)` | Dời tâm về `x≈40.0`, giữ `3.80×1.72×1.42`. | Chưa sửa |
| 9–10 | Người áo kẻ ca-rô `(33;-5.3)` | `occlusion=2` ở frame 9, `1` ở frame 10. | Chưa sửa |
| 10–11 | Người áo đen `(23.5;8.5)` | Đặt `occlusion=1`. | Chưa sửa |
| 9–15 | Xe buýt | Đang `uncertain=không`; chờ nhóm chốt đổi thành `có`. | Chờ nhóm chốt |

## TV3 kiểm chéo TV4 — khúc frame 15–24

File cần TV4 sửa: `nop_bai/p1/4.json`.

| Frame | Vật/vùng | Vấn đề cần xử lý | Trạng thái |
|---|---|---|---|
| 15 | Xe `(27.3;3.7)` và `(39.6;0.3)` | Biên bản đề xuất đổi nhãn/kích thước/hướng: xe buýt `Truck 10.5×2.46×2.98`, van `Van 4.68×1.92×1.95`, kiểm tra yaw `180°` theo ảnh. | Đã sửa |
| 16–24 | Xe buýt và van xanh | Bổ sung/sửa đúng lớp, kích thước, hướng; xóa từ frame đã ra khỏi ảnh. | Đã sửa một phần; còn rà bổ sung |
| 15–24 | Cyclist, Car xanh đậm, Pedestrian bên phải | Có dấu hiệu gán thừa vật không còn thấy trong ảnh camera; rà và xóa. | Đã sửa |
| 15–24 | `C2`, `C3`, 3 Pedestrian bên phải | Rà hướng, biên bản đề xuất yaw `180°`. | Đã sửa |
| 15–24 | Pedestrian kích thước `0.97×0.70×1.89` hoặc cao `2.13` | Thu gọn ôm sát thân theo `QUYET_DINH.md` mục 6. | Đã sửa |
| 17–24 | Xe đỗ thứ 4 `C4` | Bổ sung `Car 3.80×1.72×1.42` nếu còn thấy và đủ điểm. | Chưa sửa |
| 15–24 | Pedestrian xa bên phải/bên trái | Bổ sung khi thấy trong ảnh, ≤40 m và đủ ≥10 điểm. | Chưa sửa |
| 15–24 | Thuộc tính | Rà `occlusion`, `truncated` ở mép ảnh và `uncertain` cho xe buýt. | Đã rà frame 15; các frame còn lại cần rà tiếp |

## Quy trình tiếp theo

1. TV2, TV3, TV4 tự sửa file Phase 1 của mình; không sửa `goc/`.
2. Báo lại cho TV4 để cập nhật trạng thái trong biên bản.
3. TV1 ghép lại Phase 1 và ghi số dòng `khac_biet_p1.csv` sau xử lý.

