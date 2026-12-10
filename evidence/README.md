# Lưu minh chứng thực nghiệm

Thư mục này có hai phiếu trống để nhóm ghi lại quá trình thực hành.
Khi bắt đầu, tạo một bản riêng cho từng mẫu ELF hoặc ca Android và giữ nguyên phiếu gốc để dùng lại.

| Phiếu | Khi nào dùng? |
| --- | --- |
| [Đối chiếu ELF](elf-comparison.md) | So cùng một hàm và một vị trí gọi trong Radare2 và Ghidra trên cùng binary. |
| [Ghi nhận Android](android-run.md) | Ghi riêng từng ca 0x8 hoặc 0x9, gồm lượt đối chứng, hai lượt thực nghiệm và lượt tái hiện độc lập. |

## Cách ghi để người khác kiểm tra lại

Ghi SHA-256 của mẫu và phiên bản công cụ ngay từ đầu.
Mỗi lượt chạy có một `run_id` riêng, liên kết với mã log thô và phần diễn giải trong phiếu.
Nếu chưa chạy hoặc chưa đủ bằng chứng, ghi rõ trạng thái và phần còn thiếu.

APK, binary và log gốc được giữ ở nơi lưu nội bộ mà nhóm đã thống nhất.
Trong bản công khai, dùng mã minh chứng để tra cứu; tránh ghi đường dẫn nội bộ hoặc liên kết chứa token.
Chỉ commit phần tóm tắt đã được kiểm tra quyền chia sẻ và loại dữ liệu cá nhân.

Chỉ ghi `PASS` sau khi có log thô và một thành viên khác tự chạy lại thành công.
Xem [quy trình nghiệm thu](../docs/validation.md) trước khi kết luận.

[Mục lục](../README.md)
