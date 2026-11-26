# Báo cáo Day 14 — Trần Đức Hải — 2A202603151

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `151`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `min_points=5`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều hơn box sót: BEV có nhiều dự đoán xe ở thưa điểm và các vùng bụi cây có nhiều điểm dày đặc. Vì vậy, lọc các box có ít hơn 5 điểm sẽ giảm số box phải xóa nhiều hơn số box thật bị mất phải thêm lại. 

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 78 | 2 | 9 | 29.9 |
| `best_config.json` | 17 | 5 | 6 | 13.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`; `min_points` giữ ở `0`. So với cấu hình gốc, chi phí sweep giảm từ `29.9` xuống `13.1` (xóa 78 -> 17, thêm 2 -> 5, sửa 9 -> 6).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): s02f26: cấu hình chọn `{'score_thr': '0.5', 'min_points': '0'}` → `3.1` (tốt nhất có thể `2.7`); s03f51: cấu hình chọn `{'score_thr': '0.5', 'min_points': '0'}` → `4.9` (tốt nhất có thể `4.9`); s05f29: cấu hình chọn `{'score_thr': '0.5', 'min_points': '0'}` → `5.1` (tốt nhất có thể `5.1`).
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình ổn định trên hai frame, đạt mức tốt nhất. Trên s02f26, chi phí `3.1` cao hơn mức tốt nhất `2.7`. Tôi chọn `score_thr=0.5` vì có chi phí tổng thấp nhất trong sweep. Ba giá trị `min_points` 0, 5 và 10 cho cùng chi phí ở ngưỡng này; giữ `min_points=0` để tránh loại box thật chỉ vì có ít điểm.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_151/compare/s03f51.jpg)

- `scripts/pp_compare.py` báo giảm 56% công sửa trên tập A.
- Dự đoán ở mục 1 đúng một phần: đúng số box thừa nhiều hơn box sót khi phải xóa 78 box nhưng chỉ thêm 2. Với cấu hình đã chọn, số box xóa giảm xuống 17, còn số box thêm tăng lên 5 và số box sửa giảm từ 9 xuống 6. Tuy nhiên, không nằm trong `min_points=5`, cấu hình tốt nhất giữ `min_points=0` và các giá trị 0, 5, 10 cho cùng kết quả tại `score_thr=0.5`. Mức giảm chủ yếu đi cùng việc tăng `score_thr` lên 0.5.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_151/frames_B.txt --config d14_151/best_config.json --gt d14_151/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 35 | 28 | 45 | 61.0 |

- Loại box tốn công sửa nhất ở tập B: Car, chi phí ước tính 34.3 (21 xóa, 7 thêm, 42 sửa); chủ yếu là do chỉnh các box `car`.

## 5. Giới hạn

- Tuning chỉ 3 frame nên cấu hình có thể overfit và không đại diện được toàn bộ dữ liệu. Model được huấn luyện trên KITTI không có lớp Truck/Bus, nên việc phân lớp hai loại xe này dựa vào luật kích thước.