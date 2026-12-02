# Báo cáo Day 18

Mã số: 2A202603035

Link fork GitHub: https://github.com/JakeNguyen99/K5-L2-DAY18-NguyenVietQuan-2A202603035-DomainGapAugmentation

Nơi train và thiết bị: Google Colab, GPU (device 0 theo kết quả train).

## 1. Dữ liệu và rà nhãn

Lệnh `labels` ghi nhận tập test có 104 car và 29 person: giữ nguyên 132 box, chỉnh 1, thêm 0, xóa 10. Các ảnh có thay đổi gồm r028 (1 chỉnh, 2 xóa) và r011 (2 xóa). Tập train có 138 car và 13 person: giữ 148, chỉnh 0, thêm 3, xóa 29; r053 và r058 có box thêm hoặc xóa. Lỗi thường gặp là box bị gán vào mui xe của xe được lắp camera (xuất hiện ở trong hình r069 và r067).

## 2. Baseline và domain gap

Domain gap (điểm AP50): 64.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 46.2 | 61.7 | 30.6 | 75.0 |
| synth_only | 31.2 | 39.4 | 23.0 | 95.5 |

Baseline synth_only đạt AP50 95.5 trên ảnh mô phỏng nhưng 31.2 trên ảnh thật, tạo chênh lệch 64.3 điểm và cho thấy mô hình chưa chuyển tốt từ synthetic sang real. Ở ngưỡng confidence 0.25, ảnh r028.jpg có 15 vật thể thật bị bỏ sót và r020.jpg có 10. Trong ảnh r028.jpg, mô hình bỏ sót nhiều xe ở xa và người đi bộ giữa cảnh đông; xe lớn ở mép ảnh cũng bị cắt một phần. Điều này minh họa việc mô hình train chỉ bằng synthetic chưa nhận diện tốt các vật thể nhỏ, che khuất trong ảnh thật.

## 3. Quá trình thử nghiệm

Lượt thu1 giả thuyết thêm 200 ảnh synthetic sẽ giúp mô hình nhận diện bối cảnh đa dạng hơn. Cấu hình dùng 30 ảnh thật và 200 ảnh synthetic lấy từ toàn bộ tập bằng seed 0, không lọc ảnh, không augmentation; AP50 thật đạt 52.4 và AP50 synth 99.8. Lượt mix_100 giảm synthetic còn 100, vẫn không augmentation, và AP50 thật tăng lên 56.6 (+4.2 so với thu1). Lượt hsv_100 giữ 100 ảnh, thêm hsv_v 0.2; AP50 thật là 53.7 (-2.9 so với mix_100). Lượt mosaic_100 thêm mosaic 0.5 trên cấu hình hsv_100; AP50 thật là 57.0 (+3.3 so với hsv_100), cao nhất trong các lượt đã chạy. Cả bốn lượt dùng 400 iterations, imgsz 480, freeze 10, seed 0 và không lọc ảnh synthetic. HSV thay đổi màu/độ sáng nhưng không đổi vị trí box. Mosaic ghép và cắt các cảnh, nên tôi kiểm tra box ở mép ảnh để chắc chúng vẫn bám phần vật thể nhìn thấy. Mosaic_100 đạt AP50 cao nhất, nhưng precision thấp hơn mix_100; tôi đối chiếu ảnh misses trước khi chốt cấu hình.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 46.2 | 61.7 | 30.6 | 52.6 | 72.9 | 75.0 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.2 | 39.4 | 23.0 | 24.8 | 78.6 | 95.5 |
| mosaic_100 | 30+100+0 | 400 | 480 | 10 | 57.0 | 69.7 | 44.4 | 52.6 | 75.3 | 99.8 |
| mix_100 | 30+100+0 | 400 | 480 | 10 | 56.6 | 68.9 | 44.3 | 57.1 | 79.2 | 100.0 |
| hsv_100 | 30+100+0 | 400 | 480 | 10 | 53.7 | 70.1 | 37.3 | 53.4 | 78.9 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 52.4 | 71.0 | 33.8 | 54.1 | 79.1 | 99.8 |

Theo AP50 thật trên 24 ảnh đánh giá, mosaic_100 hiện tốt nhất với 57.0, tăng 10.8 điểm so với real_only. Tuy nhiên precision của mosaic_100 là 75.3, thấp hơn mix_100 ở 79.2, nên cần đối chiếu ảnh misses để cân nhắc dự đoán thừa. Việc chọn cấu hình dựa trên cùng 24 ảnh thật dùng để so nhiều lượt có thể dẫn đến overfitting tập đánh giá nhỏ; kết quả không chứng minh tổng quát hóa. Tập chấm riêng của Coach chưa có trong dữ liệu này.

