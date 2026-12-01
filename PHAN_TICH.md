# Phân tích và thiết kế cách tìm khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào | Giá trị trả về |
|---|---|---|
| `parse_hour(text)` | Một chuỗi `str` chứa thời điểm đặt hàng | Số nguyên từ 0 đến 23 nếu chuỗi hợp lệ, ví dụ `"20:15"` cho `20`. Nếu chuỗi sai, trả về `None`. |
| `count_by_hour(times)` | Một danh sách chuỗi `list[str]`. Hàm cũng nhận được iterable sinh chuỗi. | Tuple `(counts, invalid)`, trong đó `counts` là danh sách 24 số nguyên và `invalid` là số dòng lỗi. Ô `counts[h]` chứa số đơn trong giờ `h`. |
| `peak_hour_message(times)` | Cùng kiểu đầu vào với `count_by_hour` | Chuỗi `str` ghi khung giờ có nhiều đơn nhất, số đơn trong khung và số dòng lỗi. Nếu tất cả ô đếm đều bằng 0, chuỗi thông báo chưa có đơn hợp lệ và ghi số dòng lỗi. |

| Trường hợp | `parse_hour` | `count_by_hour` | `peak_hour_message` |
|---|---|---|---|
| Thừa khoảng trắng, ví dụ `" 09:05 "` | Trả về `9`. | Tăng ô 9, giữ nguyên số dòng lỗi. | Tính đơn vào giờ 9 khi tìm giờ cao điểm. |
| Sai định dạng hoặc ngoài khoảng, ví dụ `"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""` | Trả về `None`. | Tăng số dòng lỗi thêm 1 cho mỗi chuỗi, giữ nguyên các ô đếm giờ. | Ghi tổng số dòng lỗi vào phần `Bỏ qua … dòng lỗi.` |
| Giờ 8 và giờ 13 cùng có 2 đơn và cùng cao nhất | Trả về `8` hoặc `13` theo từng thời điểm. | Ô 8 và ô 13 cùng bằng 2. | Trả về `Giờ cao điểm: 08:00 - 08:59 (2 đơn). Bỏ qua 0 dòng lỗi.` với dữ liệu ví dụ của đề. |
| Giờ cao điểm có một chữ số | Trả về số nguyên, ví dụ `0` hoặc `8`. | Tăng ô tương ứng với giá trị giờ. | Hiển thị `00:00 - 00:59` hoặc `08:00 - 08:59`. |
| Danh sách rỗng hoặc toàn dòng lỗi | Danh sách rỗng không gọi hàm. Mỗi chuỗi lỗi trả về `None`. | Cả 24 ô bằng 0. Số lỗi bằng 0 với danh sách rỗng và bằng số dòng với danh sách toàn lỗi. | Trả về `Chưa có đơn hàng hợp lệ. Bỏ qua 0 dòng lỗi.` với danh sách rỗng. Với 2 dòng đều lỗi, thông báo ghi `Bỏ qua 2 dòng lỗi.` |

## 2. Vì sao 24 ô đếm là đủ

Mỗi đơn hợp lệ thuộc đúng một giờ từ 0 đến 23. Sau mỗi dòng, ô `counts[h]` ghi số đơn hợp lệ thuộc giờ `h` đã đọc. Vì báo cáo chỉ cần so sánh các tổng theo giờ, mỗi đơn có thể được bỏ khỏi bộ nhớ làm việc ngay sau khi cộng vào ô tương ứng.

Các ô khác 0 sau khi xử lý danh sách chính trong kịch bản chạy thử

| Giờ | Số đơn |
|---|---|
| 09 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

20 ô còn lại bằng 0. Ba dòng lỗi là `"24:10"`, `"07:60"` và `"9:05"`.

## 3. Các bước kiểm tra trong parse_hour

1. Dùng `strip()` để bỏ khoảng trắng ở hai đầu.
2. Kiểm tra chuỗi có đúng 5 ký tự và ký tự có chỉ số 2 là dấu `:`. Trả về `None` nếu sai.
3. Lấy hai ký tự đầu làm phần giờ và hai ký tự cuối làm phần phút. Kiểm tra cả hai phần chỉ chứa chữ số từ `0` đến `9`. Trả về `None` nếu sai.
4. Dùng `int()` để chuyển hai phần sang số nguyên. Trả về `None` nếu giờ lớn hơn 23 hoặc phút lớn hơn 59. Cả hai giá trị đều không âm vì chỉ gồm chữ số.
5. Trả về giờ.

