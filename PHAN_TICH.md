# Phân tích và thiết kế: báo cáo giao dịch VPBank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số giao dịch | Lựa chọn `"1"` (`str`) | `Đang có <số> giao dịch.` | Không có |
| 2. Thêm giao dịch | `customer_text` (`str`), `amount_text` (`str`) | `Đã thêm giao dịch của <MÃ>.` (chuẩn hóa chữ hoa, bỏ khoảng trắng) | `Lỗi: Mã khách phải là KH và 2 đến 6 chữ số` (khi sai định dạng `KH` + 2–6 chữ số); `Lỗi: Số tiền phải là số nguyên dương` (khi là `0`, số âm, số thực, rỗng hoặc chữ) |
| 3. Báo cáo khách giao dịch nhiều lần | `k_text` (`str`) → ép kiểu `int` qua `parse_k` | Mỗi khách đạt ngưỡng in `<MÃ>: <số> giao dịch, <tiền>đ` (có dấu `.` phân cách nghìn); hoặc `Không có khách nào đạt ngưỡng.` | `Lỗi: Ngưỡng phải là số nguyên từ 1 trở lên` (khi `k` là `0`, số âm, số thực, chuỗi không phải số nguyên dương); khách có giao dịch lỗi (`<= 0`) đứng đầu vẫn giữ vị trí xuất hiện đầu tiên khi đạt ngưỡng |
| 4. Đo bản cũ và bản mới | Lựa chọn `"4"` (`str`) | Bảng `n \| bản cũ (ms) \| bản mới (ms)` cho `n = 2000, 4000, 8000` (`k = 3`) | Không có |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Đã xuất báo cáo. Tạm biệt!` rồi kết thúc vòng lặp | Lựa chọn khác `1–5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo transactions = make_transactions()
Lặp vô hạn:
    Hiển thị menu chính (show_menu)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        In "Đang có {len(transactions)} giao dịch."
    Ngược lại nếu choice == "2":
        Đọc customer_text, amount_text
        try:
            code = add_transaction(transactions, customer_text, amount_text)
            In "Đã thêm giao dịch của {code}."
        except ValueError as error:
            In "Lỗi: {error}"
    Ngược lại nếu choice == "3":
        Đọc k_text
        try:
            k = parse_k(k_text)
            rows = report_fast(transactions, k)
            Nếu rows rỗng: in "Không có khách nào đạt ngưỡng."
            Ngược lại: in từng dòng "{code}: {count} giao dịch, {format_vnd(total)}đ"
        except ValueError as error:
            In "Lỗi: {error}"
    Ngược lại nếu choice == "4":
        In tiêu đề "n | bản cũ (ms) | bản mới (ms)"
        Với mỗi (n, t_slow, t_fast) trong benchmark((2000, 4000, 8000)):
            In "{n} | {t_slow:.1f} | {t_fast:.2f}"
    Ngược lại nếu choice == "5":
        In "Đã xuất báo cáo. Tạm biệt!"
        Thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Số đo trên máy của bạn

| n | bản cũ (ms) | bản mới (ms) |
|---|---|---|
| 2000 | 172.1 | 1.30 |
| 4000 | 692.6 | 2.96 |
| 8000 | 2793.4 | 7.75 |

## 4. Phân tích `report_slow`

Gọi $n$ là số giao dịch và $m$ là số mã khách hàng phân biệt ($m \le n$).

1. **Vòng lặp thu thập danh sách khách (`customers`)**:
   - Duyệt $n$ giao dịch. Với mỗi giao dịch, thực hiện `code not in customers`.
   - Vì `customers` là `list`, phép kiểm tra `in` phải duyệt tuyến tính qua các phần tử đã thêm ($0, 1, 2, \dots, m-1$ phép so sánh).
   - Tổng số phép so sánh trong trường hợp xấu nhất (hoặc khi các khách phân bố đều): $O(n \cdot m)$.
2. **Vòng lặp tính số giao dịch và tổng tiền cho từng khách**:
   - Vòng ngoài lặp $m$ lần (mỗi mã khách trong `customers`).
   - Vòng trong duyệt lại toàn bộ $n$ giao dịch và so sánh `customer.strip().upper() == code`.
   - Tổng số phép so sánh: đúng $m \cdot n$ phép so sánh chuỗi.

- **Độ phức tạp thời gian**: $O(n \cdot m)$. Trong `workload(n)` với $m = n / 4$, độ phức tạp trở thành $O(n^2 / 4) = O(n^2)$. Điều này khớp với số đo thực tế: khi $n$ tăng gấp đôi (2000 → 4000 → 8000), thời gian bản cũ tăng xấp xỉ **4 lần** (172.1 ms → 692.6 ms → 2793.4 ms).
- **Vì sao `code not in customers` cũng tốn kém**: `list` trong Python không có chỉ mục băm (hash table), nên mỗi lần gọi `not in` phải so sánh tuần tự từ đầu danh sách đến khi thấy hoặc hết danh sách ($O(m)$ mỗi lần gọi, không phải $O(1)$ như `dict` hoặc `set`).

