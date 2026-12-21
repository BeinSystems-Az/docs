---
sidebar_position: 26
title: Pul hesabları
---

# Pul hesabları

Kassa və bank hesablarını, onların valyutasını, uçot hesabını və cari qalığını idarə edir.

:::info Kontekst
Integration token · `wallets`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Pul hesabının ID-si. |
| `name` | string, tələb olunur | Pul hesabının adı; unikal olmalıdır (maks. 255). |
| `type` | `cash` \| `bank`, tələb olunur | Nağd kassa və ya bank hesabı. |
| `currency_id` | UUID, tələb olunur | Pul hesabının valyutası. |
| `account_id` | UUID/null | Bağlı uçot hesabı. Boş göndərilsə sistem bu pul hesabı üçün ayrıca hesab açır; seçilən hesab başqa pul hesabına bağlı olmamalıdır. |
| `active` | boolean/null | Yeni əməliyyatlarda seçilə bilməsi. |
| `balance` | decimal string, yalnız oxunur | Təsdiqlənmiş əməliyyatlar üzrə cari qalıq (pul hesabının valyutasında). |
| `type_name`, `display_name` | string, yalnız oxunur | Göstərmə üçün tip adı və “ad · tip · qalıq valyuta” mətni. |
| `currency_name`, `account_name` | string, yalnız oxunur | Bağlı qeydlərin adları. Detal cavabında `currency_code`, `currency_symbol`, `currency_decimal_places` və iç-içə `currency`, `account` obyektləri də qaytarılır. |
| `archived_at` | datetime/null | Arxivə göndərilmə vaxtı. |

## Siyahı parametrləri

- `q` — ad və tip üzrə axtarış.
- `filter[currency_id]`, `filter[type]`, `filter[account_id]`, `filter[active]`, `filter[created_at]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `sort` — eyni sahələr üzrə, məs. `sort=-created_at`. Default: ən yenisi əvvəl.
- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə.

## Endpointlər

### Pul hesablarını siyahıla

**Endpoint** · `GET /api/v1/wallets`

Pul hesablarını cari qalıqla birlikdə qaytarır.

**İcazə** · `wallets.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[type]": "cash",
    "per_page": 20
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeydlər uğurla siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "Əsas kassa",
      "type": "cash",
      "currency_id": "22222222-2222-4222-8222-222222222222",
      "account_id": "33333333-3333-4333-8333-333333333333",
      "active": true,
      "archived_at": null,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "balance": "1250.0000",
      "type_name": "Nağd",
      "display_name": "Əsas kassa · Nağd · 1 250.00 AZN",
      "currency_name": "Azərbaycan manatı",
      "account_name": "Əsas kassa"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/...?page=1",
    "last": "https://erp.example.test/api/v1/...?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/...",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur.

### Pul hesabı yarat

**Endpoint** · `POST /api/v1/wallets`

Yeni kassa və ya bank hesabı yaradır.

**İcazə** · `wallets.create`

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
    "name": "Əsas kassa",
    "type": "cash",
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "account_id": null,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Əsas kassa",
    "type": "cash",
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "balance": "1250.0000",
    "type_name": "Nağd",
    "display_name": "Əsas kassa · Nağd · 1 250.00 AZN",
    "currency_name": "Azərbaycan manatı",
    "account_name": "Əsas kassa",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Pul hesabını oxu

**Endpoint** · `GET /api/v1/wallets/{wallet}`

Bir pul hesabını qaytarır.

**İcazə** · `wallets.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "wallet": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla gətirildi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Əsas kassa",
    "type": "cash",
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "balance": "1250.0000",
    "type_name": "Nağd",
    "display_name": "Əsas kassa · Nağd · 1 250.00 AZN",
    "currency_name": "Azərbaycan manatı",
    "account_name": "Əsas kassa",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Pul hesabını yenilə

**Endpoint** · `PATCH|PUT /api/v1/wallets/{wallet}`

Pul hesabını yeniləyir. `name`, `type` və `currency_id` hər sorğuda göndərilməlidir.

**İcazə** · `wallets.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "wallet": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "name": "Əsas kassa",
    "type": "cash",
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "account_id": null,
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Əsas kassa",
    "type": "cash",
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "balance": "1250.0000",
    "type_name": "Nağd",
    "display_name": "Əsas kassa · Nağd · 1 250.00 AZN",
    "currency_name": "Azərbaycan manatı",
    "account_name": "Əsas kassa",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Pul hesabını sil

**Endpoint** · `DELETE /api/v1/wallets/{wallet}`

Pul hesabını silir.

**İcazə** · `wallets.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "wallet": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Pul hesabını arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/wallets/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `wallets.update`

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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

