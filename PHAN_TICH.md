# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | sub_choice (str), count_text (str, khi chọn 2 hoặc 3) | 1: Danh sách đánh số và Tổng: <n> hành khách<br>2/3: Danh sách k người đầu/cuối đánh số thứ tự | k sai: Lỗi: Số hành khách phải là số nguyên dương |
| 2. Check-in | code_text (str), name (str), kg_text (str) | Đã check-in <MÃ> ở vị trí <i>/<n>. | Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số<br>Lỗi: Mã đặt chỗ <MÃ> đã check-in<br>Lỗi: Họ tên không được để trống<br>Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg |
| 3 (2 cách tìm) | sub_choice (str), code_text (str) | Có: <Cách tìm>: <Thông tin khách> (so sánh <s> mã).<br>Không có: <Cách tìm>: không có <MÃ> (so sánh <s> mã). | Mã sai định dạng: Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số |
| 4. Thống kê | Không có | Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách. | Không có |
| Menu chính, menu phụ | choice (str), sub_choice (str) | Thực thi chức năng tương ứng (1-4) hoặc in Đóng quầy check-in. Chúc chuyến bay tốt đẹp! (5) | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.<br>Menu phụ sai: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

1. Khởi tạo danh sách passengers bằng make_passengers().
2. Vòng lặp while True hiển thị show_menu() và đọc choice:
   - choice == "1": gọi view_menu(passengers) đọc lựa chọn phụ (1, 2, 3); gọi first_k() hoặc last_k() nếu cần và in danh sách qua print_list().
   - choice == "2": gọi checkin_menu(passengers) đọc mã, tên, số kg; gọi check_in() để kiểm tra dữ liệu và chèn đúng thứ tự tăng dần.
   - choice == "3": gọi find_menu(passengers) đọc cách tìm (1 hoặc 2) và mã đặt chỗ; gọi find_linear() hoặc find_early_stop() và in kết quả kèm số lần so sánh.
   - choice == "4": gọi baggage_stats(passengers) tính tổng kg và số khách vượt 20 kg rồi in kết quả.
   - choice == "5": in thông báo đóng quầy và break kết thúc chương trình.
   - Các trường hợp khác: in thông báo lựa chọn không hợp lệ và quay lại bước 2.

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
- **Khi nào dừng sớm có lợi:** Khi mã cần tìm **không có** trong danh sách và nằm ở khoảng đầu hoặc giữa bảng chữ cái (ví dụ AA000 chỉ tốn 1 lần so sánh thay vì 6; CA000 tốn 3 lần thay vì 6 vì dừng ngay khi gặp DN452 > CA000).
- **Khi nào không có lợi:** Khi mã **có** trong danh sách (cả hai đều dừng ngay tại vị trí tìm thấy, như DN452 đều tốn 4 lần) hoặc khi mã không tồn tại nhưng lớn hơn mọi phần tử trong danh sách (như ZZ999 đều phải duyệt hết $n = 6$ phần tử).
- **Big-O xấu nhất:** Cả tìm tuần tự và tìm có dừng sớm đều có độ phức tạp thời gian trường hợp xấu nhất là $O(n)$ (khi phần tử ở cuối danh sách hoặc lớn hơn toàn bộ danh sách).

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

- **Chi phí check-in giữ thứ tự:** Gồm 2 bước với tổng chi phí thời gian là $O(n)$:
  1. Tìm vị trí chèn và kiểm tra trùng mã bằng cách duyệt tuyến tính từ đầu danh sách: tốn tối đa $n$ bước so sánh ($O(n)$).
  2. Chèn phần tử vào vị trí insert_idx bằng passengers.insert(insert_idx, ...): mảng động của Python phải dịch chuyển các phần tử đứng sau sang phải 1 ô (tối đa $n$ phép dịch chuyển khi chèn vào đầu danh sách, tốn $O(n)$).
- **Bộ nhớ phụ của chức năng 4:** Hàm baggage_stats chỉ sử dụng 2 biến tích lũy số nguyên (total_kg và overweight_count) và duyệt trực tiếp trên danh sách gốc mà không tạo bất kỳ list hay cấu trúc dữ liệu phụ nào theo kích thước $n$, nên bộ nhớ phụ luôn cố định là $O(1)$.