## 5. Thiết kế `report_fast`

- **Ý tưởng**: Sử dụng một `dict` tên `stats` ánh xạ `mã khách -> [số giao dịch hợp lệ, tổng tiền]`.
  - Từ Python 3.7+, `dict` đảm bảo giữ nguyên thứ tự chèn khóa (insertion order).
  - Dùng `stats.setdefault(code, [0, 0])` ngay cả khi giao dịch lỗi (`amount <= 0`), nhờ đó khách có giao dịch lỗi đứng đầu vẫn giữ đúng vị trí xuất hiện lần đầu.
  - Chỉ tăng `entry[0]` (count) và `entry[1]` (total) khi `amount > 0`.
  - Sau một lượt duyệt duy nhất qua `transactions`, duyệt `stats.items()` để lọc các khách có `count >= k`.

- **Trạng thái `stats` sau mỗi giao dịch mẫu**:

| Bước | Giao dịch | `stats` |
|---|---|---|
| 1 | `("KH01", 500000)` | `{"KH01": [1, 500000]}` |
| 2 | `("KH02", 120000)` | `{"KH01": [1, 500000], "KH02": [1, 120000]}` |
| 3 | `("kh01 ", 300000)` | `{"KH01": [2, 800000], "KH02": [1, 120000]}` |
| 4 | `("KH03", 0)` | `{"KH01": [2, 800000], "KH02": [1, 120000], "KH03": [0, 0]}` |
| 5 | `("KH02", 80000)` | `{"KH01": [2, 800000], "KH02": [2, 200000], "KH03": [0, 0]}` |
| 6 | `("KH01", 200000)` | `{"KH01": [3, 1000000], "KH02": [2, 200000], "KH03": [0, 0]}` |
| 7 | `("KH04", 1000000)` | `{"KH01": [3, 1000000], "KH02": [2, 200000], "KH03": [0, 0], "KH04": [1, 1000000]}` |
| 8 | `("KH03", 50000)` | `{"KH01": [3, 1000000], "KH02": [2, 200000], "KH03": [1, 50000], "KH04": [1, 1000000]}` |
| 9 | `("KH02", -5000)` | `{"KH01": [3, 1000000], "KH02": [2, 200000], "KH03": [1, 50000], "KH04": [1, 1000000]}` |
| 10 | `("KH02", 70000)` | `{"KH01": [3, 1000000], "KH02": [3, 270000], "KH03": [1, 50000], "KH04": [1, 1000000]}` |

- **Độ phức tạp thời gian**: $O(n + m) = O(n)$ (trung bình truy cập/cập nhật `dict` là $O(1)$).
- **Độ phức tạp không gian**: $O(m)$ để lưu `stats` và danh sách kết quả.

## 6. Nghiên cứu mở rộng

### `collections.defaultdict` và `collections.Counter`
- **`collections.defaultdict(default_factory)`**: Là lớp con của `dict`, tự động tạo giá trị mặc định bằng `default_factory()` khi truy cập khóa chưa tồn tại mà không gây `KeyError`, đồng thời tránh phải khởi tạo list `[0, 0]` ở mỗi vòng lặp như `dict.setdefault(code, [0, 0])`.
- **`collections.Counter`**: Là lớp con của `dict` chuyên dùng để đếm tần suất phần tử băm được; cung cấp phương thức `most_common(k)` trả về danh sách `k` phần tử có số lượng lớn nhất theo thứ tự giảm dần.

### Kết quả thực nghiệm `nghien_cuu.py` (400.000 giao dịch, `k = 4`)

| Phương pháp | Thời gian (ms) | Khớp kết quả `report_fast` |
|---|---|---|
| `dict` + `setdefault` | 778.61 | Có (`True`) |
| `collections.defaultdict` | 514.01 | Có (`True`) |
| `collections.Counter` + `totals` | 1019.67 | Có (`True`) |

- **3 khách nhiều giao dịch hợp lệ nhất (`most_common(3)`)**: `KH00000: 4`, `KH00001: 4`, `KH00002: 4`.
- **Nhận xét**: `defaultdict` nhanh nhất vì chỉ tạo list `[0, 0]` khi khóa mới xuất hiện (khác với `setdefault` luôn đánh giá biểu thức `[0, 0]` ở mọi lượt lặp trước khi gọi hàm). `Counter + totals` chậm hơn vì phải duy trì hai bảng băm riêng biệt.

### Nguồn tham khảo
- Python Documentation — `collections`: Container datatypes (`Counter`, `defaultdict`).
- Hỏi đáp và tổng hợp benchmark thực tế trên máy chạy Python (hỗ trợ bởi AI).
