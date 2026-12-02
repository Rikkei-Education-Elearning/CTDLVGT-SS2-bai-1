# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Xử lý dữ liệu sai |
|---|---|---|---|
| 1.1 Xem toàn bộ | Không có | In từng khách theo thứ tự, sau đó `Tổng: <n> hành khách` | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 1.2 Xem k người đầu | k (chuỗi số nguyên dương) | In tối đa k khách đầu; k lớn hơn danh sách thì in tất cả | k sai: `Lỗi: Số hành khách phải là số nguyên dương` |
| 1.3 Xem k người cuối | k (chuỗi số nguyên dương) | In tối đa k khách cuối, giữ thứ tự; k lớn hơn danh sách thì in tất cả | k sai: `Lỗi: Số hành khách phải là số nguyên dương` |
| 2. Check-in | Mã đặt chỗ, họ tên, hành lý (kg) | Chuẩn hóa mã, chèn đúng vị trí tăng dần, in vị trí và số khách | Mã sai: `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số`; trùng mã: `Lỗi: Mã đặt chỗ <MÃ> đã check-in`; tên rỗng: `Lỗi: Họ tên không được để trống`; hành lý sai: `Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg`. Danh sách không đổi khi lỗi. |
| 3.1 Tìm tuần tự | Chọn 1, nhập mã | In khách hoặc `không có <mã>`, kèm số mã đã so sánh | Mã sai báo lỗi định dạng; lựa chọn phụ sai: `Lựa chọn không hợp lệ.` |
| 3.2 Tìm có dừng sớm | Chọn 2, nhập mã | Tương tự tìm tuần tự, nhưng dừng khi gặp mã lớn hơn mã cần tìm | Như trên |
| 4. Thống kê hành lý | Không có | In tổng kg và số khách có hành lý trên 20 kg | Không có dữ liệu nhập |
| Menu chính | Lựa chọn 1–5 | Chạy chức năng tương ứng; 5 in lời chào và kết thúc | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Mã đặt chỗ được bỏ khoảng trắng đầu/cuối, đổi thành chữ hoa và phải có đúng 2 chữ cái ASCII theo sau bởi 3 chữ số ASCII. Hành lý là số nguyên từ 0 đến 40, bao gồm cả hai đầu mút.

## 2. Luồng chương trình

1. Tạo bản sao danh sách hành khách mẫu đã sắp xếp.
2. Lặp menu chính đến khi người dùng chọn thoát.
3. Với xem danh sách, chọn toàn bộ/đầu/cuối; xác thực k nếu cần, lấy lát cắt và in theo thứ tự.
4. Với check-in, xác thực mã, kiểm tra trùng, xác thực tên và hành lý; tìm vị trí chèn, chèn hành khách và báo vị trí. Lỗi được báo cho người dùng và quay lại menu.
5. Với tra cứu, xác thực lựa chọn và mã; gọi thuật toán tương ứng, rồi in kết quả cùng số lần so sánh.
6. Với thống kê, duyệt danh sách cộng dồn tổng kg và số khách vượt ngưỡng; không tạo danh sách phụ.

Mã giả check-in:

```text
chuẩn hóa và xác thực mã
nếu mã đã tồn tại: báo lỗi
nếu họ tên rỗng: báo lỗi
đổi hành lý thành số nguyên; xác thực trong [0, 40]
tìm vị trí đầu tiên có mã không nhỏ hơn mã mới
chèn khách tại vị trí đó và trả về vị trí (đếm từ 1)
```

## 3. Số lần so sánh của hai cách tìm

Danh sách mẫu: `AB123`, `BK207`, `CK310`, `DN452`, `HV518`, `QT609`.

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---:|---:|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Tìm có dừng sớm có lợi khi mã cần tìm nhỏ hơn một mã trong danh sách, vì danh sách đã tăng dần nên chắc chắn không thể xuất hiện phía sau. Khi mã nằm cuối danh sách hoặc lớn hơn mọi mã hiện có (như `ZZ999`), thuật toán vẫn phải duyệt hết và không tiết kiệm bước. Cả hai cách có thời gian xấu nhất **O(n)**; tìm tuần tự dùng **O(1)** bộ nhớ phụ.

## 4. Chi phí check-in và thống kê

Check-in duyệt từ đầu để kiểm tra trùng và tìm vị trí chèn, tối đa n phần tử, tức **O(n)** bước tìm. Chèn vào list Python có thể phải dịch tối đa n phần tử, cũng **O(n)**. Tổng thời gian vẫn **O(n)**; danh sách tăng dần được duy trì sau mỗi lần thêm. Các kiểm tra lỗi được thực hiện trước khi chèn nên dữ liệu gốc được giữ nguyên nếu đầu vào sai.

Thống kê duyệt mỗi hành khách một lần, thời gian **O(n)**. Chỉ dùng các biến cộng dồn cho tổng kg và số người vượt ngưỡng, không tạo list phụ nên bộ nhớ phụ là **O(1)**.
