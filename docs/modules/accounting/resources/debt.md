---
sidebar_position: 7
title: Borclar
---

# Borclar

Tərəf-müqabillər üzrə debitor və kreditor borc qalığını və borc tarixçəsini oxumaq üçündür. Yalnız oxunur.

:::info Kontekst
Integration token · `debts`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `partner_id`, `partner_name`, `tin`, `code` | UUID, string | Tərəf-müqabil və onun VÖEN-i, kodu. |
| `is_customer`, `is_supplier`, `active` | boolean | Tərəf-müqabilin rolu və aktivliyi. |
| `opening_debt` | number | Dövrün əvvəlinə borc. |
| `given` | number | Dövr ərzində tərəf-müqabilin borcunu artıran məbləğ. |
| `received` | number | Dövr ərzində tərəf-müqabilin borcunu azaldan məbləğ. |
| `closing_debt`, `debt_amount` | number | Dövrün sonuna borc. Müsbət — tərəf-müqabil bizə borcludur, mənfi — biz borcluyuq. |
| `receivable_balance`, `payable_balance` | number/null | Debitor və kreditor qalığı ayrıca. |
| `direction` | string | Borcun istiqamətinin mətni. |

Məbləğlər təşkilatın əsas valyutasındadır (`meta.context.currency`).

## Parametrlər

- `date_from`, `date_to` — dövr (`date_to` ≥ `date_from`).
- `debt_type` — `all`, `receivable`, `payable`.
- Yalnız siyahıda: `balance` (`all`, `receivable`, `payable`, `zero`), `movements` (boolean), `search` (maks. 255), `partner_id`, `page`, `per_page`.

## Endpointlər

### Borcları siyahıla

**Endpoint** · `GET /api/v1/debts`

Tərəf-müqabillər üzrə dövr borc qalıqlarını qaytarır. `meta.summary` ümumi debitor və kreditor borcunu, `meta.unassigned` tərəf-müqabilsiz qalığı verir.

**İcazə** · `debts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-12-01",
    "date_to": "2026-12-31",
    "debt_type": "all",
    "balance": "receivable",
    "movements": null,
    "search": null,
    "partner_id": null,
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
  "message": "Borcu olan tərəf-müqabillər uğurla siyahılandı.",
  "data": [
    {
      "row_number": 1,
      "id": "22222222-2222-4222-8222-222222222222",
      "partner_id": "22222222-2222-4222-8222-222222222222",
      "partner_name": "Nümunə MMC",
      "tin": "1234567891",
      "code": "C-001",
      "phone": "+994500000000",
      "email": "info@example.test",
      "legal_address": null,
      "physical_address": null,
      "description": null,
      "is_customer": true,
      "is_supplier": false,
      "active": true,
      "opening_debt": 0.0,
      "received": 200.0,
      "given": 1000.0,
      "closing_debt": 800.0,
      "debt_amount": 800.0,
      "receivable_balance": 800.0,
      "payable_balance": 0.0,
      "direction": "Bizə borcludur"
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
        "opening_debt": "0.0000",
        "received": "200.0000",
        "given": "1000.0000",
        "closing_debt": "800.0000",
        "debt_amount": "800.0000",
        "receivable_balance": "800.0000",
        "payable_balance": "0.0000"
      },
      "by_currency": []
    },
    "summary": {
      "receivable_debt": 800.0,
      "payable_debt": 0.0
    },
    "unassigned": 0.0,
    "context": {
      "currency": {
        "id": "44444444-4444-4444-8444-444444444444",
        "code": "AZN"
      },
      "amount_basis": "organization_base_ledger",
      "applied_filters": {},
      "totals_scope": "all_authorized_filtered_partners"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Tərəf-müqabilin borc tarixçəsini al

**Endpoint** · `GET /api/v1/debts/{id}`

Bir tərəf-müqabil üzrə borcu dəyişən sətirləri dövr qalığı ilə qaytarır. `id` — tərəf-müqabilin ID-si.

**İcazə** · `debts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "id": "22222222-2222-4222-8222-222222222222"
  },
  "query": {
    "date_from": "2026-12-01",
    "date_to": "2026-12-31",
    "debt_type": "all"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tərəf-müqabilin borc tarixçəsi uğurla gətirildi.",
  "data": {
    "partner": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Nümunə MMC",
      "tin": "1234567891"
    },
    "summary": {
      "opening_debt": 0.0,
      "received": 200.0,
      "given": 1000.0,
      "closing_debt": 800.0
    },
    "rows": [
      {
        "row_number": 1,
        "id": "55555555-5555-4555-8555-555555555555",
        "date": "2026-12-20",
        "document_name": "SR-0001",
        "document_type": "sale_receipt",
        "description": null,
        "account": "211 Alıcılarla hesablaşmalar",
        "opening_debt": 0.0,
        "received": 0.0,
        "given": 1000.0,
        "closing_debt": 1000.0,
        "running_debt": 1000.0,
        "document_title": "Satış",
        "journal_entry_id": "66666666-6666-4666-8666-666666666666",
        "document_resource": "sale_receipts",
        "document_id": "77777777-7777-4777-8777-777777777777",
        "document_link": "/accounting-entries/66666666-6666-4666-8666-666666666666"
      }
    ],
    "context": {
      "currency": {
        "id": "44444444-4444-4444-8444-444444444444",
        "code": "AZN"
      },
      "amount_basis": "organization_base_ledger",
      "applied_filters": {},
      "totals_scope": "all_authorized_filtered_partners"
    },
    "meta": {
      "totals": {
        "values": {
          "received": 200.0,
          "given": 1000.0
        },
        "by_currency": []
      }
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

