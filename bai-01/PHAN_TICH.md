# Phân tích lỗi - Bài 1: Lỗi tra cứu đơn hàng theo mã trên Shopee

## 1. Điều kiện `i < len(orders) - 1` với danh sách 4 đơn hôm nay
- Danh sách có `4` đơn nên `len(orders) - 1` bằng `3`, điều kiện trở thành `i < 3`.
- Biến `i` chỉ chạy các giá trị: `0, 1, 2`.
- Đơn ở vị trí cuối (`i = 3`, mã `DH1004`) không bao giờ được xét.

## 2. Chạy tay lần tra `DH0903` trên danh sách tuần trước (`week`)
Danh sách `week`:
- `i = 0`: `DH0901` (`Đã giao`)
- `i = 1`: `DH0902` (`Đã hủy`)
- `i = 2`: `DH0903` (`Đang giao`)

| Lượt lặp | `i` | `checked` | Đơn đang xét | Ghi chú |
| :---: | :---: | :---: | :--- | :--- |
| 1 | 0 | 1 | `DH0901` (`Đã giao`) | Không khớp mã, `i` tăng thành `1` |
| 2 | 1 | 1 | `DH0902` (`Đã hủy`) | Gặp `continue`, bỏ qua `checked += 1` và `i += 1` |
| 3 | 1 | 1 | `DH0902` (`Đã hủy`) | `i` vẫn là `1`, lặp lại giống lượt 2 |
| 4... | 1 | 1 | `DH0902` (`Đã hủy`) | Lặp vô hạn mãi ở `i = 1` |

- Từ **lượt 2** trở đi, giá trị của `i` không còn thay đổi (luôn là `1`).
- Vòng lặp không bao giờ dừng vì khi gặp đơn `"Đã hủy"`, lệnh `continue` nhảy thẳng lên đầu `while` mà bỏ qua `i += 1`, khiến `i` không tiến tới điều kiện dừng.

## 3. Lệnh bỏ qua `i += 1` và cách viết lại thân vòng lặp
- Lệnh làm vòng lặp bỏ qua `i += 1` là `continue`.
- Viết lại thân vòng lặp để ở mọi lượt `i` đều tăng:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào `checked` không?
- Trong mã cũ: **Không**, vì `continue` chạy trước dòng `checked += 1`.
- Theo quy ước đúng: **Có**, mỗi đơn được đọc tới đều tính là `1` lần xét (`checked += 1`), kể cả đơn `"Đã hủy"`.

## 5. Tra mã `DH0902` (đơn đã hủy) trả về gì? Vì sao không trả về vị trí 1?
- Trả về `(None, 3)` (vị trí là `None`, số đơn đã xét là `3`).
- Không trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` coi như không có.

## 6. Trường hợp tốt nhất và xấu nhất với danh sách `n` đơn
- **Trường hợp tốt nhất:** Xét `1` đơn (`checked = 1`), xảy ra khi đơn đầu tiên (`i = 0`, không bị hủy) khớp mã cần tìm.
- **Trường hợp xấu nhất:** Xét `n` đơn (`checked = n`), xảy ra khi không tìm thấy mã cần tìm (hoặc mã nằm ở đơn cuối cùng và phải duyệt hết danh sách).

## 7. Ba bộ dữ liệu thử khẳng định hàm đúng và dừng
1. **Mã có:** `orders = [{"code": "A1", "status": "Đã giao"}, {"code": "A2", "status": "Đang giao"}]`, `code = "A2"` -> Kết quả mong đợi: `(1, 2)`.
2. **Mã không có:** `orders = [{"code": "A1", "status": "Đã hủy"}, {"code": "A2", "status": "Đã giao"}]`, `code = "A9"` -> Kết quả mong đợi: `(None, 2)`.
3. **Danh sách rỗng:** `orders = []`, `code = "A1"` -> Kết quả mong đợi: `(None, 0)`.