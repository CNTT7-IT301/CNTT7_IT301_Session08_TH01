# Phân tích hàng chờ nhận hàng Viettel Post

## 1. Dữ liệu vào và kết quả

| Menu | Dữ liệu vào | Kết quả |
|---|---|---|
| 1. Xem hàng | Chọn 1 | In chuỗi các số theo thứ tự phục vụ và số khách. Hàng trống in None và 0 khách. |
| 2. Lấy số | Chọn 2 | Nối số mới vào cuối hàng, in số vừa cấp và số người phía trước. Bộ đếm issued chỉ tăng khi cấp thành công. |
| 3. Gọi khách | Chọn 3 | In lời mời cho khách đầu hàng rồi khách đó rời hàng. Hàng trống in “Không còn khách trong hàng chờ.” |
| 4. Tra vị trí | Nhập số, ví dụ vp003 | In số viết hoa, vị trí đếm từ 1 và số khách phía trước bằng vị trí trừ 1. |
| 5. Khách bỏ về | Nhập số muốn rời hàng | Xóa khách mang số đó và in xác nhận. |
| 6. Thoát | Chọn 6 | In “Bưu cục đóng cửa. Hẹn gặp lại!” và dừng. |

Chức năng 4 và 5 bỏ khoảng trắng hai đầu và chuyển mã thành chữ hoa. Nhập VP3 sẽ in “Lỗi: Số thứ tự phải có dạng VP và 3 chữ số”. Nhập đúng dạng nhưng khách đã rời hàng, ví dụ VP001, sẽ in “Lỗi: Không có số VP001 trong hàng chờ”. Lựa chọn ngoài 1–6 in “Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.”

## 2. Luồng chương trình

Khởi tạo hàng mẫu gồm VP001 đến VP004 một lần. Sau mỗi lần đọc lựa chọn, menu gọi hàm nghiệp vụ và in kết quả rồi quay lại chờ lệnh. Lỗi nhập liệu cũng đưa người dùng trở về menu. Số đã cấp vẫn được ghi nhận khi khách rời hàng, nhờ đó lượt tiếp theo nhận số mới ngay cả khi hàng đã trống.

## 3. Sơ đồ liên kết sau từng thao tác

Trong sơ đồ, 001 viết tắt cho VP001. Mỗi mũi tên giữa hai số là liên kết next. Dấu * chỉ node mà tail đang trỏ tới.

~~~text
Khởi tạo         head → 001 → 002 → 003 → 004* → None
Gọi 001          head → 002 → 003 → 004* → None
Cấp 005          head → 002 → 003 → 004 → 005* → None
Tra 003          head → 002 → 003 → 004 → 005* → None  (vị trí 2)
005 bỏ về        head → 002 → 003 → 004* → None
Cấp 006          head → 002 → 003 → 004 → 006* → None
Gọi 002          head → 003 → 004 → 006* → None
Gọi 003          head → 004 → 006* → None
Gọi 004          head → 006* → None
Gọi 006          head = tail = None
Cấp 007          head → 007* → None
~~~

Khi 005 bỏ về, node 004 trở thành tail và liên kết next của nó bằng None. Lượt cấp 006 nối trực tiếp sau 004 nên khách mới xuất hiện khi duyệt từ head.

## 4. Trường hợp biên

| Phương thức | Trước | Kết quả và trạng thái sau |
|---|---|---|
| remove_first | Rỗng | IndexError với thông báo “danh sách rỗng, không có phần tử để lấy”. Hai đầu vẫn bằng None. |
| remove_first | A | Trả A, cả head và tail về None. |
| remove_first | A → B → C | Trả A. Đầu hàng là B, cuối vẫn là C. |
| remove(A) | Rỗng | Trả False. |
| remove(A) | A | Trả True, cả hai đầu về None. |
| remove(A) | A → B → C | Trả True, head chuyển sang B. |
| remove(B) | A → B → C | Trả True, A nối trực tiếp tới C. |
| remove(C) | A → B → C | Trả True, tail lùi về B và B.next bằng None. |
| remove(X) | A → B | Trả False, các liên kết giữ nguyên. |

## 5. Độ phức tạp

| Phương thức | Thời gian xấu nhất với n khách | Lý do |
|---|---|---|
| Khởi tạo WaitingLine | O(1) | Khởi tạo hai con trỏ và bộ đếm. |
| add_last | O(1) | Nối trực tiếp sau tail. |
| remove_first | O(1) | Chuyển head một lần, cập nhật tail nếu hàng vừa rỗng. |
| count | O(n) | Thăm mỗi node một lần. |
| find | O(n) | Mã ở cuối hoặc vắng mặt cần duyệt cả hàng. |
| remove | O(n) | Tìm node và node đứng trước. Sau khi tìm, sửa liên kết mất O(1). |
| to_text | O(n) | Duyệt hàng rồi ghép các mã có độ dài cố định. |

Các thao tác thêm, lấy, đếm, tìm và xóa dùng O(1) bộ nhớ phụ mỗi lần. Riêng to_text dùng O(n) để tạo chuỗi hiển thị. Cấp số và nối node mất O(1), còn toàn bộ chức năng 2 trên menu mất O(n) vì phải đếm số người phía trước.
