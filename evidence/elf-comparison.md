# Phiếu đối chiếu ELF

Dùng phiếu này để so một hàm và một vị trí gọi trên cùng file ELF.
Phiếu hiện chưa có dữ liệu thực nghiệm.

| Thông tin | Giá trị |
| --- | --- |
| Trạng thái | Chưa chạy |
| Mã mẫu và SHA-256 | |
| Kiến trúc, cách build, mức tối ưu và trạng thái symbol | |
| Phiên bản và cấu hình Radare2 | |
| Mốc địa chỉ của Radare2 | |
| Phiên bản và cấu hình Ghidra | |
| Mốc địa chỉ của Ghidra | |
| Mã nguồn, symbol hoặc thông tin debug từ cùng bản build | |
| Hàm mục tiêu và lý do chọn | |

## Kết quả đối chiếu

| Mục cần so | Mốc tham chiếu | Radare2 | Ghidra | Sai khác và cách giải thích | Mã minh chứng |
| --- | --- | --- | --- | --- | --- |
| Điểm đầu hàm đã chọn | | | | | |
| Vị trí gọi hàm đã chọn | | | | | |

Quy địa chỉ về cùng mốc trước khi so sánh.
Ở vị trí gọi, kiểm tra listing để xác nhận đó là lệnh gọi đến hàm mục tiêu.
Lưu đầu ra hoặc ảnh liên quan bằng mã minh chứng đã thống nhất.

## Kết luận

| Nội dung | Ghi nhận |
| --- | --- |
| Phần đã khớp với mốc tham chiếu | |
| Sai khác hoặc bằng chứng còn thiếu | |
| Kết luận | Chưa xác minh |

Nếu hai công cụ đồng ý nhưng chưa có mốc tham chiếu để kiểm tra, ghi rõ giới hạn đó.

[Quy ước minh chứng](README.md) | [Quy trình đối chiếu](../docs/validation.md)
