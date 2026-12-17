
# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến            | groups sau chuyến                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| CX101 - Ba Đình  | `{'Ba Đình': ['CX101'], 'Cầu Giấy': ['CX101'], 'Hai Bà Trưng': ['CX101']}`                                                                                                                                 |
| CX102 - Cầu Giấy | `{'Ba Đình': ['CX101', 'CX102'], 'Cầu Giấy': ['CX101', 'CX102'], 'Hai Bà Trưng': ['CX101', 'CX102']}`                                                                                                      |
| CX103 - Ba Đình  | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103']}`                                                                           |
| CX104 - Long Biên | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103'], 'Khác': ['CX104']}`                                                       |
| CX105 - Cầu Giấy | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105'], 'Khác': ['CX104']}`                            |
| CX106 - Ba Đình  | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX104']}` |
| CX107 - Gia Lâm   | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX107']}` |

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` gán cùng một đối tượng list vào tất cả khóa, không tạo list mới cho từng khóa. Vì vậy `append()` ở một quận làm thay đổi list mà các quận còn lại cùng tham chiếu.

Cần khởi tạo mỗi giá trị bằng một list mới:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa "Khác"

Dòng gây mất chuyến trước là:

```python
groups["Khác"] = [code]
```

Mỗi chuyến ngoài danh sách lại gán một list mới, ghi đè list cũ nên cuối cùng chỉ còn chuyến cuối.

Sửa bằng `setdefault`:

```python
groups.setdefault("Khác", []).append(code)
```

Có thể sửa tương đương bằng `if "Khác" not in groups: groups["Khác"] = []` rồi `groups["Khác"].append(code)`. Hai cách đều có độ phức tạp thời gian O(1) trung bình cho mỗi lần kiểm tra/tạo khóa và thêm phần tử; tổng thể không khác nhau về Big-O.

## 4. max(groups, key=len) so sánh gì

`max(groups, key=len)` duyệt các khóa của dict và so sánh độ dài tên quận, không so sánh số chuyến trong list. Với kịch bản, `Hai Bà Trưng` có tên dài nhất nên mã cũ chọn quận này dù danh sách của nó rỗng.

Cách đúng là duyệt các cặp `district, codes`, so sánh `len(codes)` và lưu quận có số chuyến lớn nhất.

## 5. Quy tắc khi bằng nhau

Dùng điều kiện `>` khi cập nhật quận đông nhất. Khi hai quận có cùng số chuyến, quận xuất hiện trước trong dict được giữ lại. Nếu đổi thành `>=`, quận xuất hiện sau sẽ thay quận trước và được chọn khi bằng số chuyến.

Đặc tả cần quy định rõ cách xử lý khi bằng nhau để kết quả ổn định, có thể dự đoán và không phụ thuộc vào việc vô tình thay đổi cách duyệt.

## 6. Độ phức tạp

Gọi `n` là số chuyến và `k` là số quận theo dõi.

- Khởi tạo dict có một list riêng cho từng quận: O(k).
- Với mỗi chuyến, `district in groups` là kiểm tra khóa dict, có độ phức tạp O(1) trung bình.
- `append()` vào list nhóm có độ phức tạp O(1) trung bình/amortized.
- `setdefault("Khác", [])` có độ phức tạp O(1) trung bình.
- `busiest()` duyệt từng quận và lấy độ dài list, có độ phức tạp O(k) với k là số nhóm.

Vì vậy `group_by_district()` có độ phức tạp thời gian **O(n + k)** trung bình và bộ nhớ O(n + k). Không nên kiểm tra `district in districts` vì `districts` là list, phép tìm kiếm tốn O(k); dùng `district in groups` là kiểm tra khóa dict, trung bình O(1), đồng thời `groups` đã chứa đúng các quận cần theo dõi.

## 7. Thứ tự khóa

Các khóa quận theo dõi giữ đúng thứ tự trong `districts` vì dict giữ thứ tự chèn. Khóa `Khác` chỉ được tạo khi gặp chuyến ngoài danh sách và được thêm bằng `setdefault`, nên nó được thêm sau các khóa theo dõi và luôn đứng cuối. Không cần sắp xếp lại dict.

## 8. Bộ dữ liệu thử

| Dữ liệu                                                                                                                             | Kết quả mong đợi                                                                                                             | Sau khi sửa                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `trips=[]`, `districts=['Ba Đình', 'Cầu Giấy']`                                                                               | `{'Ba Đình': [], 'Cầu Giấy': []}`; không có `Khác`; đông nhất là `Ba Đình` do bằng nhau, lấy quận trước. | Đạt: hai list rỗng riêng, không có `Khác`; `busiest()` trả `Ba Đình`. |
| `trips=[('CX1','Long Biên'), ('CX2','Gia Lâm')]`, `districts=['Ba Đình','Cầu Giấy']`                                        | `{'Ba Đình': [], 'Cầu Giấy': [], 'Khác': ['CX1','CX2']}`.                                                                 | Đạt: cả hai chuyến được giữ trong `Khác`.                                  |
| `trips=[('CX1','Ba Đình'), ('CX2','Long Biên')]`, `districts=[]`                                                               | `{'Khác': ['CX1','CX2']}`.                                                                                                    | Đạt: chỉ có khóa `Khác` chứa hai chuyến.                                    |
| `trips=[('CX1','Ba Đình'), ('CX2','Cầu Giấy')]`, `districts=['Ba Đình','Cầu Giấy']`                                       | Hai quận cùng có 1 chuyến; `busiest()` trả `Ba Đình`.                                                                 | Đạt: điều kiện `>` giữ quận đứng trước.                                  |
| `trips=[('CX1','Ba Đình'), ('CX2','Ba Đình'), ('CX3','Cầu Giấy')]`, `districts=['Hai Bà Trưng','Ba Đình','Cầu Giấy']` | `Hai Bà Trưng` có tên dài nhất nhưng 0 chuyến; `busiest()` trả `Ba Đình` vì có 2 chuyến.                     | Đạt: so sánh số phần tử trong list, không so độ dài tên quận.             |
