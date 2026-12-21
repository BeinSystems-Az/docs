---
sidebar_position: 6
title: Stok hesabatları
---

# Stok hesabatları

Anbar qalığı, stok kartı, dövriyyə, saxlama müddəti, az qalan stok, stok dəyəri və avadanlıq qalığı hesabatları. Hamısı yalnız oxuyur, heç nəyi dəyişmir.

:::info Kontekst
Integration token · `stock_reports.read`
:::

Nəticə yalnız token istifadəçisinin görə bildiyi anbarlar üzrə hesablanır.

## Ümumi query parametrləri

Bütün stok hesabatları eyni parametrləri qəbul edir; hər hesabat yalnız ona aid olanları istifadə edir. Parametri birbaşa (`stock_id=...`) və ya `filter[stock_id]=...` kimi göndərmək olar.

| Parametr | Tip | Məna |
| --- | --- | --- |
| `stock_id` | UUID | Anbar üzrə filtr. |
| `product_id` | UUID | Məhsul üzrə filtr (variantlı məhsulda variantları da daxildir). |
| `category_id` | UUID | Məhsul kateqoriyası üzrə filtr. |
| `lot_id` | UUID | Lot/seriya üzrə filtr. |
| `batch_id` | UUID | Partiya üzrə filtr. |
| `from_stock_id`, `to_stock_id` | UUID | Hərəkətin çıxış və giriş anbarı. |
| `partner_id` | UUID | Sənədin tərəf-müqabili. |
| `date_from`, `date_to` | date | Dövr. `date_to` ≥ `date_from`. `as_of` ilə birlikdə göndərilmir. |
| `as_of` | date | Konkret tarixə vəziyyət. `date_from`/`date_to` ilə birlikdə göndərilmir. |
| `group_by` | enum | `product` (default) və ya `stock`. |
| `state`, `document_type` | string | Hərəkətin sənəd vəziyyəti və tipi üzrə filtr. |
| `search` | string | Məhsul adı, kodu və ya barkodu üzrə axtarış (maks. 255). |
| `stockout_in_period` | boolean | Yalnız dövr ərzində qalığı sıfıra düşən məhsullar (`on-hand`). `date_from` və `date_to` tələb edir. |
| `page`, `per_page` | integer | Səhifələmə; `per_page` default 50, maks. 200. |

## Cavab quruluşu

Hər hesabat `data` daxilində eyni quruluşu qaytarır:

| Field | Tip | Məna |
| --- | --- | --- |
| `filters` | object | Tətbiq olunmuş filtrlər. |
| `columns` | array | Cədvəl sütunları: `key`, `label`, `type` (`text`, `date`, `quantity`, `money`, `number`), `align`. |
| `rows` | array | Cari səhifənin sətirləri. Sütun açarlarından əlavə `product_id`, `stock_id`, `lot_id` kimi ID-lər də olur. |
| `summary` | object | Bütün filtrlənmiş nəticə üzrə yekunlar (hesabata görə dəyişir). |
| `pagination` | object | `page`, `per_page`, `total`, `last_page`. |
| `meta` | object | Səhifələmə və `totals.values` — sütunlar üzrə cəmlər. Response-un yuxarı səviyyəsində də təkrarlanır. |

Miqdarlar 8, pul məbləğləri sətirlərdə 2 onluq dəqiqliklə qaytarılır.

## Endpointlər

### Mövcud qalıq

**Endpoint** · `GET /api/v1/stock-reports/on-hand`

