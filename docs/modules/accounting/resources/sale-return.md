---
sidebar_position: 23
title: Satış qaytarışları
---

# Satış qaytarışları

Müştəriyə satılmış malın geri qaytarılmasını mənbə satış sənədi əsasında idarə edir.

:::info Kontekst
Integration token · `sale_returns`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Qaytarış sənədinin ID-si. |
| `origin_type` | `sale_receipt`, tələb olunur | Mənbə satış sənədinin tipi. |
| `origin_id` | UUID, tələb olunur | Qaytarılan satış sənədi. Qaralama və ya təsdiqlənmiş olmalıdır. |
| `items[]` | array, min. 1, tələb olunur | Qaytarılan sətirlər: `origin_type` (`sale_receipt_item`), `origin_id` (mənbə sətrinin UUID-si), `quantity` (tələb olunur; mənbədə qalan qaytarıla bilən miqdardan çox ola bilməz). Yeniləmədə mövcud sətir üçün `id`; seriya/partiya izlənən məhsulda `tracking_entries[]` (maks. 500). |
| `partner_id`, `stock_id`, `currency_id` | UUID, yalnız oxunur | Mənbə satış sənədindən götürülür; göndərilən dəyər nəzərə alınmır. |
| `items[].product_id`, `price`, `base_price`, `discount`, `taxes` | yalnız oxunur | Mənbə sətrindən götürülür; endirim miqdara mütənasib bölünür. |
| `date` | date/null | Qaytarış tarixi; göndərilməsə bu gün. |
| `invoice_date`, `due_date` | date/null | Faktura və ödəniş son tarixi. |
| `name` | string/null | Sənəd nömrəsi. |
| `ref` | string/null | İstinad; göndərilməsə mənbə satış sənədinin nömrəsi. |
| `note` | string/null | Qeyd. |
| `branch_id`, `project_id` | UUID/null | Filial və layihə; layihə göndərilməsə mənbədən götürülür. |
| `global_discount_type`, `global_discount_value` | `percent` \| `fixed`, number ≥ 0 | Sənəd üzrə ümumi endirim. |
| `amount_untaxed`, `amount_tax`, `amount_total`, `global_discount_amount` | decimal string, yalnız oxunur | Hesablanmış məbləğlər. |
| `state` | `draft` \| `posted` \| `cancelled`, yalnız oxunur | Vəziyyət; state endpoint-i ilə dəyişir. |
| `payment_status`, `paid_amount`, `remaining_amount` | yalnız oxunur | Hesablaşma vəziyyəti və qalan məbləğ. |
| `*_name`, `source_document` | string, yalnız oxunur | Bağlı qeydlərin adları və mənbə sənədin nömrəsi. |
| `items[]` (cavab) | array, yalnız oxunur | Detal cavabında sətirlər: miqdar, qiymət, `net_amount`, `tax_amount`, `gross_amount`, `unit_name`, `taxes`, `taxes_names`; həmçinin `tax_totals` və `ledger_items`. |

## Vəziyyətlər

| State | Məna | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə və silmə mümkündür; uçot nəticəsi yoxdur. |
| `posted` | Təsdiqlənib | Sənəd yekunlaşıb və uçot nəticəsi yaranıb. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş sənədin nəticəsi əks yazılışla geri qaytarılıb. |

Yeni qaytarış `draft` yaranır. `posted` üçün mənbə satış təsdiqlənmiş olmalıdır; təsdiqdə mal anbara geri daxil olur və müştəri borcu azalır. Yalnız `draft` qaytarış redaktə olunur.

## Siyahı parametrləri

- `date_from`, `date_to` (`Y-m-d`), `state`, `branch_id`, `currency_id`, `partner_id`, `stock_id`, `origin_id` — birbaşa query parametrləri.
- `filter[partner_id]`, `filter[stock_id]`, `filter[date]`, `filter[invoice_date]`, `filter[state]`, `filter[currency_id]`, `filter[created_at]`, `filter[payment_status]` — filtr.
- `sort` — filtr sahələri və `payment_status`, `paid_amount`, `remaining_amount` üzrə.
- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə. `meta.totals` `amount_untaxed`, `amount_tax`, `amount_total`, `global_discount_amount` cəmlərini verir.

## Endpointlər

### Qaytarışları siyahıla

**Endpoint** · `GET /api/v1/sale-returns`

Satış qaytarışlarını qaytarır.

