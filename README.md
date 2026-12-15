# BOARDVIEW AI PRO

**v1.1.6 · Windows x64**

Không gian đọc Boardview và Schematic/PDF dành cho kỹ thuật sửa chữa laptop, mainboard PC, VGA và MacBook.

Ứng dụng được phát triển tại Việt Nam bởi **Dương Fix Lap**.

Website: **[sualaptopbacninh.com](https://sualaptopbacninh.com)**

## Tải và chạy

Mở **[Releases](https://github.com/duongfixlap-png/BOARDVIEW-AI-PRO-Releases/releases)** để tải ứng dụng và ghi chú phiên bản.

**[Tải v1.1.6](https://github.com/duongfixlap-png/BOARDVIEW-AI-PRO-Releases/releases/tag/v1.1.6)** với khung đọc PDF rộng hơn, nền Boardview tự động, ba cỡ chữ giao diện và cây thư mục tìm theo mã main.

Người dùng v1.0.0 và v1.0.1 cần tải thủ công một lần do lỗi kiểm tra cập nhật ở hai bản cũ.

| Gói | Cách sử dụng |
| --- | --- |
| **Setup.exe** | Cài đặt vào máy, có lối tắt Desktop/Start Menu. |
| **Portable.zip** | Giải nén một lần, mở `BOARDVIEW AI PRO.exe` trong thư mục. Phù hợp nếu ưu tiên khởi động nhanh. Giữ nguyên các tệp đi kèm EXE. |
| **Portable.exe** | Một tệp tự giải nén vào thư mục tạm ở mỗi lần chạy. Bản v1 dùng cách nén ưu tiên tốc độ mở. |
| **SHA256SUMS** | Mã SHA-256 để đối chiếu các tệp phát hành. |

Lưu công việc và đóng phiên bản cũ trước khi cập nhật. Mục **Giới thiệu & cập nhật** trên nút ⓘ cho biết phiên bản đang chạy. Bộ cài giữ cài đặt và workspace của người dùng khi cập nhật.

## Ba cách mở tài liệu

1. **Chỉ Boardview:** tìm linh kiện/NET, xem chân, lần theo liên kết.
2. **Chỉ Schematic/PDF:** đọc, tìm chữ và di chuyển trang trong một vùng xem rộng.
3. **Boardview + Schematic/PDF:** xem song song, kéo thanh chia để đổi kích thước và bật **Liên kết** để đối chiếu linh kiện.

Có thể mở nhiều thẻ Boardview và nhiều tài liệu, đổi giữa các thẻ hoặc mở rộng vùng đang xem.

## Tính năng chính

### Thư viện và giao diện

- Chọn một hoặc nhiều thư mục trên máy. Duyệt từng nhánh theo hãng, model, mã main hoặc phiên bản bo. Thư viện bỏ qua Thùng rác Windows.
- Gõ `LAJ371P` để tìm cả `LA-J371P`. Thêm `Dell PDF` để lọc theo đường dẫn và loại tệp. Nhấn **Esc** trong ô tìm để trở về nhánh đang mở.
- Mục **Mới mở gần đây** lưu tối đa 20 tệp đã chọn từ thư viện.
- Trong **Cài đặt → Cỡ chữ giao diện**, chọn **Gọn**, **Tiêu chuẩn** hoặc **Lớn**. Ứng dụng lưu lựa chọn trên máy.

### Đọc Boardview

- Chuyển mặt trên/mặt dưới, xoay và lật gương bản vẽ.
- Chế độ **Nền tối tự động theo bo** giữ nền liền mạch khi đường viền bị thiếu hoặc chỉ bao một phần linh kiện.
- Tìm chung **mã linh kiện hoặc tên NET**, có lịch sử tìm kiếm.
- Chọn chân bằng pad, số chân hoặc tên NET đang hiển thị; có lựa chọn các chân gần con trỏ khi vùng BGA quá dày.
- Phân biệt chân **GND**, chân không có NET và NET đang chọn bằng màu sắc.
- Thay đổi kiểu hiển thị thân linh kiện, pad, nhãn và màu bản vẽ.
- Tab **Linh kiện** hiển thị mã, thông số có trong nguồn và bảng chân/NET.
- Tab **Liên kết** liệt kê linh kiện và số chân cùng nối vào NET đang chọn; bấm để đi đến vị trí cần xem.
- Hỗ trợ các họ Boardview như GenCAD/CAD, BRD, ASC, XZZ PCB và những định dạng được liệt kê trong hộp mở file. Khả năng đọc phụ thuộc biến thể và dữ liệu thực của từng file.

### Đọc Schematic/PDF

- PDF giữ thanh **Thư viện / Linh kiện** như Boardview và bỏ cột ảnh thu nhỏ của các trang. Nhập số trang hoặc dùng hai nút chuyển trang trên thanh công cụ. Mở bảng mục lục, dấu trang và ghi chú từ nút **…**.

- Vẽ lại vùng đang xem ở mật độ pixel cao khi zoom, tránh kéo giãn bitmap cả trang đã bị giới hạn độ phân giải.
- Giới hạn bộ nhớ ảnh xem trước và vùng nét cao; chỉ xử lý các trang quanh vùng đang đọc.
- Tìm chữ trong PDF bằng ô tìm riêng, có lịch sử và chuyển qua các kết quả.
- Kích đúp từ, mã linh kiện hoặc NET để đưa vào ô tìm PDF và Boardview; định vị nếu có kết quả khớp chính xác trên board.
- Giữ `Ctrl` và kéo chuột trái từ đầu hoặc cuối đoạn cần lấy. Khi thả chuột, ứng dụng sao chép phần đã chọn vào bộ nhớ tạm.
- Giữ chuột trái kéo từ chữ để bôi chọn theo ký tự, dùng `Ctrl+C` để sao chép. Kéo từ vùng trống để di chuyển trang.
- Tự ẩn chữ nền đã nhận diện, có thể bật xem lại; không sửa tệp PDF gốc.
- Dấu trang, nhận dạng chữ cho trang dạng ảnh và mở Schematic KiCad/EAGLE trong các định dạng được hỗ trợ.

PDF dạng ảnh vẫn phụ thuộc độ phân giải ảnh gốc. Chương trình không tự tạo lại chữ, số hoặc ký hiệu mạch bị thiếu.

### Điểm cần đo và trợ lý AI

- Tab **Điểm cần đo** tổ chức trình tự kiểm tra nguồn cho laptop Intel/AMD, mainboard PC, VGA và MacBook theo gói kiến thức tích hợp.
- Đối chiếu NET/chân với dữ liệu đang mở và dẫn về vị trí trên Boardview/PDF nếu tìm thấy.
- Gói **HARDWARE REPAIR SKILLS** gồm 11 Skill, chỉ đọc và được cập nhật cùng ứng dụng.
- Trợ lý **Codex** qua Codex CLI chính thức và **Claude** qua API Key riêng. Chỉ khởi tạo kết nối AI khi người dùng mở trợ lý.
- Người dùng chọn tài liệu được phép gửi cho AI. Trợ lý có công cụ đọc linh kiện, chân, NET, vùng mạch và tài liệu đã cấp quyền.
- Nội dung đối chiếu được gắn với nguồn; thông tin thiếu hoặc chưa xác minh được giữ ở trạng thái chưa biết, không điền thông số giả.

Máy dùng Codex cần cài Codex CLI chính thức, sau đó mở tab **Trợ lý AI → Đăng nhập Codex**. Claude cần API Key do người dùng tự nhập trong ứng dụng.

## Chuột và phím

| Thao tác | Kết quả |
| --- | --- |
| Lăn chuột | Thu/phóng quanh vị trí con trỏ trên Boardview/PDF. |
| Giữ chuột trái trên board | Kéo bản vẽ; bấm ngắn để chọn linh kiện/chân. |
| `Ctrl` + kéo chuột trái trên chữ PDF | Tự sao chép đoạn đã chọn khi thả chuột. |
| Kéo chuột trái trên chữ PDF | Bôi chọn văn bản. Nhấn `Ctrl+C` để sao chép. |
| Giữ chuột trái ở vùng trống PDF | Kéo trang. |
| Kích đúp chữ PDF | Tìm nhanh trên PDF và Boardview. |
| Giữ nút giữa | Kéo; bấm nút giữa để vừa bản vẽ/trang. |
| `Shift` + lăn chuột | Cuộn PDF, giữ nguyên mức zoom. |
| `R` / `Shift+R` | Xoay Boardview/PDF đang thao tác theo hai chiều. |
| `Space` | Đổi mặt Boardview khi đang thao tác trên board. |
| `M` / `H` | Lật gương Boardview theo hai trục. |
| `W A S D` | Di chuyển bản vẽ đang thao tác. |
| `Ctrl+F` | Tìm trên vùng đang thao tác. |
| `Ctrl+O` | Mở tài liệu. |
| `Esc` | Đóng hộp thoại hoặc bỏ lựa chọn theo ngữ cảnh. |

## Dữ liệu và giới hạn

- Tệp bản vẽ gốc được giữ nguyên. Bản cài đặt và Portable dùng hồ sơ cục bộ của BOARDVIEW AI PRO.
- Bộ phát hành không kèm tài khoản ChatGPT/Codex, API Key, lịch sử trò chuyện hay tài liệu OEM của người dùng.
- Một số Boardview chỉ lưu vị trí, mã linh kiện, chân và NET. Nếu thiếu giá trị hoặc kiểu vỏ, cần Schematic/PDF hoặc BOM đúng main để đối chiếu.
- Đường liên kết NET biểu diễn kết nối điện được lưu trong nguồn; không thay thế đường đồng vật lý nếu file không chứa đường đồng.
- Các bước đo và kết quả tìm kiếm cần đúng nền tảng, revision và tài liệu đang mở. Không có một bộ điện áp đo áp dụng cho mọi mainboard.

## Cập nhật và ủng hộ

Mở **Giới thiệu & cập nhật** để kiểm tra phiên bản trên GitHub hoặc bật kiểm tra khi khởi động. Khi có bản mới, ứng dụng mở trang tải Setup/Portable. Chỉ bản phát hành đã công khai mới xuất hiện trong luồng kiểm tra cập nhật.

**Ủng hộ tôi để phát triển và chia sẻ nhiều ứng dụng hơn.** QR Vietcombank của Dương Fix Lap nằm trong mục Giới thiệu của ứng dụng.

Liên hệ: [sualaptopbacninh.com](https://sualaptopbacninh.com).

## Nguồn mở và giấy phép

BOARDVIEW AI PRO được phát triển từ TRACE Boardviewer theo giấy phép MIT và sử dụng các thành phần nguồn mở được ghi nhận trong [THIRD_PARTY_NOTICES.md](https://github.com/duongfixlap-png/BOARDVIEW-AI-PRO-Releases/blob/main/THIRD_PARTY_NOTICES.md) và [LICENSE](https://github.com/duongfixlap-png/BOARDVIEW-AI-PRO-Releases/blob/main/LICENSE). Thông báo giấy phép đi kèm ứng dụng được giữ nguyên.
