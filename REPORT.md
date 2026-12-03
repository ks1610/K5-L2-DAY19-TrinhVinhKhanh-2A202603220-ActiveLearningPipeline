# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (COCO), imgsz 640, 50 epoch, freeze 23, AdamW lr0 0.001, seed train 19.
- **Số ảnh test và số box theo từng lớp:** 30 ảnh; car 82, truck 8, pedestrian 8 (từ `labels/test.xml`).
- **Cách chọn 20 ảnh vòng 0 và lý do:** Dùng `init --seed 42`, trải đều các đoạn ghi. 
- **Quy ước tự thêm khi gán nhãn:** N/A



## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.685 | 0.796 | 0.796 | 0.796 | 0.908 | 0.344 | 0.802 |
| round0 | 20 | 0.770 | 0.785 | 0.857 | 0.820 | 0.914 | 0.651 | 0.745 |
| round1 | 35 | 0.794 | 0.872 | 0.837 | 0.854 | 0.919 | 0.654 | 0.807 |
| round2 | 50 | 0.775 | 0.833 | 0.867 | 0.850 | 0.918 | 0.606 | 0.802 |

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test.


## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round0 | 20 / 20 | N/A (gán từ đầu, không có pre-label) | N/A (ảnh do `init --seed 42` chọn theo đoạn ghi, không dựa trên độ bất định) |
| round1 | 15 / 15 | 60 / 2 / 1 / 3 / 10 | d19_093 (0,778; 9 box ở conf 0,05), d19_172 (0,769; 9 box), d19_113 (0,648; 6 box), d19_129 (0,644; 11 box). Thêm 2 ảnh không có box: d19_048, d19_061 (0,500).|
| round2 | 15 / 15 | 39 / 1 / 0 / 1 / 3 | d19_206 (0,521; 5 box), d19_131 (0,418; 4 box), d19_143 (0,399; 6 box), d19_101 (0,343; 5 box). Thêm 2 ảnh không có box: d19_092, d19_110 (0,500).|


## 4. Phân tích

- **So sánh với baseline:** mAP50 tăng từ 0,685 lên 0,794 ở round1 (+0,109), rồi giảm nhẹ còn 0,775 ở round2. Round2 vẫn cao hơn baseline 0,090. Round0 đã tăng so với baseline (0,770), nên việc gán thêm 20 ảnh tự chọn đã có tác dụng.
- **Theo lớp:**
  - `truck` cải thiện nhiều nhất: AP50 từ 0,344 (baseline) lên 0,651 (round0) và 0,654 (round1). Round2 giảm còn 0,606.
  - `car` ổn định ở mức 0,91–0,92 qua các vòng, vì lớp này có nhiều mẫu nhất (82 box trong test).
  - `pedestrian` thấp hơn baseline ở round0 (0,745 so với 0,802), tăng ở round1 (0,807) rồi giữ ở round2 (0,802). Lớp này có ít box trong test (8), nên AP50 dao động mạnh.
- **Lỗi theo ID ảnh** (đối chiếu từ `test_predictions.csv`):
  - *Nhận nhầm, trùng box:* `d19_267`, round0 có hai box `truck` chồng lên nhau (conf 0,400 và 0,390). Round1 và round2 chỉ còn một box. Giả thuyết: model round0 tách một xe thành hai box, và NMS chỉ loại trùng trong cùng một lớp nên giữ cả hai.
  - *Nhầm lớp:* `d19_184`, round0 cho cùng một vùng pickup vừa `car` (0,487) vừa `truck` (0,473). Round1 và round2 chỉ còn `car` (0,862 và 0,898). Giả thuyết: thùng pickup giống thùng xe tải, trong khi guideline xếp pickup là `car`.
  - *Nhận nhầm, conf thấp:* `d19_024`, round0 có `pedestrian` conf 0,250 ở mép trái ảnh, nơi trên preview không thấy người rõ ràng. Giả thuyết: vật tối ở nền bị nhận nhầm, và với ngưỡng 0,3 đề xuất trong extension box này sẽ bị loại.


## 5. Giới hạn

- Bộ test chỉ 30 ảnh từ ba đoạn ghi, và `truck` chỉ có 8 box, nên một box sai làm AP50 của lớp này thay đổi lớn. Kết quả nên được diễn giải thận trọng, nhất là khác biệt giữa round1 và round2.
- Tôi chạy 3 round bắt đầu từ round 0 đến round2, vì đã hoàn thành đầy đủ quy trình 2 vòng active learning cốt lõi, cả 3 lớp đều vượt rõ rệ. 
- Nếu có thêm 2 giờ, tôi sẽ:
1. Bổ sung chiến lược chọn mẫu có trọng số cho lớp hiếm (`truck`, `pedestrian`) vì điểm bất định hiện tại vẫn bị chi phối bởi các khung hình nhiều `car` (chỉ thêm được tổng cộng 3 box `truck` và 3 box `pedestrian` trong suốt cả 2 vòng active learning).
2. Tập trung tìm thêm các tình huống biên gây lỗi chính đã phát hiện (pickup gắn giá sắt, xe nhỏ 16–25 px và người đi bộ mặc đồ tối bị che một phần), đồng thời tách một tập validation nhỏ từ `pool` (không đụng bộ test) nếu muốn thử nghiệm mở khóa thêm tầng (`freeze` thấp hơn) hoặc tăng độ phân giải đầu vào cho vật nhỏ.