---
sidebar_position: 4
title: Məhsul təchizatçıları
---

# Məhsul təchizatçıları

Məhsul təchizatçıları məhsulun hansı təchizatçıdan, hansı vahid, qiymət və şərtlərlə alındığını saxlayır. Stok tamamlanması bu şərtlərlə alış sifarişi təklif edir.

:::info Kontekst
Integration token · `products.read/update`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Kataloq sətrinin identifikatorudur. |
| `product_id` | UUID | Məhsul. Məcburidir. |
| `supplier_id` | UUID | Təchizatçı tərəfdaş. Məcburidir. Eyni məhsul, təchizatçı və vahid üçün bir sətir ola bilər. |
| `unit_id` | UUID | Alış vahidi. Məcburidir. |
| `currency_id` | UUID | Qiymətin valyutası. Məcburidir. |
| `price` | number/null | Vahid alış qiyməti, 0-dan böyük. |
| `minimum_order_quantity` | number | Minimum sifariş miqdarı. Göndərilməsə 0. |
| `order_multiple` | number | Sifariş bu ədədin misli ilə yuvarlaqlaşdırılır. Göndərilməsə 0 (yuvarlaqlaşdırma yoxdur). |
| `lead_time_days` | integer | Çatdırılma müddəti, gün (0–3650). Göndərilməsə 0. |
| `is_preferred` | boolean | Əsas təchizatçı. `true` olanda məhsulun digər sətirlərində avtomatik `false` olur. |
| `active` | boolean | Sətrin aktiv olması. Göndərilməsə `true`. |
| `name` | string | Təchizatçı və vahiddən qurulan oxunaqlı ad. Yalnız oxunur. |

## Endpointlər

### Siyahını al

**Endpoint** · `GET /api/v1/product-suppliers`

Bütün kataloq sətirlərini səhifələnmədən, əsas təchizatçı birinci olmaqla qaytarır. `product_id` və ya `filter[...]` ilə süzmək olar. Əlaqəli `product`, `supplier`, `unit`, `currency` qeydləri cavabda obyekt kimi gəlir (nümunədə qısaldılıb).

**İcazə** · `products.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "product_id": "66666666-6666-4666-8666-666666666666"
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
      "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "product_id": "66666666-6666-4666-8666-666666666666",
      "supplier_id": "55555555-5555-4555-8555-555555555555",
      "unit_id": "77777777-7777-4777-8777-777777777777",
      "currency_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
      "price": "2.500000",
      "minimum_order_quantity": "10.00000000",
      "order_multiple": "5.00000000",
      "lead_time_days": 3,
      "is_preferred": true,
      "active": true,
      "created_at": "2026-12-21T06:00:00.000000Z",
      "updated_at": "2026-12-21T06:00:00.000000Z",
      "name": "Nümunə MMC — ədəd",
      "product": {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Nümunə məhsul"
      },
      "supplier": {
        "id": "55555555-5555-4555-8555-555555555555",
        "name": "Nümunə MMC"
      },
      "unit": {
        "id": "77777777-7777-4777-8777-777777777777",
        "name": "ədəd"
      },
      "currency": {
        "id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
        "code": "AZN"
      }
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur

### Sətir yarat

**Endpoint** · `POST /api/v1/product-suppliers`

Məhsul üçün təchizatçı şərtini yaradır.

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
    "product_id": "66666666-6666-4666-8666-666666666666",
    "supplier_id": "55555555-5555-4555-8555-555555555555",
    "unit_id": "77777777-7777-4777-8777-777777777777",
    "currency_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "price": 2.5,
    "minimum_order_quantity": 10,
    "order_multiple": 5,
    "lead_time_days": 3,
    "is_preferred": true,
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
    "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "supplier_id": "55555555-5555-4555-8555-555555555555",
    "unit_id": "77777777-7777-4777-8777-777777777777",
    "currency_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "price": "2.500000",
    "minimum_order_quantity": "10.00000000",
    "order_multiple": "5.00000000",
    "lead_time_days": 3,
    "is_preferred": true,
    "active": true,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z",
    "name": "Nümunə MMC — ədəd",
    "product": {
      "id": "66666666-6666-4666-8666-666666666666",
      "name": "Nümunə məhsul"
    },
    "supplier": {
      "id": "55555555-5555-4555-8555-555555555555",
      "name": "Nümunə MMC"
    },
    "unit": {
      "id": "77777777-7777-4777-8777-777777777777",
      "name": "ədəd"
    },
    "currency": {
      "id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
      "code": "AZN"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir.

### Sətri yenilə

**Endpoint** · `PUT /api/v1/product-suppliers/{productSupplier}`

Sətri tam yeniləyir: `product_id`, `supplier_id`, `unit_id`, `currency_id` hər dəfə göndərilməlidir.

**İcazə** · `products.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "productSupplier": "cccccccc-cccc-4ccc-8ccc-cccccccccccc"
  },
  "query": {},
  "body": {
    "product_id": "66666666-6666-4666-8666-666666666666",
    "supplier_id": "55555555-5555-4555-8555-555555555555",
    "unit_id": "77777777-7777-4777-8777-777777777777",
    "currency_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "price": 2.75,
    "minimum_order_quantity": 10,
    "order_multiple": 5,
    "lead_time_days": 3,
    "is_preferred": true,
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
    "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "product_id": "66666666-6666-4666-8666-666666666666",
    "supplier_id": "55555555-5555-4555-8555-555555555555",
    "unit_id": "77777777-7777-4777-8777-777777777777",
    "currency_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "price": "2.750000",
    "minimum_order_quantity": "10.00000000",
    "order_multiple": "5.00000000",
    "lead_time_days": 3,
    "is_preferred": true,
    "active": true,
    "created_at": "2026-12-21T06:00:00.000000Z",
    "updated_at": "2026-12-21T06:00:00.000000Z",
    "name": "Nümunə MMC — ədəd",
    "product": {
      "id": "66666666-6666-4666-8666-666666666666",
      "name": "Nümunə məhsul"
    },
    "supplier": {
      "id": "55555555-5555-4555-8555-555555555555",
      "name": "Nümunə MMC"
    },
    "unit": {
      "id": "77777777-7777-4777-8777-777777777777",
      "name": "ədəd"
    },
    "currency": {
      "id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
      "code": "AZN"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir.

### Sətri sil

**Endpoint** · `DELETE /api/v1/product-suppliers/{productSupplier}`

Kataloq sətrini silir.

**İcazə** · `products.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "productSupplier": "cccccccc-cccc-4ccc-8ccc-cccccccccccc"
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
