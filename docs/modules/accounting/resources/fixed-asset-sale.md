---
sidebar_position: 14
title: Əsas vəsait satışları
---

# Əsas vəsait satışları

Bir və ya bir neçə əsas vəsaitin müştəriyə satış sənədi. Təsdiqlənəndə kartlar `sold` vəziyyətinə keçir, satış məbləği müştərinin borcuna yazılır və aktivin qalıq dəyəri uçotdan çıxarılır.

:::info Kontekst
Integration token · `fixed_asset_sales.read` · `create` · `update` · `delete` · `confirm` · `cancel`
:::

## Həyat dövrü

| State | Mənası | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə edilə, silinə, təsdiqlənə və ya ləğv edilə bilər. |
| `posted` | Təsdiqlənib | Kartlar `sold` olub. Dəyişmək olmur; yalnız ləğv etmək olar. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş satış ləğv olunanda kartlar əvvəlki vəziyyətinə qayıdır. Son vəziyyətdir. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sənədin identifikatorudur. |
| `name` | string | Sənəd nömrəsi. Göndərilməsə avtomatik verilir; yeniləmədə dəyişmir. |
| `date` | datetime | Satış tarixi. Kartın istismara qəbul tarixindən əvvəl ola bilməz. |
| `customer_id` | UUID | Alıcı tərəfdaş (`partners`). |
| `customer_name` | string/null | Alıcının adı. |
| `reason` | string/null | Qeyd və ya satış səbəbi (maks. 5000). |
| `state` | enum | `draft`, `posted`, `cancelled`. |
| `branch_id` / `branch_name` | UUID / string | Filial. Kartların filialından avtomatik təyin olunur; bütün kartlar eyni filiala aid olmalıdır. |
| `owner_id` / `owner_name` | UUID/null / string/null | Cavabdeh əməkdaş. İstəyə bağlı; aktiv əməkdaş olmalıdır. |
| `department_id` / `department_name` | UUID/null / string/null | Şöbə. İstəyə bağlı. |
| `user_id` / `created_by_name` | UUID / string/null | Sənədi yaradan istifadəçi. Sistem təyin edir. |
| `items[].fixed_asset_id` | UUID | Satılan kart. `active` və ya `conserved` vəziyyətdə olmalıdır; sənəddə təkrarlanmır. |
| `items[].sale_amount` | decimal | Satış məbləği (≥ 0). |
| `items[].carrying_amount` | decimal/null | Təsdiq anındakı qalıq dəyər. Sistem yazır. |
| `items[].fixed_asset_name` | string/null | Kartın adı. |
| `sale_amount` / `carrying_amount` | decimal | Sətirlərin cəmi (yalnız siyahıda). |
| `payment_status` | enum | Ödəniş vəziyyəti: `draft`, `cancelled`, `unpaid`, `partial`, `paid` və s. Hesablaşmaya baxış icazəsi olduqda qaytarılır. |
| `paid_amount` / `remaining_amount` | decimal | Ödənilən və qalan məbləğ (eyni şərtlə). |
| `archived_at` | datetime/null | Arxivlənmə vaxtı; `null` — arxivdə deyil. |

Tək sənəd cavabında `branch`, `customer` və `items[].asset` iç-içə obyekt kimi də gəlir.

## Endpointlər

### Satışların siyahısını al

**Endpoint** · `GET /api/v1/fixed-asset-sales`

Sənədləri tarixə görə (yenidən köhnəyə) qaytarır; `meta.totals` `sale_amount` və `carrying_amount` cəmlərini verir. Filtrlər: `q` — sənəd nömrəsi üzrə; `state`; `date_from`, `date_to`; `filter[customer_id]`, `filter[date]`, `filter[state]`, `filter[payment_status]`; `archive_view` — `current` (default), `archived`, `all`; `page`, `per_page` (maks. 100).

**İcazə** · `fixed_asset_sales.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "posted",
    "date_from": "2026-09-01",
    "date_to": "2026-09-30",
    "filter[customer_id]": "33333333-3333-4333-8333-333333333333",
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
      "name": "FA/SALE/2026/000001",
      "date": "2026-09-22T00:00:00.000000Z",
      "customer_id": "33333333-3333-4333-8333-333333333333",
      "customer_name": "Nümunə MMC",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəz",
      "state": "posted",
      "reason": "Köhnə avadanlığın satışı",
      "owner_id": "55555555-5555-4555-8555-555555555555",
      "owner_name": "Nümunə Əməkdaş",
      "sale_amount": "1500.0000",
      "carrying_amount": "1200.0000",
      "payment_status": "unpaid",
      "paid_amount": "0.0000",
      "remaining_amount": "1500.0000",
      "archived_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/fixed-asset-sales?page=1",
    "last": "https://erp.example.test/api/v1/fixed-asset-sales?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1,
    "totals": {
      "values": {
        "sale_amount": "1500.0000",
        "carrying_amount": "1200.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — filtr dəyəri yanlışdır.

### Satışı oxu

**Endpoint** · `GET /api/v1/fixed-asset-sales/{fixedAssetSale}`

Sənədi sətirləri ilə birlikdə qaytarır.

**İcazə** · `fixed_asset_sales.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "fixedAssetSale": "22222222-2222-4222-8222-222222222222"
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
    "name": "FA/SALE/2026/000001",
    "date": "2026-09-22T00:00:00.000000Z",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "customer_name": "Nümunə MMC",
    "customer": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Nümunə MMC"
    },
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz",
    "branch": {
      "id": "44444444-4444-4444-8444-444444444444",
      "name": "Mərkəz"
    },
    "state": "posted",
    "reason": "Köhnə avadanlığın satışı",
    "user_id": "66666666-6666-4666-8666-666666666666",
    "created_by_name": "integration",
    "owner_id": "55555555-5555-4555-8555-555555555555",
    "owner_name": "Nümunə Əməkdaş",
    "department_id": null,
    "department_name": null,
    "archived_at": null,
    "is_archived": false,
    "items": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "fixed_asset_name": "Noutbuk Dell",
        "sale_amount": "1500.0000",
        "carrying_amount": "1200.0000",
        "asset": {
          "id": "88888888-8888-4888-8888-888888888888",
          "code": "FA-000010",
          "name": "Noutbuk Dell",
          "state": "sold"
        }
      }
    ],
    "payment_status": "unpaid",
    "paid_amount": "0.0000",
    "remaining_amount": "1500.0000"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Satış yarat

