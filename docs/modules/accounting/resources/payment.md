---
sidebar_position: 19
title: Ödənişlər
---

# Ödənişlər

Müştəridən daxil olan və təchizatçıya çıxan ödənişləri, onların pul hesabını və açıq sənədlərə bölgüsünü idarə edir.

:::info Kontekst
Integration token · `payments`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Ödənişin ID-si. |
| `wallet_id` | UUID, tələb olunur | Pulun daxil olduğu və ya çıxdığı kassa/bank hesabı. `account_id` bu hesabdan avtomatik təyin olunur. |
| `amount` | decimal, tələb olunur | Ödəniş məbləği (min. 0.0001, ən çox 4 onluq). |
| `payment_type` | `inbound` \| `outbound` | Daxil olan və ya çıxan ödəniş. Göndərilməsə `outbound`. |
| `partner_id` | UUID/null | Müştəri və ya təchizatçı. |
| `currency_id` | UUID/null | Ödəniş valyutası; göndərilməsə standart valyuta götürülür. |
| `date` | date/null | Ödəniş tarixi. |
| `operation_type` | enum/null | Ödənişin növü. Default `settlement` (borc ödənişi). Digər dəyərlər: `other`, `capital_in`, `capital_out`, `loan_in`, `loan_out`, `supplier_advance_paid`, `customer_advance_received`, `employee_advance_paid`, `employee_advance_returned`, `employee_reimbursement_paid`, `employee_loan_paid`, `employee_loan_returned`, `interest_received`, `interest_paid`, `dividend_paid`, `other_receivable`, `other_payable`. |
| `payment_reason_id` | UUID/null | Ödəniş səbəbi; seçilərsə `operation_type` ondan götürülür. |
| `allocation_mode` | `automatic` \| `unallocated` \| `manual` | Ödənişin açıq sənədlərə necə bölünəcəyi. Default `automatic`. |
| `allocations[]` | array/null | `manual` rejimdə bölgü: `target_type` (`expense`, `purchase_receipt`, `purchase_return`, `purchase_order`, `sale_receipt`, `fixed_asset_sale`, `sale_return`, `pos_sale`, `pos_sale_return`, `sale_order`, `payment`), `target_id` (UUID, təkrarlanmaz), `amount`. Cəmi ödəniş məbləğindən çox ola bilməz. |
| `origin_type`, `origin_id` | string/UUID, null | Ödənişi bir sənəddən yaratmaq üçün: `purchase_receipt`, `sale_receipt`, `expense`, `sale_order`, `purchase_order`. Göndərilərsə bütün məbləğ həmin sənədə bölünür və sonradan dəyişdirilmir. |
| `counterpart_account_id` | UUID/null | Qarşı uçot hesabı (borc ödənişi olmayan növlər üçün). |
| `tax_id` | UUID/null | Vergi. |
| `loan_term` | `short_term` \| `long_term`, null | Kredit/borc müddəti. |
| `name` | string/null | Sənəd nömrəsi (maks. 255). |
| `memo` | string/null | Qeyd (maks. 300). |
| `pos_shift_id` | UUID/null | POS növbəsi. |
| `state` | `draft` \| `posted` \| `cancelled`, yalnız oxunur | Vəziyyət; state endpoint-i ilə dəyişir. |
| `*_name` | string, yalnız oxunur | Bağlı qeydlərin adları: `partner_name`, `wallet_name`, `account_name`, `currency_name`, `payment_reason_name`, `counterpart_account_name`, `branch_name`. |
| `allocations`, `ledger_items` | array, yalnız oxunur | Detal cavabında sənəd bölgüsü və ödənişin uçot sətirləri. |
| `workflow_approval` | object/null, yalnız oxunur | Təsdiq axını varsa onun vəziyyəti (yalnız `GET /{payment}`). |

## Vəziyyətlər

| State | Məna | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə və silmə mümkündür; uçot nəticəsi yoxdur. |
| `posted` | Təsdiqlənib | Sənəd yekunlaşıb və uçot nəticəsi yaranıb. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş sənədin nəticəsi əks yazılışla geri qaytarılıb. |

