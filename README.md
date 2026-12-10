# Dump Register Values of Android Apps

![Lộ trình: Khảo sát công cụ, đối chiếu ELF và quan sát Android JNI](assets/workflow.svg)

Repo này ghi lại cách nhóm tìm hiểu mã native và đọc giá trị thanh ghi trên Android x86-64.
Bài toán bắt đầu từ một thao tác quen thuộc trên ứng dụng: khi nhấn nút hoặc nhập dữ liệu,
hàm native nào được gọi, và các thanh ghi lúc đó cho biết điều gì?

Nhóm dùng JADX để lần theo phần Java/Kotlin, Radare2 để đọc mã máy, Ghidra để đối chiếu
và Frida để quan sát khi ứng dụng chạy. Tài liệu đi theo chính luồng làm việc đó.

> **Tiến độ:** Đã có tài liệu nền và phiếu ghi nhận thực nghiệm. Repo chưa có kết quả
> đối chiếu Radare2 - Ghidra hay log chạy Android. Các phiếu trong `evidence/` vẫn là mẫu trống.

## Nên đọc từ đâu?

| Thứ tự | Tài liệu | Nội dung chính |
| --- | --- | --- |
| 1 | [Khảo sát công cụ](docs/survey.md) | Vai trò của từng công cụ khi đọc DEX, mã native và trạng thái lúc chạy. |
| 2 | [Cơ sở nghiên cứu](docs/research.md) | Vì sao kết quả nhận diện hàm tự động vẫn cần được kiểm tra lại. |
| 3 | [Radare2 và ABI x86-64](docs/radare2-and-abi.md) | Các lệnh thường dùng, cách phân biệt địa chỉ và đọc thanh ghi JNI. |
| 4 | [Đối chiếu và nghiệm thu](docs/validation.md) | Cách so hai công cụ trên cùng ELF và xác minh kết quả Android. |

## Phần thực hành

| Phần | Cần làm rõ điều gì? | Minh chứng cần có |
| --- | --- | --- |
| ELF nhập môn | Radare2 và Ghidra tìm cùng một hàm và một vị trí gọi ra sao? | SHA-256, phiên bản và cấu hình công cụ, kết quả hai bên, mốc tham chiếu từ cùng bản build. |
| Android 0x8 | Java truyền những gì vào hàm JNI? | Chữ ký hàm, ảnh chụp trạng thái thanh ghi tại điểm vào và diễn giải từng tham số. |
| Android 0x9 | Giá trị trả về quan sát được có khớp với dự đoán từ assembly? | Dự đoán trước khi đo, vị trí đo, trạng thái thanh ghi và giá trị đã diễn giải theo đúng kiểu dữ liệu. |

Hai ca Android được kiểm tra riêng. Mỗi ca cần ít nhất **1 lượt đối chứng và 2 lượt thực nghiệm**.
Nhóm chỉ ghi `PASS` khi đã có log thô và một thành viên khác tự chạy lại thành công.
Các số liệu dẫn từ bài báo được ghi riêng trong phần nghiên cứu.

## Bắt đầu thực hành

1. Chọn một ELF tự viết và điền [phiếu đối chiếu ELF](evidence/elf-comparison.md).
2. Tạo hai bản của [phiếu ghi nhận Android](evidence/android-run.md), một bản cho 0x8 và một bản cho 0x9.
3. Lưu minh chứng theo [quy ước của nhóm](evidence/README.md), rồi bổ sung kết quả có thể kiểm tra lại.

```text
README.md             Giới thiệu, mục lục và tiến độ
assets/workflow.svg   Sơ đồ lộ trình
docs/                 Khảo sát, nghiên cứu, Radare2, ABI và nghiệm thu
evidence/             Phiếu đối chiếu ELF và phiếu ghi nhận Android
```

Phần thực hành dùng mẫu tự viết hoặc mẫu lab được phép sử dụng trong môi trường kiểm soát.
APK, binary, log gốc và dữ liệu cá nhân được lưu nội bộ theo quy ước minh chứng.
