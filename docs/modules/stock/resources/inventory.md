---
sidebar_position: 5
title: Anbar inventarizasiyaları
---

# Anbar inventarizasiyaları

İnventarizasiya (sayım) `type=inventory_adjustment` olan anbar sənədidir və ortaq `/api/v1/stock-documents` endpointlərindən istifadə edir. Sətirdə sayılmış miqdar göndərilir; sistem qalığı və fərq avtomatik hesablanır.

:::info Kontekst
Integration token · `stock_documents.read/create/update/delete/confirm/cancel`
:::

## Vəziyyətlər

`draft` → `post` → `posted`. Təsdiqlənmiş sənəd `cancel` ilə `cancelled` olur; `draft` ilə yenidən qaralamaya qayıdır.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sənədin identifikatorudur. |
| `name` | string/null | Sənəd nömrəsi. Göndərilməsə sistem verir; maksimum 100 simvol. |
| `type` | string | Sənəd tipi. Bu səhifədə `inventory_adjustment`. Yaradarkən məcburidir. |
| `state` | string | `draft`, `sent`, `posted` və ya `cancelled`. Yalnız oxunur. |
| `stock_id` | UUID | Əsas anbar. Yaradarkən məcburidir. |
| `stock_name` | string/null | Anbarın adı. Yalnız oxunur. |
| `date` | datetime/null | Sənədin tarixi. Göndərilməsə cari vaxt götürülür. |
| `note` | string/null | Sənəd qeydi. |
| `branch_id` | UUID | Sənədin filialı. Göndərilməsə tokenin filial kontekstindən götürülür. |
| `origin_type`, `origin_id` | string/UUID/null | Sənədi yaradan mənbə sənəd (məs. satış və ya istehsal). Yalnız oxumaq üçün faydalıdır. |
| `items` | array | Məhsul sətirləri. Yaradarkən ən azı bir sətir məcburidir. |
| `items[].product_id` | UUID | Məhsul. Məcburidir. |
| `items[].unit_id` | UUID/null | Ölçü vahidi. Göndərilməsə məhsulun əsas vahidi götürülür. |
| `items[].packaging_id` | UUID/null | Qablaşdırma. Göndərilsə miqdar qablaşdırma sayı kimi oxunur. |
| `items[].packaging_quantity` | number/null | Qablaşdırma sayı; 0-dan böyük olmalıdır. |
| `items[].lot_id` | UUID/null | Lot və ya seriya. Lot izlənən məhsulda lazımdır. |
| `items[].counted_quantity` | number/null | Sayılmış miqdar, 0 və ya daha çox. Boş sətir qaralamada qala bilər, təsdiqdə rədd edilir. |
| `items[].theoretical_quantity` | number | Sənəd tarixinə sistem qalığı. Sistem hesablayır. |
| `items[].quantity` | number | Fərq miqdarı (sayılmış − sistem qalığı, mütləq dəyər). Sistem hesablayır. |
| `items[].note` | string/null | Sətir qeydi. |
| `items[].product_name`, `items[].unit_name` | string/null | Məhsul və vahid adları. Yalnız oxunur. |
| `total_quantity`, `total_gross` | string | Sətirlər üzrə cəmi miqdar və məbləğ. Yalnız oxunur. |
| `user_id` | UUID/null | Sənədi yaradan istifadəçi. Yalnız oxunur. |
| `owner_id`, `owner_name` | UUID/string/null | Cavabdeh əməkdaş. Yalnız oxunur. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı. |

## Endpointlər

### Siyahını al

**Endpoint** · `GET /api/v1/stock-documents`

Sənədləri səhifələnmiş qaytarır. `type=inventory_adjustment` ilə yalnız bu tip gəlir; `state` və `location_stock_id` (göndərən və ya qəbul edən anbar) ilə də süzmək olar. Siyahı sətirlərində `items` yoxdur.

