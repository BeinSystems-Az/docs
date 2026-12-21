---
sidebar_position: 17
title: Jurnal yazılışları
---

# Jurnal yazılışları

Debet və kredit sətirlərindən ibarət manual jurnal yazılışlarını idarə edir, jurnal hesabatını və jurnal sətirlərini qaytarır.

:::info Kontekst
Integration token · `accounting_entries`, `accounting_entry_items`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Jurnal yazılışının ID-si. |
| `date` | date, tələb olunur | Yazılış tarixi. |
| `name` | string/null | Sənəd nömrəsi (maks. 255). |
| `ref` | string/null | Xarici istinad (maks. 255). |
| `currency_id` | UUID/null | Bütün sətirlərin valyutası. |
| `items[]` | array, min. 2, tələb olunur | Sətirlər: `account_id` (UUID, tələb olunur), `debit` və `credit` (≥ 0, tələb olunur), `partner_id` (UUID/null), `name` (maks. 255). Təsdiq üçün debit və kredit cəmləri bərabər olmalıdır. |
| `state` | `draft` \| `posted` \| `cancelled`, yalnız oxunur | Vəziyyət; yeni yazılış `draft` yaranır. |
| `move_type` | string, yalnız oxunur | Manual yazılış üçün `entry`. |
| `source_type`, `source_id` | yalnız oxunur | Yazılış başqa sənəddən (ödəniş, xərc, qaytarış və s.) yaranıbsa həmin sənəd. Belə yazılışlar yalnız öz sənədi ilə dəyişir. |
| `amount_total` | decimal string, yalnız oxunur | Yazılışın məbləği. |
| `items[]` (cavab) | array, yalnız oxunur | Detal cavabında sətirlər: `debit`, `credit`, `amount_currency`, `amount_residual`, `matching_status`, `is_reconciled`, `account_name`, `counterpart_account_name` və iç-içə `account`, `partner`, `currency` obyektləri. |

## Vəziyyətlər

| State | Məna | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə və silmə mümkündür; uçot nəticəsi yoxdur. |
| `posted` | Təsdiqlənib | Sənəd yekunlaşıb və uçot nəticəsi yaranıb. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş sənədin nəticəsi əks yazılışla geri qaytarılıb. |

Yalnız `draft` yazılış redaktə olunur. Vəziyyət və silmə yalnız manual yazılışlar üçündür; sənəddən yaranmış yazılış üçün `422` qaytarılır.

## Siyahı parametrləri

- `GET /api/v1/accounting-entries`: `date_from`, `date_to`, `posted` (boolean), `account_id`, `account_ids[]`, `partner_ids[]`, `source_type`, `owner_id`, `department_id`, `search`.
- `GET /api/v1/manual-accounting-entries`: `filter[partner_id]`, `filter[date]`, `filter[invoice_date]`, `filter[move_type]`, `filter[state]`, `filter[currency_id]`, `filter[source_type]`, `filter[source_id]`, `filter[origin_type]`, `filter[origin_id]`, `filter[created_at]`; `archive_view`; `page`, `per_page`.

## Endpointlər

### Jurnal hesabatını al

**Endpoint** · `GET /api/v1/accounting-entries`

Bütün yazılışların (manual və sənədlərdən yaranan) jurnal hesabatını qaytarır. Naməlum parametr `422` verir.

