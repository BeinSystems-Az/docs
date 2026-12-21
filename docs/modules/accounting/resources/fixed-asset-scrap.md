---
sidebar_position: 15
title: Əsas vəsait silinmələri
---

# Əsas vəsait silinmələri

İstifadəyə yararsız əsas vəsaitlərin uçotdan silinməsi sənədi. Təsdiqlənəndə kartlar `scrapped` vəziyyətinə keçir və qalıq dəyəri uçotdan çıxarılır.

:::info Kontekst
Integration token · `fixed_asset_scraps.read` · `create` · `update` · `delete` · `confirm` · `cancel`
:::

## Həyat dövrü

| State | Mənası | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə edilə, silinə, təsdiqlənə və ya ləğv edilə bilər. |
| `posted` | Təsdiqlənib | Kartlar `scrapped` olub. Dəyişmək olmur; yalnız ləğv etmək olar. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş sənəd ləğv olunanda kartlar əvvəlki vəziyyətinə qayıdır. Son vəziyyətdir. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sənədin identifikatorudur. |
| `name` | string | Sənəd nömrəsi. Göndərilməsə avtomatik verilir; yeniləmədə dəyişmir. |
| `date` | datetime | Silinmə tarixi. Gələcək tarix və kartın istismara qəbul tarixindən əvvəlki tarix təsdiqdə qəbul olunmur. |
| `reason` | string | Silinmə səbəbi (zəruri, maks. 5000). |
| `state` | enum | `draft`, `posted`, `cancelled`. |
| `branch_id` / `branch_name` | UUID / string | Filial. Kartların filialından avtomatik təyin olunur; bütün kartlar eyni filiala aid olmalıdır. |
| `owner_id` / `owner_name` | UUID/null / string/null | Cavabdeh əməkdaş. İstəyə bağlı; aktiv əməkdaş olmalıdır. |
| `department_id` / `department_name` | UUID/null / string/null | Şöbə. İstəyə bağlı. |
| `user_id` / `created_by_name` | UUID / string/null | Sənədi yaradan istifadəçi. Sistem təyin edir. |
| `items[].fixed_asset_id` | UUID | Silinən kart. `active` və ya `conserved` vəziyyətdə olmalıdır; sənəddə təkrarlanmır. Maks. 1000 sətir. |
| `items[].carrying_amount` | decimal/null | Təsdiq anındakı qalıq dəyər. Sistem yazır. |
| `items[].fixed_asset_name` | string/null | Kartın adı. |
| `carrying_amount` | decimal | Sətirlərin qalıq dəyər cəmi (yalnız siyahıda). |
| `archived_at` | datetime/null | Arxivlənmə vaxtı; `null` — arxivdə deyil. |

Tək sənəd cavabında `branch` və `items[].asset` iç-içə obyekt kimi də gəlir.

## Endpointlər

### Silinmələrin siyahısını al

**Endpoint** · `GET /api/v1/fixed-asset-scraps`

Sənədləri tarixə görə (yenidən köhnəyə) qaytarır; `meta.totals` `carrying_amount` cəmini verir. Filtrlər: `q` — sənəd nömrəsi üzrə; `state`; `date_from`, `date_to`; `filter[date]`, `filter[state]`, `filter[owner_id]`; `archive_view` — `current` (default), `archived`, `all`; `page`, `per_page` (maks. 100).

**İcazə** · `fixed_asset_scraps.read`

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
      "name": "FA/SCRAP/2026/000001",
      "date": "2026-09-22T00:00:00.000000Z",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəz",
      "state": "posted",
      "reason": "Təmirə yararsızdır",
      "owner_id": "55555555-5555-4555-8555-555555555555",
      "owner_name": "Nümunə Əməkdaş",
      "carrying_amount": "300.0000",
      "archived_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/fixed-asset-scraps?page=1",
    "last": "https://erp.example.test/api/v1/fixed-asset-scraps?page=1",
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
        "carrying_amount": "300.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — filtr dəyəri yanlışdır.

### Silinməni oxu

**Endpoint** · `GET /api/v1/fixed-asset-scraps/{fixedAssetScrap}`

Sənədi sətirləri ilə birlikdə qaytarır.

