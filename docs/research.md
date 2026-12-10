# Vì sao cần kiểm tra lại kết quả phân tích tự động?

Khi mở một ELF, công cụ có thể tự tìm hàm và tạo danh sách tham chiếu.
Nhóm dùng kết quả đó để chọn chỗ bắt đầu đọc, rồi kiểm tra lại bằng mã máy,
thông tin của mẫu và quan sát lúc chạy. Hai nghiên cứu dưới đây giải thích lý do cần làm như vậy.

Các số liệu trong phần này thuộc về tập mẫu, phiên bản và cấu hình của từng bài báo.
Chúng không phải kết quả thực nghiệm của nhóm hay đánh giá các phiên bản công cụ hiện nay.

## Pang và cộng sự - vai trò của heuristic

Bài *SoK: All You Ever Wanted to Know About x86/x64 Binary Disassembly But Were Afraid to Ask*
có bản arXiv năm 2020 và được công bố tại IEEE S&P 2021.
Nghiên cứu đánh giá 3.788 binary x86/x64, gồm 3.328 ELF Linux và 460 PE Windows,
với 9 công cụ mã nguồn mở và 2 công cụ thương mại.
Các phiên bản liên quan trực tiếp đến đề tài là Radare2 4.4.0, Ghidra 9.0.4 và IDA Pro 7.4.
Nguồn: [Pang và cộng sự](https://arxiv.org/pdf/2007.14266), mục IV và Bảng X.

Heuristic là những quy tắc suy đoán dựa trên mẫu thường gặp, chẳng hạn mẫu lệnh ở đầu hàm.
Chúng giúp công cụ tìm thêm mã, nhưng cũng có thể nhận nhầm hoặc bỏ sót khi cách biên dịch thay đổi.

### Nhận diện điểm đầu hàm trên tập ELF Linux đã strip

Bảng sau giữ số liệu trung bình ở Bảng X. Mỗi ô là **precision / recall**, đơn vị %:

| Mức tối ưu | Radare2 4.4.0 | Ghidra 9.0.4 | Ghidra-NE | IDA Pro 7.4 |
| --- | --- | --- | --- | --- |
| `O0` | 98,71 / 97,01 | 99,94 / 99,66 | 99,92 / 97,29 | 99,47 / 92,64 |
| `O2` | 97,39 / 51,90 | 97,25 / 87,92 | 99,40 / 48,46 | 98,50 / 71,50 |
| `O3` | 97,12 / 49,66 | 96,48 / 87,59 | 99,30 / 47,52 | 98,43 / 72,49 |
| `Os` | 98,39 / 71,86 | 99,22 / 88,90 | 98,85 / 69,97 | 98,35 / 81,97 |
| `Ofast` | 97,52 / 51,44 | 95,90 / 88,31 | 98,32 / 49,23 | 98,40 / 78,05 |

- **Precision:** Trong các điểm công cụ nhận là đầu hàm, bao nhiêu điểm là đúng?
- **Recall:** Trong các điểm đầu hàm thực tế, công cụ tìm được bao nhiêu?

`Ghidra-NE` là cấu hình tắt việc dùng thông tin exception/unwind trong `.eh_frame`.
Đây là số đo nhận diện điểm đầu hàm, không phải tỷ lệ giải mã đúng lệnh hay khôi phục xrefs.

## Andriesse và cộng sự - khó khăn ở ranh giới hàm

Bài *An In-Depth Analysis of Disassembly on Full-Scale x86/x64 Binaries*
được công bố tại USENIX Security 2016, trang 583-600.
Nghiên cứu đánh giá 9 disassembler trên 981 binary x86/x64, gồm SPEC CPU2006,
các ứng dụng server và glibc; phiên bản IDA Pro được khảo sát là 6.7.
Nguồn: [Andriesse và cộng sự](https://files.usenix.org/s3fs-public/cdn/sec16_paper_andriesse.pdf).

Kết quả cho thấy đọc được nhiều lệnh máy đúng chưa có nghĩa là khôi phục đúng các hàm.
Ở trường hợp C++ x64 do GCC biên dịch mức `O3`, tỷ lệ nhận diện đúng điểm đầu hàm
trung bình của IDA Pro giảm xuống 62% (mục 3.1.1.2).

Với danh sách tham số hàm trên x64 đã strip, IDA Pro trong nghiên cứu chỉ đạt độ chính xác
0,38%-1,87% (mục 3.1.1.3). Vì vậy, nhóm cần đối chiếu chữ ký JNI và quy ước gọi hàm
khi giải thích tham số, thay vì chỉ dựa vào kiểu dữ liệu do decompiler suy đoán.

## Áp dụng vào bài thực hành của nhóm

Hai bài báo giúp đặt ra câu hỏi cụ thể: **bằng chứng nào cho thấy nhóm đã chọn đúng hàm
và đúng vị trí để đọc thanh ghi?**

Nhóm kiểm tra theo ba bước:

1. Đối chiếu tên thư viện và chữ ký JNI từ JADX với mã native.
2. Tìm cùng hàm và cùng vị trí gọi trên một ELF trong Radare2 và Ghidra, rồi so với mốc tham chiếu từ bản build.
3. Quan sát trên Android, kiểm tra vai trò thanh ghi ở ca 0x8 và so dự đoán với giá trị trả về ở ca 0x9.

Mỗi ca Android có một lượt đối chứng và hai lượt thực nghiệm. Nếu lượt đối chứng vẫn có sự kiện,
nhóm ghi lại nguyên nhân có thể kiểm tra được, chẳng hạn tác vụ nền, và cách phân biệt với thao tác thử.
Hai công cụ đồng ý hoặc một lượt chạy cho kết quả hợp lý đều chưa đủ để ghi `PASS`.

## Cách dẫn nguồn khi viết báo cáo

- C. Pang và cộng sự, *SoK: All You Ever Wanted to Know About x86/x64 Binary Disassembly But Were Afraid to Ask*, IEEE S&P, 2021. [Bản arXiv:2007.14266](https://arxiv.org/pdf/2007.14266).
- D. Andriesse và cộng sự, *An In-Depth Analysis of Disassembly on Full-Scale x86/x64 Binaries*, USENIX Security, 2016, trang 583-600. [Bài báo](https://files.usenix.org/s3fs-public/cdn/sec16_paper_andriesse.pdf).

Khi đưa số liệu lên slide, ghi kèm phiên bản công cụ, tập mẫu, chỉ số đang đo và vị trí bảng hoặc mục trong bài báo.
Kết quả trên tập ELF/PE của nghiên cứu cần được phân biệt với kết quả trên mẫu Android của nhóm.

[Mục lục](../README.md) | [Tiếp theo: Radare2 và ABI x86-64](radare2-and-abi.md)
