# Tóm tắt phân tích: Giao dịch lớn nhất tháng

## 1. Lỗi `IndexError` với list rỗng

`largest([])` bỏ qua điều kiện `len == 1` (0 khác 1), rồi đọc `transactions[0]` trên list rỗng nên báo `IndexError`.

Sửa: thêm trường hợp cơ sở cho list rỗng đứng **trước**, giữ nguyên trường hợp một phần tử:

```python
if len(transactions) == 0:
    return None
if len(transactions) == 1:
    return transactions[0]
```

## 2. Cây lời gọi (mã gốc)

Mỗi tầng gọi `largest(transactions[1:])` hai lần khi điều kiện `transactions[0] > ...` sai.

`[1, 2, 3]` tăng dần: 1 > 3 sai và 2 > 3 sai nên mỗi tầng gọi hai lần, tổng **7 lời gọi**.

```
[1,2,3]
├─ [2,3]
│  ├─ [3]
│  └─ [3]
└─ [2,3]
   ├─ [3]
   └─ [3]
```

`[3, 2, 1]` giảm dần: 3 > 2 và 2 > 1 đúng, mỗi tầng chỉ gọi một lần, tổng **3 lời gọi**.

```
[3,2,1] ── [2,1] ── [1]
```

## 3. Số lời gọi đo được (mã gốc, biến đếm toàn cục)

| Độ dài n | Tăng dần | Giảm dần | 2ⁿ − 1 |
|---|---|---|---|
| 10 | 1.023 | 10 | 1.023 |
| 15 | 32.767 | 15 | 32.767 |
| 20 | 1.048.575 | 20 | 1.048.575 |

Tăng dần: phần tử đầu luôn nhỏ hơn phần còn lại nên điều kiện sai, hàm gọi lần hai, số lời gọi `T(n) = 2T(n−1) + 1 = 2ⁿ − 1`. Giảm dần: phần tử đầu lớn hơn, điều kiện đúng ngay, hàm trả về mà không gọi lần hai, chỉ có n lời gọi.

Đo thời gian: n = 20 mất khoảng 0,19 giây, n = 22 mất khoảng 0,78 giây, cứ thêm một phần tử thì gấp đôi. Với n = 30 ước tính hơn 200 giây nên chương trình như "đứng yên".

## 4. Sửa phần ghép

Gọi một lần, lưu vào biến rồi dùng lại:

```python
largest_of_rest = largest(transactions[1:])
if transactions[0] > largest_of_rest:
    return transactions[0]
return largest_of_rest
```

Sau khi sửa, list dài n cần đúng **n lời gọi** (đã đo: n = 10, 15, 20, 30, 300 đều cho n), thời gian **O(n) lời gọi**. 30 giao dịch tăng dần chạy trong khoảng 0,015 ms.

## 5. Lát cắt `transactions[1:]`

Lời gọi trên list dài k sao chép k − 1 phần tử. Với list dài n, các lát cắt dài n−1, n−2, ..., 1 nên tổng số phần tử sao chép là **n(n−1)/2**, tức O(n²).

Với vài trăm giao dịch thì không đáng kể: n = 300 sao chép 44.850 phần tử, đo được 0,16 ms; n = 900 sao chép 404.550 phần tử, khoảng 3 ms. Giới hạn thực tế khác là độ sâu đệ quy: Python mặc định cho khoảng 1.000 tầng, list vài nghìn phần tử sẽ báo `RecursionError`. Đề nói tối đa vài trăm giao dịch nên không ảnh hưởng.

## 6. Bốn bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi |
|---|---|---|
| Rỗng | `[]` | `None` |
| Một phần tử | `[75000]` | `75000` |
| Tăng dần | `[10000, 20000, 30000, 40000]` | `40000` |
| Hai giá trị bằng nhau và lớn nhất | `[50000, 90000, 20000, 90000]` | `90000` |

## 7. Ba câu hỏi đệ quy

1. **Trường hợp cơ sở:** list rỗng trả về `None`, một phần tử trả về chính nó. Đúng.
2. **Phần ghép:** lớn nhất của cả list là số lớn hơn giữa phần tử đầu và lớn nhất của phần còn lại. Khi bằng nhau thì trả về một trong hai, giá trị như nhau. Đúng.
3. **Tiến về cơ sở:** mỗi lần gọi trên `transactions[1:]`, ngắn hơn đúng một phần tử, cuối cùng còn một phần tử. Đúng.