**İcazə** · `sale_returns.read`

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
    "partner_id": "22222222-2222-4222-8222-222222222222"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Records listed successfully.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "SRT-0001",
      "user_id": "77777777-7777-4777-8777-777777777777",
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "project_id": null,
      "partner_id": "22222222-2222-4222-8222-222222222222",
      "stock_id": "33333333-3333-4333-8333-333333333333",
      "date": "2026-12-21T00:00:00+04:00",
      "invoice_date": null,
      "due_date": null,
      "ref": "SR-0001",
      "note": null,
      "state": "draft",
      "currency_id": "44444444-4444-4444-8444-444444444444",
      "amount_total": "118.0000",
      "amount_untaxed": "100.0000",
      "amount_tax": "18.0000",
      "global_discount_type": null,
      "global_discount_value": null,
      "global_discount_amount": "0.0000",
      "origin_type": "sale_receipt",
      "origin_id": "55555555-5555-4555-8555-555555555555",
      "archived_at": null,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "partner_name": "Nümunə MMC",
      "stock_name": "Əsas anbar",
      "currency_name": "Azərbaycan manatı",
      "branch_name": "Mərkəz",
      "source_document": "SR-0001",
      "payment_status": "draft",
      "paid_amount": "0.0000",
      "remaining_amount": "118.0000"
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
        "amount_untaxed": "100.0000",
        "amount_tax": "18.0000",
        "amount_total": "118.0000",
        "global_discount_amount": "0.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Qaytarış yarat

**Endpoint** · `POST /api/v1/sale-returns`

Qaralama vəziyyətində satış qaytarışı yaradır.

**İcazə** · `sale_returns.create`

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
    "origin_type": "sale_receipt",
    "origin_id": "55555555-5555-4555-8555-555555555555",
    "date": "2026-12-21",
    "note": "Zədəli mal",
    "items": [
      {
        "origin_type": "sale_receipt_item",
        "origin_id": "99999999-9999-4999-8999-999999999999",
        "quantity": "2"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Record created successfully.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "SRT-0001",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "SR-0001",
    "note": null,
    "state": "draft",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "amount_total": "118.0000",
    "amount_untaxed": "100.0000",
    "amount_tax": "18.0000",
    "global_discount_type": null,
    "global_discount_value": null,
    "global_discount_amount": "0.0000",
    "origin_type": "sale_receipt",
    "origin_id": "55555555-5555-4555-8555-555555555555",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "stock_name": "Əsas anbar",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "source_document": "SR-0001",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "118.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "sale_return_id": "11111111-1111-4111-8111-111111111111",
        "sequence": 1,
        "origin_type": "sale_receipt_item",
        "origin_id": "99999999-9999-4999-8999-999999999999",
        "product_id": "22222222-2222-4222-8222-222222222222",
        "product_name": "Nümunə məhsul",
        "name": "Nümunə məhsul",
        "quantity": "2.0000",
        "unit_id": "33333333-3333-4333-8333-333333333333",
        "unit_name": "ədəd",
        "base_price": "50.0000",
        "price": "50.0000",
        "discount": "0.0000",
        "subtotal": "100.0000",
        "net_amount": "100.0000",
        "tax_amount": "18.0000",
        "gross_amount": "118.0000",
        "taxes": [
          {
            "id": "77777777-7777-4777-8777-777777777777",
            "reason_code": null
          }
        ],
        "taxes_names": [
          "ƏDV 18%"
        ]
      }
    ],
    "tax_totals": [],
    "ledger_items": [],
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

### Qaytarışı oxu

**Endpoint** · `GET /api/v1/sale-returns/{sale_return}`

Bir qaytarışı sətirləri ilə qaytarır.

