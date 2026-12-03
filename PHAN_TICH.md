# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng
Với list rỗng, len(transactions) == 1 sai nên hàm đi tiếp và truy cập transactions[0], gây lỗi IndexError. Cần thêm cơ sở len(transactions) == 0 trả None đứng trước. Giữ nguyên cơ sở một phần tử để list một phần tử vẫn trả đúng transactions[0] và không phải gọi đệ quy trên list rỗng.
## 2. Cây lời gọi

| List      | Số lời gọi |
|-----------|------------|
| [1, 2, 3] | 7          |
| [3, 2, 1] | 3          |

## 3. Số lời gọi đo được với list tăng dần
Tăng dần thì T(n) = 2^n − 1
| Độ dài | Số lời gọi |
|--------|------------|
| 10     | 1023       |
| 15     | 32767      |
| 20     | 1.048.575  |


Vì sao list giảm dần nhanh:List giảm dần nhanh vì phần tử đầu luôn lớn hơn kết quả của phần còn lại, nên chỉ gọi một lần mỗi tầng

## 4. Phần ghép mới; số lời gọi; Big-O
Gọi đệ quy một lần, lưu vào biến rest, rồi so sánh và dùng lại rest. List dài n (n >= 1) cần đúng n lời gọi, mỗi lời gọi làm việc O(1), nên thời gian là O(n)
## 5. Chi phí sao chép lát cắt
Tổng số phần tử được sao chép là (n−1) + (n−2) + ... + 0 = n(n−1)/2, tức O(n²). Với n chỉ vài trăm thì chỉ mất một phần nghìn giây, không ảnh hưởng. Nếu n lên hàng chục nghìn thì chi phí này mới đáng kể
## 6. Bộ dữ liệu thử

| Đầu vào                    | Kết quả mong đợi | Kết quả sau khi sửa |
|----------------------------|------------------|---------------------|
|[]                          | None             | None                |
|[75000]                     | 75000            | 75000               |
|[10000, 20000, ..., 300000] | 300000           | 300000, 30 lời gọi  |
|[5, 9, 9, 3]                | 9                | 9                   |
