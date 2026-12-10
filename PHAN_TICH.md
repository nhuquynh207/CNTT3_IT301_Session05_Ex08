# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| pop(0) |B, C, D, E, F dịch trái |5 | 6|
| pop(5) | Không có|0 |6 |
| insert(0, x) |A, B, C, D, E, F dịch phải|6 |5|
| insert(6, x) |Không có | 0|-1 |

## 2. pop(-1)
Mã hiện tại tính 6 - (-1) = 7.
Chỉ số -1 phải đổi thành 5 trước khi tính.
Kết quả đúng: 6 - 5 - 1 = 0.
## 3. insert(99, x)
Mã hiện tại chỉ kiểm tra chỉ số lớn hơn n, chưa kiểm tra chỉ số âm.
Với insert(99, x), cần kẹp chỉ số về 6 trước khi tính.
Kết quả: 6 - 6 = 0.
## 4. queue_cost: vì sao gấp đôi; công thức đóng
Mã hiện tại lấy chi phí của lần đầu nhân với k, không tính việc hàng ngắn đi sau mỗi lần phục vụ.
Công thức đúng là:
queue_cost(n, k) = (n-1) + (n-2) + ... + (n-k)
Với k = n:

queue_cost(n, n) = n * (n-1) / 2
## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()
Dùng pop(0): tổng số tham chiếu phải dịch là 19.999.900.000, Big-O là O(n²).
Đảo hàng một lần rồi dùng pop(): đảo hàng cần O(n), các lần pop() cần O(1), tổng Big-O là O(n).
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|List rỗng, pop(0) |ValueError |Đúng |
|List 6 phần tử, pop(-6)|5|Đúng|
|List 6 phần tử, insert(-99, x)|6|Đúng
|Hàng 5 người, phục vụ 9 người|9|Đúng