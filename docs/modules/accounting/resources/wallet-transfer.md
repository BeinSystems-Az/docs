---
sidebar_position: 27
title: Pul hesabı transferləri
---

# Pul hesabı transferləri

İki pul hesabı (kassa/bank) arasında daxili pul köçürməsini idarə edir.

:::info Kontekst
Integration token · `wallet_transfers`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Köçürmənin ID-si. |
| `source_wallet_id` | UUID, tələb olunur | Pulun çıxdığı pul hesabı. |
| `destination_wallet_id` | UUID, tələb olunur | Pulun daxil olduğu pul hesabı; mənbədən fərqli və eyni valyutada olmalıdır. |
| `amount` | decimal, tələb olunur | Köçürmə məbləği (min. 0.0001). |
| `date` | date | Əməliyyat tarixi; yaradılışda göndərilməsə bu gün götürülür. |
| `currency_id` | UUID/null | Göndərilməsə mənbə hesabın valyutası götürülür; göndərilsə onunla eyni olmalıdır. |
| `name` | string/null | Sənəd nömrəsi (maks. 255). |
| `ref` | string/null | Xarici istinad, məs. bank əməliyyat nömrəsi (maks. 255). |
| `state` | `draft` \| `posted` \| `cancelled`, yalnız oxunur | Vəziyyət; yalnız state endpoint-i ilə dəyişir. Yeni köçürmə `draft` yaranır. |
| `source_wallet_name`, `destination_wallet_name`, `currency_name`, `branch_name` | string, yalnız oxunur | Bağlı qeydlərin adları. Detal cavabında iç-içə `source_wallet`, `destination_wallet`, `currency` obyektləri də qaytarılır. |
| `user_id`, `owner_id`, `department_id`, `owner_name`, `department_name`, `created_by_name` | yalnız oxunur | Sənədi yaradan istifadəçi, cavabdeh əməkdaş və şöbə (detal cavabında). |

## Vəziyyətlər

| State | Məna | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə və silmə mümkündür; uçot nəticəsi yoxdur. |
| `posted` | Təsdiqlənib | Sənəd yekunlaşıb və uçot nəticəsi yaranıb. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş sənədin nəticəsi əks yazılışla geri qaytarılıb. |

`posted` olanda məbləğ mənbə hesabdan çıxıb təyinat hesabına daxil olur. `draft` və `posted` köçürmə redaktə edilə bilər.

## Siyahı parametrləri

- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə. Siyahı tarixə görə ən yenisi əvvəl sıralanır; `meta.totals` məbləğ cəmini verir.

## Endpointlər

### Köçürmələri siyahıla

**Endpoint** · `GET /api/v1/wallet-transfers`

Pul hesabları arası köçürmələri qaytarır.

**İcazə** · `wallet_transfers.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "per_page": 20
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Hesablararası köçürmələr uğurla siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "WT-0001",
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "source_wallet_id": "22222222-2222-4222-8222-222222222222",
      "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
      "currency_id": "44444444-4444-4444-8444-444444444444",
      "date": "2026-12-21T00:00:00+04:00",
      "amount": "500.0000",
      "state": "draft",
      "ref": "BANK-REF-1",
      "archived_at": null,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "branch_name": "Mərkəz",
      "source_wallet_name": "Əsas kassa",
      "destination_wallet_name": "Bank hesabı",
      "currency_name": "Azərbaycan manatı"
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
    "total": 1,
    "totals": {
      "values": {
        "amount": "500.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur.

### Köçürmə yarat

**Endpoint** · `POST /api/v1/wallet-transfers`

Qaralama vəziyyətində köçürmə yaradır.

**İcazə** · `wallet_transfers.create`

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
    "source_wallet_id": "22222222-2222-4222-8222-222222222222",
    "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
    "amount": "500.00",
    "date": "2026-12-21",
    "currency_id": null,
    "name": null,
    "ref": "BANK-REF-1"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Hesablararası köçürmə uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "WT-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "source_wallet_id": "22222222-2222-4222-8222-222222222222",
    "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "500.0000",
    "state": "draft",
    "ref": "BANK-REF-1",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "branch_name": "Mərkəz",
    "source_wallet_name": "Əsas kassa",
    "destination_wallet_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Köçürməni oxu

**Endpoint** · `GET /api/v1/wallet-transfers/{wallet_transfer}`

Bir köçürməni qaytarır.

**İcazə** · `wallet_transfers.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "wallet_transfer": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Hesablararası köçürmə uğurla gətirildi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "WT-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "source_wallet_id": "22222222-2222-4222-8222-222222222222",
    "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "500.0000",
    "state": "draft",
    "ref": "BANK-REF-1",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "branch_name": "Mərkəz",
    "source_wallet_name": "Əsas kassa",
    "destination_wallet_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Köçürməni yenilə

**Endpoint** · `PATCH|PUT /api/v1/wallet-transfers/{wallet_transfer}`

Qaralama və ya təsdiqlənmiş köçürməni yeniləyir. `source_wallet_id`, `destination_wallet_id`, `amount` hər sorğuda göndərilməlidir.

**İcazə** · `wallet_transfers.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "wallet_transfer": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "source_wallet_id": "22222222-2222-4222-8222-222222222222",
    "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
    "amount": "500.00",
    "date": "2026-12-21",
    "currency_id": null,
    "name": null,
    "ref": "BANK-REF-1"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Hesablararası köçürmə uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "WT-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "source_wallet_id": "22222222-2222-4222-8222-222222222222",
    "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "500.0000",
    "state": "draft",
    "ref": "BANK-REF-1",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "branch_name": "Mərkəz",
    "source_wallet_name": "Əsas kassa",
    "destination_wallet_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Köçürmənin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/wallet-transfers/{entry}/state`

`draft` → `posted` təsdiqləyir; `posted` → `cancelled` (və ya `reversed`) ləğv edir, `date` göndərilsə əks yazılış həmin tarixlə olur; istənilən vəziyyətdən `draft` sənədi qaralamaya qaytarır.

**İcazə** · `posted` üçün `wallet_transfers.confirm`; `cancelled` / `reversed` / `draft` üçün `wallet_transfers.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "entry": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "state": "posted",
    "date": null
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Köçürmənin vəziyyəti uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "WT-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "source_wallet_id": "22222222-2222-4222-8222-222222222222",
    "destination_wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "500.0000",
    "state": "posted",
    "ref": "BANK-REF-1",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "branch_name": "Mərkəz",
    "source_wallet_name": "Əsas kassa",
    "destination_wallet_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — keçid bu vəziyyətdən mümkün deyil.

### Köçürməni sil

**Endpoint** · `DELETE /api/v1/wallet-transfers/{wallet_transfer}`

Köçürməni və onun uçot nəticəsini silir.

**İcazə** · `wallet_transfers.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "wallet_transfer": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Hesablararası köçürmə uğurla silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Köçürməni arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/wallet-transfers/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `wallet_transfers.update`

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

