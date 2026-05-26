# Quy trình List / Delist Sản phẩm Online Listing

## Mục tiêu
Thực hiện list hoặc delist sản phẩm lên/xuống các channel online dựa trên danh sách tại **New Product Listing** (Notion), sau đó cập nhật Status = Done.

**Nguyên tắc hành động:** Không hỏi lại user — thực hiện ngay. Chỉ dừng lại khi có nhiều UPC base_unit=1 (cần xác nhận UPC nào).

---

## Bước 1 — Đọc danh sách task từ Notion

Fetch page: `32712269-734a-80ab-abf2-e1af922f0fa8`

Lọc task cần xử lý:
- `date:Date:start` <= ngày hôm nay
- `Status` != "Done"

Sau mỗi lần search (max 25 kết quả), **search thêm** với query khác để đảm bảo không bỏ sót trang nào.

Các trường cần thu thập: `product_code`, `product_name`, `Region`, `Channel`, `Action`, `date:Date:start`, `Status`

---

## Bước 2 — Xác định UPC và Bundle IDs

### 2a. Lấy UPC
```sql
SELECT product_code, product_upc, product_uom_name, uom_size, base_unit
FROM mcp_digital_listing_products_view
WHERE product_code IN (<danh sách product_code>)
GROUP BY product_code, product_upc, product_uom_name, uom_size, base_unit
```

### 2b. Lọc UPC
- Chỉ dùng UPC có `base_unit = 1`
- Nhiều UPC cùng base_unit=1 → hỏi user xác nhận
- Không có UPC nào base_unit=1 → bỏ qua, ghi chú "Skipped"

### 2c. Bundle / Group theo Channel và Region

| Channel | Region | Loại | Bundle/Group phù hợp |
|---|---|---|---|
| 7NOW All | HCM | Bundle | bundle 5 (Sản Phẩm Mới) **+** bundle category |
| 7NOW HN | HN | Bundle | bundle 543 (Sản Phẩm Mới) **+** bundle category |
| GrabMart | HCM | Bundle | bundle category (không cần Sản Phẩm Mới) |
| GrabMart HN | HN | Bundle | bundle category (không cần Sản Phẩm Mới) |
| GrabFood | HCM | Group | group 349 (Sản Phẩm Mới) **only** |
| NowFresh | HCM | Group | group 349 (Sản Phẩm Mới) **only** |
| GrabFood HN | HN | Group | group 498 (Sản Phẩm Mới) **only** |
| ShopeeFood HN | HN | Group | group 498 (Sản Phẩm Mới) **only** |
| All Channel | Both | - | Tất cả 8 channel trên |
| All Channel | HCM | - | 4 channel HCM: 7NOW All, GrabMart, GrabFood, NowFresh |
| All Channel | HN | - | 4 channel HN: 7NOW HN, GrabMart HN, GrabFood HN, ShopeeFood HN |

#### Bundle category theo loại sản phẩm (tham khảo lịch sử)

| Loại sản phẩm | 7NOW All | 7NOW HN | GrabMart | GrabMart HN |
|---|---|---|---|---|
| Cơm, Mì, Súp, Cháo (Món Ăn No) | bundle 425 | bundle 455 | bundle 325 | bundle 444 |
| Cháo, Súp (Ăn Tối / HN) | - | bundle 526 | bundle 444 | bundle 444 |
| Xiên, Nướng | bundle 102 | bundle 456 | bundle 325 | bundle 444 |
| Bánh ngọt, Sandwich, Cuộn | bundle 267 | - | bundle 441 | - |
| Pizza | bundle 503 | bundle 442 | bundle 426 | bundle 466 |
| Burger, Hotdog | bundle 425 | bundle 454 | bundle 325 | bundle 444 |

> Nếu không có lịch sử, query `mcp_digital_listing_products_view` để tìm bundle của sản phẩm tương tự cùng loại.

---

## Bước 3 — Thực hiện List / Delist

### Nếu Action = List
```
tool: online_lisitng_product_to_bundle
action: LISTING_PRODUCT_PRODUCT_BUNDLE
product_bundle_ids: <id1>,<id2>,...
products_info: <product_code>-<product_upc>,...
```
```
tool: online_lisitng_product_to_delivery_group
action: LISTING_PRODUCT_DELIVERY_GROUP
delivery_group_ids: <id>
products_info: <product_code>-<product_upc>,...
```

### Nếu Action = Delist
- Delist toàn bộ bundle/group đang có (query trước)
- Kiểm tra và delist Promotion Combo liên quan
- Cập nhật cột **Promotion Combo Delisted** trong Notion

---

## Bước 4 — Sort sản phẩm lên top

Sau khi list xong, sort sản phẩm vừa listing lên đầu mỗi bundle/group.

**Lưu ý quan trọng — Sort tool:**
- **Gọi từng sản phẩm một** (1 product per call) — gọi nhiều sản phẩm cùng lúc sẽ lỗi
- Dùng `SORT_PRODUCT_BUNDLE` cho bundle-based channels (7NOW, GrabMart)
- Dùng `SORT_DELIVERY_GROUP` cho group-based channels (GrabFood, NowFresh, GrabFood HN, ShopeeFood HN)
- Sort value `0` = vị trí đầu tiên

```
tool: online_listing_sort_items
action: SORT_PRODUCT_BUNDLE | SORT_DELIVERY_GROUP
target_id: <bundle_id hoặc group_id>
products_info: <product_id>-<product_upc>:0
```

> `product_id` ≠ `product_code` — lấy từ query `SELECT DISTINCT product_id FROM mcp_digital_listing_products_view WHERE product_code = '...'`

---

## Bước 5 — Cập nhật Notion

Sau khi list + sort xong, cập nhật từng Notion page:
- `Status` = "Done"
- `Channels listed/ Delisted From bundle / Group id` = mô tả đầy đủ các bundle/group đã thực hiện

Format: `7NOW All: bundle 5 (Sản Phẩm Mới), bundle 425 (Món Ăn No) | GrabMart: bundle 325 (Thực Phẩm Ăn Liền) | GrabFood: group 349 (Sản Phẩm Mới) | NowFresh: group 349 (Sản Phẩm Mới)`

---

## Lưu ý quan trọng

1. **base_unit = 1**: Bắt buộc lọc — không thực hiện với UPC có base_unit ≠ 1
2. **Nhiều UPC base_unit=1**: Hỏi user xác nhận trước khi tiến hành
3. **Sort từng sản phẩm riêng lẻ**: Gọi nhiều sản phẩm trong 1 lần sort sẽ bị lỗi
4. **Không dừng lại giữa chừng để hỏi**: Thực hiện toàn bộ flow — list → sort → update Notion — rồi mới báo kết quả
5. **Sau khi xử lý xong batch đầu**: Luôn search lại Notion để kiểm tra còn task pending không, xử lý hết trước khi báo hoàn thành
6. **Sản phẩm đã có sẵn trên một số channel**: Vẫn listing bình thường (idempotent), chỉ cần bổ sung channel còn thiếu
7. **Start date chưa đến**: Không thực hiện