Məhsul (və ya `group_by=stock` ilə məhsul + anbar) üzrə ilkin qalıq, giriş, çıxış, son qalıq, rezerv, sərbəst qalıq və dəyəri qaytarır. Tarix göndərilməsə cari qalıq göstərilir.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "group_by": "product",
    "search": "un",
    "page": 1,
    "per_page": 50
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
    "filters": {
      "stock_id": "33333333-3333-4333-8333-333333333333",
      "group_by": "product",
      "search": "un",
      "page": 1,
      "per_page": 50
    },
    "columns": [
      { "key": "product_code", "label": "Kod", "type": "text", "align": "left" },
      { "key": "closing_quantity", "label": "Qalıq", "type": "quantity", "align": "right" },
      { "key": "closing_value", "label": "Qalıq məbləği", "type": "money", "align": "right" }
    ],
    "summary": {
      "opening_quantity": 0,
      "in_quantity": 120,
      "out_quantity": 20,
      "closing_quantity": 100,
      "closing_reserved_quantity": 10,
      "closing_available_quantity": 90,
      "reservation_history_complete": true,
      "closing_value": 150,
      "average_unit_cost": 1.5
    },
    "rows": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_code": "P-001",
        "product_name": "Un 1 kq",
        "category_name": "Qida",
        "unit_name": "ədəd",
        "stock_id": null,
        "stock_name": null,
        "opening_quantity": 0,
        "in_quantity": 120,
        "out_quantity": 20,
        "closing_quantity": 100,
        "closing_reserved_quantity": 10,
        "closing_available_quantity": 90,
        "closing_unit_cost": 1.5,
        "closing_value": 150
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 },
    "meta": {
      "page": 1,
      "per_page": 50,
      "total": 1,
      "last_page": 1,
      "current_page": 1,
      "from": 1,
      "to": 1,
      "totals": { "values": { "closing_quantity": "100.00000000", "closing_value": "150.00" }, "by_currency": [] }
    }
  },
  "meta": {
    "page": 1,
    "per_page": 50,
    "total": 1,
    "last_page": 1,
    "current_page": 1,
    "from": 1,
    "to": 1,
    "totals": { "values": { "closing_quantity": "100.00000000", "closing_value": "150.00" }, "by_currency": [] }
  }
}
```

Rezerv tarixçəsi tam deyilsə, `reservation_history_complete` `false` olur və rezerv/sərbəst qalıq sahələri `null` qaytarılır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur · `403` — icazə yoxdur · `422` — filtr yanlışdır və ya `stockout_in_period` üçün tarix aralığı verilməyib.

### Anbarlar üzrə qalıq

**Endpoint** · `GET /api/v1/stock-reports/on-hand-by-warehouse`

Hər məhsul üçün bir sətir və hər anbar üçün ayrıca fiziki və sərbəst qalıq sütunu qaytarır.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "category_id": "55555555-5555-4555-8555-555555555555",
    "page": 1,
    "per_page": 50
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
    "filters": { "category_id": "55555555-5555-4555-8555-555555555555" },
    "warehouses": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Mərkəzi anbar",
        "code": "A1",
        "quantity_key": "stock_33333333-3333-4333-8333-333333333333_quantity",
        "available_key": "stock_33333333-3333-4333-8333-333333333333_available"
      }
    ],
    "columns": [
      { "key": "product_name", "label": "Məhsul", "type": "text", "align": "left" },
      { "key": "stock_33333333-3333-4333-8333-333333333333_quantity", "label": "Mərkəzi anbar (A1)", "type": "quantity", "align": "right", "stock_id": "33333333-3333-4333-8333-333333333333", "balance_type": "physical" },
      { "key": "closing_quantity", "label": "Qalıq", "type": "quantity", "align": "right" }
    ],
    "summary": { "closing_quantity": 100, "closing_value": 150 },
    "rows": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_name": "Un 1 kq",
        "stock_33333333-3333-4333-8333-333333333333_quantity": 100,
        "stock_33333333-3333-4333-8333-333333333333_available": 90,
        "closing_quantity": 100,
        "closing_available_quantity": 90,
        "closing_value": 150
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.

### Qablaşdırma üzrə qalıq

**Endpoint** · `GET /api/v1/stock-reports/on-hand-by-packaging`

Cari qalığı aktiv qablaşdırma vahidlərinə bölür: hər qablaşdırma üçün tam qutu sayı və qutuya sığmayan açıq miqdar.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "product_id": "44444444-4444-4444-8444-444444444444"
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
    "filters": { "product_id": "44444444-4444-4444-8444-444444444444" },
    "packagings": [
      { "id": "66666666-6666-4666-8666-666666666666", "name": "Qutu", "quantity_key": "packaging_66666666_6666_4666_8666_666666666666" }
    ],
    "columns": [
      { "key": "open_quantity", "label": "Açıq", "type": "number", "align": "right" },
      { "key": "packaging_66666666_6666_4666_8666_666666666666", "label": "Qutu", "type": "number", "align": "right" },
      { "key": "closing_quantity", "label": "Ümumi qalıq", "type": "number", "align": "right" }
    ],
    "rows": [
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_code": "P-001",
        "product_name": "Un 1 kq",
        "unit_name": "ədəd",
        "packaging_66666666_6666_4666_8666_666666666666": 8,
        "open_quantity": "4.00000000",
        "closing_quantity": "100.00000000",
        "closing_reserved_quantity": "10.00000000",
        "closing_available_quantity": "90.00000000"
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.

### Stok kartı

**Endpoint** · `GET /api/v1/stock-reports/stock-card`

Bir məhsulun hərəkətlərini (giriş, çıxış, köçürmə) qalıq və dəyərlə birlikdə qaytarır. Sətirlər yenidən köhnəyə sıralanır.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "product_id": "44444444-4444-4444-8444-444444444444",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date_from": "2026-12-01",
    "date_to": "2026-12-21"
  },
  "body": {}
}
```

