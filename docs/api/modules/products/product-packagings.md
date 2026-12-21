---
sidebar_position: 6
slug: /api/catalog/product-packagings
---

# Qablaşdırmalar

Məhsulun əsas vahidindən fərqli vahidlə (qutu, blok və s.) alınıb-satılması üçün qablaşdırmalar. Eyni sətirləri məhsulun `packagings` sahəsi ilə də yazmaq olar.

:::info Kontekst
Integration token · `product_packagings.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qablaşdırmanın identifikatorudur. |
| `product_id` | UUID | Qablaşdırmanın aid olduğu məhsuldur. **Request-də məcburidir.** |
| `product_name` | string/null | Response-da məhsulun adıdır. |
| `unit_id` | UUID | Qablaşdırma vahididir (məs. “Qutu”). **Request-də məcburidir.** Bir məhsulda eyni vahid iki dəfə ola bilməz. |
| `unit_name` | string/null | Response-da qablaşdırma vahidinin adıdır. |
| `quantity_in_inventory_unit` | decimal | Bir qablaşdırmada məhsulun əsas vahidindən neçə ədəd olduğunu göstərir. **Məcburidir**, 0-dan böyük. |
| `purchase_price` | decimal | Bir qablaşdırmanın alış qiymətidir. **Məcburidir**, 0 və ya daha böyük. |
| `sale_price` | decimal | Bir qablaşdırmanın satış qiymətidir. **Məcburidir**, 0 və ya daha böyük. |
| `inventory_unit_id` | UUID/null | Response-da məhsulun əsas vahididir. |
| `inventory_unit_name` | string/null | Response-da məhsulun əsas vahidinin adıdır. |
| `barcode` | string/null | Qablaşdırmanın barkodudur; maksimum 100 simvol, başqa məhsul və ya qablaşdırmada istifadə oluna bilməz. |
| `active` | boolean | Qablaşdırmanın seçilə bilməsini idarə edir; göndərilməzsə `true`. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/product-packagings`

Qablaşdırmaları səhifə-səhifə qaytarır. Siyahı sətrində yalnız qeydin öz sahələri və əlaqələrin `*_name` adları gəlir; tam görünüş üçün detail endpoint-indən istifadə edin.

**İcazə** · `product_packagings.read`

Query: `product_id` — bir məhsulun qablaşdırmaları; `query` — vahid adı üzrə axtarış; `page`, `per_page` (default 15, maksimum 100); `filter[product_id]`, `filter[active]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "product_id": "11111111-1111-4111-8111-111111111111",
    "page": 1,
    "per_page": 15
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product packagings listed successfully.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "product_id": "11111111-1111-4111-8111-111111111111",
      "unit_id": "33333333-3333-4333-8333-333333333333",
      "quantity_in_inventory_unit": "12.00000000",
      "purchase_price": "6.000000",
      "sale_price": "8.400000",
      "barcode": "4760000000017",
      "active": true,
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00",
      "product_name": "Su 0.5 L",
      "unit_name": "Qutu"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/product-packagings?page=1",
    "last": "https://<api-host>/api/v1/product-packagings?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/product-packagings",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Yarat

**Endpoint** · `POST /api/v1/product-packagings`

Məhsula yeni qablaşdırma əlavə edir.

**İcazə** · `product_packagings.create`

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
    "product_id": "11111111-1111-4111-8111-111111111111",
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "quantity_in_inventory_unit": 12,
    "purchase_price": 6,
    "sale_price": 8.4,
    "barcode": "4760000000017",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Product packaging created successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "product_id": "11111111-1111-4111-8111-111111111111",
    "product_name": "Su 0.5 L",
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "unit_name": "Qutu",
    "quantity_in_inventory_unit": "12.00000000",
    "purchase_price": "6.000000",
    "sale_price": "8.400000",
    "inventory_unit_id": "44444444-4444-4444-8444-444444444444",
    "inventory_unit_name": "Ədəd",
    "barcode": "4760000000017",
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir, vahid məhsulda artıq var (`PRODUCT_PACKAGING_DUPLICATE`) və ya barkod başqa yerdə istifadə olunur.

### Oxu

**Endpoint** · `GET /api/v1/product-packagings/{product_packaging}`

Bir qablaşdırmanın məlumatını qaytarır.

**İcazə** · `product_packagings.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "product_packaging": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product packaging details.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "product_id": "11111111-1111-4111-8111-111111111111",
    "product_name": "Su 0.5 L",
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "unit_name": "Qutu",
    "quantity_in_inventory_unit": "12.00000000",
    "purchase_price": "6.000000",
    "sale_price": "8.400000",
    "inventory_unit_id": "44444444-4444-4444-8444-444444444444",
    "inventory_unit_name": "Ədəd",
    "barcode": "4760000000017",
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Yenilə

**Endpoint** · `PUT /api/v1/product-packagings/{product_packaging}`

Qablaşdırmanı yeniləyir. `PATCH` da eyni qaydada işləyir; hər iki halda `product_id`, `unit_id`, `quantity_in_inventory_unit`, `purchase_price` və `sale_price` göndərilməlidir.

**İcazə** · `product_packagings.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_packaging": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "product_id": "11111111-1111-4111-8111-111111111111",
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "quantity_in_inventory_unit": 12,
    "purchase_price": 6,
    "sale_price": 9,
    "barcode": "4760000000017",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product packaging updated.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "product_id": "11111111-1111-4111-8111-111111111111",
    "product_name": "Su 0.5 L",
    "unit_id": "33333333-3333-4333-8333-333333333333",
    "unit_name": "Qutu",
    "quantity_in_inventory_unit": "12.00000000",
    "purchase_price": "6.000000",
    "sale_price": "9.000000",
    "inventory_unit_id": "44444444-4444-4444-8444-444444444444",
    "inventory_unit_name": "Ədəd",
    "barcode": "4760000000017",
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir, vahid məhsulda artıq var (`PRODUCT_PACKAGING_DUPLICATE`) və ya barkod başqa yerdə istifadə olunur.

### Sil

**Endpoint** · `DELETE /api/v1/product-packagings/{product_packaging}`

Qablaşdırmanı və ona bağlı barkodu silir.

**İcazə** · `product_packagings.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_packaging": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product packaging deleted.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.
