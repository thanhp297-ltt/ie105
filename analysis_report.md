# Báo cáo Phân tích Repository `ie105_hybrid_CNN_LSTM`

## 1. Phân tích chi tiết kiến trúc của Repository

Repository này triển khai các mô hình Deep Learning (CNN, LSTM, Stacked Autoencoder) để phát hiện mã độc trên Android. Điểm cốt lõi là phương pháp **Pseudo-dynamic analysis** (phân tích giả động) đối với chuỗi lệnh gọi API hệ thống (System API Call sequences).

### Quy trình hoạt động (Pipeline)
1. **Trích xuất đặc trưng (`extract_all_features_compressed.py`)**: 
   - Sử dụng thư viện `androguard` để dịch ngược file APK/DEX.
   - Tìm kiếm và trích xuất các lệnh gọi API hệ thống (External API).
   - Duyệt ngẫu nhiên đồ thị luồng điều khiển (Control Flow Graph) để tạo ra các chuỗi lệnh gọi API giả lập quá trình thực thi thực tế.
   - Đầu ra: Lưu trữ mỗi ứng dụng dưới dạng ma trận kích thước `50x50` (50 chuỗi, mỗi chuỗi chứa tối đa 50 lệnh gọi) đã được mã hóa bằng các con số nguyên thông qua `common_dict_300.save`.

2. **Quản lý Dữ liệu (`data_reader.py` & `uncompress.py`)**:
   - `data_reader.py`: Tải toàn bộ các file `.save` (pickle) của đặc trưng nén vào bộ nhớ RAM (`np.asarray`).
   - `uncompress.py`: Chuyển đổi các số nguyên trong ma trận đặc trưng thành biểu diễn **One-hot Encoding**. Với từ điển API lên tới ~86,796 từ (như thấy trong `lstm.py`), một số nguyên được bung thành một vector có chiều dài 86,796.

3. **Mô hình Huấn luyện**:
   - **LSTM (`lstm.py`)**: Nhận đầu vào với kích thước `[batch_size, 50, 86796]`. Sử dụng kiến trúc `MultiRNNCell` với 2 lớp LSTM (256 units), sau đó qua Fully Connected layer để phân loại (Malware vs Benign).
   - **CNN (`cnn2.py`, `cnn3.py`)**: Các biến thể mạng tích chập 2D lấy đầu vào là ma trận đặc trưng.
   - **Autoencoder + CNN (`ae_cnn.py`, `ae.py`)**: Sử dụng Stacked Autoencoder để giảm chiều dữ liệu trước, sau đó đưa qua CNN để tối ưu thời gian và tăng độ chính xác.

---

## 2. Cách huấn luyện model với 11,000 samples từ Drebin và AndroZoo

Để chạy quy trình với 11,000 mẫu (5,500 Drebin + 5,500 AndroZoo), bạn cần thực hiện theo các bước sau:

### Bước 1: Chuẩn bị dữ liệu và thư mục
- Tạo thư mục `Dataset/Drebin` chứa 5,500 file APK mã độc và `Dataset/AndroZoo` chứa 5,500 file APK sạch.

### Bước 2: Tạo từ điển API mới (Tùy chọn nhưng khuyến nghị)
- Nên chạy lại `generate_dict.py` trên tập 11,000 mẫu để thu thập đủ các API xuất hiện trong dữ liệu mới. Lấy ra file `.save` mới (ví dụ: `my_dict.save`).

### Bước 3: Cập nhật file trích xuất đặc trưng (`extract_all_features_compressed.py`)
- Sửa `path_list = ["Dataset/AndroZoo", "Dataset/Drebin"]`.
- Sửa đường dẫn tải dictionary thành `cPickle.load(open("my_dict.save", "rb"))`.
- Loại bỏ điều kiện dừng cứng (`if count == 34: break`).
- Đổi output folder từ `acf2` sang `all_compressed_features` để lưu file pickle.

