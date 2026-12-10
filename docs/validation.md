# Đối chiếu trên cùng ELF và nghiệm thu kết quả

Phần thực hành gồm một bài đối chiếu ELF và hai ca Android độc lập.
Với ELF, nhóm tìm một hàm và một vị trí gọi trên cả Radare2 lẫn Ghidra.
Với Android, nhóm kiểm tra xem giá trị quan sát được có khớp với chữ ký JNI và mã máy hay không.

## Những thông tin cần thống nhất trước khi chạy

- Dùng cùng một file ELF cho hai công cụ, xác nhận bằng SHA-256.
- Chọn cùng hàm mục tiêu và cùng vị trí gọi để đối chiếu.
- Ghi phiên bản, cấu hình phân tích và mốc địa chỉ của từng công cụ.
- Với mỗi ca Android, chuẩn bị ít nhất một lượt đối chứng và hai lượt thực nghiệm.

Lượt đối chứng được ghi khi công cụ đã sẵn sàng nhưng chưa thực hiện thao tác mục tiêu.
Mỗi lượt thực nghiệm cần mô tả thao tác, đầu vào và cửa sổ thời gian lấy mẫu để người khác làm lại.
Nếu có sự kiện nền trong lượt đối chứng, ghi lại cách phân biệt chúng với ca thử.

## Đối chiếu một hàm và nơi gọi trong ELF

### 1. Ghi định danh mẫu

Ví dụ dưới đây giả sử nhóm đã có ELF tự viết tại `./sample.elf`.
Chạy các lệnh trong terminal và lưu kết quả vào [phiếu đối chiếu ELF](../evidence/elf-comparison.md):

```bash
elf="./sample.elf"
sha256sum "$elf"
file "$elf"
readelf -h "$elf"
readelf -l "$elf"
```

Ghi thêm cách build, mức tối ưu, trạng thái symbol và mốc tham chiếu có sẵn.
Nếu cần so địa chỉ chính xác, dùng symbol hoặc thông tin debug từ chính bản build đó.
Mã nguồn của mẫu giúp kiểm tra logic; một bản biên dịch khác có thể có địa chỉ khác.

### 2. Thực hiện trên Radare2

Mở ELF trong terminal:

```bash
r2 -A "$elf"
```

Các lệnh sau gõ trong Radare2. Thay phần trong dấu `<...>` bằng tên hoặc địa chỉ
đã quan sát được trên mẫu:

```text
# Kiểm tra ELF, section, export và chuỗi
iI
iS
iE
iz

# Tìm hàm mục tiêu
afl
afl~<tu_khoa_ham>
s <dia_chi_hoac_ten_ham>
pdf

# Tìm các tham chiếu đến hàm
axt <dia_chi_hoac_ten_ham>

# Mở hàm gọi để kiểm tra lệnh call và cách chuẩn bị tham số
s <dia_chi_dau_ham_goi>
pdf
```

Có thể dùng `VV` để xem đồ thị luồng điều khiển.
Nếu Radare2 chưa nhận diện được hàm, dùng `pd <N>` để đọc một số lệnh từ địa chỉ đã xác định,
rồi ghi rõ giới hạn của kết quả phân tích.

Với mỗi xref đã chọn, kiểm tra nó có thực sự là lệnh gọi đến hàm mục tiêu hay chỉ là tham chiếu dữ liệu.
Lưu địa chỉ đầu hàm, địa chỉ lệnh gọi, listing liên quan và cấu hình đã chạy.

### 3. Làm lại cùng tác vụ trên Ghidra

1. Tạo project và import ELF có đúng SHA-256 đã ghi. Ghi image base của project.
2. Chạy Auto Analyze và lưu cấu hình cùng phiên bản Ghidra.
3. Tìm lại hàm mục tiêu qua Symbol Tree hoặc tìm chuỗi, tùy thông tin còn lại trong mẫu.
4. Đọc Listing và Decompile để kiểm tra logic, tham số và kiểu trả về.
5. Dùng References tại địa chỉ đầu hàm để tìm tham chiếu đến hàm. Mở listing tại vị trí gọi đã chọn để xác nhận lệnh và đích gọi.
6. Quy địa chỉ về cùng mốc với Radare2, rồi ghi kết quả vào phiếu đối chiếu.

