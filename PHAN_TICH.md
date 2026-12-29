# Phân tích và thiết kế: ghép phụ kiện theo ngân sách

## 1. Input / Output

| Chức năng | Input | Output khi thành công | Trường hợp biên / lỗi |
|---|---|---|---|
| 1. Xem danh mục | Không có; dùng danh mục hiện tại | In từng phụ kiện theo thứ tự giá, mã; cuối cùng `Có n phụ kiện` | Danh mục rỗng vẫn in `Có 0 phụ kiện` |
| 2. Ghép vừa đúng | Ngân sách dạng số nguyên 1.000–50.000.000; dấu chấm ngăn cách được chấp nhận | In cặp và số lần tính tổng, hoặc thông báo không có cặp cùng số bước | Với 180.000đ, chỉ có một món 90.000đ nên không được ghép món với chính nó; trả không có cặp sau 7 bước |
| 3. Ghép sát nhất | Ngân sách cùng quy tắc chức năng 2 | Cặp có tổng lớn nhất không vượt ngân sách và số tiền dư | Với 200.000đ, danh mục mẫu không đủ mua hai món; danh mục 0 hoặc 1 món trả `không đủ mua hai món` |
| 4. Thêm phụ kiện | Giá, mã dạng FS và 3 chữ số, tên 1–40 ký tự | Thêm vào đúng thứ tự `(giá, mã)`, in vị trí bắt đầu từ 1 | Giá sai, mã sai/trùng hoặc tên sai báo lỗi; danh mục và tập mã không đổi |
| 5. Thoát | Không có | In số phụ kiện hiện có và lời chào tạm biệt | Dừng vòng lặp |

## 2. Luồng chương trình

```text
tạo danh mục mẫu và tập mã
lặp:
    in menu, đọc lựa chọn
    nếu xem danh mục: in các món và số lượng
    nếu ghép đúng hoặc ghép sát:
        đọc, kiểm tra ngân sách
        gọi hàm nghiệp vụ tương ứng; in kết quả
        nếu ValueError: in "Lỗi: " + nội dung lỗi
    nếu thêm:
        đọc giá, mã, tên; gọi add_item; in vị trí
        nếu ValueError: in "Lỗi: " + nội dung lỗi
    nếu thoát: in số lượng, break
    nếu lựa chọn khác: in hướng dẫn chọn lại
```

## 3. `exact_pair`: hai con trỏ

Đặt `lo = 0`, `hi = n - 1`; chỉ xét khi `lo < hi` để hai món là hai vị trí khác nhau. Mỗi vòng tính tổng đúng một lần và tăng bộ đếm bước.

1. Nếu tổng bằng ngân sách, trả cặp `(catalog[lo], catalog[hi])` và số bước.
2. Nếu tổng nhỏ hơn ngân sách, tăng `lo` để thử món rẻ hơn kế tiếp.
3. Nếu tổng lớn hơn ngân sách, giảm `hi` để thử món đắt rẻ hơn.
4. Nếu hai con trỏ gặp nhau, trả `(None, steps)`.

Lưu đồ dạng chữ: `lo < hi?` — không → kết thúc; có → tính tổng → bằng → trả cặp; nhỏ hơn → `lo += 1`; lớn hơn → `hi -= 1`; quay lại điều kiện.

| Ngân sách 800.000đ | `lo` | `hi` | Giá | Tổng | Hành động |
|---:|---|---|---|---:|---|
| 1 | FS204 90.000 | FS205 890.000 | 90.000 + 890.000 | 980.000 | Dịch `hi` |
| 2 | FS204 90.000 | FS202 650.000 | 90.000 + 650.000 | 740.000 | Dịch `lo` |
| 3 | FS201 150.000 | FS202 650.000 | 150.000 + 650.000 | 800.000 | Trả cặp |

| Ngân sách 180.000đ | `lo` | `hi` | Tổng | Hành động |
|---:|---|---|---:|---|
| 1 | FS204 | FS205 | 980.000 | `hi -= 1` |
| 2 | FS204 | FS202 | 740.000 | `hi -= 1` |
| 3 | FS204 | FS206 | 580.000 | `hi -= 1` |
| 4 | FS204 | FS203 | 480.000 | `hi -= 1` |
| 5 | FS204 | FS209 | 340.000 | `hi -= 1` |
| 6 | FS204 | FS207 | 340.000 | `hi -= 1` |
| 7 | FS204 | FS201 | 240.000 | `hi -= 1`, con trỏ gặp nhau |

Khi tổng nhỏ hơn ngân sách, mọi cặp có cùng `lo` và `hi` nhỏ hơn hoặc bằng đều không thể đạt ngân sách; loại `lo` là an toàn. Khi tổng lớn hơn, mọi cặp có cùng `hi` và `lo` lớn hơn hoặc bằng đều còn lớn hơn; loại `hi` là an toàn. Lập luận này cần danh mục tăng dần theo giá. Mã được dùng làm khóa phụ để chèn ổn định theo `(giá, mã)`; thuật toán hai con trỏ dựa trên thứ tự giá.

## 4. `closest_pair`: tổng lớn nhất không vượt ngân sách

Khởi tạo `best_pair = None`. Mỗi lần tổng không vượt ngân sách, nếu tổng lớn hơn kỷ lục thì lưu cặp, rồi tăng `lo`: giữ món `hi` và thử món rẻ kế tiếp có thể tạo tổng lớn hơn. Nếu tổng vượt ngân sách, giảm `hi` vì cần giảm tổng. Dừng khi hai con trỏ gặp nhau. Tổng bằng ngân sách tự trở thành kỷ lục tốt nhất.

Chạy tay với 1.000.000đ:

| `lo` | `hi` | Tổng | Kết quả / dịch |
|---|---|---:|---|
| FS204 90.000 | FS205 890.000 | 980.000 | Ghi kỷ lục; tăng `lo` |
| FS201 150.000 | FS205 890.000 | 1.040.000 | Giảm `hi` |
| FS201 150.000 | FS202 650.000 | 800.000 | Không ghi đè kỷ lục; tăng `lo` |
| FS207 250.000 | FS202 650.000 | 900.000 | Không ghi đè; tăng `lo` |
| FS209 250.000 | FS202 650.000 | 900.000 | Không ghi đè; tăng `lo` |
| FS203 390.000 | FS202 650.000 | 1.040.000 | Giảm `hi` |
| FS203 390.000 | FS206 490.000 | 880.000 | Không ghi đè; tăng `lo` |
| FS206 490.000 | FS206 490.000 | — | Dừng; cặp tốt nhất đã lưu là FS204 + FS205, tổng 980.000đ |

Hai hàm ghép có thời gian `O(n)` và bộ nhớ phụ `O(1)`. Thử mọi cặp cần `O(n²)` thời gian. `add_item` tìm vị trí bằng tìm kiếm nhị phân `O(log n)`, nhưng chèn vào list cần dời phần tử nên tổng thời gian `O(n)`; bộ nhớ phụ `O(1)` ngoài phần tử mới.
