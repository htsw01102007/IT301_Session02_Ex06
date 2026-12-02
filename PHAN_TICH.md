# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Cách xem `str` (`"1"` hoặc `"2"`); nếu `"2"` nhập thêm `k` (`str` -> `int > 0`) | Cách `1`: từng dòng `GDxxx \| THU/CHI \| <tiền> \| số dư <tiền>`. Cách `2`: `k` giao dịch mới nhất trước. | Sổ trống: `"Sổ quỹ đang trống."`. `k` không nguyên dương / chữ: `"Lỗi: Số giao dịch phải là số nguyên dương"`. |
| 2 (Ghi giao dịch) | Loại `kind_text: str`, số tiền `amount_text: str` | `"Đã ghi GDxxx. Số dư: <tiền>"` (cập nhật vào cuối sổ) | Khác THU/CHI: `"Lỗi: Loại giao dịch phải là THU hoặc CHI"`. Tiền `<= 0`, số thực, chữ: `"Lỗi: Số tiền phải là số nguyên dương"`. Chi `>` số dư: `"Lỗi: Không đủ tiền trong quỹ: số dư <tiền>"` (sổ giữ nguyên; chi `==` số dư vẫn hợp lệ). |
| 3 (2 báo cáo) | Loại báo cáo `str` (`"1"` hoặc `"2"`) | `1`: `"Tổng thu: ... \| Tổng chi: ... \| Số dư: ..."`. `2`: tối đa 3 dòng `"<hạng>. GDxxx \| CHI \| <tiền>"` (bằng nhau giữ thứ tự sổ). | Chưa có khoản chi nào (báo cáo 2): `"Chưa có khoản chi nào."` |
| 4 (Đo hiệu năng) | Chọn `"4"` từ menu chính | Bảng `n \| tính số dư (ms) \| getsizeof list sổ (byte)` với `n = 20000, 40000, 80000` | Không có dữ liệu nhập từ người dùng. |
| Menu chính, menu phụ | Chuỗi lựa chọn từ bàn phím | Điều hướng tới chức năng tương ứng; chọn `"5"` in `"Chốt ca với số dư <tiền>. Tạm biệt!"` rồi kết thúc | Menu phụ sai: `"Lựa chọn không hợp lệ."`. Menu chính sai: `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."` |

## 2. Luồng chương trình

```text
Khởi tạo book = make_book()
Lặp vô hạn:
    In menu chính (1..5), đọc choice
    Nếu choice == "1": hỏi cách xem (1: duyệt 1 lượt running_balances rồi in kèm số dư; 2: kiểm tra k > 0 rồi duyệt ngược k dòng cuối)
    Nếu choice == "2": đọc loại và số tiền -> gọi add_tx trong khối try/except ValueError -> hợp lệ thì in mã mới & số dư, lỗi thì in "Lỗi: ..."
    Nếu choice == "3": hỏi báo cáo (1: gọi totals và in; 2: gọi top_expenses(book, 3) và in hoặc báo chưa có khoản chi)
    Nếu choice == "4": gọi benchmark((20000, 40000, 80000)) và in bảng kèm hệ số tăng
    Nếu choice == "5": in thông báo chốt ca kèm balance(book) -> thoát vòng lặp
    Ngược lại: báo lựa chọn không hợp lệ (1-5) và lặp lại
```

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | `1 + 2 + ... + n = n(n + 1) / 2` | `O(n²)` | ~`8 × 10⁸` phép tính (~40–50 giây trên Python, gây đứng màn hình) |
| Một lượt duyệt | `n` (mỗi dòng cộng/trừ tiếp từ số dư dòng trước) | `O(n)` | `40.000` phép tính (~2–3 ms, tức thời) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.13, Windows 11 (CPU Intel64)

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | `1.03` | `173016` |
| 40.000 | `2.38 (x2.3)` | `351064` |
| 80.000 | `3.81 (x1.6)` | `711960` |

Nhận xét:
- Khi `n` tăng gấp đôi, thời gian chạy `balance` và kích thước `getsizeof` của list đều tăng **xấp xỉ 2 lần**, đúng với độ phức tạp tuyến tính `O(n)`.
- `sys.getsizeof(book)` **không** tính dung lượng của các list con `[mã, loại, tiền]` bên trong: nó chỉ đo bộ nhớ của bản thân khung list ngoài (mảng chứa `n` con trỏ 8 byte trỏ tới các phần tử, cộng phần cấp phát dư của CPython).