**Endpoint** · `POST /api/v1/fixed-asset-sales`

`draft` satış sənədi yaradır. Zəruri: `date`, `customer_id`, ən azı bir `items` sətri (`fixed_asset_id`, `sale_amount`).

**İcazə** · `fixed_asset_sales.create`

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
    "date": "2026-09-22",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "owner_id": "55555555-5555-4555-8555-555555555555",
    "reason": "Köhnə avadanlığın satışı",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "sale_amount": 1500
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Aktiv satışı yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SALE/2026/000001",
    "date": "2026-09-22T00:00:00.000000Z",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "customer_name": "Nümunə MMC",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz",
    "state": "draft",
    "reason": "Köhnə avadanlığın satışı",
    "owner_id": "55555555-5555-4555-8555-555555555555",
    "owner_name": "Nümunə Əməkdaş",
    "items": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "fixed_asset_name": "Noutbuk Dell",
        "sale_amount": "1500.0000",
        "carrying_amount": null
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — validasiya xətası (məs. kart `active`/`conserved` deyil, kartlar müxtəlif filiallardandır, `owner_id` aktiv əməkdaş deyil).

### Satışı yenilə

**Endpoint** · `PATCH|PUT /api/v1/fixed-asset-sales/{fixedAssetSale}`

Yalnız `draft` sənədi dəyişir. Body yaratma ilə eynidir və tam göndərilir: `items` siyahısı köhnə sətirləri tam əvəz edir. `name` dəyişmir.

**İcazə** · `fixed_asset_sales.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetSale": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-09-23",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "reason": "Köhnə avadanlığın satışı",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "sale_amount": 1400
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv satışı yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SALE/2026/000001",
    "date": "2026-09-23T00:00:00.000000Z",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "state": "draft",
    "items": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "fixed_asset_name": "Noutbuk Dell",
        "sale_amount": "1400.0000",
        "carrying_amount": null
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `draft` deyil və ya validasiya xətası.

### Satışı təsdiqlə

**Endpoint** · `POST /api/v1/fixed-asset-sales/{fixedAssetSale}/post`

`draft` sənədi `posted` edir: hər kartın qalıq dəyəri `carrying_amount`-a yazılır, kart `sold` olur və satış uçota düşür. Artıq `posted` sənəd üçün təkrar çağırış eyni cavabı qaytarır.

**İcazə** · `fixed_asset_sales.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetSale": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv satışı təsdiqləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SALE/2026/000001",
    "state": "posted",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "sale_amount": "1400.0000",
        "carrying_amount": "1200.0000"
      }
    ],
    "payment_status": "unpaid",
    "paid_amount": "0.0000",
    "remaining_amount": "1400.0000"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `cancelled`-dir, sətir yoxdur, kart artıq istismarda deyil və ya tarix istismara qəbul tarixindən əvvəldir.

### Satışı ləğv et

**Endpoint** · `POST /api/v1/fixed-asset-sales/{fixedAssetSale}/cancel`

Sənədi `cancelled` edir. `draft` sənəd sadəcə ləğv olunur; `posted` satışda kartlar əvvəlki vəziyyətinə qaytarılır və uçot yazılışı geri alınır. Artıq ləğv edilmiş sənəd üçün eyni cavab qaytarılır.

**İcazə** · `fixed_asset_sales.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetSale": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv satışı ləğv edildi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SALE/2026/000001",
    "state": "cancelled"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — kart artıq `sold` vəziyyətində deyil.

### Satışı arxivləşdir

**Endpoint** · `PATCH /api/v1/fixed-asset-sales/{record}/archive`

`archived: true` sənədi arxivə göndərir, `false` arxivdən çıxarır. Sənədin vəziyyəti dəyişmir.

**İcazə** · `fixed_asset_sales.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "record": "22222222-2222-4222-8222-222222222222"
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — `archived` göndərilməyib.

### Satışı sil

**Endpoint** · `DELETE /api/v1/fixed-asset-sales/{fixedAssetSale}`

Yalnız `draft` sənədi silir.

**İcazə** · `fixed_asset_sales.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetSale": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv satışı silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `draft` deyil.
