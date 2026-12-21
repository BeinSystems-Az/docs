---
sidebar_position: 2
slug: /api/catalog/products
---

# Məhsullar

:::info Kontekst
Integration token · `products.read/create/update/delete`, filial qiymətləri üçün `branch_product_settings.update/delete` · filial qiymətini oxumaq üçün `filter[branch_id]`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Məhsulun identifikatorudur; sənəd sətirlərində `product_id` kimi istifadə olunur. |
| `name` | string | Məhsulun adıdır. **Request-də məcburidir** (`PUT` və `PATCH`-da da), maksimum 100 simvol, unikaldır. |
| `description` | string/null | Təsvir mətnidir. |
| `color` | string/null | Məhsulu siyahıda fərqləndirmək üçün rəngdir. |
| `type` | integer/null | Məhsul növüdür: `1`, `2` və ya `3`. |
| `active` | boolean | Məhsulun yeni əməliyyatlarda seçilə bilməsini idarə edir. |
| `category_id` | UUID/null | Kateqoriyadır. Response-da `category_name` da gəlir. |
| `department_id` | UUID/null | Şöbədir. Response-da `department_name` da gəlir. |
| `unit_id` | UUID/null | Stokun saxlandığı əsas vahiddir. Response-da `unit_name` da gəlir. |
| `tax_id` | UUID/null | Sənəd sətrinə default düşən vergidir. Response-da `tax_name` da gəlir. |
| `expense_category_id` | UUID/null | Xərc kateqoriyasıdır. Response-da `expense_category_name` da gəlir. |
| `product_group_id` | UUID/null | Variant qrupudur. Response-da `product_group_name` da gəlir. |
| `product_template_id` | UUID/null | Köhnə şablon bağlantısıdır. |
| `default_code` | string/null | Daxili kod (SKU); maksimum 100 simvol. |
| `barcode` | string/null | Əsas barkoddur; maksimum 50 simvol. |
| `barcodes` | array | Məhsulun bütün barkodları. Request-də göndərilərsə siyahı yenilənir (maksimum 100). |
| `barcodes[].code` | string | Barkod dəyəridir; maksimum 50 simvol. |
| `barcodes[].is_primary` | boolean | Əsas barkod olub-olmadığını göstərir. |
| `barcodes[].type` | string | Barkod formatı: `CODE128`, `EAN13`, `EAN8`, `UPCA`, `GTIN14`. |
| `plu` | string/null | Tərəzi/POS üçün PLU kodudur; maksimum 50 simvol. |
| `is_weight` | boolean/null | Miqdarın çəki ilə daxil edildiyini göstərir. |
| `is_scale_item` | boolean | Məhsulun tərəziyə göndərildiyini göstərir. |
| `is_complimentary` | boolean/null | Məhsulun ödənişsiz verilə bildiyini göstərir. |
| `price` | decimal/null | Əsas satış qiymətidir. |
| `buy_price` | decimal/null | Əsas alış qiymətidir. |
| `min_price` | decimal/null | Minimum satış qiymətidir. |
| `standard_cost` | decimal/null | Response-da maya dəyəridir; request-də göndərilə bilməz. |
| `resolved_price` | decimal | Response-da seçilmiş filial üçün satış qiymətidir (filial qiyməti varsa o, yoxdursa `price`). |
| `resolved_buy_price` | decimal | Response-da seçilmiş filial üçün alış qiymətidir. |
| `resolved_min_price` | decimal/null | Response-da seçilmiş filial üçün minimum qiymətdir. |
| `branch_pricing` | object | Detail response-da filial qiyməti: `branch_id`, `is_available`, `sale_price`, `min_price`, `purchase_price`, `overrides` (hər qiymətin filialdan gəlib-gəlmədiyi). |
| `tracking` | string | İzləmə rejimi: `none`, `quantity`, `lot`, `serial`. Response-da `track_lots` və `track_serials` da gəlir. |
| `requires_expiration_date` | boolean | Qəbulda son istifadə tarixinin məcburi olub-olmadığını göstərir. |
| `serial_batch_required` | boolean | Sənəddə lot/seriya nömrəsinin məcburi olub-olmadığını göstərir. |
| `shelf_life_days` | integer/null | Saxlama müddəti (gün), 0–36500. |
| `expiration_alert_days` | integer/null | Son tarixdən neçə gün əvvəl xəbərdarlıq ediləcəyi. |
| `removal_days` | integer/null | Son tarixdən neçə gün əvvəl satışdan çıxarılacağı. |
| `best_before_days` | integer/null | “Ən yaxşısı … qədər” müddəti (gün). |
| `minimum_receipt_shelf_life_days` | integer | Qəbulda tələb olunan minimum qalan müddət (gün). |
| `minimum_delivery_shelf_life_days` | integer | Satışda tələb olunan minimum qalan müddət (gün). |
| `expiration_responsible_employee_id` | UUID/null | Son tarix nəzarətinə məsul əməkdaşdır. |
| `weight` | decimal/null | Çəkidir. |
| `volume` | decimal/null | Həcmdir. |
| `min_stock` | decimal/null | Minimum stok səviyyəsidir. |
| `income_account_id` | UUID/null | Satış gəliri hesabıdır (aktiv gəlir hesabı olmalıdır). |
| `stock_output_account_id` | UUID/null | Stok çıxışı üçün xərc hesabıdır (aktiv xərc hesabı olmalıdır). |
| `stock_valuation_account_id` | UUID/null | Stok dəyəri üçün aktiv hesabıdır (aktiv aktiv hesabı olmalıdır). |
| `image` | file/string/null | Request-də şəkil faylıdır (`multipart/form-data`); response-da `image` və `image_preview` şəkil ünvanlarıdır. |
| `store_is_published` | boolean | Məhsulun onlayn mağazada dərc olunub-olunmadığını göstərir; request-də dəyişdirmək olar. |
| `tag_ids` | array | Etiket identifikatorlarıdır (maksimum 32). Response-da `tag_names` və `tags[]` (`id`, `name`, `color`, `active`) da gəlir. |
| `attribute_value_ids` | array | Variant atribut dəyərləridir (maksimum 32). Response-da `attribute_value_names` və `variant_label` da gəlir. |
| `variant_parent_id` | UUID/null | Response-da variant qrupunun əsas məhsuludur. |
| `is_variant_parent` | boolean | Response-da məhsulun variantları olan əsas məhsul olduğunu göstərir. |
| `prices` | array | Qiymət tipləri üzrə əlavə qiymətlər. Request-də göndərilərsə siyahı yenilənir. |
| `prices[].id` | UUID/null | Mövcud qiymət sətrinin identifikatorudur. |
| `prices[].price_type_id` | UUID | [Qiymət tipi](../../../modules/catalog/resources/price-type.md). Response-da `price_type_name` da gəlir. |
| `prices[].price` | decimal | Həmin tip üzrə qiymətdir, 0 və ya daha böyük. |
| `packagings` | array | Qablaşdırmalar; sahələr [Qablaşdırmalar](./product-packagings.md) səhifəsindəki kimidir (`product_id` olmadan). |
| `suppliers` | array | Təchizatçı sazlamaları. |
| `suppliers[].id` | UUID/null | Mövcud sazlamanın identifikatorudur. |
| `suppliers[].supplier_id` | UUID | Təchizatçı partnyordur. Response-da `supplier_name` da gəlir. |
| `suppliers[].unit_id` | UUID | Təchizatçıdan alış vahididir. |
| `suppliers[].currency_id` | UUID | Qiymətin valyutasıdır. |
| `suppliers[].price` | decimal/null | Təchizatçı qiymətidir, 0-dan böyük. |
| `suppliers[].minimum_order_quantity` | decimal/null | Minimum sifariş miqdarıdır. |
| `suppliers[].order_multiple` | decimal/null | Sifariş miqdarının addımıdır. |
| `suppliers[].lead_time_days` | integer/null | Çatdırılma müddəti (gün), 0–3650. |
| `suppliers[].is_preferred` | boolean | Əsas təchizatçı olduğunu göstərir. |
| `suppliers[].active` | boolean | Sazlamanın aktivliyidir. |
| `reorder_rules` | array | Anbar üzrə avtomatik təchizat qaydaları. |
| `reorder_rules[].id` | UUID/null | Mövcud qaydanın identifikatorudur. |
| `reorder_rules[].stock_id` | UUID | Anbardır. Response-da `stock_name` da gəlir. |
| `reorder_rules[].product_supplier_id` | UUID/null | Təchizatçı sazlamasıdır. |
| `reorder_rules[].minimum_quantity` | decimal/null | Sifarişi başladan minimum qalıqdır. |
| `reorder_rules[].target_quantity` | decimal | Çatdırılacaq hədəf qalıqdır, 0-dan böyük. |
| `reorder_rules[].active` | boolean | Qaydanın aktivliyidir. |
| `managed_variants` | array | Request-də variantları bir dəfəyə yaratmaq/yeniləmək üçündür (maksimum 100): `id`, `price`, `buy_price`, `default_code`, `barcode`, `barcodes`, `active`, `options` (1–3 ədəd `{name, value}`). Query-də `managed_variants` göndərilərsə response-da variant sətirləri də qaytarılır. |
| `variant_ids` | array | Response-da variantların qısa siyahısı: `id`, `variant_name`, `barcode`, `default_code`, `sale_price`, `cost_price`, `stock_qty`. |
| `quantity` | decimal | Response-da fiziki qalıqdır (`stock_on_hand` ilə eyni). |
| `stock_on_hand` | decimal | Response-da fiziki qalıqdır. |
| `stock_reserved` | decimal | Response-da rezerv olunmuş miqdardır. |
| `stock_available` | decimal | Response-da sərbəst qalıqdır. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |

