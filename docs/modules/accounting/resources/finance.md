---
sidebar_position: 11
title: Maliyyə uzlaşdırması
---

# Maliyyə uzlaşdırması

Açıq jurnal sətirlərini göstərir, onları bir-biri ilə uzlaşdırır və tərəfdaş qalıqlarını qaytarır.

:::info Kontekst
Integration token · `finance`
:::

## Parametrlər

- `GET /open-items`: `partner_id`, `account_id` (UUID), `debt_type` (`all`, `receivable`, `payable`).
- `POST /reconciliations`: `debit_item_id`, `credit_item_id` (jurnal sətri UUID-ləri, tələb olunur), `amount` (min. 0.0001, tələb olunur).

## Endpointlər

### Açıq sətirləri al

**Endpoint** · `GET /api/v1/finance/open-items`

Təsdiqlənmiş yazılışlardakı tam bağlanmamış (`amount_residual > 0`) jurnal sətirlərini tarixə görə qaytarır. İç-içə `entry`, `account`, `partner`, `currency` obyektləri qısaldılıb.

**İcazə** · `finance.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": null,
    "debt_type": "receivable"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Açıq qalıqlar uğurla siyahılandı.",
  "data": [
    {
      "id": "55555555-5555-4555-8555-555555555555",
      "entry_id": "66666666-6666-4666-8666-666666666666",
      "account_id": "99999999-9999-4999-8999-999999999999",
      "partner_id": "22222222-2222-4222-8222-222222222222",
      "commercial_partner_id": "22222222-2222-4222-8222-222222222222",
      "product_id": null,
      "name": "SR-0001",
      "debit": "1000.0000",
      "credit": "0.0000",
      "currency_id": "44444444-4444-4444-8444-444444444444",
      "amount_currency": "1000.0000",
      "due_date": null,
      "amount_residual": "800.0000",
      "matching_status": "partial",
      "is_reconciled": false,
      "entry": {
        "id": "66666666-6666-4666-8666-666666666666",
        "name": "SR-0001",
        "date": "2026-12-21T00:00:00+04:00",
        "state": "posted"
      },
      "account": {
        "id": "99999999-9999-4999-8999-999999999999",
        "code": "211",
        "name": "Alıcılarla hesablaşmalar"
      },
      "partner": {
        "id": "22222222-2222-4222-8222-222222222222",
        "name": "Nümunə MMC"
      },
      "currency": {
        "id": "44444444-4444-4444-8444-444444444444",
        "code": "AZN",
        "name": "Azərbaycan manatı"
      }
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Tərəfdaş qalıqlarını al

**Endpoint** · `GET /api/v1/finance/partner-balances`

Hər tərəfdaş üzrə açıq qalığı, ondan debitor (`receivable_amount`) və kreditor (`payable_amount`) hissəsini qaytarır. Parametr qəbul etmir.

**İcazə** · `finance.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tərəfdaş qalıqları uğurla siyahılandı.",
  "data": [
    {
      "partner_id": "22222222-2222-4222-8222-222222222222",
      "residual_amount": "800.0000",
      "receivable_amount": "800.0000",
      "payable_amount": "0.0000",
      "configured_payable_amount": "0.0000"
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur.

### Sətirləri uzlaşdır

**Endpoint** · `POST /api/v1/finance/reconciliations`

Debet və kredit açıq sətirlərini verilən məbləğ qədər bir-birinə bağlayır (məs. faktura ilə ödənişi).

**İcazə** · `finance.update`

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
    "debit_item_id": "55555555-5555-4555-8555-555555555555",
    "credit_item_id": "66666666-6666-4666-8666-666666666666",
    "amount": "200.00"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qalıqlar uğurla üzləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Uzlaşdırmanı geri al

**Endpoint** · `DELETE /api/v1/finance/reconciliations/{id}`

Uzlaşdırmanı silir və hər iki sətrin açıq qalığını bərpa edir. `id` — uzlaşdırma qeydinin ID-si.

**İcazə** · `finance.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "id": "33333333-3333-4333-8333-333333333333"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Üzləşdirmə uğurla geri alındı.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

