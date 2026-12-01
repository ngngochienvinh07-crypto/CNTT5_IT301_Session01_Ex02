# Phân tích lỗi báo cáo doanh thu Shopee

## 1. Phân tích hàm `total_revenue`

| Dòng lệnh thực hiện | Số lần chạy (với n đơn) |
| :--- | :---: |
| `total = 0` | 1 |
| `total += order["amount"]` | n |
| `return total, steps` | 1 |
| Tổng số bước | n + 2 |

- Hiện trạng biến `steps`: Chỉ đếm được 1 bước của dòng `return` (do chỉ có 1 lệnh `steps += 1` ngay trước `return`), bỏ sót bước khởi tạo và n lần lặp cộng dồn.

## 2. Vị trí đặt lệnh `steps += 1`

- Khi đặt ngoài vòng lặp `for`, lệnh `steps += 1` chỉ chạy đúng 1 lần duy nhất bất kể n = 10 hay n = 1.000.
- Cách đặt đúng:
  1. Ngay sau `total = 0` (đếm 1 bước khởi tạo).
  2. Bên trong thân vòng lặp `for`, ngay sau `total += order["amount"]` (đếm n bước lặp).
  3. Ngay trước `return total, steps` (đếm 1 bước trả về).

## 3. Phân tích hàm `count_big_orders`

- Dòng `if` chạy n lần (kiểm tra ở mọi lượt lặp).
- Dòng `count += 1` chạy k lần (chỉ chạy khi gặp đơn lớn, với 0 \le k \le n).
- Cộng thêm `count = 0` (1 bước) và `return` (1 bước), tổng số bước là:
  f(n, k) = n + k + 2

## 4. Số bước nhỏ nhất và lớn nhất với n = 1.000 đơn

- Nhỏ nhất: 1.002 bước — xảy ra khi k = 0 (không có đơn nào từ 500.000đ trở lên: 1.000 + 0 + 2 = 1.002).
- Lớn nhất: 2.002 bước — xảy ra khi k = 1.000 (tất cả đơn đều từ 500.000đ trở lên: 1.000 + 1.000 + 2 = 2.002).

## 5. Lỗi điều kiện xác định đơn lớn

- Đơn đúng 500.000đ là đơn lớn (nghiệp vụ quy định từ 500.000đ trở lên).
- Dòng sai: `if order["amount"] > threshold:` (dùng toán tử `>` nên bỏ sót đơn bằng đúng `500000`).
- Sửa thành: `if order["amount"] >= threshold:`.

## 6. Rút gọn Big-O

- `O(n + 2)` \rightarrow `O(n)` (bỏ hằng số cộng thêm).
- `O(2n + 2)` \rightarrow `O(n)` (bỏ hệ số nhân `2` và hằng số `2`, giữ số hạng tăng trưởng nhanh nhất).
- Lý do hai hàm có cùng Big-O: Big-O đánh giá tốc độ tăng trưởng tiệm cận khi n rất lớn và bỏ qua các hằng số; cả hai hàm đều có số bước tăng tuyến tính theo n.

## 7. Mức tăng số bước khi n tăng từ 1.000 lên 10.000

- Tại n = 1.000: 1.002 bước.
- Tại n = 10.000: 10.002 bước.
- Số bước của `total_revenue` tăng khoảng 10 lần (\frac{10.002}{1.002} \approx 9,98).