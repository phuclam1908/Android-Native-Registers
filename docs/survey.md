# Khảo sát công cụ phân tích ứng dụng Android

Để đọc đúng giá trị thanh ghi, nhóm cần biết đoạn mã nào đang chạy và đang quan sát ở đâu.
Vì vậy, việc chọn công cụ bắt đầu từ luồng xử lý của ứng dụng, từ thao tác trên giao diện
đến lời gọi JNI và mã máy trong thư viện native.

## Ba phần cần theo dõi

| Phần | Cần tìm gì? | Công cụ sử dụng |
| --- | --- | --- |
| Java/Kotlin trong DEX | Thao tác nào gọi hàm `native`, tên thư viện và chữ ký hàm. | JADX |
| Mã native trong ELF `.so` | Hàm xử lý, nơi gọi hàm và các lệnh liên quan đến giá trị cần đo. | Radare2, đối chiếu bằng Ghidra |
| Tiến trình đang chạy | Thư viện đã được nạp ở đâu, thread nào thực thi và giá trị tại điểm đo. | Frida trên Android Emulator, kết nối thiết bị qua ADB |

Trong APK, thư viện dành cho bài thực hành này thường nằm ở `lib/x86_64/`.
Cần kiểm tra đúng ABI của cả thư viện lẫn môi trường chạy trước khi phân tích.
Xem [tài liệu ABI của Android](https://developer.android.com/ndk/guides/abis).

## JADX - lần từ giao diện đến JNI

JADX dịch ngược bytecode DEX thành mã Java để người đọc theo dõi luồng xử lý.
Trong đề tài này, nhóm dùng công cụ để tìm nơi xử lý sự kiện, lời gọi
`System.loadLibrary(...)` và khai báo hàm `native`.

Kết quả cần ghi lại gồm tên lớp, tên hàm, kiểu tham số, kiểu trả về và tên thư viện.
Những thông tin này giúp đối chiếu với hàm JNI trong `.so`.
Nếu thư viện dùng đăng ký động qua `RegisterNatives`, tên hàm native có thể không xuất hiện
dưới dạng export `Java_...`.

Mã dịch ngược là một cách diễn giải từ bytecode. Khi gặp đoạn không rõ hoặc dịch ngược lỗi,
nhóm cần kiểm tra thêm bytecode. JADX không thay thế công cụ đọc mã máy trong `.so`.

## Radare2 - đọc mã máy và tìm vị trí cần quan sát

Radare2 là công cụ chính của phần phân tích native. Giao diện dòng lệnh giúp nhóm lưu lại
các bước thao tác, từ kiểm tra ELF đến liệt kê hàm, đọc assembly và tìm tham chiếu chéo.
Nếu cần tự động hóa, có thể dùng `r2pipe`.

Các lệnh thường gặp gồm `iI`, `iS`, `iE`, `afl`, `pdf`, `VV` và `axt`.
Phần [Radare2 và ABI](radare2-and-abi.md) giải thích chúng theo từng tác vụ.

Điểm cần chú ý là danh sách hàm và xrefs phụ thuộc vào kết quả phân tích.
Một hàm bị bỏ sót có thể kéo theo việc bỏ sót nơi gọi. Vì vậy, nhóm đọc lại các lệnh liên quan
và đối chiếu bằng Ghidra trước khi kết luận.

## Ghidra - đối chiếu trên cùng ELF

Ghidra cung cấp giao diện đồ họa, cửa sổ listing, danh sách tham chiếu và decompiler tích hợp.
Mã giả C giúp hình dung logic xử lý; listing cho phép kiểm tra lại từng lệnh máy.

Nhóm dùng Ghidra để tìm lại đúng hàm và vị trí gọi đã chọn trong Radare2.
Hai công cụ phải đọc cùng một file ELF, xác nhận bằng SHA-256.
Khi so địa chỉ, cần ghi image base của từng công cụ và quy về cùng mốc.

Nếu hai bên cho kết quả khác nhau, nhóm lưu cả hai kết quả và kiểm tra nguyên nhân.
Nếu hai bên đồng ý, vẫn cần đối chiếu với mã nguồn hoặc thông tin từ cùng bản build.

## IDA Pro - tham khảo trong phần nghiên cứu

IDA Pro xuất hiện trong các bài báo mà nhóm sử dụng để tìm hiểu giới hạn của disassembly.
Repo này dùng kết quả công bố của các phiên bản được nêu trong [phần nghiên cứu](research.md).
Nhóm chọn Radare2 và Ghidra cho phần thực hành để các thành viên có thể cài đặt và chạy lại.

## Frida - ghi nhận trạng thái lúc chạy

Sau khi xác định hàm và điểm đo từ phân tích tĩnh, nhóm dùng Frida để quan sát thư viện
trong tiến trình Android. Mỗi lần đo cần ghi rõ module, địa chỉ nền, vị trí tương đối,
địa chỉ runtime, `PID`, `TID` và thời điểm lấy mẫu.

Ngữ cảnh CPU trong `this.context` và giá trị `retval` ở callback `onLeave` cần được ghi riêng.
Điểm vào hàm, điểm giữa hàm và thời điểm hàm trả về có ý nghĩa khác nhau khi đọc thanh ghi.
Tên API và các thanh ghi được cung cấp còn phụ thuộc vào phiên bản, kiến trúc và môi trường;
nhóm ghi lại phiên bản sử dụng và đối chiếu [Frida JavaScript API](https://frida.re/docs/javascript-api/).

## Vai trò của từng công cụ trong đề tài

| Công cụ | Đầu vào | Kết quả cần lưu | Giới hạn cần nhớ |
| --- | --- | --- | --- |
| JADX | APK hoặc DEX | Luồng thao tác, tên thư viện, chữ ký `native`. | Không đọc mã máy của `.so`. |
| Radare2 | ELF x86-64 | Listing, hàm, tham chiếu và vị trí đo. | Auto-analysis có thể bỏ sót hoặc nhận nhầm hàm. |
| Ghidra | Cùng ELF với Radare2 | Listing, mã giả C và tham chiếu để đối chiếu. | Mã giả và kiểu dữ liệu suy đoán vẫn cần kiểm tra. |
| IDA Pro | Bài báo và tài liệu được dẫn nguồn | Kết quả tham khảo theo phiên bản nghiên cứu. | Nhóm chưa thực nghiệm bằng IDA Pro. |
| Frida | Tiến trình Android trong bài lab | Trạng thái thanh ghi và thông tin của từng lượt đo. | Chọn sai điểm đo sẽ làm sai cách diễn giải. |

Chuỗi công cụ này cho phép nhóm nối ba câu hỏi: thao tác nào gọi JNI, hàm native làm gì,
và giá trị thực tế tại điểm quan sát có phù hợp với phân tích hay không.

[Mục lục](../README.md) | [Tiếp theo: Cơ sở nghiên cứu](research.md)
