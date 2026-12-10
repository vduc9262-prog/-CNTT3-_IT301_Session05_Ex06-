# phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. chạy tay chèn chợ lớn (mã hiện tại)

lộ trình ban đầu sau 3 lần append: _data = [đón khách, bến thành, sân bay, none] (capacity = 4, size = 3)

chèn vào chỉ số 1, vòng for j từ 1 đến 2:

| vòng (j) | lệnh gán | _data sau vòng |
|---|---|---|
| j=1 | _data[2] = _data[1] | [đón khách, bến thành, bến thành, none] |
| j=2 | _data[3] = _data[2] | [đón khách, bến thành, bến thành, bến thành] |

sau vòng for gán _data[1] = chợ lớn → [đón khách, chợ lớn, bến thành, bến thành]

vòng làm mất sân bay: vòng j=1 (ghi đè vị trí 2 trước khi sân bay kịp được dịch sang phải)

## 2. vòng dịch đúng chiều; chạy tay lại

vòng đúng phải đi từ cuối về: for j in range(size, index, -1): _data[j] = _data[j-1]

với size=3, index=1:

| vòng (j) | lệnh gán | _data sau vòng |
|---|---|---|
| j=3 | _data[3] = _data[2] | [đón khách, bến thành, sân bay, sân bay] |
| j=2 | _data[2] = _data[1] | [đón khách, bến thành, bến thành, sân bay] |

sau đó _data[1] = chợ lớn → [đón khách, chợ lớn, bến thành, sân bay]

số lần dịch: 2 (bằng size - index)

## 3. vì sao lần chèn thứ hai báo indexerror

sau lần chèn đầu: size = 4, capacity = 4 (đã đầy)

lần chèn thứ hai (index = -1) không gọi resize, vòng for vẫn cố ghi _data[j+1] khi j tiến tới size-1 → truy cập _data[4] trong khi list chỉ dài 4 phần tử (chỉ số 0..3) → indexerror

_capacity lúc đó = 4, _size = 4

## 4. chỉ số âm

mã hiện tại không xử lý index âm. khi gọi insert(-1, ...) thì vòng for range(-1, size) chạy sai (hoặc sau khi clamp chỉ còn xử lý dương)

theo đặc tả list.insert: index = -1 phải thành size - 1 (chèn ngay trước phần tử cuối)

index = -99 (nhỏ hơn -len) phải thành 0 (chèn đầu)

## 5. số tham chiếu phải dịch; big-o

với lộ trình 6 điểm:

| chèn vào | số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len | 0 |

trường hợp xấu nhất (chèn đầu): o(n)
trường hợp tốt nhất (chèn cuối): o(1)
trung bình: o(n)

## 6. bộ dữ liệu thử

| dữ liệu | kết quả mong đợi | sau khi sửa |
|---|---|---|
| lộ trình rỗng, insert(0, a) | [a] | đúng |
| lộ trình đầy (size=capacity), insert giữa | mở rộng gấp đôi rồi chèn, không mất điểm | đúng |
| insert(-1, x) với 3 điểm | chèn trước điểm cuối | đúng |
| insert(99, z) hoặc insert(-99, y) | chèn cuối hoặc đầu | đúng |