**İcazə** · `accounting_entries.read`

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
    "posted": true,
    "account_id": null,
    "account_ids": [],
    "partner_ids": [],
    "source_type": null,
    "owner_id": null,
    "department_id": null,
    "search": null
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əməliyyat jurnalı uğurla hazırlandı.",
  "data": {
    "report": {
      "key": "journal-entries",
      "title": "Mühasibat yazılışları jurnalı",
      "category": "ledger",
      "type": "journal"
    },
    "columns": [
      {
        "key": "date",
        "label": "Tarix",
        "type": "date"
      },
      {
        "key": "ref",
        "label": "Sənəd nömrəsi"
      }
    ],
    "rows": [
      {
        "key": "journal_entry_11111111-1111-4111-8111-111111111111",
        "label": "ADJ-12",
        "item_type": "journal_entry",
        "level": 0,
        "parent_key": null,
        "values": {
          "date": "2026-12-21",
          "ref": "ADJ-12",
          "description": "Düzəliş",
          "partner_name": null,
          "amount_total": "100.0000",
          "currency_code": "AZN",
          "state": "posted",
          "document_resource": null,
          "document_id": null,
          "document_link": null
        },
        "drilldown": {
          "journal_entry_id": "11111111-1111-4111-8111-111111111111",
          "document_resource": null,
          "document_id": null,
          "document_link": null,
          "debit_items": [],
          "credit_items": []
        },
        "date": "2026-12-21",
        "ref": "ADJ-12",
        "description": "Düzəliş",
        "partner_name": null,
        "amount_total": "100.0000",
        "currency_code": "AZN",
        "state": "posted",
        "document_resource": null,
        "document_id": null,
        "document_link": null
      }
    ],
    "totals": {},
    "meta": {
      "totals": {
        "values": {
          "amount_total": "100.0000"
        },
        "by_currency": []
      }
    },
    "filters": {},
    "warnings": [],
    "context_notices": [],
    "currency": {},
    "generated_at": "2026-12-21T10:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Manual yazılışları siyahıla

**Endpoint** · `GET /api/v1/manual-accounting-entries`

Yalnız manual jurnal yazılışlarını səhifələnmiş siyahı kimi qaytarır.

**İcazə** · `accounting_entries.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[state]": "posted",
    "filter[date][from]": "2026-12-01",
    "archive_view": "current"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əməliyyat yazılışları siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "JE-0001",
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "partner_id": null,
      "date": "2026-12-21T00:00:00+04:00",
      "invoice_date": null,
      "due_date": null,
      "ref": "ADJ-12",
      "move_type": "entry",
      "state": "draft",
      "currency_id": "44444444-4444-4444-8444-444444444444",
      "user_id": "77777777-7777-4777-8777-777777777777",
      "amount_total": "100.0000",
      "amount_untaxed": "0.0000",
      "amount_tax": "0.0000",
      "reversed_entry_id": null,
      "reversal_entry_id": null,
      "source_type": null,
      "source_id": null,
      "origin_type": null,
      "origin_id": null,
      "archived_at": null,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "currency_name": "Azərbaycan manatı",
      "branch_name": "Mərkəz"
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

### Manual yazılış yarat

**Endpoint** · `POST /api/v1/accounting-entries`

Qaralama vəziyyətində manual jurnal yazılışı yaradır. `POST /api/v1/manual-accounting-entries` eyni işi görür.

**İcazə** · `accounting_entries.create`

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
    "date": "2026-12-21",
    "name": null,
    "ref": "ADJ-12",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "items": [
      {
        "account_id": "22222222-2222-4222-8222-222222222222",
        "partner_id": null,
        "name": "Düzəliş",
        "debit": "100.00",
        "credit": "0"
      },
      {
        "account_id": "33333333-3333-4333-8333-333333333333",
        "partner_id": null,
        "name": "Düzəliş",
        "debit": "0",
        "credit": "100.00"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Əməliyyat yazılışı yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "JE-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": null,
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "ADJ-12",
    "move_type": "entry",
    "state": "draft",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "amount_total": "100.0000",
    "amount_untaxed": "0.0000",
    "amount_tax": "0.0000",
    "reversed_entry_id": null,
    "reversal_entry_id": null,
    "source_type": null,
    "source_id": null,
    "origin_type": null,
    "origin_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "22222222-2222-4222-8222-222222222222",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "100.0000",
        "credit": "0.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      },
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "33333333-3333-4333-8333-333333333333",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "0.0000",
        "credit": "100.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      }
    ],
    "is_archived": false,
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Yazılışı oxu

**Endpoint** · `GET /api/v1/accounting-entries/{accounting_entry}`

Bir jurnal yazılışını sətirləri ilə qaytarır. `GET /api/v1/manual-accounting-entries/{manual_accounting_entry}` eyni cavabı verir.

**İcazə** · `accounting_entries.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "accounting_entry": "11111111-1111-4111-8111-111111111111"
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
    "name": "JE-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": null,
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "ADJ-12",
    "move_type": "entry",
    "state": "draft",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "amount_total": "100.0000",
    "amount_untaxed": "0.0000",
    "amount_tax": "0.0000",
    "reversed_entry_id": null,
    "reversal_entry_id": null,
    "source_type": null,
    "source_id": null,
    "origin_type": null,
    "origin_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "22222222-2222-4222-8222-222222222222",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "100.0000",
        "credit": "0.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      },
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "33333333-3333-4333-8333-333333333333",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "0.0000",
        "credit": "100.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      }
    ],
    "is_archived": false,
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Yazılışı yenilə