## Endpointlər

### Məhsulları siyahıla

**Endpoint** · `GET /api/v1/products`

Məhsulları qalıq və filial qiyməti ilə birlikdə səhifə-səhifə qaytarır. Siyahı sətrində qablaşdırma, təchizatçı və sifariş qaydaları gəlmir; onlar üçün detail endpoint-indən istifadə edin.

**İcazə** · `products.read`

Query: `q` və ya `query` — axtarış; `page`, `per_page` (default 15, maksimum 100); `filter[<field>]` — `product_template_id`, `product_group_id`, `category_id`, `department_id`, `unit_id`, `name`, `price`, `buy_price`, `active`, `type`, `is_complimentary`, `barcode`, `created_at`; `filter[tracking]` — `none`, `quantity`, `lot`, `serial`; `filter[tag_ids][]` və `filter[tag_match]` — `any` (default), `all`, `none`; `filter[stock_id]` — yalnız həmin anbarda qalığı olan məhsullar və həmin anbarın qalığı; `filter[balance_stock_id]` — siyahını daraltmadan qalığı həmin anbar üzrə göstərir; `filter[branch_id]` — `resolved_*` qiymətlər bu filial üzrə hesablanır; `sort` — filter field-ləri, azalan sıra üçün `-` prefiksi; `archive_view` — `current` (default), `archived`, `all`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "su",
    "page": 1,
    "per_page": 15,
    "filter[category_id]": "22222222-2222-4222-8222-222222222222",
    "filter[stock_id]": "88888888-8888-4888-8888-888888888888"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Products listed successfully.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "Su 0.5 L",
      "type": 1,
      "active": true,
      "category_id": "22222222-2222-4222-8222-222222222222",
      "category_name": "İçkilər",
      "unit_id": "33333333-3333-4333-8333-333333333333",
      "unit_name": "Ədəd",
      "tax_id": "44444444-4444-4444-8444-444444444444",
      "tax_name": "ƏDV 18%",
      "default_code": "SU-05",
      "barcode": "4760000000017",
      "price": "25.50000000",
      "buy_price": "18.00000000",
      "image": null,
      "image_preview": null,
      "prices": [
        {
          "id": "77777777-7777-4777-8777-777777777777",
          "price_type_id": "55555555-5555-4555-8555-555555555555",
          "price_type_name": "Topdan",
          "price": "22.00000000"
        }
      ],
      "variant_parent_id": null,
      "is_variant_parent": false,
      "tag_ids": [
        "66666666-6666-4666-8666-666666666666"
      ],
      "tag_names": [
        "Yeni"
      ],
      "tags": [
        {
          "id": "66666666-6666-4666-8666-666666666666",
          "name": "Yeni",
          "color": "#43A047",
          "active": true
        }
      ],
      "attribute_value_ids": [],
      "attribute_value_names": [],
      "variant_label": "Əsas məhsul",
      "tracking": "quantity",
      "track_lots": false,
      "track_serials": false,
      "resolved_price": "25.50000000",
      "resolved_buy_price": "18.00000000",
      "resolved_min_price": "22.00",
      "quantity": "120.00000000",
      "stock_on_hand": "120.00000000",
      "stock_reserved": "5.00000000",
      "stock_available": "115.00000000",
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/products?page=1",
    "last": "https://<api-host>/api/v1/products?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/products",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Məhsul yarat

