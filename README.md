# Datathon 2026 – Phân tích khám phá dữ liệu cho tăng trưởng lợi nhuận

**Notebook:** `EDA (1).ipynb`

## 📌 Tổng quan

Notebook này thực hiện phân tích EDA chuyên sâu cho một doanh nghiệp thương mại điện tử với mục tiêu **không chỉ đo doanh thu, mà còn hiểu chất lượng lợi nhuận**. Từ đó đưa ra các khuyến nghị chiến lược dựa trên phân khúc khách hàng, hành vi mua sắm, hiệu quả khuyến mãi và rủi ro hoàn trả.

## 🔍 Các phát hiện chính

1. **Doanh thu có mùa vụ rõ ràng, nhưng biên lợi nhuận gộp không ổn định** – nhiều tháng doanh thu cao vẫn có lợi nhuận gộp âm.
2. **Tháng margin âm có promo item share lên đến 77.5%** (bình thường chỉ 23.7%), cho thấy khuyến mãi có tương quan mạnh với suy giảm lợi nhuận.
3. **Ngành hàng Streetwear** là tác nhân chính kéo lợi nhuận xuống âm trong các tháng cao điểm khuyến mãi (margin -16.3%).
4. **Nhóm khách hàng High Revenue – Low Margin** tạo doanh thu lớn nhưng lợi nhuận âm, phụ thuộc nhiều vào giảm giá và hoàn trả.
5. **Bảng inventory** sạch, đủ tin cậy cho phân tích vận hành và mùa vụ.
6. **Bảng promotions** có độ khớp discount rất cao (99.97%), chỉ 0.03% dòng lệch nhỏ do làm tròn hoặc edge case nghiệp vụ.

## 🧩 Nội dung phân tích

- **Kiểm tra chất lượng dữ liệu**: order_status, inventory, promotions.
- **Xác định scope phân tích**:
  - *Financial scope*: delivered, returned, shipped (có delivery_date) – dùng cho revenue, refund, COGS, gross profit.
  - *Customer scope*: delivered, shipped (có delivery_date) – dùng cho RFM, cohort, repeat purchase, customer value.
- **Xây dựng fact table** financial_order_line_fact (grain: SKU trong đơn hàng).
- **Tổng hợp KPI tài chính** theo tháng, năm, và cơ cấu thanh toán.
- **Phân tích mùa vụ** qua heatmap doanh thu và gross margin theo thời gian.
- **Phân khúc khách hàng** dựa trên revenue và gross margin (High/Low Revenue – High/Low Margin).
- **Phân tích mức độ phụ thuộc discount** (promo_order_share và discount_rate).
- **Đánh giá rủi ro hoàn trả** theo nhóm khách hàng và ngành hàng.
- **Khuyến nghị hành động** cụ thể cho từng phân khúc.

## 🚀 Cách chạy notebook

1. **Cài đặt dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
