# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa (`int(distance_km)`) | Gọi dịch vụ? | `_cache` sau lần hỏi |
|---|---|---|---|
| 1. `quote(5.2, "Bike")` | `5` | **Có** (`calls = 1`, gọi `price(5.2, "Bike") -> 35400`) | `{5: 35400}` |
| 2. `quote(5.2, "Car")` | `5` | **Không** (trùng khóa `5`) | `{5: 35400}` |
| 3. `quote(5.8, "Bike")` | `5` | **Không** (trùng khóa `5`) | `{5: 35400}` |
| 4. `quote(5.24, "Bike")` | `5` | **Không** (trùng khóa `5`) | `{5: 35400}` |

## 2. Khóa thiếu loại xe; vì sao không dùng list

- `Car` 5,2 km trả về giá của `Bike` vì khóa hiện tại chỉ là `int(distance_km) = 5`, **thiếu thông tin loại xe (`vehicle`)**. Cả `Bike` và `Car` ở cùng quãng đường đều ánh xạ vào cùng khóa `5`, nên lần hỏi `Car` lấy nhầm giá đã lưu trước đó của `Bike`.
- **Không dùng list `[quãng đường, loại xe]` làm khóa** vì `list` là kiểu dữ liệu có thể thay đổi (mutable) nên **không băm được (unhashable)** trong Python (`TypeError: unhashable type: 'list'`). Phải dùng `tuple` `(round(distance_km, 1), vehicle)` vì `tuple` chứa số thực và chuỗi là bất biến (immutable) và hashable.

## 3. int hay round

Với 4 quãng đường `5.2`, `5.24`, `5.8`, `5.25` km:

| Quãng đường | `int(distance_km)` | `round(distance_km, 1)` |
|---|---:|---:|
| `5.2` | `5` | `5.2` |
| `5.24` | `5` | `5.2` |
| `5.8` | `5` | `5.8` |
| `5.25` | `5` | `5.2` *(làm tròn số chẵn gần nhất của Python 3)* |

- **Với `int(distance_km)`:** Cả 4 quãng đường đều cho cùng khóa `5` (cắt cụt phần thập phân, làm sai hoàn toàn từ 5,0 đến 5,9 km).
- **Với `round(distance_km, 1)`:** Các cặp `5.2`, `5.24` (và `5.25`) làm tròn về cùng khóa `5.2`; riêng `5.8` cho khóa khác là `5.8` đúng với đặc tả làm tròn tới `0,1 km`.

## 4. Gọi dịch vụ với quãng đường nào

- Nếu gọi dịch vụ bằng `distance_km` gốc thay vì `rounded_distance = round(distance_km, 1)`, thì **giá lưu trong bộ nhớ đệm phụ thuộc vào thứ tự khách hỏi đầu tiên** vì phần lẻ dưới `0,1 km` vẫn làm đổi kết quả của `PricingService.price`.
- **Ví dụ thực tế:**
  - Nếu khách A hỏi `(5.24, "Bike")` trước: dịch vụ tính `price(5.24, "Bike") = 35500` và lưu cho khóa `(5.2, "Bike")`; sau đó khách B hỏi `(5.2, "Bike")` lại nhận `35500`.
  - Nếu khách B hỏi `(5.2, "Bike")` trước: dịch vụ tính `price(5.2, "Bike") = 35400` và lưu cho khóa `(5.2, "Bike")`; sau đó khách A hỏi `(5.24, "Bike")` lại nhận `35400`.
- Gọi dịch vụ với `rounded_distance` đảm bảo cùng một khóa luôn cho đúng một mức giá, không phụ thuộc thứ tự gọi.

## 5. clear và clear()

- Lệnh `self._cache.clear` chỉ truy xuất đối tượng phương thức `clear` của `dict` như một biểu thức rồi bỏ qua, **không hề gọi hàm**. Về mặt cú pháp đây vẫn là biểu thức hợp lệ nên Python **không báo lỗi**, dẫn đến `_cache` vẫn giữ nguyên giá giờ thường sau khi `surge` đổi sang `1.5`.
- **Cách sửa:** thêm cặp dấu ngoặc tròn thành `self._cache.clear()`.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

- **Sau khi sửa**, kịch bản chính gọi dịch vụ tổng cộng **4 lần**:
  - 3 lần trước `reset()`: `(5.2, "Bike")`, `(5.2, "Car")`, `(5.8, "Bike")` (lần `(5.24, "Bike")` và 1.000 lần `(5.2, "Car")` đều trúng bộ nhớ đệm).
  - 1 lần sau `reset()`: `(5.2, "Car")` lúc giờ cao điểm `surge = 1.5`.
- **Nếu không có bộ nhớ đệm**, kịch bản có `4 + 1000 + 1 = 1005` lần hỏi giá nên phải gọi dịch vụ **1.005 lần**.
- Số lần gọi tiết kiệm được: `1005 - 4 = 1001` lần. Với mỗi lần gọi tốn `300 ms`, tổng thời gian tiết kiệm được là `1001 × 300 ms = 300.300 ms = 300,3 giây` (khoảng 5 phút).

## 7. Kích thước bộ nhớ đệm

- Với quãng đường từ `0,1` đến `50,0 km` (bước `0,1 km` có `500` mốc) và `2` loại xe (`Bike`, `Car`), số khóa tối đa khi `surge` chưa đổi là `500 × 2 = 1.000` khóa (rất nhỏ, hoàn toàn không phình vô hạn nếu làm tròn tới `0,1 km` và `reset()` định kỳ).
- **Khi bộ nhớ đệm không đáng dùng:**
  - Khi phần lớn yêu cầu là duy nhất (tỉ lệ trùng lặp / cache hit rất thấp, ví dụ không làm tròn khoảng cách hoặc dữ liệu thay đổi liên tục), vì tốn thêm bộ nhớ và thao tác tra cứu nhưng vẫn phải gọi dịch vụ.
  - Khi thông số nền (như `surge`, bảng giá) đổi liên tục trong từng giây khiến cache vừa lưu đã hết hạn hoặc hàm tính giá gốc đã quá rẻ ($O(1)$ vài nano giây, không qua mạng).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Cùng quãng đường 2 loại xe: `quote(5.2, "Bike")`, `quote(5.2, "Car")` | `35400`, `90700`, `calls = 2` | `35400`, `90700`, `calls = 2` (Đạt) |
| Hai quãng đường làm tròn về cùng `0,1 km`: `quote(5.2, "Bike")`, `quote(5.24, "Bike")` | Đều trả `35400`, `calls = 1` | `35400`, `35400`, `calls = 1` (Đạt) |
| Hỏi lại sau `reset()`: `quote(5.2, "Car")` (`surge=1.0`), đổi `surge=1.5`, `reset()`, `quote(5.2, "Car")` | `size()` sau reset là `0`; giá mới `136100`, `calls = 2` | `size() = 0`, giá mới `136100`, `calls = 2` (Đạt) |
| Giờ cao điểm đổi mà **không** gọi `reset()`: `quote(5.2, "Car")`, đổi `surge=1.5`, `quote(5.2, "Car")` | Trả giá cũ trong cache `90700`, `calls = 1` (cho thấy bắt buộc phải `reset()` khi đổi `surge`) | `90700`, `calls = 1` (Đạt) |
| Hỏi `quote(5.2, "Car")` 1.000 lần liên tiếp | Đều trả `90700`, `calls = 1`, `size() = 1` | `90700`, `calls = 1`, `size() = 1` (Đạt) |
