# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi | Số cách |
|---|---|---|
| 2 | 1+1; 2 | 2 |
| 3 | 1+1+1; 1+2; 2+1 | 3 |
| 4 | 1+1+1+1; 1+1+2; 1+2+1; 2+1+1; 2+2 | 5 |

Cơ sở đúng: `route_count(0) = 1` (đã ở đích, có đúng 1 cách là không đi) và `route_count(1) = 1` (chỉ có cách tiến 1 ô). Số ô âm thì `0` cách.

`return cells` sai ở chỗ: nó trả về chính số ô, nên bản đồ 0 ô ra `0` (đúng phải là `1`), và số ô âm ra số âm (đúng phải là `0`). Chỉ có `route_count(1) = 1` là trùng hợp đúng.

Kiểm lại bằng công thức: `route_count(2) = route_count(1) + route_count(0) = 1 + 1 = 2`, khớp với bảng liệt kê tay. Mã gốc có `route_count(0) = 0` nên ra `1 + 0 = 1`, sai.

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

Ba câu hỏi kiểm tra là ba mục đầu của `kiem_tra.py` (1 đến 5 ô, 0 ô, số ô âm). Chạy trên mã gốc, cả ba đều CHƯA ĐẠT:

| Câu hỏi | Mã gốc ra | Mong đợi |
|---|---|---|
| Bản đồ 1 đến 5 ô | `[1, 1, 2, 3, 5]` | `[1, 2, 3, 5, 8]` |
| Bản đồ 0 ô | `0` | `1` |
| Số ô âm (`-3`) | `-3` | `0` |

Nguyên nhân chung là dòng `if cells <= 1: return cells`. Nó trả về chính số ô, nên:

- `route_count(0)` ra 0 (đúng phải là 1) và `route_count(1)` ra 1 (đúng).
- Vì cơ sở là 0 và 1 thay vì 1 và 1, toàn bộ dãy bị lệch một vị trí: mã gốc ra dãy Fibonacci chuẩn `0, 1, 1, 2, 3, 5, 8...`, còn đáp án đúng là `1, 1, 2, 3, 5, 8...`.
- **Với `cells` âm, hàm trả về chính số âm đó** (`route_count(-3) = -3`, `route_count(-1) = -1`...). Số cách đi không thể âm, và bản đồ có âm ô thì không có cách đi nào, nên phải ra `0`.

Câu thứ tư (80 ô trong 2 giây) cũng CHƯA ĐẠT nhưng vì lý do khác: quá chậm (xem mục 4).

## 3. Cây lời gọi route_count(5)

Giá trị ghi bên cạnh là kết quả của bản đã sửa (hình dạng cây giống hệt mã gốc vì cả hai dừng ở `cells <= 1`):

```
route_count(5) = 8
├── route_count(4) = 5
│   ├── route_count(3) = 3
│   │   ├── route_count(2) = 2
│   │   │   ├── route_count(1) = 1
│   │   │   └── route_count(0) = 1
│   │   └── route_count(1) = 1
│   └── route_count(2) = 2
│       ├── route_count(1) = 1
│       └── route_count(0) = 1
└── route_count(3) = 3
    ├── route_count(2) = 2
    │   ├── route_count(1) = 1
    │   └── route_count(0) = 1
    └── route_count(1) = 1
```

Tổng cộng 15 lời gọi, nhưng chỉ có 6 giá trị khác nhau (0 đến 5). **`route_count(3)` xuất hiện 2 lần, `route_count(2)` xuất hiện 3 lần**, `route_count(1)` 5 lần, `route_count(0)` 3 lần. Cùng một bài toán con bị giải đi giải lại.

## 4. Số lời gọi đo được

Đo bằng một biến đếm toàn cục `so_loi_goi`. Đoạn mã dùng để đo (mã gốc, chỉ thêm các dòng đếm; đã chạy cho ra đúng các số trong bảng, và không giữ lại trong `li_xi.py` sau khi sửa):