### Bước 4: Chạy trích xuất đặc trưng
- Chạy `python extract_all_features_compressed.py`. Lưu ý: quá trình này sẽ mất **rất nhiều thời gian** vì androguard phải phân tích 11,000 APK.

### Bước 5: Cập nhật Data Reader và Train
- Không nên dùng `data_reader.py` hiện tại vì nó sẽ gây tràn RAM (OOM - Out of Memory) khi tải 11,000 file. (Xem giải pháp khắc phục ở phần 3).

---

## 3. Thời gian train quá lâu (và lỗi tràn RAM): Nguyên nhân và Cách khắc phục

Với 11,000 samples, thiết kế hiện tại của repo sẽ gặp 2 rào cản lớn:
1. **Lỗi tràn RAM do One-hot encoding và Data Reader**: Từ điển kích thước `86,796`. Một app sau khi `uncompress` có kích thước: $50 \times 86796 \times 4 \text{ bytes} \approx 17.3 \text{ MB}$. Với 11,000 apps, cần tới **~190 GB RAM** chỉ để nạp dữ liệu.
2. **Tốc độ trích xuất đặc trưng bằng Androguard quá chậm**: Androguard phải load file DEX, build CFG cho từng method của 11k ứng dụng.

### 🔥 CÁC GIẢI PHÁP KHẮC PHỤC:

#### 1. Sử dụng Keras/TensorFlow `Embedding Layer` thay thế cho `One-Hot Encoding` (Quan trọng nhất)
- **Vấn đề**: File `uncompress.py` chuyển đổi index sang array lớn `86796` chiều làm phình to kích thước và chậm ma trận tính toán.
- **Giải pháp**: Xoá bỏ hàm `uncompress()`. Truyền trực tiếp mảng số nguyên (chứa các index API) vào mô hình. Trong `lstm.py`, thêm `tf.keras.layers.Embedding(input_dim=86796, output_dim=128)` làm layer đầu tiên. Điều này giúp tính toán cực nhanh trên GPU và tiết kiệm 99% RAM.

#### 2. Dùng Data Generator (Đọc dữ liệu theo lô - Batch)
- **Vấn đề**: `data_reader.py` đang dùng vòng lặp lưu `X.append(...)` toàn bộ 11,000 file vào mảng.
- **Giải pháp**: Viết lại cơ chế Data Loader sử dụng `tf.data.Dataset.from_generator` hoặc Python `yield`. Mỗi step (batch), chỉ nạp 32 hoặc 64 file `.save` từ ổ cứng lên RAM, train xong thì hủy, rồi load batch mới.

#### 3. Giảm kích thước Từ điển (Vocabulary Size)
- **Giải pháp**: Khi tạo dictionary (`generate_dict.py`), hãy thống kê tần suất các API. Chỉ giữ lại **top 5,000 - 10,000 API phổ biến nhất**, các API hiếm gặp gán về `0` (Unknown). Điều này giúp mô hình giảm nhiễu và train nhanh hơn đáng kể.

#### 4. Đẩy nhanh tốc độ trích xuất đặc trưng bằng Multiprocessing
- Trong `extract_all_features_compressed.py`, Androguard chạy tuần tự trên 1 CPU core. 
- **Giải pháp**: Sử dụng thư viện `multiprocessing.Pool` của Python để phân bổ việc trích xuất APK ra 8 hoặc 16 cores của CPU. Sẽ tiết kiệm được rất nhiều ngày chạy mã.

#### 5. Cấu trúc lại file `.save`
- Thay vì lưu 11,000 file `.save` rời rạc bằng `cPickle`, hãy gom chúng lại và lưu thành 1 hoặc một vài file `NumPy (.npy)` nén, hoặc lưu dạng `HDF5 (.h5)`. Tốc độ đọc từ ổ cứng của `HDF5/Numpy` nhanh gấp hàng trăm lần so với vòng lặp đọc file Pickle.
