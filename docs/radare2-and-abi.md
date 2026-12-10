# Radare2 và quy ước gọi hàm x86-64

Phần này tập trung vào những gì cần dùng khi thực hành: đọc ELF bằng Radare2,
phân biệt các loại địa chỉ và diễn giải thanh ghi ở hàm JNI.
Các ví dụ chỉ áp dụng cho Android x86-64; cần xác nhận ABI của mẫu trước khi dùng.

## Làm việc với Radare2

Radare2 tổ chức các lệnh quanh vị trí hiện tại, gọi là *seek*.
Lệnh `s` chuyển đến một địa chỉ; các lệnh như `pdf` hoặc `VV` đọc mã quanh vị trí đó.
Khi cần lưu hoặc xử lý kết quả bằng chương trình, nhóm có thể dùng `r2pipe`.

### Chọn mức phân tích

Mở bằng `r2 <file>` cho phép chủ động chọn bước phân tích.
Tùy chọn `r2 -A <file>` chạy `aaa` khi mở file.
Các bước chi tiết có thể thay đổi theo phiên bản, nên cần ghi phiên bản và cấu hình đã dùng.
Xem [The Official Radare2 Book](https://book.rada.re/analysis/code_analysis.html).

| Lệnh | Dùng để làm gì? | Cần chú ý gì? |
| --- | --- | --- |
| `aa` | Phân tích ban đầu từ những điểm công cụ đã biết. | Hàm không có symbol hoặc không được gọi trực tiếp có thể bị bỏ sót. |
| `aaa` | Chạy thêm các bước phân tích tự động. | Danh sách hàm và xrefs vẫn cần đối chiếu với listing. |
| `aaaa` | Chạy thêm các bước phân tích mở rộng. | Có thể tốn thời gian hơn và phát sinh kết quả nhận nhầm. |
| `aac` | Phân tích các lời gọi hàm. | Lời gọi gián tiếp có thể chưa xác định được đích. |
| `aap` | Tìm hàm theo mẫu lệnh mở đầu. | Mẫu phụ thuộc trình biên dịch và mức tối ưu. |
| `aanr` | Phân tích các hàm không trả về. | Kết quả ảnh hưởng đến cách xác định luồng chạy sau lệnh gọi. |

Nhóm bắt đầu bằng một cấu hình đã ghi nhận, kiểm tra kết quả rồi mới quyết định có cần phân tích thêm.
Khi thay đổi cấu hình, lưu cả lý do và phần kết quả thay đổi để người khác chạy lại được.

### Đọc thông tin ELF và tìm hàm

| Lệnh | Thông tin nhận được |
| --- | --- |
| `iI` | Kiến trúc, số bit và thông tin tổng quan của binary. |
| `iS` | Các section, trong đó có cột `paddr` và `vaddr`. |
| `iE` | Các symbol được export, có thể gồm hàm JNI có tiền tố `Java_...`. |
| `is` | Các symbol mà công cụ đọc được từ file. |
| `ii` | Các hàm hoặc symbol được import từ thư viện khác. |
| `iz` / `izz` | Chuỗi trong các section dữ liệu / chuỗi tìm trên toàn file. |
| `afl` | Danh sách hàm đã được phân tích; dùng `afl~tu_khoa` để lọc. |
| `s <dia_chi>` | Chuyển đến địa chỉ cần đọc. |
| `pdf` | In disassembly của hàm hiện tại theo ranh giới công cụ đã nhận diện. |
| `pd <N>` | In `N` lệnh từ vị trí hiện tại, kể cả khi chưa có hàm được nhận diện. |
| `VV` | Xem đồ thị luồng điều khiển của hàm. |

Hàm JNI đăng ký theo tên thường có export `Java_...`.
Với đăng ký động, cần đối chiếu ánh xạ qua `RegisterNatives`.
`JNI_OnLoad` là hàm khởi tạo thư viện, không phải tên thay thế cho mọi hàm JNI.

### Đọc tham chiếu chéo

`axt <dia_chi>` liệt kê các tham chiếu đến địa chỉ mà công cụ đã nhận diện.
Một tham chiếu có thể là lời gọi, lệnh nhảy hoặc dữ liệu chứa địa chỉ.
Muốn kết luận đó là nơi gọi hàm, cần mở listing và kiểm tra lệnh tại vị trí được báo.

`axf @ <dia_chi_lenh>` xem tham chiếu đi ra từ lệnh đã chọn.
Danh sách xrefs phụ thuộc vào kết quả phân tích; không nên xem nó là toàn bộ lời gọi có thể xảy ra lúc chạy.

## Phân biệt file offset, vị trí tương đối và địa chỉ runtime

Ba con số này có thể giống nhau ở một mẫu đơn giản, nhưng chúng dùng những mốc khác nhau:

| Loại địa chỉ | Mốc tính | Dùng khi nào? |
| --- | --- | --- |
| File offset | Byte đầu của file trên đĩa. | Đối chiếu byte gốc; cột `paddr` trong thông tin section. |
| Vị trí tương đối trong module, gọi là RVA trong repo | Mốc module đã thống nhất giữa các công cụ và môi trường chạy. | Ghi vị trí hàm hoặc lệnh theo một mốc không đổi giữa các lượt chạy. |
| Địa chỉ runtime | Không gian địa chỉ của tiến trình đang chạy. | Xác định nơi lệnh hoặc dữ liệu nằm trong bộ nhớ của lượt đo. |

Ghi image base của từng công cụ và kiểm tra ánh xạ các segment `PT_LOAD` trước khi quy đổi.
`vaddr` trong listing không mặc nhiên là RVA. Cột `paddr` cũng không thể dùng thay cho địa chỉ bộ nhớ.

Khi mốc tĩnh đã khớp với module base lúc chạy:

```text
RVA = địa chỉ tĩnh - mốc module trong công cụ
địa chỉ runtime = module base lúc chạy + RVA
```

Ví dụ giả định: `RVA = 0x2240` và module base là `0x7a3f100000`
thì địa chỉ runtime là `0x7a3f102240`. File offset tương ứng vẫn phải xác định từ ánh xạ ELF.
ASLR có thể làm module base đổi giữa các lần khởi chạy, nên cần ghi lại ở từng lượt đo.

## Thanh ghi ở điểm vào hàm JNI

Phần này dùng quy ước System V AMD64 cho tham số số nguyên và con trỏ trên Android x86-64.
Bảng áp dụng cho hàm JNI thông thường, ở ngay điểm vào hàm, khi các thanh ghi chưa bị mã trong hàm sử dụng lại.
Xem [Android ABI](https://developer.android.com/ndk/guides/abis) và
[đặc tả JNI](https://docs.oracle.com/en/java/javase/21/docs/specs/jni/design.html#native-method-arguments).

| Thanh ghi | Vai trò ở hàm JNI thông thường |
| --- | --- |
| `rdi` | `JNIEnv *env`, ngữ cảnh truy cập JNI của thread hiện tại. |
| `rsi` | `jobject thiz` với hàm instance hoặc `jclass clazz` với hàm static. |
| `rdx` | Tham số Java thuộc nhóm số nguyên/con trỏ thứ nhất. |
| `rcx` | Tham số Java thuộc nhóm số nguyên/con trỏ thứ hai. |
| `r8` | Tham số Java thuộc nhóm số nguyên/con trỏ thứ ba. |
| `r9` | Tham số Java thuộc nhóm số nguyên/con trỏ thứ tư. |
| Stack | Các tham số thuộc nhóm này khi đã hết thanh ghi truyền tham số. |

Tham số `float`/`double` dùng nhóm `xmm0` đến `xmm7`, với thứ tự phân bổ riêng.
Nếu chữ ký có cả số thực và số nguyên, không thể suy vị trí thanh ghi chỉ bằng số thứ tự tham số Java.
Hàm dùng `@CriticalNative` có quy ước riêng, không áp dụng bảng JNI thông thường ở trên.
Xem [JNI tips của Android](https://developer.android.com/ndk/guides/jni-tips).

## Giá trị trả về và thời điểm lấy mẫu

| Thanh ghi | Cách đọc với kiểu JNI tương ứng |
| --- | --- |
| `rax` | `jlong` hoặc tham chiếu JNI như `jobject`, `jstring`, `jbyteArray`. |
| `eax` | 32 bit thấp của `rax`, dùng cho `jint`; `0xffffffff` diễn giải có dấu là `-1`. |
| `al` | 8 bit thấp của `rax`, dùng cho `jboolean` hoặc `jbyte`; cần phân biệt kiểu có dấu. |
| `xmm0` | Phần thấp chứa kết quả `jfloat` hoặc `jdouble`. |

`jobject`, `jstring` và `jbyteArray` là tham chiếu JNI.
Giá trị của chúng không phải địa chỉ dữ liệu Java để đọc trực tiếp như một chuỗi C hoặc một mảng byte.
`JNIEnv*` cũng gắn với thread hiện tại; cần đối chiếu chữ ký và ngữ cảnh thay vì chỉ kiểm tra con trỏ khác `0`.

`rip` cho biết vị trí lệnh được quan sát, còn `rsp` là con trỏ stack.
`rbp` chỉ đóng vai trò con trỏ khung stack nếu mã được biên dịch có sử dụng nó theo cách đó.
Ở giữa hàm, thanh ghi có thể đã đổi vai trò so với bảng tham số.

Khi ghi bằng Frida, lưu rõ thời điểm lấy mẫu và các trường thực sự có trong `this.context`.
Không mặc định `rip` ở `onLeave` trùng với địa chỉ đầu hàm hoặc một lệnh `ret` cụ thể.
Lưu `retval` riêng nếu có và kiểm tra hỗ trợ thanh ghi số thực của phiên bản đang dùng.
Nguồn: [Frida JavaScript API](https://frida.re/docs/javascript-api/).

[Mục lục](../README.md) | [Tiếp theo: Đối chiếu và nghiệm thu](validation.md)