Kiểm tra độ dài trước khi đọc ký tự ở chỉ số 2 giúp tránh lỗi truy cập trên chuỗi quá ngắn. Kiểm tra cấu trúc trước khi gọi `int()` giúp loại `"9:05"` và `"12-30"` dù phần số có thể chuyển được. Kiểm tra chữ số trước khi chuyển cũng ngăn `int()` phát sinh lỗi với dữ liệu như `"ab:cd"`.

## 4. Mã giả của peak_hour_message

~~~text
(counts, invalid) ← count_by_hour(times)
peak_hour ← 0

cho hour từ 1 đến 23 theo thứ tự tăng dần:
    nếu counts[hour] > counts[peak_hour]:
        peak_hour ← hour

peak_count ← counts[peak_hour]
nếu peak_count = 0:
    trả về "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid} dòng lỗi."

hh ← biểu diễn peak_hour bằng hai chữ số
trả về "Giờ cao điểm: {hh}:00 - {hh}:59 ({peak_count} đơn). Bỏ qua {invalid} dòng lỗi."
~~~

Vòng lặp xét giờ từ sớm đến muộn và chỉ cập nhật khi gặp số đếm **lớn hơn**. Khi hai giờ có cùng số đếm cao nhất, giờ được gặp trước vẫn được giữ.

## 5. Độ phức tạp

Gọi `n` là số dòng. Với độ dài mỗi dòng được giới hạn, kể cả khoảng trắng, ta có

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) cho một dòng | O(1) |
| `count_by_hour` | O(n), duyệt mỗi dòng một lần | O(1), gồm 24 ô đếm và một biến đếm lỗi |
| `peak_hour_message` | O(n + 24) = O(n) | O(1), dùng lại các ô do `count_by_hour` trả về |

Nếu độ dài dòng lỗi hoặc khoảng trắng có thể tăng tùy ý, với dòng dài `L`, `strip()` có thể tốn O(L) thời gian và tạo chuỗi tạm dài O(L). Gọi `L_i` là độ dài dòng thứ `i` và `L_max` là độ dài dòng lớn nhất. Khi đó, hai hàm xử lý cả danh sách tốn O(1 + n + ΣL_i) thời gian và O(1 + L_max) bộ nhớ phụ, vì mỗi lần chỉ xử lý một dòng.

Nếu lưu `m` giờ hợp lệ vào danh sách rồi sắp xếp bằng thuật toán sắp xếp so sánh, bước sắp xếp có thể tốn O(m log m) thời gian. Sau đó cần O(m) để đếm các giờ liền nhau. Danh sách các giờ chiếm O(m) bộ nhớ phụ. Khi mọi dòng đều hợp lệ, `m = n`, nên với độ dài dòng giới hạn, cách sắp xếp tốn O(n log n) thời gian trong trường hợp xấu nhất và O(n) bộ nhớ phụ. Cách dùng 24 ô đếm tốn O(n) thời gian và O(1) bộ nhớ phụ.

## 6. Thêm khung giờ vắng nhất

Dùng lại 24 ô đếm và giữ thêm một biến `quiet_hour`, ban đầu là `None`. Duyệt các giờ theo thứ tự tăng dần, bỏ qua ô bằng 0 và cập nhật `quiet_hour` khi gặp ô dương đầu tiên hoặc ô có số đếm nhỏ hơn số đếm tại giờ đang giữ. Điều kiện nhỏ hơn giữ giờ sớm nhất khi đồng hạng. Nếu biến vẫn là `None` sau khi duyệt, không có khung giờ hợp lệ để báo.

Có thể tìm giờ vắng nhất trong cùng lượt duyệt 24 ô dùng để tìm giờ cao điểm. Độ phức tạp giữ nguyên vì mỗi lượt xử lý đầu vào vẫn chỉ đọc `n` dòng một lần và phần tìm giờ vắng nhất chỉ thêm số phép so sánh cố định cùng một biến.
