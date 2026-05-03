# Kế hoạch Tối ưu Tốc độ Trích xuất Đặc trưng (11,000 APKs)

Mục tiêu: Tối ưu hóa file `extract_all_features_compressed.py` để xử lý tập dữ liệu 11,000 ứng dụng Android (Drebin & AndroZoo) trong thời gian dưới 1 ngày.

## User Review Required

> [!WARNING]
> Quá trình chạy đa luồng (multiprocessing) sẽ sử dụng 100% tài nguyên CPU của bạn (tất cả các nhân/luồng). Máy tính của bạn có thể sẽ bị chậm trong lúc script chạy. Bạn có muốn mình cấu hình script chừa lại 1-2 nhân CPU để bạn sử dụng cho các tác vụ khác không?

## Open Questions

> [!IMPORTANT]
> 1. Bạn đã có sẵn file `common_dict_300.save` (hoặc file từ điển tương đương) cho tập 11,000 APK chưa?
> 2. Bạn đã gom 5500 Drebin và 5500 AndroZoo vào 2 thư mục cụ thể nào chưa? (Ví dụ: `Dataset/Drebin` và `Dataset/AndroZoo`). Mình cần đường dẫn chính xác để đưa vào script.

## Proposed Changes

Giải pháp lõi là áp dụng **Multiprocessing** (đa luồng/đa tiến trình) kết hợp với cơ chế **Timeout** (giới hạn thời gian) để tránh trường hợp `androguard` bị treo khi gặp APK bị lỗi hoặc obfuscate quá phức tạp.

### ie105_hybrid_CNN_LSTM

#### [MODIFY] [extract_all_features_compressed.py](file:///c:/Users/Administrator/Documents/UIT%20-%20n%C4%83m%202/H%E1%BB%8Dc%20k%E1%BB%B3%202/IE105%20-%20Nh%E1%BA%ADp%20m%C3%B4n%20b%E1%BA%A3o%20%C4%91%E1%BA%A3m%20v%C3%A0%20an%20ninh%20th%C3%B4ng%20tin/ie105_hybrid_CNN_LSTM/ie105_hybrid_CNN_LSTM/extract_all_features_compressed.py)

1. **Đưa vòng lặp xử lý 1 APK thành hàm riêng (`process_single_apk`)**:
   Hàm này sẽ nhận đường dẫn của 1 APK, phân tích, trích xuất đặc trưng và lưu ra file `.save`.
2. **Sử dụng `multiprocessing.Pool`**:
   Script sẽ gom đường dẫn của toàn bộ 11,000 APK thành một danh sách (list). Sau đó, dùng `Pool` chia đều công việc này cho toàn bộ nhân CPU của máy. Thay vì chạy 1 APK mất 30s thì máy bạn (nếu có 8 nhân) sẽ xử lý song song 8 APK cùng lúc.
3. **Thêm cơ chế Bỏ qua lỗi / Timeout**:
   Androguard thỉnh thoảng sẽ bị "kẹt" ở một file mã độc quá phức tạp, làm treo toàn bộ script. Chúng ta sẽ đặt thời gian tối đa để xử lý 1 file (ví dụ: 60 giây). Nếu quá 60s mà chưa xong, file đó sẽ bị skip.

## Verification Plan

### Automated Tests
- Chạy script trên một thư mục chứa khoảng 10 file APK (mix Drebin và AndroZoo) để đo lường tốc độ chạy song song và xác nhận file `.save` sinh ra chính xác.

### Manual Verification
- Xác minh tài nguyên CPU sử dụng bằng Task Manager (trên Windows) để đảm bảo tất cả các core đều hoạt động khi trích xuất.
- Đếm số lượng file sinh ra trong thư mục output sau khi quá trình test kết thúc.