**İcazə** · `stock_documents.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "type": "inventory_adjustment",
    "state": "draft",
    "location_stock_id": "33333333-3333-4333-8333-333333333333",
    "page": 1,
    "per_page": 20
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
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "WH/2026/0001",
      "type": "inventory_adjustment",
      "inventory_kind": "inventory",
      "state": "draft",
      "posting_started_at": null,
      "posting_error": null,
      "branch_id": "11111111-1111-4111-8111-111111111111",
      "destination_branch_id": null,
      "stock_id": "33333333-3333-4333-8333-333333333333",
      "stock_name": "Əsas anbar",
      "destination_stock_id": null,
      "partner_id": null,
      "date": "2026-12-21T10:00:00+04:00",
      "origin_type": null,
      "origin_id": null,
      "note": "Nümunə sənəd",
      "created_at": "2026-12-21T10:00:00+04:00",
      "updated_at": "2026-12-21T10:00:00+04:00",
      "items_count": 1,
      "total_quantity": "10.00000000"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/stock-documents?page=1",
    "last": "https://erp.example.test/api/v1/stock-documents?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/stock-documents",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "totals": {
      "total_quantity": "10.00000000",
      "total_gross": "0.0000"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur

### Sənəd yarat

**Endpoint** · `POST /api/v1/stock-documents`

Yeni sənədi `draft` vəziyyətində yaradır. Stok hələ dəyişmir.

**İcazə** · `stock_documents.create`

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
    "type": "inventory_adjustment",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21T10:00:00+04:00",
    "note": "Nümunə sənəd",
    "items": [
      {
        "product_id": "66666666-6666-4666-8666-666666666666",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "counted_quantity": 8,
        "note": "Nümunə sətir"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Stock document created.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "WH/2026/0001",
    "type": "inventory_adjustment",
    "inventory_kind": "inventory",
    "state": "draft",
    "posting_started_at": null,
    "posting_error": null,
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "branch_name": "Mərkəz",
    "destination_branch_id": null,
    "destination_branch_name": null,
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "stock_name": "Əsas anbar",
    "destination_stock_id": null,
    "destination_stock_name": null,
    "partner_id": null,
    "partner_name": null,
    "date": "2026-12-21T10:00:00+04:00",
    "origin_type": null,
    "origin_id": null,
    "note": "Nümunə sənəd",
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "lines_paged": false,
    "items": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sequence": 1,
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "packaging_id": null,
        "packaging_quantity": null,
        "quantity": "2.00000000",
        "unit_cost": null,
        "theoretical_quantity": "10.00000000",
        "counted_quantity": "8.00000000",
        "note": "Nümunə sətir"
      }
    ],
    "total_quantity": "2.00000000",
    "total_gross": "0.0000",
    "can_receive": false,
    "assets": [],
    "user_id": "99999999-9999-4999-8999-999999999999",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "Inteqrasiya",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir.

### Sənədi oxu

**Endpoint** · `GET /api/v1/stock-documents/{stock_document}`

Sənədi bütün sətirləri ilə qaytarır.

**İcazə** · `stock_documents.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "stock_document": "22222222-2222-4222-8222-222222222222"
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
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "WH/2026/0001",
    "type": "inventory_adjustment",
    "inventory_kind": "inventory",
    "state": "draft",
    "posting_started_at": null,
    "posting_error": null,
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "branch_name": "Mərkəz",
    "destination_branch_id": null,
    "destination_branch_name": null,
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "stock_name": "Əsas anbar",
    "destination_stock_id": null,
    "destination_stock_name": null,
    "partner_id": null,
    "partner_name": null,
    "date": "2026-12-21T10:00:00+04:00",
    "origin_type": null,
    "origin_id": null,
    "note": "Nümunə sənəd",
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "lines_paged": false,
    "items": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sequence": 1,
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "packaging_id": null,
        "packaging_quantity": null,
        "quantity": "2.00000000",
        "unit_cost": null,
        "theoretical_quantity": "10.00000000",
        "counted_quantity": "8.00000000",
        "note": "Nümunə sətir"
      }
    ],
    "total_quantity": "2.00000000",
    "total_gross": "0.0000",
    "can_receive": false,
    "assets": [],
    "user_id": "99999999-9999-4999-8999-999999999999",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "Inteqrasiya",
    "owner_name": null,
    "workflow_approval": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır.

