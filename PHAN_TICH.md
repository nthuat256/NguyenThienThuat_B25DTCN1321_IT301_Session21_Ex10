# PHÂN TÍCH VÀ THIẾT KẾ – BẢNG XE TRUNG CHUYỂN GHN

## 1. Phân tích Input / Output

Dữ liệu `times` là `list[str]` gồm các giờ dạng `HH:MM`, đã sắp xếp tăng dần và có thể trùng. Các hàm không thay đổi `times`. Hàm `valid_time` có sẵn kiểm tra giờ từ `00:00` tới `23:59`.

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về bình thường | Trả về trong các bẫy |
|---|---|---|---|
| `next_departures(times, now, k)` | `times: list[str]`, `now: str`, `k: int` | `list[str]` tối đa `k` chuyến có giờ `>= now`, bảo toàn thứ tự và giờ trùng | `now` sai: chuỗi `Giờ không hợp lệ: {now}`; `k <= 0`: `[]`; còn ít hơn `k`: lấy phần còn lại; hết chuyến hoặc `times=[]`: `[]` |
| `board_line(times, now)` | `times: list[str]`, `now: str` | Chuỗi `Chuyến kế tiếp: HH:MM` lấy chuyến đầu có giờ `>= now` | `now` sai: `Giờ không hợp lệ: {now}`; sau giờ cuối hoặc list rỗng: `Hết chuyến hôm nay`; đúng giờ trùng: hiển thị chính giờ đó |
| `departures_between(times, start, end)` | `times: list[str]`, `start: str`, `end: str` | `list[str]` gồm mọi chuyến trong `[start, end]`, bảo toàn giờ trùng | Kiểm tra `start` trước rồi `end`, giờ sai trả `Giờ không hợp lệ: {giờ}`; `start > end` trả `Khung giờ không hợp lệ: {start} - {end}`; khung không có chuyến hoặc list rỗng trả `[]`; khung một điểm vẫn gồm tất cả giờ trùng |

**Lưu ý:** Việc kiểm tra giờ `now` được thực hiện trước xử lý `k`, để giờ không hợp lệ vẫn có thông báo tương ứng, kể cả khi `k <= 0`.

## 2. Lựa chọn `bisect_left` và `bisect_right`

- `bisect_left(times, now)` tìm **vị trí đầu tiên có giá trị >= now**. Vì chuyến chạy đúng `now` vẫn được tính, hai hàm `next_departures` và `board_line` phải dùng `bisect_left`; nếu dùng `bisect_right` sẽ bỏ qua mọi chuyến đúng giờ.
- `departures_between` dùng `bisect_left(times, start)` làm biên trái để **lấy cả** các chuyến bằng `start`.
- Biên phải dùng `bisect_right(times, end)` để lấy vị trí **ngay sau** các chuyến bằng `end`; lát cắt `times[left:right]` không gồm `right`, do đó vẫn lấy toàn bộ chuyến đúng `end`.
- Khi giờ trùng, hai hàm tìm kiếm lần lượt trả vị trí **trước** và **sau** nhóm giờ trùng.

Dữ liệu kịch bản có 9 giờ: `['05:30', '06:15', '07:00', '07:00', '08:45', '10:30', '13:00', '16:20', '21:00']`.

| Giờ tra | `bisect_left(times, giờ)` | `bisect_right(times, giờ)` | Giải thích |
|---|---:|---:|---|
| `07:00` | 2 | 4 | Hai chuyến 07:00 ở chỉ số 2, 3 |
| `13:00` | 6 | 7 | Một chuyến 13:00 ở chỉ số 6 |
| `21:01` | 9 | 9 | Không còn chuyến, trả vị trí cuối danh sách |

## 3. Thiết kế giải thuật từng bước

### 3.1. `next_departures(times, now, k)`

- **B1:** Gọi `valid_time(now)`. Nếu sai, trả `Giờ không hợp lệ: {now}`.
- **B2:** Nếu `k <= 0`, trả `[]`.
- **B3:** Đặt `start = bisect_left(times, now)` để giữ chuyến đúng `now` và giờ trùng.
- **B4:** Trả về `times[start:start + k]`. Lát cắt tự giới hạn ở cuối và tạo list mới.

### 3.2. `board_line(times, now)`

- **B1:** Nếu `valid_time(now)` sai thì trả thông báo lỗi.
- **B2:** Đặt `index = bisect_left(times, now)` để tìm chuyến sớm nhất chưa qua giờ.
- **B3:** Nếu `index == len(times)` thì trả `Hết chuyến hôm nay` (kể cả list rỗng).
- **B4:** Trả `Chuyến kế tiếp: {times[index]}`.

### 3.3. `departures_between(times, start, end)`

- **B1:** Kiểm tra `valid_time(start)`. Nếu sai, trả lỗi của `start`.
- **B2:** Kiểm tra `valid_time(end)`. Nếu sai, trả lỗi của `end`.
- **B3:** Nếu `start > end`, trả `Khung giờ không hợp lệ: {start} - {end}`.
- **B4:** Tìm `left = bisect_left(times, start)` để gồm cả điểm đầu.
- **B5:** Tìm `right = bisect_right(times, end)` để gồm cả điểm cuối.
- **B6:** Trả về `times[left:right]`.

### Lưu đồ `departures_between`

```mermaid
flowchart TD
    A([Bắt đầu]) --> B{start hợp lệ?}
    B -- Không --> C[Trả lỗi giờ start]
    B -- Có --> D{end hợp lệ?}
    D -- Không --> E[Trả lỗi giờ end]
    D -- Có --> F{start > end?}
    F -- Có --> G[Trả lỗi khung giờ]
    F -- Không --> H["left = bisect_left(times, start)"]
    H --> I["right = bisect_right(times, end)"]
    I --> J["Trả times[left:right]"]
    C --> K([Kết thúc])
    E --> K
    G --> K
    J --> K
```

