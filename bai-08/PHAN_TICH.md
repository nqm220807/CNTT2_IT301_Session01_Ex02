# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size. Với 7 đơn và 3 đơn mỗi trang thì 7 // 3 = 2, dùng công thức mới ra (7 + 3 - 1) // 3 = 3. Thử lại với 6 đơn ra 8 // 3 = 2, với 0 đơn ra 2 // 3 = 0.

## 2. start của trang 1 và công thức đúng
Với trang 1, code hiện tại tính start = 1 * 3 = 3. Đơn mới nhất trong newest_first nằm ở vị trí 0 nên start = 3 bị bỏ qua 3 đơn đầu. Cần sửa công thức thành start = (page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
Trang 0 tính ra start = 0 * 3 = 0 nên newest_first[0:3] lấy ra 3 đơn mới nhất. Trước khi lấy đơn cần kiểm tra nếu page < 1 hoặc page > total_pages(len(orders), size) hoặc size <= 0 thì trả về [].

## 4. Bộ nhớ phụ của orders[::-1]
Với khách có 50.000 đơn, lát cắt orders[::-1] tạo thêm một list mới gồm 50.000 phần tử. Bộ nhớ phụ của get_page hiện tại là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
Trong orders (từ cũ đến mới), đơn mới nhất của trang page nằm ở vị trí start = len(orders) - 1 - (page - 1) * size, rồi duyệt lùi tối đa size phần tử đến vị trí không nhỏ hơn 0.

Chạy tay với trang 2 (7 đơn, 3 đơn mỗi trang), ta có start = 7 - 1 - (2 - 1) * 3 = 3:

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
