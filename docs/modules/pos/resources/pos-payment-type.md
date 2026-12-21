---
sidebar_position: 4
title: POS ödəniş tipləri
---

# POS ödəniş tipləri

POS-da satış və qaytarış zamanı seçilən ödəniş üsullarıdır (nağd, kart və s.). Hər tip bir maliyyə hesabına (wallet) bağlanır.

:::info Kontekst
Integration token · `pos_payment_types.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Ödəniş tipinin identifikatorudur. |
| `branch_id` | UUID/null | Tipin aid olduğu filialdır; `null` olarsa bütün filiallarda görünür. |
| `code` | string | Tipin qısa kodudur (maks. 64). |
| `name` | string | Tipin adıdır (maks. 255). |
| `wallet_id` | UUID | Ödənişin daxil olduğu maliyyə hesabıdır; aktiv olmalıdır. |
| `wallet_name` | string/null | Maliyyə hesabının adıdır (yalnız cavabda). |
| `kind` | enum | `cash` və ya `bank`; maliyyə hesabının növündən avtomatik təyin olunur (yalnız cavabda). |
| `account_id` | UUID | Maliyyə hesabının uçot hesabıdır; avtomatik təyin olunur (yalnız cavabda). |
| `configuration` | object/null | Tipin əlavə ayarlarıdır (yalnız cavabda). |
| `active` | boolean | Tipin yeni əməliyyatlarda seçilə biləcəyini göstərir. |

Sistem ödəniş tipləri siyahıda göstərilmir və dəyişdirilə və ya silinə bilməz.

## Endpointlər

### POS ödəniş tipləri siyahısını al

**Endpoint** · `GET /api/v1/pos-payment-types`

Token-in icazəli olduğu filialların və ümumi ödəniş tiplərini ada görə sıralı qaytarır. Siyahı səhifələnmir.

**İcazə** · `pos_payment_types.read`

Filterlər: `filter[wallet_id]`, `filter[active]`.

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
      "branch_id": null,
      "code": "CARD",
      "name": "Bank kartı",
      "wallet_id": "33333333-3333-4333-8333-333333333333",
      "wallet_name": "POS terminal hesabı",
      "kind": "bank",
      "account_id": "55555555-5555-4555-8555-555555555555",
      "configuration": null,
      "active": true
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur.

### POS ödəniş tipi yarat

**Endpoint** · `POST /api/v1/pos-payment-types`

Yeni ödəniş tipi yaradır. `branch_id` göndərilməsə seçilmiş filial istifadə olunur.

**İcazə** · `pos_payment_types.create`

Body: `code`, `name`, `wallet_id` — mütləq; `branch_id`, `active` — opsional.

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
    "code": "CARD",
    "name": "Bank kartı",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "POS payment type created.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "CARD",
    "name": "Bank kartı",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "wallet_name": "POS terminal hesabı",
    "kind": "bank",
    "account_id": "55555555-5555-4555-8555-555555555555",
    "active": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — `branch_id` seçilmiş filialdan fərqlidir (`POS_PAYMENT_BRANCH_SCOPE_MISMATCH`); `422` — məlumat yoxlamadan keçmir və ya maliyyə hesabı aktiv deyil (`POS_PAYMENT_WALLET_INVALID`).

### POS ödəniş tipini oxu

**Endpoint** · `GET /api/v1/pos-payment-types/{posPaymentType}`

Bir ödəniş tipini qaytarır.

**İcazə** · `pos_payment_types.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "posPaymentType": "22222222-2222-4222-8222-222222222222"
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
    "code": "CARD",
    "name": "Bank kartı",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "wallet_name": "POS terminal hesabı",
    "kind": "bank",
    "account_id": "55555555-5555-4555-8555-555555555555",
    "configuration": null,
    "active": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — tip tapılmır və ya token-in filialına aid deyil.

### POS ödəniş tipini yenilə

**Endpoint** · `PATCH|PUT /api/v1/pos-payment-types/{posPaymentType}`

Yalnız göndərilən field-ləri dəyişir; bütün field-lər opsionaldır. Tip açıq növbəsi olan kassaya bağlıdırsa, `wallet_id`, `active` və `branch_id` dəyişdirilə bilməz.

**İcazə** · `pos_payment_types.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "posPaymentType": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Kart (POS terminal)"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "POS payment type updated.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "CARD",
    "name": "Kart (POS terminal)",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "wallet_name": "POS terminal hesabı",
    "kind": "bank",
    "account_id": "55555555-5555-4555-8555-555555555555",
    "configuration": null,
    "active": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — sistem ödəniş tipidir və ya `branch_id` seçilmiş filialdan fərqlidir; `404` — tip tapılmır; `409` — tip açıq növbəsi olan kassaya bağlıdır (`POS_PAYMENT_TYPE_OPEN_SHIFT_CONFLICT`); `422` — məlumat yoxlamadan keçmir və ya maliyyə hesabı aktiv deyil.

### POS ödəniş tipini sil

**Endpoint** · `DELETE /api/v1/pos-payment-types/{posPaymentType}`

Tipi deaktiv edib arxivləşdirir; keçmiş satışlarda tip adı qalır.

**İcazə** · `pos_payment_types.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "posPaymentType": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "POS payment type archived.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — sistem ödəniş tipidir; `404` — tip tapılmır; `409` — tip açıq növbəsi olan kassaya bağlıdır.
