# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

Với list `["A", "B", "C", "D", "E", "F"]` (`n = 6`):

- `pop(0)`: xóa `"A"`, 5 phần tử sau dồn sang trái 1 vị trí (`B→0, C→1, D→2, E→3, F→4`).
- `pop(5)`: xóa `"F"` ở cuối list, không có phần tử nào sau nó phải dịch.
- `insert(0, x)`: chèn `x` vào đầu, cả 6 phần tử dồn sang phải 1 vị trí (`A→1, B→2, C→3, D→4, E→5, F→6`).
- `insert(6, x)`: chèn `x` vào cuối list, 6 phần tử đầu giữ nguyên vị trí, không dịch phần tử nào.

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| `pop(0)` | `B, C, D, E, F` (dồn trái) | 5 (`n - i - 1`) | 6 (`n - i`, sai +1) |
| `pop(5)` | Không có | 0 (`n - i - 1`) | 1 (`n - i`, sai +1) |
| `insert(0, x)` | `A, B, C, D, E, F` (dồn phải) | 6 (`n - i`) | 5 (`n - i - 1`, sai -1) |
| `insert(6, x)` | Không có | 0 (`n - i`) | -1 (`n - i - 1`, sai -1) |

## 2. pop(-1)

- Mã hiện tại không quy đổi chỉ số âm mà thay thẳng `i = -1` vào công thức sai `n - i`, ra `6 - (-1) = 7`.
- Trước khi áp dụng công thức `n - i - 1`, chỉ số `-1` phải được đổi sang chỉ số dương: `i = -1 + n = -1 + 6 = 5`. Khi đó số tham chiếu dịch là `6 - 5 - 1 = 0`.

## 3. insert(99, x)

- Mã hiện tại kẹp `99` về `n = 6`, nhưng dùng công thức sai `n - i - 1`, nên tính ra `6 - 6 - 1 = -1` (ra số âm).
- Kẹp chỉ số (`i = 6`) rồi áp dụng công thức đúng `n - i` thì kết quả là `6 - 6 = 0`.
- Ngoài ra, mã cũ cũng chưa đổi và kẹp các chỉ số âm (như `-2` hay `-99`) về khoảng `[0, n]`.

## 4. queue_cost: vì sao gấp đôi; công thức đóng

- Mã hiện tại tính `k * shift_cost("pop", n, 0)`: vừa giữ nguyên kích thước `n` cho cả `k` lần (không giảm 1 người sau mỗi lần phục vụ), vừa lấy sai chi phí mỗi lần là `n` thay vì `n - 1`. Với `k = n`, mã cũ tính ra $n^2 = 200\,000^2 = 40\,000\,000\,000$.
- Thực tế, lần thứ `t` (từ `0` đến `k - 1`) hàng chỉ còn `n - t` người nên chỉ dịch `n - t - 1` tham chiếu.
- Công thức đóng khi phục vụ hết hàng (`k = n`):
  $$\sum_{t=0}^{n-1} (n - t - 1) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2}$$
- So sánh: $n^2$ lớn hơn $\frac{n(n - 1)}{2}$ hơn gấp đôi (khi `n = 200.000`, `40.000.000.000` so với `19.999.900.000`).

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

- **Phục vụ bằng `pop(0)` (`n` lần):** tổng số tham chiếu phải dịch là $\frac{200\,000 \times 199\,999}{2} = 19\,999\,900\,000$ (gần 20 tỷ lượt). Độ phức tạp: $O(n^2)$.
- **Đảo hàng một lần rồi phục vụ bằng `pop()` (`n` lần):** đảo ngược list tại chỗ (`reverse()`) tốn `n // 2 = 100.000` lần đổi chỗ (tương ứng `n = 200.000` lần ghi tham chiếu), sau đó `200.000` lần `pop()` ở cuối dịch `0` tham chiếu. Độ phức tạp: $O(n)$.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| List rỗng: `shift_cost("pop", 0, 0)` | `ValueError("chỉ số không hợp lệ")` | `ValueError("chỉ số không hợp lệ")` |
| List rỗng: `queue_cost(0, 3)` | `0` | `0` |
| Chỉ số `-n`: `shift_cost("pop", 6, -6)` | `5` | `5` |
| Insert chỉ số rất âm: `shift_cost("insert", 6, -99)` | `6` | `6` |
| `k` lớn hơn `n`: `queue_cost(5, 9)` | `10` (`4 + 3 + 2 + 1 + 0`) | `10` |
