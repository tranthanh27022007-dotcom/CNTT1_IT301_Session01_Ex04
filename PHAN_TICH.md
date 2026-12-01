# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng `prices.sort(reverse=True)` sắp xếp trực tiếp list `prices`, làm thay đổi thứ tự niêm yết ban đầu. Tạo bản sao đã sắp xếp:

```python
def top_prices(prices, k):
    ranked = sorted(prices, reverse=True)
    return ranked[:k]
```

Hàm chạy trong **O(n log n)** thời gian và dùng **O(n)** bộ nhớ phụ vì `ranked` là bản sao chứa tối đa `n` giá.

## 2. Chuyện gì xảy ra với `ranked = prices.sort(reverse=True)`

`list.sort()` sắp xếp list tại chỗ và trả về `None`. Vì vậy, `ranked` nhận giá trị `None`; biểu thức `ranked[:k]` gây `TypeError`. Lệnh sort cũng đã làm đổi thứ tự của `prices`.

## 3. Bản sao trong `average_price`

`copy = prices[:]` tạo một list mới có cùng số phần tử. Với 100.000 sản phẩm, nó tạo thêm 100.000 tham chiếu phần tử (không sao chép sâu các giá trị). Bản sao không cần thiết; có thể duyệt trực tiếp `prices`, giảm bộ nhớ phụ từ **O(n)** xuống **O(1)**:

```python
def average_price(prices):
    if not prices:
        return None

    total = 0
    for price in prices:
        total += price
    return total / len(prices)
```

Thời gian vẫn là **O(n)**.

## 4. `ZeroDivisionError` và cách sửa

Với `prices` rỗng, `len(prices)` bằng 0, nên phép chia `total / len(prices)` gây `ZeroDivisionError`. Kiểm tra danh sách rỗng trước khi chia; hàm sửa ở trên trả về `None` trong trường hợp này.

## 5. `discounted = prices` có tạo list mới không; lệnh làm giảm giá niêm yết

Không. `discounted` và `prices` cùng tham chiếu tới một list. Các phép gán `discounted[i] = ...` trong vòng lặp thay đổi trực tiếp list đó, nên giá niêm yết cũng bị giảm.

## 6. Cách viết `cheapest_after_discount` với bộ nhớ phụ O(1)

Không cần tạo list giá sau giảm; tính giá đã giảm cho từng sản phẩm rồi tìm giá nhỏ nhất:

```python
def cheapest_after_discount(prices, percent):
    return min(price * (100 - percent) // 100 for price in prices)
```

Hàm không sửa `prices`, chạy trong **O(n)** thời gian và dùng **O(1)** bộ nhớ phụ. Nếu `prices` rỗng, `min` phát sinh `ValueError`, như `min` trong mã ban đầu.

## 7. Bảng độ phức tạp sau khi sửa

Gọi `n` là số giá trong danh sách.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---:|---:|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |
