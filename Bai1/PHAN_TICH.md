Phân tích và thiết kế: thẻ thành viên Highlands

1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | List hóa đơn (list số nguyên) | Mỗi hóa đơn một dòng, tổng điểm và hạng thẻ | Lịch sử rỗng: Chưa có hóa đơn nào. |
| 2. Thêm hóa đơn | Số tiền (chuỗi nhập từ bàn phím) | Đã thêm hóa đơn <tiền>. Điểm mới: <p>. | Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
| 3. Đếm hóa đơn lớn | Ngưỡng (chuỗi nhập từ bàn phím) | Có <k> hóa đơn từ <ngưỡng> trở lên. | Lỗi: Ngưỡng phải là số nguyên dương |
| 4. Hóa đơn lớn nhất | List hóa đơn | Hóa đơn lớn nhất: <tiền> | Lịch sử rỗng: Chưa có hóa đơn nào. |
| 5. Thoát | Lựa chọn 5 | Cảm ơn quý khách. Hẹn gặp lại! | Lựa chọn khác 1-5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

2. Luồng chương trình

1. Khởi tạo danh sách hóa đơn bằng hàm make_bills().
2. Hiển thị menu gồm 5 chức năng.
3. Nhập lựa chọn từ bàn phím.
4. Nếu chọn 1, hiển thị lịch sử hóa đơn, tổng điểm và hạng thẻ.
5. Nếu chọn 2, nhập số tiền, kiểm tra dữ liệu rồi thêm hóa đơn vào cuối danh sách.
6. Nếu chọn 3, nhập ngưỡng và đếm số hóa đơn có giá trị lớn hơn hoặc bằng ngưỡng.
7. Nếu chọn 4, tìm và hiển thị hóa đơn lớn nhất.
8. Nếu chọn 5, in lời cảm ơn và kết thúc chương trình.
9. Nếu nhập lựa chọn không hợp lệ, thông báo lỗi và hiển thị lại menu.

3. Ba hàm đệ quy
| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | List rỗng trả về 0 | Lấy điểm của phần tử đầu tiên cộng với kết quả của phần list còn lại | Mỗi lần gọi bỏ đi một phần tử, cuối cùng list rỗng |
| count_big | List rỗng trả về 0 | Kiểm tra phần tử đầu tiên, nếu đạt ngưỡng thì cộng 1, sau đó gọi hàm với phần còn lại | Mỗi lần gọi bỏ đi một phần tử, cuối cùng list rỗng |
| largest | List rỗng trả về None; list có 1 phần tử trả về chính phần tử đó | Tìm số lớn nhất của phần còn lại rồi so sánh với phần tử đầu tiên | Mỗi lần gọi bỏ đi một phần tử, cuối cùng còn 1 phần tử hoặc list rỗng |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
```text
total_points([45000, 120000, 59000])
= 45000 // 10000 + total_points([120000, 59000])
= 4 + 120000 // 10000 + total_points([59000])
= 4 + 12 + 59000 // 10000 + total_points([])
= 4 + 12 + 5 + 0
= 21 điểm
```
Mỗi lần gọi hàm sẽ lấy phần tử đầu tiên và xử lý phần list còn lại. Khi list rỗng, hàm trả về 0 và kết thúc đệ quy.

4. Hội viên có 5.000 hóa đơn
Khi có 5.000 hóa đơn, mỗi hàm đệ quy phải gọi lại chính nó nhiều lần, mỗi lần xử lý một phần tử của list.
Python có giới hạn độ sâu đệ quy mặc định khoảng 1.000 lần gọi. Vì vậy, với 5.000 hóa đơn, chương trình có thể gặp lỗi RecursionError do vượt quá giới hạn đệ quy.
Cả ba hàm total_points, count_big và largest đều có nguy cơ gặp lỗi này vì đều xử lý từng phần tử bằng đệ quy.
Với 500 hóa đơn, chương trình vẫn có thể chạy bình thường vì số lần gọi chưa vượt giới hạn đệ quy thông thường.