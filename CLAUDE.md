# Online Listing — Quy trình & Hướng dẫn

## Quy trình Delist sản phẩm — BẮT BUỘC xử lý 2 loại listing

Khi delist một sản phẩm, LUÔN LUÔN phải kiểm tra và xóa CẢ HAI:

### 1. Regular Listing (listing thường)

Dùng tool `online_lisitng_product_to_bundle`:
```
action: DELISTING_PRODUCT_PRODUCT_BUNDLE
product_bundle_ids: <bundle_id_1>,<bundle_id_2>,...
products_info: <product_code>-<product_upc>,...
```

### 2. Promotion Combo Listing

**Bước bắt buộc:** Trước khi delist, query kiểm tra combo:
```sql
SELECT DISTINCT product_code, form, bundle_id, bundle_name,
       group_id, group_name, promotion_combo_id, promotion_combo_name
FROM mcp_digital_listing_products_view
WHERE product_code = '<product_code>'
  AND promotion_combo_id IS NOT NULL
```

Nếu có combo:
- Combo trong **bundle** (`bundle_id IS NOT NULL`) → dùng `online_listing_promotion_combo_bundle`:
  ```
  action: DELISTING_PROMOTION_COMBO_PRODUCT_BUNDLE
  product_bundle_ids: <bundle_id_1>,<bundle_id_2>,...
  promotion_combo_ids: <combo_id>
  ```
- Combo trong **group** (`bundle_id IS NULL`) → dùng `online_listing_promotion_combo_group`:
  ```
  action: DELISTING_PROMOTION_COMBO_DELIVERY_GROUP
  delivery_group_ids: <group_id_1>,<group_id_2>,...
  promotion_combo_ids: <combo_id>
  ```

### 3. Cập nhật Notion sau khi delist

Cập nhật 2 cột trong database [New Product Listing](https://www.notion.so/96031f428edf432fb514e15297cb0203):
- **"Channels listed/ Delisted From bundle / Group id"**: ghi các bundle/group đã delist
- **"Promotion Combo Delisted"**: ghi combo_id + tên combo + channel/bundle/group đã delist

---

## Quy trình List sản phẩm

### Lưu ý đặc biệt cho 7NOW All / 7NOW HN
Khi listing lên 7NOW All hoặc 7NOW HN: ngoài bundle phù hợp, **bắt buộc listing thêm vào bundle "Sản Phẩm Mới"**.

### Các channel còn lại (không phải 7NOW, GrabMart)
Chỉ listing vào bundle/group "Sản Phẩm Mới".

### Sau khi listing
Sort sản phẩm vừa listing lên **đầu** bundle/group (dùng `online_listing_sort_items`).

---

## Mapping Channel → Region

| Channel | Region |
|---|---|
| 7NOW All | HCM |
| GrabMart | HCM |
| GrabFood | HCM |
| NowFresh | HCM |
| 7NOW HN | Hà Nội |
| GrabMart HN | Hà Nội |
| GrabFood HN | Hà Nội |
| ShopeeFood HN | Hà Nội |
| All Channel | Both (HCM + Hà Nội) |

## Lọc UPC — Quy tắc bắt buộc

Chỉ thực hiện list/delist với UPC có **`base_unit = 1`**.
- `base_unit != 1` → bỏ qua hoàn toàn.
- Nhiều UPC có `base_unit = 1` → hỏi user xác nhận trước.

---

## Lịch sử xử lý Promotion Combo (2026-05-05)

Phát hiện 3 sản phẩm đã delist regular nhưng vẫn còn listing qua promotion combo. Đã xử lý:

| product_code | product_name | Combo ID | Tên Combo | Đã delist khỏi |
|---|---|---|---|---|
| 10018957 | Kimbap Heo Nướng Dakgalbi | 21248 | Combo 1 Kimbap và 1 Thức Uống Nhà Bảy | 7NOW All bundle 64, GrabFood group 356, GrabMart bundle 325 |
| 10018957 | Kimbap Heo Nướng Dakgalbi | 21576 | Combo Kimbap Heo Nướng Dakgalbi và Trà Tắc Nhà Bảy Size L | NowFresh group 352 |
| 10020176 | Pateso (Bánh Pate Chaud) | 22475 | Combo 1 Bánh Pate Chaud + 1 Trà Tắc Nhà Bảy Size L | TikTok Shop group 416 |
| 11020439 | Má Đùi Gà Nướng Tiêu | 23152 | Combo 1 Má Đùi Gà Nướng Tiêu + 1 Trà Tắc Nhà Bảy Size L | TikTok Shop group 416 |
