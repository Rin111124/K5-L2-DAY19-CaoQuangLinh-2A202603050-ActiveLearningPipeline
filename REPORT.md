# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

Bộ test cố định gồm 30 ảnh với 100 box, trong đó có 77 `car`, 11 `truck` và 12 `pedestrian`. Nhãn đã được chốt trước khi đo baseline. Bộ test và lô train đầu tiên dùng prelabel YOLO26s, sau đó người gán nhãn rà từng ảnh và sửa trước khi duyệt. Baseline và cả ba vòng train dùng cùng weight khởi tạo `yolo26n.pt`.

Lệnh `al.py init --seed 42` chọn 20 ảnh vòng 0 trải đều các đoạn ghi. Cách chọn này giúp tập train đầu có nhiều cảnh lái xe và giảm số ảnh liên tiếp có nội dung giống nhau. Các vòng sau dùng nguyên danh sách model chọn.

Quy ước áp dụng theo hướng dẫn của kit. Box ôm phần vật nhìn thấy và cao ít nhất 16 px trên ảnh gốc. Ví dụ, khi hai gợi ý `car` và `truck` cùng phủ một xe trong `d19_049.jpg`, người duyệt cần giữ một box đúng lớp. Không có quy ước riêng nào khác được ghi nhận.

## 2. Kết quả từng phase

Cả bốn lượt đều đo trên cùng 30 ảnh test. AP50 tính riêng từng lớp ở ngưỡng IoU 0,50. Bảng dưới lấy từ `results/summary.md`.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.909 | 0.878 | 0.860 | 0.869 | 0.944 | 0.915 | 0.867 |
| round0 | 20 | 0.784 | 0.838 | 0.830 | 0.834 | 0.951 | 0.567 | 0.835 |
| round1 | 35 | 0.902 | 0.863 | 0.880 | 0.871 | 0.954 | 0.815 | 0.936 |
| round2 | 50 | 0.880 | 0.829 | 0.870 | 0.849 | 0.927 | 0.807 | 0.906 |

## 3. Từng vòng active learning

| Vòng | Ảnh duyệt / chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh bất định và giả thuyết từ ảnh |
|---|---:|---|---|
| round1 | 15/15 | 65 / 2 / 0 / 4 / 5 | `d19_086.jpg` đạt 0,9116. Dãy xe đỗ bên trái nằm sát nhau, còn các xe xa ở giữa đường chỉ chiếm một vùng nhỏ. Ranh giới giữa từng xe và nền có thể khó xác định. |
| round2 | 15/15 | 42 / 1 / 1 / 0 / 4 | `d19_093.jpg` đạt 0,8373. Ảnh có xe buýt ở làn phải, ô tô trắng bị cắt ở mép ảnh và nhiều xe nhỏ phía xa. Đây là những vị trí cần kiểm tra lớp và mép box. |

Điểm trên là điểm của cả ảnh, tổng hợp từ độ tin cậy của các box. Các chi tiết quan sát được chỉ gợi ý nguyên nhân. Vòng 0 lấy mẫu theo đoạn ghi, còn vòng 1 và 2 ưu tiên ảnh model thiếu chắc chắn. Ví dụ, `d19_057.jpg` và `d19_061.jpg` được đưa vào vòng 2 dù trang duyệt mở ra với 0 box gợi ý. Người duyệt vẫn phải rà cả ảnh để tìm vật bị bỏ sót.

## 4. Phân tích

mAP50 tăng từ 0,784 ở vòng 0 lên 0,902 ở vòng 1, rồi giảm xuống 0,880 ở vòng 2. Vòng 1 đạt kết quả cao nhất trong ba vòng train và gần baseline 0,909. Thêm 15 ảnh cuối đi kèm mức giảm precision từ 0,863 xuống 0,829 và recall từ 0,880 xuống 0,870.

- **Car.** AP50 khá ổn định từ baseline đến vòng 1 (0,944 → 0,951 → 0,954), rồi giảm còn 0,927 ở vòng 2. Đây vẫn là lớp đạt AP50 cao nhất ở vòng cuối.
- **Truck.** AP50 giảm mạnh nhất sau vòng đầu (0,915 → 0,567), hồi phục lên 0,815 ở vòng 1 rồi đạt 0,807 ở vòng cuối. Đây là lớp kém nhất ở vòng cuối. Bộ test chỉ có 11 truck. Vòng 2 phát hiện đúng 9 nhưng có thêm 6 dự đoán truck sai tại ngưỡng tin cậy 0,25. Nhầm kiểu xe là một nguyên nhân có thể kiểm tra qua ảnh cụ thể bên dưới.
- **Pedestrian.** AP50 tăng nhiều nhất khi so vòng cuối với baseline (0,867 → 0,906), đạt đỉnh 0,936 ở vòng 1. Ở ngưỡng tin cậy 0,25, vòng cuối tìm đúng 7/12 người và có 0 dự đoán người thừa. AP50 còn xét các dự đoán có độ tin cậy thấp hơn, nên cần đọc cả recall khi đánh giá khả năng tìm người.

**Một ca bỏ sót.** Trong `d19_253.jpg`, nhãn người ở phía bên kia nút giao có box từ khoảng (259, 147) đến (265, 164). Model vòng 2 không có dự đoán pedestrian khớp box này ở ngưỡng 0,25. Người chỉ rộng khoảng 6 px và cao 17 px, sát ngưỡng gán nhãn. Kích thước nhỏ và những người đứng gần có thể khiến model khó tách riêng.

**Một ca nhận nhầm.** Trong `d19_266.jpg`, model dự đoán truck với độ tin cậy 0,493 ở vị trí xe đỗ sát vỉa hè bên phải. Box này chồng lên nhãn car với IoU khoảng 0,65. Ảnh cho thấy cửa sau xe đang mở, có người và hành lý bên cạnh. Hình dáng đuôi xe và vùng dự đoán rộng hơn thân xe có thể góp phần gây nhầm lớp.

Hai ví dụ được đối chiếu từ ảnh gốc, `labels/test.xml` và `results/round2/test_predictions.csv`.

## 5. Giới hạn

Bộ test chỉ có 30 ảnh từ ba đoạn ghi. Các ảnh cùng đoạn có thể lặp lại bối cảnh, còn một người bị bỏ sót đã làm recall của lớp pedestrian thay đổi 1/12, tức khoảng 8,3 điểm phần trăm. Bộ test cũng bắt đầu từ gợi ý của một model YOLO. Dù đã rà thủ công, một vật mà cả model lẫn người duyệt cùng bỏ sót vẫn có thể làm phép đo thiên lệch. Vì vậy, mức chênh giữa các vòng chỉ mô tả kết quả trên bộ test này.

Bài dừng sau vòng 2 với 50 ảnh train, hoàn thành hai vòng chọn ảnh theo yêu cầu. Model nộp là weight vòng 2. Nếu có thêm hai giờ, một hướng kiểm tra là gán một lô ngẫu nhiên có cùng ngân sách với lô active learning, train cùng cấu hình và so sánh trên bộ test đã chốt. Đối chứng đó sẽ giúp phân biệt lợi ích của cách chọn ảnh với lợi ích của việc có thêm nhãn.
