---
sidebar_position: 16
title: Əsas vəsait transferləri
---

# Əsas vəsait transferləri

Əsas vəsaitləri başqa istifadə yerinə (anbara) və ya başqa maddi-məsul şəxsə keçirən sənəd. Təsdiqlənəndə kartların `placement_stock_id` və məsul şəxsi dəyişir, kartın tarixçəsinə hərəkət yazılır.

:::info Kontekst
Integration token · `fixed_asset_transfers.read` · `create` · `update` · `delete` · `confirm` · `cancel` · `reopen`
:::

## Həyat dövrü

| State | Mənası | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə edilə, silinə, təsdiqlənə və ya ləğv edilə bilər. |
| `posted` | Təsdiqlənib | Kartlar yeni yerə keçib. `reopen` ilə `draft`-a qaytarıla və ya ləğv edilə bilər. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş transfer ləğv olunanda kartlar əvvəlki yerinə və məsul şəxsinə qayıdır. Son vəziyyətdir. |

Təsdiqlənmiş transferi yalnız o, kart üçün son transfer olduqda ləğv etmək və ya `draft`-a qaytarmaq olar.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sənədin identifikatorudur. |
| `name` | string | Sənəd nömrəsi. Göndərilməsə avtomatik verilir; yeniləmədə dəyişmir. |
| `date` | datetime | Transfer tarixi. Təsdiqdə gələcək tarix, istismara qəbuldan və kartın son hərəkətindən əvvəlki tarix qəbul olunmur. |
| `placement_stock_id` / `placement_stock_name` | UUID / string | Təyinat istifadə yeri (anbar). Aktiv və arxivdə olmayan anbar olmalıdır; “Yolda” anbarı seçilə bilməz. |
| `custodian_employee_id` / `custodian_employee_name` | UUID/null / string/null | Yeni maddi-məsul şəxs (aktiv əməkdaş). Yalnız əməkdaşa təhvil verilmiş kartlar üçün işlədilir; boş göndərilsə kart məsul şəxssiz qalır. |
| `reason` | string/null | Transferin səbəbi (maks. 5000). |
| `state` | enum | `draft`, `posted`, `cancelled`. |
| `branch_id` / `branch_name` | UUID / string | Mənbə filial. Kartların filialından avtomatik təyin olunur; bütün kartlar eyni filiala aid olmalıdır. |
| `owner_id` / `owner_name` | UUID/null / string/null | Cavabdeh əməkdaş. İstəyə bağlı; aktiv əməkdaş olmalıdır. Hələ təhvil verilməmiş kartlarda transfer zamanı kartın cavabdehi bu əməkdaşa keçir. |
| `department_id` / `department_name` | UUID/null / string/null | Şöbə. İstəyə bağlı. |
| `user_id` / `created_by_name` | UUID / string/null | Sənədi yaradan istifadəçi. Sistem təyin edir. |
| `items[].fixed_asset_id` | UUID | Keçirilən kart. `active` vəziyyətdə olmalıdır; sənəddə təkrarlanmır. |
| `items[].asset_code` / `items[].fixed_asset_name` | string/null | Kartın kodu və adı. |
| `items[].from_stock_id` / `items[].from_stock_name` | UUID/null / string/null | Kartın əvvəlki yeri. Qaralamada kartın cari yerini göstərir, təsdiqdə qeyd olunur. |
| `items[].to_stock_id` / `items[].to_stock_name` | UUID/null / string/null | Kartın yeni yeri (təsdiqdən sonra). |
| `items[].from_employee_id` / `items[].from_employee_name` | UUID/null / string/null | Əvvəlki məsul şəxs. |
| `items[].to_employee_id` / `items[].to_employee_name` | UUID/null / string/null | Yeni məsul şəxs (təsdiqdən sonra). |
| `archived_at` | datetime/null | Arxivlənmə vaxtı; `null` — arxivdə deyil. |

`responsible_user_id` qəbul olunmur — cavabdeh üçün `owner_id` göndərin. Tək sənəd cavabında `branch`, `owner`, `warehouse` (təyinat anbarı) və sətirlərdə `asset`, `from_stock`, `to_stock`, `from_employee`, `to_employee` iç-içə obyekt kimi də gəlir.

## Endpointlər

### Transferlərin siyahısını al

**Endpoint** · `GET /api/v1/fixed-asset-transfers`

Sənədləri tarixə görə (yenidən köhnəyə) qaytarır. Filtrlər: `q` — sənəd nömrəsi üzrə; `state`; `date_from`, `date_to`; `filter[date]`, `filter[state]`, `filter[owner_id]`; `archive_view` — `current` (default), `archived`, `all`; `page`, `per_page` (maks. 100).

