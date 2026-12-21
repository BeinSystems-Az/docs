---
sidebar_position: 3
title: POS kassa səbəbləri
---

# POS kassa səbəbləri

Kassaya pul mədaxili və ya kassadan pul məxarici zamanı seçilən səbəblərdir. Hər səbəb qarşı uçot hesabına bağlanır.

:::info Kontekst
Integration token · `pos_cash_reasons.read/create/update/delete`
:::

`/api/v1/pos-reasons` eyni resursun alias-ıdır: eyni metodları, body-ni və cavabı qəbul edir; yeni inteqrasiyada `/api/v1/pos-cash-reasons` istifadə edin.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Səbəbin identifikatorudur. |
| `branch_id` | UUID/null | Səbəbin aid olduğu filialdır; `null` olarsa bütün filiallarda görünür. |
| `code` | string | Səbəbin qısa kodudur (maks. 64). |
| `name` | string | Səbəbin adıdır (maks. 255). |
| `direction` | enum | `deposit` — mədaxil, `withdraw` — məxaric, `both` — hər ikisi. |
| `counterpart_account_id` | UUID | Pul hərəkətinin qarşı uçot hesabıdır; aktiv hesab olmalıdır. |
| `counterpart_account_name` | string/null | Qarşı hesabın adıdır (yalnız cavabda). |
| `counterpart_account` | object/null | Qarşı hesab: `{id, name, code}` (siyahı, oxu və yeniləmə cavabında). |
| `counterpart_wallet_id` | UUID/null | Səbəb maliyyə hesabından avtomatik yaradılıbsa həmin maliyyə hesabıdır (yalnız cavabda). |
| `active` | boolean | Səbəbin yeni əməliyyatlarda seçilə biləcəyini göstərir. |

## Endpointlər

### POS kassa səbəbləri siyahısını al

**Endpoint** · `GET /api/v1/pos-cash-reasons`

Token-in icazəli olduğu filialların və ümumi (`branch_id = null`) səbəbləri ada görə sıralı qaytarır. Siyahı səhifələnmir.

**İcazə** · `pos_cash_reasons.read`

Filterlər: `filter[direction]`, `filter[active]`, `filter[cash_selection]=true` (yalnız aktiv və aktiv qarşı hesabı olan səbəblər), `filter[cash_movement_direction]=deposit|withdraw` (həmin istiqamət və `both`).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[cash_movement_direction]": "deposit"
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
      "code": "INKASSO",
      "name": "İnkassasiya",
      "direction": "both",
      "counterpart_account_id": "33333333-3333-4333-8333-333333333333",
      "counterpart_account_name": "Yolda olan pul vəsaitləri",
      "counterpart_account": {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Yolda olan pul vəsaitləri",
        "code": "225"
      },
      "counterpart_wallet_id": null,
      "active": true
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `422` — filter dəyəri yanlışdır.

### POS kassa səbəbi yarat

**Endpoint** · `POST /api/v1/pos-cash-reasons`

Yeni kassa səbəbi yaradır. `branch_id` göndərilməsə seçilmiş filial istifadə olunur.

**İcazə** · `pos_cash_reasons.create`

Body: `code`, `name`, `counterpart_account_id`, `direction` — mütləq; `branch_id`, `active` — opsional.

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
    "code": "INKASSO",
    "name": "İnkassasiya",
    "counterpart_account_id": "33333333-3333-4333-8333-333333333333",
    "direction": "both",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "POS cash reason created.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "INKASSO",
    "name": "İnkassasiya",
    "direction": "both",
    "counterpart_account_id": "33333333-3333-4333-8333-333333333333",
    "counterpart_account_name": "Yolda olan pul vəsaitləri",
    "active": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — `branch_id` seçilmiş filialdan fərqlidir (`POS_CASH_REASON_BRANCH_SCOPE_MISMATCH`); `422` — məlumat yoxlamadan keçmir və ya qarşı hesab aktiv deyil (`POS_CASH_REASON_ACCOUNT_INVALID`).

### POS kassa səbəbini oxu

**Endpoint** · `GET /api/v1/pos-cash-reasons/{posCashReason}`

Bir kassa səbəbini qarşı hesabı ilə birlikdə qaytarır.

**İcazə** · `pos_cash_reasons.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "posCashReason": "22222222-2222-4222-8222-222222222222"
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
    "code": "INKASSO",
    "name": "İnkassasiya",
    "direction": "both",
    "counterpart_account_id": "33333333-3333-4333-8333-333333333333",
    "counterpart_account_name": "Yolda olan pul vəsaitləri",
    "counterpart_account": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Yolda olan pul vəsaitləri",
      "code": "225"
    },
    "counterpart_wallet_id": null,
    "active": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — səbəb tapılmır və ya token-in filialına aid deyil.

### POS kassa səbəbini yenilə

**Endpoint** · `PATCH|PUT /api/v1/pos-cash-reasons/{posCashReason}`

Yalnız göndərilən field-ləri dəyişir; bütün field-lər opsionaldır.

**İcazə** · `pos_cash_reasons.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "posCashReason": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Bank inkassasiyası",
    "active": false
  }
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
    "code": "INKASSO",
    "name": "Bank inkassasiyası",
    "direction": "both",
    "counterpart_account_id": "33333333-3333-4333-8333-333333333333",
    "counterpart_account_name": "Yolda olan pul vəsaitləri",
    "counterpart_account": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Yolda olan pul vəsaitləri",
      "code": "225"
    },
    "counterpart_wallet_id": null,
    "active": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — `branch_id` seçilmiş filialdan fərqlidir; `404` — səbəb tapılmır; `422` — məlumat yoxlamadan keçmir və ya qarşı hesab aktiv deyil.

### POS kassa səbəbini sil

**Endpoint** · `DELETE /api/v1/pos-cash-reasons/{posCashReason}`

Səbəbi deaktiv edib silir; keçmiş kassa hərəkətlərində səbəb adı qalır.

**İcazə** · `pos_cash_reasons.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "posCashReason": "22222222-2222-4222-8222-222222222222"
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — səbəb tapılmır və ya token-in filialına aid deyil.