`product_id` zəruridir.

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "filters": {
      "product_id": "44444444-4444-4444-8444-444444444444",
      "stock_id": "33333333-3333-4333-8333-333333333333",
      "date_from": "2026-12-01",
      "date_to": "2026-12-21"
    },
    "columns": [
      { "key": "date", "label": "Tarix", "type": "date", "align": "left" },
      { "key": "document_name", "label": "Sənəd", "type": "text", "align": "left" },
      { "key": "in_quantity", "label": "Giriş miqdarı", "type": "quantity", "align": "right" },
      { "key": "balance_quantity", "label": "Yekun qalıq", "type": "quantity", "align": "right" }
    ],
    "summary": {
      "opening_quantity": 0,
      "closing_quantity": 100,
      "closing_value": 150,
      "period_days": 21
    },
    "rows": [
      {
        "date": "2026-12-05T10:00:00+04:00",
        "document_id": "77777777-7777-4777-8777-777777777777",
        "document_name": "PR-0001",
        "document_type": "purchase_receipt",
        "partner_id": "88888888-8888-4888-8888-888888888888",
        "partner_name": "Təchizatçı MMC",
        "product_id": "44444444-4444-4444-8444-444444444444",
        "lot_id": null,
        "from_stock_id": null,
        "to_stock_id": "33333333-3333-4333-8333-333333333333",
        "destination_stock_name": "Mərkəzi anbar",
        "movement_type": "in",
        "in_quantity": 100,
        "out_quantity": 0,
        "in_value": 150,
        "out_value": 0,
        "unit_cost": 1.5,
        "balance_quantity": 100,
        "balance_unit_cost": 1.5,
        "balance_value": 150
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

`movement_type`: `in`, `out` və ya `transfer`.

**Xətalar** · `401` · `403` · `422` — `product_id` yoxdur və ya filtr yanlışdır.

### Saxlama müddəti

**Endpoint** · `GET /api/v1/stock-reports/storage-duration`

Anbarda qalan hər daxilolma partiyasının neçə gündür saxlandığını, son istifadə tarixini və qalıq dəyərini qaytarır. Tarix `as_of` (və ya `date_to`) ilə verilir, göndərilməsə bu gün götürülür.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "as_of": "2026-12-21",
    "stock_id": "33333333-3333-4333-8333-333333333333"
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
    "filters": { "as_of": "2026-12-21", "stock_id": "33333333-3333-4333-8333-333333333333" },
    "columns": [
      { "key": "storage_days", "label": "Saxlanma müddəti (gün)", "type": "number", "align": "right" },
      { "key": "remaining_value", "label": "Qalıq məbləği", "type": "money", "align": "right" }
    ],
    "summary": {
      "products": 1,
      "lots": 0,
      "remaining_quantity": 100,
      "remaining_value": 150,
      "weighted_average_storage_days": 16,
      "maximum_storage_days": 16,
      "oldest_receipt_date": "2026-12-05",
      "expired_rows": 0,
      "buckets": []
    },
    "rows": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_name": "Un 1 kq",
        "stock_name": "Mərkəzi anbar",
        "date": "2026-12-05",
        "storage_days": 16,
        "expiration_date": null,
        "days_to_expiry": null,
        "remaining_quantity": 100,
        "unit_cost": 1.5,
        "remaining_value": 150
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.

### Stok dövriyyəsi

**Endpoint** · `GET /api/v1/stock-reports/turnover`

Dövr üzrə açılış, giriş, çıxış, son qalıq, orta stok, dövriyyə əmsalı və stok günlərini qaytarır. Tarix göndərilməsə son 30 gün götürülür.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-12-01",
    "date_to": "2026-12-21",
    "group_by": "product"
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
    "filters": { "date_from": "2026-12-01", "date_to": "2026-12-21", "group_by": "product" },
    "columns": [
      { "key": "turnover_ratio", "label": "Dövriyyə əmsalı", "type": "number", "align": "right" },
      { "key": "days_on_hand", "label": "Stok günü", "type": "number", "align": "right" }
    ],
    "summary": {
      "opening_quantity": 0,
      "opening_value": 0,
      "in_quantity": 120,
      "in_value": 180,
      "out_quantity": 20,
      "out_value": 30,
      "closing_quantity": 100,
      "closing_value": 150,
      "average_value": 75,
      "turnover_ratio": 0.4,
      "days_on_hand": 52.5,
      "movement_count": 3
    },
    "rows": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_name": "Un 1 kq",
        "opening_quantity": 0,
        "in_quantity": 120,
        "out_quantity": 20,
        "closing_quantity": 100,
        "closing_value": 150,
        "turnover_ratio": 0.4,
        "days_on_hand": 52.5,
        "movement_count": 3
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.

### Az qalan stok

**Endpoint** · `GET /api/v1/stock-reports/low-stock`

Minimum qalıqdan aşağı düşən məhsulları, çatışmazlığı, tövsiyə olunan sifariş miqdarını və təxmini tükənmə tarixini qaytarır. Orta gündəlik çıxış dövr üzrə hesablanır; tarix göndərilməsə son 30 gün götürülür. `stock_id` göndərildikdə tövsiyə olunan sifariş həmin anbarın sifariş qaydalarına görə hesablanır, əks halda çatışmayan miqdara bərabərdir.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "category_id": "55555555-5555-4555-8555-555555555555"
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
    "filters": { "stock_id": "33333333-3333-4333-8333-333333333333", "category_id": "55555555-5555-4555-8555-555555555555" },
    "columns": [
      { "key": "available_quantity", "label": "Sərbəst qalıq", "type": "quantity", "align": "right" },
      { "key": "minimum_quantity", "label": "Minimum qalıq", "type": "quantity", "align": "right" },
      { "key": "recommended_order_quantity", "label": "Tövsiyə olunan sifariş", "type": "quantity", "align": "right" }
    ],
    "summary": {
      "products": 1,
      "out_of_stock_products": 0,
      "shortage_quantity": 15,
      "recommended_order_quantity": 40,
      "available_value": 7.5,
      "shortage_value": 22.5
    },
    "rows": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_name": "Un 1 kq",
        "on_hand_quantity": 8,
        "reserved_quantity": 3,
        "available_quantity": 5,
        "minimum_quantity": 20,
        "incoming_quantity": 0,
        "target_quantity": 45,
        "shortage_quantity": 15,
        "recommended_order_quantity": 40,
        "average_daily_out_quantity": 1,
        "days_of_cover": 5,
        "estimated_stockout_date": "2026-12-26"
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.

### Stok dəyəri

**Endpoint** · `GET /api/v1/stock-reports/valuation`

Məhsul, anbar və lot üzrə açılış, giriş, çıxış və son qalığın miqdar və maya dəyərini qaytarır.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-12-01",
    "date_to": "2026-12-21",
    "stock_id": "33333333-3333-4333-8333-333333333333"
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
    "filters": { "date_from": "2026-12-01", "date_to": "2026-12-21", "stock_id": "33333333-3333-4333-8333-333333333333" },
    "columns": [
      { "key": "closing_quantity", "label": "Son qalıq", "type": "quantity", "align": "right" },
      { "key": "closing_value", "label": "Son maya dəyəri", "type": "money", "align": "right" }
    ],
    "summary": {
      "opening_quantity": 0,
      "opening_value": 0,
      "in_quantity": 120,
      "in_value": 180,
      "out_quantity": 20,
      "out_value": 30,
      "closing_quantity": 100,
      "closing_value": 150
    },
    "rows": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_name": "Un 1 kq",
        "stock_id": "33333333-3333-4333-8333-333333333333",
        "stock_name": "Mərkəzi anbar",
        "lot_id": null,
        "closing_quantity": 100,
        "closing_value": 150,
        "closing_unit_cost": 1.5
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.

### Avadanlıq qalığı

**Endpoint** · `GET /api/v1/stock-reports/equipment`

Avadanlıq kimi alınmış malların alış sənədi üzrə qalığını qaytarır: alınan, köçürülən, qaytarılan, uçota alınan miqdar, sərbəst qalıq və qalıq məbləği.

**İcazə** · `stock_reports.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "as_of": "2026-12-21"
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
    "filters": { "stock_id": "33333333-3333-4333-8333-333333333333", "as_of": "2026-12-21" },
    "columns": [
      { "key": "purchase_name", "label": "Alış sənədi", "type": "text", "align": "left" },
      { "key": "closing_quantity", "label": "Avadanlıq qalığı", "type": "quantity", "align": "right" },
      { "key": "closing_value", "label": "Qalıq məbləği", "type": "money", "align": "right" }
    ],
    "rows": [
      {
        "id": "99999999-9999-4999-8999-999999999999:33333333-3333-4333-8333-333333333333",
        "source_journal_item_id": "99999999-9999-4999-8999-999999999999",
        "product_id": "44444444-4444-4444-8444-444444444444",
        "product_name": "Noutbuk",
        "stock_id": "33333333-3333-4333-8333-333333333333",
        "stock_name": "Mərkəzi anbar",
        "purchase_name": "PR-0002",
        "date": "2026-12-03",
        "in_quantity": "5.00000000",
        "transferred_in_quantity": "0.00000000",
        "transferred_out_quantity": "0.00000000",
        "returned_quantity": "0.00000000",
        "recognized_quantity": "2.00000000",
        "closing_quantity": "3.00000000",
        "available_quantity": "3.00000000",
        "closing_value": 4500
      }
    ],
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 }
  }
}
```

**Xətalar** · `401` · `403` · `422` — filtr yanlışdır.