**Endpoint** · `PATCH|PUT /api/v1/accounting-entries/{accounting_entry}`

Qaralama manual yazılışı yeniləyir; `items` bütün sətirləri əvəz edir. `/api/v1/manual-accounting-entries/{manual_accounting_entry}` eyni işi görür.

**İcazə** · `accounting_entries.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "accounting_entry": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "date": "2026-12-21",
    "name": null,
    "ref": "ADJ-12",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "items": [
      {
        "account_id": "22222222-2222-4222-8222-222222222222",
        "partner_id": null,
        "name": "Düzəliş",
        "debit": "100.00",
        "credit": "0"
      },
      {
        "account_id": "33333333-3333-4333-8333-333333333333",
        "partner_id": null,
        "name": "Düzəliş",
        "debit": "0",
        "credit": "100.00"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əməliyyat yazılışı yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "JE-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": null,
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "ADJ-12",
    "move_type": "entry",
    "state": "draft",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "amount_total": "100.0000",
    "amount_untaxed": "0.0000",
    "amount_tax": "0.0000",
    "reversed_entry_id": null,
    "reversal_entry_id": null,
    "source_type": null,
    "source_id": null,
    "origin_type": null,
    "origin_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "22222222-2222-4222-8222-222222222222",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "100.0000",
        "credit": "0.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      },
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "33333333-3333-4333-8333-333333333333",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "0.0000",
        "credit": "100.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      }
    ],
    "is_archived": false,
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Yazılışın vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/accounting-entries/{entry}/state`

`posted` balanslı yazılışı təsdiqləyir; `cancelled` təsdiqlənmiş yazılışı əks yazılışla ləğv edir; `draft` qaralamaya qaytarır. `/api/v1/manual-accounting-entries/{entry}/state` eyni işi görür.

**İcazə** · `posted` üçün `accounting_entries.confirm`; `cancelled` / `draft` üçün `accounting_entries.cancel`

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
    "state": "posted"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Status yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "JE-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": null,
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "ADJ-12",
    "move_type": "entry",
    "state": "posted",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "amount_total": "100.0000",
    "amount_untaxed": "0.0000",
    "amount_tax": "0.0000",
    "reversed_entry_id": null,
    "reversal_entry_id": null,
    "source_type": null,
    "source_id": null,
    "origin_type": null,
    "origin_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "22222222-2222-4222-8222-222222222222",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "100.0000",
        "credit": "0.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      },
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "entry_id": "11111111-1111-4111-8111-111111111111",
        "account_id": "33333333-3333-4333-8333-333333333333",
        "partner_id": null,
        "product_id": null,
        "name": "Düzəliş",
        "debit": "0.0000",
        "credit": "100.0000",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "amount_currency": null,
        "due_date": null,
        "amount_residual": "0.0000",
        "matching_status": "none",
        "is_reconciled": false,
        "account_name": "Hesab",
        "counterpart_account_name": "Hesab"
      }
    ],
    "is_archived": false,
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — keçid bu vəziyyətdən mümkün deyil.

### Yazılışı sil

**Endpoint** · `DELETE /api/v1/accounting-entries/{accounting_entry}`

Manual yazılışı silir. `/api/v1/manual-accounting-entries/{manual_accounting_entry}` eyni işi görür.

**İcazə** · `accounting_entries.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "accounting_entry": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mühasibat yazılışı silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Yazılışı arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/accounting-entries/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `accounting_entries.update`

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

