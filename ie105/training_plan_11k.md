# Kế Hoạch Huấn Luyện Mô Hình (Training Plan) cho 11,000 Mẫu Dữ Liệu

Kế hoạch này cung cấp từng bước chi tiết (từ xử lý dữ liệu đến lúc bắt đầu huấn luyện) để bạn có thể áp dụng thành công mô hình `ie105_hybrid_CNN_LSTM` với tập dữ liệu lớn bao gồm 11,000 file APK (Drebin và AndroZoo) mà không gặp lỗi tràn bộ nhớ (Out of Memory) hoặc thời gian xử lý quá lâu.

---

## Bước 1: Chuẩn bị Thư Mục Dữ Liệu (Data Preparation)

Đầu tiên, bạn cần sắp xếp các file APK của mình vào đúng cấu trúc thư mục để mã nguồn dễ dàng đọc được.

1. Tại thư mục gốc `ie105_hybrid_CNN_LSTM`, tạo thư mục `Dataset`.
2. Bên trong `Dataset`, tạo 2 thư mục con:
   - `Dataset/Drebin`: chứa 5,500 file APK mã độc (Malware).
   - `Dataset/AndroZoo`: chứa 5,500 file APK sạch (Benign).

> [!WARNING]
> Đảm bảo đường dẫn file không chứa ký tự tiếng Việt có dấu hoặc khoảng trắng quá dài để tránh lỗi khi thư viện `androguard` đọc file.

---

## Bước 2: Tạo Từ Điển API Mới (Generate Dictionary)

Bỏ qua file `common_dict_300.save` cũ đi kèm với repo vì nó có thể không bao hàm đủ các hàm API mới trong 11,000 ứng dụng của bạn.

1. Mở file `generate_dict.py`.
2. Cập nhật biến `path_list = ["Dataset/Drebin", "Dataset/AndroZoo"]`.
3. Chạy lệnh:
   ```bash
   python generate_dict.py
   ```
   **Lưu ý:** Quá trình này sẽ sinh ra file `common_dict_300.save` mới (hoặc bạn đổi tên thành `my_dict.save`). Để tránh tình trạng chiều dài từ điển quá lớn (vd: 86,796), script cần được bổ sung bộ lọc chỉ lấy **top 10,000 API xuất hiện nhiều nhất**.

---

## Bước 3: Trích Xuất Đặc Trưng Tốc Độ Cao (Feature Extraction)

File `extract_all_features_compressed.py` gốc chạy tuần tự, sẽ mất hàng tuần để xử lý 11k APK. Chúng ta sẽ thay đổi nó để chạy đa luồng (Multiprocessing).

1. Thay đổi kiến trúc file `extract_all_features_compressed.py` (như Kế hoạch triển khai đã trình bày trước đó):
   - Gom hàm trích xuất của 1 APK thành hàm `worker`.
   - Sử dụng `multiprocessing.Pool` để xử lý song song nhiều APK dựa trên số nhân CPU bạn có.
2. Thiết lập thư mục output: Tạo thư mục rỗng `all_compressed_features` để script lưu kết quả (các file `.save` đặc trưng của mỗi APK có kích thước 50x50).
3. Chạy lệnh để trích xuất đặc trưng (dự kiến hoàn thành trong vài giờ tới 1 ngày tùy sức mạnh CPU):
   ```bash
   python extract_all_features_compressed.py
   ```

---

## Bước 4: Viết lại Pipeline Đọc Dữ Liệu và Cập Nhật Mô Hình (Cực Kỳ Quan Trọng)

**Đây là bước quyết định để máy bạn không bị treo (tràn RAM).**

### 4.1 Cập nhật bộ đọc dữ liệu (`data_reader.py`)
Không được nạp toàn bộ 11,000 file vào RAM. Cần sửa đổi lại `data_reader.py` để sử dụng `generator` (ví dụ `yield` của Python).
- Khi model yêu cầu 1 mẻ (batch) gồm 32 ứng dụng, Generator mới tải 32 file `.save` từ ổ cứng, đưa vào model. Sau đó xóa khỏi RAM để tải mẻ 32 ứng dụng tiếp theo.

### 4.2 Xóa bỏ kỹ thuật "One-Hot Encoding" (`uncompress.py`)
Xóa bỏ hoàn toàn hàm biến đổi `uncompress()` vì hàm này cố ý bung 1 con số nguyên thành vector 86,796 số 0 và 1 (tốn cực kỳ nhiều RAM). 

### 4.3 Sử dụng `Embedding Layer` trong Mô Hình (`lstm.py` hoặc `cnn.py`)
Mở các file model (`lstm.py`, `cnn2.py`...) và thêm 1 lớp `tf.keras.layers.Embedding` vào ngay layer đầu tiên.
- Layer này sẽ nhận trực tiếp **ma trận số nguyên** kích thước 50x50 mà chúng ta đã lưu, và nội suy thành vector học sâu ở dạng dày đặc (Dense Vector) ngay bên trong GPU/CPU.
- Quá trình này nhanh hơn gấp hàng ngàn lần và không hao tốn RAM.

---

## Bước 5: Tiến Hành Huấn Luyện Mô Hình (Training)

Sau khi mã nguồn đã được tối ưu hóa ở Bước 4, bạn có thể bắt đầu huấn luyện.

1. Bạn có thể chọn file `lstm.py` (cho model chuỗi thời gian) hoặc `cnn2.py` (cho mạng CNN tích chập).
2. Kiểm tra lại tham số huấn luyện trong code (Hyperparameters):
   - `learning_rate = 0.001`
   - `batch_size = 32` hoặc `64` (không nên để bằng 2 như code gốc).
   - `num_epoch = 50` (Tăng lên từ 4 để model hội tụ với dữ liệu lớn).
3. Chạy lệnh:
   ```bash
   python lstm.py
   ```
   Hoặc:
   ```bash
   python cnn2.py
   ```

> [!TIP]
> Nên theo dõi Terminal để xem Loss giảm dần và Accuracy (độ chính xác) tăng dần. Các log của TensorBoard sẽ được lưu vào mục `logs4/` hoặc `cnn_logs_ae/`.

---

## Bước 6: Đánh Giá và Lưu Mô Hình (Evaluation)

1. Khi quá trình huấn luyện hoàn thành, trọng số (weights) của mô hình sẽ tự động lưu vào các file đuôi `.ckpt` (Checkpoint).
2. Sử dụng file checkpoint lưu ở epoch cuối cùng để kiểm thử (Testing) trên tập dữ liệu chưa từng thấy để kiểm chứng rằng mô hình phân loại được mã độc Drebin và phần mềm sạch AndroZoo với độ chính xác bao nhiêu phần trăm.
