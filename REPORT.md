# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603053
Link fork GitHub: https://github.com/sontung-aithucchien/K5-L2-Lab-Day18-NguyenSonTung-2A202603053-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Kaggle, GPU T4 x2.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Đối chiếu với nhãn sơ bộ, tập test giữ 142 box, xóa 1; tập train giữ 147 box, xóa 30; không có box nào được chỉnh hoặc thêm. Ở r045, r047 và r049, các box bị loại sát mép dưới kéo dài đến đáy ảnh, trùng vùng đầu xe/nắp capo của camera chứ không phải xe trong cảnh. Trường hợp khó là r060 và r077: phải phân biệt xe trên đường với vùng xe bị cắt ở mép ảnh và phần đầu xe tiền cảnh; cần xem ngữ cảnh toàn ảnh trước khi giữ box.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.0 | 58.8 | 37.3 | 74.8 |
| synth_only | 33.5 | 37.3 | 29.6 | 95.5 |

Baseline chỉ synthetic đạt AP50 95.5 trên ảnh mô phỏng nhưng 33.5 trên ảnh thật, tạo gap 62.0 điểm. Ảnh r028 là ví dụ khó: nhiều xe nhỏ và người đứng gần nhau bị bỏ sót; riêng synth_only bỏ sót 17 box ở ảnh này. Ảnh thật có góc nhìn camera xe, bóng đổ và vật thể chồng lấp; ảnh simulator có ánh sáng, kết cấu và bố cục cảnh khác nên điểm trên synth không đại diện cho ảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

`thu1` trộn 30 ảnh thật với 200 synthetic, không augmentation; giả thuyết thêm bối cảnh giúp tăng AP50 thật, kết quả 60.1 (+12.1 so với real_only). `thu2` giảm synthetic còn 100 để kiểm tra lượng ít hơn; AP50 là 59.2 (+11.2 so với real_only), thấp hơn thu1 0.9 điểm. Hai lượt dùng seed 0, không lọc điều kiện thời tiết. `thu3` dùng 150 synthetic và fliplr=0.5; AP50 đạt 59.1. `thu4` dùng 170 synthetic và mosaic=0.5; AP50 đạt 59.0. Ảnh `thu3_batch.jpg` và `thu4_batch.jpg` cho thấy box vẫn bám vật thể sau biến đổi; mosaic ghép nhiều cảnh làm một số đối tượng nhỏ hơn. Vì thu3 và thu4 đồng thời đổi số lượng synthetic lẫn augmentation, không thể tách riêng tác động của lật ngang hay mosaic. Lần sau nên cố định số ảnh rồi đổi riêng augmentation.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.0 | 58.8 | 37.3 | 50.0 | 78.0 | 74.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.5 | 37.3 | 29.6 | 24.6 | 83.3 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 60.1 | 64.0 | 56.3 | 50.7 | 81.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 59.2 | 63.9 | 54.6 | 51.4 | 77.7 | 100.0 |
| thu3 | 30+150+0 | 400 | 480 | 10 | 59.1 | 66.1 | 52.1 | 52.1 | 76.3 | 99.8 |
| thu4 | 30+170+0 | 400 | 480 | 10 | 59.0 | 66.7 | 51.3 | 52.1 | 78.7 | 99.7 |

Chọn `thu1` vì có AP50 ảnh thật cao nhất trong các lượt đã chạy: 60.1, tăng 12.1 điểm so với `real_only`; AP50 car tăng 5.2 và person tăng 19.0. Đây mới là kết quả chọn trên cùng 24 ảnh thật, một seed và một số lần thử hạn chế, nên có nguy cơ khớp quá mức với tập so sánh. Cần xác nhận cấu hình trên tập riêng của Coach trước khi kết luận tổng quát.
