# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem tin nhắn | Lựa chọn menu `1` | `Tin nhắn: <nội dung>` | Không có |
| Gõ một từ | Lựa chọn `2`; chuỗi từ, 1-20 ký tự, không chứa khoảng trắng | `Đã gõ "<từ>". Tin nhắn: <nội dung>` | `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| Xóa từ cuối | Lựa chọn `3` | `Đã xóa "<từ>". Tin nhắn: <nội dung>` | `Lỗi: Tin nhắn đang trống` |
| Hoàn tác | Lựa chọn `4` | `Đã hoàn tác (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung>` | `Lỗi: Không có thao tác để hoàn tác` |
| Làm lại | Lựa chọn `5` | `Đã làm lại (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung>` | `Lỗi: Không có thao tác để làm lại` |
| Thoát | Lựa chọn `6` | `Đã lưu bản nháp. Tạm biệt!` | Không có |
| Lựa chọn sai | Chuỗi ngoài `1`-`6` | Không có | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

Chương trình khởi tạo bản nháp với ba từ `Chào`, `anh`, `Hùng` và đưa ba thao tác gõ tương ứng vào ngăn xếp hoàn tác.
Sau đó lặp menu dòng lệnh: đọc lựa chọn, thực hiện nghiệp vụ tương ứng, bắt `ValueError` và in lỗi. Chọn `6` thì kết thúc vòng lặp.

## 3. Hai ngăn xếp sau từng thao tác

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo | Chào anh Hùng | ("gõ","Chào") -> ("gõ","anh") -> ("gõ","Hùng") | rỗng |
| Gõ Lan | Chào anh Hùng Lan | ... -> ("gõ","Lan") | rỗng |
| Xóa Lan | Chào anh Hùng | ... -> ("xóa","Lan") | rỗng |
| Hoàn tác gõ Lan | Chào anh Hùng | ... | ("gõ","Lan") |
| Hoàn tác xóa Lan | Chào anh Hùng Lan | ... | ("gõ","Lan") -> ("xóa","Lan") |
| Làm lại xóa Lan | Chào anh Hùng | ... -> ("gõ","Lan")? | ("gõ","Lan") |

Ghi chú: thứ tự thực tế theo ngăn xếp; chỉ thao tác hợp lệ mới được đưa vào hoặc chuyển sang ngăn xếp. Gõ/xóa mới làm trống ngăn xếp làm lại.

## 4. Đỉnh ở cuối hay ở đầu list

Ngăn xếp được cài bằng `list`. Phần tử cuối danh sách là đỉnh: `push` dùng `append`, `pop` dùng `pop()` không tham số. Cách này đạt O(1) khi thêm hoặc lấy phần tử ở đỉnh.
