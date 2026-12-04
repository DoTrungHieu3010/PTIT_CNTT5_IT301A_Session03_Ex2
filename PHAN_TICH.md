# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| choose_count_v1(n, k) | n, k (int) | Số cách chọn (int) | k bằng 0 hoặc n ra 1; k âm hoặc lớn hơn n ra 0; n lớn bị chậm |
| choose_count_v2(n, k) | n, k (int) | Số cách chọn (int) | Giống v1; chính xác số lớn; 40 chọn 20 và 300 chọn 150 dưới 2 giây |
| prize_message(n, k) | n, k (int) | Có X cách chọn k ô trong n ô. | n, k từ 0 trở xuống: không hợp lệ; k lớn hơn n: Không đủ ô |

## 2. Giải pháp 1

Ý tưởng: Đệ quy thuần theo công thức tổ hợp. Xét ô cuối, số cách chọn bằng tổng hai nhánh: chọn ô đó cộng không chọn ô đó

Minh họa (5 chọn 2): C(5, 2) = C(4, 1) + C(4, 2) = 4 + 6 = 10 cách

Mã giả:
Nếu n âm hoặc k âm hoặc k lớn hơn n trả về 0
Nếu k bằng 0 hoặc k bằng n trả về 1
Trả về choose_count_v1(n - 1, k - 1) + choose_count_v1(n - 1, k)

Ba câu hỏi kiểm tra và độ sâu call stack:
Cơ sở: k bằng 0 hoặc k bằng n trả về 1; ngoài khoảng trả về 0
Phần ghép: cộng kết quả hai lời gọi (n - 1, k - 1) và (n - 1, k)
Tiến về cơ sở: mỗi lần gọi giảm n đi 1 nên chắc chắn dừng
Độ sâu call stack lớn nhất: n

## 3. Giải pháp 2

Ý tưởng: Đệ quy có nhớ bằng lru_cache trên cùng công thức giải pháp 1. Mỗi cặp (n, k) chỉ tính một lần rồi lưu cache, gặp lại lấy ngay kết quả

Minh họa: Nhánh C(4, 1) tính và lưu C(3, 1) = 3, C(2, 1) = 2. Sang nhánh C(4, 2) lấy ngay từ cache rồi cộng ra 10 cách

Mã giả:
Gắn lru_cache cho choose_count_v2(n, k)
Nếu (n, k) có trong cache trả về ngay
Nếu n âm hoặc k âm hoặc k lớn hơn n trả về 0
Nếu k bằng 0 hoặc k bằng n trả về 1
Tính choose_count_v2(n - 1, k - 1) + choose_count_v2(n - 1, k), lưu cache rồi trả về

Ba câu hỏi kiểm tra và độ sâu call stack:
Cơ sở: giống giải pháp 1, thêm bước trả ngay nếu có trong cache
Phần ghép: cộng hai lời gọi (n - 1, k - 1) và (n - 1, k)
Tiến về cơ sở: mỗi lần gọi giảm n đi 1 nên chắc chắn dừng
Độ sâu call stack lớn nhất: n

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---|---|---|---|---|
| 16 chọn 8 | 0.005803 | 0.000045 | 25739 | 129 (80 mới, 49 cache) |
| 18 chọn 9 | 0.019793 | 0.000059 | 97239 | 163 (99 mới, 64 cache) |
| 20 chọn 10 | 0.081508 | 0.000069 | 369511 | 201 (120 mới, 81 cache) |
| 22 chọn 11 | 0.326021 | 0.000087 | 1410863 | 243 (143 mới, 100 cache) |

Phiên bản Python và máy đo: Python 3.14.4, Windows AMD64 (đo bằng timeit, xóa cache trước mỗi lượt GP2; 300 chọn 150 mất 0.027 giây).

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(2^n) | O(nk) |
| Bộ nhớ phụ, kể cả call stack (Big-O) | O(n) | O(nk) |
| Kết quả đo | Rất chậm, 22 chọn 11 mất 0.326 giây | Rất nhanh, 22 chọn 11 mất 0.000087 giây, 300 chọn 150 mất 0.027 giây |
| Dễ đọc, dễ bảo trì | Ngắn, dễ hiểu | Ngắn, dễ hiểu, thêm lru_cache |
| Phù hợp với bối cảnh | Không phù hợp, treo ở bản đồ lớn | Rất phù hợp, nhanh và chính xác |

Giải pháp được chọn và lý do: Chọn giải pháp 2 cho prize_message vì giảm thời gian từ O(2^n) xuống O(nk), dùng số nguyên nên chính xác tuyệt đối, mã vẫn ngắn gọn và chạy 300 chọn 150 chỉ mất 0.027 giây

## 6. Chạy tay

| Bước | Giải pháp 1 (5 chọn 2) | Giải pháp 2 (5 chọn 2) |
|---|---|---|
| 1 | C(5,2) gọi C(4,1) và C(4,2) | C(5,2) gọi C(4,1) và C(4,2) |
| 2 | C(4,1) gọi C(3,0) = 1 và C(3,1) | C(4,1) gọi C(3,0) = 1 và C(3,1), lưu cache |
| 3 | C(3,1) gọi C(2,0) = 1, C(2,1) = 2 (qua C(1,0), C(1,1)) được 3; C(4,1) = 4 | Tính tương tự được C(2,1) = 2, C(3,1) = 3, C(4,1) = 4, lưu cache |
| 4 | C(4,2) gọi lại C(3,1) (lặp, ra 3) và C(3,2) | C(4,2) lấy C(3,1) = 3 từ cache và gọi C(3,2) |
| 5 | C(3,2) gọi lại C(2,1) (lặp, ra 2) và C(2,2) = 1 được 3 | C(3,2) lấy C(2,1) = 2 từ cache và gọi C(2,2) = 1 được 3 |
| 6 | C(4,2) = 6, C(5,2) = 4 + 6 = 10 | C(4,2) = 6, C(5,2) = 4 + 6 = 10 |

Bài toán con bị tính lặp lại; tổng số lời gọi:
GP1 lặp lại C(3,1) 2 lần, C(2,1) 3 lần, C(2,0) 2 lần, C(1,0) 3 lần, C(1,1) 3 lần; tổng 19 lời gọi.
GP2 không tính lặp vì lấy C(3,1) và C(2,1) từ cache; tổng 13 lời gọi (11 tính mới, 2 từ cache).
