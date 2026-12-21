---
sidebar_position: 5
title: POS kassaları
---

# POS kassaları

Fiziki və ya virtual satış nöqtəsidir (kassa). Kassanı anbar, nağd maliyyə hesabı, qəbul etdiyi ödəniş tipləri və kassa mədaxil/məxaric hesabları ilə bağlayır.

:::info Kontekst
Integration token · `pos_registers.read/create/update/delete`
:::

Cihazın aktivləşdirilməsi və cihaz bağlantısının sıfırlanması ERP interfeysindən edilir və bu səhifədə təsvir olunmur.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Kassanın identifikatorudur. |
| `branch_id` | UUID | Kassanın filialıdır; aktiv və token-ə açıq filial olmalıdır. |
| `name` | string | Kassanın adıdır (maks. 255). |
| `stock_id` | UUID | Satışda malın çıxdığı anbardır. |
| `cash_wallet_id` | UUID | Kassanın nağd pul hesabıdır; aktiv `cash` növlü maliyyə hesabı olmalıdır. |
| `default_price_type_id` | UUID/null | Kassada standart qiymət tipidir. |
| `active` | boolean | Kassanın işlək olub-olmadığını göstərir. |
| `payment_type_ids` | UUID[] | Kassada qəbul olunan [ödəniş tipləri](./pos-payment-type). |
| `payment_methods` | array | Ödəniş tipləri sıra ilə: `{id, register_id, payment_type_id, wallet_id, sort_order}`. Yazmada `{payment_type_id, sort_order}`. |
| `allowed_wallet_ids` | UUID[] | Kassadan pul köçürülə və ya kassaya pul alına bilən maliyyə hesablarıdır; kassa ilə eyni valyutada, aktiv olmalıdır. |
| `default_wallet_id` | UUID/null | `allowed_wallet_ids` içindən standart maliyyə hesabıdır. |
| `default_deposit_cash_reason_id` | UUID/null | Mədaxil üçün standart [kassa səbəbi](./pos-cash-reason) (yalnız yazmada). |
| `default_withdraw_cash_reason_id` | UUID/null | Məxaric üçün standart kassa səbəbi (yalnız yazmada). |
| `allowed_cash_reason_ids` | UUID[]/null | Kassada seçilə bilən kassa səbəbləri (yalnız yazmada). |
| `installation_id` | UUID/null | Kassaya bağlı POS cihazının identifikatorudur (yalnız cavabda). |
| `activated_at` | datetime/null | Cihazın aktivləşdirildiyi vaxtdır (yalnız cavabda). |
| `last_seen_at` | datetime/null | Cihazın son əlaqə vaxtıdır (yalnız cavabda). |
| `archived_at` | datetime/null | Kassanın arxivləşdirildiyi vaxtdır (yalnız cavabda). |

Maliyyə hesabı ayarları (`allowed_wallet_ids`, `default_wallet_id`) və kassa səbəbi ayarları (`default_*_cash_reason_id`, `allowed_cash_reason_ids`) eyni sorğuda birlikdə göndərilə bilməz.

## Endpointlər

### POS kassaları siyahısını al

**Endpoint** · `GET /api/v1/pos-registers`

Token-in icazəli olduğu filialların kassalarını ada görə sıralı qaytarır. Siyahı səhifələnmir.

**İcazə** · `pos_registers.read`

Filterlər: `filter[stock_id]`, `filter[active]`, `archive_view=current|archived|all` (standart `current`).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[active]": true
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
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "name": "Kassa 1",
      "stock_id": "55555555-5555-4555-8555-555555555555",
      "stock": {
        "id": "55555555-5555-4555-8555-555555555555",
        "name": "Mağaza anbarı",
        "code": "ST-01"
      },
      "cash_wallet_id": "66666666-6666-4666-8666-666666666666",
      "cash_wallet": {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "Kassa 1 nağd"
      },
      "default_price_type_id": null,
      "active": true,
      "installation_id": null,
      "activated_at": null,
      "last_seen_at": null,
      "archived_at": null,
      "payment_type_ids": ["77777777-7777-4777-8777-777777777777"],
      "allowed_wallet_ids": ["88888888-8888-4888-8888-888888888888"],
      "default_wallet_id": "88888888-8888-4888-8888-888888888888",
      "payment_methods": [
        {
          "id": "99999999-9999-4999-8999-999999999999",
          "register_id": "22222222-2222-4222-8222-222222222222",
          "payment_type_id": "77777777-7777-4777-8777-777777777777",
          "wallet_id": null,
          "sort_order": 1
        }
      ]
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `422` — `archive_view` dəyəri yanlışdır.

### POS kassası yarat

**Endpoint** · `POST /api/v1/pos-registers`

Yeni kassa yaradır. `branch_id` göndərilməsə seçilmiş filial istifadə olunur. `payment_type_ids` və `payment_methods` göndərilməsə filialın bütün aktiv ödəniş tipləri bağlanır.

**İcazə** · `pos_registers.create`