**İcazə** · `fixed_asset_scraps.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "fixedAssetScrap": "22222222-2222-4222-8222-222222222222"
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
    "name": "FA/SCRAP/2026/000001",
    "date": "2026-09-22T00:00:00.000000Z",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz",
    "branch": {
      "id": "44444444-4444-4444-8444-444444444444",
      "name": "Mərkəz"
    },
    "state": "posted",
    "reason": "Təmirə yararsızdır",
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
        "fixed_asset_name": "Printer HP",
        "carrying_amount": "300.0000",
        "asset": {
          "id": "88888888-8888-4888-8888-888888888888",
          "code": "FA-000011",
          "name": "Printer HP",
          "state": "scrapped"
        }
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Silinmə yarat

**Endpoint** · `POST /api/v1/fixed-asset-scraps`

`draft` silinmə sənədi yaradır. Zəruri: `date`, `reason`, ən azı bir `items` sətri.

**İcazə** · `fixed_asset_scraps.create`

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
    "reason": "Təmirə yararsızdır",
    "owner_id": "55555555-5555-4555-8555-555555555555",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Aktiv silinməsi yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SCRAP/2026/000001",
    "date": "2026-09-22T00:00:00.000000Z",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz",
    "state": "draft",
    "reason": "Təmirə yararsızdır",
    "owner_id": "55555555-5555-4555-8555-555555555555",
    "owner_name": "Nümunə Əməkdaş",
    "items": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "fixed_asset_name": "Printer HP",
        "carrying_amount": null
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — validasiya xətası (məs. `reason` yoxdur, kart `active`/`conserved` deyil, kartlar müxtəlif filiallardandır).

### Silinməni yenilə

**Endpoint** · `PATCH|PUT /api/v1/fixed-asset-scraps/{fixedAssetScrap}`

Yalnız `draft` sənədi dəyişir. Body yaratma ilə eynidir və tam göndərilir: `items` siyahısı köhnə sətirləri tam əvəz edir. `name` dəyişmir.

**İcazə** · `fixed_asset_scraps.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetScrap": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-09-23",
    "reason": "Təmirə yararsızdır, ehtiyat hissəsi yoxdur",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv silinməsi yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SCRAP/2026/000001",
    "date": "2026-09-23T00:00:00.000000Z",
    "state": "draft",
    "reason": "Təmirə yararsızdır, ehtiyat hissəsi yoxdur",
    "items": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "fixed_asset_name": "Printer HP",
        "carrying_amount": null
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `draft` deyil və ya validasiya xətası.

### Silinməni təsdiqlə

**Endpoint** · `POST /api/v1/fixed-asset-scraps/{fixedAssetScrap}/post`

`draft` sənədi `posted` edir: hər kartın qalıq dəyəri `carrying_amount`-a yazılır, kart `scrapped` olur və silinmə uçota düşür. Artıq `posted` sənəd üçün təkrar çağırış eyni cavabı qaytarır.

**İcazə** · `fixed_asset_scraps.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetScrap": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv silinməsi təsdiqləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SCRAP/2026/000001",
    "state": "posted",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "carrying_amount": "300.0000"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `cancelled`-dir, tarix gələcəkdədir, sətir yoxdur, kart sənədin filialında deyil və ya artıq istismarda deyil.

### Silinməni ləğv et

**Endpoint** · `POST /api/v1/fixed-asset-scraps/{fixedAssetScrap}/cancel`

Sənədi `cancelled` edir. `draft` sənəd sadəcə ləğv olunur; `posted` sənəddə kartlar əvvəlki vəziyyətinə qaytarılır və uçot yazılışı geri alınır. Artıq ləğv edilmiş sənəd üçün eyni cavab qaytarılır.

**İcazə** · `fixed_asset_scraps.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetScrap": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv silinməsi ləğv edildi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/SCRAP/2026/000001",
    "state": "cancelled"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — kart artıq `scrapped` vəziyyətində deyil.

### Silinməni arxivləşdir

**Endpoint** · `PATCH /api/v1/fixed-asset-scraps/{record}/archive`

`archived: true` sənədi arxivə göndərir, `false` arxivdən çıxarır. Sənədin vəziyyəti dəyişmir.

**İcazə** · `fixed_asset_scraps.update`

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

### Silinmə sənədini sil

**Endpoint** · `DELETE /api/v1/fixed-asset-scraps/{fixedAssetScrap}`

Yalnız `draft` sənədi silir.

**İcazə** · `fixed_asset_scraps.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetScrap": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Aktiv silinməsi silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `draft` deyil.
