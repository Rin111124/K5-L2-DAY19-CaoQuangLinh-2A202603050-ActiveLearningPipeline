# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (COCO), dùng cho cả ba vòng.
- **Số ảnh test và số box theo từng lớp** — 30 ảnh, 77 box `car`, 11 box `truck` và 12 box `pedestrian`.
- **Cách chọn 20 ảnh vòng 0** — Dùng `al.py init --seed 42` để lấy ảnh trải đều các đoạn ghi. Bộ test và vòng 0 dùng gợi ý YOLO26s trước khi người gán nhãn rà soát và duyệt từng ảnh.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có) …

## 2. Kết quả từng phase

Bảng lấy từ `results/summary.md`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.909 | 0.878 | 0.860 | 0.869 | 0.944 | 0.915 | 0.867 |
| round0 | 20 | 0.784 | 0.838 | 0.830 | 0.834 | 0.951 | 0.567 | 0.835 |
| round1 | 35 | 0.902 | 0.863 | 0.880 | 0.871 | 0.954 | 0.815 | 0.936 |
| round2 | 50 | 0.880 | 0.829 | 0.870 | 0.849 | 0.927 | 0.807 | 0.906 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 65 / 2 / 0 / 4 / 5 | d19_086.jpg, điểm bất định 0.9116. … |
| round2 | 15/15 | 42 / 1 / 1 / 0 / 4 | d19_093.jpg, điểm bất định 0.8373. … |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có) …
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? …
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi) …
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? …

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? …
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? …
