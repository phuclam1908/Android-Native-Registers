# Phiếu ghi nhận Android

Tạo một bản riêng cho mỗi ca 0x8 hoặc 0x9. Phiếu này chưa có dữ liệu thực nghiệm.

| Thông tin | Giá trị |
| --- | --- |
| Ca thử | [0x8 hoặc 0x9] |
| Trạng thái | Chưa chạy |
| Mã APK và SHA-256 | |
| Tên thư viện và SHA-256 của ELF | |
| ABI, phiên bản Android và môi trường chạy | |
| Phiên bản công cụ và cấu hình sử dụng | |
| Lớp, hàm, chữ ký JNI và kiểu trả về | |
| Thao tác, đầu vào và mục tiêu quan sát | |
| Điểm đo dự kiến và thời điểm lấy mẫu trong hàm | |
| Dự đoán trước khi đo, nếu là ca 0x9 | |

## Các lượt chạy

| Run ID | Loại lượt | Thời điểm, thao tác, đầu vào và cửa sổ lấy mẫu | PID/TID | Module và base | File offset / RVA / địa chỉ runtime | Thanh ghi và diễn giải | Mã log thô |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | Đối chứng | | | | | | |
| | Thực nghiệm 1 | | | | | | |
| | Thực nghiệm 2 | | | | | | |

- **Ca 0x8:** Đối chiếu vai trò thanh ghi theo chữ ký. Với tham chiếu JNI, không yêu cầu địa chỉ bằng nhau giữa các lượt.
- **Ca 0x9:** So kết quả với dự đoán đã ghi. Lưu trạng thái CPU và `retval` thành các trường riêng nếu có.
- **Lượt đối chứng:** Nếu vẫn có sự kiện, ghi cách nhận biết tác vụ nền và phân biệt với thao tác mục tiêu.

## Tái hiện độc lập và kết luận

| Nội dung | Ghi nhận |
| --- | --- |
| Thành viên chạy lại | |
| Run ID và mã log của lượt chạy lại | |
| Các bước và kết quả đã đối chiếu | |
| Sai khác hoặc bằng chứng còn thiếu | |
| Kết luận | Chưa xác minh |

Người tái hiện cần tự chạy lại; đọc log có sẵn chưa được tính là tái hiện.
Chỉ đổi kết luận thành `PASS` sau khi có đủ log thô và lượt chạy lại độc lập.

[Quy ước minh chứng](README.md) | [Quy trình nghiệm thu](../docs/validation.md)