`posted` olanda pul hesabının qalığı dəyişir və bölgüdəki sənədlərin açıq borcu bağlanır. Təsdiq axını qurulubsa `posted` sorğusu `202` qaytarır və ödəniş təsdiq gözləyir. POS ödənişləri API ilə dəyişdirilmir və silinmir.

## Siyahı parametrləri

- `date_from`, `date_to` (`Y-m-d`), `state` (`draft`, `posted`, `cancelled`), `payment_type` (`inbound`, `outbound`), `branch_id`, `currency_id`, `partner_id`, `wallet_id`, `account_id` — birbaşa query parametrləri.
- `allocation_target_type` + `allocation_target_id` — yalnız verilən sənədə bölünmüş ödənişlər.
- `filter[partner_id]`, `filter[wallet_id]`, `filter[account_id]`, `filter[currency_id]`, `filter[date]`, `filter[state]` — filtr (`filter[f][from]`/`[to]`, `[operator]` formaları da qəbul olunur).
- `page`, `per_page` — səhifələmə. `meta.totals` məbləğ cəmini verir.

## Endpointlər

### Ödənişləri siyahıla

**Endpoint** · `GET /api/v1/payments`

Ödənişləri qaytarır.

**İcazə** · `payments.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "payment_type": "inbound",
    "date_from": "2026-12-01",
    "date_to": "2026-12-31"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişləri uğurla siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "PAY-0001",
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "partner_id": "22222222-2222-4222-8222-222222222222",
      "account_id": "99999999-9999-4999-8999-999999999999",
      "wallet_id": "33333333-3333-4333-8333-333333333333",
      "currency_id": "44444444-4444-4444-8444-444444444444",
      "date": "2026-12-21T00:00:00+04:00",
      "amount": "300.0000",
      "payment_type": "inbound",
      "operation_type": "settlement",
      "payment_reason_id": null,
      "allocation_mode": "manual",
      "origin_type": null,
      "origin_id": null,
      "counterpart_account_id": null,
      "tax_id": null,
      "loan_term": null,
      "state": "draft",
      "memo": "Faktura üzrə ödəniş",
      "pos_register_id": null,
      "pos_operation_id": null,
      "pos_shift_id": null,
      "pos_payment_type_id": null,
      "archived_at": null,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "partner_name": "Nümunə MMC",
      "wallet_name": "Bank hesabı",
      "account_name": "Bank hesabı",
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
    "total": 1,
    "totals": {
      "values": {
        "amount": "300.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Ödəniş yarat

**Endpoint** · `POST /api/v1/payments`

Qaralama vəziyyətində ödəniş yaradır.

**İcazə** · `payments.create`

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
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "amount": "300.00",
    "date": "2026-12-21",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "allocation_mode": "manual",
    "allocations": [
      {
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.00"
      }
    ],
    "memo": "Faktura üzrə ödəniş"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişi uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "PAY-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "99999999-9999-4999-8999-999999999999",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "300.0000",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "payment_reason_id": null,
    "allocation_mode": "manual",
    "origin_type": null,
    "origin_id": null,
    "counterpart_account_id": null,
    "tax_id": null,
    "loan_term": null,
    "state": "draft",
    "memo": "Faktura üzrə ödəniş",
    "pos_register_id": null,
    "pos_operation_id": null,
    "pos_shift_id": null,
    "pos_payment_type_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "wallet_name": "Bank hesabı",
    "account_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null,
    "ledger_items": [],
    "allocations": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.0000"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `409` — bölgü məbləği sənədin açıq qalığından çoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Daxil olan ödəniş yarat

**Endpoint** · `POST /api/v1/payments/inbound`

`POST /payments` ilə eynidir, `payment_type` həmişə `inbound` olur.

**İcazə** · `payments.create`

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
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "amount": "300.00",
    "date": "2026-12-21",
    "operation_type": "settlement",
    "allocation_mode": "manual",
    "allocations": [
      {
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.00"
      }
    ],
    "memo": "Faktura üzrə ödəniş"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişi uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "PAY-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "99999999-9999-4999-8999-999999999999",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "300.0000",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "payment_reason_id": null,
    "allocation_mode": "manual",
    "origin_type": null,
    "origin_id": null,
    "counterpart_account_id": null,
    "tax_id": null,
    "loan_term": null,
    "state": "draft",
    "memo": "Faktura üzrə ödəniş",
    "pos_register_id": null,
    "pos_operation_id": null,
    "pos_shift_id": null,
    "pos_payment_type_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "wallet_name": "Bank hesabı",
    "account_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null,
    "ledger_items": [],
    "allocations": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.0000"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `409` — bölgü məbləği sənədin açıq qalığından çoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Çıxan ödəniş yarat

**Endpoint** · `POST /api/v1/payments/outbound`

`POST /payments` ilə eynidir, `payment_type` həmişə `outbound` olur.

**İcazə** · `payments.create`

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
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "amount": "300.00",
    "date": "2026-12-21",
    "operation_type": "settlement",
    "allocation_mode": "manual",
    "allocations": [
      {
        "target_type": "purchase_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.00"
      }
    ],
    "memo": "Faktura üzrə ödəniş"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişi uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "PAY-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "99999999-9999-4999-8999-999999999999",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "300.0000",
    "payment_type": "outbound",
    "operation_type": "settlement",
    "payment_reason_id": null,
    "allocation_mode": "manual",
    "origin_type": null,
    "origin_id": null,
    "counterpart_account_id": null,
    "tax_id": null,
    "loan_term": null,
    "state": "draft",
    "memo": "Faktura üzrə ödəniş",
    "pos_register_id": null,
    "pos_operation_id": null,
    "pos_shift_id": null,
    "pos_payment_type_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "wallet_name": "Bank hesabı",
    "account_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null,
    "ledger_items": [],
    "allocations": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "target_type": "purchase_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.0000"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `409` — bölgü məbləği sənədin açıq qalığından çoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Açıq borcları al

**Endpoint** · `GET /api/v1/payments/settlement-options`

Tərəfdaşın ödənişə bağlana bilən açıq sənədlərini qaytarır. `preview=true` və `allocations[]` göndərilsə bölgünün nəticəsini də hesablayır.

**İcazə** · `payments.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "payment_type": "inbound",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "amount": "300.00",
    "payment_id": null,
    "preview": false
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Açıq borclar uğurla gətirildi.",
  "data": {
    "preview": null,
    "items": [
      {
        "id": "sale_receipt:55555555-5555-4555-8555-555555555555",
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "journal_entry_id": "66666666-6666-4666-8666-666666666666",
        "document": "SR-0001",
        "document_date": "2026-12-20",
        "due_date": null,
        "partner_id": "22222222-2222-4222-8222-222222222222",
        "partner_code": "C-001",
        "partner_name": "Nümunə MMC",
        "account_id": "99999999-9999-4999-8999-999999999999",
        "account_code": "211",
        "account_name": "Alıcılarla hesablaşmalar",
        "currency_id": "44444444-4444-4444-8444-444444444444",
        "currency_code": "AZN",
        "residual": 300.0,
        "residual_amount": "300.0000",
        "base_residual": 300.0,
        "matching_status": "open",
        "is_reconciled": false,
        "applied_amount": 0
      }
    ],
    "reconciliation_account_id": "99999999-9999-4999-8999-999999999999",
    "commercial_partner_id": "22222222-2222-4222-8222-222222222222",
    "consolidated": false,
    "excluded": {
      "count": 0,
      "reasons": [
        {
          "code": "different_account",
          "count": 0
        },
        {
          "code": "different_currency",
          "count": 0
        }
      ]
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Ödənişi oxu

**Endpoint** · `GET /api/v1/payments/{payment}`

Bir ödənişi bölgü və uçot sətirləri ilə qaytarır.

**İcazə** · `payments.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "payment": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişi uğurla gətirildi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "PAY-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "99999999-9999-4999-8999-999999999999",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "300.0000",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "payment_reason_id": null,
    "allocation_mode": "manual",
    "origin_type": null,
    "origin_id": null,
    "counterpart_account_id": null,
    "tax_id": null,
    "loan_term": null,
    "state": "draft",
    "memo": "Faktura üzrə ödəniş",
    "pos_register_id": null,
    "pos_operation_id": null,
    "pos_shift_id": null,
    "pos_payment_type_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "wallet_name": "Bank hesabı",
    "account_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null,
    "ledger_items": [],
    "allocations": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.0000"
      }
    ],
    "workflow_approval": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Ödənişi yenilə

**Endpoint** · `PATCH|PUT /api/v1/payments/{payment}`

Qaralama və ya təsdiqlənmiş ödənişi yeniləyir. `wallet_id` və `amount` hər sorğuda göndərilməlidir; `origin_id` sonradan dəyişdirilmir.

**İcazə** · `payments.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "payment": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "amount": "300.00",
    "date": "2026-12-21",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "allocation_mode": "manual",
    "allocations": [
      {
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.00"
      }
    ],
    "memo": "Faktura üzrə ödəniş"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişi uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "PAY-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "99999999-9999-4999-8999-999999999999",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "300.0000",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "payment_reason_id": null,
    "allocation_mode": "manual",
    "origin_type": null,
    "origin_id": null,
    "counterpart_account_id": null,
    "tax_id": null,
    "loan_term": null,
    "state": "draft",
    "memo": "Faktura üzrə ödəniş",
    "pos_register_id": null,
    "pos_operation_id": null,
    "pos_shift_id": null,
    "pos_payment_type_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "wallet_name": "Bank hesabı",
    "account_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null,
    "ledger_items": [],
    "allocations": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.0000"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `409` — bölgü məbləği sənədin açıq qalığından çoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Ödənişin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/payments/{payment}/state`

`posted` təsdiqləyir; `cancelled` (və ya `reversed`) təsdiqlənmiş ödənişi ləğv edir, `date` göndərilsə əks yazılış həmin tarixlə olur; `draft` qaralamaya qaytarır. Təsdiq axını varsa `posted` cavabı `202` olur.

**İcazə** · `posted` üçün `payments.confirm`; `cancelled` / `reversed` / `draft` üçün `payments.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "payment": "11111111-1111-4111-8111-111111111111"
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
  "message": "Ödənişin vəziyyəti uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "PAY-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "partner_id": "22222222-2222-4222-8222-222222222222",
    "account_id": "99999999-9999-4999-8999-999999999999",
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "amount": "300.0000",
    "payment_type": "inbound",
    "operation_type": "settlement",
    "payment_reason_id": null,
    "allocation_mode": "manual",
    "origin_type": null,
    "origin_id": null,
    "counterpart_account_id": null,
    "tax_id": null,
    "loan_term": null,
    "state": "posted",
    "memo": "Faktura üzrə ödəniş",
    "pos_register_id": null,
    "pos_operation_id": null,
    "pos_shift_id": null,
    "pos_payment_type_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "partner_name": "Nümunə MMC",
    "wallet_name": "Bank hesabı",
    "account_name": "Bank hesabı",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null,
    "ledger_items": [],
    "allocations": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "target_type": "sale_receipt",
        "target_id": "55555555-5555-4555-8555-555555555555",
        "amount": "300.0000"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `409` — bölgü məbləği sənədin açıq qalığından çoxdur; `422` — keçid bu vəziyyətdən mümkün deyil.

### Ödənişi sil

**Endpoint** · `DELETE /api/v1/payments/{payment}`

Ödənişi silir. Silmə üçün təsdiq axını varsa cavab `202` olur və silmə təsdiq gözləyir.

**İcazə** · `payments.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "payment": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tərəfdaş ödənişi uğurla silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Ödənişi arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/payments/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `payments.update`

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

