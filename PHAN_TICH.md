# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Trong nhánh `else` của `enqueue`, mã chỉ gán `self.tail.next = node` mà không cập nhật `self.tail = node`:

- Sau `enqueue("TK101")`: `head` và `tail` cùng trỏ tới nút `TK101` (`TK101 -> None`), `_size = 1`.
- Sau `enqueue("TK102")`: `tail.next` trỏ tới `TK102`, nhưng `tail` vẫn đứng yên ở `TK101`. Chuỗi là `TK101 -> TK102 -> None`, `_size = 2`.
- Sau `enqueue("TK103")`: `tail.next` bị ghi đè thành nút `TK103`, trong khi `tail` vẫn ở `TK101`.

Trạng thái sau 3 lần `enqueue`:

```plaintext
head ──► [TK101] ──► [TK103] ──► None
tail ──────┘

Nút mồ côi (không còn con trỏ nào trỏ tới): [TK102] ──► None
```

Vì `tail` không tiến sang nút mới ở lần thêm thứ hai, lần thêm thứ ba ghi đè trực tiếp `TK101.next` từ `TK102` sang `TK103`. Nút `TK102` tách khỏi chuỗi liên kết và bị mất, dù `_size` vẫn tăng lên `3`. Khi `dequeue()` chạy lần 1 lấy `TK101`, lần 2 lấy `TK103` (`head` thành `None`), lần 3 gặp `self.head is None` nên ném `IndexError("hàng đợi rỗng")`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Sửa `enqueue`: đưa `self.tail = node` ra ngoài `if/else` để cả hai nhánh (hàng rỗng và hàng không rỗng) đều cập nhật `tail` trỏ tới nút mới:

```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:
        self.head = node
    else:
        self.tail.next = node
    self.tail = node
    self._size += 1
```

Vì sao trước đó `peek()` trông như đúng nhưng sau khi sửa `enqueue()` lại lộ lỗi:

- `peek()` đang trả về `self.tail.value` (cuối hàng) thay vì `self.head.value` (đầu hàng).
- Trước khi sửa `enqueue()`, `tail` bị kẹt ở nút đầu tiên (`TK101`) nên `self.tail.value` vô tình trùng với `self.head.value`.
- Sau khi sửa `enqueue()`, `tail` trỏ đúng tới nút cuối (`TK103`), nên `peek()` trả về `TK103` (đơn vừa vào) thay vì `TK101` (đơn đầu hàng).

Sửa `peek`:

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value
```

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue()` và `peek()`, nhưng chưa sửa `dequeue()` (lúc bắt đầu bảng, hàng đang có `TK101 -> TK102 -> TK103`):

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau `dequeue()` lấy `TK101` | `TK102` | `TK103` | `TK102 -> TK103 -> None` |
| Sau `dequeue()` lấy `TK102` | `TK103` | `TK103` | `TK103 -> None` |
| Sau `dequeue()` lấy `TK103` | `None` | `TK103` (con trỏ treo) | Rỗng từ `head`, nhưng `tail` vẫn giữ nút `TK103` cũ |
| Sau `enqueue("TK104")` | `None` | `TK104` | `TK103 -> TK104 -> None` (gắn sau nút `TK103` cũ, `head` vẫn là `None`) |
| Sau `enqueue("TK105")` | `None` | `TK105` | `TK103 -> TK104 -> TK105 -> None` (`head` vẫn là `None`) |

Sau lần `dequeue()` lấy `TK103`, `head` là `None` còn `tail` vẫn trỏ vào nút `TK103` đã lấy ra. Vì vậy khi gọi `enqueue("TK104")`, điều kiện `if self.tail is None:` sai, nhánh `else` gắn `TK104` vào sau `TK103` cũ thay vì cập nhật `head`, khiến lần `dequeue()` tiếp theo vẫn thấy `self.head is None` và báo `IndexError("hàng đợi rỗng")`.

## 4. Sửa dequeue; tail is None

Sửa `dequeue`: khi `self.head` trở thành `None` (vừa lấy nút cuối cùng), đặt `self.tail = None`:

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    value = self.head.value
    self.head = self.head.next
    if self.head is None:
        self.tail = None
    self._size -= 1
    return value
```

- Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng: bất biến của hàng đợi chuỗi nút hai đầu là hàng rỗng khi và chỉ khi `head is None` và `tail is None` đồng thời đúng. Kiểm tra `self.tail is None` giúp phân biệt trường hợp khởi tạo nút đầu tiên (cần gán cả `head` và `tail`) với trường hợp nối nút mới vào sau `self.tail.next` (khi `tail` chắc chắn khác `None`).
- Vì sao test có sẵn kiểm tra `assert q.tail is None` ngay sau khi lấy hết, dù kết quả `dequeue()` lúc đó vẫn đúng: `dequeue()` chỉ đọc `self.head`, nên lỗi quên reset `tail` chưa làm sai giá trị trả về của lần `dequeue()` vừa rồi; nó là lỗi trạng thái tiềm ẩn (giữ tham chiếu thừa tới nút đã bỏ và làm hỏng lần `enqueue()` kế tiếp). Kiểm tra trực tiếp `q.tail is None` bắt đúng bất biến ngay tại thời điểm phát sinh lỗi.

## 5. Big-O; nếu không có tail

- `enqueue(order)`: $O(1)$ — tạo nút mới và cập nhật trực tiếp con trỏ qua `tail`.
- `dequeue()`: $O(1)$ — đọc và dịch `head` sang `head.next` (kèm đặt `tail = None` nếu rỗng).
- `peek()`: $O(1)$ — đọc trực tiếp `head.value`.
- `size()`: $O(1)$ — trả về biến đếm `self._size`.

Nếu không có `tail` (chỉ giữ `head`), `enqueue(order)` phải duyệt từ `head` đến nút cuối cùng có `next is None` rồi mới gắn nút mới, nên tốn $O(n)$ với $n$ là số đơn hiện có trong hàng.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("TK201")`, `peek()`, `size()`, `dequeue()`, `size()` | `peek() == "TK201"`, `size() == 1`, `dequeue() == "TK201"`, `size() == 0`, `head is None`, `tail is None` | Đạt |
| Lấy hết rồi thêm lại: `enqueue("TK201")`, `dequeue()`, `enqueue("TK202")`, `enqueue("TK203")`, `dequeue()`, `dequeue()` | Sau lần lấy đầu `tail is None`; hai lần lấy sau trả `"TK202"`, `"TK203"`, `size() == 0` | Đạt |
| `peek()` khi rỗng: hàng mới tạo (hoặc vừa lấy hết) gọi `peek()` | Ném `IndexError("hàng đợi rỗng")` | Đạt |
| Thêm xen kẽ lấy: `enqueue("A")`, `enqueue("B")`, `dequeue()`, `enqueue("C")`, `peek()`, `dequeue()`, `dequeue()` | Lần lấy 1: `"A"`; `peek()`: `"B"`; lần lấy 2: `"B"`; lần lấy 3: `"C"`; `size() == 0` | Đạt |