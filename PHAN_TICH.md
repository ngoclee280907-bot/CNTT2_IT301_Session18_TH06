# Phân tích và thiết kế: danh sách chờ nâng hạng Vietnam Airlines

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp lỗi |
|---|---|---|---|
| Xem danh sách ưu tiên | Danh sách hành khách | In danh sách theo thứ tự ưu tiên | Danh sách gốc không bị đổi thứ tự |
| Thêm hành khách | Mã, tên, hạng thẻ, điểm, giờ check-in | Thêm vào cuối danh sách và in mã | Báo lỗi nếu dữ liệu sai hoặc mã bị trùng |
| Cấp ghế | Số ghế trống | In người được cấp và số người còn chờ | Báo lỗi nếu số ghế không hợp lệ hoặc danh sách trống |
| Thoát | Chọn chức năng 4 | Kết thúc chương trình | — |

Khi thêm hành khách, chương trình kiểm tra lần lượt: mã, mã trùng, tên, hạng thẻ, điểm và giờ

Hạng thẻ không phân biệt chữ hoa, chữ thường. Khi cấp ghế, những người chưa được cấp vẫn giữ thứ tự đăng ký

## 2. Luồng chương trình

1. Tạo danh sách chờ ban đầu
2. In menu và nhận lựa chọn
3. Chọn 1: xếp và in danh sách ưu tiên
4. Chọn 2: nhập thông tin, kiểm tra rồi thêm hành khách
5. Chọn 3: nhập số ghế, cấp cho những người ưu tiên và cập nhật danh sách chờ
6. Chọn 4: thoát chương trình
7. Nếu nhập sai, báo lỗi rồi quay lại menu

## 3. Khóa tuple, chạy tay

Khóa sắp xếp là:

```text
(thứ tự hạng thẻ, -điểm, giờ check-in, mã)
```

Hạng thẻ được tra trong `TIER_RANK`: Bạch kim là 0, Vàng là 1, Titan là 2, Bạc là 3 và Thường là 4

Python so sánh tuple từ trái sang phải. Nếu một phần bằng nhau thì so sánh tiếp phần sau. Điểm được đổi dấu để điểm cao đứng trước

| Hành khách | Khóa |
|---|---|
| VN1001 | `(3, -52000, "06:40", "VN1001")` |
| VN1002 | `(1, -88000, "06:55", "VN1002")` |
| VN1003 | `(0, -150000, "07:20", "VN1003")` |
| VN1004 | `(1, -88000, "06:30", "VN1004")` |
| VN1005 | `(2, -61000, "06:10", "VN1005")` |
| VN1006 | `(4, 0, "06:05", "VN1006")` |
| VN1007 | `(1, -120000, "07:05", "VN1007")` |

Thứ tự sau khi xếp:

```text
VN1003, VN1007, VN1004, VN1002, VN1005, VN1001, VN1006
```

VN1004 và VN1002 cùng hạng Vàng, cùng 88.000 điểm. VN1004 check-in lúc 06:30 nên đứng trước VN1002 lúc 06:55. Nếu cả giờ cũng bằng nhau thì xét mã nhỏ trước

## 4. Hai cách làm sai và kết quả sai

**Cách 1: Xếp tăng theo tên hạng thẻ như chuỗi.**

Thứ tự nhận được:

```text
VN1001, VN1003, VN1006, VN1005, VN1002, VN1004, VN1007
```

Cách này sai vì Python xếp theo chữ, không theo mức ưu tiên của hạng thẻ. Ví dụ Bạc đứng trước Bạch kim

**Cách 2: Dùng khóa `(hạng, điểm, giờ)` với `reverse=True`.**

Nếu dùng tên hạng thẻ trong khóa, thứ tự nhận được là:

```text
VN1007, VN1002, VN1004, VN1005, VN1006, VN1003, VN1001
```

Cách này vừa xếp sai hạng, vừa đảo cả giờ. Ví dụ VN1002 check-in 06:55 lại đứng trước VN1004 check-in 06:30

Cách đúng là dùng bảng thứ tự hạng và chỉ đổi dấu điểm

## 5. Big-O

- `priority_list`: thời gian **O(n log n)** vì dùng `sorted`; bộ nhớ phụ O(n).
- `upgrade`: thời gian **O(n log n)** vì phải xếp danh sách trước khi chọn người; bộ nhớ phụ O(n)
- Tra `TIER_RANK` có thời gian trung bình **O(1)** vì đây là dictionary, có thể tra trực tiếp bằng khóa