**Endpoint** · `POST /api/v1/products`

Yeni məhsul yaradır. `prices`, `packagings`, `suppliers`, `reorder_rules` və `managed_variants` eyni sorğuda göndərilə bilər. Şəkil göndərmək üçün sorğunu `multipart/form-data` ilə göndərin.

**İcazə** · `products.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {},
  "query": {},
  "body": {
    "name": "Su 0.5 L",
    "type": 1,
    "category_id": "22222222-2222-4222-8222-222222222222",
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "tax_id": "44444444-4444-4444-8444-444444444444",
    "default_code": "SU-05",
    "barcodes": [
      {
        "code": "4760000000017",
        "is_primary": true,
        "type": "EAN13"
      }
    ],
    "price": 25.5,
    "buy_price": 18,
    "min_price": 22,
    "tracking": "quantity",
    "active": true,
    "tag_ids": [
      "66666666-6666-4666-8666-666666666666"
    ],
    "prices": [
      {
        "price_type_id": "55555555-5555-4555-8555-555555555555",
        "price": 22
      }
    ],
    "packagings": [
      {
        "unit_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "quantity_in_inventory_unit": 12,
        "purchase_price": 6,
        "sale_price": 8.4,
        "barcode": "4760000000024"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Məhsul yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Su 0.5 L",
    "description": null,
    "color": null,
    "type": 1,
    "active": true,
    "category_id": "22222222-2222-4222-8222-222222222222",
    "category_name": "İçkilər",
    "department_id": null,
    "department_name": null,
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "unit_name": "Ədəd",
    "tax_id": "44444444-4444-4444-8444-444444444444",
    "tax_name": "ƏDV 18%",
    "expense_category_id": null,
    "expense_category_name": null,
    "product_group_id": null,
    "product_group_name": null,
    "product_template_id": null,
    "variant_parent_id": null,
    "is_variant_parent": false,
    "default_code": "SU-05",
    "barcode": "4760000000017",
    "barcodes": [
      {
        "id": "4760000000017",
        "code": "4760000000017",
        "is_primary": true,
        "type": "EAN13"
      }
    ],
    "plu": null,
    "is_weight": false,
    "is_scale_item": false,
    "is_complimentary": false,
    "price": "25.50000000",
    "buy_price": "18.00000000",
    "min_price": "22.00",
    "standard_cost": "17.80000000",
    "resolved_price": "25.50000000",
    "resolved_buy_price": "18.00000000",
    "resolved_min_price": "22.00",
    "branch_pricing": {
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "is_available": true,
      "sale_price": "25.50000000",
      "min_price": "22.00",
      "purchase_price": "18.00000000",
      "overrides": {
        "sale_price": false,
        "min_price": false,
        "purchase_price": false
      }
    },
    "tracking": "quantity",
    "track_lots": false,
    "track_serials": false,
    "requires_expiration_date": false,
    "serial_batch_required": false,
    "shelf_life_days": null,
    "expiration_alert_days": null,
    "removal_days": null,
    "best_before_days": null,
    "minimum_receipt_shelf_life_days": 0,
    "minimum_delivery_shelf_life_days": 0,
    "expiration_responsible_employee_id": null,
    "weight": null,
    "volume": null,
    "min_stock": "10.00000000",
    "income_account_id": null,
    "stock_output_account_id": null,
    "stock_valuation_account_id": null,
    "image": null,
    "image_preview": null,
    "tag_ids": [
      "66666666-6666-4666-8666-666666666666"
    ],
    "tag_names": [
      "Yeni"
    ],
    "tags": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Yeni",
        "color": "#43A047",
        "active": true
      }
    ],
    "attribute_value_ids": [],
    "attribute_value_names": [],
    "variant_label": "Əsas məhsul",
    "prices": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "price_type_id": "55555555-5555-4555-8555-555555555555",
        "price_type_name": "Topdan",
        "price": "22.00000000"
      }
    ],
    "packagings": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "unit_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "unit_name": "Qutu",
        "quantity_in_inventory_unit": "12.00000000",
        "purchase_price": "6.000000",
        "sale_price": "8.400000",
        "barcode": "4760000000024",
        "active": true
      }
    ],
    "suppliers": [],
    "reorder_rules": [],
    "variant_ids": [],
    "quantity": "120.00000000",
    "stock_on_hand": "120.00000000",
    "stock_reserved": "5.00000000",
    "stock_available": "115.00000000",
    "store_is_published": false,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Məhsulu oxu

**Endpoint** · `GET /api/v1/products/{product}`

Məhsulun tam məlumatını qalıq və filial qiyməti ilə qaytarır.

**İcazə** · `products.read`

Query: `filter[branch_id]` — `resolved_*` və `branch_pricing` bu filial üzrə hesablanır; `managed_variants` — response-a variant sətirlərini əlavə edir.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "product": "11111111-1111-4111-8111-111111111111"
  },
  "query": {
    "filter[branch_id]": "88888888-8888-4888-8888-888888888888"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Məhsul yükləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Su 0.5 L",
    "description": null,
    "color": null,
    "type": 1,
    "active": true,
    "category_id": "22222222-2222-4222-8222-222222222222",
    "category_name": "İçkilər",
    "department_id": null,
    "department_name": null,
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "unit_name": "Ədəd",
    "tax_id": "44444444-4444-4444-8444-444444444444",
    "tax_name": "ƏDV 18%",
    "expense_category_id": null,
    "expense_category_name": null,
    "product_group_id": null,
    "product_group_name": null,
    "product_template_id": null,
    "variant_parent_id": null,
    "is_variant_parent": false,
    "default_code": "SU-05",
    "barcode": "4760000000017",
    "barcodes": [
      {
        "id": "4760000000017",
        "code": "4760000000017",
        "is_primary": true,
        "type": "EAN13"
      }
    ],
    "plu": null,
    "is_weight": false,
    "is_scale_item": false,
    "is_complimentary": false,
    "price": "25.50000000",
    "buy_price": "18.00000000",
    "min_price": "22.00",
    "standard_cost": "17.80000000",
    "resolved_price": "25.50000000",
    "resolved_buy_price": "18.00000000",
    "resolved_min_price": "22.00",
    "branch_pricing": {
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "is_available": true,
      "sale_price": "25.50000000",
      "min_price": "22.00",
      "purchase_price": "18.00000000",
      "overrides": {
        "sale_price": false,
        "min_price": false,
        "purchase_price": false
      }
    },
    "tracking": "quantity",
    "track_lots": false,
    "track_serials": false,
    "requires_expiration_date": false,
    "serial_batch_required": false,
    "shelf_life_days": null,
    "expiration_alert_days": null,
    "removal_days": null,
    "best_before_days": null,
    "minimum_receipt_shelf_life_days": 0,
    "minimum_delivery_shelf_life_days": 0,
    "expiration_responsible_employee_id": null,
    "weight": null,
    "volume": null,
    "min_stock": "10.00000000",
    "income_account_id": null,
    "stock_output_account_id": null,
    "stock_valuation_account_id": null,
    "image": null,
    "image_preview": null,
    "tag_ids": [
      "66666666-6666-4666-8666-666666666666"
    ],
    "tag_names": [
      "Yeni"
    ],
    "tags": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Yeni",
        "color": "#43A047",
        "active": true
      }
    ],
    "attribute_value_ids": [],
    "attribute_value_names": [],
    "variant_label": "Əsas məhsul",
    "prices": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "price_type_id": "55555555-5555-4555-8555-555555555555",
        "price_type_name": "Topdan",
        "price": "22.00000000"
      }
    ],
    "packagings": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "unit_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "unit_name": "Qutu",
        "quantity_in_inventory_unit": "12.00000000",
        "purchase_price": "6.000000",
        "sale_price": "8.400000",
        "barcode": "4760000000024",
        "active": true
      }
    ],
    "suppliers": [],
    "reorder_rules": [],
    "variant_ids": [],
    "quantity": "120.00000000",
    "stock_on_hand": "120.00000000",
    "stock_reserved": "5.00000000",
    "stock_available": "115.00000000",
    "store_is_published": false,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Məhsulu yenilə

**Endpoint** · `PUT /api/v1/products/{product}`

Məhsulu yeniləyir. `PATCH` da eyni qaydada işləyir; hər iki halda `name` məcburidir. Göndərilməyən sahələr dəyişmir; göndərilən `prices`, `packagings`, `suppliers`, `reorder_rules`, `barcodes` siyahıları yenilənir.

**İcazə** · `products.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "name": "Su 0.5 L",
    "price": 26,
    "min_price": 23
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Məhsul yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Su 0.5 L",
    "description": null,
    "color": null,
    "type": 1,
    "active": true,
    "category_id": "22222222-2222-4222-8222-222222222222",
    "category_name": "İçkilər",
    "department_id": null,
    "department_name": null,
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "unit_name": "Ədəd",
    "tax_id": "44444444-4444-4444-8444-444444444444",
    "tax_name": "ƏDV 18%",
    "expense_category_id": null,
    "expense_category_name": null,
    "product_group_id": null,
    "product_group_name": null,
    "product_template_id": null,
    "variant_parent_id": null,
    "is_variant_parent": false,
    "default_code": "SU-05",
    "barcode": "4760000000017",
    "barcodes": [
      {
        "id": "4760000000017",
        "code": "4760000000017",
        "is_primary": true,
        "type": "EAN13"
      }
    ],
    "plu": null,
    "is_weight": false,
    "is_scale_item": false,
    "is_complimentary": false,
    "price": "26.00000000",
    "buy_price": "18.00000000",
    "min_price": "23.00",
    "standard_cost": "17.80000000",
    "resolved_price": "26.00000000",
    "resolved_buy_price": "18.00000000",
    "resolved_min_price": "23.00",
    "branch_pricing": {
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "is_available": true,
      "sale_price": "26.00000000",
      "min_price": "23.00",
      "purchase_price": "18.00000000",
      "overrides": {
        "sale_price": false,
        "min_price": false,
        "purchase_price": false
      }
    },
    "tracking": "quantity",
    "track_lots": false,
    "track_serials": false,
    "requires_expiration_date": false,
    "serial_batch_required": false,
    "shelf_life_days": null,
    "expiration_alert_days": null,
    "removal_days": null,
    "best_before_days": null,
    "minimum_receipt_shelf_life_days": 0,
    "minimum_delivery_shelf_life_days": 0,
    "expiration_responsible_employee_id": null,
    "weight": null,
    "volume": null,
    "min_stock": "10.00000000",
    "income_account_id": null,
    "stock_output_account_id": null,
    "stock_valuation_account_id": null,
    "image": null,
    "image_preview": null,
    "tag_ids": [
      "66666666-6666-4666-8666-666666666666"
    ],
    "tag_names": [
      "Yeni"
    ],
    "tags": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Yeni",
        "color": "#43A047",
        "active": true
      }
    ],
    "attribute_value_ids": [],
    "attribute_value_names": [],
    "variant_label": "Əsas məhsul",
    "prices": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "price_type_id": "55555555-5555-4555-8555-555555555555",
        "price_type_name": "Topdan",
        "price": "22.00000000"
      }
    ],
    "packagings": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "unit_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "unit_name": "Qutu",
        "quantity_in_inventory_unit": "12.00000000",
        "purchase_price": "6.000000",
        "sale_price": "8.400000",
        "barcode": "4760000000024",
        "active": true
      }
    ],
    "suppliers": [],
    "reorder_rules": [],
    "variant_ids": [],
    "quantity": "120.00000000",
    "stock_on_hand": "120.00000000",
    "stock_reserved": "5.00000000",
    "stock_available": "115.00000000",
    "store_is_published": false,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Məhsulu sil