Nếu hai công cụ khác nhau về ranh giới hàm hoặc xrefs, lưu cả hai kết quả.
Ghi phần đã giải thích được và phần cần kiểm tra tiếp bằng mốc tham chiếu của mẫu.

## Xác minh hàm native trên Android

| Bước kiểm tra | Cần đối chiếu | Bằng chứng phù hợp |
| --- | --- | --- |
| Từ Java/Kotlin đến JNI | Tên thư viện, lớp, hàm và chữ ký từ JADX với export hoặc ánh xạ `RegisterNatives`. | Khai báo `native` và địa chỉ hàm native tương ứng. |
| Logic và ABI | Listing với vai trò thanh ghi ở điểm quan sát, cách tính và kiểu trả về. | Đoạn assembly liên quan cùng diễn giải theo chữ ký. |
| Kết quả phân tích tĩnh | Cùng thư viện, hàm và vị trí tương đối trong Radare2 và Ghidra. | SHA-256, mốc địa chỉ và kết quả từng công cụ. |
| Hành vi lúc chạy | Lượt đối chứng với hai lượt thực nghiệm của từng ca. | Log có thao tác, thời điểm, `PID`/`TID`, điểm đo và giá trị liên quan. |

Hàm JNI có thể được ART gọi mà không có lệnh `call` trực tiếp đến nó trong thư viện đang đọc.
Việc thiếu caller tĩnh cần được xem cùng cơ chế liên kết JNI.

Với **ca 0x8**, kiểm tra vai trò thanh ghi theo chữ ký hàm tại điểm vào.
Tham chiếu JNI có thể khác giá trị giữa các lượt; cần đối chiếu ý nghĩa thay vì yêu cầu các địa chỉ bằng nhau.

Với **ca 0x9**, ghi dự đoán từ assembly trước khi xem kết quả đo.
Sau đó so với giá trị đã diễn giải theo đúng kiểu trả về.
Nếu có cả trạng thái CPU và `retval`, lưu riêng và ghi rõ thời điểm thu từng loại.

## Khi nào được ghi PASS?

Mỗi dòng đo phải truy lại được `run_id`, thao tác và đầu vào, thời điểm lấy mẫu, `PID`, `TID`,
module, module base, file offset, vị trí tương đối, địa chỉ runtime và các thanh ghi liên quan.
Hai lượt thực nghiệm cần dùng đúng mẫu, hàm và điểm đo tương đối; khác biệt đầu vào phải được ghi rõ.

Nhóm chỉ ghi `PASS` khi có đủ log thô và một thành viên khác đã tự chạy lại thành công.
Ghi mã lượt tái hiện và mã log để kiểm tra chéo. Việc đọc lại log của người chạy đầu tiên
chưa được tính là tái hiện độc lập.

Nếu thiếu bằng chứng, giữ trạng thái **chưa xác minh** và ghi phần còn thiếu.
Log gốc lưu nội bộ; phần đưa lên GitHub là bản tóm tắt đã kiểm tra quyền chia sẻ và dữ liệu cá nhân.

## Phiếu sử dụng

- [Phiếu đối chiếu ELF](../evidence/elf-comparison.md): một hàm và một vị trí gọi trên hai công cụ.
- [Phiếu ghi nhận Android](../evidence/android-run.md): tạo bản riêng cho từng ca 0x8 và 0x9.
- [Quy ước lưu minh chứng](../evidence/README.md): cách lưu log và ghi mã tham chiếu.

[Mục lục](../README.md) | [Mẫu minh chứng](../evidence/README.md)