**İcazə** · `fixed_asset_transfers.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "draft",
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
      "name": "FA/TR/2026/000001",
      "date": "2026-09-22T00:00:00.000000Z",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəz",
      "placement_stock_id": "33333333-3333-4333-8333-333333333333",
      "placement_stock_name": "Ofis 2-ci mərtəbə",
      "custodian_employee_id": "55555555-5555-4555-8555-555555555555",
      "state": "draft",
      "reason": "Şöbənin köçməsi",
      "owner_id": "66666666-6666-4666-8666-666666666666",
      "owner_name": "Nümunə Əməkdaş",
      "archived_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/fixed-asset-transfers?page=1",
    "last": "https://erp.example.test/api/v1/fixed-asset-transfers?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — filtr dəyəri yanlışdır.

### Transferi oxu

**Endpoint** · `GET /api/v1/fixed-asset-transfers/{fixedAssetTransfer}`

Sənədi sətirləri ilə birlikdə qaytarır.

**İcazə** · `fixed_asset_transfers.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "fixedAssetTransfer": "22222222-2222-4222-8222-222222222222"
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
    "name": "FA/TR/2026/000001",
    "date": "2026-09-22T00:00:00.000000Z",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz",
    "placement_stock_id": "33333333-3333-4333-8333-333333333333",
    "placement_stock_name": "Ofis 2-ci mərtəbə",
    "warehouse": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Ofis 2-ci mərtəbə"
    },
    "custodian_employee_id": "55555555-5555-4555-8555-555555555555",
    "custodian_employee_name": "Yeni Məsul",
    "state": "draft",
    "reason": "Şöbənin köçməsi",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "created_by_name": "integration",
    "owner_id": "66666666-6666-4666-8666-666666666666",
    "owner_name": "Nümunə Əməkdaş",
    "department_id": null,
    "department_name": null,
    "archived_at": null,
    "is_archived": false,
    "items": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "asset_code": "FA-000010",
        "fixed_asset_name": "Noutbuk Dell",
        "from_stock_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "from_stock_name": "Ofis 1-ci mərtəbə",
        "to_stock_id": null,
        "from_employee_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "from_employee_name": "Köhnə Məsul",
        "to_employee_id": null,
        "asset": {
          "id": "88888888-8888-4888-8888-888888888888",
          "code": "FA-000010",
          "name": "Noutbuk Dell",
          "state": "active"
        }
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Transfer yarat

**Endpoint** · `POST /api/v1/fixed-asset-transfers`

`draft` transfer sənədi yaradır. Zəruri: `date`, `placement_stock_id`, ən azı bir `items` sətri.

**İcazə** · `fixed_asset_transfers.create`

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
    "placement_stock_id": "33333333-3333-4333-8333-333333333333",
    "custodian_employee_id": "55555555-5555-4555-8555-555555555555",
    "owner_id": "66666666-6666-4666-8666-666666666666",
    "reason": "Şöbənin köçməsi",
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
  "message": "Transfer sənədi yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/TR/2026/000001",
    "date": "2026-09-22T00:00:00.000000Z",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "placement_stock_id": "33333333-3333-4333-8333-333333333333",
    "placement_stock_name": "Ofis 2-ci mərtəbə",
    "custodian_employee_id": "55555555-5555-4555-8555-555555555555",
    "custodian_employee_name": "Yeni Məsul",
    "state": "draft",
    "reason": "Şöbənin köçməsi",
    "owner_id": "66666666-6666-4666-8666-666666666666",
    "owner_name": "Nümunə Əməkdaş",
    "items": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "asset_code": "FA-000010",
        "fixed_asset_name": "Noutbuk Dell",
        "from_stock_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "from_employee_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə və ya filiala giriş yoxdur; `422` — validasiya xətası (məs. kart `active` deyil, kartlar müxtəlif filiallardandır, anbar aktiv deyil və ya “Yolda” anbarıdır, `responsible_user_id` göndərilib).

### Transferi yenilə

**Endpoint** · `PATCH|PUT /api/v1/fixed-asset-transfers/{fixedAssetTransfer}`

Yalnız `draft` sənədi dəyişir. Body yaratma ilə eynidir və tam göndərilir: `items` siyahısı köhnə sətirləri tam əvəz edir. Kartlar sənədin mənbə filialına aid qalmalıdır. `name` dəyişmir.

