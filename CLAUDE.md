# Hướng dẫn xử lý ticket GrabMart hoàn trả

## Quy trình

1. Đọc tất cả ticket GrabMart hoàn trả (loại "Partner Feedback", summary chứa "[GrabMart]")
2. Trích xuất thông tin từ description: Tên cửa hàng, Mã đơn, Mã Long ID
3. Tạo key ClickHouse: `grabmart-{LongID}` → query `hq_report.eod_sale_product`
   - Lấy `transaction_no` (Sale row): `WHERE external_order_id = 'grabmart-{LongID}' AND transaction_type = 'Sale Transaction'`
   - Lấy `refund_transaction_id` (Refund row): `WHERE transaction_type = 'Refund' AND refund_transaction_id = '{transaction_no}'` → lấy `transaction_id` (dạng R...)
4. Với ticket có `refund_transaction_id` hợp lệ (dạng R...): comment **ĐỒNG Ý CẤN TRỪ** + chuyển transition ID **31** ("Send response to partner" → "Waiting for partner response")
5. Với ticket không có refund row: bỏ qua, không comment, không transition
6. Với ticket loại **"Ghi nhận cấn trừ"** (description chứa "Grab xác nhận thực hiện cấn trừ"): chuyển transition ID **91** ("Duplicated" → "Rejected") — không cần query ClickHouse

## Kết quả gửi theo bảng

| Ticket | Cửa hàng | Mã đơn | Mã Long ID | transaction_no | refund_transaction_id |
|--------|----------|--------|------------|----------------|----------------------|
| CSM-XXXXX | Tên cửa hàng | GM-XXX | XXXXXXXXXX-YYYYYYYYYYY | XXXXX | RXXXXX / (không có) |

## Thông tin kết nối

- **Jira cloudId**: `ab6fe88c-5006-4124-90fc-54360c1a2223`
- **MCP Server**: `Atlassian-846a2cdf`
- **ClickHouse table**: `hq_report.eod_sale_product`
- **Transitions từ "Waiting for store response"**:
  - ID 31: "Send response to partner" → "Waiting for partner response" ← dùng khi ĐỒNG Ý CẤN TRỪ
  - ID 51: "Store need help" → "Need more evidence from CS"
  - ID 81: "Information unclear" → "Need more evidence from partner"
  - ID 91: "Duplicated" → "Rejected"
