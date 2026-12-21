---
sidebar_position: 3
title: Lot və seriyalar
---

# Lot və seriyalar

Lot və seriya nömrələri lot və ya seriya izlənən məhsulların partiyalarını müəyyən edir. Anbar sənədi sətirlərində `lot_id` kimi istifadə olunur. `/api/v1/stock-serials` endpointləri eyni kontraktla yalnız seriya nömrələri ilə işləyir.

:::info Kontekst
Integration token · `stock_lots.read/create/update`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Lot və ya seriyanın identifikatorudur. |
| `product_id` | UUID | Məhsul. Yaradarkən məcburidir, sonra dəyişmir. Məhsulda lot və ya seriya izləməsi aktiv olmalıdır. |
| `name` | string | Lot və ya seriya nömrəsi. Məcburidir, maksimum 190 simvol, eyni məhsul daxilində unikaldır. Hərəkəti olandan sonra dəyişmir. |
| `batch_id` | UUID/null | Partiya. Yalnız seriya üçün; tarixlər partiyadan götürülür. |
| `expiration_date` | date/null | Son istifadə tarixi, `Y-m-d`. |
| `manufactured_date`, `best_before_date`, `removal_date`, `alert_date` | date/null | İstehsal, tövsiyə olunan istifadə, anbardan çıxarma və xəbərdarlıq tarixləri, `Y-m-d`. |
| `active` | boolean | Yeni əməliyyatlarda seçilə bilməsi. |
| `product_name` | string/null | Məhsulun adı. Yalnız oxunur. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı. |

## Endpointlər

### Siyahını al

**Endpoint** · `GET /api/v1/stock-lots`

Lotları ada görə sıralı, səhifələnmiş qaytarır. `product_id` və `search` (ad) ilə, həmçinin `filter[product_id]`, `filter[expiration_date]`, `filter[active]` ilə süzmək olar. `per_page` maksimum 100-dür. Cavabdakı `data` səhifələmə obyektidir, sətirlər `data.data` içindədir.

**İcazə** · `stock_lots.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "product_id": "66666666-6666-4666-8666-666666666666",
    "search": "LOT",
    "per_page": 25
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
    "current_page": 1,
    "data": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "66666666-6666-4666-8666-666666666666",
        "name": "LOT-2026-001",
        "batch_id": null,
        "expiration_date": "2027-12-31",
        "manufactured_date": "2026-12-01",
        "best_before_date": null,
        "removal_date": null,
        "alert_date": null,
        "active": true,
        "created_at": "2026-12-21T06:00:00.000000Z",
        "updated_at": "2026-12-21T06:00:00.000000Z",
        "deleted_at": null,
        "product_name": "Nümunə məhsul",
        "product": {
          "id": "66666666-6666-4666-8666-666666666666",
          "name": "Nümunə məhsul"
        }
      }
    ],
    "first_page_url": "https://erp.example.test/api/v1/stock-lots?page=1",
    "from": 1,
    "last_page": 1,
    "last_page_url": "https://erp.example.test/api/v1/stock-lots?page=1",
    "next_page_url": null,
    "path": "https://erp.example.test/api/v1/stock-lots",
    "per_page": 25,
    "prev_page_url": null,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur

### Lot yarat

**Endpoint** · `POST /api/v1/stock-lots`

Məhsul üçün yeni lot yaradır. `POST /api/v1/stock-serials` seriya nömrəsi yaradır və məhsulda seriya izləməsi tələb edir.

**İcazə** · `stock_lots.create`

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
    "product_id": "66666666-6666-4666-8666-666666666666",
    "name": "LOT-2026-001",
    "expiration_date": "2027-12-31",
    "manufactured_date": "2026-12-01",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "name": "LOT-2026-001",
    "batch_id": null,
    "expiration_date": "2027-12-31",
    "manufactured_date": "2026-12-01",
    "best_before_date": null,
    "removal_date": null,
    "alert_date": null,
    "active": true,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `422` — məlumat yoxlamadan keçmir (məs. `STOCK_LOT_PRODUCT_UNTRACKED`, `STOCK_SERIAL_PRODUCT_UNTRACKED`).

### Lotu oxu

**Endpoint** · `GET /api/v1/stock-lots/{stock_lot}`

Bir lotu məhsulu ilə qaytarır. Seriya üçün: `GET /api/v1/stock-serials/{stockLot}`.

**İcazə** · `stock_lots.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "stock_lot": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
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
    "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "name": "LOT-2026-001",
    "batch_id": null,
    "expiration_date": "2027-12-31",
    "manufactured_date": "2026-12-01",
    "best_before_date": null,
    "removal_date": null,
    "alert_date": null,
    "active": true,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z",
    "deleted_at": null,
    "product_name": "Nümunə məhsul",
    "product": {
      "id": "66666666-6666-4666-8666-666666666666",
      "name": "Nümunə məhsul"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır.

### Lotu yenilə

**Endpoint** · `PUT|PATCH /api/v1/stock-lots/{stock_lot}`

Göndərilən sahələri yeniləyir. `product_id` dəyişmir. Seriya üçün: `PUT|PATCH /api/v1/stock-serials/{stockLot}`.

**İcazə** · `stock_lots.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stock_lot": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  },
  "query": {},
  "body": {
    "expiration_date": "2028-01-31",
    "active": false
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "name": "LOT-2026-001",
    "batch_id": null,
    "expiration_date": "2028-01-31",
    "manufactured_date": "2026-12-01",
    "best_before_date": null,
    "removal_date": null,
    "alert_date": null,
    "active": false,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir (məs. hərəkəti olan lotun adı dəyişmir — `STOCK_LOT_IDENTITY_LOCKED`).