**Endpoint** · `DELETE /api/v1/products/{product}`

Məhsulu silir. Variantları olan əsas məhsul və sənəddə istifadə olunmuş variant silinmir; belə hallarda məhsulu deaktiv edin və ya arxivləyin.

**İcazə** · `products.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product deleted successfully.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — məhsul tapılmır; `422` — variantları olan əsas məhsuldur (`PRODUCT_HAS_VARIANTS`) və ya variant sənəddə istifadə olunub (`PRODUCT_VARIANT_IN_USE`).

### Arxivlə / arxivdən çıxar

**Endpoint** · `PATCH /api/v1/products/{record}/archive`

Məhsul qeydini arxivə köçürür (`archived: true`) və ya arxivdən qaytarır (`archived: false`). Arxivlənmiş qeydlər siyahıda default görünmür; onları `archive_view=archived` və ya `archive_view=all` ilə oxuyun.

**İcazə** · `products.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "record": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "archived": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — `archived` göndərilməyib.

### Variantları al

**Endpoint** · `GET /api/v1/products/{product}/variants`

Məhsulun aid olduğu variant qrupundakı bütün məhsulları qalıq və barkodlarla qaytarır. Variant qrupu yoxdursa yalnız məhsulun özü gəlir.

**İcazə** · `products.read`

