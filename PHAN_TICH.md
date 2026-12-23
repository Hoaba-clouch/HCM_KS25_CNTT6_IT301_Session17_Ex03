# Phân tích lỗi: báo cáo số phép so sánh

## 1. Chạy tay merge_dem hiện tại

Chạy tay `merge_dem([10, 14, 29], [13, 37])` trên mã hiện tại:

| Vòng | Cặp so sánh | Nhánh | dem sau vòng |
|---|---|---|---|
| `1` | `(10, 13)` | `if` (`10 <= 13`, lấy bên trái) | `1` |
| `2` | `(14, 13)` | `else` (`14 > 13`, lấy bên phải) | `1` (bị bỏ sót!) |
| `3` | `(14, 37)` | `if` (`14 <= 37`, lấy bên trái) | `2` |
| `4` | `(29, 37)` | `if` (`29 <= 37`, lấy bên trái) | `3` |

- Hàm hiện tại trả về **`3`**, nhưng thực tế đã thực hiện **`4`** phép so sánh.

## 2. Lỗi đặt bộ đếm

- Dòng `dem += 1` (dòng 9) nằm **bên trong nhánh `if left[i] <= right[j]:`**, nên mọi phép so sánh rơi vào nhánh `else:` (khi phần tử bên phải nhỏ hơn) đều **bị bỏ sót không đếm**.
- **Cách sửa bằng một dòng:** Đưa `dem += 1` ra **trước** câu lệnh `if`, ngay đầu thân vòng `while`:

```python
    while i < len(left) and j < len(right):
        dem += 1
        if left[i] <= right[j]:
            ...
```

## 3. Cây chia 5 chuyến và các lần trộn bị bỏ sót

Với `[290, 250, 310, 250, 275]`:

```text
                [290, 250, 310, 250, 275]  -- trộn cuối: 4 so sánh
                   /                \
         [290, 250]                  [310, 250, 275]  (BỊ BỎ SÓT: không cộng dem_right)
         (trộn: 1 so sánh)             /         \
          /        \              [310]       [250, 275]  (BỊ BỎ SÓT)
      [290]       [250]                       (trộn: 1 so sánh)
                                               /        \
                                           [250]       [275]
```

*(Các lần trộn bị mã hiện tại bỏ sót: toàn bộ nhánh phải gồm `merge([250], [275])` = `1` so sánh và `merge([310], [250, 275])` = `2` so sánh.)*

## 4. Lỗi cộng số đếm

- Dòng `return merged, dem_left + dem_merge` (dòng 28) đã **bỏ quên `dem_right`**.
- **Hệ quả:** Ở mỗi tầng đệ quy, toàn bộ số phép so sánh của cây con bên phải bị vứt bỏ, nên hàm chỉ cộng dồn dọc theo **nhánh trái ngoài cùng** (`n/2 + n/4 + n/8 + ... ≈ n`) kết hợp với lần trộn từng nửa bên trái, dẫn đến tổng chỉ còn cỡ `n` (khi `n` tăng gấp đôi, số đếm chỉ tăng `~2,01` lần như thuật toán `O(n)`).
- Sửa thành `return merged, dem_left + dem_right + dem_merge`.

## 5. Số đếm sau khi sửa

- Sau khi sửa cả `merge_dem` và `merge_sort_dem`, số phép so sánh cho 5 chuyến `[290, 250, 310, 250, 275]` là **`8`**.
- Đối chiếu với cây chia ở câu 3: `1` (trộn `[290]` và `[250]`) + `1` (trộn `[250]` và `[275]`) + `2` (trộn `[310]` và `[250, 275]`) + `4` (trộn `[250, 290]` và `[250, 275, 310]`) = **`8`** (khớp hoàn toàn).

## 6. Trần số tầng × n

- Chia đôi `4.000` đến `1` (`4000 -> 2000 -> 1000 -> 500 -> 250 -> 125 -> 62 -> 31 -> 15 -> 7 -> 3 -> 1`) có **`12` tầng** (`2^11 = 2048 < 4000 <= 4096 = 2^12`).
- Trần lý thuyết `số tầng × n = 12 × 4.000 =` **`48.000`** phép so sánh.
- Số đếm thật đo được là **`42.768`**, nằm dưới trần `48.000 - 42.768 =` **`5.232`** phép so sánh (thấp hơn khoảng `10,9%`).

## 7. Vì sao không tính phần nối đuôi

- Phần nối đuôi (`result.extend(left[i:])`, `result.extend(right[j:])`) chỉ sao chép trực tiếp các phần tử còn sót của một nửa khi nửa kia đã hết, **không thực hiện phép so sánh giữa hai phần tử dữ liệu nào**, nên không tính vào số phép so sánh.
- Nếu cộng thêm cả số phần tử nối đuôi ở mỗi lần trộn trên 5 chuyến (mỗi lần trong 4 lần trộn đều nối đuôi đúng `1` phần tử cuối), tổng số đếm sẽ thành `8 + 4 =` **`12`**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Số đếm mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Một bên rỗng: `merge_dem([], [1, 2])` | `0` | `([1, 2], 0)` |
| Bên trái hết trước: `merge_dem([1, 2], [3, 4])` | `2` | `([1, 2, 3, 4], 2)` |
| Bên phải hết trước: `merge_dem([5, 6], [1, 2, 3])` | `3` | `([1, 2, 3, 5, 6], 3)` |
| Có phần tử bằng nhau: `merge_dem([10, 20], [10, 15])` | `3` | `([10, 10, 15, 20], 3)` |
