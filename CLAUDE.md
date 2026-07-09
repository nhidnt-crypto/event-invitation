# CLAUDE.md — New Product Listing Workflow

Khi chạy trong project này, áp dụng **SOP: New Product Listing / Delisting** theo hướng dẫn dưới đây.

---

## Nhiệm vụ chính

Thực hiện listing / delisting sản phẩm theo danh sách trong Notion database **New Product Listing**.

- **Trang hướng dẫn SOP**: https://app.notion.com/p/32712269734a80ababf2e1af922f0fa8
- **Database tasks**: `collection://33012269-734a-801a-9523-000b70cf090c`
- **Nguồn ghi chú sản phẩm**: `collection://6d454c61-1507-454a-8bcb-026e6645baeb`

---

## Workflow mỗi lần chạy

### Workload 1 — Listing / Delisting

1. Query database `collection://33012269-734a-801a-9523-000b70cf090c` với filter:
   - `date:Date:start <= ngày hôm nay`
   - `Status != Done`
2. Với mỗi task: thực hiện listing hoặc delisting theo `Action`, `Region`, `Channel`
3. Cập nhật `Status = Done` và điền `Channels listed/Delisted From bundle/Group id` sau khi xong
4. Đọc đầy đủ hướng dẫn trên trang SOP trước khi bắt đầu (bundle Sản Phẩm Mới, delist combo, sorting...)

### Workload 2 — Điền Ghi Chú SOP (riêng)

Sau khi listing xong, kiểm tra `Ghi chú SOP != Done` → thực hiện theo:
- **Trang SOP riêng**: https://app.notion.com/p/39812269734a8185ae5bfbaf5c46d650

> Workload 2 chạy độc lập, không phụ thuộc Workload 1.

---

## Tools cần thiết

| Tool | Dùng cho |
|---|---|
| `mcp__Notion__*` | Query / update Notion databases |
| `mcp__7LAB-Online-Listing__*` | Listing, delisting bundle/group, sorting |
| `mcp__clickhouse__run_select_query` | Lấy UPC sản phẩm từ `data_dictionary.product_uom_upc` |

---

## Lưu ý quan trọng

- Chỉ xử lý task có `date:Date:start <= hôm nay` VÀ `Status != Done`
- Luôn dùng `is_base_unit = 1` khi query UPC từ ClickHouse
- `SEVEN_NOW_HN` không tồn tại trên DLM — không gửi request cho channel này
- DLM API (`dlm.sevensystem.vn`) bị chặn từ môi trường Claude Code web — cần chạy local
