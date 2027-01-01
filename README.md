# Dataset 01 — Phân Tích Dữ Liệu Thương Mại Điện Tử Olist (KHDL)

Kho lưu trữ này tài liệu hóa quy trình xử lý, ghép bảng, kiểm soát chất lượng dữ liệu và phân tích khám phá (EDA) cho **Dataset 01: Brazilian E-Commerce Public Dataset by Olist** (quy mô khoảng 100.000 đơn hàng, gồm nhiều bảng CSV về đơn hàng, sản phẩm, khách hàng, thanh toán và đánh giá).

## 1. Mục Tiêu & Phạm Vi Yêu Cầu

- **Kết hợp dữ liệu:** Ghép ít nhất 3 bảng theo khóa phù hợp (ví dụ: `orders`, `order_items`, `customers`, `payments`, `reviews`, `products`).
- **Xử lý nền tảng:** Chuẩn hóa cột thời gian (`datetime`), xử lý giá trị thiếu (`missing values`) và lọc/phân loại trạng thái đơn hàng (`order_status`).
- **Chống đếm lặp:** Kiểm tra số dòng trước và sau khi ghép (`merge`) để tránh nhân bản dòng (fan-out join), đếm lặp đơn hàng (`order_id`) hoặc cộng dồn sai giá trị giao dịch.
- **Trọng tâm phân tích gợi ý:**
  - Giá trị đơn hàng theo thời gian (xu hướng, mùa vụ, giá trị ngoại lai).
  - Thời gian giao hàng (thực tế vs dự kiến, đúng hạn vs trễ) và điểm đánh giá khách hàng.
  - Hành vi mua hàng theo khu vực địa lý (bang/thành phố) hoặc nhóm sản phẩm, cùng tỷ lệ khách quay lại (`customer_unique_id`).

## 2. Cấu Trúc Thư Mục Hiện Tại

```text
KHDL/
├── README.md                         # Tài liệu tổng quan repo
├── Raw/                          # Các bảng CSV gốc của Olist
|   ├── olist_customers_dataset.csv
|   ├── olist_order_items_dataset.csv
|   ├── olist_order_reviews_dataset.csv
|   └── olist_orders_dataset.csv
├── clean file/                   # Dữ liệu đã làm sạch (df_clean, df_review, ...)
|    └── olist_clean.csv
├── thuchanh/
|    ├── lam_sach.ipynb                    # Notebook thực hành bổ sung
|    ├── cau_hoi_truy_van (1).ipynb    # Notebook chính: 10 câu hỏi truy vấn, đối chiếu & biểu đồ
|    └── ket-luan.docx                 # Báo cáo kết luận / tổng hợp
└── Olist_Dashboard.pbip               #Power BI
```

## 3. Quy Trình Ghép Bảng & Kiểm Soát Chống Đếm Lặp

1. **Tổng hợp ở cấp khóa trước khi `merge`:** Với các bảng có quan hệ 1-nhiều so với `orders` (như `order_items` hoặc `order_reviews`), thực hiện `groupby("order_id")` và tổng hợp (giá trị, phí vận chuyển, điểm đánh giá) trước khi ghép.
2. **Kiểm tra tính toàn vẹn khóa:** Đối chiếu `n_orders_before`, `n_unique_order_id_after`, tổng `payment_value` / `price` trước và sau khi ghép.
3. **Thống nhất tập dữ liệu phân tích:** Ghi nhận rõ sự chênh lệch giữa `df_clean` (**96.455** đơn) và tập lọc trực tiếp `order_status == "delivered"` trên `df_orders` (**96.478** đơn — chênh **23** đơn do thiếu ngày giao hoặc bản ghi bất thường), tránh trộn lẫn số liệu giữa các câu hỏi.
4. **Xử lý thời gian & trạng thái:** Tính `delivery_time` (thực tế vs dự kiến), phân nhóm `on_time` / `late`, và tách riêng các bản ghi thiếu ngày giao hoặc thiếu `review` ở bước kiểm tra chất lượng dữ liệu.

## 4. Khung 10 Câu Hỏi Truy Vấn & Gợi Ý Phân Tích

| # | Chủ đề | Nội dung chính / Chỉ tiêu cần kiểm chứng |
| :- | :--- | :--- |
| 1 | Trạng thái đơn hàng | Phân bố `delivered`, `canceled`, `unavailable`, ... |
| 2 | Giá trị theo bang | Xếp hạng tổng giá trị đơn & tỷ trọng tập trung theo bang |
| 3 | Khu vực / thành phố | Đối chiếu sản lượng và giá trị tại các đô thị lớn |
| 4 | Hành vi khách hàng | Tần suất mua theo `customer_unique_id` & chi tiêu trung bình theo số đơn |
| 5 | Chuỗi thời gian | Biến động số đơn và giá trị giao dịch theo tháng/quý |
| 6 | Ngoại lai (Outliers) | Nhận diện đơn có giá trị/phí ship lệch chuẩn mạnh |
| 7 | Tốc độ giao hàng | Thời gian xử lý, duyệt đơn và giao thực tế |
| 8 | Đúng hạn vs trễ hạn | Tỷ lệ giao trễ theo khu vực / nhà bán |
| 9 | Giao hàng & đánh giá | So sánh điểm review trung bình giữa đơn đúng hạn và giao trễ |
| 10 | Data Quality | Đếm đơn `delivered` thiếu ngày giao và đơn thiếu `review` |

## 5. Checklist Rà Soát Trước Khi Nộp / Báo Cáo

- [ ] Xác nhận số dòng và tổng giá trị sau mỗi bước `merge` không bị nhân bản.
- [ ] Dùng thống nhất `df_clean` (hoặc nêu rõ ngoại lệ khi dùng `df_orders`).
- [ ] Rà soát khớp nhãn và nhận xét giữa các biểu đồ (đặc biệt biểu đồ top bang, phân bố điểm đánh giá 1–5 sao và đối chiếu giao đúng hạn/trễ).
- [ ] Chuyển các ghi chú/nhận xét trong notebook sang Markdown cell và chuẩn hóa tiếng Việt có dấu.
