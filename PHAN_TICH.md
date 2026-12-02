# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | Cách xem `1`/`2`/`3` (str); nếu `2` hoặc `3` nhập thêm `k` (str -> int > 0) | In toàn bộ + `Tổng: <n> hành khách`, hoặc k người đầu/cuối | `k` sai (`0`, âm, chữ, trống): `Lỗi: Số hành khách phải là số nguyên dương` |
| 2 | `mã đặt chỗ` (str), `họ tên` (str), `hành lý` (str -> int 0..40) | `Đã check-in <MÃ> ở vị trí <i>/<n>.` | `Lỗi: <thông báo>` (mã sai định dạng, mã trùng, họ tên trống, hành lý ngoài 0..40), danh sách giữ nguyên |
| 3 (2 cách tìm) | Cách tìm `1`/`2` (str), `mã đặt chỗ` (str) | `<Cách tìm>: <thông tin> (so sánh <k> mã).` hoặc `không có <MÃ> (so sánh <k> mã).` | Menu phụ sai in `Lựa chọn không hợp lệ.` |
| 4 | Không cần nhập | `Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách.` | Không có |
| Menu chính, menu phụ | Lựa chọn menu (str) | Chạy mục tương ứng; chọn `5` in `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!` | Menu phụ: `Lựa chọn không hợp lệ.`; menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `passengers = make_passengers()` (đã tăng dần theo mã).
2. Lặp vô hạn:
   - In menu chính, đọc `choice`.
   - Chọn `"1"`: hiện menu phụ; xem hết hoặc đọc `k` qua `parse_count` rồi cắt đầu/cuối để in.
   - Chọn `"2"`: nhập mã, tên, số kg; gọi `check_in` để kiểm tra và chèn đúng thứ tự; bắt `ValueError` để in `Lỗi: ...`.
   - Chọn `"3"`: chọn tìm tuần tự hoặc dừng sớm, nhập mã rồi in kết quả kèm số lần so sánh.
   - Chọn `"4"`: gọi `baggage_stats` (chỉ dùng biến đếm) và in thống kê.
   - Chọn `"5"`: in lời chào và `break`.
   - Khác `"1"`..`"5"`: báo lựa chọn không hợp lệ rồi lặp lại.

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
- Dừng sớm có lợi khi **mã cần tìm không tồn tại** và nằm gần đầu hoặc giữa bảng chữ cái (dừng ngay khi gặp mã lớn hơn, như `AA000` chỉ tốn 1 bước thay vì 6).
- Dừng sớm **không** tiết kiệm bước khi mã có tồn tại (cả hai đều dừng ngay lúc gặp), hoặc khi mã cần tìm không có nhưng lớn hơn mọi mã trong danh sách (như `ZZ999`, đều phải xét hết).
- Big-O xấu nhất của cả hai cách đều là **O(n)**.

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

- Check-in giữ thứ tự tốn tối đa **n bước để tìm vị trí** chèn (duyệt từ đầu tới chỗ thích hợp) và tối đa **n bước dịch chuyển phần tử** phía sau khi gọi `list.insert()` (xấu nhất khi chèn ở đầu danh sách) -> tổng thời gian **O(n)**.
- Chức năng 4 (`baggage_stats`) chỉ duyệt qua từng phần tử và cộng dồn vào hai biến số nguyên (`total_kg`, `over_limit`), không tạo thêm list mới hay bản sao nên bộ nhớ phụ là **O(1)**.
