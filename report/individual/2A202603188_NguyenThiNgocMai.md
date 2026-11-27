# Báo cáo Day 14 — Nguyễn Thị Ngọc Mai — 2A202603188

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `188`
- `seed_tag` trong `frames_A.txt`: `AC-_MUFc`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều hơn hẳn box sót: tổng cộng cần xóa 18 box nhưng chỉ cần thêm 6 box. Tăng score_thr sẽ trực tiếp lọc bỏ các dự đoán có độ tự tin thấp này, giúp giảm mạnh số lượng thao tác xóa trên CVAT mà vẫn giữ lại phần lớn các đối tượng thật có điểm tin cậy cao, từ đó kéo tổng chi phí sửa xuống thấp nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 18 | 6 | 3 | 12.9 |
| `best_config.json` | 17 | 6 | 3 | 12.6 |

- Tham số đã đổi trong `best_config.json`: `min_points` tăng từ 0 lên 10; `score_thr` giữ nguyên 0.1.
- Kết quả leave-one-out:
  - Bỏ `s02f19`: chọn `score_thr=0.1, min_points=10`, chi phí 4.8 (tốt nhất có thể: 4.4).
  - Bỏ `s04f23`: chọn `score_thr=0.1, min_points=10`, chi phí 2.0 (tốt nhất có thể: 2.0).
  - Bỏ `s05f12`: chọn `score_thr=0.4, min_points=10`, chi phí 6.8 (tốt nhất có thể: 5.8).
- Cấu hình chưa ổn định hoàn toàn giữa các frame: khi bỏ s05f12, lựa chọn score threshold thay đổi và chi phí held-out cao hơn mức tốt nhất 1.0. Tôi vẫn chọn cấu hình có tổng chi phí thấp nhất trên cả 3 frame (12.6); mức cải thiện nhỏ nên cần thận trọng khi khái quát.

## 3. Trước/sau (bước 8)

![So sánh frame s04f23](../../d14_188/compare/s04f23.jpg)

- `scripts/pp_compare.py` cho thấy chi phí giảm từ 12.9 xuống 12.6, tương đương giảm khoảng 2% trên tập A.
- Dự đoán ở mục 1 sai: tăng score_thr không phải lựa chọn tốt nhất. Cấu hình tốt nhất giữ score_thr=0.1 và tăng `in_points lên 10; số box cần xóa giảm từ 18 xuống 17, còn số box cần thêm và sửa không đổi.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 260 | 14 | 5 | 94.5 |

- Loại box tốn công sửa nhất ở tập B là box Car dư: cần xóa 138 box Car; tiếp theo là 109 box Cyclist dư. Ngoài ra, 4 box Bus và 1 box Truck bị bỏ sót cần thêm thủ công.

## 5. Giới hạn

- Tập A chỉ có 3 frame để tune nên có nguy cơ chọn cấu hình khớp riêng các frame này; leave-one-out cũng cho thấy lựa chọn chưa ổn định hoàn toàn.
- Model được huấn luyện trên KITTI, không có lớp Bus/Truck; các lớp này phải được thêm thủ công và dự đoán cũng còn nhiều box dư, đặc biệt Car và Cyclist.
- Chi phí dùng trọng số quy ước cho thao tác xóa/thêm/sửa, không đo thời gian thực tế hay độ khó khác nhau giữa các box; phạm vi chấm còn giới hạn ở box trong 50 m và quy tắc ghép BEV IoU.