### Sənədi yenilə

**Endpoint** · `PUT|PATCH /api/v1/stock-documents/{stock_document}`

Qaralama sənədi yeniləyir. `items` göndərilsə bütün sətirlər yenisi ilə əvəz olunur. Təsdiqlənmiş sənəd dəyişdirilərsə avtomatik qaralamaya qaytarılır və yenidən təsdiqlənir.

**İcazə** · `stock_documents.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stock_document": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "type": "inventory_adjustment",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21T10:00:00+04:00",
    "note": "Nümunə sənəd",
    "items": [
      {
        "product_id": "66666666-6666-4666-8666-666666666666",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "counted_quantity": 8,
        "note": "Nümunə sətir"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Stock document updated.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "WH/2026/0001",
    "type": "inventory_adjustment",
    "inventory_kind": "inventory",
    "state": "draft",
    "posting_started_at": null,
    "posting_error": null,
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "branch_name": "Mərkəz",
    "destination_branch_id": null,
    "destination_branch_name": null,
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "stock_name": "Əsas anbar",
    "destination_stock_id": null,
    "destination_stock_name": null,
    "partner_id": null,
    "partner_name": null,
    "date": "2026-12-21T10:00:00+04:00",
    "origin_type": null,
    "origin_id": null,
    "note": "Nümunə sənəd",
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "lines_paged": false,
    "items": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sequence": 1,
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "packaging_id": null,
        "packaging_quantity": null,
        "quantity": "2.00000000",
        "unit_cost": null,
        "theoretical_quantity": "10.00000000",
        "counted_quantity": "8.00000000",
        "note": "Nümunə sətir"
      }
    ],
    "total_quantity": "2.00000000",
    "total_gross": "0.0000",
    "can_receive": false,
    "assets": [],
    "user_id": "99999999-9999-4999-8999-999999999999",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "Inteqrasiya",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir; `409/422` — sənədin cari vəziyyəti bu əməliyyata icazə vermir.

### Sənədi sil

**Endpoint** · `DELETE /api/v1/stock-documents/{stock_document}`

Sənədi silir. Təsdiqlənmiş və ya göndərilmiş sənəd əvvəlcə avtomatik ləğv olunur. Silmə təsdiq axınına düşərsə `202` qayıdır.

**İcazə** · `stock_documents.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stock_document": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Stock document deleted.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `409/422` — sənədin cari vəziyyəti bu əməliyyata icazə vermir.

### Təsdiqlə

**Endpoint** · `POST /api/v1/stock-documents/{stockDocument}/post`

Sayımı təsdiqləyir (`posted`): fərqlər qədər qalıq artırılır və ya azaldılır. Sayılmamış sətir olmamalıdır. Çox sətirli sayım arxa planda təsdiqlənə bilər; onda `202` qayıdır və sənəd `posting_started_at` ilə gəlir.