**İcazə** · `sale_returns.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "sale_return": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Record retrieved successfully.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "SRT-0001",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "SR-0001",
    "note": null,
    "state": "draft",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "amount_total": "118.0000",
    "amount_untaxed": "100.0000",
    "amount_tax": "18.0000",
    "global_discount_type": null,
    "global_discount_value": null,
    "global_discount_amount": "0.0000",
    "origin_type": "sale_receipt",
    "origin_id": "55555555-5555-4555-8555-555555555555",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "stock_name": "Əsas anbar",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "source_document": "SR-0001",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "118.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "sale_return_id": "11111111-1111-4111-8111-111111111111",
        "sequence": 1,
        "origin_type": "sale_receipt_item",
        "origin_id": "99999999-9999-4999-8999-999999999999",
        "product_id": "22222222-2222-4222-8222-222222222222",
        "product_name": "Nümunə məhsul",
        "name": "Nümunə məhsul",
        "quantity": "2.0000",
        "unit_id": "33333333-3333-4333-8333-333333333333",
        "unit_name": "ədəd",
        "base_price": "50.0000",
        "price": "50.0000",
        "discount": "0.0000",
        "subtotal": "100.0000",
        "net_amount": "100.0000",
        "tax_amount": "18.0000",
        "gross_amount": "118.0000",
        "taxes": [
          {
            "id": "77777777-7777-4777-8777-777777777777",
            "reason_code": null
          }
        ],
        "taxes_names": [
          "ƏDV 18%"
        ]
      }
    ],
    "tax_totals": [],
    "ledger_items": [],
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

### Qaytarışı yenilə

**Endpoint** · `PATCH|PUT /api/v1/sale-returns/{sale_return}`

Qaralama qaytarışı yeniləyir. `origin_type`, `origin_id` və `items` hər sorğuda göndərilməlidir.

**İcazə** · `sale_returns.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_return": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "origin_type": "sale_receipt",
    "origin_id": "55555555-5555-4555-8555-555555555555",
    "date": "2026-12-21",
    "note": "Zədəli mal",
    "items": [
      {
        "origin_type": "sale_receipt_item",
        "origin_id": "99999999-9999-4999-8999-999999999999",
        "quantity": "2"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Record updated successfully.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "SRT-0001",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "SR-0001",
    "note": null,
    "state": "draft",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "amount_total": "118.0000",
    "amount_untaxed": "100.0000",
    "amount_tax": "18.0000",
    "global_discount_type": null,
    "global_discount_value": null,
    "global_discount_amount": "0.0000",
    "origin_type": "sale_receipt",
    "origin_id": "55555555-5555-4555-8555-555555555555",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "stock_name": "Əsas anbar",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "source_document": "SR-0001",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "118.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "sale_return_id": "11111111-1111-4111-8111-111111111111",
        "sequence": 1,
        "origin_type": "sale_receipt_item",
        "origin_id": "99999999-9999-4999-8999-999999999999",
        "product_id": "22222222-2222-4222-8222-222222222222",
        "product_name": "Nümunə məhsul",
        "name": "Nümunə məhsul",
        "quantity": "2.0000",
        "unit_id": "33333333-3333-4333-8333-333333333333",
        "unit_name": "ədəd",
        "base_price": "50.0000",
        "price": "50.0000",
        "discount": "0.0000",
        "subtotal": "100.0000",
        "net_amount": "100.0000",
        "tax_amount": "18.0000",
        "gross_amount": "118.0000",
        "taxes": [
          {
            "id": "77777777-7777-4777-8777-777777777777",
            "reason_code": null
          }
        ],
        "taxes_names": [
          "ƏDV 18%"
        ]
      }
    ],
    "tax_totals": [],
    "ledger_items": [],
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

### Qaytarışın vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/sale-returns/{entry}/state`

`draft` → `posted` təsdiqləyir; `posted` → `cancelled` (və ya `reversed`) ləğv edir, `date` göndərilsə əks yazılış həmin tarixlə olur; `draft` qaralamaya qaytarır.

**İcazə** · `posted` üçün `sale_returns.confirm`; `cancelled` / `reversed` / `draft` üçün `sale_returns.cancel`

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
  "message": "State updated successfully.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "SRT-0001",
    "user_id": "77777777-7777-4777-8777-777777777777",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21T00:00:00+04:00",
    "invoice_date": null,
    "due_date": null,
    "ref": "SR-0001",
    "note": null,
    "state": "posted",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "amount_total": "118.0000",
    "amount_untaxed": "100.0000",
    "amount_tax": "18.0000",
    "global_discount_type": null,
    "global_discount_value": null,
    "global_discount_amount": "0.0000",
    "origin_type": "sale_receipt",
    "origin_id": "55555555-5555-4555-8555-555555555555",
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "stock_name": "Əsas anbar",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "source_document": "SR-0001",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "118.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "sale_return_id": "11111111-1111-4111-8111-111111111111",
        "sequence": 1,
        "origin_type": "sale_receipt_item",
        "origin_id": "99999999-9999-4999-8999-999999999999",
        "product_id": "22222222-2222-4222-8222-222222222222",
        "product_name": "Nümunə məhsul",
        "name": "Nümunə məhsul",
        "quantity": "2.0000",
        "unit_id": "33333333-3333-4333-8333-333333333333",
        "unit_name": "ədəd",
        "base_price": "50.0000",
        "price": "50.0000",
        "discount": "0.0000",
        "subtotal": "100.0000",
        "net_amount": "100.0000",
        "tax_amount": "18.0000",
        "gross_amount": "118.0000",
        "taxes": [
          {
            "id": "77777777-7777-4777-8777-777777777777",
            "reason_code": null
          }
        ],
        "taxes_names": [
          "ƏDV 18%"
        ]
      }
    ],
    "tax_totals": [],
    "ledger_items": [],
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

### Qaytarışı sil

**Endpoint** · `DELETE /api/v1/sale-returns/{sale_return}`

Qaytarışı silir; təsdiqlənmişdirsə əvvəlcə onun nəticəsi geri alınır.

**İcazə** · `sale_returns.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_return": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Record deleted successfully.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Qaytarışı arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/sale-returns/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `sale_returns.update`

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