**İcazə** · `fixed_asset_transfers.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetTransfer": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-09-23",
    "placement_stock_id": "33333333-3333-4333-8333-333333333333",
    "custodian_employee_id": null,
    "reason": "Şöbənin köçməsi",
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
  "message": "Transfer sənədi yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/TR/2026/000001",
    "date": "2026-09-23T00:00:00.000000Z",
    "placement_stock_id": "33333333-3333-4333-8333-333333333333",
    "custodian_employee_id": null,
    "state": "draft",
    "items": [
      {
        "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "asset_code": "FA-000010",
        "fixed_asset_name": "Noutbuk Dell"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə və ya filiala giriş yoxdur; `404` — qeyd tapılmır; `422` — sənəd `draft` deyil, kartlar mənbə filialına aid deyil və ya validasiya xətası.

### Transferi təsdiqlə

**Endpoint** · `POST /api/v1/fixed-asset-transfers/{fixedAssetTransfer}/post`

`draft` sənədi `posted` edir: hər sətirə əvvəlki və yeni yer/məsul şəxs yazılır, kart yeni anbara və məsul şəxsə keçir. Artıq `posted` sənəd üçün təkrar çağırış eyni cavabı qaytarır.

**İcazə** · `fixed_asset_transfers.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetTransfer": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Transfer təsdiqləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/TR/2026/000001",
    "state": "posted",
    "placement_stock_id": "33333333-3333-4333-8333-333333333333",
    "custodian_employee_id": "55555555-5555-4555-8555-555555555555",
    "items": [
      {
        "fixed_asset_id": "88888888-8888-4888-8888-888888888888",
        "from_stock_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "from_stock_name": "Ofis 1-ci mərtəbə",
        "to_stock_id": "33333333-3333-4333-8333-333333333333",
        "to_stock_name": "Ofis 2-ci mərtəbə",
        "from_employee_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "from_employee_name": "Köhnə Məsul",
        "to_employee_id": "55555555-5555-4555-8555-555555555555",
        "to_employee_name": "Yeni Məsul"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə və ya filiala giriş yoxdur; `404` — qeyd tapılmır; `422` — sənəd `cancelled`-dir, sətir yoxdur, tarix uyğun deyil, kart istismarda deyil və ya mənbə filialına aid deyil, anbar arxivdədir, `custodian_employee_id` seçilib, amma kart əməkdaşa təhvil verilməyib.

### Transferi qaralamaya qaytar

**Endpoint** · `POST /api/v1/fixed-asset-transfers/{fixedAssetTransfer}/reopen`

`posted` sənədi `draft`-a qaytarır və kartları əvvəlki yerinə və məsul şəxsinə qaytarır. Sonra sənədi düzəldib yenidən təsdiqləmək olar. `draft` sənəd üçün dəyişiklik etmədən cavab qaytarır.

**İcazə** · `fixed_asset_transfers.reopen`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetTransfer": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Transfer qaralamaya qaytarıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/TR/2026/000001",
    "state": "draft"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə və ya filiala giriş yoxdur; `404` — qeyd tapılmır; `422` — sənəd `cancelled`-dir, kart üçün son transfer deyil və ya transferdən sonrakı maliyyə amortizasiyası əvvəlcə qaralamaya qaytarılmalıdır.

### Transferi ləğv et

**Endpoint** · `POST /api/v1/fixed-asset-transfers/{fixedAssetTransfer}/cancel`

Sənədi `cancelled` edir. `draft` sənəd sadəcə ləğv olunur; `posted` sənəddə kartlar əvvəlki yerinə və məsul şəxsinə qaytarılır. Artıq ləğv edilmiş sənəd üçün eyni cavab qaytarılır.

**İcazə** · `fixed_asset_transfers.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetTransfer": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Transfer ləğv edildi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "FA/TR/2026/000001",
    "state": "cancelled"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə və ya filiala giriş yoxdur; `404` — qeyd tapılmır; `422` — kart üçün son transfer deyil və ya transferdən sonrakı maliyyə amortizasiyası əvvəlcə qaralamaya qaytarılmalıdır.

### Transferi arxivləşdir

**Endpoint** · `PATCH /api/v1/fixed-asset-transfers/{record}/archive`

`archived: true` sənədi arxivə göndərir, `false` arxivdən çıxarır. Sənədin vəziyyəti dəyişmir.

**İcazə** · `fixed_asset_transfers.update`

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

### Transferi sil

**Endpoint** · `DELETE /api/v1/fixed-asset-transfers/{fixedAssetTransfer}`

Yalnız `draft` sənədi silir.

**İcazə** · `fixed_asset_transfers.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetTransfer": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Transfer sənədi silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — sənəd `draft` deyil.
