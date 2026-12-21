---
sidebar_position: 4
title: Stok sifariş qaydaları
---

# Stok sifariş qaydaları

Sifariş qaydası anbar və məhsul üzrə minimum və hədəf qalığı saxlayır. Qalıq minimuma düşəndə stok tamamlanması hədəfə qədər alış təklif edir.

:::info Kontekst
Integration token · `products.read/update`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qaydanın identifikatorudur. |
| `stock_id` | UUID | Anbar. Məcburidir. Hər anbar və məhsul üçün bir qayda ola bilər. |
| `product_id` | UUID | Məhsul. Məcburidir. |
| `product_supplier_id` | UUID/null | İstifadə olunacaq məhsul təchizatçısı sətri. Aktiv olmalı və eyni məhsula aid olmalıdır. |
| `minimum_quantity` | number/null | Minimum qalıq. Boşdursa məhsulun öz minimum qalığı götürülür. |
| `target_quantity` | number | Hədəf qalıq. Məcburidir, minimumdan böyük olmalıdır. |
| `active` | boolean | Qaydanın aktiv olması. Göndərilməsə `true`. |

## Endpointlər

### Siyahını al

**Endpoint** · `GET /api/v1/stock-reorder-rules`

Qaydaları səhifələnmədən qaytarır. `product_id`, `stock_id` və ya `filter[...]` ilə süzmək olar. Əlaqəli `stock`, `product`, `product_supplier` cavabda obyekt kimi gəlir (nümunədə qısaldılıb).

**İcazə** · `products.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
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
  "data": [
    {
      "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
      "stock_id": "33333333-3333-4333-8333-333333333333",
      "product_id": "66666666-6666-4666-8666-666666666666",
      "product_supplier_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "minimum_quantity": "20.00000000",
      "target_quantity": "100.00000000",
      "active": true,
      "created_at": "2026-12-21T06:00:00.000000Z",
      "updated_at": "2026-12-21T06:00:00.000000Z",
      "stock": {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Əsas anbar"
      },
      "product": {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Nümunə məhsul"
      },
      "product_supplier": {
        "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "supplier_id": "55555555-5555-4555-8555-555555555555",
        "supplier": {
          "id": "55555555-5555-4555-8555-555555555555",
          "name": "Nümunə MMC"
        }
      }
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur

### Qayda yarat

**Endpoint** · `POST /api/v1/stock-reorder-rules`

Anbar və məhsul üçün sifariş qaydası yaradır.

**İcazə** · `products.update`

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
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "product_supplier_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "minimum_quantity": 20,
    "target_quantity": 100,
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "product_supplier_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "minimum_quantity": "20.00000000",
    "target_quantity": "100.00000000",
    "active": true,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z",
    "stock": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Əsas anbar"
    },
    "product": {
      "id": "66666666-6666-4666-8666-666666666666",
      "name": "Nümunə məhsul"
    },
    "product_supplier": {
      "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "supplier_id": "55555555-5555-4555-8555-555555555555",
      "supplier": {
        "id": "55555555-5555-4555-8555-555555555555",
        "name": "Nümunə MMC"
      }
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir.

### Qaydanı yenilə

**Endpoint** · `PUT /api/v1/stock-reorder-rules/{stockReorderRule}`

Qaydanı tam yeniləyir: `stock_id`, `product_id`, `target_quantity` hər dəfə göndərilməlidir.

**İcazə** · `products.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stockReorderRule": "dddddddd-dddd-4ddd-8ddd-dddddddddddd"
  },
  "query": {},
  "body": {
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "product_supplier_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "minimum_quantity": 20,
    "target_quantity": 120,
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "product_supplier_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "minimum_quantity": "20.00000000",
    "target_quantity": "120.00000000",
    "active": true,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z",
    "stock": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Əsas anbar"
    },
    "product": {
      "id": "66666666-6666-4666-8666-666666666666",
      "name": "Nümunə məhsul"
    },
    "product_supplier": {
      "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "supplier_id": "55555555-5555-4555-8555-555555555555",
      "supplier": {
        "id": "55555555-5555-4555-8555-555555555555",
        "name": "Nümunə MMC"
      }
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir.

### Qaydanı sil

**Endpoint** · `DELETE /api/v1/stock-reorder-rules/{stockReorderRule}`

Qaydanı silir.

**İcazə** · `products.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stockReorderRule": "dddddddd-dddd-4ddd-8ddd-dddddddddddd"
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
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır.
