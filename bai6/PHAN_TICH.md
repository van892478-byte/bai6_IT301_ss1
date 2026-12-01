# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

Phép batch / 2 trong Python cho kiểu dữ liệu là số thực (float).

Biểu thức chia đôi làm tròn lên chỉ dùng số nguyên: (batch + 1) // 2.

Kiểm tra với 625 đơn: (625 + 1) // 2 = 626 // 2 = 313. Nửa lớn có 313 đơn, nửa nhỏ có 312 đơn, tổng là 625 nên không mất đơn nào.

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000 | 1000 >= 500 (đúng) | 500.0 |
| 2 | 500.0 | 500.0 >= 500 (đúng) | 250.0 |
| 3 | 250.0 | 250.0 >= 500 (sai, dừng) | không chia nữa |

Bị chia thêm một lần vì sau lượt 1, batch đã giảm xuống đúng 500 (đạt sức chứa tối đa rồi), nhưng do điều kiện có dấu bằng (>=) nên 500 >= 500 vẫn đúng và bị chia thêm lần 2 thành 250.

Cách sửa điều kiện: đổi thành while batch > capacity: để khi batch nhỏ hơn hoặc bằng capacity thì dừng.

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

Chạy thử vài lượt đầu với n_orders = 100, capacity = 0 (theo code cũ batch = batch / 2):

| Lượt | batch |
|---|---|
| 1 | 50.0 |
| 2 | 25.0 |
| 3 | 12.5 |
| 4 | 6.25 |

Vòng lặp không bao giờ dừng dù dùng / hay // vì:
- Nếu dùng / (với điều kiện >= 0): số dương chia đôi mãi vẫn lớn hơn 0, kể cả khi quá nhỏ bị làm tròn thành 0.0 thì 0.0 >= 0 vẫn đúng.
- Nếu dùng //: nếu viết batch // 2 với điều kiện >= 0 thì giảm về 0 vẫn thỏa 0 >= 0 mãi; còn nếu viết (batch + 1) // 2 với điều kiện > 0 thì khi batch về 1 sẽ tính ra (1 + 1) // 2 = 1 mãi không giảm xuống 0 được, nên 1 > 0 luôn đúng.

Kiểm tra cần thêm trước vòng lặp:
```python
if capacity <= 0:
    return None
```

## 4. Số lần chia đôi theo n

Với sức chứa 500:

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

Khi n tăng 10 lần thì số lần chia chỉ tăng thêm khoảng 3 đến 4 lần (vì log2(10) khoảng 3.32; trong bảng tăng lần lượt +4, +3, +3).

## 5. Vì sao là O(log n)

Big-O của hàm là O(log n) chứ không phải O(n) vì sau mỗi lượt lặp, giá trị batch giảm đi một nửa chứ không giảm đi 1 đơn vị. Do đó số bước lặp chỉ bằng số lần chia đôi n cho tới khi không vượt quá capacity, tỷ lệ với log2(n).

Tài liệu không cần ghi cơ số của log vì theo công thức đổi cơ số log_a(n) = log_b(n) / log_b(a), hai hàm log khác cơ số chỉ khác nhau một hệ số hằng. Trong Big-O ta bỏ qua hằng số nhân nên đều viết chung là O(log n).

## 6. Ước lượng với 8.000.000 đơn

Ước lượng (với sức chứa 500): đã biết 1.000.000 đơn cần 11 lần chia. 8.000.000 gấp 8 lần 1.000.000 (8 = 2^3), nên cần chia đôi thêm 3 lần nữa để từ 8.000.000 xuống 1.000.000 (8.000.000 -> 4.000.000 -> 2.000.000 -> 1.000.000). Vậy ước lượng tổng số lần chia là 11 + 3 = 14 lần.

Chạy kiểm chứng: gọi split_batches(8000000, 500) ra kết quả (14, 489), đúng với ước lượng 14 lần chia.