Query: `include_deleted` — `true` olarsa silinmiş variantlar da `deleted_at` ilə qaytarılır.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "product": "11111111-1111-4111-8111-111111111111"
  },
  "query": {
    "include_deleted": false
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "Su 0.5 L",
      "type": 1,
      "active": true,
      "category_id": "22222222-2222-4222-8222-222222222222",
      "category_name": "İçkilər",
      "unit_id": "33333333-3333-4333-8333-333333333333",
      "unit_name": "Ədəd",
      "tax_id": "44444444-4444-4444-8444-444444444444",
      "tax_name": "ƏDV 18%",
      "default_code": "SU-05",
      "barcode": "4760000000017",
      "price": "25.50000000",
      "buy_price": "18.00000000",
      "image": null,
      "image_preview": null,
      "prices": [
        {
          "id": "77777777-7777-4777-8777-777777777777",
          "price_type_id": "55555555-5555-4555-8555-555555555555",
          "price_type_name": "Topdan",
          "price": "22.00000000"
        }
      ],
      "variant_parent_id": null,
      "is_variant_parent": false,
      "tag_ids": [
        "66666666-6666-4666-8666-666666666666"
      ],
      "tag_names": [
        "Yeni"
      ],
      "tags": [
        {
          "id": "66666666-6666-4666-8666-666666666666",
          "name": "Yeni",
          "color": "#43A047",
          "active": true
        }
      ],
      "attribute_value_ids": [],
      "attribute_value_names": [],
      "variant_label": "Əsas məhsul",
      "tracking": "quantity",
      "track_lots": false,
      "track_serials": false,
      "resolved_price": "25.50000000",
      "resolved_buy_price": "18.00000000",
      "resolved_min_price": "22.00",
      "quantity": "120.00000000",
      "stock_on_hand": "120.00000000",
      "stock_reserved": "5.00000000",
      "stock_available": "115.00000000",
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00",
      "barcodes": [
        {
          "id": "4760000000017",
          "code": "4760000000017",
          "is_primary": true,
          "type": "EAN13"
        }
      ],
      "deleted_at": null
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Barkodla məhsul tap

**Endpoint** · `GET /api/v1/products/barcodes/resolve`

Barkoda görə aktiv məhsulu tapır. Barkod qablaşdırmaya aiddirsə `packaging_id`, `unit_id`, `quantity_in_inventory_unit` və qiymətlər həmin qablaşdırmadan gəlir.

**İcazə** · `products.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "code": "4760000000024"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Su 0.5 L",
    "description": null,
    "color": null,
    "type": 1,
    "active": true,
    "category_id": "22222222-2222-4222-8222-222222222222",
    "category_name": "İçkilər",
    "department_id": null,
    "department_name": null,
    "unit_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "unit_name": "Qutu",
    "tax_id": "44444444-4444-4444-8444-444444444444",
    "tax_name": "ƏDV 18%",
    "expense_category_id": null,
    "expense_category_name": null,
    "product_group_id": null,
    "product_group_name": null,
    "product_template_id": null,
    "variant_parent_id": null,
    "is_variant_parent": false,
    "default_code": "SU-05",
    "barcode": "4760000000017",
    "barcodes": [
      {
        "id": "4760000000017",
        "code": "4760000000017",
        "is_primary": true,
        "type": "EAN13"
      }
    ],
    "plu": null,
    "is_weight": false,
    "is_scale_item": false,
    "is_complimentary": false,
    "price": "25.50000000",
    "buy_price": "18.00000000",
    "min_price": "22.00",
    "standard_cost": "17.80000000",
    "resolved_price": "8.400000",
    "resolved_buy_price": "6.000000",
    "resolved_min_price": "22.00",
    "branch_pricing": {
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "is_available": true,
      "sale_price": "25.50000000",
      "min_price": "22.00",
      "purchase_price": "18.00000000",
      "overrides": {
        "sale_price": false,
        "min_price": false,
        "purchase_price": false
      }
    },
    "tracking": "quantity",
    "track_lots": false,
    "track_serials": false,
    "requires_expiration_date": false,
    "serial_batch_required": false,
    "shelf_life_days": null,
    "expiration_alert_days": null,
    "removal_days": null,
    "best_before_days": null,
    "minimum_receipt_shelf_life_days": 0,
    "minimum_delivery_shelf_life_days": 0,
    "expiration_responsible_employee_id": null,
    "weight": null,
    "volume": null,
    "min_stock": "10.00000000",
    "income_account_id": null,
    "stock_output_account_id": null,
    "stock_valuation_account_id": null,
    "image": null,
    "image_preview": null,
    "tag_ids": [
      "66666666-6666-4666-8666-666666666666"
    ],
    "tag_names": [
      "Yeni"
    ],
    "tags": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Yeni",
        "color": "#43A047",
        "active": true
      }
    ],
    "attribute_value_ids": [],
    "attribute_value_names": [],
    "variant_label": "Əsas məhsul",
    "prices": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "price_type_id": "55555555-5555-4555-8555-555555555555",
        "price_type_name": "Topdan",
        "price": "22.00000000"
      }
    ],
    "packagings": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "unit_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "unit_name": "Qutu",
        "quantity_in_inventory_unit": "12.00000000",
        "purchase_price": "6.000000",
        "sale_price": "8.400000",
        "barcode": "4760000000024",
        "active": true
      }
    ],
    "suppliers": [],
    "reorder_rules": [],
    "variant_ids": [],
    "quantity": "1",
    "stock_on_hand": "120.00000000",
    "stock_reserved": "5.00000000",
    "stock_available": "115.00000000",
    "store_is_published": false,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00",
    "scanned_barcode": "4760000000024",
    "inventory_unit_id": "33333333-3333-4333-8333-333333333333",
    "inventory_unit_name": "Ədəd",
    "packaging_id": "99999999-9999-4999-8999-999999999999",
    "quantity_in_inventory_unit": "12.00000000"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — barkod və ya aktiv məhsul tapılmır; `422` — `code` göndərilməyib.

### Filial qiymətini yaz

**Endpoint** · `PUT /api/v1/branches/{branch}/products/{product}/settings`

Məhsul üçün filiala məxsus qiyməti və satışa açıqlığı yazır. `null` göndərilən qiymət üçün məhsulun əsas qiyməti istifadə olunur.

**İcazə** · `branch_product_settings.update`

Body: `is_available` (boolean, opsional), `sale_price`, `min_price`, `purchase_price` (decimal/null, 0 və ya daha böyük).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "branch": "88888888-8888-4888-8888-888888888888",
    "product": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "is_available": true,
    "sale_price": 24.9,
    "min_price": 22,
    "purchase_price": 18
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "is_available": true,
    "sale_price": "24.90000000",
    "min_price": "22.00",
    "purchase_price": "18.00000000",
    "overrides": {
      "sale_price": true,
      "min_price": true,
      "purchase_price": true
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — filial və ya məhsul tapılmır; `422` — qiymət mənfidir və ya rəqəm deyil.

### Filial qiymətini sil

**Endpoint** · `DELETE /api/v1/branches/{branch}/products/{product}/settings`

Filiala məxsus qiyməti silir; bundan sonra filialda məhsulun əsas qiymətləri istifadə olunur.

**İcazə** · `branch_product_settings.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "branch": "88888888-8888-4888-8888-888888888888",
    "product": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "is_available": true,
    "sale_price": "25.50000000",
    "min_price": "22.00",
    "purchase_price": "18.00000000",
    "overrides": {
      "sale_price": false,
      "min_price": false,
      "purchase_price": false
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — filial və ya məhsul tapılmır.
