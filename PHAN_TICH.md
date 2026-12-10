# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| pop(0) |B, C, D, E, F dịch trái |5 | 6|
| pop(5) | Không có|0 |6 |
| insert(0, x) |A, B, C, D, E, F dịch phải|6 |5|
| insert(6, x) |Không có | 0|-1 |

## 2. pop(-1)
Mã hiện tại tính n-i= 6 - (-1) = 7.
Chỉ số -1 phải đổi thành 5 trước khi tính.
Kết quả đúng: 6 - 5 - 1 = 0.
## 3. insert(99, x)
Mã hiện tại chỉ kiểm tra chỉ số lớn hơn n, chưa kiểm tra chỉ số âm.
Với insert(99, x), cần kẹp chỉ số về 6 trước khi tính.
Kết quả: 6 - 6 = 0.
## 4. queue_cost: vì sao gấp đôi; công thức đóng
Code cũ lấy chi phí xóa lần đầu nhân với số người (k). Nhưng sau mỗi lần xóa, số phần tử giảm nên chi phí dịch chuyển cũng giảm. Vì vậy, phải cộng chi phí từng lần xóa.
Công thức đúng là:
queue_cost(n, k) = (n-1) + (n-2) + ... + (n-k)
Với k = n:
queue_cost(n, n) = n * (n-1) / 2
## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()
Cách 1: Dùng pop(0)
Mỗi lần lấy người đầu tiên, các phần tử còn lại phải dịch trái.
Nếu có 200.000 người và phục vụ hết.Kết quả:19.999.900.000 lần dịch chuyển.
Big-O:O(n^2)

Cách 2: Đảo hàng rồi dùng pop()
Đảo lại list ban đầu
Bây giờ A nằm cuối nên có thể dùng pop() để lấy A.
Tiếp tục lấy B, C, D, E bằng pop().
- Đảo list một lần: O(n).
- Mỗi lần pop cuối: O(1).
- Phục vụ n người: O(n).
Tổng:O(n)

Kết luận: Cách đảo hàng một lần rồi dùng pop() tiết kiệm hơn khi cần phục vụ hết hàng.
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|List rỗng, pop(0) |ValueError |Đúng |
|List 6 phần tử, pop(-6)|5|Đúng|
|List 6 phần tử, insert(-99, x)|6|Đúng
|Hàng 5 người, phục vụ 9 người|9|Đúng