Body: `name`, `stock_id`, `cash_wallet_id` — mütləq; qalan field-lər opsionaldır.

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
    "name": "Kassa 1",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "stock_id": "55555555-5555-4555-8555-555555555555",
    "cash_wallet_id": "66666666-6666-4666-8666-666666666666",
    "default_price_type_id": null,
    "active": true,
    "payment_type_ids": ["77777777-7777-4777-8777-777777777777"],
    "allowed_wallet_ids": ["88888888-8888-4888-8888-888888888888"],
    "default_wallet_id": "88888888-8888-4888-8888-888888888888"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "POS register created.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "name": "Kassa 1",
    "stock_id": "55555555-5555-4555-8555-555555555555",
    "cash_wallet_id": "66666666-6666-4666-8666-666666666666",
    "default_price_type_id": null,
    "active": true,
    "payment_type_ids": ["77777777-7777-4777-8777-777777777777"],
    "allowed_wallet_ids": ["88888888-8888-4888-8888-888888888888"],
    "default_wallet_id": "88888888-8888-4888-8888-888888888888",
    "payment_methods": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "register_id": "22222222-2222-4222-8222-222222222222",
        "payment_type_id": "77777777-7777-4777-8777-777777777777",
        "wallet_id": null,
        "sort_order": 1
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — `branch_id` token-ə açıq deyil; `422` — məlumat yoxlamadan keçmir, filial aktiv deyil, anbar, nağd hesab, ödəniş tipi və ya kassa səbəbi əlçatan deyil.

### POS kassasını oxu

**Endpoint** · `GET /api/v1/pos-registers/{posRegister}`

Bir kassanı ödəniş tipləri ilə birlikdə qaytarır.

**İcazə** · `pos_registers.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "posRegister": "22222222-2222-4222-8222-222222222222"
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
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "name": "Kassa 1",
    "stock_id": "55555555-5555-4555-8555-555555555555",
    "cash_wallet_id": "66666666-6666-4666-8666-666666666666",
    "default_price_type_id": null,
    "active": true,
    "installation_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "activated_at": "2026-12-01T09:00:00+04:00",
    "last_seen_at": "2026-12-20T18:45:00+04:00",
    "archived_at": null,
    "payment_type_ids": ["77777777-7777-4777-8777-777777777777"],
    "allowed_wallet_ids": ["88888888-8888-4888-8888-888888888888"],
    "default_wallet_id": "88888888-8888-4888-8888-888888888888",
    "payment_methods": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "register_id": "22222222-2222-4222-8222-222222222222",
        "payment_type_id": "77777777-7777-4777-8777-777777777777",
        "wallet_id": null,
        "sort_order": 1
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — kassa tapılmır və ya token-in filialına aid deyil.

### POS kassasını yenilə

**Endpoint** · `PATCH|PUT /api/v1/pos-registers/{posRegister}`

Yalnız göndərilən field-ləri dəyişir; bütün field-lər opsionaldır. Açıq növbə varsa `branch_id`, `stock_id`, `cash_wallet_id`, `active` və ödəniş tipləri dəyişdirilə bilməz. Filialı dəyişmək üçün cihazdakı əməliyyatlar sinxronlaşmış və cihaz bağlantısı sıfırlanmış olmalıdır.

**İcazə** · `pos_registers.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "posRegister": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Kassa 1 (giriş)",
    "payment_methods": [
      {
        "payment_type_id": "77777777-7777-4777-8777-777777777777",
        "sort_order": 1
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "POS register updated.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "name": "Kassa 1 (giriş)",
    "stock_id": "55555555-5555-4555-8555-555555555555",
    "cash_wallet_id": "66666666-6666-4666-8666-666666666666",
    "default_price_type_id": null,
    "active": true,
    "payment_type_ids": ["77777777-7777-4777-8777-777777777777"],
    "allowed_wallet_ids": ["88888888-8888-4888-8888-888888888888"],
    "default_wallet_id": "88888888-8888-4888-8888-888888888888",
    "payment_methods": [
      {
        "id": "99999999-9999-4999-8999-999999999999",
        "register_id": "22222222-2222-4222-8222-222222222222",
        "payment_type_id": "77777777-7777-4777-8777-777777777777",
        "wallet_id": null,
        "sort_order": 1
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — yeni `branch_id` token-ə açıq deyil; `404` — kassa tapılmır; `409` — kassada açıq növbə var və ya filial dəyişikliyi üçün cihaz sinxronlaşdırılmayıb; `422` — məlumat yoxlamadan keçmir.

### POS kassasını arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/pos-registers/{record}/archive`

`archived: true` kassanı arxivə keçirir, `false` arxivdən çıxarır. Arxivdəki kassa standart siyahıda görünmür.

**İcazə** · `pos_registers.update`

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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — dəyişiklik icazəsi yoxdur; `404` — kassa tapılmır; `422` — `archived` göndərilməyib.

### POS kassasını sil

**Endpoint** · `DELETE /api/v1/pos-registers/{posRegister}`

Kassanı deaktiv edib silir. Açıq növbəsi olan kassa silinmir.

**İcazə** · `pos_registers.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "posRegister": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "POS register deleted.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — kassa tapılmır və ya token-in filialına aid deyil; `409` — kassada açıq növbə var.