```python
so_loi_goi = 0


def route_count(cells):
    global so_loi_goi
    so_loi_goi += 1
    if cells <= 1:
        return cells
    return route_count(cells - 1) + route_count(cells - 2)


for n in (10, 20, 25):
    so_loi_goi = 0
    route_count(n)
    print(n, so_loi_goi)
```

Kết quả:

| n | Số lời gọi |
|---|---|
| 10 | 177 |
| 20 | 21.891 |
| 25 | 242.785 |

Mỗi lần n tăng thêm 1, số lời gọi nhân lên khoảng 1,618 lần. Công thức: số lời gọi của `route_count(n)` bằng `2·F(n+1) − 1` với F là dãy Fibonacci. Các mốc lớn hơn: n=30 có 2.692.537 lời gọi, n=35 có 29.860.703, n=40 có 331.160.281, n=80 có khoảng 7,6 × 10^16.

Vì sao bản đồ 40 ô đứng yên: chương trình không bị lặp vô hạn, nó chỉ làm một số lượng lời gọi khổng lồ (hơn 331 triệu) vì cùng một ô bị tính đi tính lại như ở cây mục 3. Khi chạy thử, `route_count(40)` của mã gốc mất khoảng 8 giây trên máy kiểm tra của tôi, và sẽ lâu hơn trên máy chậm hơn. Điều đáng sợ là tốc độ tăng: thêm 1 ô thì thời gian nhân khoảng 1,6 lần. Từ đó ước tính 80 ô cần khoảng 10^9 giây, tức cỡ một thế kỷ, nên coi như không bao giờ xong.

## 5. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O

Cách chọn: ghi nhớ kết quả (memoization). Dùng từ điển `_da_tinh` để lưu số cách đi của từng số ô đã tính. Lần sau gặp lại đúng số ô đó thì lấy từ từ điển ra, không đệ quy xuống nữa. Cấu trúc đệ quy giữ nguyên, chỉ thêm 3 dòng.

Số lần tính thật sự với `route_count(80)`: **79 lần** (mỗi ô từ 2 đến 80 chỉ tính đúng 1 lần, bằng 1 phép cộng; hai ô 0 và 1 là cơ sở nên không phải tính). Tổng cộng có 159 lời gọi (gồm cả những lần chỉ tra từ điển). Trước khi sửa là khoảng 7,6 × 10^16 lời gọi. Thời gian đo được: dưới 1 phần nghìn giây.

Big-O:

- **Thời gian: O(n)** (trước khi sửa là O(φ^n) ≈ O(1,618^n)), vì mỗi ô chỉ tính một lần.
- Bộ nhớ: O(n), gồm từ điển n phần tử và ngăn xếp đệ quy sâu n tầng.

Hạn chế: vì vẫn đệ quy nên n cỡ hàng nghìn sẽ chạm giới hạn đệ quy mặc định 1000 của Python (đã thử n=2000 và bị `RecursionError`). Bản đồ trò chơi thực tế không lớn như vậy; nếu cần thì có thể dùng vòng lặp từ 2 lên n, chỉ nhớ hai giá trị gần nhất, khi đó thời gian O(n) và bộ nhớ O(1).

## 6. Bộ dữ liệu thử

Ba bộ dữ liệu thử chính. Kết quả mong đợi tính độc lập với mã (liệt kê tay ở mục 1 và vét cạn bằng chương trình), cột cuối là kết quả chạy thật của `li_xi.py` đã sửa:

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bản đồ 0 ô: `route_count(0)` | 1 | 1 |
| Bản đồ 4 ô: `route_count(4)` | 5 | 5 |
| Số ô âm: `route_count(-3)` | 0 | 0 |

Mã gốc ra lần lượt `0`, `3` và `-3` cho ba bộ này, nên cả ba đều bắt được lỗi.

Thử thêm để chắc chắn:

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| -1 | 0 | 0 |
| 1 | 1 | 1 |
| 2 | 2 | 2 |
| 3 | 3 | 3 |
| 5 | 8 | 8 |
| 10 | 89 | 89 |
| 40 | 165.580.141 | 165580141 |
| 80 | 37.889.062.373.143.906 | 37889062373143906 |