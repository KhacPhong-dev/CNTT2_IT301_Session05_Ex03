# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| join YC01..YC04 | `['YC01', 'YC02', 'YC03', 'YC04']` | `None` |
| `q.serve()` (lượt 1) | `['YC01', 'YC02', 'YC03']` | `'YC04'` |
| `q.serve()` (lượt 2) | `['YC01', 'YC02']` | `'YC03'` |
| `q.position("YC04")` | `['YC01', 'YC02']` | Báo lỗi `ValueError: 'YC04' is not in list` |

Thao tác làm sai thứ tự: `serve()` gọi `self._items.pop()` nên lấy phần tử cuối hàng ra trước (người đến sau cùng được phục vụ trước).

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

```python
def serve(self):
    if not self._items:
        return None
    return self._items.pop(0)
```

- `self._items.pop(0)` có độ phức tạp `O(n)` vì sau khi lấy phần tử đầu, list phải dồn `n - 1` tham chiếu còn lại sang trái 1 ô.
- Với hàng 300 người: mỗi lần `serve()` chỉ dồn tối đa 299 tham chiếu, tốc độ xử lý gần như tức thì nên dùng tốt ở quầy sân bay.
- Với hàng 200.000 người: mỗi lần `serve()` phải dồn gần 200.000 tham chiếu (phục vụ hết hàng tốn cỡ `O(n^2)` bước) gây chậm rõ rệt; quy mô lớn như vậy nên dùng `collections.deque` để lấy đầu hàng trong `O(1)`.

## 3. position: vì sao nhỏ hơn một; mã không có

- Chỉ số của `list` đếm từ `0`, còn số thứ tự báo cho khách đếm từ `1`, nên trả thẳng `self._items.index(code)` sẽ bị hụt 1 đơn vị (cần cộng thêm `1`).
- Khi mã không có trong hàng, `index(code)` ném lỗi `ValueError` làm dừng chương trình thay vì trả về `None`.

## 4. cancel

- `cancel(code)` báo lỗi `ValueError` khi gọi `self._items.remove(code)` với mã không có trong hàng (nhập sai mã, đã hủy trước đó hoặc khách đã được phục vụ).
- Sửa lại bằng cách bắt lỗi `ValueError` khi gọi `remove(code)` (hoặc kiểm tra `code not in self._items` trước): không có mã thì trả `False`, xóa được thì trả `True`.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

Gọi `n` là số yêu cầu đang chờ trong hàng:
- `position(code)`: trường hợp xấu nhất xét `n` phần tử (`O(n)`), khi mã đứng cuối hàng hoặc không có trong hàng.
- `cancel(code)`: trường hợp xấu nhất xử lý `n` phần tử (`O(n)`). Nếu mã không có trong hàng thì `remove` phải dò hết `n` phần tử; nếu mã ở vị trí thứ `k` (đếm từ 1) thì hàm dò `k` phần tử rồi dồn `n - k` phần tử phía sau sang trái, tổng cộng vẫn là `n` phần tử.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng `[]`: gọi `serve()`, `position("YC01")`, `size()` | `None`, `None`, `0` | `None`, `None`, `0` |
| Hủy mã không có trên `["YC01", "YC02"]`: gọi `cancel("YC99")`, `size()` | `False`, `2` | `False`, `2` |
| Mã đứng đầu trên `["YC01", "YC02", "YC03"]`: gọi `position("YC01")`, `serve()` | `1`, `"YC01"` | `1`, `"YC01"` |
| Mã đứng cuối trên `["YC01", "YC02", "YC03"]`: gọi `position("YC03")`, `cancel("YC03")` | `3`, `True` | `3`, `True` |