## 4. Bộ dữ liệu kiểm thử: dự kiến tính tay và chạy thực tế

Ký hiệu `T` là list 9 giờ của kịch bản ở mục 2. Các kết quả sau được đối chiếu với các hàm sau khi sửa.

| STT | Dữ liệu / lời gọi | Kết quả mong đợi (tính tay) | Kết quả chạy thật | Bẫy |
|---:|---|---|---|---|
| 1 | `board_line(T, '07:00')` | `'Chuyến kế tiếp: 07:00'` | `'Chuyến kế tiếp: 07:00'` | Đúng giờ |
| 2 | `board_line(T, '21:00')` | `'Chuyến kế tiếp: 21:00'` | `'Chuyến kế tiếp: 21:00'` | Giờ cuối |
| 3 | `board_line(T, '21:01')` | `'Hết chuyến hôm nay'` | `'Hết chuyến hôm nay'` | Sau giờ cuối |
| 4 | `next_departures(T, '07:00', 3)` | `['07:00', '07:00', '08:45']` | `['07:00', '07:00', '08:45']` | Giờ trùng |
| 5 | `departures_between(T, '07:00', '07:00')` | `['07:00', '07:00']` | `['07:00', '07:00']` | Khung gồm hai đầu, giờ trùng |
| 6 | `departures_between(T, '07:00', '13:00')` | `['07:00', '07:00', '08:45', '10:30', '13:00']` | `['07:00', '07:00', '08:45', '10:30', '13:00']` | Gồm cả điểm cuối |
| 7 | `board_line(T, '7:00')` | `'Giờ không hợp lệ: 7:00'` | `'Giờ không hợp lệ: 7:00'` | Giờ sai |
| 8 | `next_departures(T, '24:00', 2)` | `'Giờ không hợp lệ: 24:00'` | `'Giờ không hợp lệ: 24:00'` | Giờ sai |
| 9 | `departures_between(T, '07:00', '12:60')` | `'Giờ không hợp lệ: 12:60'` | `'Giờ không hợp lệ: 12:60'` | Giờ sai |
| 10 | `departures_between(T, '13:00', '07:00')` | `'Khung giờ không hợp lệ: 13:00 - 07:00'` | `'Khung giờ không hợp lệ: 13:00 - 07:00'` | Khung ngược |
| 11 | `next_departures(T, '05:00', 0)` | `[]` | `[]` | k không dương |
| 12 | `next_departures(T, '05:00', -2)` | `[]` | `[]` | k âm |
| 13 | `next_departures(T, '20:00', 3)` | `['21:00']` | `['21:00']` | Còn ít hơn k |
| 14 | `board_line([], '06:00')` | `'Hết chuyến hôm nay'` | `'Hết chuyến hôm nay'` | List rỗng |
| 15 | `departures_between(T, '07:01', '08:44')` | `[]` | `[]` | Khung không có xe |
| 16 | `next_departures(T, '07:00', 2)` và `departures_between(T, '06:00', '09:00')` | `T` không thay đổi | `T` không thay đổi | Không sửa input |

**Kiểm thử bộ dữ liệu lớn:** Bộ test gốc sinh 50.000 giờ chạy (có thể trùng), thực hiện 10.000 lượt `board_line` và yêu cầu dưới 2 giây. Kết quả `python -m pytest -q` trên môi trường kiểm thử: **5 passed in 0.14s** (thời gian gồm toàn bộ 5 test, phụ thuộc máy). Bản chạy `python bang_xe_trung_chuyen.py` in đúng 10 dòng theo đề.

## 5. Độ phức tạp

Giả sử `n = len(times)`, `k` là số giờ muốn lấy, `m` là số chuyến thực sự nằm trong khung `[start, end]`.

| Hàm | Tìm biên | Sao chép dữ liệu | Tổng thời gian | Bộ nhớ phụ (không tính input) |
|---|---|---|---|---|
| `next_departures` | `bisect_left`: `O(log n)` | Lát cắt tối đa `min(k, n)` phần tử: `O(min(k, n))` | `O(log n + min(k, n))` với `k > 0` | `O(min(k, n))` |
| `board_line` | `bisect_left`: `O(log n)` | Một lần đọc phần tử, định dạng chuỗi: `O(1)` | `O(log n)` | `O(1)` |
| `departures_between` | Hai lần bisect: `O(log n)` | Lát cắt `m` phần tử: `O(m)` | `O(log n + m)` | `O(m)` |

Trường hợp trả lỗi hoặc `k <= 0` chỉ tốn `O(1)` sau kiểm tra giờ. Với list rỗng, bisect không gây lỗi và lát cắt tạo list rỗng.

**So sánh duyệt tuyến tính:** Bản cũ mỗi lần tra dòng bảng duyệt tới `n` phần tử nên mất `O(n)`; 10.000 lượt tra có thể mất `O(10.000 × n)` (với 50.000 chuyến là tới 500 triệu bước). Bản dùng bisect chỉ `O(10.000 × log n)` cho `board_line`, tương đương khoảng 16 lần so sánh cho một tra cứu trên 50.000 phần tử (không tính chi phí hằng số). Chỉ các hàm trả list mới phải thêm chi phí sao chép các phần tử trả về. Không có thao tác gán hoặc sắp xếp lại `times`, nên input không bị thay đổi.
