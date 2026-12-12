# Báo cáo cá nhân — Đỗ Hoàng Anh - 2A202603187

## 1. Thông tin thành viên

- Họ tên: Đỗ Hoàng Anh
- MSSV: 2A202603187
- Email: dohoanganh92004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Gán cuboid ở frame 0 và 12 để cả nhóm so cách hiểu guideline.
- Ghi các điểm nhóm chưa thống nhất vào `QUYET_DINH.md`.
- Gán cuboid khúc frame 4–9, nộp `nop_bai/p1/2.json`.
- Kiểm chéo khúc frame 9–15 của TV3 (Nguyễn Quốc Thắng) và sửa khúc của mình theo góp ý của TV1 (Nguyễn Hoài Nam).
- Phase 2: nối Track và điền `gid` cho khúc frame 4–9.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12)

Mình tự vẽ khối ở frame 0 và 12 trên CVAT bằng chế độ Track. Khi so nhãn của các thành viên, nhóm lệch nhau ở nhiều chỗ và được ghi thành 14 dòng trong `QUYET_DINH.md`. Các điểm ảnh hưởng nhiều nhất:

| Vấn đề | Cách nhóm chốt |
|---|---|
| Guideline không có lớp Bus | Gán xe buýt là `Truck`, 10,5 × 2,46 × 2,98, `uncertain = có` vì không thấy đầu xe |
| Vật còn điểm LiDAR nhưng đã ra khỏi ảnh camera | Không gán |
| Giới hạn 40 m đo từ đâu | Đo từ xe ghi hình ở chính frame đó đến tâm khối, không đo từ gốc tọa độ |
| Vật thấy trong ảnh nhưng có ít điểm | Không gán ở frame dưới 10 điểm |
| `occlusion` hay bị để mặc định `0` | Xét theo ảnh ở từng frame |

### Phase 1 (cuboid)

Khúc frame 4–9 có 97 khối, số vật từng frame như sau:

| Frame | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|
| Số vật | 17 | 17 | 17 | 16 | 15 | 15 |

### Kiểm chéo và sửa lỗi

**TV1 kiểm khúc của mình.** TV1 ghi 7 mục trong `KIEM_CHEO.md`. Mình đã sửa:

- Xe buýt: đổi về kích thước chung, giữ vị trí đuôi xe, đặt `uncertain = có`.
- Người đi bộ: thu gọn các khối quá dài và nới các khối quá hẹp.
- Người đi xe đạp: chỉnh về 1,96 × 0,68 × 1,66.
- `occlusion`: rà lại theo ảnh cho hai xe đỗ và các người đi bộ bị che.
- Thêm một người đi bộ ở xa tại (45,2; 8,7), frame 9, vì cách xe khoảng 39 m và có từ 10 điểm.

Có hai chỗ mình giữ khác góp ý. Người đi gần để dài 0,66 m vì lúc bước chân đám điểm dài tới 0,77 m. Van xanh giữ `occlusion = 0` vì thấy gần đủ trong ảnh.

Kết quả ghép bằng `tools/ghep.py`:

| Frame gối | Số chỗ lệch trước khi sửa | Sau khi sửa |
|---|---|---|
| 4 (với TV1) | 10 | 0 |
| 9 (với TV3) | 8 | 0 |

**Mình kiểm khúc của TV3.** Mình ghi 3 lỗi và 1 điểm chờ chốt, TV3 đã sửa đủ:

- Frame 9–10: khối xe đỗ xa lệch gần 1 m so với điểm LiDAR.
- Frame 9–10: người áo kẻ ca-rô bị cây che nhưng `occlusion = 0`.
- Frame 10–11: người đàn ông áo đen bị cây che một phần nhưng `occlusion = 0`.
- Frame 9–15: xe buýt đổi sang `uncertain = có` theo quyết định chung.

### Phase 2 (tracking và `gid`)

Khúc của mình có 19 Track, mỗi Track ứng với một vật và một `gid`:

- **`gid` 1–18:** dùng lại số TV1 đã cấp. Mình đối chiếu theo tọa độ ở frame 4. Riêng `gid` 12 không có khối ở frame 4 nên đối chiếu theo vị trí ở frame 0–3.
- **`gid` 19:** người đi bộ ở xa tại (45,2; 8,7), bắt đầu từ frame 9 nên khúc 0–4 không có. Số này đã ghi trong `SO_ID.csv` và khớp với khúc của TV3.

Người áo trắng đứng xa (`gid` 12) không có khối ở frame 4 và 9 vì dưới 10 điểm LiDAR, nhưng vẫn giữ một Track và một `gid` theo dòng 12 trong `QUYET_DINH.md`.

Khi so với hai khúc bên cạnh, mình sửa thêm hai xe đỗ để Track không bị nhảy:

- `gid` 3: khối lệch khoảng 0,7 m so với TV1 và TV3, dời tâm về x = 31,28.
- `gid` 1: khối nhỏ hơn của TV1 và TV3, đổi về 3,80 × 1,66 × 1,40.

Mình cũng báo TV1 dời xe đỗ xa (`gid` 4) về x = 40,0 cho khớp với TV2 và TV3, TV1 đã sửa.

Ghép thử bằng `tools/ghep.py --track` với khúc của TV1 và TV3: frame 0–14 không có lỗi.

### Phần có dùng AI hỗ trợ

Mình dùng Claude Code trong bài này, cụ thể:

- Tôi dùng AI để tổng hợp kết quả sau đó nhờ AI format lại báo cáo cho tường minh hơn

## 4. Bằng chứng

- Bản cá nhân nộp lần đầu: `nop_bai/p1/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`
- Sổ quyết định: `QUYET_DINH.md`
- Biên bản kiểm chéo: `KIEM_CHEO.md`, mục "TV1 kiểm chéo TV2" và "TV2 kiểm chéo TV3"
- Commit: `7877950` (sổ quyết định), `f2009e6` (nộp Phase 1), `63ef7a5` (sửa theo kiểm chéo)
- Phase 2: `nop_bai/p2/goc/2.json`, `nop_bai/p2/2.json`, `SO_ID.csv`, commit `2bd9472`

## 5. Tự đánh giá và bài học rút ra

**Làm được:** khúc frame 4–9 khớp với hai khúc bên cạnh ở cả hai frame gối, và các điểm nhóm hiểu khác nhau đều có ghi lại cách chốt.

**Chưa tốt:** bản đầu của mình có kích thước cùng một xe khác nhau giữa các frame, bỏ sót xe đỗ xa, và để `occlusion` mặc định `0` ở nhiều vật bị che.

**Bài học:**

- Phải kiểm tra  cả point cloud lẫn ảnh camera. Có vật còn điểm LiDAR nhưng đã ra khỏi ảnh, và có vật thấy trong ảnh nhưng quá ít điểm.
- Nên chốt kích thước chung cho từng xe trước khi gán, vì chỉ thấy một phía thì mỗi người ước lượng một kiểu.
- Chế độ Track nội suy giúp gán nhanh, nhưng vẫn phải xem từng frame vì vật không di chuyển đều và mức che thay đổi liên tục.

- Phải trao đổi kỹ và chốt guideline với nhóm để tránh xung đột giữa các thành viên gây ảnh hưởng xấu tới kết quả bài là,