**İcazə** · `stock_documents.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stockDocument": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Stock document posted.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "WH/2026/0001",
    "type": "inventory_adjustment",
    "inventory_kind": "inventory",
    "state": "posted",
    "posting_started_at": null,
    "posting_error": null,
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "branch_name": "Mərkəz",
    "destination_branch_id": null,
    "destination_branch_name": null,
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "stock_name": "Əsas anbar",
    "destination_stock_id": null,
    "destination_stock_name": null,
    "partner_id": null,
    "partner_name": null,
    "date": "2026-12-21T10:00:00+04:00",
    "origin_type": null,
    "origin_id": null,
    "note": "Nümunə sənəd",
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "lines_paged": false,
    "items": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sequence": 1,
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "packaging_id": null,
        "packaging_quantity": null,
        "quantity": "2.00000000",
        "unit_cost": null,
        "theoretical_quantity": "10.00000000",
        "counted_quantity": "8.00000000",
        "note": "Nümunə sətir"
      }
    ],
    "total_quantity": "2.00000000",
    "total_gross": "0.0000",
    "can_receive": false,
    "assets": [],
    "user_id": "99999999-9999-4999-8999-999999999999",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "Inteqrasiya",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `409/422` — sənədin cari vəziyyəti bu əməliyyata icazə vermir.

### Ləğv et

**Endpoint** · `POST /api/v1/stock-documents/{stockDocument}/cancel`

Təsdiqlənmiş və ya göndərilmiş sənədi ləğv edir (`cancelled`); stok hərəkəti geri alınır. Qaralama sənəd ləğv edilmir.

**İcazə** · `stock_documents.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stockDocument": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Stock document cancelled.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "WH/2026/0001",
    "type": "inventory_adjustment",
    "inventory_kind": "inventory",
    "state": "cancelled",
    "posting_started_at": null,
    "posting_error": null,
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "branch_name": "Mərkəz",
    "destination_branch_id": null,
    "destination_branch_name": null,
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "stock_name": "Əsas anbar",
    "destination_stock_id": null,
    "destination_stock_name": null,
    "partner_id": null,
    "partner_name": null,
    "date": "2026-12-21T10:00:00+04:00",
    "origin_type": null,
    "origin_id": null,
    "note": "Nümunə sənəd",
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "lines_paged": false,
    "items": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sequence": 1,
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "packaging_id": null,
        "packaging_quantity": null,
        "quantity": "2.00000000",
        "unit_cost": null,
        "theoretical_quantity": "10.00000000",
        "counted_quantity": "8.00000000",
        "note": "Nümunə sətir"
      }
    ],
    "total_quantity": "2.00000000",
    "total_gross": "0.0000",
    "can_receive": false,
    "assets": [],
    "user_id": "99999999-9999-4999-8999-999999999999",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "Inteqrasiya",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — yalnız təsdiqlənmiş və ya göndərilmiş sənəd ləğv olunur (`STOCK_SOURCE_NOT_POSTED`).

### Qaralamaya qaytar

**Endpoint** · `POST /api/v1/stock-documents/{stockDocument}/draft`

`sent`, `posted` və ya `cancelled` sənədi düzəliş üçün `draft` vəziyyətinə qaytarır; stok hərəkəti geri alınır.

**İcazə** · `stock_documents.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stockDocument": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Stock document returned to draft.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "WH/2026/0001",
    "type": "inventory_adjustment",
    "inventory_kind": "inventory",
    "state": "draft",
    "posting_started_at": null,
    "posting_error": null,
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "branch_name": "Mərkəz",
    "destination_branch_id": null,
    "destination_branch_name": null,
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "stock_name": "Əsas anbar",
    "destination_stock_id": null,
    "destination_stock_name": null,
    "partner_id": null,
    "partner_name": null,
    "date": "2026-12-21T10:00:00+04:00",
    "origin_type": null,
    "origin_id": null,
    "note": "Nümunə sənəd",
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "lines_paged": false,
    "items": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "sequence": 1,
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "packaging_id": null,
        "packaging_quantity": null,
        "quantity": "2.00000000",
        "unit_cost": null,
        "theoretical_quantity": "10.00000000",
        "counted_quantity": "8.00000000",
        "note": "Nümunə sətir"
      }
    ],
    "total_quantity": "2.00000000",
    "total_gross": "0.0000",
    "can_receive": false,
    "assets": [],
    "user_id": "99999999-9999-4999-8999-999999999999",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "Inteqrasiya",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `409/422` — sənədin cari vəziyyəti bu əməliyyata icazə vermir.
